# Security Policy — Cursive

## Security Architecture
- **Permanent Release Signing:** All official APKs published in this repository are signed with Cursive's permanent release keystore and accompanied by matching `.sha256` checksums.
- **Android Keystore Vault:** Stored API keys and GitHub Personal Access Tokens are encrypted with AES-256-GCM via Android Keystore, with optional Biometric / Device-Lock gating for revealing, copying, overwriting, or deleting credentials.
- **Execution Isolation:** HTML previews render inside a restricted sandbox frame (without same-origin privileges), and JavaScript/TypeScript code executes inside an isolated sandbox with a strict timeout and restricted network/storage access.
- **Storage Safeguards:** Device folder access relies on Android's user-consented Storage Access Framework (SAF) with path validation and a 5 MB per-file read cap.

## Reporting a Vulnerability
If you identify a security issue in Cursive, please do not disclose exploit details publicly. Submit a private report via GitHub Security Advisories (if enabled) or open an issue indicating that you have a security report so a private channel can be coordinated.
