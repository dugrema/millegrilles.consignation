# MilleGrilles — System Documentation

Documentation of the **MilleGrilles** system (millegrilles.com): a self-hosted,
zero-trust platform for secure document, file and media storage, built around
signed/encrypted messaging over RabbitMQ, transactional state, and layered
classical + post-quantum cryptography.

This documentation set is intended to bring an AI agent (or developer) up to
date quickly so it can add features and fix bugs.

> **Language note**: the codebase uses French identifiers throughout
> (`domaine`, `cle`, `chiffrage`, `transaction`, `estampille`, …). Docs are in
> English; French domain terms are kept where they are the canonical names in
> code. See the [glossary](#glossary) below.

## Documents

| # | Document | Contents |
|---|----------|----------|
| 1 | [architecture.md](01-architecture.md) | System components, MilleGrille/instance/service hierarchy, security zones, deployment model, application management |
| 2 | [rabbitmq-bus.md](02-rabbitmq-bus.md) | The MQ bus: connections, exchanges, routing keys, queues, request/response RPC, certificate exchange |
| 3 | [message-format.md](03-message-format.md) | The signed message envelope: fields, kinds, hashing/signature scheme, encryption metadata, examples |
| 4 | [transactions-backup.md](04-transactions-backup.md) | Transactions, the redo-log, `.mgbak` backup archive files, the two-layer backup-key model, restore |
| 5 | [cryptography.md](05-cryptography.md) | Algorithms, key hierarchy, X.509 identity, V2 key entries, MGS4 payload encryption, KeyMaster, PQC migration |
| 6 | [database.md](06-database.md) | MongoDB structure (single IDMG database, per-domain collections), KeyMaster collections, Redis usage |
| 7 | [integration-e2e.md](07-integration-e2e.md) | The dev/integration runtime environment, the test harness, how to run and verify a feature end-to-end |

## The system in 30 seconds

- A **MilleGrille** (MG) is a *system* with its own root CA, identified by an
  **IDMG** (base58 string). An **instance** is a server belonging to a MG,
  identified by a UUID (the CN of its service certificates).
- A basic system is a single **`3.protege` instance** (the default) running
  the middleware stack (RabbitMQ, MongoDB, Redis, nginx, webauth, certissuer)
  plus installed **applications** (Docker services). The RabbitMQ bus lives
  **only** on the `3.protege` instance; in larger deployments other
  applications — including mongo — can be moved to instances in other
  security zones (see architecture doc §1.3).
- Everything communicates over a **RabbitMQ bus** using mutual-TLS X.509
  identities. Every message is **Ed25519-signed**; sensitive payloads are
  **encrypted** per recipient key (now hybrid classical + ML-KEM, "V2").
- State changes are **transactions**: signed `kind=3` messages persisted in a
  per-domain MongoDB collection (the **redo-log**), applied idempotently, then
  archived into encrypted **`.mgbak`** backup files and shipped to a
  **consignation** filehost. Restore = replaying those transactions.
- Domain keys are managed by the **Maitre des clés** (KeyMaster) service and
  protected by a two-layer model: per-domain secrets wrapped with the system
  backup key (X448 + ML-KEM-1024), recoverable offline.

## Source map (where the code lives)

The reference checkout used for this documentation is the
`/mnt/tas/users/mathieu/ai_workspace/x25519_refact2026` workspace (branch
`x25519_refact2026` — the most complete repo set, most recent crypto work).
Other sibling workspaces (`encryption_algos`, `signing_algos`,
`keymaster_ksym_pqc`, `manager_encryption_selection`, `typescript_*`) are
feature branches; the running dev instance data lives in
`encryption_algos/environment_dev1` and `encryption_algos/integration_dev1`.

| Path (relative to a workspace) | What it is |
|---|---|
| `millegrilles_common_rust/` | Rust shared library: bus middleware, transactions, backup v2, domaines, mongo/redis DAOs, v3 service refactor |
| `millegrilles_cryptographie/` | Rust crypto library: message structs, signing, MGS4 cipher, V2 key entries (`cle_entree`), X.509, KEM (`kem`, `ksym`) |
| `millegrilles.messages.python/` | Python bus library (`millegrilles_messages`): Pika runtime, message format/validator, cert envelopes, chiffrage |
| `millegrilles.cryptographie.ts/` | TypeScript crypto library (browser/Node): message struct, cleEntree V2, keymaster client, mgs4 |
| `millegrilles_maitredescles/` | KeyMaster service (Rust) |
| `millegrilles_coretopology_rust/` | CoreTopologie service (Rust) — topology, fiches, filehost registry, backup-key registration |
| `millegrilles_corepki_rust/`, `millegrilles_coreaccounts_rust/`, `millegrilles_filemanager_rust/`, `millegrilles_documents/`, `millegrilles_webauth_rust/`, `millegrilles_senseurspassifs/` | Domain services (Rust) |
| `millegrilles.midcompte.python/` | Python monorepo: midcompte (accounts), certissuer, ceduleur, relaiweb, solr, streaming |
| `millegrilles.filehost.python/`, `millegrilles.filecontroler.python/`, `millegrilles.instance.python/` | File host, file controller, instance/node manager (Python) |
| `millegrilles.coupdoeil.react/`, `millegrilles.private_apps.react/`, `millegrilles.authentication.typescript/`, `millegrilles.millesens.typescript/` | Frontends (React/TS) |
| `integration_harness/` | MQ bus test harness (Python REPL + scripts) |
| `docs/` (in workspaces) | Design docs: `decisions.md` (D-001…D-037), `pqc_design.md`, `backup_domain_migration.md`, `keymaster_*.md`, `restore_fixes.md` — **read these for deep context** |

## Glossary

| Term | Meaning |
|---|---|
| **MilleGrille (MG)** | The whole system; owns a root CA. Identified by **IDMG**. |
| **IDMG** | MilleGrille identifier: ~51-char base58 string derived from the root CA (also the RabbitMQ vhost name). |
| **Instance** | A server/node in a MG. Identified by a UUID v4 (= CN of service certs, `INSTANCE_ID`). |
| **Domaine (domain)** | Data/functional namespace owned by a service: `CoreTopologie`, `CorePki`, `CoreMaitreDesComptes` (accounts), `MaitreDesCles`, `Documents`, `GrosFichiers`, `SenseursPassifs`, … Also a Mongo DB-namespace prefix and a key-access scope. |
| **Sécurité (security zone)** | Trust tier, mapped to a RabbitMQ exchange: `1.public` (no private data, no log-in), `2.prive` (web log-ins, open ports, decryption), `3.protege` (default instance type; hosts the bus and Coup d'oeuil), `4.secure` (no open ports, outbound only). Carried in cert extension OID 1.2.3.4.0. See architecture doc §1.3. |
| **Transaction** | Signed state-change message (kind 3) persisted in the domain's redo-log collection, then archived to `.mgbak`. |
| **Redo-log** | The MongoDB collection holding pending/unarchived transactions (e.g. `MaitreDesCles/CA/redolog`, `<Domaine>/transactions`). |
| **Backup file / `.mgbak`** | Encrypted NDJSON archive of transactions for a domain (incremental `I`, concatenated `C`, final `F`). |
| **Consignation** | Durable off-instance storage: backup archives are uploaded to a filehost ("serveur de consignation"). |
| **Maitre des clés** | KeyMaster service holding/wrapping domain keys and the Ksym. |
| **Ksym** | The KeyMaster's global symmetric key protecting stored key material. |
| **Backup key (system)** | X448 + ML-KEM-1024 hybrid keypair; top layer of the two-layer backup model. `backup_key_id` = base64url(first 16 bytes of BLAKE2s-256(pub)). |
| **Cle de backup (domaine)** | Per-domain 32-byte secret derived from the system backup key; encrypts `.mgbak` content. |
| **X-Key** | Independent classical encryption key in a certificate (extension OID 1.2.3.4.7): x25519/x448/secp384r1/secp521r1. |
| **X-PQC-Key** | ML-KEM public key in a certificate (extension OID 1.2.3.4.8). |
| **V1 / V2** | Key-encryption generations. V1: Ed25519 dual-use ECDH wrap (obsolete). V2: independent X-Key + optional ML-KEM hybrid, structured `clesV2` entries. |
| **MGS4** | MilleGrilles stream cipher format: XChaCha20-Poly1305 secretstream (libsodium), 64 KiB blocks, optional gzip/deflate, BLAKE2b digest. |
| **CleEntreeV2** | Structured V2 key entry: wraps a 32-byte content key for one recipient; `keyId` is an Ed25519 signature binding domains + ephemeral key. |
| **Fiche** | Signed descriptor message (e.g. `ficheMillegrille`, `fichePublique`, `ficheSysteme`) describing an instance/MG. |
| **Ceduleur** | Time service emitting periodic `cedule` events (heartbeat/clock). |
| **Coup d'oeuil** | Admin web UI (React) for managing the instance ("configurer", install apps, key management). |
| **Harness** | `integration_harness/harness.py` — connects to the bus with the manager cert to issue requests/commands. |
| **Manager cert** | `secrets/manager.pem` — admin identity (role `instance`/`manager`) used by operators/harness. |

## Conventions used in these docs

- File paths are relative to a workspace root unless stated otherwise.
- "Current" = branch `x25519_refact2026` state (Dec 2026). Feature work in
  progress is flagged as such (e.g. the `v3/` service refactor, TS hybrid
  decryption not yet implemented).
- Decision records referenced as **D-0xx** are in
  `x25519_refact2026/docs/decisions.md` — they are the authoritative rationale
  for crypto/backup design choices.