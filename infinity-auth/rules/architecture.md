---
paths:
  - 'src/**'
---

# Architecture

Infinity Auth is a client-side Vue 3 application implementing the generic E2EE
layer specified in `docs/`. The server is treated as hostile: it stores public
keys, ciphertexts and wrapped keys only, never passwords, private keys, content
keys or plaintext.

## Identity model

- An identity is four key pairs: Ed25519 + ML-DSA-65 for signing, and a hybrid
  X25519 + ML-KEM-768 key (X-Wing) for encapsulation.
- The fingerprint is SHA-256 over the four public keys (algorithm-tagged),
  truncated to 120 bits, base32 in 6 groups of 4 characters.
- The server identifier is the hash of the hybrid public key.

## Key hierarchy

- The KEK is derived from a passkey PRF output (primary path) or a password
  via Argon2id (fallback path). It seals the private key block.
- Each document has its own random 32-byte content key.
- Each collection has its own 32-byte key; a document content key is sealed
  under its collection key.

## Sharing

- Sharing re-wraps the content key for the recipient with the hybrid public
  key (X-Wing); the content is never re-encrypted.
- The recipient's public key is fetched from the directory, and the fingerprint
  is verified out of band before encapsulation.

## Account and sync

- An account is identified by a `username`. The server directory maps
  `username` to the public keys, the sealed private-key block and the salt.
- The sealed block lives on the server, encrypted under the KEK. A second
  device downloads it, unlocks with the password and recovers the same
  identity.
- Authentication is challenge-response: the server issues a single-use nonce,
  the client signs it in double signature, the server verifies both and issues
  a session token.

## Layers

- `server/`: the simulated hostile server (Bun + SQLite + HTTP). Stores public
  keys, sealed blocks, salts and nonces; verifies the double signature.
- `src/e2ee/e2ee-core.ts`: the crypto core, isomorphic (browser + Node). No
  framework, network or storage dependency. Owns identities, KEK derivation,
  signatures, envelopes, X-Wing encapsulation and collections.
- `src/e2ee/e2ee-vue.ts`: the `useE2ee` composable driving the local lifecycle
  (create, load, lock, unlock) and the document operations.
- `src/e2ee/`: adapters implementing `E2eeServerAdapter` (network + storage).
- `src/stores/`: Pinia stores, the single source of shared state.
- `src/router/`: the route table.
- `src/views/`: route screens.
- `src/assets/`: the cascade and the brand layer (accent).

## Dependency direction

`views` -> `composables` / `stores` -> `e2ee` -> nothing.

- `e2ee-core` imports neither Vue nor Pinia; it stays isomorphic.
- The application never manipulates key bytes directly, only identifiers and
  the composable API.
