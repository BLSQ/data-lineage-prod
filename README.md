# Data Lineage

An interactive **data-lineage** visualization: data sources, pipelines, and dashboards
drawn as a left-to-right dependency graph. It's generic — nothing is hardcoded to a
particular project. All of the graph's content is read from an Excel workbook at runtime,
so you change the diagram by editing a spreadsheet, not the code.

Runs as a static site anywhere, and is shaped to deploy directly as an
[OpenHEXA static webapp](https://docs.openhexa.com/static-webapps/) (a root `index.html`
plus sibling assets served as-is).

## How it works

On load, `app.js` fetches `data_lineage_template.xlsx` from the same folder, parses its
`Config`, `Nodes`, and `Edges` sheets with SheetJS (bundled locally, no internet needed),
and lays the nodes out as a layered graph. Hover a node for details, click it to trace its
full upstream/downstream lineage, drag to pan, and zoom with the buttons or Ctrl/⌘ + scroll.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page shell. Links `style.css`, loads `vendor/xlsx.min.js`, then `app.js`. |
| `style.css` | All styling (dark theme; node, edge, tooltip, and legend rules). |
| `app.js` | App logic: fetch + parse the workbook, lay out the graph, render, interactions. |
| `vendor/xlsx.min.js` | SheetJS, bundled locally so the app works fully offline. |
| `data_lineage_template.xlsx` | **The live data source.** Edit or replace it to change the diagram. |
| `CLAUDE.md` | Detailed architecture notes for anyone (or any agent) working on the code. |

## Run it locally

Browsers block `file://` pages from reading sibling files, so serve the folder over HTTP:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

If you open `index.html` directly instead, the app shows a drop zone — drag the `.xlsx`
onto the page to render it.

## Change the data

Edit the `Config`, `Nodes`, and `Edges` sheets in `data_lineage_template.xlsx` (keep that
filename) and reload. `Config` sets the header title/subtitle; `Nodes` is one row per
source/pipeline/dashboard; `Edges` is one row per arrow in the direction data flows. Column
definitions and the full data model are in `CLAUDE.md`.

## Deploy as an OpenHEXA static webapp

Upload these files to a Static webapp (root `index.html` is required); everything else is
served as-is from the same origin. See the
[OpenHEXA docs](https://docs.openhexa.com/static-webapps/).
