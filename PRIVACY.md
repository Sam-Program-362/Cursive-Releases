# Privacy Policy — Cursive

Cursive is designed to be **offline-first and private by default**.

- **No Analytics or Telemetry:** Cursive does not collect analytics, crash telemetry, usage profiles, or advertising identifiers.
- **On-Device Code, Documentation & Execution:** Your source files, notes, built-in offline reference wiki, and Python, JavaScript, and TypeScript executions remain strictly local to your Android device.
- **Bring-Your-Own-Key (BYOK) Services:** Network requests occur only when you explicitly invoke optional features you configure (such as connecting an AI API provider or synchronizing with your GitHub account). Requests are transmitted directly from your device to the selected provider.
- **Encrypted Local Secrets:** API keys and GitHub tokens are encrypted on-device using Android Keystore AES-256-GCM and are excluded from Android cloud backups (`android:allowBackup="false"`).
- **Local Chat Redaction:** Saved AI chat sessions automatically redact common token and API key patterns prior to local storage.
