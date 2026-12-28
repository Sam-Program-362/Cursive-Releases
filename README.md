<div align="center">

<img src="assets/cursive-logo.png" alt="Cursive Logo" width="112" height="112" />

# Cursive

**A fast, 100% on-device Android mobile code editor built to feel VS Code–grade on a smartphone.**

[![Latest Release](https://img.shields.io/github/v/release/Sam-Program-362/Cursive-Releases?style=for-the-badge&color=007ACC&label=Download)](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(64--bit)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest)
[![Python 3.12](https://img.shields.io/badge/Python-3.12%20On--Device-3776AB?style=for-the-badge&logo=python&logoColor=white)](#on-device-execution)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-333333?style=for-the-badge)](LICENSE)

[Download Latest Signed APK](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest) · [Changelog](CHANGELOG.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Report a Bug](https://github.com/Sam-Program-362/Cursive-Releases/issues/new?template=bug_report.md)

</div>

> **About this repository:** This is the official public showcase, release hub, and issue tracker for **Cursive**. Official signed Android APKs and SHA-256 checksums are published under [Releases](https://github.com/Sam-Program-362/Cursive-Releases/releases). The application source code is maintained privately; see [LICENSE](LICENSE) for usage terms.

## Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/01-editor-dark.png" alt="VS Code Dark+ Mobile Editor" width="230" /><br />
      <sub><b>VS Code Dark+ Editor & QuickKey Bar</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/02-intellisense-class.png" alt="Compact IntelliSense Local Classes" width="230" /><br />
      <sub><b>Compact IntelliSense (Classes & Methods)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/03-intellisense-light.png" alt="Light Theme & Built-in Methods" width="230" /><br />
      <sub><b>GitHub Light & Dot Built-in Methods</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/04-terminal-python.png" alt="On-Device Python 3.12 Terminal" width="230" /><br />
      <sub><b>On-Device Python 3.12 & Interactive stdin</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/05-ai-chat-replace.png" alt="AI Chat with 1-Tap Replace" width="230" /><br />
      <sub><b>Persistent AI Chat & 1-Tap Undo-Safe Replace</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/06-biometric-key-lock.png" alt="Biometric API Key Lock" width="230" /><br />
      <sub><b>Biometric / Device-Lock API Key Protection</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/07-theme-studio.png" alt="Themes and Colors Studio" width="230" /><br />
      <sub><b>Themes & Colors Studio (9 Themes + Custom)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/08-explorer-drawer.png" alt="Project Explorer and SAF" width="230" /><br />
      <sub><b>Project Explorer & Device Folder (SAF)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/09-learn-challenges.png" alt="Learn-by-Doing Python Challenges" width="230" /><br />
      <sub><b>Learn-by-Doing Python Challenges</b></sub>
    </td>
  </tr>
</table>

## Key Features

### Mobile-First VS Code–Grade Editor
- **Smarter Compact IntelliSense:** Thumb-friendly autocomplete popup with syntax-tree string/comment suppression (keeping f-strings active), dot-triggered `str`/`list`/`dict`/`set` built-in methods with type inference, local class/instance/subclass discovery, and inline tab-stops.
- **Ergonomic Touch Editing:** Smart full-indent Backspace, half-screen scroll-past-end, depth-colored bracket pairs, gutter code folding, optional Code Minimap, 7 crisp monospace fonts, and a thumb-zone **QuickKey Bar** (`Tab`, `Shift+Tab`, `Undo`, `Redo`, `()`, `[]`, `{}`, quotes, and more).
- **Keyboard Friendly:** Dedicated Android IME suggestions toggle built to play cleanly with power keyboards like HydraBoard.

### On-Device Execution
- **100% On-Device Python 3.12:** Powered by embedded CPython 3.12 on 64-bit Android ABIs (`arm64-v8a`, `x86_64`) with **16 KB page-size alignment** for Android 15+ devices.
- **Interactive Terminal:** Live streaming `stdout`/`stderr`, interactive `input()` prompt bar, and cooperative Stop / timeout protection.
- **Sandboxed HTML & JavaScript Preview:** Live HTML preview inside a restricted `sandbox="allow-scripts"` frame and an isolated Web Worker JavaScript sandbox with timeout and output-cap protection.
- **Real Device Folders:** Open and save files directly in device folders using Android's Storage Access Framework (SAF) with a 5 MB safety read cap.

### Themes, Notepad & Optional Modules
- **Themes & Colors Studio:** 9 built-in themes (Dark+, One Dark Pro, Dracula, Tokyo Night, Catppuccin Mocha, Nord, GitHub Light, Visual Studio Light, High Contrast) plus a Custom Theme Builder with live preview.
- **Per-File Markdown Notepad:** Keep notes, scratch algorithms, or TODOs right alongside each file.
- **Optional BYOK AI Coding Assistant:** Supports 11 provider presets (OpenAI, Anthropic, Gemini, OpenRouter, Groq, DeepSeek, Mistral, xAI, Ollama, Custom, and more), persistent per-file or project-scoped chat sessions, secret redaction, and 1-tap **Copy**, **Insert**, or Undo-safe **Replace**.
- **Learn-by-Doing & GitHub Sync:** Built-in interactive Python coding challenges and optional GitHub repository sync.

## Security & Privacy Highlights
- **Zero Telemetry, Offline-First:** Your code stays on your device. No analytics, no tracking, no mandatory accounts.
- **Hardware-Backed Key Vault:** API keys and GitHub Personal Access Tokens are encrypted on-device with **Android Keystore AES-256-GCM**.
- **Biometric / Device-Lock Key Protection:** Optional **Settings → Security → Lock API keys** toggle protects key reveal, copy, overwrite, and delete behind Fingerprint, Face Unlock, or Device PIN/Pattern—while keeping normal AI chat frictionless.
- **Strict Backup & Bridge Hygiene:** `android:allowBackup="false"`, scoped internal `FileProvider`, and automatic secret redaction in saved AI sessions.

See [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md) for full details.

## Installation & Verification

1. Open the [Latest Release](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest) and download `Cursive-v1.1.0-signed.apk` (64-bit Android 8.0+ / `arm64-v8a` & `x86_64`).
2. *(Optional)* Verify the APK integrity using the accompanying `.sha256` file:
   ```bash
   sha256sum -c Cursive-v1.1.0-signed.apk.sha256
   ```
3. Tap the downloaded APK on your Android device and allow installation from your browser or file manager.
4. Future official releases are signed with the same permanent release key, so upgrades install cleanly in place without losing your workspace.

## Feedback & Issue Reporting
Found a bug or have an idea for Cursive v1.2?
- [Report a Bug](https://github.com/Sam-Program-362/Cursive-Releases/issues/new?template=bug_report.md)
- [Request a Feature](https://github.com/Sam-Program-362/Cursive-Releases/issues/new?template=feature_request.md)

## License & Rights
**Copyright © 2026 Sam-Program-362. All Rights Reserved.**  
You are welcome to download and use official signed Cursive releases for personal use. Commercial redistribution, rebranding, or unauthorized derivative works are not permitted without prior written permission. See [LICENSE](LICENSE) for full terms.
