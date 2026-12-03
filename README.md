<p align="center"><img src="icon.png" width="96" alt="Oz Script Dev icon"></p>

# Oz Script Dev

A script editor for Windows that puts three tools in one window: a file manager for your server (SFTP, FTP or FTPS), a VS Code-style editor, and a Claude chat that can read and edit your files, local and on the server.

<p align="center"><img src="images/layout.png" width="760" alt="Oz Script Dev: local and server file trees on the left, the editor with tabs in the middle, and the Claude chat on the right"></p>

## Download

**[⬇ Latest release](https://github.com/Ozmao/oz-script-dev-releases/releases/latest)**

- **`OzScriptDev-Setup-<version>.exe`** installs the app with a Start-menu shortcut.
- **`OzScriptDev-Portable-<version>.exe`** runs straight from wherever you put it, with nothing to install.

It needs 64-bit Windows 10 or 11. The exe isn't code-signed yet, so Windows SmartScreen may warn the first time. Click **More info → Run anyway**. The app doesn't update itself yet: download the new version and install it over the old one.

## Getting started

1. **Sign in to Claude (⚙ Settings).** By default the app uses your own Claude Pro/Max subscription through [Claude Code](https://claude.com/claude-code). If you don't have Claude Code yet, open PowerShell and run `irm https://claude.ai/install.ps1 | iex`, then click **Sign in with Claude**. You can switch to your own Anthropic API key instead if you'd rather pay per use.
2. **📁 Open Folder** and pick a local project folder.
3. **🌐 Sites:** add your server (protocol, host, port, username, password or SSH key), then **Save & Connect**.

Your server passwords and API key are stored encrypted on your own PC (in `%APPDATA%\oz-script-dev`) and are never sent anywhere but your own server and Claude.

## What it does

- **File manager:** browse your server, drag files and folders between your PC and the server, and see uploads and downloads in a Transfers panel. When a file already exists it asks, or sends only newer files.
- **Edit server files directly:** open a file on the server, change it, and Ctrl+S uploads it.
- **Editor:** built on Monaco, the editor inside VS Code: syntax highlighting for Lua, PHP, JS/TS, Python, HTML, CSS, SQL and many more, tabs, find/replace and multi-cursor editing. Ctrl+P jumps to any file.
- **Claude chat (Ctrl+L):** Claude sees your open tab and selection, and can read, search and edit files in your folder and on the server. Every change opens as a side-by-side diff to **Apply** or **Reject** first. Claude can't reach anything outside the open folder and server folder.
- **Screenshots for Claude:** capture a window or screen, mark the problem, and send it with your message.
- **Continue from your phone:** Remote Control shows a QR code that opens the chat in the Claude app.
- **Check & Run (F7 / F5):** find errors in a script or run it and see the output. Lua (including FiveM's CfxLua extras), JavaScript, TypeScript and JSON work out of the box; Python, PHP, PowerShell, Bash, C/C++, Go, Rust, Java and C# use the tools installed on your PC.
- **Stays connected all day:** keep-alive, automatic reconnect after a drop or sleep, and no freezing on a dead connection.
- **Safe with servers:** SFTP host keys are checked the first time and every time after, like WinSCP.
- **Oz UI themes:** Ozmao, Offline RP, Midnight, Emerald, Crimson and Daylight.

## Source code

Oz Script Dev is free software under the [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html) license. Every release has the full source code attached as `OzScriptDev-<version>-source.zip`. Build it with `npm install` and then `npm run dist:win`.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Ozmao/oz-script-dev-releases/issues).
