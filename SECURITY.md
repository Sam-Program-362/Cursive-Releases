# Security Policy — Cursive

## Security Architecture
- **Permanent Release Signing:** All official APKs published in this repository are signed with Cursive's permanent release keystore and include matching `.sha256` checksums.
- **Android Keystore Vault:** Stored API keys and GitHub Personal Access Tokens are encrypted with AES-256-GCM via Android Keystore, with optional Biometric / Device-Lock gating for revealing, copying, overwriting, or deleting keys.
- **Execution Isolation:** HTML previews run in a `sandbox="allow-scripts"` iframe (without `allow-same-origin`), and JavaScript execution runs in an isolated Web Worker with a strict timeout and shadowed network/storage globals.
- **Storage Guardrails:** Device folder access uses Android's user-consented Storage Access Framework (SAF) with path traversal validation and a 5 MB file read cap.

## Reporting a Vulnerability
If you discover a security issue in Cursive, please avoid posting exploit details publicly. Open a private report via GitHub Security Advisories (if enabled) or open an issue noting that you have a security report so we can coordinate a private channel.
