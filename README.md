# Markdown Viewer OpenSource — builds

Builds of **Markdown Viewer OpenSource** (previously named `my-version`), a Markdown editor/viewer (Electron).
This repository contains **only the binaries** — no source code.

## Latest release

**v2.0.0** → [Releases](../../releases/tag/v2.0.0) — split view with live preview while you type, Markdown editing shortcuts (Ctrl+B/I/K, list continuation), find & replace, drag & drop to open, font-size and reading-width controls, and a "Check document" validator (markdown structure + code-block balance).

## Linux (.deb — recommended)

```bash
sudo apt install ./markdown-viewer-opensource_2.0.0_amd64.deb
```

Installs like a normal desktop application:
- App files in `/opt/markdown-viewer-opensource`, launcher `markdown-viewer-opensource` in `/usr/bin`
- Desktop entry "Markdown Viewer OpenSource" with MIME type `text/markdown` → appears in "Open with..."
- Icon included; the Chromium sandbox (`chrome-sandbox`) is configured automatically on install
- Runtime libraries declared as dependencies (gtk3, nss, alsa, ...)
- `Conflicts: my-version` → the old package (if installed) is removed automatically

Tip: after installing, re-set the default for `.md` if your desktop still points to the old package:
`xdg-mime default markdown-viewer-opensource.desktop text/markdown`

## Windows (portable)

Unzip `markdown-viewer-opensource-win32-x64.zip` and run `markdown-viewer-opensource.exe`.
- No installer, no admin rights required. Copy the whole folder, not just the `.exe`.
- Unsigned: Windows SmartScreen may show "Unknown publisher" on first run (More info → Run anyway).

Source (private): https://github.com/parasyts/Markdown-Open-Source
