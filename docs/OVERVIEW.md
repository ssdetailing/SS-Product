# Rail Builder overview

Working copy of the public app **QIW RAIL BUILDER v1.1 - Clean Grid**, imported from [qiw-detailing/RAIL-BUILDER](https://github.com/qiw-detailing/RAIL-BUILDER) at commit `a543156a701b9baf70e30554a18ac3cd23ed1c39` (`Format Flat Bar (FB) BOM descriptions as Thickness x Width`, committed 2026-12-03 on source `main`). History was merged in with `--allow-unrelated-histories`, so the original commits are still in this repo. Nothing in the app was changed.

The live public site is [qiw-detailing.github.io/RAIL-BUILDER](https://qiw-detailing.github.io/RAIL-BUILDER/). This copy is a plain static site and can be hosted the same way on GitHub Pages.

## What a user does

A detailer opens one page and designs balcony guardrail in the browser.

The sidebar is a **Balcony Rail Configurator**. A job is a list of balconies (A, B, C, …). Each balcony has a base drawing number, a quantity, a main panel, and optional left and right returns. The page starts with Balcony A already filled in: Executive style, 144 inches long, both returns on, wizard step `done`.

On a panel the user picks a rail style, length, end posts, mid posts, and whether to include base plates. Changing a value redraws the elevation in the main viewport and refreshes the piece-mark table under it (mark, component, AISC size, quantity, cut length).

Toolbar actions:

- Zoom, pan, and an **Advance Features** panel: **6" Extra** (on by default), **4" at free end**, and **Loose Post Mode**.
- **PDF Preview** swaps the SVG for an 11×17 blueprint in an iframe.
- **Download DXF** writes the current Maker.js model.
- **Export Drawing** opens a title-block form (drawing number, fab number, job, Tekla main mark, revision, finish, contractor, address) and can emit a PDF package plus a Tekla PowerFab FBOM CSV.

There is no login and no save. Refreshing the page drops the job.

## Tech stack

No build step, no bundler, no npm project. `index.html` loads classic scripts into one page.

| Piece | Role |
| --- | --- |
| HTML / CSS | Layout. Dark drafting UI in `css/style.css`. |
| `js/app-v16-new.js` | UI, wizard state, BOM, PDF sheets. About 20,500 lines. Loaded as `?v=104.0`. |
| `js/cad-engine-v16-new.js` | Geometry and DXF. `CadEngine`. Loaded as `?v=88.0`. |
| `js/shapes-db.js` | `SHAPES_DB`: HSS, pipe, plate, W-beam, angle sizes. |
| `js/sketch-processor.js` | Stroke-to-shape guesser for a sketch mode the current page cannot open. |
| Maker.js 0.18 | 2D models and DXF (`browser.maker.js`). |
| Bezier.js | Curves (`bez.js`). |
| jsPDF 2.5.1 | Blueprint PDFs. |
| Lucide | Icons. |
| SheetJS (`xlsx`) 0.18.5 | FBOM spreadsheet. CDN only. |
| JSZip 3.10.1 | Zipped drawing package. CDN only. |

The cache-bust query strings (`v=104.0` and so on) are edited by hand.

## File layout

What the page actually runs, from `index.html`:

```
index.html
css/style.css
bez.js
browser.maker.js
lucide.min.js
jspdf.umd.min.js
js/shapes-db.js
js/cad-engine-v16-new.js
js/sketch-processor.js
js/app-v16-new.js
```

`js/lib/` holds the same four vendor files as a fallback if the root copies fail to load. After that, the page tries a CDN.

These are older copies and are not loaded by `index.html`:

- Root `app.js`, `js/app.js`, `js/app-v16.js`, `js/app.js.bak`
- `js/cad-engine.js`, `js/cad-engine-v16.js`
- `test.html` (a second copy of the page)

Also in the tree, and not part of the product: PowerShell helpers (`serve.ps1`, `test_server.ps1`, `run_tests.ps1`), `task.md` (a finished punch list), scratch text files, `test_output.pdf`, and `logo_base64.txt`. The logo used on sheets is a base64 PNG at the top of `js/app-v16-new.js`.

`firebase.json` points Firebase Hosting at the repo root and skips `*.md`, `*.ps1`, tests, and `*.bak`. `.firebaserc` names the old project `qiw-rail-builder`.

## How the rail is calculated

All shop dimensions are **inches**. The screen and the PDF show architectural feet and inches, rounded to the nearest 1/16. When Maker.js is present, the SVG scale is 25.4 (millimeters per inch).

A panel is a record: style, length, post options, profiles, mesh, base plate, `extra6`, `freeEnd4`. `getResolvedPanelProperties()` turns that record into numbers. Preset styles then overwrite the numbers.

| Style | What is locked |
| --- | --- |
| `classical` | 41" rail height, 45.75" posts, HSS 1.5×1.5×11GA posts, HSS 1.5×1.5×16GA top and bottom rails, 1/2"×1/2×16GA pickets at 4" centers, no mid rail |
| `executive` | Same as classical, plus a mid rail 3" below the top rail |
| `urban_balcony` | Same posts and rails, no pickets, wire mesh |
| `villa_balcony` | Urban, plus the 3" mid rail |
| `*_custom` | Same family, but sizes come from the form |

`CadEngine.createRailCatalog()` builds one elevation: posts, rails, pickets or mesh, optional base plates. `createCombinedBalconyModel()` stitches the main panel and returns. `createBalconyTopView()` is the plan. `createLoosePostModel()` is the loose-post sheet.

**6" Extra** (default on). The main panel is drawn 12" longer than the typed length (6" past each end). A return grows by 6". Mid-post layout uses the original length, then main-panel posts shift 6" to the right.

**Mid posts.** `default` places `ceil(length / 48) - 1` posts, 48" apart, with equal leftovers at the two ends. `custom_standard` spaces a chosen count evenly in the clear span. `custom` walks a list of spacings from the left.

**Pickets.** Centers sit on a 4" grid anchored to the first mid post, or to the left post center, or to the right post center. Pickets that land on a mid post are dropped. **4" at free end** (classical and executive only) lengthens a post-less end so the last picket is 4" in from that end and still on the grid.

**Mesh.** Default grid is 2"×2", wire diameter 0.135". The frame is flat bar with butt joints: horizontal bars run through, vertical bars fit between them, and the vertical BOM length is shortened by 2". Mesh styles do not list pickets.

**Base plates.** Off unless the user turns them on. The QIW standard plate `QBP54` is 5×5×1/4 with 1/2" holes; the other standard is 4×4×3/16 with 3/8" holes. A plate can also be a custom rectangle, polygon, or wall mount. Loose-post plates appear only when that loose post is set to include one.

**Weights.** Flat bar and plate weight uses `thickness × width × length × 0.2833` (pounds per cubic inch, about 490 lb/ft³). Piece marks group equal cut lengths. On preset styles, bottom and mid rails of the same length share one mark.

The same three functions exist twice, once in `js/app-v16-new.js` and once in `js/cad-engine-v16-new.js`: `resolveMidPostCenters`, `getPicketPositions`, and `resolveFreeEndExtensions`. The app script loads second, so its copies win as globals. `CadEngine.resolveFreeEndExtensions` calls the global, so the two files have to stay in step by hand.

PDF generation is `generateBlueprintPDF` inside the page script, on the order of 7,000 lines: sheet layout, leaders, Section A, title block, BOM, loose posts, and the base-plate sheet. Sheets are 11×17 landscape.

## External dependencies

Loaded from the network on every visit:

- Google Fonts: Inter and JetBrains Mono (`fonts.googleapis.com`, `fonts.gstatic.com`)
- SheetJS 0.18.5 from `cdn.jsdelivr.net` (FBOM). Not stored in the repo.
- JSZip 3.10.1 from `cdnjs.cloudflare.com` (zip package). Not stored in the repo.

Vendored, with a CDN fallback if the local file 404s:

- Bezier.js from `cdn.jsdelivr.net/npm/bezier-js@2`
- Maker.js 0.18.1 from jsDelivr, then unpkg
- Lucide from `unpkg.com/lucide@latest` (unpinned)
- jsPDF 2.5.1 from cdnjs

GitHub Pages can serve the page without those CDNs, but FBOM and zip export fail offline, and the Lucide fallback can change without a commit.

## How it is deployed

There is no compile step. The site root is the site.

- **GitHub Pages.** The public app is the repo root on Pages. This copy can be published the same way: enable Pages on the branch and leave the publishing directory at `/`.
- **Firebase Hosting.** `firebase.json` is set up for project `qiw-rail-builder`. That is the previous owner's project, not this repo's host.
- **Local.** `serve.ps1` is a PowerShell listener on port 8085. It serves files, disables caching, and accepts `GET /log` for debug beacons. Any static server works. Python's `http.server` does not implement `/log`.

## Bugs and fragile spots

Checked locally in headless Chrome against a static server. The page loads, the status line reads **Engineering Engine Ready**, the elevation SVG draws, and the BOM fills. There were **no JavaScript exceptions** and no red error banner. The console is not empty:

- Every redraw `fetch`es `/log?msg=DIAG_PATH...` for large SVG paths (`js/app-v16-new.js` around the SVG inject). `serve.ps1` answers that. GitHub Pages and a normal static server return 404, which Chrome logs as an error.
- `favicon.ico` is missing, so that request 404s too.

Other spots, from reading the code and from the screenshots:

- **Style label is wrong for mesh.** The viewport header only names Classical, Executive, and Classic Custom. Every other style, including Urban and Villa, is labeled **Executive Custom** (`styleLabel` in `renderCurrentCAD`). Switching the dropdown to Urban redraws mesh correctly and still prints Executive Custom.
- **Two version strings.** The document title says v1.1. The sidebar badge says v1.0.
- **Sketch and Draft cannot be opened.** The script listens for `.nav-btn` elements with `data-mode`. `index.html` has the sketch and draft panels, and no such buttons. Those modes, and the general shape catalog behind them (fence, W-beam, plate), are dead on this page. The category `<select>` is `display: none` and stuck on Rail Builder.
- **Nothing is saved.** Wizard state lives in memory only.
- **Duplicated logic.** Geometry helpers are copied in the app and the CAD engine. `formatPlateDesc` and `consolidateBOMItems` are each declared twice in `js/app-v16-new.js`; the second declaration wins. Several full generations of `app.js` / `cad-engine.js` sit beside the live files.
- **PDF layout is one function.** Leaders, sheet scale, and collision avoidance have been patched in place for a long time (`task.md`). A small change can move callouts on every style.
- **After drawing the SVG, diagonal `<line>` elements are deleted** if both delta-x and delta-y exceed 3 units. That was a mesh bugfix. It can also remove a real diagonal.
- **Mojibake** in `index.html`: degree options render as `0Â°` instead of `0°`.
- **QIW is hard-coded:** logo, "QUALITY IRONWORKS PROJECT", Houston address, checked-by `QIW`, and the QBP plate names. Export defaults are Quality Ironworks / Apex Builders.
- **CDN-only export libraries** and an unpinned Lucide fallback.
- **Manual `?v=` cache keys.** A fix that forgets to bump the query string ships the old file to anyone who already loaded the page.

## Proposed improvements

Not built in this copy. Ordered for a steel railing detailing and estimating product.

1. **Rebranding and shop defaults.** One small config (name, logo, address, default drawn-by / checked-by, drawing-number pattern) instead of QIW strings in the HTML and the PDF. Align the v1.0 / v1.1 labels.
2. **Save and reload a job.** Download and open a JSON of the balcony sets. Refresh currently throws the takeoff away.
3. **A real estimate next to the BOM.** The cut list is already there. Add a takeoff view: stock length, weight, finish, and quantity times balcony count, with the `0.2833` factor in one place. Keep the Tekla FBOM, and make the column names a config so another fab system can be added later.
4. **One geometry module.** Delete the unused `app-*.js` / `cad-engine-*.js` copies, drop the `/log` beacon, and stop maintaining picket and post math in two files. Fix the style label so Urban and Villa say what they are. Vendor SheetJS and JSZip and pin Lucide.
5. **A few geometry tests.** Picket grid, 6" extra, 4" free end, and mesh BOM quantities. The history of this app is mostly layout and quantity fixes, and there is no automated check today.
