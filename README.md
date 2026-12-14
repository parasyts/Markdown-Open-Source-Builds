# my-version — builds

Portable/installable builds of **my-version**, a Markdown editor/viewer (Electron).
This repository contains **only the binaries** — no source code.

## Latest release

**v1.1.0** → [Releases](../../releases/tag/v1.1.0)

## Linux (.deb — recommended)

```bash
sudo apt install ./my-version_1.1.0_amd64.deb
# or: sudo dpkg -i my-version_1.1.0_amd64.deb
```

Installs like a normal desktop application:
- App files in `/opt/my-version`, launcher `my-version` in `/usr/bin`
- Desktop entry registered with MIME type `text/markdown` → appears in "Open with..." and can be set as default for `.md`
- Icon included; the Chromium sandbox (`chrome-sandbox`) is configured automatically on install
- Runtime libraries declared as dependencies (gtk3, nss, alsa, ...)

## Windows (portable)

Unzip `my-version-win32-x64.zip` and run `my-version.exe`.
- No installer, no admin rights required. Copy the whole folder, not just the `.exe`.
- Unsigned: Windows SmartScreen may show "Unknown publisher" on first run (More info → Run anyway).

Source (private): https://github.com/parasyts/Markdown-Open-Source
