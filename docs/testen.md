> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Hoe je iets nameet

Nearly every rule in this file ends in "measure it, don't assume it", so here
is how, because it has been re-derived more than once.

Checks are **throwaway scripts in a headless browser**, written in the
scratchpad and not committed — the thing being checked is usually a layout, a
tap target, a sort order or a one-time migration, none of which a unit test
reaches. The pattern:

1. `npm install && npm run build`. The container is wiped between sessions, so
   `node_modules` is often gone and `vite: not found` means exactly that.
2. Serve the **repo root** over a tiny static server mounted at
   `/mijn-avonturen/`, the same sub-path Pages uses. Serving it at `/` makes
   every asset 404, because `index.html` is hand-written with that prefix.
3. Drive it with `playwright-core`. It is **not** a project dependency and must
   not become one — install it in the scratchpad (`npm install
   playwright-core` there) and import it by absolute path, so a plain
   `npm install` in the project cannot wipe it.
4. Launch with `executablePath` pointing at the preinstalled Chromium and
   `args: ["--no-sandbox", "--no-proxy-server"]`. **Glob for the binary**
   (`/opt/pw-browsers/chromium-*/chrome-linux*/chrome`); the version number in
   that path changes under you, and so does the directory name
   (`chrome-linux` became `chrome-linux64`).

Two habits that have each caught a real bug:

- **Collect `pageerror`** and report the list. A silent React error otherwise
  looks like a passing test.
- **Stub the outside world** with `context.route()`. OSRM and Nominatim are
  blocked by the egress proxy here, so a test that needs driving distances
  answers them itself. Give the stub **random** distances rather than an
  ascending series: with an ascending series a sort test passes even when
  nothing is sorted.

- **Setting up "a phone that already has data" has two traps**, and both make a
  test pass while testing nothing. First, the preparing page load *is* a fresh
  install, so every migration marker is already set by the time you write to
  `localStorage` — clear the marker you mean to exercise. Second, do not write
  that storage from the running app's page: React keeps persisting its own
  state afterwards and overwrites you. Load the app once so the migrations run,
  then navigate to a **blank page on the same origin** and prepare the storage
  there with the app closed. Attach the `pageerror` collector after that, or
  the helper page's own missing favicon is reported as an app error.

- **"Wat doen we?" toont maar `MAX_SUGGESTIES` (8) van de passende avonturen**,
  met de rest achter "nog N meer die nu passen". Afwezigheid in de tekst van
  dat scherm bewijst dus niets zolang de hele lijst erin staat — twee
  winteritems leken te ontbreken terwijl ze gewoon op plek negen en tien
  stonden. Zet voor zo'n controle alleen de regels die je test in `av_db`, plus
  alle migratiemarkeringen zodat er niets bijkomt. Een maandfilter test je met
  een **vastgezette klok**, en die moet via `addInitScript` vóór de app laadt,
  anders heeft die de echte maand al gelezen.

And the honest limit: a stub proves what the app asks for and what it does with
the answer, not that the real service replies that way. Say so when reporting.

`npm run build` is the primary command: it writes the production build straight into the repo root (see Deployment). To preview the built app the way GitHub Pages serves it (root mounted under `/mijn-avonturen/`), serve the repo root through a static server at that sub-path and open `…/mijn-avonturen/`. Note there is **no** `npm run dev` flow here: the root `index.html` is hand-written to reference the built assets, not `/src/main.jsx`, so a Vite dev server won't hot-load source — rebuild instead.
