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
      <img src="assets/screenshots/02-intellisense-class.png" alt="Python Compact IntelliSense" width="230" /><br />
      <sub><b>Python IntelliSense, Stdlib & Imports</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/10-intellisense-js-ts.png" alt="JS and TS Compact IntelliSense" width="230" /><br />
      <sub><b>JS, TS & C++ Compact IntelliSense</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/11-typescript-runner.png" alt="On-Device TypeScript Runner" width="230" /><br />
      <sub><b>On-Device TypeScript Runner</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/12-multifile-html-preview.png" alt="Multi-File HTML CSS JS Live Preview" width="230" /><br />
      <sub><b>Multi-File HTML / CSS / JS Preview</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/04-terminal-python.png" alt="On-Device Interactive Python Terminal" width="230" /><br />
      <sub><b>Embedded Python 3.12 & Interactive stdin</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/09-learn-challenges.png" alt="Multi-Language Coding Challenges" width="230" /><br />
      <sub><b>Multi-Language Challenges (Py · JS · TS)</b></sub>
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
      <sub><b>Multi-File Explorer, Quick Templates & SAF</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/03-intellisense-light.png" alt="GitHub Light Theme" width="230" /><br />
      <sub><b>GitHub Light Theme & Autocomplete</b></sub>
    </td>
  </tr>
</table>

## Language Support

Cursive is built as a **general-purpose, multi-language mobile code editor**—not a single-language IDE.

| Language / Format | Extensions | Syntax, Folding & Brackets | Autocomplete | On-Device Run / Preview |
| :--- | :--- | :---: | :--- | :--- |
| **JavaScript / JSX / JSON** | `.js`, `.mjs`, `.cjs`, `.jsx`, `.json` | Yes | Compact IntelliSense (`Array`, `String`, `Promise`, `console`, `Math`, `JSON`, DOM & workspace symbols) | Sandboxed Web Worker JS Runner |
| **TypeScript / TSX** | `.ts`, `.tsx` | Yes | Compact IntelliSense (types, interfaces, classes & dot methods) | On-Device TypeScript Runner (lazy Sucrase + Worker) |
| **HTML** | `.html`, `.htm` | Yes | Tag & Attribute | Multi-File Live Preview (inlines local CSS & JS) |
| **CSS / SCSS** | `.css`, `.scss` | Yes | Property & Value | Auto-Links Sibling HTML Live Preview |
| **Python** | `.py`, `.pyw` | Yes | Compact IntelliSense (20 stdlib modules, cross-file `.py` imports, chained classes & dot methods) | Embedded Python 3.12 + Interactive `stdin` |
| **C / C++** | `.c`, `.h`, `.cpp`, `.cc`, `.cxx`, `.hpp`, `.hh` | Yes | Compact IntelliSense (STL containers, `#include` headers, structs & classes) | Edit, AI & GitHub Sync |
| **Markdown & Text** | `.md`, `.markdown`, `.txt` | Yes | — | Edit & Per-File Markdown Notepad |

## Key Features

### Mobile-First VS Code–Grade Editor
- **Ergonomic Touch Editing:** Subtle **1px Indent Guides** (toggleable in Settings), wider one-handed **Run button**, **QuickKey Bar Search & Replace**, smart full-indent Backspace, half-screen scroll-past-end, depth-colored bracket pairs, gutter code folding, optional Code Minimap, 7 crisp monospace fonts, and a thumb-zone **QuickKey Bar** (`Tab`, `Shift+Tab`, `Undo`, `Redo`, `()`, `[]`, `{}`, quotes, and more).
- **100% Complete Multi-Language IntelliSense:** Thumb-friendly autocomplete popup built to stay out of your way while typing—covering full Python 3.12 built-ins (20 stdlib modules, cross-file workspace `.py` imports, and chained class/attribute inference), JavaScript (ES2024 + DOM), TypeScript 5.x (all utility types & keywords), HTML5/CSS3, and C/C++20 STL (headers, containers, algorithms, and local structs/classes).
- **Quick File Templates:** Create boilerplate files in one tap from Explorer (`Py`, `JS`, `TS`, `HTML`, `C++`) alongside multi-language starter projects.
- **Keyboard Friendly:** Dedicated Android IME suggestions toggle built to work cleanly with power keyboards like HydraBoard.

### On-Device Execution & Multi-File Live Preview
- **On-Device TypeScript & JavaScript Runner:** Run `.ts`, `.tsx`, `.js`, and `.jsx` offline inside an isolated Blob Web Worker (lazy-loaded Sucrase transpiler, 4-second timeout, 500-line output cap).
- **Multi-File HTML/CSS/JS Live Preview:** Preview `.html` files inside a restricted `sandbox="allow-scripts"` frame that automatically inlines local `<link rel="stylesheet">` and `<script src>` workspace files—or hit Run directly on a `.css` file to preview its sibling HTML page.
- **Built-In Python 3.12 Runtime:** Embedded 64-bit CPython 3.12 (`arm64-v8a`, `x86_64`, **16 KB page-size aligned** for Android 15+) with live streaming `stdout`/`stderr`, interactive `input()`, and cooperative Stop/timeout protection.
- **Real Device Folders:** Open and save multi-file projects directly on your phone using Android's Storage Access Framework (SAF) with a 5 MB safety read cap.

### Themes, Notepad & Optional Modules
- **5-Language Offline A–Z Wiki (1,169 Audited Entries):** Calm, distraction-free offline reference drawer right in the Explorer footer with A–Z index, category pills, instant ranked search, syntax-highlighted examples, and cross-links—covering **Python 3.12 (278)**, **JavaScript ES2024 + DOM (307)**, **TypeScript 5.x (71)**, **HTML5 & CSS3 (291)**, and **C / C++20 STL (222)**.
- **Multi-Language Learn-by-Doing:** Practice with **11 interactive coding challenges** across **Python (5)**, **JavaScript (3)**, and **TypeScript (3)** with syntax-highlighted mini-editors and live on-device test verification.
- **Themes & Colors Studio:** 9 built-in themes (Dark+, One Dark Pro, Dracula, Tokyo Night, Catppuccin Mocha, Nord, GitHub Light, Visual Studio Light, High Contrast) plus a Custom Theme Builder with live preview.
- **Per-File Markdown Notepad:** Keep notes, scratch snippets, or TODOs right alongside any file in your workspace.
- **Optional BYOK AI Coding Assistant:** Works across every language with 11 provider presets (OpenAI, Anthropic, Gemini, OpenRouter, Groq, DeepSeek, Mistral, xAI, Ollama, Custom, and more), persistent per-file or project-scoped chat sessions, automatic secret redaction, and 1-tap **Copy**, **Insert**, or Undo-safe **Replace**.
- **GitHub Sync:** Sync projects with GitHub using a personal access token.

## Security & Privacy Highlights
- **Zero Telemetry, Offline-First:** Your code stays on your device. No analytics, no tracking, no mandatory accounts.
- **Hardware-Backed Key Vault:** API keys and GitHub Personal Access Tokens are encrypted on-device with **Android Keystore AES-256-GCM**.
- **Biometric / Device-Lock Key Protection:** Optional **Settings → Security → Lock API keys** toggle protects key reveal, copy, overwrite, and delete behind Fingerprint, Face Unlock, or Device PIN/Pattern—while keeping normal AI chat frictionless.
- **Strict Backup & Bridge Hygiene:** `android:allowBackup="false"`, scoped internal `FileProvider`, and automatic secret redaction in saved AI sessions.

See [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md) for full details.

## Installation & Verification

1. Open the [Latest Release](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest) and download `Cursive-v1.3.0-signed.apk` (64-bit Android 8.0+ / `arm64-v8a` & `x86_64`).
2. *(Optional)* Verify the APK integrity using the accompanying `.sha256` file:
   ```bash
   sha256sum -c Cursive-v1.3.0-signed.apk.sha256
   ```
3. Tap the downloaded APK on your Android device and allow installation from your browser or file manager.
4. Future official releases are signed with the same permanent release key, so upgrades install cleanly in place without losing your workspace.

## Feedback & Issue Reporting
Found a bug or have an idea for Cursive v1.4?
- [Report a Bug](https://github.com/Sam-Program-362/Cursive-Releases/issues/new?template=bug_report.md)
- [Request a Feature](https://github.com/Sam-Program-362/Cursive-Releases/issues/new?template=feature_request.md)

## License & Rights
**Copyright © 2026 Sam-Program-362. All Rights Reserved.**  
You are welcome to download and use official signed Cursive releases for personal use. Commercial redistribution, rebranding, or unauthorized derivative works are not permitted without prior written permission. See [LICENSE](LICENSE) for full terms.
