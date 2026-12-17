# 5. Cryptography

MilleGrilles cryptography covers three concerns:

1. **Identity & signing** — X.509 service certificates, Ed25519 message
   signatures (§3 of the message doc).
2. **Content encryption** — MGS4 stream cipher for payloads, with per-recipient
   key wrapping (V1 legacy → **V2** independent encryption keys, hybrid
   classical + ML-KEM).
3. **Key management** — the Maitre des clés (KeyMaster) service, the Ksym, and
   the two-layer backup-key model (transactions doc §4.6).

The system is mid-migration to a **post-quantum (PQC) V2** scheme. The
authoritative design/decision records are
`x25519_refact2026/docs/pqc_design.md`, `decisions.md` (D-001…D-037),
`asymmetric_format.md`, and per-language specs
(`encryption_algos_docs/key_handling.md`, `key_management.md`).

> Sources:
> - Rust crypto lib: `millegrilles_cryptographie/src/` — `messages_structs.rs`,
>   `ed25519.rs`, `chiffrage_mgs4.rs`, `chiffrage_cles.rs`, `chiffrage.rs`,
>   `cle_entree.rs`, `cle_x.rs`, `kem.rs`, `ksym.rs`, `x25519.rs`, `x448` (via
>   openssl), `x509.rs`, `x509_store.rs`, `maitredescles.rs`, `securite.rs`,
>   `hachages.rs`
> - TS lib: `millegrilles.cryptographie.ts/lib/` — `cryptoAlgos.ts`,
>   `cleEntree.ts`, `encryption.mgs4.ts`, `encryption.ts`, `cryptoProvider.ts`,
>   `keymaster.ts`, `selectionneur.ts`, `messageStruct.ts`, `certificates.ts`,
>   `ed25519.ts`, `digest.ts`, `x25519.ts`
> - Python: `millegrilles_messages/chiffrage/` (`Mgs4.py`, `SignatureDomaines`,
>   `DechiffrageUtils`, `cle_entree.py`), `messages/CleCertificat.py`,
>   `EnveloppeCertificat.py`, `certificats/Extensions.py`

## 5.1 Algorithm inventory (current)

| Concern | Algorithm | Notes |
|---|---|---|
| Message signing | **Ed25519** | Every bus message; key = cert Ed25519 key. `ed25519_dalek` (Rust), libsodium/`tweetnacl`-equivalent via Subtle/noble (TS), `cryptography` (Python). |
| Message id / digests | **BLAKE2s-256** | Message id, `keyId` pre-hash, KDFs, `backup_key_id`. |
| File/archive digest | **BLAKE2b-512** (base58btc) | `.mgbak` file digest (name suffix). |
| Payload stream cipher | **MGS4** = XChaCha20-Poly1305 secretstream | libsodium `crypto_secretstream_xchacha20poly1305`, 64 KiB blocks, TAG_MESSAGE/TAG_FINAL, BLAKE2b digest of ciphertext. |
| One-shot AEAD | **ChaCha20-Poly1305** (12-byte nonce) / **XChaCha20Poly1305** (24-byte nonce) | V2 key-entry wrap (12 B), Ksym storage & backup wraps (24 B). |
| Classical key exchange | **X25519** (32 B), **X448** (56 B), **secp384r1** (96 B X‖Y), **secp521r1** (132 B X‖Y) | V2 X-Key algorithms; ECDH raw secret → KDF. |
| KEM / PQC | **ML-KEM-512/768/1024** (FIPS 203) | Hybrid entries; public keys 800/1184/1568 B; ciphertexts 1088/…/1568 B. Via OpenSSL 3.5 `EVP_PKEY_encapsulate/decapsulate` FFI (D-006). |
| KDF | **BLAKE2s-256** over concatenated secrets | see §5.4. |
| Legacy signing scheme | Ed25519 dual-use ECDH (V1) | **obsolete** — being removed (clean break D-028). |

Config knob: `MG_CLE_ALGO_CLASSIQUE` (config.env, e.g. `secp384r1`) selects the
classical algorithm for generated keys in some flows.

## 5.2 Hashing & signing primitives

- **BLAKE2s-256** is the workhorse digest (`HacheurBlake2s256`,
  `hacher_bytes`). Used for: message id, `keyId` pre-hash, all KDFs,
  `backup_key_id`.
- **Ed25519** signs the 32-byte message id digest (not raw content).
- **SignatureDomaines** (`maitredescles.rs`) binds a key to a set of domains:
  ```rust
  struct SignatureDomaines { ca: Option<String>, domaines: Vec<String>, signature: String, version }
  enum SignatureDomainesVersion { NonSigne = 0, Version1 = 1 }
  ```
  Fields must be alphabetical for verification. `version 0` = hash-based
  (backward compat), `1` = Ed25519. V2 rows use a `NonSigne` placeholder
  because binding moved into the `keyId` signature (D-026).

## 5.3 X.509 identities

- **CA hierarchy**: MG root CA (`etc/millegrille.pem`, Ed25519) → instance
  intermediate CA (`secrets/certissuer/<IDMG>/signing.pem`) → service certs.
  Each service cert: `secrets/<service>.pem` (combined key + leaf + chain).
- **Envelopes**: Rust `EnveloppeCertificat` / `EnveloppePrivee`
  (`x509.rs`), Python `EnveloppeCertificat` / `CleCertificat`, TS
  `certificates.ts` (`CertificateWrapper`). `CleCertificat.from_files(key,
  cert, path_xkey_key, path_pqckey_key)` loads the signing key plus optional
  separate encryption keys.
- **Key separation (V2)**: the Ed25519 signing key is **no longer dual-use**.
  Encryption uses independent keys carried in certificate extensions:
  - **X-Key** (OID `1.2.3.4.7`): classical encryption key. Value =
    `[algo: 1 byte][raw public key]`. Algo codes: `0x01` x25519 (32 B),
    `0x02` x448 (56 B), `0x03` secp384r1 (96 B), `0x04` secp521r1 (132 B).
    Private half in `secrets/<service>.xkey.pem`.
  - **X-PQC-Key** (OID `1.2.3.4.8`): ML-KEM public key (raw FIPS 203
    internal form). Private half in `secrets/<service>.mlkem.pem` /
    `pqckey.pem`. Enables **hybrid** entries.
  - Resolution order (Python `resoudre_chemin_xkey`/`resoudre_chemin_pqckey`):
    explicit env → sibling file by stem (`<stem>.xkey.pem`,
    `<stem>.mlkem.pem`) → Docker `/run/secrets/xkey.pem`,
    `/run/secrets/mlkem.pem`. Absent X-Key ⇒ legacy cert (V1 path only).
- **Identity extensions** (also used for authorization):
  | OID | Meaning |
  |---|---|
  | 1.2.3.4.0 | exchanges (security zones) |
  | 1.2.3.4.1 | roles (`core`, `topology`, `backup`, `usager`, `ceduleur`, `maitredescles`, `manager`, `instance`) |
  | 1.2.3.4.2 | domaines |
  | 1.2.3.4.3 | user_id |
  | 1.2.3.4.4 | delegation_globale (`proprietaire`) |
  | 1.2.3.4.5 | delegation domaines |
  | 1.2.3.4.6 | delegation sous-domaines |
  | 1.2.3.4.7 | X-Key |
  | 1.2.3.4.8 | X-PQC-Key |
- **IDMG binding**: every cert carries/derives the MG's IDMG; receivers check
  `verifier_idmg(cert.idmg, ca.idmg)`. The CA certificate's subject OU/O encodes
  the IDMG; `fingerprint` = hex of the Ed25519 public key bytes (used as the
  `cles`/`clesV2` map key and cert-cache key).

## 5.4 MGS4 payload encryption

MGS4 (`chiffrage_mgs4.rs`, TS `encryption.mgs4.ts`, Python `Mgs4.py`) is the
stream-cipher container for message payloads and `.mgbak` content:

- **Cipher**: libsodium `crypto_secretstream_xchacha20poly1305` with a 32-byte
  secret key. Push-mode produces blocks; a `header`/nonce is emitted at init.
- **Block size**: 64 KiB (encrypt chunk `64*1024 - 17`, decrypt `64*1024`).
- **Compression**: payload gzip-compressed before encryption for messages
  (`compression: "gzip"` in `dechiffrage`); `.mgbak` uses deflate
  (`compression: "deflate"`).
- **Digest**: BLAKE2b over the ciphertext (`hachage`/`content_digest`).
- **Key distribution**: the 32-byte secret is wrapped per recipient via a
  V2 key entry (§5.5) — `CipherMgs4::with_ca` / `with_secret`,
  `DecipherMgs4::new(&cle_dechiffrage)`.

Encryption flow (Rust `MessageMilleGrillesBuilder.encrypt_into_alloc`,
Python `chiffrer_message`):
1. gzip the JSON contenu.
2. Generate (or reuse) a 32-byte content secret; init MGS4 cipher → header.
3. base64url (no pad) the ciphertext → `contenu`.
4. Wrap the secret for each recipient certificate → `cles`/`clesV2` entries.
5. Build `dechiffrage {format: mgs4, compression, nonce, cles/clesV2,
   signature}` and sign the envelope (kind 6/8).

Decryption flow: locate own fingerprint in `clesV2` (or `cles`) → unwrap the
32-byte secret with the matching private key (verify `keyId` signature against
sender pubkey for V2) → MGS4 decipher → gunzip → parse JSON.

## 5.5 V2 key entries (`CleEntreeV2`)

The V2 wrap binds a content key to a recipient's **independent** encryption
key, with non-repudiation via the `keyId`. Canonical struct
(`cle_entree.rs`, mirrored byte-for-byte in TS `cleEntree.ts` and Python
`cle_entree.py`; decisions D-001…D-009, D-027, D-033):

```rust
struct CleEntreeV2 {
    keyId: String,        // base64url(64-byte Ed25519 sig) — 86 chars; ALSO the key id
    version: u8,          // = 2
    domaines: Vec<String>,
    encPub: String,       // base64url ephemeral classical pub (wire format)
    encAlgo: String,      // x25519 | x448 | secp384r1 | secp521r1
    nonce: String,        // base64url 12-byte random nonce
    ct: String,           // base64url ChaCha20-Poly1305(secret, nonce, key)
    pqcEncPub: Option<String>,   // hybrid: base64url ML-KEM ciphertext
    pqcEncAlgo: Option<String>,  // hybrid: mlkem-512|768|1024
}
```

**keyId** = Ed25519 signature (by the *sender's* Ed25519 key) over
`blake2s-256("mg-key-" || compact_json(domaines) || encPub_raw)`. This is both
the signature and the identifier (D-003): it binds the ephemeral key to the
domains and provides domain non-repudiation. Verified against the sender's
message `pubkey` on receive (fail closed when absent, D-027).

**Wrap (encrypt) steps** (`chiffrerCleSecreteV2`):
1. Generate ephemeral keypair on the **recipient's** curve (`encAlgo`).
2. ECDH → raw shared secret (not hashed).
3. Compute `keyId` (sign the payload).
4. KDF → 32-byte wrap key:
   - classical: `blake2s-256(shared || encPub)` (D-004)
   - hybrid: `blake2s-256(pqckey_shared || shared || enc_pqc || encPub)`
5. Random 12-byte nonce; ChaCha20-Poly1305-encrypt the 32-byte content secret.
6. Emit the entry dict (all binary fields base64url, no padding — D-009).

**Unwrap (decrypt)**: verify `keyId` against sender pubkey → ECDH with the
recipient's private X-Key → KDF → decrypt. Hybrid entries also ML-KEM
decapsulate `pqcEncPub`.

**Algorithm support matrix** (from `cleEntree.ts` header):

| Feature | TS (client) | Python (server) | Rust (KeyMaster) |
|---|---|---|---|
| Classical x25519/x448/P-384/P-521 | ✓ | ✓ | ✓ |
| Hybrid (X + ML-KEM) | ✗ (explicit reject) | ✓ | ✓ |

TypeScript **refuses hybrid entries loudly** (never silently drops); server
Rust/Python handle them. TS key exchange goes through `cryptoProvider`
(SubtleCrypto when available, `@noble/curves` fallback); symmetric/hash stay
libsodium/hash-wasm.

**Backup-key wrap family** (`chiffrer_payload_backup` /
`dechiffrer_payload_backup`, `EntreeBackupV1`): X448 + ML-KEM-1024 hybrid with
a **12-byte** nonce and KDF `blake2s-256(shared_x448 || shared_mlkem)` —
self-contained (carries its own `eph_pub`/`eph_algo`/`pqc_pub`/`pqc_algo`/
`nonce`/`ct`). Used for KeyMaster `backup_ct` and domain backup keys. The CA
entry (version 3, D-037) is a **true hybrid** requiring **both** backup private
keys (no classical-only fallback).

## 5.6 KeyMaster (Maitre des clés)

Service `millegrilles_maitredescles` (domain `MaitreDesCles`). Responsibilities:
store/wrap domain keys, manage the **Ksym**, answer decrypt/re-encryption
requests, participate in backup/restore of key material.

- **Modes** (`MG_MAITREDESCLES_MODE`): `CA_partition` (default; one per MG,
  acts as CA + partition, Mongo-backed), `partition` (Mongo only), `sqlite`
  (slower; ideal for a separate live-backup instance).
  `DESACTIVER_DECHIFFRAGE=1` ⇒ act as a **live key backup** (answers sync but
  no client decrypt requests). `MG_MAITREDESCLES_V2_ONLY=1` ⇒ reject V1
  registration (410 Obsolete, D-028).
- **Ksym** (`ksym.rs`): the KeyMaster's global symmetric key protecting stored
  key material. Generated as `CleSecreteHybride` = X448 + ML-KEM-1024 keypair;
  the XChaCha20Poly1305 storage key = `blake2s-256(x448_private)`. Ksym is
  stored encrypted at rest (`MaitreDesCles/configuration`; CA entry version 3
  hybrid wrap per D-037, local entry version 2). `encapsuler_ksym` /
  `decapsuler_ksym` protect it with ML-KEM.
- **Key collections** (see database doc §3): `MaitreDesCles/CA/cles` (CA key
  registry, V1+V2 rows), `MaitreDesCles/cles` (symmetric/partition keys),
  `MaitreDesCles/CA/redolog` (redo-log), `MaitreDesCles/CA/tracking`
  (dedup), `MaitreDesCles/configuration` (Ksym).
- **Bus API** (domain `MaitreDesCles`, zone 3.protege):
  requêtes `dechiffrage`, `dechiffrageV2`, `synchroniserCles`, `verifierPreuve`,
  `transfertCles`, `requestKeysForCa`, `certMaitreDesCles`, `ping`;
  commandes `ajouterCleDomaines`, `ajouterCleDomainesV2`, `confirmerClesSurCa`,
  `transfertCle`, `transfertCleCa`, `rotationCertificat`, `dechiffrerCle`,
  `verifierCleSymmetrique`; événements `clesRechiffrage`, `clesManquantesPartition`,
  `cleRecuePartition`.
- **dechiffrageV2**: returns the requested key wrapped for the requester's
  certificate using the **best available** algorithm from its X-Key/X-PQC-Key
  extensions (selection logged: `chiffrer_cles_v2: destinataire … —
  chiffrement classique: x25519` / `hybride: secp384r1 + mlkem-768`). Verified
  end-to-end in `encryption_algos/docs/phase4_integration_results.md` (5/5
  variants OK).
- **Key registration** (V2): client sends `CommandeAjouterCleDomaineV2`
  (camelCase, carries a `CleEntreeV2` + domains). KeyMaster validates, stores
  the **CA-generated backup wrap** (`backup_ct`, `EntreeBackupV1`) — the
  client's KeyMaster-facing wrap is consumed at dispatch and **not persisted**
  (ephemeral X25519 must not become a persistence dependency, D-013/D-021).
  Rows get `keyId`, `domaines`, `backupKeyId`, `senderEdPub`,
  `symmetric_ready`.
- **Domain access check**: a key grants access to its `domaines`; V2 checks
  `domaines[0]` vs request domain (V1 used `contains`) — alignment flagged in
  `keymaster_db_data_structures.md` §5.3.

## 5.7 PQC migration status

- **Done**: V2 key entries (classical + hybrid) across Rust/Python/TS;
  KeyMaster V2-only mode; X-Key/X-PQC-Key certificate extensions; backup-key
  two-layer model (X448 + ML-KEM-1024); dechiffrageV2 best-algorithm selection;
  Ksym hybrid (D-030 virgin re-bootstrap, D-037 hybrid CA entry).
- **Clean break** (D-028): V1 key registration rejected (410); Ed25519
  dual-use removed; no migration of old key rows — dev1 rebuilt with new IDMG
  + new system backup key.
- **In progress / deferred**: TS hybrid decryption (client refuses hybrid);
  hybrid V2 client entries gated on X-PQC extension rollout; backup-key
  rotation tooling; runtime repair command.
- **Reference docs**: `pqc_design.md` (design), `decisions.md` D-017…D-037
  (implementation deltas), `asymmetric_format.md`, `keymaster_audit.md`,
  `keymaster_review_20261209.md`.

## 5.8 Library entry points (quick reference)

**Rust `millegrilles_cryptographie`** (features: `std`, `alloc`, `openssl`,
`x509`, `chiffrage`, `kem`, `ed25519`, `x25519`, …):
- `messages_structs::{MessageMilleGrillesBuilderDefault, MessageMilleGrillesBufferDefault,
  MessageKind, RoutageMessage, HacheurMessage}`
- `chiffrage_mgs4::{CipherMgs4, DecipherMgs4, CleSecreteCipher}`
- `chiffrage_cles::Cipher` (V2 wrap/unwrap dispatch)
- `cle_entree::{CleEntreeV2, chiffrerCleSecreteV2, dechiffrerCleSecreteV2,
  calculerKeyId, hacher_input_signe, chiffrer_payload_backup}`
- `cle_x` (AlgoCleX + OpenSSL codecs), `kem` (ML-KEM), `ksym`
- `x509::{EnveloppeCertificat, EnveloppePrivee, build_store_path_v2}`,
  `x509_store`
- `maitredescles::SignatureDomaines`
- `ed25519`, `hachages::{HacheurBlake2s256, HachageCode}`

**TypeScript `millegrilles.cryptographie.ts`** (`lib/`):
- `messageStruct.ts` (`MilleGrillesMessage`, `MessageKind`, `MessageDecryption`)
- `cleEntree.ts` (`chiffrerCleSecreteV2`, `dechiffrerCleSecreteV2`,
  `calculerKeyId`, `verifierKeyId`, `calculerBackupKeyId`)
- `cryptoAlgos.ts` (algo metadata, extension value codecs, `OID_X_KEY`,
  `OID_PQC_KEY`)
- `encryption.mgs4.ts` (`getMgs4Cipher`, `getMgs4Decipher`),
  `encryption.ts` (ChaCha20Poly1305), `digest.ts` (blake2s), `random.ts`
- `selectionneur.ts` (`chiffrerClesV2` — best-algorithm selection)
- `keymaster.ts` (KeyMaster client types), `certificates.ts`
  (`CertificateWrapper`), `ed25519.ts` (`verifyMessageSignature`)

**Python `millegrilles_messages`**:
- `messages/FormatteurMessages.py` (`FormatteurMessageMilleGrilles`,
  `SignateurTransactionSimple`)
- `messages/CleCertificat.py`, `EnveloppeCertificat.py`
- `chiffrage/Mgs4.py` (`CipherMgs4`, `DecipherMgs4`), `SignatureDomaines.py`,
  `DechiffrageUtils.py` (`dechiffrer_reponse`), `cle_entree.py`
- `certificats/Extensions.py` (OID constants)