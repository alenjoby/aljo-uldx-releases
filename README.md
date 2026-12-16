<div align="center">

<img src="assets/logo.png" alt="ALJO ULDX Logo" width="340" />

# ALJO ULDX
### Aviation ULD Control & Aircraft Spare Parts Workstation
**Built for Station Managers, Ramp Coordinators, Aviation Warehouses & Air Cargo Operators**

[![Latest Release](https://img.shields.io/github/v/release/alenjoby/aljo-uldx-releases?color=0284c7&label=Latest%20Release&style=flat-square)](https://github.com/alenjoby/aljo-uldx-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-334155?logo=windows&logoColor=white&style=flat-square)](https://github.com/alenjoby/aljo-uldx-releases/releases/latest)
[![Storage](https://img.shields.io/badge/Database-100%25%20Offline%20SQLite-059669?logo=sqlite&logoColor=white&style=flat-square)](#-data-persistence--privacy)
[![Standard](https://img.shields.io/badge/Aviation-IATA%20Res%20687%20%26%20Mod--7-0284c7?style=flat-square)](#-core-modules)
[![License](https://img.shields.io/badge/License-End--User%20Freeware-6366f1?style=flat-square)](LICENSE)

<br />

### [**Download Windows Installer — ALJO ULDX Setup 1.5.1 (.exe)**](https://github.com/alenjoby/aljo-uldx-releases/releases/latest/download/ALJO-ULDX-Setup-1.6.0.exe)

[Quick Start & SmartScreen Guide](#-quick-start--installation) &nbsp;&bull;&nbsp; [Core Modules](#-core-modules) &nbsp;&bull;&nbsp; [System Requirements](#-system-requirements) &nbsp;&bull;&nbsp; [Changelog](CHANGELOG.md) &nbsp;&bull;&nbsp; [Report a Bug](../../issues/new/choose)

</div>

---

## Why ALJO ULDX?

Air cargo terminals, GHA stations, and AOG spares desks often rely on fragile spreadsheets that lose formatting, mis-sort container serials, and mix movement history. **ALJO ULDX** replaces those workbooks with a **fast, 100% offline desktop application** featuring two isolated operational workspaces inside one unified interface:

1. **ULD Control** — Container & pallet stock register, ramp IN/OUT flight routing, leasing & demurrage monitoring, restraint accessories inventory, and signed PDF handover sheets.
3. **Aircraft Spare Parts & AWB Maker** — Warehouse spares ledger, **Master AWB → Multi-House AWB** splitting & return, pre-loaded **Master AWB Numbers Stock Pool** (with IATA Mod-7 check digits & type-ahead auto-suggest), custom logo library, dynamic **AOG Release PDFs**, and a full **IATA Air Waybill (MAWB / HAWB) Form Editor / Maker** with automatic font scaling and **Full Form / Pre-Printed Overlay** printing.

```
+--------------------------------------------------------------------------------------+
|                                  ALJO ULDX DESKTOP                                   |
+------------------------------------------+-------------------------------------------+
|               ULD CONTROL                |            AIRCRAFT SPARE PARTS           |
|  - Stock Register (IATA Serial Sorting)  |  - Isolated Warehouse Spares Ledger       |
|  - Flight Routing & Batch Dispatch       |  - Master AWB -> Multi-HAWB Allocation    |
|  - Leasing, Demurrage & Idle Alerts      |  - MAWB Numbers Stock Pool (Mod-7 + Auto) |
|  - Pallet Nets, Belts & Straps Stock     |  - 19-Field Live Filter & Batch Edit      |
|  - Handover PDFs + Dual Signatures       |  - Dynamic AOG Release PDF + Custom Logos |
+------------------------------------------+-------------------------------------------+
|   LOCAL DATABASE: %APPDATA%\aljo-uldx\uld_manager.sqlite  (Offline ACID SQLite)      |
|   AIRPORT DB:     9,053 Global IATA/ICAO Stations Included Offline                   |
+--------------------------------------------------------------------------------------+
```

---

## Core Modules

### 1. ULD Control Workspace
- **Natural IATA Serial Sorting:** Splits 3-letter contour code, numeric serial, and airline suffix (`PMC432`, `PMC501`, `PMC1000`) so `PMC1000` never sorts before `PMC50`.
- **Canonical Duplicate Prevention:** Detects spacing/hyphen variations (e.g., `AKE 12345 EK` vs `AKE12345EK`) before creating duplicate entries.
- **Flight Routing & Route Journey History:** Track `IN` / `OUT` transitions with origin, transit stations, destination, custody, UCR reference, and non-destructive movement corrections.
- **Leasing & Demurrage Control:** Monitor leased ULDs, free days, lessor details, and idle dwell duration.
- **Segregated Accessories & Restraints:** Manage Pallet Nets, Lashing Belts, Cargo Straps, and Double-Stud Fittings separately, paired with active ULDs.
- **Smart Excel Ingestion:** Drag-select Excel import preview grid (`ExcelJS`) supporting irregular carrier manifests, **Only ULDs** extraction, and automatic accessories detection.

### 2. Aircraft Spare Parts Workspace
- **Master AWB → Multi-House AWB Grouping:** Split warehouse parts under one Master AWB across multiple destinations, aircraft registrations, and House AWBs — and merge returned pieces back cleanly if a flight cancels.
- **Master AWB Numbers Stock Pool:** Pre-load airline allotment blocks using a serial range generator (with automatic IATA Mod-7 check digit calculation) or paste list. Simply type a prefix (`176-`, `267-`, `BTO-`) in Add/Edit to auto-suggest matching stock numbers, use **Use Next**, or browse the searchable **Pick Stock** menu — assigned numbers mark `USED` automatically and release back if deleted.
- **Dynamic AOG Release Request PDF:** Exports standardized A4 landscape **Warehouse Stock Release Request Form (AOG)** sheets with separated columns (`Master AWB`, `House AWB`, `Dest`, `Item Code`, `Item Description`, `Qty`, `Weight`, `Req Flight`, `Mov Flight`, `Shipper`, `Consignee`, `Source`, `Aircraft Reg`), zero-truncation dynamic cell wrapping & font scaling, column-aligned totals row, 5 digital signature pads, and your **saved company logo library**.
- **Excel Templates & Round-Trip Import:** Generate ready-to-fill blank or example Excel templates and re-import updated sheets seamlessly.

### 3. Built for Daily Clarity (Zero-Confusion Ergonomics)
- **Unified 2-Band Header:** Clean top navigation (`ULD Control` | `Spare Parts` + underline views + `Ctrl+F` search) above a dedicated operational KPI & plain-English action toolbar.
- **Optical Zoom Scaling (`40% – 150%`):** Always-visible `- 100% +` zoom bar (`Ctrl +`, `Ctrl -`, `Ctrl 0`) for high-DPI laptops, tablets, or control-room monitors.
- **Light & High-Contrast Dark Mode:** Instant switching for bright terminal offices or night ramp shifts.
- **9,053 Global Airports Offline:** Type-ahead autocomplete with IATA/ICAO codes, city names, country flags, and custom station yard codes.

---

## Quick Start & Installation

### Option 1: Fresh Install (Windows 10 / 11 x64)
1. Download the latest installer: [**ALJO-ULDX-Setup-1.6.0.exe**](https://github.com/alenjoby/aljo-uldx-releases/releases/latest/download/ALJO-ULDX-Setup-1.6.0.exe).
2. Double-click the downloaded `.exe` and follow the setup wizard (`%LOCALAPPDATA%\Programs\aljo-uldx`).
3. Launch **ALJO ULDX** from your Desktop or Start Menu shortcut.

> [!NOTE]
> **Windows Defender SmartScreen Notice (First Install):**
> Because ALJO ULDX installers are currently community-distributed without a commercial EV Authenticode certificate, Windows may display *"Windows protected your PC"* on first launch.
> Click **`More info`** → **`Run anyway`** to proceed. You can always verify file integrity against the **SHA-256 checksum** published on each [GitHub Release](https://github.com/alenjoby/aljo-uldx-releases/releases).

### Option 2: Upgrading an Existing Installation
- **Do not uninstall your existing version.** Run the new installer directly (or accept the in-app **Restart & Apply Update** banner).
- Your local database (`%APPDATA%\aljo-uldx\uld_manager.sqlite`), backups, settings, and saved logos remain **100% untouched**.

---

## Data Persistence & Privacy

- **100% Local Offline Storage:** All ULDs, movements, spare parts, AWB allotments, settings, and company logos are stored locally in `%APPDATA%\aljo-uldx\uld_manager.sqlite` via ACID-compliant SQLite WASM.
- **Automatic Safety Backups:** Create and restore timestamped database snapshots directly inside **Settings**, plus run SQLite `PRAGMA integrity_check` anytime.
- **No Telemetry:** ALJO ULDX runs zero background analytics or tracking. Network connections occur only when checking GitHub Releases for updates or when you explicitly submit an in-app Feedback / Feature Request.

---

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| **Operating System** | Windows 10 (64-bit, 19041+) | Windows 11 (64-bit) |
| **Processor** | Intel Core i3 / AMD Ryzen 3 | Intel Core i5 / AMD Ryzen 5+ |
| **Memory (RAM)** | 2 GB | 4 GB+ |
| **Free Disk Space** | 350 MB | 1 GB+ (for snapshots & PDF exports) |
| **Display** | 1280 × 720 | 1920 × 1080 Full HD |
| **Network** | 100% Offline capable | Internet only for auto-updates |

---

## Support, Documentation & Licensing

- **Release Notes:** See [CHANGELOG.md](CHANGELOG.md)
- **Bug Reports & Feature Ideas:** Open an issue via [**Issue Tracker**](../../issues/new/choose) or use **Settings → Request Feature / Send Request** inside the app.
- **Security Reports:** See [SECURITY.md](SECURITY.md)
- **License:** Distributed under the [End-User Software License](LICENSE).

<div align="center">
  <sub>Copyright &copy; 2026 Alen Joby. Precision Aviation ULD Control &amp; Aircraft Spare Parts Management.</sub>
</div>
