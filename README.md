<div align="center">

<img src="assets/cursive-logo.png" alt="Cursive Logo" width="112" height="112" />

# Cursive

**A fast, 100% on-device multi-language Android code editor designed for professional mobile development.**

[![Latest Release](https://img.shields.io/github/v/release/Sam-Program-362/Cursive-Releases?style=for-the-badge&color=007ACC&label=Download)](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(64--bit)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest)
[![Languages](https://img.shields.io/badge/Languages-JS%20%C2%B7%20TS%20%C2%B7%20HTML%20%C2%B7%20CSS%20%C2%B7%20Python%20%C2%B7%20C%2FC%2B%2B%20%C2%B7%20MD-6366F1?style=for-the-badge)](#language-support)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-333333?style=for-the-badge)](LICENSE)

[Download Latest Signed APK](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest) · [Language Support](#language-support) · [Changelog](CHANGELOG.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Report an Issue](https://github.com/Sam-Program-362/Cursive-Releases/issues/new?template=bug_report.md)

</div>

> **About this repository:** This is the official public release hub, documentation portal, and issue tracker for **Cursive**. Official signed Android APKs and SHA-256 checksums are published under [Releases](https://github.com/Sam-Program-362/Cursive-Releases/releases). Application source code is maintained privately; see [LICENSE](LICENSE) for usage terms.

## Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/01-editor-dark.png" alt="Dark+ Editor with Indent Guides and QuickKey Bar" width="230" /><br />
      <sub><b>Dark+ Editor, Indent Guides & QuickKey Bar</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/13-search-replace.png" alt="QuickKey Bar Search and Replace" width="230" /><br />
      <sub><b>QuickKey Bar Search & Replace</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/08-explorer-drawer.png" alt="Explorer with Templates, SAF and Wiki Footer" width="230" /><br />
      <sub><b>Explorer, Templates, SAF & Wiki Footer</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/14-wiki-az-index.png" alt="5-Language Offline Reference Wiki A-Z Index" width="230" /><br />
      <sub><b>5-Language Offline Reference Wiki (A–Z)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/15-wiki-article-reader.png" alt="Offline Wiki Article View with Examples and Cross-Links" width="230" /><br />
      <sub><b>Wiki Article View, Examples & Cross-Links</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/10-intellisense-js-ts.png" alt="Multi-Language Compact IntelliSense" width="230" /><br />
      <sub><b>Multi-Language Compact IntelliSense</b></sub>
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
      <img src="assets/screenshots/04-terminal-python.png" alt="Embedded Python 3.12 Terminal" width="230" /><br />
      <sub><b>Embedded Python 3.12 & Interactive stdin</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/09-learn-challenges.png" alt="Interactive Coding Challenges" width="230" /><br />
      <sub><b>Interactive Challenges (Py · JS · TS)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/05-ai-chat-replace.png" alt="Persistent AI Chat and Undo-Safe Replace" width="230" /><br />
      <sub><b>Persistent AI Chat & Undo-Safe Replace</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/06-biometric-key-lock.png" alt="Biometric and Device-Lock API Key Protection" width="230" /><br />
      <sub><b>Biometric / Device-Lock Key Protection</b></sub>
    </td>
  </tr>
</table>

## Language Support

Cursive is a general-purpose, multi-language mobile code editor with built-in offline language reference documentation.

| Language / Format | Extensions | Autocomplete | Offline Reference Wiki | On-Device Execution / Preview |
| :--- | :--- | :--- | :---: | :--- |
| **Python** | `.py`, `.pyw` | Full Python 3.12 built-ins, 20 stdlib modules, cross-file workspace imports, and chained method inference | 278 entries | Embedded Python 3.12 runtime with interactive `stdin` |
| **JavaScript / JSX / JSON** | `.js`, `.mjs`, `.cjs`, `.jsx`, `.json` | ES2024 built-ins, DOM APIs, and workspace symbols | 307 entries | Isolated on-device JavaScript runner |
| **TypeScript / TSX** | `.ts`, `.tsx` | TypeScript 5.x utility types, keywords, interfaces, classes, and dot methods | 71 entries | Isolated on-device TypeScript runner |
| **HTML** | `.html`, `.htm` | HTML5 tags and attributes | 291 entries (HTML5 & CSS3) | Multi-file live preview (inlines local CSS & JS) |
| **CSS / SCSS** | `.css`, `.scss` | CSS3 properties, selectors, and values | Included above | Auto-links sibling HTML live preview |
| **C / C++** | `.c`, `.h`, `.cpp`, `.cc`, `.cxx`, `.hpp`, `.hh` | C++20 STL headers, containers, algorithms, and local structs/classes | 222 entries | Editing, AI assistant, and GitHub sync |
| **Markdown & Text** | `.md`, `.markdown`, `.txt` | Syntax highlighting and folding | — | Editing and per-file Markdown Notepad |

## Key Features

### Mobile-First Code Editor
- **Ergonomic Touch Editing:** Subtle 1px indent guides (configurable in Settings), widened Run control, QuickKey Bar Search & Replace, smart full-indent Backspace, half-screen scroll-past-end, depth-colored bracket pairs, gutter code folding, optional Code Minimap, 7 monospace fonts, and a thumb-accessible QuickKey Bar (`Tab`, `Shift+Tab`, `Undo`, `Redo`, `()`, `[]`, `{}`, quotes, and common operators).
- **Complete Multi-Language IntelliSense:** Compact, touch-friendly autocomplete covering Python 3.12 built-ins and standard library modules, cross-file Python imports, chained attribute/method inference, JavaScript (ES2024 and DOM), TypeScript 5.x utility types and keywords, HTML5/CSS3, and C/C++20 STL.
- **Quick File Templates:** Create starter files in one tap from the Explorer (`Py`, `JS`, `TS`, `HTML`, `C++`) alongside multi-language starter projects.
- **Keyboard Compatibility:** Dedicated Android IME suggestions toggle for reliable operation with third-party and hardware keyboards.

### Built-In Offline Reference Wiki (1,169 Entries)
- **Complete 5-Language Documentation:** Accessible directly from the Explorer footer with zero network dependency.
- **Fast Navigation:** Alphabetical A–Z index, category filters, ranked offline search, syntax-highlighted code examples, usage notes, and cross-linked related topics.
- **Coverage:** Python 3.12 (278 entries), JavaScript ES2024 & DOM (307 entries), TypeScript 5.x (71 entries), HTML5 & CSS3 (291 entries), and C / C++20 STL (222 entries).

### On-Device Execution & Live Preview
- **On-Device TypeScript & JavaScript Runner:** Execute `.ts`, `.tsx`, `.js`, and `.jsx` files offline in an isolated execution sandbox with a 4-second timeout and 500-line output cap.
- **Multi-File HTML/CSS/JS Live Preview:** Render `.html` files inside a restricted preview frame that automatically inlines local `<link rel="stylesheet">` and `<script src>` workspace files, or execute directly from a `.css` file to preview its sibling HTML document.
- **Embedded Python 3.12 Runtime:** Integrated 64-bit CPython 3.12 (`arm64-v8a` and `x86_64`, 16 KB page-size aligned for Android 15+) with streaming `stdout`/`stderr`, interactive `input()`, and cooperative stop/timeout controls.
- **Android Device Folder Storage (SAF):** Open, edit, and save multi-file projects directly on device storage via Android's Storage Access Framework with a 5 MB per-file read limit.

### Learning, Customization & Optional Integrations
- **Interactive Coding Challenges:** 11 built-in exercises across Python (5), JavaScript (3), and TypeScript (3) with syntax-highlighted mini-editors and on-device test verification.
- **Themes & Colors Studio:** 9 built-in themes (Dark+, One Dark Pro, Dracula, Tokyo Night, Catppuccin Mocha, Nord, GitHub Light, Visual Studio Light, High Contrast) plus a Custom Theme Builder with live preview.
- **Per-File Markdown Notepad:** Store documentation, code snippets, and task notes alongside any workspace file.
- **Optional BYOK AI Coding Assistant:** Supports 11 provider presets (OpenAI, Anthropic, Gemini, OpenRouter, Groq, DeepSeek, Mistral, xAI, Ollama, Custom, and more) with persistent per-file or project-scoped sessions, automatic secret redaction, and one-tap **Copy**, **Insert**, or Undo-safe **Replace**.
- **GitHub Sync:** Synchronize workspace projects with GitHub repositories using a personal access token.

## Security & Privacy Highlights
- **Offline-First & Zero Telemetry:** All code, notes, and offline documentation remain on your device. No analytics, tracking, or mandatory accounts.
- **Hardware-Backed Key Vault:** API keys and GitHub Personal Access Tokens are encrypted on-device with **Android Keystore AES-256-GCM**.
- **Biometric / Device-Lock Key Protection:** Optional **Settings → Security → Lock API keys** setting protects key reveal, copy, overwrite, and deletion behind Fingerprint, Face Unlock, or Device PIN/Pattern while keeping standard AI chat sessions uninterrupted.
- **Backup & Storage Safeguards:** Cloud backup exclusion (`android:allowBackup="false"`), scoped file sharing, and automatic secret redaction in saved AI sessions.

See [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md) for complete details.

## Installation & Verification

1. Open the [Latest Release](https://github.com/Sam-Program-362/Cursive-Releases/releases/latest) and download `Cursive-v1.3.0-signed.apk` (64-bit Android 8.0+ / `arm64-v8a` & `x86_64`).
2. *(Optional)* Verify package integrity using the accompanying `.sha256` checksum file:
   ```bash
   sha256sum -c Cursive-v1.3.0-signed.apk.sha256
   ```
3. Open the downloaded APK on your Android device and approve installation from your browser or file manager.
4. Official releases are signed with the same permanent release key so upgrades install cleanly in place without data loss.
5. *(Optional)* For automatic release update tracking on Android, add `https://github.com/Sam-Program-362/Cursive-Releases` to [Obtainium](https://github.com/ImranR98/Obtainium). Independent scan report for v1.3.0: [VirusTotal (0 / 60)](https://www.virustotal.com/gui/file/cb7549566f1f79769c3815cd047c25a5096feef7276f2a0df21895f079d6c5ec).

## Feedback & Issue Reporting
To report an issue or submit a feature request for a future release:
- [Report a Bug](https://github.com/Sam-Program-362/Cursive-Releases/issues/new?template=bug_report.md)
- [Request a Feature](https://github.com/Sam-Program-362/Cursive-Releases/issues/new?template=feature_request.md)

## License & Rights
**Copyright © 2026 Sam-Program-362. All Rights Reserved.**  
Official signed Cursive releases are provided for personal use. Commercial redistribution, rebranding, or unauthorized derivative works are not permitted without prior written permission. See [LICENSE](LICENSE) for full terms.
