# OpenHEXA WebApp Diary — Data Lineage

A generic, self-contained interactive **data-lineage** web app. It renders data sources,
pipelines, and dashboards as a left-to-right dependency graph, reading all of its data
from an Excel workbook at runtime. Nothing is hardcoded to a specific project — swap the
workbook and reload to get a new lineage, with no code changes.

Built to run as an [OpenHEXA static webapp](https://docs.openhexa.com/static-webapps/)
(root `index.html` + sibling assets), or from any static web server.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | HTML shell. Links `style.css`, loads `vendor/xlsx.min.js` then `app.js`. |
| `style.css` | All styling (dark theme, node/edge/tooltip/legend rules). |
| `app.js` | App logic: fetch + parse the workbook, layout, render, interactions. |
| `vendor/xlsx.min.js` | SheetJS, bundled locally (no CDN, works offline). |
| `data_lineage_template.xlsx` | **The live data source.** Edit/replace to change the diagram. |
| `CLAUDE.md` | Deep-dive architecture notes for anyone iterating on the project. |

## Run it locally

Because browsers block `file://` pages from reading sibling files, serve the folder over
HTTP:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Alternatively, opening `index.html` directly shows a drop zone — drag the `.xlsx` onto the
page to render.

## Change the data

Edit the `Config`, `Nodes`, and `Edges` sheets in `data_lineage_template.xlsx` (keep that
exact filename) and reload. See `CLAUDE.md` for the data model and column definitions.

## Deploy as an OpenHEXA static webapp

Upload these files to a Static webapp (root `index.html` required). Everything else is
served as-is from the same origin. See the
[OpenHEXA static webapps docs](https://docs.openhexa.com/static-webapps/).
