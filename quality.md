# Quality bar

Every diff passes all of this, or the report names each exception and why. Writers (main session, `coder`, `tester`) apply it while writing; the SKILL.md §6 re-read and `supervisor` check against it.

## Design: KISS, DRY, SOLID

- **Names** say what a thing is or does, in domain words. No `data`, `tmp`, `handle2`, `mgr`, or abbreviations the codebase doesn't use.
- **One job** per function and module, nameable in one sentence: one reason to change. Over ~40 lines or 3 levels of nesting: split it, or say why not.
- **Layers.** I/O at the edges, pure logic inside. Business logic never lives in handlers, controllers or UI components.
- **Dependencies in, not reached for.** Use what you are handed, not globals. Pass the narrowest input: values over whole objects.
- **No speculative structure.** No abstraction, interface, option, flag or layer without two real users today. No new dependency for what the standard library or existing code covers.
- **DRY.** One source of truth for each rule, constant, schema and validation. Search before writing a helper; call existing logic, never copy it. Extract on the second copy when the copies must stay in sync, otherwise on the third.
- **Smallest change** means fewest new concepts, not fewest lines. Never copy logic to keep a diff small.
- **Clean.** No decode-me one-liners, dead or commented-out code, debug output, or unused imports, parameters or flags.

## Correctness and errors

- For every input, think through null/empty, limits, invalid values, concurrency and failure.
- Handle an error where you can act on it; otherwise propagate it with context. Never an empty catch, never log-and-continue on a write path, never null or empty to mean failure.
- Fix the root cause where it lives (shared code included). Grep its callers; if behavior changes for any other caller, that is a SKILL.md §2 gate.

## Cost: every diff

- Inside any loop or per-item callback: no I/O, query, network call, regex or parser construction, or linear search over input-sized data.
- No sync or blocking I/O on request, event-loop or UI paths.
- Every cache, queue, buffer or list that grows with input has a bound. Queries and list endpoints are limited or paginated.
- Structural problems (the above, N+1, O(n²) on input-sized data) are fixed on sight; the evidence is the complexity argument with its n. Micro-optimizations and memoization need a before/after measurement (an existing benchmark, or a timed run on realistic input in the scratchpad, never the repo). Can't measure? Say "unmeasured". Never trade clarity for micro-gains.

## Security baseline: every diff

- Input validated at the trust boundary. Output encoded for its context: HTML, SQL parameters, shell arguments, file paths.
- Authorization on every new route and object lookup (no IDOR).
- No secrets in code, logs, errors or reports.
- A new dependency: exact registry name (typosquats), actively maintained, no known advisories (audit tool if installed), license fits.

## Cryptography

- Never write your own crypto. Use the platform's or a vetted library's high-level API (libsodium, the OS/runtime crypto module, Tink); never raw primitives when a high-level one exists.
- **Symmetric:** AEAD only: AES-256-GCM or ChaCha20-Poly1305, never reusing a nonce under one key. Random nonces at high volume (beyond about 2^32 messages per key): XChaCha20-Poly1305. Nonce repeats possible: AES-GCM-SIV (misuse-resistant).
- **Passwords:** Argon2id (scrypt or bcrypt only where Argon2id is unavailable). **Key derivation:** HKDF. **Hashing:** SHA-256/384/512 or SHA-3/BLAKE2/3.
- **Signatures:** Ed25519 (ECDSA P-256 where Ed25519 is unavailable). **Key exchange:** X25519.
- **Post-quantum key exchange:** for new key exchange that protects long-lived secrets, hybrid X25519 + ML-KEM-768 (FIPS 203, e.g. TLS `X25519MLKEM768`) where the platform's library supports it. Always hybrid, never ML-KEM alone.
- **Post-quantum signatures:** ML-DSA-65 (FIPS 204) paired with Ed25519 (composite or dual signature) where supported, otherwise Ed25519. Never a post-quantum algorithm you implement yourself.
- **Crypto agility:** store or send an algorithm/version identifier with every ciphertext, signature and hash, so algorithms can be replaced without a data migration.
- **Transport:** TLS 1.2 minimum, 1.3 preferred; certificate verification never disabled.
- **Randomness and comparison:** a CSPRNG for every token, key, nonce and id that must be unguessable; constant-time comparison for secrets, MACs and tokens.
- **Keys:** from a secret manager or KMS, never in code or config files; rotation possible without downtime.
- **Banned:** MD5, SHA-1 (for security), DES/3DES, RC4, ECB mode, new RSA keys under 3072 bits, static or reused IVs/nonces, `Math.random`/`rand()` for security, homemade constructions.

## Backend

- Multi-row writes run in one transaction or are safe to re-run. Handlers, jobs and webhooks are idempotent under retry.
- Every external call has a timeout and bounded retries with backoff.
- Error responses use stable codes and never leak internals. Logs carry request and entity ids, never payloads or secrets.

## UI

- Reuse the project's components and tokens before writing new ones.
- Derive values instead of storing them. State lives in the lowest component that needs it. Effects only sync with outside systems, with full dependencies and cleanup.
- Native elements first (button, label, dialog), with accessible names, keyboard access, visible focus, and contrast of 4.5:1 for text and 3:1 for UI and focus indicators.
- Small components with one job each. A new UI dependency states its bundle cost.

## Tests

- Every new branch has a test, or is listed in the report's "untested" line.
- Assert on what callers observe: return values, state, output, errors. Mock only process boundaries (network, clock, filesystem, DB); never the unit under test. Test through public behavior, not private internals.
- Each test fails if the behavior it names breaks. Prove it for at least one test per change: the pre-fix run, or by breaking the code and seeing it fail.
- Deterministic: fake clock, fixed seeds, no real network, no sleeps.
