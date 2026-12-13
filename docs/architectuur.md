> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Architecture

- **`src/main.jsx`** — React entry; mounts `<App>` and imports `src/styles.css`.
- **`src/App.jsx`** — state, CRUD handlers, the tab bar, and all overlays (modal, settings panel, confirm dialogs). Read this first; the views below are presentational.
- **`src/lib/afleiden.js`** — derives usable data from the free-text fields that already exist. `maandenUitPeriode` parses `periode` (`"juli-aug"`, `"okt-feb"`, `"lente/zomer"`) into month numbers; `afstandUitLocatie` maps `locatie` to one of `dichtbij` / `buurland` / `europa` / `ver` plus a region name. `verrijk()` adds `maanden`, `afstand`, `regio` and `soort` to an activity. **These are computed, never stored** — the free text stays the single source of truth, so there is nothing to migrate when the parser improves.
- **`src/views/NuView.jsx`** — the "Wat doen we?" home screen: only shows uitjes that fit the current month and the chosen distance, and that are not done — unless they are done *and* rated 3+, which brings them back (see "Waardering"). Contains the "Verras me" picker and its category chips.
- **`src/views/LijstView.jsx`** — one list view reused by all three soorten. Uitjes render as compact `ActivityCard`s in a flat grid; hikes and reizen are "saved for later" and render as richer `WishCard`s grouped by distance.
- **`src/data/seed.js`** — default data and fixed lists: `SEED_ACTIVITIES`, `SEED_CATEGORIES`, `SOORTEN`, `MARKERINGEN`, `COLOR_PALETTE`, `EMOJI_OPTIONS`, plus the `sanitize*` functions. Edit here to change starter content.

## Categorie versus tags

An activity has **exactly one `categorie`** and **any number of `tags`**. That
split is deliberate and load-bearing: the category decides the `soort`, and the
soort decides which of the three tabs the activity lives in. Two categories
would mean two possible tabs for one item, with no rule to pick between them.
Tags carry no soort, so they can be combined freely — which is what you want for
something that is both "water" and "kids".

Categories therefore name a **kind of thing** (Water, Eten & drinken, Cultuur,
Dieren, Speelpark, Hike…), never an audience or a mood. An earlier set mixed the
two axes — `Kids`, `Ontspanning` and `Leisure` sat next to `Water` and
`Pretpark` — which forced two restaurants into two different categories purely
because one of them had a playground. `lib/migratie.js` holds the one-time
conversion away from that, and is the place to look before adding a category.

The same file also carries `vulAanMetBundel()`: new finds added to
`EXTRA_SEPT_2026` in the seed would otherwise never reach a phone that already
has stored data, because the seed is only read when `av_db` is empty. It adds
by id, once, guarded by `av_bundel_sept26` — delete one afterwards and it stays
deleted.

That migration is worth understanding before touching it:

- It runs **once**, guarded by `av_assen_gemigreerd` in localStorage. Without
  that marker it would re-run on every load and drag an item back the moment
  the user moved it somewhere else by hand. There is a regression test for
  exactly that.
- An item whose name it does not recognise **stays where it is**, and a retired
  category is only deleted once nothing points at it any more. So a
  self-added adventure in `Ontspanning` keeps both the item and the category
  alive, rather than being dumped into an arbitrary bucket.
- Migrated items are `stempel()`ed so the new layout wins over a device that
  still has the old one.
- The same map builds the seed, so a fresh install and a migrated phone end up
  identical rather than drifting apart.

`schoonTags()` in `data/seed.js` is the single normaliser (trim, collapse
whitespace, cap at `MAX_TAGS`, drop case-insensitive duplicates so "Kids" and
"kids" never coexist). It is used by `sanitizeActivities`, by `saveActivity`,
**and by both directions of sync** — one definition, so stored, typed and
synced tags always have the same shape.

`tags` is handled separately from `ITEM_VELDEN` in `sync.js`: that loop falls
back to `""` for missing values, which would turn a missing array into an empty
string. Filtering by several tags is an **intersection**, not a union — the
point of tags here is finding the overlap.

## Soorten (the three tabs)

Every category carries a `soort` (`uitje` | `hike` | `reis`) which decides the tab its activities appear in. **Do not key this off category names** — an earlier version hardcoded `["Hike NL", "Hike"]`, which silently emptied the Hikes tab if a category was renamed. `soortVoorNaam()` only supplies the default for pre-existing data; after that the stored `soort` wins, and the settings panel lets the user move a category between tabs.
- **`src/lib/notities.js`** — reads the free-text `notities` field as paragraphs plus "let op" blocks. See "Notities" below.
- **`src/lib/rijden.js`** + **`src/useRijden.js`** — driving distance and time from a home address the user sets in the app. See "Rijafstand" below.
- **`src/useLocalStorage.js`** — a `useState` wrapper that persists to `localStorage`.
- **`src/lib/sync.js`** — optional sharing between two people. See "Delen" below.
- **`src/components/`** — presentational pieces: `Header`, `ActivityCard`
  (compact, for uitjes) and `WishCard` (roomier, for hikes and reizen),
  `DetailModal` (both the read-only view *and* the add/edit form, switched by a
  `mode` prop), `ConfirmDialog`, `SettingsPanel` (home address and category
  management), `DeelPaneel` (the share panel), `AfstandSlider`, `Notitie`,
  `Sterren`, `ThuisInstelling`, `Toast`, and `ErrorBoundary` — which wraps the
  whole app in `main.jsx` and offers a two-step wipe that copies the data to
  the clipboard first, so a crash never forces you to throw the list away
  blind.
- **`src/useFoto.js`** — reads one photo out of IndexedDB for a card. See
  "Foto's" for why it revokes its object URL.
- **`src/styles.css`** — all styling, plain CSS with class names matching the JSX (`.card`, `.chip`, `.modal`, `.vbtn`, …). All animation is CSS keyframes; there is no animation library. Fonts (Syne, DM Sans) load from Google Fonts via `@import`.

## Data model

Two `localStorage` keys, **which must not be renamed** or existing users lose their data:

- **`av_db`** — array of activities: `{ id, naam, locatie, categorie, type, link, notities, gedaan, favoriet, periode, tags, waardering, foto }`. `gedaan` and `favoriet` are **independent booleans** — an older single `status` field conflated them, so ticking a favourite as done wiped its favourite mark. `sanitizeActivities` migrates the old `status` field on read.
  `waardering` is 0 (no opinion yet) or 1–5; `schoonWaardering()` is its single
  normaliser, used by the sanitizer **and by both directions of sync**, exactly
  like `schoonTags()`. It is kept when `gedaan` is switched off, so an
  accidental untick does not throw an opinion away. Like `tags` it is handled
  separately from `ITEM_VELDEN` in `sync.js`: that loop's `""` fallback would
  turn a missing number into an empty string. The Postgres column carries the
  0–5 bound itself, so a row arriving past the app cannot hold a 9.
- **`av_cats`** — object mapping a category name → `{ emoji, kleur, gradient, soort }`.

Two further keys exist but are **not** data in the same sense: `av_thuis` (the
home address, device-only, never synced) and `av_routes` (a cache of driving
times, throwaway). Deleting either loses nothing.

Both `sanitize*` functions also run over the seed defaults (see `useLocalStorage`), so stored and default data always have the exact same shape.

An activity's `categorie` is a string that keys into `av_cats`; unknown categories fall back to `FALLBACK_CATEGORY`. Deleting a category either reassigns its activities to another category or removes them (see `removeCategory` in `App.jsx`).
