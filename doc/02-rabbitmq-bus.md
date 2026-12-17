# 2. RabbitMQ Bus

The bus is the backbone of MilleGrilles: every inter-service communication is
a **signed message** published on RabbitMQ. The bus itself is *not* trusted
with confidentiality or authenticity — messages carry their own signature and
encryption (see [message-format.md](03-message-format.md),
[cryptography.md](05-cryptography.md)).

> Sources: `millegrilles.messages.python/millegrilles_messages/pika/PikaModule.py`,
> `.../messages/MessagesModule.py`, `.../bus/*`,
> `millegrilles_common_rust/src/recepteur_messages.rs`,
> `generateurs_messages.rs`, `v3/impls/rabbitmq_*.rs`,
> `environment_dev1/etc/compose/coremodules/mq.yml`,
> `integration_harness/README.md`.

## 2.1 Connection

- Broker: RabbitMQ 4.x, TLS on port **5673** (AMQPS). In dev1 the middleware
  runs in Docker; `MQ_HOSTNAME`/`MQ_PORT` env vars configure clients
  (`config.env`, `MG_MQ_HOST` in compose).
- **Authentication = mutual TLS with X.509 certificates**
  (`pika.credentials.ExternalCredentials`): the client presents its service
  certificate; RabbitMQ maps it to a user. No username/password.
- **Virtual host = the IDMG** of the MilleGrille
  (`PikaModule._connect`: `virtual_host=idmg` from the service certificate).
  One vhost per MG isolates instances.
- Connection parameters (`ConfigurationPika` / `ParamsEnvironnement.py`):
  `connection_attempts`, `retry_delay`, `heartbeat`,
  `blocked_connection_timeout`; the Python runtime reconnects in a maintenance
  loop (`MessagesModule.entretien`).

## 2.2 Exchanges & security zones

Exchanges are named after the security zones and are declared **durable** by
services at startup (`PikaModule.on_channel_open` → `exchange_declare`):

| Exchange | Zone | Notes |
|---|---|---|
| `1.public` | public | Public endpoints (filehost, filecontroler) — no private data, no log-in (architecture doc §1.3). |
| `2.prive` | private | User-facing private apps (media, stream, private_apps); web log-ins, data decryption. |
| `3.protege` | protected | Core services (most internal RPC). **The RabbitMQ broker itself runs only on the `3.protege` instance** — the default/basic deployment has only that instance. |
| `4.secure` | secure | Highest tier: no open ports, outbound connections only. |

- **The broker lives only on the `3.protege` instance** of a MilleGrille;
  instances/applications in other zones connect to it as AMQPS clients.

- A message is published on one or more of these exchanges
  (`RoutageMessageAction.exchanges`, Python `exchanges=` parameter).
- Services only receive what their certificate's **exchanges extension**
  (OID 1.2.3.4.0) allows; zone separation is reinforced by the middleware
  node split (`node-public/prive/protege/secure.yml`) and vhost ACLs.
- Exchange type: services declare them without specifying a type argument in
  the Python runtime (`ex.type_exchange` from `ExchangeConfiguration`); in
  practice they behave as **topic** exchanges (routing-key patterns with
  dots). The v3 Rust consumer declares queues and binds explicit routing keys
  (`v3/impls/rabbitmq_consumer.rs`).

## 2.3 Routing keys

Action messages use dot-separated routing keys:

```
<kind> . <domaine> [. <partition>] . <action>
```

- `kind` ∈ {`requete`, `commande`, `evenement`, `transaction`} (first segment
  of the routing key identifies the message class; validated in
  `recepteur_messages.traiter_delivery`).
- Built in Python (`MessageProducerFormatteur.executer_requete/executer_commande/
  emettre_evenement/soumettre_transaction`):
  ```python
  rk = ['requete', domaine]
  if partition is not None: rk.append(partition)
  rk.append(action)
  routing_key = '.'.join(rk)
  ```
- Rust builds the same via `RoutageMessageAction` + dispatcher
  (`v3/impls/rabbitmq_dispatcher.rs`: `concatenate_routing_key_action_message`).
- The message body **also** carries `routage: {domaine, action, partition,
  user_id}` — receivers cross-check routing key vs body (missing domaine or
  action ⇒ message skipped).
- Reserved routing keys:
  - `requete.certificat.<fingerprint>` — certificate exchange queue
    (see §2.6).
  - Global events: `evenement.global.cedule` (ceduleur heartbeat),
    `commande.global.declencherBackup`, `commande.global.restaurerTransactions`,
    `commande.global.regenerer`, `commande.global.resetBackup`
    (`millegrilles_common_rust/src/constantes.rs`).

### Message classes (bus semantics)

| Class | Kind | Semantics |
|---|---|---|
| `requete` (request) | 1 | RPC read; **always** expects a reply (timeout default 15 s). |
| `commande` (command) | 2 | RPC operation; reply expected unless fire-and-forget (`nowait`). |
| `transaction` | 3 | State change; persisted in the sender's/receiver's redo-log, applied idempotently, archived (§ transactions doc). May be fire-and-forget. |
| `evenement` (event) | 5 | Fire-and-forget notification; no reply. |
| Response | 4 / 6 | Replies (plain / encrypted), published on the reply queue. |

## 2.4 Queues, bindings, QoS

- **Reply queues**: each service gets an **exclusive, auto-named** queue
  (server-generated, `exclusive=True`, non-durable) used as `reply_to` for
  requests it issues. Python default TTL on exclusive queues: 1 h
  (`x-message-ttl=3_600_000`). The Rust v3 consumer declares
  `QueueDeclareOptions` with exclusive/auto-delete for reply queues.
- **Service queues**: named queues (e.g. `MaitreDesCles/dechiffrage`) bound to
  routing keys on the relevant exchanges; declared durable when
  `RessourcesConsommation.durable=True` (default `False`, `prefetch_count=1`).
- Bindings are registered at startup (`queue_bind` per routing key);
  `ajouter_routing_key`/`retirer_routing_key` allow dynamic rebinding
  (`PikaModuleConsumer`).
- **QoS**: `basic_qos(prefetch_count=…)`; Python default prefetch is 1.
- **Ack/nack**: manual ack after processing (`basic_ack`); messages received
  while not consuming are nacked; consumer errors mark the channel (`erreur_channel`)
  and trigger reconnection. Delivery mode is **1 (non-persistent)** at the
  AMQP layer — persistence/durability is the application's job via the
  transaction mechanism (a bus message is a *carrier*, the redo-log is the
  source of truth).
- Publishing uses `mandatory=True` (returns unrouted messages instead of
  dropping them silently).

## 2.5 Request/response RPC

Python (`MessageProducer.emettre_attendre`):

1. Generate `correlation_id` — `"<n>/<uuid4>"` (counter + uuid to avoid
   same-second collisions).
2. Register a `CorrelationReponse` waiter on the reply consumer (bounded by a
   semaphore of concurrent pending requests).
3. Publish with AMQP properties `reply_to=<reply queue>`,
   `correlation_id=<id>`.
4. Await the response (`TimeoutError` after `timeout`, default 15 s;
   `CONST_WAIT_REPLY_DEFAULT = 15`). Streaming responses supported
   (`emettre_stream`): multiple replies correlated by the same id, finished by
   an `attachements.streaming` flag absence.

Rust side (`GenerateurMessagesImpl::emettre_message_millegrille`):
`RoutageMessageAction` carries `reply_to`/`correlation_id`; responses are
matched by `RoutageMessageReponse { reply_to, correlation_id }`.

Receiving a reply: `traiter_delivery` detects `exchange == ""` (default
exchange = reply queue delivery) and wraps it as
`TypeMessageIn::Reponse(RoutageMessageReponse)`.

**Errors**: services answer with a standard envelope
`{ok: bool, code?: int, message?: str, err?: str}`
(`ReponseMessage` in `formatteur_messages.rs`; `ReponseCommande` in
`messages_generiques.rs`). Duplicate transactions get `code: 1001`
("Transaction dupliquee").

## 2.6 Certificate exchange (PKI bootstrap on the bus)

Unknown sender certificates are resolved dynamically:

- Queue `requete.certificat.<fingerprint>` (per certificate fingerprint):
  a service that receives a message signed by an unknown cert publishes a
  request on that rk; the holder of the cert answers with its PEM chain
  (`repondre_certificat`, `MiddleWareMessage` hooks; Python
  `ValidateurCertificatRedis` + `set_producer_messages` wiring).
- Certificates are cached in **Redis** (`RedisDao::save_certificat/get_certificat`,
  Python `ValidateurCertificatRedis`, fallback `ValidateurCertificatCache`).
- Maitre des clés certificate: `certMaitreDesCles` request/event
  (`REQUETE_CERT_MAITREDESCLES`).
- `millegrille` (root CA) PEM can be attached to messages (`millegrille`
  field, `ajouter_ca` flag in `RoutageMessageAction`) so cross-instance
  validation can check the IDMG.

## 2.7 Python bus runtime layout

`millegrilles_messages` (pip package, used by all Python services):

| Module | Role |
|---|---|
| `pika/PikaModule.py` | `PikaModule` (connection/channel/exchange lifecycle), `PikaModuleConsumer` (queue decl, bindings, qos, consume, ack), `PikaModuleProducer` (publish). |
| `messages/MessagesModule.py` | `MessagesModule` (tasks: entretien/reconnect, producer, consumers), `MessageProducerFormatteur` (signing + `executer_requete/commande/evenement`, `soumettre_transaction`, `repondre`, `repondre_chiffre`), `CorrelationReponse`, `RessourcesConsommation` (queue config), `ExchangeConfiguration`. |
| `messages/FormatteurMessages.py` | `FormatteurMessageMilleGrilles` — builds/signs/encrypts envelopes. |
| `messages/ValidateurMessage.py` | hash + signature + certificate validation. |
| `messages/ValidateurCertificats.py` | Redis-backed cert cache/validator. |
| `messages/MessagesThread.py` | `MessagesThread` — thread wrapper used by the harness and services. |
| `bus/*` | Newer bus abstraction (`BusContext`, `PikaBusConnection`, `PikaQueue`, `PikaMessageProducer`, `BusConfiguration`) — migration target for some services. |
| `bus/BusConfiguration.py` | `MilleGrillesBusConfiguration`: loads cert/key/CA/xkey/pqckey paths + MQ/Redis env; validates cert↔CA IDMG match. |

Key env vars (`Constantes.py`): `MQ_HOSTNAME`, `MQ_PORT`, `CA_PEM`,
`CERT_PEM`, `KEY_PEM`, `XKEY_PEM`, `PQCKEY_PEM`, `REDIS_HOSTNAME/PORT/USERNAME/
PASSWORD_PATH`, `DEV`.

The X-Key/ML-KEM private keys are resolved by convention next to the signing
key (`resoudre_chemin_xkey`: `<stem>.xkey.pem`, Docker `/run/secrets/xkey.pem`;
`resoudre_chemin_pqckey`: `<stem>.mlkem.pem`, `/run/secrets/mlkem.pem`).

## 2.8 Rust bus runtime

`millegrilles_common_rust`:

| Module | Role |
|---|---|
| `rabbitmq_dao.rs` | `RabbitMqExecutor`, connection setup (lapin), `TypeMessageOut` enum. |
| `generateur_messages.rs` | `GenerateurMessages` trait + impl: build/sign/publish messages, `RoutageMessageAction(+Builder)`, `RoutageMessageReponse`, reply correlation handling. |
| `recepteur_messages.rs` | `traiter_delivery`: parse envelope → verify signature → classify (reply vs requete/commande/evenement/transaction) → validate certificate → `MessageValide`. |
| `formatteur_messages.rs` | `FormatteurMessage` trait: `build_message_action[_chiffre]`, `build_reponse[_chiffree]`, `reponse_ok/reponse_err`. |
| `middleware.rs` | `Middleware` traits, cert loading/caching, transaction save/process helpers, presence emission. |
| `v3/impls/rabbitmq_{connection,consumer,dispatcher,registry}.rs` | v3 refactor: registry of consumers, dispatcher by kind/routing key, dedicated channels for responses (`basic_qos(1)`). |

Receive pipeline (`traiter_delivery`):

1. Parse delivery bytes into `MessageMilleGrillesBufferDefault`.
2. `verifier_signature()` — recompute BLAKE2s-256 id, check `id` matches,
   verify Ed25519 signature over the id digest.
3. Classify: empty exchange ⇒ response; else first routing-key segment ⇒
   requete/commande/evenement/transaction; body `routage` must carry domaine
   + action.
4. `valider_certificat_message` — cert chain validation (Redis cache or
   `requete.certificat.*` fetch), IDMG check.
5. Produce `TypeMessage::Valide(MessageValide { message, type_message,
   certificat })` for the service dispatcher (`aiguillage`).

## 2.9 Operational notes

- **mqadmin** app: RabbitMQ management UI (3.protege).
- Harness connectivity for debugging: `integration_harness/harness.py`
  (connects with `secrets/manager.pem`; see [integration-e2e.md](07-integration-e2e.md)).
- Zone routing examples (from code):
  - backup consignation lookup: `CoreTopologie.getFilehostForInstance` on
    `1.public`;
  - backup key registration: `CoreTopologie.getCleidBackupDomaine` on
    `3.protege`;
  - KeyMaster decrypt: `MaitreDesCles.dechiffrageV2` on `3.protege`;
  - backup trigger: `declencherBackup` (command) / global
    `commande.global.declencherBackup`.