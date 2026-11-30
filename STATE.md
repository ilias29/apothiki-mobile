# Project state · apothiki-mobile

Updated: 2026-11-23

## Verified facts

- Main Streamlit application: `app_inventory_stable.py`.
- Tests are run from the repository root with `python -m pytest -q`.
- The application supports barcode/QR lookup, stock by location, FEFO removal, negative-stock protection, and compensating ledger reversals.
- AI-assisted receiving requires explicit user confirmation before stock is written.
- Existing offline/manual imports are designed to use stable transaction identifiers so repeated saves do not duplicate already-written rows.
- The Stock tab supports editing saved lots, including a visible editable expiry field and a confirmed action to zero only the selected lot. Corrections append movements, keep the barcode fixed, and preserve previous ledger rows.
- Product master display details can be deliberately corrected while preserving its canonical ProductId and known barcode/GTIN aliases.
- The Stock-tab editor uses distinct forms for zeroing and editing. Their confirmation checkboxes are validated on submission because form widgets do not update the server until a submit action.

## General rules

- One real product may have multiple valid barcodes. Preserve all known barcodes, but do not create duplicate product records solely because the barcode differs.
- Never deduplicate different products on weak name similarity alone.
- Expiry handling must preserve the source value exactly when present and must not fabricate dates when absent.
- Expiry alerts should treat products reaching the configured warning window as actionable without rewriting the underlying expiry date.
- Any fix for import, barcode matching, expiry handling, stock movement, or deduplication should add a regression test when feasible.
- Prefer deterministic matching rules first; use fuzzy/AI matching only as a fallback and keep confirmation for uncertain matches.

## Known regression targets

Keep explicit regression coverage for:

- products with two or more barcodes,
- duplicate rows in imported catalog files,
- barcode normalization without loss of leading zeros where meaningful,
- expiry dates near the 6-month warning boundary,
- repeated import/save attempts,
- stock removal that would go below zero,
- FEFO lot selection,
- reversal/compensation movements,
- lookup by barcode, PC code, serial, brand, and product name.

## Open failures / investigations

- The receiving form showed a selected expiry date on mobile but submitted `None`; validated text entry is pushed and tested. The mobile Streamlit deployment has not yet been checked in a live session.
- GS1 DataMatrix/QR scan with expiry, lot and serial is covered by synthetic tests but not by a live scan of a physical package. Live scanner support depends on the camera component returning the complete GS1 payload.
- Existing Google Sheets persistence remains non-transactional under simultaneous edits; do not bulk-zero real stock without a separate verified backup and operator confirmation.

## Last session

2026-11-23 · Audited current main. Baseline 154 tests and 4 subtests passed; after fixes 160 tests and 4 subtests passed locally. Corrected GS1 scan handling so a complete, checksum-valid DataMatrix/QR payload carries verified expiry, lot, serial and raw payload into the stock movement; unknown products prefill expiry and lot for confirmation. Ambiguous variable fields are not guessed. Serialised packages with the same GTIN now generate distinct live scan events, while reruns of one payload stay latched. Moved product-master update after confirmed ledger movements so a failed stock write cannot prematurely rename a catalogue product. Added focused regression tests. Application version: `2026.11.23.1`. Next: inspect GitHub Actions result, then scan one real GS1 package on the deployed mobile app, verify expiry/lot/serial against the physical label and Google Sheet, and test a disposable lot's zeroing with a backup. Do not execute bulk zeroing on actual stock as a test.

2026-10-02 · Fixed the reported Stock-tab controls. The selected-lot editor always shows an editable expiry text field (DD/MM/YYYY or MM/YYYY; blank clears expiry) and has a separately confirmed button that zeros only the selected lot through a ledger movement. The receiving form now uses validated expiry text entry because the mobile date widget showed a value but submitted `None`; added regression coverage for both accepted date formats, invalid input, and explicit no-expiry. GitHub Actions passed: 150 tests and 4 subtests; compile check passed. Local pytest is unavailable. Application version: `2026.10.02.3`.

Previous session: added a Stock-tab editor for saved lots. It fresh-checks the selected lot before changes, writes deterministic correction movements (the removal/replacement pair is batched when the replacement quantity is positive), keeps the previous movement history, and updates confirmed product details without changing ProductId or removing barcode aliases. Prior local `py_compile` and `git diff --check` passed; the full pytest suite could not run locally because pytest is missing. Application version then: `2026.10.02.1`.

Previous: 2026-09-23 · Added automatic `+1` stock movement for a recognized, locally known barcode from either the live scanner or a barcode photo. The movement targets location 0 (Αποθήκη), records that expiry/lot were not captured, and never fabricates them. A per-scan token prevents Streamlit reruns or the same photo from adding repeatedly; the same barcode can add again after a distinct scan event. Each event also gets a stable transaction id within the scanner session, so a retry cannot duplicate a movement after an uncertain response. Unknown barcodes continue to the existing matching form and are not auto-saved.

Verified then with `python -m pytest -q`: 140 tests and 4 subtests passed. Application version at that time: `2026.09.23.1`.

Earlier next step (still open): in the deployed app, edit one test lot's expiry and zero another disposable test lot.

## Conversation handoff — 2026-11-26

User requirements from October sessions (retain even if implementation differs):
- Barcode scanning must immediately display the identified product without an extra confirmation just to see it. Scanning alone must not change stock; review quantity and expiry, then explicitly save. Unknown product identity requires confirmation.
- Receiving expiry input/display requested as MM.YYYY (e.g. 04.2028); month-only manual entry uses month end for internal date calculations. If GS1 provides an exact day, preserve that exact date internally. Automatically prefill verified encoded expiry; never infer expiry from ordinary EAN or guess missing dates.
- PR #29 merged 2026-10-25: confirmed bulk zero by selected locations or all, ledger history preserved, deterministic retry IDs; manual parapharmacy catalog entry with barcode and product details, no stock movement. Live Sheets integration and concurrency safety not verified. Do not test bulk zero against real stock.
- PR #30 (MM.YYYY) remains open; initial CI failed only on stale version assertion (154 passed); corrected CI run 40788771880 succeeded. PR #31 (review before save and GS1 prefill) remains open; combined CI not verified. PR #32 merged 2026-11-23 and overlaps GS1 handling; reconcile against current main before implementing or merging older PRs. Do not assume #32 fulfills explicit-save requirement.
- User requires durable project knowledge in GitHub/Obsidian, not reliance on chat memory. At session start read current main STATE.md, AGENTS.md and skill even when working on an older branch. Record decisions, failed approaches, actual test outcomes, open issues and resume point. Do not merge stale code merely to synchronize documentation.
- Obsidian local sync has not been independently verified. Physical scanner and disposable Google Sheets end-to-end checks remain outstanding.

## 2026-11-30 — engineering audit
Current main version 2026.11.23.1; recent CI successful (45892882023, 45892881944). Static review only. Confirmed known barcode auto-add contradicts explicit-save requirement; expiry UI uses slash formats; manual save omits stable transaction ID; product upsert exceptions silently suppressed; all tab bodies execute. Priority: reconcile scan flow, MM.YYYY display preserving exact GS1 day, retry IDs and serial validation, surface partial failures, disposable Sheets and physical mobile tests, then lazy tab loading and backup/recovery. Later proposals: OCR expiry with review, batch receiving, expiry dashboard 30/60/90/180, verify existing transfers/reversals/export before adding, offline queue after integrity design. No production code or stock changed. Second Brain protocol files now accessible; inventory-specific note not located by filename; local sync unverified.

### 2026-11-30 — implementation started
User approved roadmap; core acceptance: save a Lierac product once, then immediately find by brand/name/barcode locally with stock, location and expiry. Draft PR #33 feature/fast-safe-receiving stages live/photo scans for review instead of auto-add, resolves local-first, adds receiving retry ID and serial quantity guard, plus focused test. Commits 699992a and 9009046. CI pending; review stale scanner reruns/reset and stable retry semantics, expiry format preserving exact GS1 date, catalogue persistence and Lierac search regression before merge. No production stock changed.

### User clarification — 2026-11-30
Lierac is only an illustrative example, not a special-case requirement. Search and persistence must work generically for every brand and product, including unknown/new brands, by name, brand and barcode, with stock/location/expiry. Regression tests should cover multiple brands, case-insensitive partial queries and newly saved products; no hardcoded brand whitelist as a search requirement.
