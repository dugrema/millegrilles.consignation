# 3. Message Format

Every bus message is a single **JSON object** (the "envelope") that is
BLAKE2s-256 hashed, Ed25519-signed by the sender's service certificate key,
and optionally carries encrypted content. The same format is implemented in
three stacks — Rust (`millegrilles_cryptographie::messages_structs`),
Python (`millegrilles_messages.messages.FormatteurMessages`), TypeScript
(`millegrilles.cryptographie.ts/lib/messageStruct.ts`) — and they are
byte-compatible (shared test vectors, decision D-015).

> Sources:
> - Rust: `millegrilles_cryptographie/src/messages_structs.rs`
>   (`MessageMilleGrillesRef/Owned`, `MessageKind`, `RoutageMessage`,
>   `DechiffrageInterMillegrille`, `HacheurMessage`, `MessageMilleGrillesBuilder`),
>   `millegrilles_common_rust/src/formatteur_messages.rs`
> - Python: `millegrilles_messages/messages/FormatteurMessages.py`,
>   `ValidateurMessage.py`, `Constantes.py`
> - TS: `millegrilles.cryptographie.ts/lib/messageStruct.ts`
> - Live example: `environment_dev1/etc/fiche.json` (a real signed `fichePublique` event)

## 3.1 Envelope fields

```jsonc
{
  "id":         "<hex blake2s-256, 64 chars>",   // message id = hash of the signed input
  "pubkey":     "<hex Ed25519 public key, 64 chars>",  // signer's cert public key
  "estampille": 1797512761,                      // creation time, epoch SECONDS
  "kind":       5,                               // MessageKind, see §3.2
  "contenu":    "{...}",                         // JSON **string** (escaped) — the payload
  "routage": {                                  // present for kinds 1,2,3,5,7,8
    "domaine":  "CoreTopologie",
    "action":   "fichePublique",
    "partition": null,                          // optional
    "user_id":  null                           // optional
  },
  "pre-migration": { ... },                      // kind 7 only (migrated transactions)
  "origine":    "<IDMG>",                        // kind 8 only (inter-MG command)
  "dechiffrage": { ... },                        // kinds 6 (and 8): encrypted content metadata
  "sig":        "<hex Ed25519 signature, 128 chars>",  // signature over the id digest
  "certificat": ["<PEM leaf>", "<PEM intermediate>", ...],  // sender cert chain (≤4)
  "millegrille": "<PEM root CA>",                // optional: MG root certificate
  "attachements": { ... }                        // optional, NOT signed (validate separately)
}
```

Notes:

- `contenu` is always a **JSON-encoded string** (double-serialized). To get
  the payload: unescape the JSON string, then parse it. In Rust this is
  `MessageMilleGrillesRef.contenu()` / `contenu_string()`; in Python
  `json.loads(message['contenu'])`.
- For **encrypted** content (kind 6/8), `contenu` holds base64url (no pad)
  ciphertext instead of JSON.
- `certificat` is optional when the receiver already knows the certificate
  (cache/Redis); otherwise the receiver fetches it via
  `requete.certificat.<fingerprint>` (see bus doc §2.6).
- `estampille` is in **seconds** (Mongo/Rust storage uses epoch-seconds
  serde helpers; `.mgbak` headers use milliseconds).

## 3.2 Message kinds (`MessageKind`)

| Value | Name (Rust/TS) | Meaning |
|---|---|---|
| 0 | `Document` | (legacy/generic document) |
| 1 | `Requete` / Request | RPC request (expects reply) |
| 2 | `Commande` / Command | RPC command (reply or fire-and-forget) |
| 3 | `Transaction` | State change (redo-log, see transactions doc) |
| 4 | `Reponse` / Response | Plain reply |
| 5 | `Evenement` / Event | Fire-and-forget event |
| 6 | `ReponseChiffree` / EncryptedResponse | Reply with encrypted content |
| 7 | `TransactionMigree` / MigratedTransaction | Transaction migrated from another format/MG (has `pre-migration`) |
| 8 | `CommandeInterMillegrille` / EncryptedCommand | Inter-MilleGrille encrypted command (has `origine` + `dechiffrage`) |

TS naming differs slightly (`Request`, `Command`, `Response`, `Event`,
`MigratedTransaction`, `EncryptedCommand`) but values match.

## 3.3 The signed input & message id

The **id** is the hex BLAKE2s-256 digest of a canonical JSON *array*:

```
["<pubkey>", <estampille>, <kind>, "<contenu>" <, <extra fields>...]
```

…serialized compactly (`separators=(',',':')`, `ensure_ascii=False`,
keys sorted — array order is fixed, not sorted). The extra fields depend on
the kind (Rust `HacheurMessage::hacher`, Python `preparer_message`):

| Kind(s) | Signed array |
|---|---|
| 0 Document, 4 Reponse | `[pubkey, estampille, kind, contenu]` |
| 1,2,3,5 (Requete/Commande/Transaction/Evenement) | `[…, routage]` (routage required) |
| 6 ReponseChiffree | `[…, dechiffrage]` (dechiffrage required; **no routage**) |
| 7 TransactionMigree | `[…, routage, pre-migration]` |
| 8 CommandeInterMillegrille | `[…, routage, "origine", dechiffrage]` |

Implementation details that matter for interoperability:

- **Contenu escaping**: the hash uses the contenu with JSON string escaping
  normalized (`JsonUnescapeIter` in Rust; `contenu_escaped` flag). For
  encrypted content the base64 blob is hashed as-is.
- **dechiffrage map ordering**: `cles`/`clesV2` entries are sorted by
  fingerprint before hashing so the digest is deterministic
  (`hacher_dechiffrage`, supports up to 8 entries; ML-KEM entries ~2.4 KB
  base64 each).
- **Floats**: values like `100.0` must serialize as `100` (JS behavior);
  Python has `parse_float` fixes and Rust `map_valeur_recursif` converts
  whole floats to i64 — keep this in mind when constructing payloads.
- **Signature**: Ed25519 over the **32-byte id digest** (not the raw input).
  `sig` = hex of the 64-byte signature; `pubkey` = hex of the 32-byte
  Ed25519 public key. Verification: `verifier_signature()` re-computes the
  digest, checks `id`, then `verifier(pubkey, id_digest, sig)`.

Python signing path:

```python
# FormatteurMessageMilleGrilles.signer_message(kind, message, domaine, action, ...)
message_contenu = json.dumps(message, ensure_ascii=False, sort_keys=True, separators=(',', ':'))
message_hachage = [pubkey, estampille, kind, message_contenu]   # + routage/dechiffrage/...
message_hachage_json = json.dumps(message_hachage, ...)
message_id = blake2s-256(message_hachage_json).hex()
envelope['id'] = message_id
envelope['sig'] = clecert.sign(bytes.fromhex(message_id)).hex()   # SignateurTransactionSimple
```

Rust building path: `MessageMilleGrillesBuilderDefault::new(kind, contenu)`
→ `.routage(..)`, `.signing_key(..)`, `.certificat(..)`, `.origine(..)`,
`.cles_chiffrage(..)` → `.build_into_alloc(&mut buffer)` (signed) or
`.encrypt_into_alloc(&mut buffer, cipher)` (encrypted). Wrappers:
`build_message_action`, `build_reponse`, `build_message_action_chiffre`,
`build_reponse_chiffree` in `formatteur_messages.rs`.

## 3.4 Validation pipeline (receiver side)

1. Parse JSON envelope; recompute the signed-input digest → compare `id`.
2. Verify Ed25519 signature over the id digest with `pubkey`.
3. Validate the certificate chain:
   - inline `certificat` chain, or cache (Redis) lookup by fingerprint, or
     bus fetch `requete.certificat.<fingerprint>`;
   - chain must validate against the MG root CA (`millegrille` field or
     trusted store); IDMG of cert must match the CA's IDMG
     (`verifier_idmg`);
   - Python: `ValidateurMessage.verifier` (raises `ErreurHachage`,
     `PathValidationError`, `InvalidSignature`, `CertificatInconnu`);
     Rust: `ValidateurX509::valider_certificat_message` →
     `ErreurVerification::{HachageInvalide, SignatureInvalide,
     CertificatInconnu, CertificatInvalide, CertificatCaManquant}`.
4. Check cert **extensions** for authorization: exchanges (zone), roles,
   domaines, delegations (see cryptography doc §5.3).
5. Decrypt content if kind 6/8 (§3.5).

The verified result is cached on the message object
(`contenu_valide: (signature_ok, hash_ok)` in Rust).

## 3.5 Encrypted content (kinds 6 & 8) — `dechiffrage`

The `dechiffrage` object describes how to decrypt `contenu`:

```jsonc
{
  "format": "mgs4",                 // stream cipher format (MGS4, see cryptography doc §4)
  "compression": "gzip",            // payload was gzip-compressed before encryption
  "nonce": "<base64url>",           // MGS4 secretstream header/nonce
  "cles":   { "<fingerprint-hex>": "<legacy V1 wrapped-key blob>" },   // legacy map
  "clesV2": {                       // V2 structured entries (preferred)
    "<fingerprint-hex>": { /* CleEntreeV2, see cryptography doc §4.3 */ }
  },
  "signature": {                    // SignatureDomaines over the content key
    "domaines": ["Documents"],
    "version": 1,                   // 0=NonSigne(hash), 1=Ed25519, (2=V2 NonSigne placeholder)
    "ca": "<base64>",
    "signature": "<base64>"
  },
  "hachage": "...", "header": "...", "verification": "..."  // optional/legacy
}
```

Rules (decisions D-026/D-027/D-033):

- The **provenance map is the discriminator**: V2 entries never live in
  `cles`, legacy blobs never in `clesV2`. No JSON-in-string sniffing.
- Receiver picks the entry matching **its own certificate fingerprint**
  (hex of the Ed25519 public key), unwraps the 32-byte content key with the
  matching private key (X-Key X25519/X448/EC for V2; Ed25519 for legacy V1),
  then decrypts: base64url-decode `contenu` → MGS4 decipher → gunzip →
  parse JSON (Rust `MessageMilleGrillesRef.dechiffrer`, Python
  `dechiffrer_reponse`).
- V2 entry `keyId` (Ed25519 signature binding `domaines` + `encPub`) is
  verified against the **sender's message pubkey** — fail closed when the
  sender key is unusable (D-027).
- Hybrid entries (with `pqcEncPub`) require the ML-KEM private key
  (cert extension 1.2.3.4.8); TypeScript currently **refuses** them
  explicitly (server-side Python/Rust support hybrid).
- `SignatureDomaines` binds the content key to the list of `domaines`
  (non-repudiation of the key usage scope).

## 3.6 Payload conventions inside `contenu`

- Requests/commands/events: free-form JSON object; the service contract is
  the `domaine`+`action` pair. Common reply envelope:
  `{ok: bool, code?: int, message?: str, err?: str}`.
- Transactions: the `contenu` is the action payload; the envelope fields
  (id, pubkey, estampille, routage, certificat) are preserved when persisted
  in the redo-log (`TransactionRef`/`TransactionOwned`,
  `millegrilles_common_rust/src/db_structs.rs`).
- `attachements` (optional): out-of-band data (e.g. `streaming: true` for
  streamed replies). **Not covered by the signature** — must be validated
  separately; stripped before transaction persistence.
- Standard actions are constants: `REQUETE_FICHE_MILLEGRILLE =
  "ficheMillegrille"`, `EVENEMENT_PRESENCE_DOMAINE = "presenceDomaine"`,
  `EVENEMENT_REGENERATION = "regeneration"`, KeyMaster actions
  (`dechiffrage`, `dechiffrageV2`, `synchroniserCles`, …) — see
  `millegrilles_common_rust/src/constantes.rs` and each service's
  `constants.rs`.

## 3.7 Worked example

`environment_dev1/etc/fiche.json` is a real captured message (kind 5 event,
`CoreTopologie.fichePublique`):

```jsonc
{
  "id": "711dd13b...822c8a",
  "pubkey": "b4fbe819...0a0a0",
  "estampille": 1797512761,
  "kind": 5,
  "contenu": "{\"applicationsV2\":{...},\"chiffrage\":[[...]],\"ca\":\"...\",\"idmg\":\"zVmj...\",\"instances\":{\"10cffdfe-...\":{\"domaines\":[\"bureau1.maple.maceroc.com\"],\"ports\":{\"wss_mtls\":444,\"http\":80,\"wss\":443,\"amqps\":5673,\"https\":443,\"https_mtls\":444},\"securite\":\"3.protege\"}}}",
  "routage": {"action": "fichePublique", "domaine": "CoreTopologie"},
  "sig": "4998cd9e...570a",
  "certificat": ["-----BEGIN CERTIFICATE-----\n...", "..."],
  "millegrille": "-----BEGIN CERTIFICATE-----\n..."
}
```

The payload advertises installed applications (`applicationsV2`), the MG CA
and per-recipient encryption chains (`chiffrage` — legacy format: lists of
cert PEMs used to wrap keys), and the instance topology (domaines, ports,
securite).

## 3.8 Implementation entry points

| Task | Rust | Python | TypeScript |
|---|---|---|---|
| Build+sign message | `MessageMilleGrillesBuilderDefault` / `build_message_action` | `FormatteurMessageMilleGrilles.signer_message` | `MilleGrillesMessage` (`messageStruct.ts`) |
| Build+encrypt | `.encrypt_into_alloc(&mut buf, CipherMgs4)` / `build_message_action_chiffre` | `.chiffrer_message(cles_chiffrage, kind, …)` | `MilleGrillesMessage` + `chiffrerClesV2` (`selectionneur.ts`) |
| Verify signature | `MessageValidable::verifier_signature` | `ValidateurMessage.verifier` | `verifyMessageSignature` (`ed25519.ts`) |
| Decrypt content | `.dechiffrer::<D>(enveloppe_privee)` | `dechiffrer_reponse` (`chiffrage/DechiffrageUtils`) | `getMgs4Decipher` + `cleEntree.dechiffrerCleSecreteV2` |
| RPC helpers | `GenerateurMessagesImpl` (`transmettre_requete/commande`) | `MessageProducerFormatteur.executer_requete/executer_commande` | — (webapps call via webapi) |