# Changelog

All notable releases of **Cursive** are documented in this file.

## v1.3.0 (2026-12-29)
- **Built-In 5-Language Offline Reference Wiki (1,169 Entries):** Added a dedicated offline A–Z reference reader accessible from the Explorer footer with category filters, instant ranked search, syntax-highlighted examples, usage notes, and clickable cross-links across **Python 3.12** (278 entries), **JavaScript ES2024 & DOM** (307 entries), **TypeScript 5.x** (71 entries), **HTML5 & CSS3** (291 entries), and **C / C++20 STL** (222 entries).
- **Complete Multi-Language IntelliSense Expansion:** Expanded built-in autocomplete coverage across Python 3.12, JavaScript (ES2024 & DOM), TypeScript 5.x, and C++20 STL, including improved chained and variable method suggestions.
- **Mobile Editor Ergonomics:** Added subtle 1px indent guides with a toggle in Settings, a wider Run button for improved touch accuracy, and a QuickKey Bar Search & Replace control.

## v1.2.0 (2026-12-28)
- **Universal Compact IntelliSense (Python, JS/TS, C/C++):** Added 20 curated Python standard library modules with tab-stop snippets, cross-file workspace `.py` import scanning, chained attribute type inference, JavaScript/TypeScript completions (`Array`, `String`, `Promise`, `console`, `Math`, `JSON`, DOM, and workspace symbols), and C/C++ completions (`#include` headers, STL containers, and local structs/classes).
- **On-Device TypeScript Runner:** Added offline execution for `.ts` and `.tsx` files inside an isolated on-device sandbox.
- **Multi-File HTML/CSS/JS Live Preview:** Running `.html` automatically inlines local `<link rel="stylesheet">` and `<script src>` workspace files into the sandboxed preview frame; running `.css` previews its sibling HTML page automatically.
- **Quick File Templates & Starter Workspace Refresh:** Added a one-tap 5-language Quick File Template bar (`Py`, `JS`, `TS`, `HTML`, `C++`) in Explorer alongside refreshed starter templates.
- **Multi-Language Learn-by-Doing:** Expanded built-in interactive challenges to **11 challenges across 3 tracks**—Python (5), JavaScript (3), and TypeScript (3)—with language-aware syntax highlighting and live on-device test evaluation.

## v1.1.2 (2026-12-28)
- **Bug Fix:** Improved Android SAF device-folder write reliability and empty-workspace persistence handling.

## v1.1.1 (2026-12-28)
- **Workspace Persistence:** Workspace edits, file creations, renames, and deletions auto-save immediately and flush when backgrounded; clearing all files preserves an empty workspace on relaunch.
- **Android Device Folder Storage (SAF):** Added an **Open Device Folder** option in Explorer to open device folders via Android's Storage Access Framework, reconnect automatically on launch, and synchronize edits directly to device storage.

## v1.1.0 (2026-12-28)
- **Enhanced Compact IntelliSense:** Enlarged autocomplete popup by 15% for touch accuracy, added string/comment context filtering (preserving f-string expressions), dot-triggered `str`/`list`/`dict`/`set` built-ins with type inference, and local class/instance/subclass discovery.
- **Persistent AI Chat Sessions & One-Tap Replace:** Added per-file and project-scoped chat persistence with automatic secret redaction, a **New Session** control, and one-tap Undo-safe **Replace** alongside **Copy** and **Insert**.
- **Biometric / Device-Lock API Key Protection:** Added an optional **Settings → Security → Lock API keys** setting supporting Fingerprint, Face Unlock, or Device PIN/Pattern with a 45-second unlock window.
- **Security Hardening:** Isolated JavaScript execution in a sandboxed runtime (4-second timeout, 500-line output cap), added a 5 MB per-file SAF read limit, and sanitized vault error messages.

## v1.0.0 (2026-12-28)
- Initial signed release of **Cursive** for 64-bit Android (`arm64-v8a`, `x86_64`, 16 KB page-size aligned).
- Full-featured mobile code editor, embedded Python 3.12 runtime, interactive terminal, Android SAF device folder support, Themes & Colors Studio (9 presets + Custom Builder), per-file Markdown Notepad, optional BYOK AI Assistant, interactive coding challenges, and GitHub Sync.
