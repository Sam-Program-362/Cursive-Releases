# Changelog

All notable releases of **Cursive** are documented here.

## v1.2.0 (2026-12-28)
- **Universal Compact IntelliSense (Python, JS/TS, C/C++):** Added 20 curated Python stdlib modules with tab-stop snippets, cross-file workspace `.py` import scanning, chained attribute type inference (`library.Books.`), JavaScript/TypeScript completions (`Array`, `String`, `Promise`, `console`, `Math`, `JSON`, DOM, and workspace symbols), and C/C++ completions (`#include` headers, STL containers, and local structs/classes).
- **On-Device TypeScript Runner:** Run `.ts` and `.tsx` files offline via a lazy-loaded Sucrase transpiler feeding the isolated Blob Web Worker sandbox.
- **Multi-File HTML/CSS/JS Live Preview:** Running `.html` automatically inlines local `<link rel="stylesheet">` and `<script src>` files from your workspace into the sandboxed preview frame; running `.css` previews its sibling HTML page automatically.
- **Quick File Templates & Starter Workspace Refresh:** Added a 1-tap 5-language Quick File Template bar (`Py`, `JS`, `TS`, `HTML`, `C++`) in Explorer, TypeScript starter templates, and refreshed starter examples (`types-demo.ts`, `vectors.cpp`).
- **Multi-Language Learn-by-Doing:** Expanded built-in interactive challenges to **11 challenges across 3 tracks**—Python (5), JavaScript (3), and TypeScript (3)—with dynamic language syntax highlighting and live on-device test evaluation.
- **CI & Dependency Hardening:** Upgraded `vitest` to `4.1.12` (eliminating dev-only critical advisories; 0 production vulnerabilities) and added explicit read-only `permissions` to CI workflows.

## v1.1.2 (2026-12-28)
- **Bug Fix:** Fixed Android SAF device-folder write reliability and empty-workspace persistence edge cases.

## v1.1.1 (2026-12-28)
- **Fixed Workspace Persistence & Zero Template Respawn:** Workspace edits, file creations, renames, and deletions now auto-save immediately (and flush on app background/close), and deleting all files keeps your workspace cleanly empty on reopen instead of re-injecting starter templates.
- **Real Android Device Folder Storage (SAF):** Added an **Open Device Folder** bar in Explorer (and empty editor state) to open any real Android storage folder via Storage Access Framework, auto-reconnect on launch, and sync edits, new files, folders, renames, and deletions directly to device storage.

## v1.1.0 (2026-12-28)
- **Smarter Compact IntelliSense:** Scaled popup +15% for easier thumb selection while staying compact, tightened mobile trigger delay, added syntax-tree string/comment suppression (preserving f-string expressions), dot-triggered `str`/`list`/`dict`/`set` built-ins with type inference, and local class/instance/subclass discovery.
- **Persistent AI Chat Sessions & 1-Tap Replace:** Added per-file and whole-project chat persistence with automatic secret redaction, a **New Session** reset control, and 1-tap Undo-safe **Replace** alongside **Copy** and **Insert**.
- **Biometric / Device-Lock API Key Protection:** Added an optional **Settings → Security → Lock API keys** toggle backed by AndroidX Biometric + Device Credential (Android 8–15 safe) with a 45-second unlock grace window and a `Locked` status indicator.
- **Security Hardening:** Moved JavaScript execution into an isolated Blob Web Worker sandbox (4 s timeout, 500-line output cap, shadowed globals), added a 5 MB SAF file read limit, and sanitized vault error messages.

## v1.0.0 (2026-12-28)
- Initial permanent-keystore signed release of **Cursive** for 64-bit Android (`arm64-v8a`, `x86_64`, 16 KB page-size aligned).
- VS Code–grade mobile CodeMirror 6 editor, embedded Python 3.12 runtime, interactive terminal, SAF device folder support, Themes & Colors Studio (9 presets + Custom Builder), per-file Markdown Notepad, BYOK AI Assistant, Learn-by-Doing challenges, and GitHub Sync.
