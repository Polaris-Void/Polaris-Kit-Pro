<div align="center">

English | [فارسی](README.FA.md)

</div>

# Polaris-Kit-Pro ⚡

[![Language](https://img.shields.io/badge/Language-Python%203%20%7C%20CustomTkinter-3776AB?logo=python&logoColor=white)](#)
[![Architecture](https://img.shields.io/badge/Architecture-x64-555555)](#)
[![Portability](https://img.shields.io/badge/Portability-Single--File%20EXE-brightgreen)](#)

A centralized, single-executable administrative control hub that integrates all **Polaris-Void** native Windows utilities into a high-performance, dark-themed graphical user interface.

Polaris-Kit-Pro bridges the gap between lightweight low-level system scripts (Batch, PowerShell, Registry) and modern desktop software. It eliminates external console popups by streaming live execution logs internally, manages administrator elevation seamlessly, and bundles interactive documentation for all integrated modules.

---

## Key Features

* **Single Portable Executable:** Zero installation, zero external runtimes. Entire runtime, embedded scripts, and fonts are packed into a single self-contained binary.
* **Unified Single Elevation:** Automatically prompts for administrative elevation (UAC) once at launch (`requireAdministrator`). All underlying tools execute with inherited high integrity without interrupting workflows.
* **Zero Console Popups (Silent Execution):** System operations run entirely in the background via `CREATE_NO_WINDOW`. Process stdout and stderr are captured and streamed line-by-line into the integrated real-time console.
* **Byte-Exact Native Payloads:** All 11 original tools (19 `.bat`, `.reg`, and `.ico` files) are embedded within the application in Base64 encoding and staged on-demand inside `%TEMP%\Polaris-Kit-Pro`.
* **Integrated In-App Documentation Preview:** Built-in Markdown renderer with custom typography, syntax styling, zebra-striped tables, and clickable links for all 22 English and Persian module READMEs.
* **Bilingual Dynamic Interface:** Instant live switching between English (LTR) and Persian (RTL) with embedded **Vazirmatn** typography.
* **Process Isolation & Safe Termination:** The `STOP` control terminates child process trees cleanly via `taskkill /F /T` to prevent GUI lockups during extended background tasks.
* **Built-in Vault Inspectors:** Inspect backup folders (`C:\User Backup`, `Backup_Driver`) directly within dedicated in-app modal viewers without opening Windows Explorer.
* **Audit Log Export:** Export session execution logs with a single click to the application's working directory.

---

## Integrated Modules Matrix

Polaris-Kit-Pro bundles all 11 standalone Polaris-Void utilities:

| # | Module | Category | Elevation | Target Folder | Description |
|---|---|---|:---:|:---:|---|
| **01** | **NCSI // No-Internet Fix** | Network | Required | No | Resolves false "No Internet Access" alerts and manages NCSI active probing without system reboots. |
| **02** | **User Folders Backup** | Backup | Required | No | Backs up/restores 6 key user shell folders to `C:\User Backup` using dynamic registry resolution and Robocopy. |
| **03** | **Spotlight Icon Toggle** | System | None | No | Toggles the desktop "Learn about this picture" icon via current-user registry flags. |
| **04** | **OEM Driver Backup** | Drivers | Required | No | Exports and reinstalls all third-party OEM drivers natively using DISM and PnPUtil. |
| **05** | **Display Driver Backup** | Drivers | Required | No | Class-filtered graphical display driver export tool designed for safe GPU maintenance. |
| **06** | **USB Immunizer** | Storage | Required | Yes (Root) | Creates read-only decoy structures to block rogue auto-folder creation and applies custom branding. |
| **07** | **DNS + Proxy Reset** | Network | Required | No | Resets network adapters to DHCP, clears wininet proxies, and flushes local DNS resolvers. |
| **08** | **Image/Video Renamer** | Files | None | Yes | Recursively standardizes image and video extensions with collision-avoidance suffixes. |
| **09** | **Directory Tree Exporter** | Audit | None | Yes | Generates clean, UTF-8 encoded visual directory trees with human-readable file sizes and timestamps. |
| **10** | **SHA-256 Tree Auditor** | Forensics | None | Yes | Recursively generates visual trees accompanied by SHA-256 hashes for data integrity verification. |
| **11** | **Subfolder Unpacker** | Files | None | Yes | Recursively moves all nested files to the selected root directory and removes empty subdirectories. |

---

## System Requirements

* **Operating System:** Windows 10 (Build 1809+) or Windows 11 (x64 architecture).
* **Privileges:** Administrator access (requested once at startup).
* **Dependencies:** None. All required interpreters (PowerShell, Windows Command Processor, Registry tools) are standard Windows components.

---

## Installation & Usage

### Running Pre-Built Binary
1. Download the latest `Polaris-Kit-Pro.exe` from the [Releases](https://github.com/Polaris-Void/Polaris-Kit-Pro/releases) page.
2. Run the executable. Accept the User Account Control (UAC) prompt.
3. Select an operation from the **MODULES** column.
4. If the selected module requires a target path (e.g., USB Immunizer, Renamer, Auditor), use the **BROWSE** button to lock the folder.
5. Click the corresponding action button. Monitor execution in the **LIVE LOG** terminal.
