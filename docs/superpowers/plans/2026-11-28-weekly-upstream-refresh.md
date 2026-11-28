# Weekly upstream refresh 2026-11-28

**Goal:** Review upstream through ae792216f6e8b74ce9bdf66431d44c99cea9b487 and selectively adopt independently verifiable reliability fixes on origin/development.

**Baseline:** Local and origin/development are 8cdfeae57b85467af3621b437a7df266d9b3456e with a clean checkout. The previous report sync pinned upstream 43edde1bd90149c8474e673319423f0275531fe7; the latest general review recorded d813bb0. There are 106 upstream commits after the report tag; this does not imply 106 missing features.

## Scope

- Adopt 7e3a99e: preserve Guangzhou coordinates and D..D+2 weather, switch between independently validated HTTPS providers with bounded timeouts, reject stale/incomplete data, audit source/failure and retain the manual forecast. Adapt the shared helper to existing root toolbox_* modules; retain original Tk and Windows adapters.
- Adopt ac191ab: suppress only the unsupported embedded-chart warning from openpyxl.reader.drawings when reading report input. Preserve other warnings, exceptions, native value reads, workbook reuse, values, formats and source bytes.
- Defer WebView default UI replacement (contradicts original Tk requirement), broad topology changes (retain user speed reduction of exactly 20%), business mappings/date ranges/unit conversion changes (require coordinated consumers/contracts), and WPS/native ABI changes (require platform/login/write regression). Do not copy upstream versions, authentic state, real configuration/data or release channels.

## Tasks

- [x] Capture upstream tests first and reproduce weather integration / chart warning failures.
- [x] Port the two narrow fixes across their existing callers, add integration assertions and run targeted regressions with synthetic files and mocked weather responses.
- [x] Review changes, record selected/deferred commits plus outstanding work in the review ledger, update unreleased CHANGELOG, commit/push development and verify the remote SHA.

Validation: 138 morning + 45 market/PDF + 12 date/page + 2 chart warning + 11 native payload + 1 editor cold-start tests passed (209 total, no skips). Both live weather providers covered 2026-11-28..30, including a deliberately blocked primary request before the backup. Independent review found no blocker. The monitoring ledger retains all 106 checked commits and explicit deferred work; two scopes are marked selected, other commits are not marked merged.

No installer release or actual application update is part of this weekly source refresh. Preserve published 0.1.31 assets. Windows 10/macOS actual operation and live external business writes remain unverified.
