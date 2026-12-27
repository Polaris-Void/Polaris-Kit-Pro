<div align="center">

English | [فارسی](README.FA.md)

# Polaris-Kit-Pro ⚡

**All 11 Polaris-Void Windows utilities in one portable, dark, bilingual control hub — one elevation, zero console popups, live log.**

Polaris-Kit-Pro gathers eleven standalone native Windows tools — network fixes, user-folder and driver backups, USB immunization, file renaming, directory auditing and more — behind a single graphical interface. The original Batch, Registry and icon payloads travel inside the executable, every tool runs hidden while its output streams into the in-app log, and each module carries its full English and Persian documentation with it. No installer, no Python, no hunting through eleven repositories.

**Release v5 · app v1.7 · 11 modules · 22 actions · 19 embedded payloads · ≈20 MiB single EXE**

[![Language](https://img.shields.io/badge/Language-Python%203%20%7C%20CustomTkinter-3776AB?logo=python&logoColor=white)](#how-it-works)
[![Portability](https://img.shields.io/badge/Portability-Single--File%20EXE-brightgreen)](#run-it)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy--permissions)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

**⬇ [Download Polaris-Kit-Pro.exe (v5)](https://github.com/Polaris-Void/Polaris-Kit-Pro/releases/download/v5/Polaris-Kit-Pro.exe)** · [The 11 modules](#the-11-modules) · [Features](#features) · [Run it](#run-it) · [Build from source](#build-from-source)

</div>

---

## Why one hub?

Each Polaris-Void utility also lives in its own repository as a small native script — perfect on its own, tedious as a collection: eleven downloads, eleven UAC prompts, eleven console windows flashing open and closed. Polaris-Kit-Pro keeps the scripts exactly as they are and changes everything around them: one download, one elevation at launch, no popups, a live log you can export, and the documentation for every module readable inside the app, in English or Persian.

<table width="100%">
<thead><tr><th align="left"></th><th align="left">Eleven standalone tools</th><th align="left">Polaris-Kit-Pro</th></tr></thead>
<tbody>
<tr><td align="left">Downloads</td><td align="left">one per tool, plus its README</td><td align="left">one portable EXE</td></tr>
<tr><td align="left">Admin prompts</td><td align="left">per tool, per run</td><td align="left">once, at launch</td></tr>
<tr><td align="left">Console windows</td><td align="left">open, scroll, vanish</td><td align="left">none — output streams into the LIVE LOG</td></tr>
<tr><td align="left">Documentation</td><td align="left">on GitHub, if you go back</td><td align="left">embedded, EN + FA, per module</td></tr>
<tr><td align="left">Stopping a run</td><td align="left">close the window and hope</td><td align="left">STOP terminates the whole process tree</td></tr>
<tr><td align="left">Persian</td><td align="left">README only</td><td align="left">full RTL interface, Vazirmatn throughout</td></tr>
</tbody></table>

## What makes it different

- **The originals, byte-exact.** All 19 payloads — 14 Batch scripts, 4 Registry files and the USB brand icon — are embedded Base64-encoded and staged only for the duration of a run, in an unpredictable per-run folder under `%TEMP%\Polaris-Kit-Pro`. What lands on disk is hash-verified (SHA-256) before anything executes, and the staging folder is deleted when the run ends; leftovers from crashed runs older than 24 hours are purged at boot.
- **One elevation, then silence.** The executable requests administrator rights once at launch. After that, every tool runs fully hidden and its output — stdout and stderr merged — streams line by line into the LIVE LOG, with a heartbeat line on long runs so a quiet backup never looks frozen.
- **Documentation that travels.** Each of the 11 modules embeds its complete GitHub README in English and Persian (22 documents), rendered by a built-in Markdown viewer with headings, zebra-striped tables and clickable links — plus an OPEN PROJECT button to the module's own repository.
- **Persian and English are equals.** One click flips the whole interface between English (LTR) and Persian (RTL): labels, module descriptions, action buttons, dialogs and the embedded READMEs, typeset in the bundled Vazirmatn font (loaded privately for the process — nothing is installed system-wide).
- **Guard rails where it matters.** Target folders containing characters that could break or inject into a batch line are rejected with a clear message; restoring user folders asks for in-app confirmation first and merges without overwriting; closing the window mid-run terminates the tool instead of orphaning an elevated process.
- **Vaults you can inspect.** The three backup vaults — user folders, OEM drivers, display drivers — open in an in-app inspector (path, copy-path, refresh, entry list with sizes) instead of sending you to Explorer.

## Features

- **11 modules, 22 actions** — network, backup, drivers, desktop, USB and file tools (table below)
- **Single portable EXE** — runtime, payloads, fonts and documentation inside; nothing to install
- **Single UAC elevation** at launch; no further prompts during the session
- **Zero console popups** — hidden execution, live in-app log, heartbeat on long runs
- **STOP** that terminates the running tool's whole process tree; safe close mid-run
- **Log export** — one click writes a timestamped `Polaris-Kit-Pro-log-*.txt` next to the executable, plus CLEAR
- **Bilingual EN ⇄ فارسی** — instant switch, RTL/LTR layout, Persian digits, Vazirmatn
- **Embedded docs** — full EN + FA README per module, rendered in-app; OPEN PROJECT per module
- **Vault inspector** for the three backup vaults, without opening Explorer
- **Dark neon UI** — CustomTkinter, DPI-aware on Windows 10/11, scrollable module list

<a name="the-11-modules"></a>
## The 11 modules

<table width="100%">
<thead><tr><th align="left">#</th><th align="left">Module</th><th align="left">Actions</th><th align="left">Admin tool</th><th align="left">Target folder</th><th align="left">What it does</th></tr></thead>
<tbody>
<tr><td align="left"><strong>01</strong></td><td align="left"><strong>NCSI No-Internet Fix</strong><br>NET</td><td align="left">Disable probing · Enable probing · Restart NLA service</td><td align="center">yes</td><td align="center">—</td><td align="left">Fixes false “No Internet” alerts (globe icon / yellow bang while the web works), stops captive-portal popups and controls Microsoft active probing — no reboot.</td></tr>
<tr><td align="left"><strong>02</strong></td><td align="left"><strong>User Folders Backup</strong><br>BACKUP</td><td align="left">Backup now · Restore (merge) · View vault</td><td align="center">yes</td><td align="center">—</td><td align="left">Backs up Desktop, Downloads, Documents, Pictures, Music and Videos to <code>C:\User Backup</code> with Robocopy; real paths are resolved from the registry (OneDrive-aware). Restore merges back and never overwrites.</td></tr>
<tr><td align="left"><strong>03</strong></td><td align="left"><strong>Spotlight Icon Toggle</strong><br>DESKTOP</td><td align="left">Hide icon · Show icon · Restart Explorer</td><td align="center">no</td><td align="center">—</td><td align="left">Removes the “Learn about this picture” desktop icon via current-user registry flags while keeping Spotlight wallpapers alive.</td></tr>
<tr><td align="left"><strong>04</strong></td><td align="left"><strong>OEM Driver Backup</strong><br>DRIVERS</td><td align="left">Backup all OEM · Restore drivers · View vault</td><td align="center">yes</td><td align="center">—</td><td align="left">Exports every third-party OEM driver with DISM to <code>%SystemDrive%\Backup_Driver</code> and reinstalls them in bulk with PnPUtil — run it before reinstalling Windows.</td></tr>
<tr><td align="left"><strong>05</strong></td><td align="left"><strong>Display Driver Backup</strong><br>DRIVERS</td><td align="left">Backup display · Restore display · View vault</td><td align="center">yes</td><td align="center">—</td><td align="left">Surgical backup/restore of GPU display-class drivers only: filters the Display class GUID and exports matching <code>oem*.inf</code> packages to <code>%SystemDrive%\Backup_Display_Driver</code>.</td></tr>
<tr><td align="left"><strong>06</strong></td><td align="left"><strong>USB Immunizer</strong><br>USB</td><td align="left">Immunize target</td><td align="center">yes</td><td align="center">drive root</td><td align="left">Blocks auto-created junk folders (e.g. <code>Android</code>, System Volume Information) with hidden/system decoy files, and brands the stick with a custom icon and label.</td></tr>
<tr><td align="left"><strong>07</strong></td><td align="left"><strong>DNS + Proxy Reset</strong><br>NET</td><td align="left">Reset DNS+proxy</td><td align="center">yes</td><td align="center">—</td><td align="left">Resets DNS to automatic (DHCP) on all adapters, disables the system proxy and flushes the resolver cache — first aid for “connected but nothing loads”.</td></tr>
<tr><td align="left"><strong>08</strong></td><td align="left"><strong>Image + Video Renamer</strong><br>FILES</td><td align="left">Images → .JPG · Videos → .MP4</td><td align="center">no</td><td align="center">yes</td><td align="left">Recursively renames 50+ image extensions to <code>.jpg</code> and 40+ video extensions to <code>.mp4</code> (extension only — no re-encoding). Name clashes get <code>(1)</code>, <code>(2)</code> suffixes; nothing is overwritten or deleted.</td></tr>
<tr><td align="left"><strong>09</strong></td><td align="left"><strong>Directory Tree Exporter</strong><br>AUDIT</td><td align="left">Export tree</td><td align="center">no</td><td align="center">yes</td><td align="left">Maps a folder into a visual UTF-8 tree report with file sizes and creation/modification dates, plus a stats summary.</td></tr>
<tr><td align="left"><strong>10</strong></td><td align="left"><strong>SHA-256 Tree Auditor</strong><br>AUDIT</td><td align="left">Run SHA-256 audit</td><td align="center">no</td><td align="center">yes</td><td align="left">Everything the Tree Exporter does, plus a SHA-256 checksum for every file — prove integrity, detect corruption or tampering. Locked files are tagged, never fatal.</td></tr>
<tr><td align="left"><strong>11</strong></td><td align="left"><strong>Subfolder Unpacker</strong><br>FILES</td><td align="left">Unpack to parent</td><td align="center">no</td><td align="center">yes</td><td align="left">Flattens a folder: moves every file from all nested subfolders into the selected root and removes the emptied subdirectories.</td></tr>
</tbody></table>

“Admin tool” marks modules whose underlying script needs elevation; the app itself asks once at launch regardless, so a session is never interrupted mid-work. Each module's OPEN PROJECT button leads to its standalone repository.

<a name="run-it"></a>
## Run it

1. **Download** [`Polaris-Kit-Pro.exe`](https://github.com/Polaris-Void/Polaris-Kit-Pro/releases/download/v5/Polaris-Kit-Pro.exe) from the **v5** release (≈20 MiB) and put it anywhere — it is portable.
2. **Run it** and accept the single UAC prompt.
3. **Pick a module** from the MODULES column; read its description, or open its full README (EN/FA toggle) inside the app.
4. **Lock a target folder** with BROWSE if the module needs one (USB Immunizer, Renamer, Tree Exporter, SHA-256 Auditor, Unpacker) — for the USB tool, pick the drive root.
5. **Click an action** and watch the LIVE LOG. STOP terminates the run; EXPORT saves the log next to the executable; the language button (top right) flips EN ⇄ فارسی at any time.

> **Before you click:** several modules change real things — driver restore, DNS/proxy reset, USB immunization (writes decoy files and `autorun.inf` to the target root), bulk renaming and unpacking (files move). Read the module's embedded README first, and keep a backup of anything irreplaceable. See [SECURITY.md](SECURITY.md).

<a name="build-from-source"></a>
## Build from source

The source lives in the `Polaris-Kit-Pro/` folder. On Windows with Python 3.10+ (added to PATH):

1. Run `Build-EXE.bat` in that folder. It installs the runtime dependencies from `requirements.txt` (CustomTkinter, Pillow, arabic-reshaper, python-bidi) plus PyInstaller, then builds a one-file, windowed executable with the admin manifest, icon and Vazirmatn fonts bundled.
2. The result is `dist\Polaris-Kit-Pro.exe` — the same portable single file as the release.

For development, install the requirements and run `Polaris-Kit.py` directly; note that tool execution itself needs Windows, and `payloads.py` must sit next to it.

<a name="how-it-works"></a>
## How it works

1. **Elevate once, before any window** — DPI awareness is set, administrator rights are requested, and the bundled Vazirmatn fonts are loaded privately for the process.
2. **One registry, 11 modules** — each module declares its title, category, bilingual description, project URL and actions (script / registry / command / vault). The sidebar, action buttons and docs viewer are all derived from that registry.
3. **Stage, verify, run, purge** — an action's payload is decoded into a fresh, unpredictable per-run folder under `%TEMP%\Polaris-Kit-Pro`, SHA-256-verified against the embedded bytes, executed hidden with output streamed to the log, and deleted afterwards. For folder-targeted scripts the target path is patched in and re-validated at dispatch time.
4. **Consent where it counts** — user-folder restore asks in-app first; the answer is piped to the tool's own prompt, so there is still no console window.
5. **Docs and vaults in-app** — the Markdown renderer and the vault inspector are part of the app; the only time a browser opens is when you click GitHub or OPEN PROJECT.

## Project structure

```
Polaris-Kit-Pro/
├── README.md / README.FA.md   ← this file and its Persian twin
├── LICENSE                    ← Apache License 2.0
├── SECURITY.md                ← security policy & legal disclaimer
└── Polaris-Kit-Pro/
    ├── Polaris-Kit.py         ← the app: UI, i18n, docs renderer, runner (v1.7)
    ├── payloads.py            ← 19 embedded payloads, Base64 (14 .bat · 4 .reg · 1 .ico)
    ├── Build-EXE.bat          ← one-click PyInstaller build → dist\Polaris-Kit-Pro.exe
    ├── requirements.txt       ← customtkinter · pillow · arabic-reshaper · python-bidi
    ├── fonts/                 ← Vazirmatn Regular + Bold (bundled into the EXE)
    ├── icon.ico               ← application icon
    └── gh.png                 ← GitHub button mark
```

<a name="privacy--permissions"></a>
## Privacy & permissions

Polaris-Kit-Pro has **no telemetry, no accounts and no network activity of its own** — the only outbound action is opening your browser when you click GitHub or a module's OPEN PROJECT button. (The badges above are images served by shields.io when you read this README on GitHub; the app itself loads nothing.)

What it does touch, by design and only when you run an action:

<table width="100%">
<thead><tr><th align="left">Where</th><th align="left">What happens</th></tr></thead>
<tbody>
<tr><td align="left">Administrator rights</td><td align="left">Requested once at launch (UAC); every tool inherits the elevated session.</td></tr>
<tr><td align="left"><code>%TEMP%\Polaris-Kit-Pro</code></td><td align="left">Per-run staging folder for the payload being executed; hash-verified, deleted after the run, stale leftovers purged after 24 h.</td></tr>
<tr><td align="left"><code>C:\User Backup</code></td><td align="left">User-folder backup vault (module 02); restore merges back without overwriting.</td></tr>
<tr><td align="left"><code>%SystemDrive%\Backup_Driver</code> · <code>%SystemDrive%\Backup_Display_Driver</code></td><td align="left">OEM and display driver vaults (modules 04–05).</td></tr>
<tr><td align="left">Your target folder</td><td align="left">Only for folder modules: decoy/branding files (USB), renamed extensions, tree/audit reports, or files moved up by the Unpacker.</td></tr>
<tr><td align="left">Registry / network settings</td><td align="left">Only via the modules you run: NCSI probing, Spotlight icon, DNS/proxy reset.</td></tr>
<tr><td align="left">Next to the EXE</td><td align="left">The timestamped log file, only when you press EXPORT.</td></tr>
</tbody></table>

## Requirements

- **Windows 10 or 11** (the app is made for them; tool execution is Windows-only)
- **Administrator access** — one UAC prompt at launch
- **Nothing else for the EXE** — PowerShell, Robocopy, DISM, PnPUtil and the other tools it drives are standard Windows components
- **To build:** Windows + Python 3.10+ and an internet connection for the one-time dependency install

## FAQ

**Why does it ask for admin even for modules that don't need it?**
So it asks exactly once. Several modules (backups, drivers, network) genuinely need elevation; asking at launch keeps every later action prompt-free. If you only want a no-admin tool, its standalone repository runs without the hub.

**Does the Renamer convert my photos and videos?**
No — it renames extensions only (e.g. `.png` → `.jpg` in name, not in content). Nothing is re-encoded, overwritten or deleted, and clashes get numbered suffixes.

**Where do backups go, and can I look inside?**
User folders to `C:\User Backup`, OEM drivers to `%SystemDrive%\Backup_Driver`, display drivers to `%SystemDrive%\Backup_Display_Driver`. Each has a VIEW VAULT action that inspects the folder inside the app.

**Is it safe to stop a long backup?**
STOP terminates the tool's whole process tree (including children like Robocopy or DISM), and closing the window mid-run does the same instead of leaving an elevated process orphaned. A partially written backup may still need a re-run.

**Does it phone home?**
No. No telemetry, no update checks, no network calls — a browser opens only when you click GitHub or OPEN PROJECT.

**Why is the release called v5 while the app says v1.7?**
The GitHub release tag (v5) and the in-app edition version (v1.7, shown in the boot log) are numbered independently; the v5 release asset is the current build.

## Acknowledgements

- **[Vazirmatn](https://github.com/rastikerdar/vazirmatn)** by Saber Rastikerdar — the voice of the interface, Persian and Latin alike.
- **[CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)** — the modern Tk widgets the hub is built with.
- The eleven standalone Polaris-Void utilities this hub gathers — each linked from its module's OPEN PROJECT button.

<a name="license"></a>
## License

Polaris-Kit-Pro is released under the [Apache License 2.0](LICENSE). The
[security policy](SECURITY.md) supplements its warranty and liability
terms; report vulnerabilities through the repository's Issues tab.
