<div align="center">

<img src="assets/cursive-logo.png" alt="Cursive Logo" width="112" height="112" />

# Cursive

**A fast, 100% on-device multi-language Android code editor built to feel VS Code–grade on a smartphone.**

[![Latest Release](https://img.shields.io/github/v/release/Sam-Program-362/Cursive-Releases?style=for-the-badge&color=007ACC&label=Download)](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(64--bit)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest)
[![Languages](https://img.shields.io/badge/Languages-JS%20%C2%B7%20TS%20%C2%B7%20HTML%20%C2%B7%20CSS%20%C2%B7%20Python%20%C2%B7%20C%2FC%2B%2B%20%C2%B7%20MD-6366F1?style=for-the-badge)](#language-support)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-333333?style=for-the-badge)](LICENSE)

[Download Latest Signed APK](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest) · [Language Support](#language-support) · [Changelog](CHANGELOG.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Report a Bug](https://github.com/Sam-Program-362/Cursive-Releases/issues/new?template=bug_report.md)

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
      <img src="assets/screenshots/02-intellisense-class.png" alt="Compact IntelliSense" width="230" /><br />
      <sub><b>Compact IntelliSense & Symbol Discovery</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/03-intellisense-light.png" alt="GitHub Light Theme" width="230" /><br />
      <sub><b>GitHub Light Theme & Autocomplete</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/04-terminal-python.png" alt="On-Device Interactive Terminal" width="230" /><br />
      <sub><b>On-Device Terminal & Interactive stdin</b></sub>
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
      <sub><b>Multi-File Explorer & Device Folder (SAF)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/09-learn-challenges.png" alt="Built-in Coding Challenges" width="230" /><br />
      <sub><b>Built-in Coding Challenges</b></sub>
    </td>
  </tr>
</table>

## Language Support

Cursive is built as a **general-purpose, multi-language mobile code editor**—not a single-language IDE.

| Language / Format | Extensions | Syntax, Folding & Brackets | Autocomplete | On-Device Run / Preview |
| :--- | :--- | :---: | :---: | :--- |
| **JavaScript / JSX / JSON** | `.js`, `.mjs`, `.cjs`, `.jsx`, `.json` | Yes | Built-in | Sandboxed Web Worker JS Runner |
| **TypeScript / TSX** | `.ts`, `.tsx` | Yes | Built-in | Edit, AI & GitHub Sync |
| **HTML** | `.html`, `.htm` | Yes | Tag & Attribute | Live Sandboxed HTML Preview |
| **CSS / SCSS** | `.css`, `.scss` | Yes | Property & Value | Live Preview via HTML |
| **Python** | `.py`, `.pyw` | Yes | Compact IntelliSense (dot methods & local classes) | Embedded Python 3.12 + Interactive `stdin` |
| **C / C++** | `.c`, `.h`, `.cpp`, `.cc`, `.cxx`, `.hpp`, `.hh` | Yes | — | Edit, AI & GitHub Sync |
| **Markdown & Text** | `.md`, `.markdown`, `.txt` | Yes | — | Edit & Per-File Markdown Notepad |

## Key Features

### Mobile-First VS Code–Grade Editor
- **Ergonomic Touch Editing:** Smart full-indent Backspace, half-screen scroll-past-end, depth-colored bracket pairs, gutter code folding, optional Code Minimap, 7 crisp monospace fonts, and a thumb-zone **QuickKey Bar** (`Tab`, `Shift+Tab`, `Undo`, `Redo`, `()`, `[]`, `{}`, quotes, and more).
- **Compact IntelliSense:** Thumb-friendly autocomplete popup built to stay out of your way while typing, with syntax-aware completions across web languages and deep dot-method + local class discovery for Python.
- **Keyboard Friendly:** Dedicated Android IME suggestions toggle built to work cleanly with power keyboards like HydraBoard.

### On-Device Execution & Live Preview
- **Sandboxed JavaScript & Live HTML Preview:** Run JavaScript inside an isolated Blob Web Worker (with 4-second timeout and 500-line output cap) and preview HTML/CSS pages live inside a restricted `sandbox="allow-scripts"` frame.
- **Built-In Python 3.12 Runtime:** Embedded 64-bit CPython 3.12 (`arm64-v8a`, `x86_64`, **16 KB page-size aligned** for Android 15+) with live streaming `stdout`/`stderr`, interactive `input()`, and cooperative Stop/timeout protection.
- **Real Device Folders:** Open and save multi-file projects directly on your phone using Android's Storage Access Framework (SAF) with a 5 MB safety read cap.

### Themes, Notepad & Optional Modules
- **Themes & Colors Studio:** 9 built-in themes (Dark+, One Dark Pro, Dracula, Tokyo Night, Catppuccin Mocha, Nord, GitHub Light, Visual Studio Light, High Contrast) plus a Custom Theme Builder with live preview.
- **Per-File Markdown Notepad:** Keep notes, scratch snippets, or TODOs right alongside any file in your workspace.
- **Optional BYOK AI Coding Assistant:** Works across every language with 11 provider presets (OpenAI, Anthropic, Gemini, OpenRouter, Groq, DeepSeek, Mistral, xAI, Ollama, Custom, and more), persistent per-file or project-scoped chat sessions, automatic secret redaction, and 1-tap **Copy**, **Insert**, or Undo-safe **Replace**.
- **GitHub Sync & Coding Challenges:** Sync projects with GitHub using a personal access token, or practice with built-in interactive coding challenges.

## Security & Privacy Highlights
- **Zero Telemetry, Offline-First:** Your code stays on your device. No analytics, no tracking, no mandatory accounts.
- **Hardware-Backed Key Vault:** API keys and GitHub Personal Access Tokens are encrypted on-device with **Android Keystore AES-256-GCM**.
- **Biometric / Device-Lock Key Protection:** Optional **Settings → Security → Lock API keys** toggle protects key reveal, copy, overwrite, and delete behind Fingerprint, Face Unlock, or Device PIN/Pattern—while keeping normal AI chat frictionless.
- **Strict Backup & Bridge Hygiene:** `android:allowBackup="false"`, scoped internal `FileProvider`, and automatic secret redaction in saved AI sessions.

See [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md) for full details.

## Installation & Verification

1. Open the [Latest Release](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest) and download `Cursive-v1.1.1-signed.apk` (64-bit Android 8.0+ / `arm64-v8a` & `x86_64`).
2. *(Optional)* Verify the APK integrity using the accompanying `.sha256` file:
   ```bash
   sha256sum -c Cursive-v1.1.1-signed.apk.sha256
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
