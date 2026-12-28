# Privacy Policy — Cursive

Cursive is built to be **offline-first and private by default**.

- **No Analytics or Telemetry:** Cursive does not collect analytics, crash telemetry, usage profiles, or advertising identifiers.
- **On-Device Code & Execution:** Your source files, notes, and Python/JavaScript executions run locally on your Android device.
- **Bring-Your-Own-Key (BYOK) Services:** Network requests are only made when you explicitly use optional features you configure yourself (such as connecting your own AI API provider or syncing with your GitHub account). Those requests go directly from your device to the provider you chose.
- **Encrypted Local Secrets:** API keys and GitHub tokens are encrypted on-device using Android Keystore AES-256-GCM and are excluded from Android cloud backups (`android:allowBackup="false"`).
- **Local Chat Redaction:** Saved AI chat sessions automatically redact common token/key patterns before persisting to local storage.
