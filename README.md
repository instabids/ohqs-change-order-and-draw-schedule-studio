# OHQS Home Remodel Change-Order & Milestone Draw Schedule Studio

**Live Static Utility:** [instabids.github.io/ohqs-change-order-and-draw-schedule-studio](https://instabids.github.io/ohqs-change-order-and-draw-schedule-studio/)

Zero-dependency, zero-cookie, zero-fetch client-side **Home Remodel Change-Order & Milestone Draw Schedule Studio** built on the bundled **Open Home Quote Standard (OHQS `v1.17.0`)** — covering all **95 published residential trade scope packs** (`93` live 5-module trade packs) and **77 published flagship municipal permit overlays across 45 U.S. states + Washington, D.C. (`63` cities)**.

## What It Does

- **Written Change-Order Scope-Delta Builder:** Document mid-project scope additions or modifications (`CO-01`, `CO-02`, …) with change reason (`Hidden site condition`, `Owner material/fixture change`, `Municipal inspector requirement`, `Scope clarification`), physical scope delta, schedule impact in calendar days, permit-revision check, and written sign-off checkboxes.
- **1-Click Exclusion-to-Change-Order Drafting:** Inspect any trade's bundled OHQS `v1.17.0` baseline scope items and standard exclusions, and promote an out-of-scope item directly into a structured change-order row.
- **Milestone Draw Schedule & Photo-Proof Gates:** Track physical completion milestones (mobilization & permit posted, demolition/substrate check, rough-in & municipal rough inspection, primary installation, substantial completion & punch-list, final municipal inspection & closeout) with mandatory photo-proof checklists and status gates.
- **Municipal Permit Revision & Inspection Reference:** View local building department details, ordinance/packet citations, verbatim `.gov` public-record quotes, SHA-256 capture digests, official source links, and verbatim informational disclaimers for all 77 published overlays.
- **Offline Exports:** Print / Save PDF (`@media print`), Download Markdown (`.md`), Download CSV (`.csv`), and Download JSON (`.json`).

## Strict Product & Privacy Boundaries

- **Zero invented prices, fees, or payment percentages:** This utility tracks physical scope deltas, schedule days, inspection checkpoints, and photo-proof gates only. Homeowners and contractors record any financial figures directly in their own written contracts.
- **Zero telemetry, zero cookies, zero browser storage, zero runtime fetches:** Runs 100% locally in your browser using bundled OHQS `v1.17.0` data (`site/studio-data.js`) with DOM-safe `createElement` / `textContent` rendering (zero `innerHTML`).
- **Pre-pick anonymity & informational-only permit notes:** Supports anonymous contractor labels (`Contractor A`) and displays verbatim non-legal-advice disclaimers on every municipal overlay.

## Canonical Resources on `instabids.ai`

- [Contractor Written Scope & Change-Order Builder](https://instabids.ai/us/tools/contractor-written-scope-and-change-order-builder)
- [Contractor Bid-Sheet Builder](https://instabids.ai/us/scope-checklists/contractor-bid-sheet-builder)
- [HOA Three-Bid RFP & Scope Comparison Kit](https://instabids.ai/us/tools/hoa-three-bid-rfp-and-scope-comparison-kit)
- [U.S. Building Permits Reference Hub](https://instabids.ai/us/building-permits)
- [OHQS Coverage Matrix](https://instabids.ai/us/scope-checklists/coverage)

## Local Refresh & Validation

```bash
python3 scripts/sync_studio_data.py
python3 tests/validate_studio.py
```

## License

- Software, HTML, CSS, JavaScript, and tooling: [MIT License](LICENSE) — © InstaBids Labs, Inc.
- Bundled OHQS `v1.17.0` trade scope packs & municipal permit overlays: **CC BY 4.0** — see [DATA-LICENSE.md](DATA-LICENSE.md).
