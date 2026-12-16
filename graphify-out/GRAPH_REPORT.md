# Graph Report - exceltools  (2026-12-16)

## Corpus Check
- 103 files · ~88,745 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: .woff2 5, (none) 1)

## Summary
- 973 nodes · 2429 edges · 44 communities (41 shown, 3 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 64 edges (avg confidence: 0.88)
- Token cost: 221,219 input · 0 output

## Community Hubs (Navigation)
- Tool Registry & Data Grid
- Transform, Split & Merge
- Column Types & Query
- CSV Safety & Serialization
- PDF Table Extraction
- Local Server & Validation
- Python Engine (Pyodide)
- Pages Deploy Workflow
- Python Tool UI
- Deployment & Offline Use
- Security Approval Pack
- Tool Chrome Chips
- Dependencies & Licences
- Test CI Workflow
- Notebook Format (ipynb)
- Notebook Cell Editing
- E2E Test Helpers
- Tech Decisions
- Performance & Fidelity
- Runtime Dependencies
- DuckDB Query Engine
- Notebook Draft Storage
- TypeScript Config
- Python Error Hints
- Python Syntax Highlighting
- Column Profiling Schema
- Security & Privacy Controls
- Dev Dependencies
- App Shell Mounting
- Privacy & Tool Lookup
- Tool E2E Tests
- Font & Icon Licences
- Python Local Server
- Home Screen & Switcher
- Python E2E Tests
- NPM Scripts
- Notebook Design Decisions
- Recipe Library & SQL
- Code Editor Widget
- Hash Router
- App Icon
- Panel Toggle
- GitHub Pages Deploy Note

## God Nodes (most connected - your core abstractions)
1. `el()` - 80 edges
2. `toast()` - 59 edges
3. `button()` - 47 edges
4. `SheetData` - 38 edges
5. `createDataGrid()` - 30 edges
6. `selectField()` - 27 edges
7. `downloadBlob()` - 25 edges
8. `createDropzone()` - 24 edges
9. `serializeSheet()` - 23 edges
10. `renderToolbar()` - 23 edges

## Surprising Connections (you probably didn't know these)
- `Option C - internal web server` --semantically_similar_to--> `Internal static host delivery`  [INFERRED] [semantically similar]
  packaging/START-HERE.txt → docs/DEPLOYMENT.md
- `render() results table` --conceptually_related_to--> `OPEN-5 No Trusted Types`  [AMBIGUOUS]
  spike/wasm-spike.html → docs/SECURITY-PLAN.md
- `FIXED-6 Foreign notebook execution blocked until confirmed` --references--> `Python notebook tool`  [INFERRED]
  docs/SECURITY-PLAN.md → README.md
- `Notebook draft storage exception` --rationale_for--> `Crash recovery and undo`  [INFERRED]
  docs/SECURITY.md → README.md
- `Service worker caches only app assets + DuckDB engine` --references--> `DuckDB-WASM`  [EXTRACTED]
  docs/SECURITY.md → README.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **ExcelTools engine tiers (SheetJS/pdf.js/DuckDB/Pyodide)** — readme_tiered_architecture, readme_sheetjs, readme_pdfjs, readme_duckdb_wasm, readme_pyodide, docs_tech_decisions_decision_2_two_tier, docs_tech_decisions_decision_3_lazy_load [EXTRACTED 1.00]
- **No-exfiltration guarantee: CSP + CI test + static delivery** — docs_security_csp_connect_src_self, index_csp_meta, docs_security_privacy_e2e_spec, docs_tech_decisions_decision_1_client_side, docs_security_approval_exfiltration_by_construction [INFERRED 0.85]
- **Injection defences on output paths (HTML, CSV, innerHTML)** — docs_security_plan_fixed_1_html_injection, docs_security_plan_fixed_5_formula_injection, docs_security_plan_fixed_9_html_export, docs_security_plan_escapehtml, docs_security_plan_open_5_trusted_types [INFERRED 0.85]

## Communities (44 total, 3 thin omitted)

### Community 0 - "Tool Registry & Data Grid"
Cohesion: 0.06
Nodes (91): Tier, closeDataPanel(), setCrumb(), downloadBlob(), pickFiles(), withExtension(), getHarness(), parseFile() (+83 more)

### Community 1 - "Transform, Split & Merge"
Cohesion: 0.06
Nodes (63): fflate, QueryOutcome, looksNumericButUnparsed(), NumberFromText, numberFromText(), SchemaTable, applyCase(), BLANK_KEY (+55 more)

### Community 2 - "Column Types & Query"
Cohesion: 0.07
Nodes (49): openDataPanel(), AMOUNT_WORDS, BOOL_FALSE, BOOL_TRUE, DATE_WORDS, detectColumnType(), hasLeadingZero(), hintFromName() (+41 more)

### Community 3 - "CSV Safety & Serialization"
Cohesion: 0.07
Nodes (30): vitest, neutralizeCell(), neutralizeFormula(), neutralizeSheet(), rowsAsObjects(), Serialized, serializeSheetsToWorkbook(), serializeSheetTo() (+22 more)

### Community 4 - "PDF Table Extraction"
Cohesion: 0.08
Nodes (43): PdfJs, PdfPasswordRequired, ReadOptions, readPdf(), blockSpan(), Cell, columnEdges(), columnOf() (+35 more)

### Community 5 - "Local Server & Validation"
Cohesion: 0.06
Nodes (30): dir, listen(), MIME, SECURITY_HEADERS, server, addDir(), dist, files (+22 more)

### Community 6 - "Python Engine (Pyodide)"
Cohesion: 0.08
Nodes (22): CellOut, CellResult, dropPyTable(), EngineInfo, indexURL(), initPython(), listVariables(), pendingCells (+14 more)

### Community 7 - "Pages Deploy Workflow"
Cohesion: 0.06
Nodes (31): runs-on, steps, concurrency, cancel-in-progress, group, environment, needs, runs-on (+23 more)

### Community 8 - "Python Tool UI"
Cohesion: 0.13
Nodes (27): setHelpExtra(), askBeforeRunning(), asNotebookCells(), attachFlush(), baseFileName(), CellView, codePlaceholder(), coerceValue() (+19 more)

### Community 9 - "Deployment & Offline Use"
Cohesion: 0.10
Nodes (28): Deployment & Offline Validation (Phase 0), crossOriginIsolated / SharedArrayBuffer, Direct folder file:// fallback, Internal static host delivery, Offline distributable zip (serve.py / serve.mjs), Phase 0 validation checklist, PWA install delivery, Workstream 5.6 Pilot & rollout (+20 more)

### Community 10 - "Security Approval Pack"
Cohesion: 0.12
Nodes (27): Security Approval Pack, Continuity / key-person risk, Controls (CSP, bundling, escaping, CI guard), IT administrator checks B1-B9, Notebook draft in localStorage (exceltools.notebook.draft.v1), Residual risk register (R1-R9), Untrusted input handling (cells, ipynb), Validation file (golden dataset) recommendation (+19 more)

### Community 11 - "Tool Chrome Chips"
Cohesion: 0.13
Nodes (26): chip(), renderLoaded(), chip(), chip(), renderFound(), renderOptions(), toggle(), addFiles() (+18 more)

### Community 12 - "Dependencies & Licences"
Cohesion: 0.15
Nodes (20): Not preserved: formulas, formatting, merged cells, charts, macros, pdf.js licence (Apache License 2.0), Apache License 2.0, Runtime dependencies (xlsx, duckdb-wasm, pyodide, fflate), WebAssembly sandbox / in-memory Pyodide FS, pdf.js read-only config (no fetch, no fonts), Runtime dependency pins (xlsx, fflate, duckdb-wasm, pdfjs-dist), Clean tool (+12 more)

### Community 13 - "Test CI Workflow"
Cohesion: 0.10
Nodes (21): runs-on, steps, jobs, e2e, test, name, on, pull_request (+13 more)

### Community 14 - "Notebook Format (ipynb)"
Cohesion: 0.17
Nodes (19): asLines(), asText(), cellText(), esc(), fromIpynb(), IpynbCell, IpynbOutput, MAX_SAVED_ROWS (+11 more)

### Community 15 - "Notebook Cell Editing"
Cohesion: 0.20
Nodes (21): blockedPendingReview(), buildCell(), cellList(), clearResults(), deleteCell(), fillBody(), finishMarkdown(), focusNeighbour() (+13 more)

### Community 16 - "E2E Test Helpers"
Cohesion: 0.18
Nodes (12): @playwright/test, dropFile(), dropXlsx, gridRows(), pdfBase64(), PdfItem, Row, xlsxBase64() (+4 more)

### Community 17 - "Tech Decisions"
Cohesion: 0.13
Nodes (9): Preserved: values, structure, row order, ListObjects on read, Client-side data flow (File API, workers, local download), FIXED-7 Service worker caches only 200 responses, Tech Decisions (Phase 0), nbformat 4 save/load (notebook.ts), ipynb results persistence, Native Excel Table (ListObject) import, Self-healing service worker (+1 more)

### Community 18 - "Performance & Fidelity"
Cohesion: 0.17
Nodes (16): Format Fidelity (Phase 5.4), helpNote in-app fidelity note, Performance & Memory (Phase 5.2), Benchmark: rows vs parse vs DuckDB query, SheetJS parse is the bottleneck, Size limits SOFT 25 MB / HARD 100 MB (validation.ts), Virtualized grid, Phase 5 Plan - Hardening, Pilot & Rollout (+8 more)

### Community 19 - "Runtime Dependencies"
Cohesion: 0.15
Nodes (16): dependencies, @duckdb/duckdb-wasm@^1.29.0, fflate@^0.8.2, pdfjs-dist@^6.2.108, pyodide@^314.0.2, xlsx@0.18.5, description, name (+8 more)

### Community 20 - "DuckDB Query Engine"
Cohesion: 0.24
Nodes (14): columnDuckType(), describeTables(), esc(), getDB(), insertTable(), normalize(), registerSheet(), resetTables() (+6 more)

### Community 21 - "Notebook Draft Storage"
Cohesion: 0.22
Nodes (13): clearDraft(), describeAge(), isDraftEnabled(), loadDraft(), NotebookDraft, saveDraft(), setDraftEnabled(), trim() (+5 more)

### Community 22 - "TypeScript Config"
Cohesion: 0.12
Nodes (15): compilerOptions, esModuleInterop, isolatedModules, lib, module, moduleResolution, noFallthroughCasesInSwitch, noUnusedLocals (+7 more)

### Community 23 - "Python Error Hints"
Cohesion: 0.22
Nodes (11): cellLine(), closest(), didYouMean(), distance(), ExplainContext, Explained, explainPythonError(), finalLine() (+3 more)

### Community 24 - "Python Syntax Highlighting"
Cohesion: 0.23
Nodes (8): escapeHtml(), BUILTINS, esc(), highlightPython(), identClass(), KEYWORDS, CodeEditorOptions, PAIRS

### Community 25 - "Column Profiling Schema"
Cohesion: 0.32
Nodes (9): ColumnProfile, describeColumn(), inferColumnKind(), profileColumn(), sampleCell(), sampleRowsText(), schemaTextForAI(), ColumnKind (+1 more)

### Community 26 - "Security & Privacy Controls"
Cohesion: 0.26
Nodes (8): Workstream 5.3 Security & privacy review, Security & Privacy (Phase 5.3), Content Security Policy directives, connect-src 'self' exfiltration block, No-exfiltration E2E test (privacy.spec.ts), Regression guards, Service worker caches only app assets + DuckDB engine, CSP meta tag (index.html)

### Community 27 - "Dev Dependencies"
Cohesion: 0.18
Nodes (10): devDependencies, @playwright/test@^1.49.1, typescript@^5.6.0, vite@^5.4.0, vite-plugin-pwa@^0.20.5, vitest@^2.1.8, typescript, vite (+2 more)

### Community 28 - "App Shell Mounting"
Cohesion: 0.17
Nodes (6): mountShell(), wireHelp(), wirePanelDrop(), wirePanelResize(), app, onOfflineReady()

### Community 29 - "Privacy & Tool Lookup"
Cohesion: 0.24
Nodes (9): findTool(), ToolDef, TOOLS, DataPanelOptions, renderHelp(), renderRoute(), setAppStatus(), setSwitcherLabel() (+1 more)

### Community 30 - "Tool E2E Tests"
Cohesion: 0.17
Nodes (10): xlsxSheets(), CMP_A, CMP_B, DUPES, FEB, JAN, MESSY, REFS (+2 more)

### Community 31 - "Font & Icon Licences"
Cohesion: 0.18
Nodes (9): Bundled fonts licence note, Instrument Sans font (OFL 1.1), Newsreader font (OFL 1.1), SIL Open Font License 1.1, Spline Sans Mono font (OFL 1.1), Lucide icons licence (ISC + Feather MIT), Feather-derived icons MIT License (Cole Bemis), ISC License (Lucide) (+1 more)

### Community 33 - "Home Screen & Switcher"
Cohesion: 0.18
Nodes (7): renderHome(), card(), wireSwitcher(), IconName, iconTool(), P, TOOL

### Community 34 - "Python E2E Tests"
Cohesion: 0.18
Nodes (5): bootNotebook(), mplStaged, pandasStaged, pyDir, STAFF

### Community 35 - "NPM Scripts"
Cohesion: 0.20
Nodes (10): scripts, build, dev, package, preview, pyodide-assets, test, test:e2e (+2 more)

### Community 36 - "Notebook Design Decisions"
Cohesion: 0.33
Nodes (6): FIXED-6 Foreign notebook execution blocked until confirmed, JupyterLite, Crash recovery and undo, Plain-English error translation (pyerrors.ts), Python notebook tool, Stop button (restart engine)

### Community 37 - "Recipe Library & SQL"
Cohesion: 0.28
Nodes (7): Recipe library (snippets.ts, removed), Grid sortable / formatNumbers options, Copy schema for AI, Copy with first 5 rows, Query (SQL) tool, SourceSpec table/column setup, Sticky schema rail

### Community 38 - "Code Editor Widget"
Cohesion: 0.33
Nodes (5): createCodeEditor(), grow(), insert(), paint(), sync()

### Community 39 - "Hash Router"
Cohesion: 0.40
Nodes (5): navigate(), onRouteChange(), fire(), parseHash(), Route

### Community 40 - "App Icon"
Cohesion: 0.67
Nodes (4): Excel Tools App Icon (64x64 SVG), Blue Rounded-Square Background (#1f6feb), Spreadsheet / Excel Motif, White Spreadsheet Grid Glyph (2x2 cells)

### Community 41 - "Panel Toggle"
Cohesion: 1.00
Nodes (3): wirePanelToggle(), sync(), toggle()

## Ambiguous Edges - Review These
- `OPEN-5 No Trusted Types` → `render() results table`  [AMBIGUOUS]
  spike/wasm-spike.html · relation: conceptually_related_to

## Knowledge Gaps
- **24 isolated node(s):** `Sticky schema rail`, `GitHub Pages deploy (deploy.yml)`, `SourceSpec table/column setup`, `Live app on GitHub Pages`, `PWA install delivery` (+19 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 269 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `vitest` connect `CSV Safety & Serialization` to `Tool Registry & Data Grid`, `Transform, Split & Merge`, `Column Types & Query`, `PDF Table Extraction`, `Local Server & Validation`, `Notebook Format (ipynb)`, `Runtime Dependencies`, `Notebook Draft Storage`, `Python Error Hints`, `Python Syntax Highlighting`, `Column Profiling Schema`, `Dev Dependencies`?**
  _High betweenness centrality (0.056) - this node is a cross-community bridge._
- **What connects `Sticky schema rail`, `GitHub Pages deploy (deploy.yml)`, `SourceSpec table/column setup` to the rest of the system?**
  _24 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Tool Registry & Data Grid` be split into smaller, more focused modules?**
  _Cohesion score 0.056511056511056514 - nodes in this community are weakly interconnected._
- **Why does `xlsx` connect `Runtime Dependencies` to `E2E Test Helpers`, `CSV Safety & Serialization`, `Tool E2E Tests`?**
  _High betweenness centrality (0.056) - this node is a cross-community bridge._
- **Should `Transform, Split & Merge` be split into smaller, more focused modules?**
  _Cohesion score 0.05669710806697108 - nodes in this community are weakly interconnected._
- **Why does `el()` connect `Tool Chrome Chips` to `Tool Registry & Data Grid`, `Transform, Split & Merge`, `Column Types & Query`, `PDF Table Extraction`, `Code Editor Widget`, `Python Tool UI`, `Notebook Cell Editing`, `Notebook Draft Storage`, `Python Error Hints`, `Python Syntax Highlighting`, `Column Profiling Schema`?**
  _High betweenness centrality (0.044) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `OPEN-5 No Trusted Types` and `render() results table`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._