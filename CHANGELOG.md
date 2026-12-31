# Release Changelog

All production Windows releases published for **ALJO ULDX**. Every upgrade preserves existing SQLite data in `%APPDATA%\aljo-uldx\` automatically.

## [1.6.8] - 2026-12-31
### Contextual `(i)` Help Icons & Interactive First-Run Onboarding Guide
- Added clickable **`(i)` info popovers** explaining `Mod-7 Check Digit`, `+ Split HAWB`, `Pre-Printed Overlay`, `SCI Code`, `NVD / NCV / NIL`, `CPN Connector`, `Idle > 14 Days`, and `Smart Type-to-Suggest` right where users need clarity.
- Added a clean 4-step **Quick Start Onboarding Guide** shown once on first launch and reopenable anytime from the top bar **`?`** button or inside **Settings**.

## [1.6.7] - 2026-12-31
### Production UI/UX & Warm Graphite Dark Theme Overhaul
- Unified **Dark Mode** with Light Mode's emerald brand identity using a calm **Warm Graphite (`#111312` / `#181B19`) + Muted Emerald (`#2E9B74`)** palette, subtle hairline borders, and native dark scrollbars/dropdowns.
- Decluttered **Spare Parts** table rows from 7 cramped icon buttons down to **2 primary buttons (`Release`, `Edit`) + a labeled `⋯` More menu**, removed spreadsheet vertical borders, and aligned numeric columns with `tabular-nums`.
- Removed duplicate status filter pills between Band 2 KPIs and `FilterBar`, softened dark-mode tints in **AWB Maker**, added an **Unsaved Changes guard** on `New Blank`, and added a **Keyboard Shortcuts** reference card in **Settings**.

## [1.6.6] - 2026-12-31
### Smart Type-to-Suggest Autocomplete Across Spare Parts & AWB Maker
- Repeated details such as **Shipper**, **Consignee**, **Requested / Movement Flight**, **Aircraft Reg**, **Requested By**, **Carrier / Issuer**, **Agent**, **Accounting Info**, and **Handling Info** now automatically suggest previously entered values **only when you start typing** — zero clutter when fields are empty.
- Suggestions pull live from both your **Spare Parts** ledger and **Saved AWBs** so entries typed once are reusable everywhere.

## [1.6.5] - 2026-12-19
### Show USED Spare Parts AWBs in AWB Maker & Hyphen-Free Search
- **AWB Maker** now displays both **`AVAILABLE`** and **`USED`** Master AWB numbers assigned from Spare Parts (e.g. `BTO-00003614` / `BTO00003614`), badged clearly as **`Used`**, while keeping **`Use Next:`** strictly on unused **`AVAILABLE`** stock.
- Made `Pick Stock` and **From Spare Parts** search ignore hyphens and spaces so `BTO00003614` always matches `BTO-00003614`.

## [1.6.4] - 2026-12-17
### Clean Color-Categorized AWB Editor, Neutral AWB Output & Stock Sync Fix
- Redesigned **AWB Maker** form layout into spacious 2x2 step tabs (zero truncated labels) and soft color-coded category cards (`Emerald`, `Sky`, `Amber`, `Indigo`), removing redundant copy boxes and collapsing long legal text for senior-friendly clarity.
- Removed automatic `"AOG"` text from Handling Information and removed app branding from exported AWB PDF metadata.
- Fixed newly added Master AWB stock numbers not appearing in the AWB Editor when switching views, closing the stock modal, importing 200+ items across new airline prefixes, or typing prefixes manually.

## [1.6.3] - 2026-12-16
### Zoom-Proof & Responsive Top Navbar
- Fixed the top navigation bar breaking or hiding controls when zooming in (`> 100%`): the navbar now stays cleanly locked at its maximum readable `100%` baseline across `110% – 150%` zoom while still scaling down proportionally on zoom-out (`40% – 100%`) and adapting smoothly to window resizes.
- Tightened Band 1 spacing so all module switchers (`ULD Control`, `Spare Parts`, `AWB Maker`), sub-tabs, search bar, theme switch, and Settings fit comfortably inside the `1280px` default window width.
- Upgraded the `Excel ▾` dropdown menu to render via viewport portal with pixel-exact zoom alignment.

## [1.6.2] - 2026-12-16
### Bordered IATA Title Boxes & Real-Time Live Preview
- Framed AWB Charges Matrix row titles inside crisp IATA-standard bordered small title boxes.
- Fixed live PDF canvas redraw across AWB Maker, AOG Spare Parts PDF, and ULD Handover PDF so every keystroke renders smoothly in real time without flicker or frozen previews.

## [1.6.1] - 2026-12-16
### Fixed
- Fixed IATA AWB bottom-left Charges Matrix and `WT/VAL` / `Other` labels so vertical borders break cleanly behind centered titles and never cross text.

## [1.6.0] - 2026-12-16
### Official IATA Air Waybill (MAWB & HAWB) Form Editor / Maker
- Added dedicated **`AWB Maker`** workspace plus 1-click **Make AWB** pre-fill from Aircraft Spare Parts rows.
- Editable across every standard IATA box (Header/Prefix/Serial/Copy, Shipper/Consignee/Agent, Accounting, Multi-Carrier Routing & Flights, Multi-Line Goods Table, Prepaid/Collect Charge Matrix, Other Charges, and Digital Signatures).
- Bounded dynamic **`fitTextInBox`** engine automatically wraps and reduces font size down cleanly so long text never breaks the UI or overflows AWB boxes, with automatic continuation manifest pages for large cargo lists.
- Supports both **Full IATA Form** (blank A4 paper) and **Pre-Printed Stationery Overlay** (text-only), plus offline draft/issued AWB persistence and MAWB Stock Pool integration.

## [1.5.1] - 2026-12-16
### Improvements & Distribution Polish
- Neutralized form placeholders and Excel template sample rows across Spare Parts & AOG PDF dialogs for clean multi-station rollout.
- Added comprehensive public product documentation, release changelog, end-user license, security policy, and GitHub Issue templates.

## [1.5.0] - 2026-12-16
### Unified 2-Band Senior-Friendly Interface
- Unified **ULD Control** and **Spare Parts** under a clean 2-band header layout separating workspace navigation & `Ctrl+F` search from clickable KPI filters and plain-English labeled actions.
- Replaced icon-only Excel buttons in Spare Parts with a matching labeled **`Excel ▾`** dropdown menu (`Import from Excel`, `Export Spares`, `Download Sample Template`).
- Kept **`Zoom - 100% +`** always visible across every screen including `Accessories` and `Spare Parts`, and moved `Feedback` inside **Settings**.

## [1.4.4] - 2026-12-16
### Live Master AWB Autocomplete
- Added instant type-ahead auto-suggest directly inside the **Master AWB (Export AWB)** input box for pre-loaded AWB stock prefixes (`176-`, `267-`, `BTO-`, etc.) plus prefix-aware **Use Next**.

## [1.4.3] - 2026-12-16
### Searchable AWB Stock Picker
- Replaced native `<select>` with a searchable **`Pick Stock`** popover capable of smoothly handling 200+ available Master AWB entries without crowding the Add Spare Part form.

## [1.4.2] - 2026-12-16
### Per-HAWB Destination Column & Clean AOG PDF
- Added a dedicated `Dest` column directly after `House AWB` in the **Warehouse Stock Release Request Form (AOG)** PDF.
- Removed oversized red header/footer banner stamps for a cleaner official form layout.

## [1.4.1] - 2026-12-15
### Dynamic AOG PDF, MAWB Stock Pool & Saved Logos
- Separated `Master AWB`, `House AWB`, `Req Flight`, `Mov Flight`, `Shipper`, and `Consignee` columns in the AOG PDF with zero-truncation text wrapping, dynamic column sizing, and aligned bottom totals row.
- Added **Master AWB Numbers Stock Pool** (`AVAILABLE` / `USED` / `VOID`) with IATA Mod-7 check-digit serial generator and automatic assignment/release.
- Added permanent **Saved PDF Logo Library** in Settings and PDF previews.

## [1.4.0] - 2026-12-14
### Grouped Master AWB View & Custom Logos
- Grouped Spare Parts by Master AWB with expandable House AWB breakdown, Shipper/Consignee fields, and uploadable custom PDF header logo.

## [1.3.0] - 2026-12-14
### Multi-HAWB Splitting & Complete 19-Field Filtering
- Added single-step Master AWB to Multi-House AWB splitting on Add Spare Part and comprehensive 19-field Spare Parts filter bar.

## [1.0.0 - 1.2.x] - 2026-10-25 to 2026-12-01
### Core ULD Control Foundation
- Offline SQLite ULD Register with natural IATA serial sorting, canonical duplicate checks, Flight Routing & Journey trails, Leasing alerts, Accessories stock, Smart Excel import, Signed Handover PDFs, 9,053 offline airports, and auto-updater.
