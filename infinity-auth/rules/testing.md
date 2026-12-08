---
paths:
  - 'src/**'
---

# Testing in this project

Vitest on the Bun runtime, `environment: 'jsdom'`. WebCrypto (`crypto.subtle`)
and `crypto.getRandomValues` are available in the test environment.

| Command | Use |
| --- | --- |
| `bun test:unit` | The suite |
| `bun test:unit <filter>` | One file or one name |
| `bun run type-check` | `vue-tsc --build` |
| `bun run lint` | oxlint then eslint |

## Layout

A unit test sits next to the code it covers.

| Target | Path |
| --- | --- |
| e2ee core | `src/e2ee/__tests__/e2ee-core.spec.ts` |
| e2ee composable | `src/e2ee/__tests__/e2ee-vue.spec.ts` |

## What must be covered

| Target | Cases |
| --- | --- |
| Encodings | base64url round-trip, empty input, invalid character rejection |
| Identity | fingerprint format and determinism, export/import round-trip |
| Signatures | valid double signature, tampered signature, wrong nonce, wrong key |
| Documents | encrypt/decrypt round-trip, empty plaintext, wrong key |
| Sharing | wrap/unwrap round-trip, wrong recipient, tampered ciphertext |
| KEK | seal/open secret keys round-trip, wrong KEK, malformed blob |
| Collections | seal/open under collection, rotation, wrong collection key |
| Composable | create, lock, unlock, wrong password, load |

## Rules

- Black-box: tests are written from a test brief, not from the implementation.
- Build fixtures with factories/builders and a stub `E2eeServerAdapter`.
- Deterministic: no real timer, no network. Random keys are generated per test,
  never shared.
- Do not weaken an assertion to get green; fix the code or the test.
