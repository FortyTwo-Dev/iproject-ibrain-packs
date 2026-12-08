---
paths:
  - 'src/**'
---

# Conventions

Naming and structure for the E2EE layer.

## Naming

- Core crypto modules: kebab-case files, exported functions in camelCase.
- Composables: `useSomething.ts`.
- Types: `PascalCase` interfaces describing the domain (`Identity`, `SealedBlob`,
  `WrappedKey`).
- Error messages are prefixed `e2ee:` (core) or `e2ee-vue:` (composable), in
  English.

## Structure

- `e2ee-core` exposes primitives only: no Vue, no Pinia, no DOM beyond WebCrypto.
- `e2ee-vue` exposes the lifecycle composable and the `E2eeServerAdapter`
  contract.
- Adapters implement `E2eeServerAdapter`; the application provides the concrete
  one (memory for the POC, IndexedDB + HTTP later).
