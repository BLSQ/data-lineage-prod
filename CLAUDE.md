# CLAUDE.md — Data Lineage visualization

Context for anyone (human or Claude) iterating on this project. Read this first.

## What this is

A single-purpose, **generic** interactive data-lineage web app. It renders data
sources, pipelines, and dashboards as a left-to-right dependency graph for any project —
nothing is hardcoded to a specific org.

**The app reads its data from a workbook at runtime.** On open, `index.html` loads
`app.js`, which fetches `data_lineage_template.xlsx` from the same folder, parses its
`Config`/`Nodes`/`Edges` sheets (SheetJS is bundled locally in `vendor/xlsx.min.js`, no
internet needed), and draws the graph. Replace the `.xlsx` with a different one (same
name) and reload → a new lineage, no code changes, no buttons.

⚠️ Browser security: a page opened by double-click (`file://`) is not allowed to read
sibling files. Auto-load therefore works when the folder is **served over http** — use
the included `Run Data Lineage.bat` (starts a local server), host the folder, or deploy
it as an OpenHexa static webapp. When opened via `file://`, the app shows a drop zone;
drag the `.xlsx` onto the page to render (the only no-server fallback, and it needs a drag
gesture — there is intentionally no load button).

## Files

The app used to be a single self-contained `index.html`. It is now split into separate
files so the markup, styling, app logic, and vendored library each live on their own —
this is also the shape OpenHexa static webapps expect (an `index.html` at the root plus
sibling assets served as-is).

- `index.html` — the HTML shell only: `<head>` links `style.css` and `vendor/xlsx.min.js`,
  the `<body>` holds the header/legend/stage markup, and it loads `app.js` at the end.
  No inline CSS or JS anymore.
- `style.css` — all styling (the `:root` color variables, node/edge/tooltip/legend rules,
  the drop-zone overlay). Referenced from `index.html` via `<link rel="stylesheet">`.
- `app.js` — all application logic: the `ICON`/`CATGLYPH`/`TYPEGLYPH` maps, `SIZE`,
  `DEFAULT_TITLE`/`DEFAULT_SUBTITLE`, the workbook fetch/parse (`renderWorkbook`,
  `loadBuffer`), `applyConfig()`, layout + render (`build`, `computeLayer`, `edgePath`),
  and all interactions. Loaded after SheetJS so the `XLSX` global is available.
- `vendor/xlsx.min.js` — SheetJS, bundled locally (no CDN / internet needed). It defines
  the global `XLSX` used by `app.js`. **Load order matters: this must come before
  `app.js`** (index.html already orders them correctly).
- `data_lineage_template.xlsx` — **the workbook the app reads.** This IS the live data
  source now (not just a record). Edit it / replace it to change the diagram.
- `Run Data Lineage.bat` — starts a local web server (Python or Node) and opens the app,
  so auto-load works. Keep it beside `index.html`.
- `data_lineage_drc_sample.xlsx` — the original small DRC · PNLP example (12-ish nodes).
- `data_lineage_large.xlsx` — a large stress-test example (46 nodes, 12 pipelines,
  7 dashboards, vaccine/campaign/cold-chain/stock theme). Currently also copied into
  `data_lineage_template.xlsx` so the app shows it on open.
- `CLAUDE.md` — this file.

To switch which dataset the app shows, copy the workbook you want over
`data_lineage_template.xlsx` (keep that exact name) and reload.

## Config (header text)

`Config` sheet, `key`/`value` rows: `title` (big header text) and `subtitle` (accent text
beside it, e.g. workspace/project name — blank for none). Read from the workbook at load
and applied by `applyConfig()` (in `app.js`), which also sets the browser tab title.
`DEFAULT_TITLE` / `DEFAULT_SUBTITLE` in `app.js` are only fallbacks shown before/if the
workbook loads. This is why the app is not tied to any one project — change these in the
sheet to rebrand.

## Data model (Nodes + Edges)

Sheets in the workbook (`Config`, `README`, `Nodes`, `Edges`).

**Nodes** — one row per unique thing. Columns:
`node_id, display_name, category, type, platform, link, description`
- `node_id` — unique, stable, lowercase_no_spaces. Dedup + edge wiring rely on it.
- `category` — one of `Data`, `Pipeline`, `Dashboard`.
- `type` — Data nodes only: `Table`, `Parquet file`, `CSV`, `Excel`, `Endpoint`.
  Leave blank for Pipeline/Dashboard.
- `platform` — the tool/host, drives the icon. Data & pipelines: `OpenHexa`, `DHIS2`,
  `API`, `Excel`. Dashboards: `Superset`, `PowerBI`, `Tableau`, `DHIS2`.
- `link` — node-specific URL (shown in tooltip). Don't reuse one generic link.

**Edges** — one row per arrow, in the direction data flows: `source_id, target_id`.
A pipeline output that another pipeline reads is ONE node, wired with two edges
(this is what makes pipeline chains visible).

The workbook is the single source of truth — there are no baked-in data arrays in the code.
To change what the app shows, edit the `.xlsx` (Config, Nodes, Edges) and reload.

## How the app works (architecture)

- On load `app.js` calls `fetch("data_lineage_template.xlsx")`, parses it with SheetJS
  (loaded from `vendor/xlsx.min.js`) via `renderWorkbook` → reads `Config`, `Nodes`,
  `Edges`; `_findSheet` is case/'contains' tolerant; header rows auto-detected and
  skipped), then calls `applyConfig()` + `build()`. If the fetch fails (file:// or missing
  file) it shows the drop-zone overlay; dropping a workbook routes through the same
  `loadBuffer` path.
- `build(rawNodes, rawEdges)` is the single data-driven render entry point. It normalizes
  rows → node objects, validates edges (drops any with unknown node ids and flashes a
  warning), lays out the graph, and renders. Safe to call repeatedly (clears prior render).
- **Layout**: layered DAG via longest-path layering (`computeLayer`). Column = dependency
  depth. All dashboards are then force-pinned to `maxNonDashLayer + 1`, i.e. the far-right
  column, regardless of their computed depth. Nodes within a column are ordered
  Data → Pipeline → Dashboard, then alphabetically, and vertically centered.
- **Sizes**: Data nodes are small (184×66); Pipelines (224×104) and Dashboards (224×110)
  are larger. See the `SIZE` map in `app.js`.
- **Edges**: smooth cubic bezier curves (`edgePath`) with arrowheads. Markers use
  `markerUnits="userSpaceOnUse"` with `refX=6` (center of a 12-wide head), and each path
  ends at `x2 - 6`, so the line terminates in the center of the arrowhead and the tip
  lands on the target's border — alignment holds even when the highlighted stroke gets
  thicker.

## Styling conventions

All styling lives in `style.css`.

- Dark theme. CSS variables at `:root` hold all colors; data-type colors are
  `--t-table` (blue), `--t-parquet` (gold), `--t-csv`/`--t-excel` (green),
  `--t-endpoint` (red), plus `--pipe` (purple), `--dash` (pink).
- **Data boxes are colored by TYPE, not role**: rounded rect with a 4px left accent bar
  in the type color (`.dt-Table`, `.dt-Parquet`, `.dt-CSV`, `.dt-Excel`, `.dt-Endpoint`).
  Endpoints use a solid border (same as other data), just red.
- **Pipelines**: bigger, purple, chamfered chip shape (`border-radius:22px 7px 22px 7px`),
  two-gear glyph.
- **Dashboards**: bigger, pink card with a thin window title-bar strip at top (no dots),
  monitor/bar-chart glyph.
- Each node shows a category/type glyph in a colored `.cat` box + a platform icon in
  `.ico` + name + a type/tool badge. **Endpoints show a single icon** (the `showIco`
  guard in `app.js` suppresses the duplicate platform icon).

## Icons

All icons are inline SVG strings in the `ICON` map in `app.js` (platform/tool + the
`parquet`, `csvfile`, `db` data-type file logos). `CATGLYPH` holds pipeline/dashboard
glyphs; `TYPEGLYPH` maps a data type → its glyph. To add a platform/type: add an SVG to
`ICON`, extend `platformIcon()` (platform → icon key) and/or `TYPEGLYPH` in `app.js`, and
add a `--t-*` color + `.dt-*` / `.badge.b-*` CSS rule in `style.css` if it's a new data
type.

## Interactions

All in `app.js`.

- **Hover** a node → tooltip (name, `subtitleOf` line = category — type/tool · platform,
  description, clickable link). There is intentionally no under-tile subtitle popup
  (removed).
- **Click** a node → highlight its full lineage (all upstream + downstream), dim the
  rest, animate + recolor the connecting edges and their arrowheads. Click empty space
  to clear. ⚠️ The edge-highlight rule (`#canvas.focusing path.edge.hl`) in `style.css`
  is id-scoped so it beats the dimming rule (`#canvas.focusing path.edge`) on specificity
  — keep it that way or highlighted arrows go invisible.
- **Drag** empty canvas → pan (adjusts `stage.scrollLeft/Top`; a moved flag prevents an
  accidental clear on mouseup).
- **Zoom** with +/− buttons or Ctrl/⌘+scroll. Uses CSS `zoom` (not `transform`) so the
  scroll area grows and you can pan to reach everything when zoomed in.

## Layout chrome

- Big title + all usage instructions as a muted subtitle row directly under it.
- Horizontal legend strip below the header (swatches only). `layoutOffset()` measures
  header + legend heights and offsets the stage so the graph always sits below them
  (recomputed on resize).

## How to iterate

- New / changed data: just edit or replace `data_lineage_template.xlsx` (Config, Nodes,
  Edges) and reload — **no code changes**. The app reads it live. This is the whole point.
- Look tweaks: edit `style.css` (colors via `:root`, box appearance, legend).
- Behavior/logic tweaks: edit `app.js` (box sizes via `SIZE`, icons, interactions, copy,
  parsing).
- Markup tweaks: edit `index.html` (header, legend, stage container). Keep the
  `vendor/xlsx.min.js` → `app.js` load order intact.
- There are no baked-in data arrays; the workbook is the single source of truth.

## Verification (do this after changes)

The graph invariants were checked programmatically and should stay true:
- no dangling edges (every `source_id`/`target_id` exists in Nodes);
- correct left→right layering (every edge goes to a strictly higher column);
- all dashboards alone in the far-right column;
- clicking a leaf node traces back through the full chain to its sources.

Quick checks:
- `node --check app.js` and `node --check vendor/xlsx.min.js` catch syntax errors.
- Serve the folder over http (e.g. `python3 -m http.server`) and confirm `index.html`,
  `style.css`, `app.js`, `vendor/xlsx.min.js`, and `data_lineage_template.xlsx` all return
  200 and the graph renders.
- SheetJS can be smoke-tested headlessly: `const X=require("./vendor/xlsx.min.js");
  X.read(fs.readFileSync("data_lineage_template.xlsx"))` should list the
  `Config, README, Nodes, Edges` sheets.

jsdom tends to hang on this app's CSS, so prefer static/string checks over full DOM
execution when verifying.

## Decisions & assumptions worth remembering

- Data nodes are positioned purely by edges (no manual source/output split) — that's what
  lets the layout scale to any file.
- CSV and Excel share one green file logo and color.
- DHIS2 can be either a data source/push platform or a dashboard tool.
- Platform `API` and type `Endpoint` both map to the red endpoint globe icon.
- Header title/subtitle live in the `Config` sheet (sample values: `Data Lineage` /
  `DRC · PNLP`) — the app is generic, not tied to any project.
- SheetJS is vendored locally (`vendor/xlsx.min.js`) rather than pulled from a CDN so the
  app works fully offline and inside sandboxed hosts like OpenHexa static webapps.
