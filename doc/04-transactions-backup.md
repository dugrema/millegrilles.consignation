# 4. Transactions, Redo-Log & Backup Files

MilleGrilles state changes are **transactions**: signed messages persisted in
MongoDB (the **redo-log**), applied idempotently by the owning service, then
archived into encrypted **`.mgbak`** files and shipped off-instance
(**consignation**). Restore = replaying those transactions. This gives every
domain service crash-safe, replayable, backup-able state with one shared
implementation.

> Sources:
> - `millegrilles_common_rust/src/transactions.rs`, `transactions_v2.rs`,
>   `backup.rs`, `backup_v2.rs` (classic implementation used by current
>   services), `middleware.rs` (`sauvegarder_traiter_transaction*`),
>   `db_structs.rs` (`TransactionRef/Owned`), `domaines_v2.rs`
> - v3 refactor: `src/v3/impls/backup_{service,producer,restorer,encryption,
>   filehandling,key,tools,transfer}.rs`, `transaction_service.rs`
> - Design/status docs: `x25519_refact2026/docs/backup_domain_migration.md`,
>   `restore_fixes.md`, `decisions.md` (D-020/021/022/025/026),
>   `keymaster_db_data_structures.md`
> - Live data: `environment_dev1/var/backup/domains/<Domaine>/*.mgbak`

## 4.1 The model

```
 bus (transaction msg, kind=3)          MongoDB (single IDMG database)
        │                                ┌─────────────────────────────────────┐
        ▼                                │ <Domaine>/transactions  = REDO-LOG   │
 service receives+validates ────────────▶│  (signed envelope docs, unarchived)  │
        │                                ├─────────────────────────────────────┤
        ▼                                │ <Domaine>/transactions_traitees      │
 apply via transaction router ──────────▶│  = TRACKING (dedup ledger, bid)      │
 (same Mongo session/transaction)        ├─────────────────────────────────────┤
        │                                │ <Domaine>/<data collections>         │
        ▼                                │  = data tables (app state)           │
 mark transaction complete ─────────────▶└─────────────────────────────────────┘
        │
        ▼  (periodic trigger / declencherBackup)
 backup thread: redo-log ──archive──▶ var/backup/domains/<Domaine>/*.mgbak ──upload──▶ filehost (consignation)
        │                                + derivation_backup.json (V2 key material)
        ▼
 delete archived transactions from redo-log
```

Key properties:

- The **redo-log is the MongoDB transactions collection** (e.g.
  `CoreTopologie/transactions`, `MaitreDesCles/CA/redolog`). It holds signed
  transaction envelopes that have not yet been archived.
- `.mgbak` files are **append-only encrypted archives** of those transactions
  (NDJSON of `TransactionOwned` docs). Once archived, transactions are
  **deleted from the DB** — the archive + tracking table together allow full
  rebuild.
- **Tracking** (`<collection>/transactions_traitees`, or `CA/tracking` for
  KeyMaster) records processed transaction ids (dedup via unique index on
  `bid` = first 16 bytes of the message id) — this makes replay safe.
- All domain services share this machinery via `millegrilles_common_rust`
  (`GestionnaireDomaineV2`, `AiguillageTransactions`, `DomainBackupServiceImpl`).

## 4.2 Transaction lifecycle (write path)

`middleware.rs: sauvegarder_traiter_transaction_v2` (and the v3
`transaction_service.rs` equivalent):

1. Build/sign the transaction message (`MessageKind::Transaction`,
   routage `domaine`+`action`, zone `3.protege` by default).
2. **Dedup check**: insert a row into `<transactions>/transactions_traitees`
   `{bid_truncated, id, date_traitement: null, ok: null}` inside the Mongo
   session. Unique-index violation ⇒ duplicate: reply `ok` with
   `code 1001` ("Transaction dupliquee") and stop.
3. **Persist**: insert the signed envelope (BSON via `map_msg_to_bson`,
   `attachements` stripped) into `<Domaine>/transactions` with
   `_evenements: {document_persiste, _estampille, transaction_complete: false,
   backup_flag: false, signature_verifiee}`.
4. **Apply**: `gestionnaire.aiguillage_transaction(middleware, transaction,
   session)` — the service's transaction router applies the data changes
   **in the same session**.
5. **Mark complete**: `marquer_transaction_v2` sets
   `_evenements.transaction_complete=true`,
   `_evenements.transaction_traitee=<now>`, and upserts the tracking row
   (`ok=true`, `date_traitement`).
6. Commit the session. If anything fails, the whole batch rolls back — no
   partial state.

Received transactions from the bus follow the same persist→apply→mark path
(`domaines_v2.rs` processes incoming `TypeMessage::Transaction`).

**Idempotency requirement**: every transaction handler must be replay-safe
(upsert / `$setOnInsert` / duplicate-tolerant). `backup_domain_migration.md`
§3 item 5 documents the audit per app; handlers using plain `InsertOne`
against unique indexes (CoreAccounts `add_key`/`register_otp`, FileManager
`fileComments.comment_id`, `versions.fuuid`) need `ignore_duplicates` gating
during restore — flagged as follow-ups.

## 4.3 Backup production

Trigger: the `declencherBackup` command (or global
`commande.global.declencherBackup`), periodic tasks; classic flow
`backup_v2.rs: thread_backup_v2`, v3 flow `DomainBackupServiceImpl.backup_domain`.

Steps (classic `thread_backup_v2`):

1. **Lock**: `backup.lock` in the domain dir (skip if another backup runs);
   v3 also locks the backup root (one domain at a time).
2. **Backup key**: fetch the domain's backup key (KeyMaster registration via
   `CoreTopologie.getCleidBackupDomaine`); if none, **derive** a new one from
   the system backup key and register it (§4.6).
3. **Consignation target**: `CoreTopologie.getFilehostForInstance` (1.public)
   → the filehost that will store archives (same-instance shortcut to
   `https://filehost:1443` / dev `https://localhost:444`).
4. **Incremental backup** (always first): stream completed transactions
   (`transaction_complete=true`, `_evenements.transaction_traitee` set) from
   the redo-log (cursor hinted on the `backup_transactions` index) into a new
   `.mgbak` file (deflate → ChaCha20-Poly1305/MGS4 with the domain backup
   secret), then **delete** archived transactions from the redo-log (using
   the newest archived transaction's date as cutoff). Certificates referenced
   by transactions are persisted via `CorePki.certificat` command in batches.
5. **Full/concatenated backup** (when requested, or first incremental, or
   ≥ `TRIGGER_INCREMENTAL_TO_CONCATENATED_ARCHIVE_COUNT` = 50 incrementals):
   decrypt existing incrementals, merge into a new **Concatene (C)** file,
   rotate old files into `backup_<ts>/` subdirectories.
   A Concatene file is promoted to **Final (F)** when ≥ 200 MB or older than
   365 days (`TRIGGER_CONCATENATED_TO_FINAL_*`).
6. **Preflight `NothingToDo`**: v3 skips everything (before key resolution)
   when the redo-log is empty and there is nothing to concatenate.
7. **Sync to consignation**: upload new/changed `.mgbak` files to the
   filehost (`synchroniser_consignation` / `transfer_backup_files_to_filehost`).
8. **Events**: `BackupEvent`/`EvenementRegeneration` on the bus
   (`regeneration` domain event, zone 3.protege) with progress
   (`position`, `stats_backup`).

### `.mgbak` file format

File name: `<Domaine>_<%Y%m%d%H%M%S%3fZ>_<I|C|F>_<digest-suffix>.mgbak`
— e.g. `CoreTopologie_20261211132420987Z_C_xGW6EVhbLm2Z.mgbak`. The suffix
is the **last 12 chars of the BLAKE2b-512 (base58btc) digest of the whole
file** (computed after the header is finalized).

Layout (verified against live dev1 files):

```
offset 0:  u16 LE  file version (= 1)
offset 2:  u16 LE  header size N
offset 4:  N bytes JSON header (HeaderFichierArchive), zero-padded to N
offset 4+N: encrypted content: deflate-compressed NDJSON of TransactionOwned
            docs, encrypted with MGS4 (XChaCha20-Poly1305 secretstream)
            using the domain backup secret (32 bytes)
```

Header fields (`backup_v2.rs: HeaderFichierArchive`):

```jsonc
{
  "idmg": "...", "domaine": "CoreTopologie",
  "type_archive": "I" | "C" | "F",          // Incremental / Concatene / Final
  "debut_backup": <epoch ms>, "fin_backup": <epoch ms>,
  "nombre_transactions": 42,
  "cle_id": "<domain backup key id>",
  "cle_dechiffrage": { ... },               // legacy: SignatureDomaines; V2: NonSigne placeholder
  "nonce": "...", "format": "mgs4", "compression": "deflate",
  "timestamp": <epoch ms>,                  // file production time
  "content_digest": "...",                  // digest of encrypted content area
  "pubkey": "<hex>",                        // signer cert fingerprint
  "signature": "<hex>",                     // Ed25519 over blake2s-256("<timestamp_ms>;<content_digest>")
  // V2 derivation fields (D-020/D-022/D-026) — present on new files:
  "backup_key_id": "8CCjkagDlrlDxH_UsQWHKQ",   // system backup key id (22 chars)
  "backup_enc_pub": "<base64url>",             // ephemeral classical pub (re-derivation material)
  "backup_enc_algo": "x448",                   // always stamped on V2 files
  "backup_pqc_enc_pub": "<base64url>",         // ML-KEM material
  "backup_pqc_enc_algo": "mlkem-1024"
}
```

The producer also persists `derivation_backup.json` in the domain directory
(same V2 fields, renamed: `enc_pub`/`enc_algo`/`pqc_enc_pub`/`pqc_enc_algo`)
— **this local file is not part of the .mgbak**; losing it breaks *future*
backups (fail-closed) but old files remain recoverable offline via header
material (§4.6).

## 4.4 Restore

Entry: `DomainBackupServiceImpl.restore_domain(domain, redolog_collection,
tracking_collection, resume, disable_certificate_validation, version,
master_key, backup_keys)` — also exposed as the
`commande.global.restaurerTransactions` command and per-service restore
flows (`flow/restore.rs`), driven at startup by CLI flags
(`--backup-x448-path`, `--backup-mlkem-path`, `--capath`) with `rpassword`
prompts.

Flow (`backup_service.rs: run_restore` + `backup_restorer.rs`):

1. **Preflight**: gather domain files (`organiser_fichiers_backup`), verify
   header signatures, count redo-log transactions (`check_redo_log_size`),
   compute expected totals.
2. If **no tracking rows** (`last_processed_id` is none): truncate tracking
   + all `data_tables` of the domain and restore **from scratch**.
   ⚠️ This truncation also happens in resume mode when tracking is empty —
   audit `data_tables` per app (`backup_domain_migration.md` §4bis caution).
   `--noresume` always truncates; only safe when the redo-log holds the full
   history.
3. **Replay**: process transactions from `.mgbak` files (in order:
   incrementals, then concatené, then redo-log remainder —
   `process_redolog_collection` currently caps at 10 000 rows, flagged as a
   deferred issue in `restore_fixes.md` §4) through the same transaction
   router, in batches with Mongo manual sessions.
4. **Dedup**: each batch inserts tracking rows in the **same transaction** as
   the data ops; unique `bid` index prevents double-application. Resume mode
   skips already-tracked transactions ("N skipped then M resumed").
5. **Key resolution for decryption** (`v3/impls/backup_encryption.rs`,
   `backup_restorer.rs`):
   - **Online**: fetch the key by the **file header's** `cle_id` from
     KeyMaster (`dechiffrageV2` with an admin/instance cert).
   - **Offline**: re-derive the domain secret from the header's V2 material
     (`backup_enc_pub`/`backup_pqc_enc_pub` + ephemeral logic) using the
     **backup private keys** (`BackupPrivateKeys::from_pem_files`);
     fail-closed cross-check of `backup_key_id` against the provided keys.
   - Legacy files: `cle_dechiffrage` SignatureDomaines path (needs the CA
     master key).
6. **Retry**: `run_aggregator` retries transient Mongo transaction errors
   (label `TransientTransactionError`, e.g. WiredTiger eviction rollback
   `-31800`): max 5 attempts, exponential backoff 250 ms→2 s
   (`restore_fixes.md` §3).
7. Report `RestorationState` (processed/expected counts); warn on mismatch.

Post-restore: services re-emit presence, restart normally. KeyMaster has an
extra **V2 refill** (D-025): rebuild `symmetric_cles` rows from `backup_ct`
in the backup files when keys are missing.

### Restore scripts (operations)

`environment_dev1/bin/backup/` (sourced from `millegrilles.instance.python`,
copied to instances): `restore_coretopology.sh`, `restore_maitredescles.sh`,
`restore_corepki.sh`, `restore_coreaccounts.sh`, `restore_documents.sh`,
`restore_filemanager.sh`, `restore_senseurspassifs.sh`, plus
`millegrilles_backup.sh`, `millegrilles_etc_backup.sh`,
`millegrilles_mongo_backup.sh/restore.sh`, `generate_key.sh`,
`change_password.sh`. Pattern (docker): copy backup private keys from
`secrets/` into `var/backup/domains/` (the mounted archive volume), pass
`--backup-x448-path`/`--backup-mlkem-path`, keep `--capath` optional, pipe the
shared password through a pty (`script -qec`) for the rpassword prompts.

## 4.5 Consignation (off-instance storage)

- Target: the instance's **filehost** (registry lookup
  `CoreTopologie.getFilehostForInstance`; `filecontroler.primary` election in
  `CoreTopologie/filehostingConfiguration`).
- Archives are uploaded per domain; `version` (digest suffix of the
  concatené file) triggers sync decisions; filecontroler coordinates
  replication across filehosts.
- Rationale: the instance's Mongo can be wiped; `.mgbak` files on the
  filehost + backup private keys = full restore without the instance.

## 4.6 Two-layer backup-key model (V2)

Decisions **D-020/D-021/D-022/D-025/D-026**, design in
`pqc_design.md` §6.2.6/§11, status in `backup_domain_migration.md`.

**Layer 1 — system backup key** (per MG): an X448 + ML-KEM-1024 hybrid
keypair. Private halves are stored encrypted at rest
(`secrets/backup_key_x448_private.pem`, `backup_key_mlkem1024_private.pem`)
with a shared password (same password as the CA master key — one password on
the offline key-management laptop). `backup_key_id` =
`base64url(first 16 bytes of BLAKE2s-256(pub))` (22 chars, D-008).
Public keys live online in `secrets/`; private keys + password are offline
material.

**Layer 2 — domain backup secret**: a 32-byte secret per domain, used to
encrypt that domain's `.mgbak` files (MGS4 with fixed secret). Derivation
(D-020): generate an ephemeral classical keypair on the backup curve (X448) +
ML-KEM encapsulation to the system backup public key → KDF → domain secret.
The secret is:
- **mirrored to KeyMaster** (`ajouterCleDomainesV2`) so online restore can
  fetch it by `cle_id` (rows in `MaitreDesCles/CA/cles` + `MaitreDesCles/cles`
  with `domaines: ["<App>"]`, `backupKeyId`, `symmetric_ready: true`);
- **registered** with CoreTopologie (`setCleidBackupDomaine {"domaine": …}`)
  so any service can resolve it (`getCleidBackupDomaine`);
- **locally persisted** as `derivation_backup.json` (re-derivation material).

**Every new `.mgbak` header carries re-derivation material** (the five
`backup_*` fields) so that, with only the system backup private keys, the
domain secret can be recomputed **offline** (D-022) — no KeyMaster needed.

Fail-closed rules:
- `generer_backup_ct` fails when no backup key is registered (D-021).
- A domain with a registered V2 key but **missing** `derivation_backup.json`
  fails backups loudly (can't stamp new files) — fix by resetting the
  registration (`setCleidBackupDomaine {"reset": true}`, or direct mongo
  `$set: {cle_id_backup: null}` on `CoreTopologie/domains`); old files stay
  recoverable because decryption uses the **file header's** `cle_id`, not the
  registration (`backup_domain_migration.md` §4quinquies).
- `backup_key_id` in headers/rows is cross-checked against the provided
  backup private keys at restore (fail closed on mismatch).

Legacy (CA-era) keys: domains registered before V2 (e.g. CoreAccounts
`CoreMaitreDesComptes`, formerly CorePki) keep their legacy `cle_id` and
`cle_dechiffrage` SignatureDomaines path; migration = reset registration so
the next backup derives a fresh V2 secret.

## 4.7 Events & observability

| Event / command | Where | Meaning |
|---|---|---|
| `declencherBackup` (command) | per-domain | trigger backup |
| `commande.global.declencherBackup` | global | trigger all domains |
| `commande.global.restaurerTransactions` | global | trigger restore |
| `commande.global.regenerer` / `commande.global.resetBackup` | global | regenerate domain DB from archives / reset backup state |
| `EvenementRegeneration` (`regeneration`) | 3.protege | progress: `event: start/update/done`, `position`, `stats_backup` |
| `BackupEvent` | per-domain | `{ok, done, domaine, err, version}` |
| `getNombreTransactions` (requete) | CoreTopologie/global | redo-log size telemetry |

## 4.8 Current state & gotchas (Dec 2026)

- `backup.rs`/`transactions.rs` (classic) are still what production services
  run; `backup_v2.rs` is the two-layer-model implementation; the **v3
  impls** (`DomainBackupServiceImpl` etc.) are the refactored target used by
  migrated services (CoreTopologie, MaitreDesCles, CorePki, CoreAccounts,
  Documents, FileManager, SenseursPassifs — all migrated per
  `backup_domain_migration.md` §3 checklist).
- Legacy `common_rust/src/backup.rs` module: no consumers — cleanup candidate.
- Redo-log cursor cap 10 000 during restore — deferred fix.
- Runtime `process_transaction` has no transient-retry yet (restore path
  does) — deferred (`restore_fixes.md` §4 item 2).
- Backup-key rotation tooling: deferred (D-025 non-goal).
- Mongo dumps (`var/backup/mongo/*.archive.gz`) and `etc/` dumps are separate
  operational backups (`bin/backup/millegrilles_mongo_backup.sh`,
  `millegrilles_etc_backup.sh`), complementary to the transactional system.