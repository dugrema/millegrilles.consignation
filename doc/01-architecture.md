# 1. System Architecture & Components

> Sources: `environment_dev1/etc/compose/**` (deployment definitions),
> `environment_dev1/etc/installed_applications.json`, service repos in
> `x25519_refact2026/`, `millegrilles.instance.python/doc/ApplicationManagementDesign.md`,
> `millegrilles.midcompte.python/AGENTS.md`.

## 1.1 Hierarchy: MilleGrille → instance → applications

```
MilleGrille (MG)  — the system, one root CA (etc/millegrille.pem), IDMG = base58 id
└── Instances (servers) — one UUID each (= INSTANCE_ID, = CN of service certificates)
    ├── Middleware stack (rabbitmq, mongo, redis, nginx, webauth, midcompte, ceduleur, …)
    └── Applications (installed from catalogue, run as Docker services or systemd units)
```

- A MG can span several instances placed in different **security zones**
  (§1.3). A basic system is a single `3.protege` instance holding everything
  (bus, mongo, core apps, coup d'oeil); in larger deployments other
  applications — including mongo — can be moved to instances in other zones.
  The RabbitMQ bus lives **only** on the `3.protege` instance.
- Core identifiers:
  - **IDMG** — MG identifier (~51 chars base58). Also the RabbitMQ **vhost**
    name and the MongoDB database name for the instance.
  - **INSTANCE_ID** — instance UUID v4, CN of service certificates
    (`config.env: INSTANCE_ID`).
  - **Domaine** — functional/data namespace owned by a service (see §1.4 and
    [database.md](06-database.md)).

## 1.2 Runtime layout (`MILLEGRILLES_ROOT`)

`config.env` defines the root (default `/home/mathieu/tas/dev/millegrilles/dev1`
in dev; `/opt/millegrilles` in production-like setups). Layout:

```
MILLEGRILLES_ROOT/
├── config.env              # INSTANCE_ID, INSTANCE_NAME, INSTANCE_DOMAIN, MILLEGRILLES_ROOT,
│                           # MANAGER_URL, CERTISSUER_URL, REDIS_URL, SECURITE, IDMG, MG_CLE_ALGO_CLASSIQUE…
├── bin/                    # activate.sh, manage_apps.py, mongo_shell.sh, redis_shell.sh,
│                           # install/ setup scripts, backup/ restore scripts, x509/ cert tooling, dev/
├── etc/
│   ├── compose/            # deployment definitions (see §1.5)
│   ├── fiche.json          # signed public "fiche" of the instance (topology export)
│   ├── installed_applications.json   # local app catalogue (name → version, zone, labels, web paths)
│   ├── millegrille.pem     # MG root CA certificate (PEM)
│   └── nginx/              # nginx configuration tree
├── secrets/                # per-service TLS material (see cryptography.md §5)
│   ├── <service>.pem       # combined private key + leaf + intermediate chain
│   ├── <service>.xkey.pem  # separate X25519/X448 encryption key (V2, OID 1.2.3.4.7)
│   ├── backup_key_x448*.pem, backup_key_mlkem1024*.pem   # system backup keys (encrypted at rest)
│   ├── certissuer/         # intermediate CA material per IDMG
│   └── *.txt               # passwords (redis.txt, mongo.txt, mqadmin.txt, …)
├── var/
│   ├── mongo/              # MongoDB datafiles
│   ├── mq/                 # RabbitMQ data (mnesia)
│   ├── backup/domains/     # .mgbak archives per domain (mounted into services as
│   │                       #   /var/opt/millegrilles/archives) + derivation_backup.json
│   ├── backup/etc, backup/mongo  # periodic etc/ and mongo dumps (.archive.gz)
│   ├── filehost/, filecontroler/ # file storage
│   ├── staging/            # media/, streaming/ staging areas
│   ├── nginx/, solr/, ollama/
└── venv/                   # Python virtualenv (millegrilles_messages, millegrilles_instance)
```

## 1.3 Security zones (sécurité)

Four trust tiers, each mapped to a RabbitMQ exchange of the same name. The
zone of an instance determines **which applications may run there** and
**what the instance exposes**.

| Zone | Name | Properties |
|---|---|---|
| 1 | `1.public` | **No private data, no log-in needed.** Open ports allowed (public endpoints). Rule: nothing private may exist on such an instance. |
| 2 | `2.prive` | Supports **web log-ins**, open ports, and **decrypting data** (e.g. the stream application). |
| 3 | `3.protege` | Same capabilities as 2.prive (web log-ins, open ports, decryption), **plus it hosts the infrastructure**: the RabbitMQ bus lives only here, and currently Coup d'oeuil too. This is the **default instance type**. |
| 4 | `4.secure` | The most secure tier: **no open ports** — the instance only connects outwards. (In practice such instances usually have port 22 for SSH consoles, but that is curtailed with firewall rules.) |

### Deployment topology

- **A basic, simple system has only one instance, of type `3.protege`** (the
  default). It is the only place where the RabbitMQ bus exists, and it runs
  the core stack (mongo, core Rust apps, coup d'oeil).
- Other applications — **including MongoDB** — can be **moved to other
  instance types** depending on their security level.
- **Rust core apps and MongoDB are level 3/4**: they may only live on
  `3.protege` or `4.secure` instances.
- **Media and web apps** may live on `2.prive`, and sometimes on `1.public`
  (e.g. filehost, filecontroler).
- A larger MG therefore spans several instances, one per zone in use; each
  instance connects to the `3.protege` bus over AMQPS.

### Enforcement

- A certificate's **exchanges extension** (OID `1.2.3.4.0`) lists the zones its
  service may use (compose label `x-millegrilles-certificat.roles/exchanges`,
  e.g. coretopology: `[4.secure, 3.protege, 2.prive, 1.public]`).
- `RoutageMessageAction::builder(domaine, action, vec![Securite::L3Protege])`
  in Rust and `exchanges=` in Python select where a message is published;
  `Securite` enum: `L1Public..L4Secure`
  (`millegrilles_cryptographie/src/securite.rs`).
- Zone separation is enforced by **middleware node variants**: the compose
  `middleware/node-<zone>.yml` files include different core modules:
  - `node-public.yml`: redis + webauth only
  - `node-prive.yml`: redis + webauth
  - `node-protege.yml`: redis + **mq + mongo** + midcompte + ceduleur + webauth
  - `node-secure.yml`: redis only
- nginx runs per-zone "nodes" (`etc/nginx/`), routing `/filehost`,
  `/stream`, `/mongoexpress`, etc. to services; client-certificate (mTLS)
  endpoints for apps.

## 1.4 Components

### Middleware (coremodules)

| Component | Image / stack | Role |
|---|---|---|
| **mq** | `rabbitmq:4.4.1-management-alpine` | The message bus. TLS mutual auth, one vhost per IDMG. Runs **only on `3.protege` instances**. See [rabbitmq-bus.md](02-rabbitmq-bus.md). |
| **mongo** | `mongo:8.2.6` | State store. Single DB per instance (IDMG), flat `Domaine/collection` names. Level 3/4 (like the Rust core apps): may live on `3.protege` or `4.secure` instances. See [database.md](06-database.md). |
| **redis** | `redis:8.10.0-alpine` | Certificate cache + KeyMaster key cache + session-ish state. TLS (`rediss://`), password in `secrets/redis.txt`. |
| **nginx** | `nginx:1.31.11` | Reverse proxy / TLS termination per zone node; serves web apps. |
| **webauth** | `webauth_rust` (Rust) | Web authentication: login flows, JWT session issuance/verification for web apps (`src/flow/auth.rs`, `session.rs`, `verify.rs`). Session artifacts in `secrets/webauthsession.txt`, `millegrilleswebapisession.txt`. |
| **midcompte** | `midcompte_python` (Python monorepo `millegrilles.midcompte.python`) | Multiple Python apps in one image: **midcompte** (user account management), **certissuer** (certificate issuance service — signs service/user certs over HTTP, `CERTISSUER_URL=http://localhost:2080`), **ceduleur** (time/heartbeat service emitting `cedule` events; domain `evenement.global.cedule`), **relaiweb**, **solr**, **streaming**. |
| **certissuer** | (same monorepo) | Issues X.509 certs for the instance; intermediate CA material under `secrets/certissuer/<IDMG>/signing.pem`. |

### Core applications (Rust unless noted)

| App | Domain(s) owned | Role |
|---|---|---|
| **coretopology** | `CoreTopologie` | System configuration & telemetry: instance registry, `ficheMillegrille`/`fichePublique`/`ficheSysteme` distribution, application status, **filehost registry** (`getFilehostForInstance` — used as backup consignation target), **backup-key registration** (`getCleidBackupDomaine` / `setCleidBackupDomaine`), domain presence. Repo: `millegrilles_coretopology_rust`. |
| **corepki** | `CorePki` | X.509 certificate manager: certificate store (`CorePki/certificates`), certificate transactions, backup of certs via `certificat` command. Repo: `millegrilles_corepki_rust`. |
| **coreaccounts** | `CoreMaitreDesComptes` | Accounts manager: users, keys (Ed25519/X-Key), WebAuthn/TOTP registration, delegations. Transactional. Repo: `millegrilles_coreaccounts_rust`. |
| **maitredescles** | `MaitreDesCles` | **KeyMaster**: wraps/unwraps domain keys, Ksym storage, key registration transactions, backup/restore of key material. Modes: `CA_partition` (default; one per MG), `partition`, `sqlite`; `DESACTIVER_DECHIFFRAGE=1` makes it a live key backup (answers sync but no client decrypt requests). Repo: `millegrilles_maitredescles`. |
| **filemanager** | `GrosFichiers` | File manager backend: collections/fichiers/versions metadata (the "big files" domain). Repo: `millegrilles_filemanager_rust`. |
| **documents** | `Documents` | Documents domain service (encrypted document metadata). Repo: `millegrilles_documents`. |
| **senseurspassifs** | `SenseursPassifs` | Passive sensors / IoT device registry + readings. Repos: `millegrilles_senseurspassifs` (Rust), `millegrilles.senseurspassifs.python`. |
| **webapiprotege** | — | Portal authentication + Web API for the 3.protege zone (HTTP/WS API in front of the bus). |

### File & media stack

| App | Zone | Role |
|---|---|---|
| **filehost** | 1.public | File host: stores client files for the MG; also the **consignation** target for `.mgbak` archives. Repo: `millegrilles.filehost.python`. |
| **filecontroler** | — (may be `1.public`) | Manages all filehosts of the MG (primary election: `CoreTopologie/filehostingConfiguration`, `filecontroler.primary`). Repo: `millegrilles.filecontroler.python`. |
| **media** (`media_1cpu`) | 2.prive | Media handler/converter. |
| **stream** | 2.prive | Media streamer. |

### Frontends

| App | Tech | Role |
|---|---|---|
| **coupdoeil2** (Coup d'oeuil) | React (`millegrilles.coupdoeil.react`) | Administration console: configure instance, install applications, key management (Maitre des clés bootstrap), telemetry. |
| **private_apps** | React (`millegrilles.private_apps.react`) | User-facing private apps: collections, file manager, (aichat and senseurs passifs are **obsolete** per decision D-036). Uses IndexedDB (`MillegrillesIdb.ts`) for local crypto. |
| **webapiprotege** portal | TS | User portal + authentication. |
| **millesens** | TS (`millegrilles.millesens.typescript`) | Sensor frontend. |
| **authentication** | TS (`millegrilles.authentication.typescript`) | Shared browser authentication library (webauth client). |

### Support services

| App | Role |
|---|---|
| **mongoexpress** | Mongo web client (3.protege, admin). |
| **mqadmin** | RabbitMQ admin UI. |
| **ollama_relai** | Relay to Ollama LLM backend (`var/ollama`). |
| **solr_relai** | Relay to Solr search. |

### Node manager (not a bus service)

`millegrilles.instance.python` — scripts + Python module that installs and
manages a MilleGrilles node: `install.sh`, systemd templates
(`etc/compose/systemd/`: middleware, nginx, manager, backup timer,
certs_updater…), app management (`bin/manage_apps.py`), backup/restore scripts
(`bin/backup/`), x509 tooling (`bin/x509/`). Supports both Docker (Swarm/compose)
and systemd deployments.

## 1.5 Deployment model

### Docker compose (current primary)

- Definitions under `etc/compose/`:
  - `applications.yml` — project `${INSTANCE_NAME}-applications`, includes
    `applications/<app>.yml` for each installed app.
  - `applications/*.yml` — one service definition per app. Notable convention
    (from `coretopology.yml`):
    ```yaml
    x-millegrilles-certificat:
      roles: [topology, core]
      exchanges: [4.secure, 3.protege, 2.prive, 1.public]
      domaines: [CoreTopologie]
    ```
    This metadata drives certificate generation/issuance for the service.
  - `coremodules/*.yml` — middleware (mq, mongo, redis, nginx, webauth,
    midcompte, ceduleur, certissuer).
  - `middleware/node-<zone>.yml` — zone-specific middleware stacks.
  - `include/` — shared networks (`app_net.yml`), configs, service deps.
- Service env conventions: `MG_MQ_HOST`, `MG_MQ_PORT=5673`, `MG_MONGO_HOST`,
  `MG_REDIS_URL=rediss://client_rust@redis:6379#insecure`,
  `MG_REDIS_PASSWORD_FILE`, `KEYFILE=/run/secrets/key_cert.pem`,
  `XKEYFILE=/run/secrets/xkey.pem`, `CAFILE=/run/secrets/millegrille.cert.pem`,
  `RUST_LOG=error,millegrilles_common_rust=warn,<crate>=info`.
- Secrets are mounted as Docker secrets/configs from `MILLEGRILLES_ROOT/secrets`.
- Services that produce backups mount
  `${MILLEGRILLES_ROOT}/var/backup/domains:/var/opt/millegrilles/archives`
  (see [transactions-backup.md](04-transactions-backup.md)).
- Images come from a Nexus registry
  (`nexus.maple.maceroc.com/docker_millegrilles/millegrilles/...`), built by
  Jenkins (`jenkins.groovy` / `doc/jenkins_pipeline.groovy` in each repo).

### systemd (alternative)

`etc/compose/systemd/*.template` units: `middleware_protege`,
`middleware_secure`, `middleware_satellite`, `nginx_public`, `manager`,
`applications`, `backup` (timer), `certs_updater` (timer),
`webcert_update` (path). `bin/install/setup_systemd_*.sh` install them.

### Application management

Design doc: `millegrilles.instance.python/doc/ApplicationManagementDesign.md`.

- **Packages**: `.tar.gz` with `metadata.json` (required: name, version,
  labels), optional `docker-compose.yml` (→ `etc/compose/applications/<name>.yml`
  + included in `applications.yml`), `nginx/` (→ `etc/nginx/applications/`),
  `files/` (→ `var/nginx/html/applications/<path>`).
- **Remote catalogue**: `https://libs.millegrilles.com/archives/{dev|test|stable}.json`
  (url + version + sha256 + labels).
- **Local catalogue**: `etc/installed_applications.json`.
- **CLI**: `bin/manage_apps.py install|uninstall|list|list-installed`
  (downloads, verifies hash, configures nginx/compose, reloads nginx).
- **Versioning**: `YYYY.MINOR.BUILD` (e.g. `2026.9.43`), aligned across image
  tags and catalogue entries.
- Web links for users come from `metadata.json: portal[]` (path/port/url,
  `admin` flag); fiches advertise apps too (`applicationsV2` in
  `etc/fiche.json`).

## 1.6 Identity & certificates (summary)

Full detail in [cryptography.md](05-cryptography.md#53-x509-identities).

- Each service has `secrets/<service>.pem` = combined **private key + leaf +
  intermediate** chain, signed by the instance intermediate CA under the MG
  root CA (`etc/millegrille.pem`).
- Cert extensions carry the service's bus identity:
  - `1.2.3.4.0` exchanges (zones), `1.2.3.4.1` roles (`core`, `topology`,
    `backup`, `usager`, `ceduleur`, `maitredescles`, `manager`, `instance`),
    `1.2.3.4.2` domaines, `1.2.3.4.3` userid,
    `1.2.3.4.4` delegation globale (`proprietaire`), `1.2.3.4.5/.6` domain
    delegations,
    `1.2.3.4.7` **X-Key** (classical encryption key), `1.2.3.4.8` **X-PQC-Key**
    (ML-KEM).
- RabbitMQ authenticates by certificate (ExternalCredentials); the vhost is
  the IDMG; zone/exchange access is controlled by cert extensions + vhost ACLs.
- The **manager** certificate (`secrets/manager.pem`) is the operator/admin
  identity (used by the harness); the **proprietaire** delegation marks the
  owner account.

## 1.7 Code layout per language

| Language | Libraries | Services |
|---|---|---|
| **Rust** | `millegrilles_common_rust` (bus/transactions/backup/mongo), `millegrilles_cryptographie` (crypto, no_std capable) | coretopology, corepki, coreaccounts, maitredescles, filemanager, documents, webauth, senseurspassifs |
| **Python 3.13** | `millegrilles_messages` (bus runtime, message format, certs, chiffrage), `millegrilles_instance` | midcompte monorepo (certissuer, ceduleur, …), filehost, filecontroler, senseurspassifs, instance manager |
| **TypeScript** | `millegrilles.cryptographie.ts` (browser crypto), `millegrilles.authentication.typescript`, `millegrilles.reactdeps.typescript` | coupdoeil, private_apps, millesens, webapiprotege frontend |

Rust services share a common pattern: `main.rs` → `state.rs` (AppContext) →
`flow/` (app_service, commands, requests, transactions, backup, restore,
presence, maintenance) → `external/` (mongo, mq). A **v3 refactor**
(`millegrilles_common_rust/src/v3/`: traits + impls + facades, composition
root POC) is in progress to modularize messaging/security/encryption/backup;
production services still run the classic `Middleware`/`GenerateurMessages`
pattern (see `v3/composition_root_poc.rs` for the target shape).