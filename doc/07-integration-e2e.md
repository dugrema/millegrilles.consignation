# 7. Integration: Runtime Environment & E2E Testing

This document covers how to bring up a MilleGrilles instance for development,
how to exercise features end-to-end against the live bus, and the tooling used
for validation.

> Sources: `encryption_algos/environment_dev1/` and `integration_dev1/` (live
> dev instances), `integration_harness/` (bus test harness),
> `x25519_refact2026/docs/phase4_integration_results.md` (worked E2E example),
> `millegrilles.instance.python/` (installer/scripts).

## 7.1 The dev runtime environment

Two sibling workspaces hold live dev instances (same layout, different state):

| Workspace | Contents |
|---|---|
| `encryption_algos/environment_dev1` | Full instance root: compose defs, secrets, `var/` data incl. **real `.mgbak` backups** and `derivation_backup.json`. Newer state. |
| `encryption_algos/integration_dev1` | Second instance root used by the harness/scripts (default `--config` target of `harness.py`). Has `zookeeper_data/` (purpose unexplained — open question; see §7.7). |

### Instance root layout (see architecture doc §1.2)

`config.env` is the single source of environment configuration:

```bash
INSTANCE_NAME=dev1
INSTANCE_DOMAIN=bureau1.maple.maceroc.com
MANAGER_URL=https://localhost:2443
CERTISSUER_URL=http://localhost:2080
SECURITE=3.protege
MG_CLE_ALGO_CLASSIQUE=secp384r1
MILLEGRILLES_ROOT=/home/mathieu/tas/dev/millegrilles/dev1   # (or the workspace path)
IDMG=...
INSTANCE_ID=...
```

Activate the environment (loads `config.env` + Python venv):

```bash
. bin/activate.sh          # exports config.env vars, activates venv/
```

### Starting the middleware

Docker compose stack per zone (`etc/compose/`):

```bash
docker compose -f etc/compose/middleware/node-protege.yml up -d   # mq+mongo+redis+midcompte+ceduleur+webauth
docker compose -f etc/compose/applications.yml up -d              # installed apps
```

(Exact commands vary by instance; `etc/compose/systemd/*.template` units
exist for systemd deployments.)

### Application management

```bash
python bin/manage_apps.py list-installed      # local catalogue (etc/installed_applications.json)
python bin/manage_apps.py install <name>      # from remote catalogue libs.millegrilles.com/archives/{dev|test|stable}.json
python bin/manage_apps.py uninstall <name>
```

Packages are `.tar.gz` with `metadata.json` (+ optional `docker-compose.yml`,
`nginx/`, `files/`). Installed apps get a compose file under
`etc/compose/applications/<name>.yml` and a certificate with the roles/
exchanges/domaines declared in `x-millegrilles-certificat` (design doc:
`millegrilles.instance.python/doc/ApplicationManagementDesign.md`).

## 7.2 The MQ bus test harness

`integration_harness/harness.py` — the primary tool for exercising the bus
without a frontend. It connects with the **manager certificate**
(`secrets/manager.pem`, admin identity) using the `millegrilles_messages`
runtime.

### Usage

```bash
# Interactive REPL
python harness.py
# mg> request CoreTopologie ficheMillegrille '{"idmg":"..."}' 1.public
# mg> command MaitreDesCles dechiffrageV2 '{...}' 3.protege

# Single request/command from CLI
python harness.py --request CoreTopologie ficheMillegrille '{"idmg":"<IDMG>"}' 1.public
python harness.py --command CoreTopologie someAction '{"foo":"bar"}' 3.protege

# As a library
from harness import TestHarness
async with TestHarness(config_path='/path/to/millegrilles_root') as h:
    resp = await h.request('CoreTopologie', 'ficheMillegrille', {'idmg': '...'}, '1.public')
```

Config defaults: reads `integration_dev1/config.env` and `integration_dev1/
secrets/`; override with `--config` / `--secrets`. The harness sets up a
reply queue + correlation handling internally (logs `REQUEST`, `REPLY` lines).

Capabilities: signed requests, commands (with/without reply), events, and
raw (unsigned) send-wait-reply for low-level protocol tests.

### Admin certificate helper

`integration_harness/make_admin_cert.py` issues a dev1 test certificate:
same identity/key/extensions as `manager.pem` **plus** the
`delegation_globale=proprietaire` extension (OID 1.2.3.4.4), signed by the
instance intermediate CA (`secrets/certissuer/<IDMG>/signing.pem`). Used for
testing admin-only requests (e.g. `clesNonDechiffrablesV2`). Output: combined
key+leaf+intermediate PEM in the same layout as `manager.pem`.

### Running a single service outside Docker

`integration_harness/start_service.sh <coretopology|maitredescles>
[--no-build] [--restore ...]` builds the crate from source (branch
`x25519_refact2026`) and runs it with the same env Rustrover uses
(`docs/CoreTopology.env`, `docs/MaitreDesCles.env`). CoreTopologie and
MaitreDesCles are **not** in the Docker dev environment — they run this way.
Prerequisite: dev1 middleware (mq, mongo, redis) running. Extra args are
passed to the binary (e.g. `--backup-x448-path`, `--backup-mlkem-path` for
restore testing).

### Direct DB queries

`integration_harness/mongo_query.sh` — TLS query tool against the instance
Mongo (localhost:27017, instance mongo cert):

```bash
./mongo_query.sh --list CoreTopologie          # list collections by prefix
./mongo_query.sh --count CoreTopologie instances/statusV2
./mongo_query.sh --pretty --limit 5 CoreTopologie/domains
./mongo_query.sh --config /path/to/root <collection>
```

(Instance-root equivalent: `bin/mongo_shell.sh`.)

## 7.3 Worked E2E example (V2 decryption)

`encryption_algos/docs/phase4_integration_results.md` documents the
end-to-end validation of the V2 key-encryption flow (5/5 variants OK). The
pattern it exercises is the canonical E2E recipe for any feature:

1. **Start middleware + service under test** (compose or `start_service.sh`).
2. **Register a key** via the bus: `MaitreDesCles.ajouterCleDomainesV2`
   with a `CleEntreeV2` payload (harness or service).
3. **Issue the operation** under test (e.g. `dechiffrageV2` with different
   recipient cert/key combinations: classical x25519/x448/secp384r1 and
   hybrid + mlkem variants).
4. **Verify replies**: response envelope `{ok: true, ...}`, key correctly
   wrapped for the requester (best-algorithm selection logged server-side).
5. **Check the DB**: `mongo_query.sh` on the relevant collections
   (e.g. `MaitreDesCles/CA/cles` rows: `keyId`, `domaines`,
   `backupKeyId`, `symmetric_ready`).
6. **Check the bus**: harness logs show request/routing/reply; mqadmin UI for
   queue/exchange state.

## 7.4 Backup & restore E2E testing

The dev1 instance has real backup data — the best sandbox for testing the
transaction/backup system (transactions doc §4):

- Archives: `var/backup/domains/<Domaine>/*.mgbak` (+ `derivation_backup.json`).
- Scripts: `bin/backup/` — `restore_<service>.sh` per service,
  `millegrilles_backup.sh`, `millegrilles_mongo_backup.sh/restore.sh`,
  `generate_key.sh`, `change_password.sh` (see README in that directory).
- System backup keys: `secrets/backup_key_x448*.pem`,
  `backup_key_mlkem1024*.pem` (private halves password-encrypted; shared
  password).

Typical restore test:

```bash
# copy backup private keys into the archive volume mount, then:
./bin/backup/restore_coretopology.sh    # passes --backup-x448-path/--backup-mlkem-path,
                                        # prompts password via pty (script -qec)
# verify: service restarts, replays transactions, presence re-emitted;
# check redo-log counts and tracking rows via mongo_query.sh
```

Restore flags of interest: `--noresume` (truncate + full replay),
resume mode skips tracked transactions; empty tracking ⇒ data tables
truncated and restored from scratch (caution: audit per app —
`backup_domain_migration.md` §4bis).

## 7.5 Certificates & identity in the dev env

- `etc/millegrille.pem` — MG root CA.
- `secrets/certissuer/<IDMG>/signing.pem` — instance intermediate CA
  (certissuer service, `CERTISSUER_URL=http://localhost:2080`).
- `secrets/<service>.pem` + `secrets/<service>.xkey.pem` (+ `.mlkem.pem`
  where hybrid) — service identities (cryptography doc §5.3).
- `secrets/manager.pem` — operator/admin identity (harness default).
- X.509 tooling: `bin/x509/` scripts (inspect/issue certs).
- Cert rotation: `certs_updater` systemd timer; `rotationCertificat`
  KeyMaster command.

## 7.6 Validation checklist for a new feature

When adding a feature and validating it E2E:

1. **Unit/integration**: the repo's own tests (Rust `cargo test`, Python
   `pytest` where present; shared crypto vectors across Rust/Python/TS —
   decision D-015).
2. **Bus-level**: harness request/command against the running service
   (check reply envelope `{ok, code, message}`, routing key, exchange).
3. **State-level**: `mongo_query.sh` on the domain collections (data table +
   `transactions` + `transactions_traitees` rows, `_evenements` flags).
4. **Transaction path**: if state-changing, verify dedup (replay the same
   transaction → `code 1001`), then `declencherBackup` and confirm a new
   `.mgbak` appears in `var/backup/domains/<Domaine>/` with the right header
   (type, `cle_id`, V2 `backup_*` fields).
5. **Restore path** (if it touches transactional state): restore into a
   scratch instance and diff collections.
6. **Frontend** (if user-visible): coupdoeil2/private_apps against the dev
   instance; webauth session flows.

## 7.7 Known gaps / open questions

- `zookeeper_data/` directories exist in both dev instance roots; purpose not
  documented in the repos surveyed (possibly legacy Solr/ZK dependency from
  the midcompte monorepo). **Open question.**
- TypeScript hybrid (ML-KEM) decryption not implemented client-side (server
  Rust/Python only) — cryptography doc §5.5.
- Redo-log restore cursor cap (10 000) and runtime transient-retry are
  deferred fixes (`restore_fixes.md` §4).
- Backup-key rotation tooling deferred (D-025 non-goal).
- Dev instance passwords/keys are in `secrets/*.txt` and encrypted PEMs —
  never commit these; the workspaces are read-only references for
  documentation.
