---
paths:
  - 'src/e2ee/**'
---

# Crypto rules

Hard constraints on the E2EE layer. They are requirements, not advice.

## Signatures

- The challenge-response uses a double signature Ed25519 + ML-DSA-65. Both
  signatures must verify; one failing means rejection. Never accept a single
  signature.

## Hybrid encryption

- Never invent a combiner. Encapsulation uses the X-Wing combiner
  (`ml_kem768_x25519`), never a hand-rolled concatenation.

## Content keys

- Each document gets its own random 32-byte content key. Sharing re-wraps the
  content key for the recipient; the content is never re-encrypted.

## Salts and KEK

- The Argon2id salt is random (16 bytes) and not secret, but it must be
  persisted with the sealed blob, or the password path cannot re-derive the
  KEK.
- The passkey PRF salt is not secret either; it is stored in the clear, bound
  to the credential.

## Fingerprint

- The fingerprint commits all four public keys and is at least 64 bits; this
  project uses 120 bits. Never shorten it below 64 bits.

## Server is hostile

- The server stores public keys, ciphertexts and wrapped keys only. Never send
  a password, a private key, a content key or plaintext to the server.

## Authentication nonce

- The challenge-response nonce is random, single-use and short-lived. A nonce
  is consumed on use and never accepted twice.

## Offline dictionary risk

- A sealed block stored on the server can be attacked by an offline dictionary
  on the password path. This is a known limit of the POC; OPAQUE is the
  hardening, not implemented yet.

## Key hygiene

- A content key or collection key is random and generated with a CSPRNG
  (`crypto.getRandomValues`). Never derive two keys from one seed without a KDF.
