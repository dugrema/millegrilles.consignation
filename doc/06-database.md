# 6. Database Structure

## 6.1 MongoDB

- **Version**: `mongo:8.2.6` (Docker, `etc/compose/coremodules/mongo.yml`),
  datafiles under `MILLEGRILLES_ROOT/var/mongo/`.
- **One database per MilleGrille, named after the IDMG**
  (`millegrilles_common_rust/src/mongo_dao.rs`: `db_name = config_pki.get_validateur().idmg()`).
  All domains of one instance share that single database; there is no
  per-domain database.
- **Access**: `MongoDao` trait (`mongo_dao.rs`) — `get_collection(name)`,
  `get_collection_typed::<T>(name)`, plus admin helpers
  (`renameCollection`, session/transaction management). Services construct it
  from the PKI config; Rust services expose it via `AppContext`.
- **Operational access**: `bin/mongo_shell.sh` in the instance root; the
  **mongoexpress** app provides a web client (3.protege zone).
- **Backups**: periodic dumps `var/backup/mongo/*.archive.gz`
  (`bin/backup/millegrilles_mongo_backup.sh` / `..._restore.sh`) — these are
  *operational* dumps, distinct from the transactional `.mgbak` system
  (transactions doc §4). The transactional system is the primary restore path.

### Collection naming

Collections use **flat names with a slash**, encoding the owning domain:

```
<Domaine>/<collection>            e.g. CoreTopologie/domains, Documents/fichiers
<Domaine>/transactions            = redo-log (pending transactions)
<Domaine>/transactions_traitees   = tracking ledger (dedup, processed ids)
```

Domain services create/use their collections via the shared transaction
machinery (`domaines_v2.rs`), which standardizes the
`transactions` + `transactions_traitees` pair and the `_evenements` metadata
(`document_persiste`, `transaction_complete`, `transaction_traitee`,
`backup_flag`, `signature_verifiee`) on transaction rows.

### Standard collections per domain service

| Collection | Purpose |
|---|---|
| `<Domaine>/transactions` | Redo-log: signed transaction envelopes not yet archived. |
| `<Domaine>/transactions_traitees` | Dedup ledger: `{bid_truncated, id, date_traitement, ok}`; unique index on `bid` (first 16 bytes of message id). |
| domain-specific data tables | Application state (e.g. CoreTopologie tables below, FileManager collection/fichiers/versions, CorePki certificates, CoreAccounts users/keys…). |

### CoreTopologie collections (`millegrilles_coretopology_rust/src/external/mongo.rs`)

| Collection | Purpose |
|---|---|
| `CoreTopologie/domains` | Domain registry; includes `cle_id_backup` (registered domain backup key id, §4.6 of transactions doc) and `domains` list per row. |
| `CoreTopologie/instances/configuration` | Instance configuration rows. |
| `CoreTopologie/instances/configuredApplicationsV2` | Per-instance installed application list. |
| `CoreTopologie/instances/statusV2` | Instance/application status telemetry. |
| `CoreTopologie/filehosts` | Filehost registry (used for `getFilehostForInstance` → consignation target). |
| `CoreTopologie/filecontrolers` | Filecontroler registry. |
| `CoreTopologie/filehostingConfiguration` | Filehosting election/config (`filecontroler.primary`). |
| `CoreTopologie/filehostingFuuids` | File fuuid → domain claims. |
| `CoreTopologie/filehostingTransfers` | Filehost transfer queue. |
| `CoreTopologie/filehostingClaims` | Domain claims on fuuids. |
| `CoreTopologie/filehostingVisits` | Filehost visit telemetry. |
| `CoreTopologie/filehostingSyncStatus` | Per-file sync status. |
| `CoreTopologie/configuration/files`, `CoreTopologie/configuration/properties` | Configuration file/property store. |
| `CoreTopologie/backup_keys` | Backup key registry rows. |
| `CoreTopology/redolog`, `CoreTopology/tracking` | CoreTopologie's own transaction redo-log + tracking. |

### KeyMaster (Maitre des clés) collections (`millegrilles_maitredescles/src/constants.rs`)

| Collection | Purpose |
|---|---|
| `MaitreDesCles/CA/cles` | CA key registry: one row per registered key (V1 legacy + V2). Fields include `keyId` (unique business id, index `index_key_id`, structfix D-033), `domaines`, `backup_ct` (CA-generated hybrid backup wrap), `backupKeyId`, `senderEdPub`, `symmetric_ready`, `hachage_bytes`. |
| `MaitreDesCles/cles` | Symmetric/partition keys (Ksym-encrypted XChaCha20Poly1305 rows). |
| `MaitreDesCles/ksym` | Ksym entries: `local` (wrapped with instance X-Key) and `backup` (hybrid wrap for the system backup key). Formerly `MaitreDesCles/configuration`; renamed by migration `flow/migration.rs::renommer_collection_ksym`. |
| `MaitreDesCles/CA/redolog` | KeyMaster transaction redo-log. |
| `MaitreDesCles/CA/tracking` | KeyMaster transaction tracking (dedup). |
| `MaitreDesCles/CA/temp_keysync`, `MaitreDesCles/CA/temp_keysync_done` | Key sync staging (CA partition sync protocol). |
| `MaitreDesCles/CA/keys_missing` | Keys reported missing by clients (event `clesManquantesPartition`). |

### Indexes worth knowing

- `transactions_traitees`: unique index on `bid_truncated` → the dedup guarantee.
- Redo-log collections: index on `id` (`INDEX_REDO_LOG_ID`) and the
  `backup_transactions` hint index used by the backup cursor
  (`transaction_complete=true` + `transaction_traitee` ordering).
- KeyMaster `CA/cles` & `cles`: `index_key_id` (unique), `index_cle_id`,
  `index_hachage_bytes`, `index_symmetric_ready`.

### Transaction row shape

Transaction docs in redo-log collections are the signed envelope mapped to
BSON (`map_msg_to_bson`; `attachements` stripped), i.e. fields `id`, `pubkey`,
`estampille`, `kind`, `contenu`, `routage`, `sig`, `certificat` (+ optional
`millegrille`), plus the `_evenements` metadata sub-document. Typed views:
`TransactionRef` / `TransactionOwned` / `EvenementsTransaction`
(`millegrilles_common_rust/src/db_structs.rs`). See message-format doc §3.

## 6.2 Redis

- **Version**: `redis:8.10.0-alpine`, TLS (`rediss://`), password in
  `secrets/redis.txt`; URL convention
  `MG_REDIS_URL=rediss://client_rust@redis:6379#insecure` +
  `MG_REDIS_PASSWORD_FILE`.
- Roles:
  - **Certificate cache**: `RedisDao::save_certificat/get_certificat`
    (Python: `ValidateurCertificatRedis`) — resolved certificates by
    fingerprint, avoiding repeated `requete.certificat.*` bus fetches.
  - **Key cache** for the KeyMaster path (domain key material cached after
    unwrap; bounded cache, e.g. `MAX_KEYS_CACHE = 30` in the document
    encryption facade).
  - Session-ish state for web flows (webauth session artifacts also live in
    `secrets/*.txt` as files).
- Redis is **not** a source of truth: everything durable is in Mongo or the
  transaction/backup system.

## 6.3 What is NOT in the database

- **Private keys**: never stored in Mongo/Redis. They live in
  `MILLEGRILLES_ROOT/secrets/` (files) and Docker secrets.
- **Backup archives**: `.mgbak` files in `var/backup/domains/<Domaine>/` +
  `derivation_backup.json` (transactions doc §4.3/§4.6).
- **Files**: filehost storage under `var/filehost/` (filecontroler-
  coordinated), referenced by fuuid from the DB.

## 6.4 Quick orientation queries

```bash
# from instance root
./bin/mongo_shell.sh            # connects to the IDMG db
> show collections              # flat "Domaine/collection" names
> db.getCollection("CoreTopologie/domains").findone()
> db.getCollection("Documents/transactions").countDocuments()   # redo-log size
```

Or via the harness/bus: `getNombreTransactions` requete (redo-log telemetry),
`CoreTopologie.getFilehostForInstance` (consignation target).
