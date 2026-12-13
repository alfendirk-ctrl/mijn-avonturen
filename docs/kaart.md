> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Kaart

`src/views/KaartView.jsx` plots everything on one map (a fourth tab). Leaflet is
`await import`ed, like tesseract, so it only downloads when the tab is opened.

**Coordinates are derived, never stored.** `lib/kaart.js` holds a small
gazetteer of the places that actually occur in the data and matches the earliest
one named in the free-text `locatie` — locations are written specific-to-general
("Culemborg, Gelderland"), so the leftmost match is the most precise. This keeps
the rule the rest of the app follows: the free text is the truth, nothing extra
to store, sync or migrate, and no geocoding service to depend on.

Two traps already paid for:

- Place names must match on a **word boundary**. `"Nederland"` contains the
  letters of `"ede"`, so plain `includes` silently pinned every
  location-less adventure on a village in Gelderland.
- `"Nederland"` and `"Europa"` are deliberately **absent** from the gazetteer.
  Twenty pins stacked on the centre of the country say nothing; those
  adventures are listed under the map instead, with a nudge to add a town.

The map opens fitted to the **nearby** adventures (`afstand === "dichtbij"`),
not to all of them. Fitting Thailand and the Pacific Crest Trail turns Europe
into one heap of overlapping 30px pins — on a phone that already happens at
Europe scale. Nothing is hidden: a line above the map counts what lies further
out, and zooming out reveals it.

A third trap, paid for later: **the effect that draws the pins must not depend
on callbacks from `App.jsx`.** `onOpen` there is a plain function, so it is new
on every render — and tapping a pin opens the detail modal, which *is* a
render. The effect re-ran and called `fitBounds`, so the map jumped back to its
opening view exactly when you opened something. The handlers now live in a ref
and `fitBounds` only runs when the set of points actually differs from last
time.

Measure that one **on the pins' own screen positions**, not on
`.leaflet-map-pane`'s transform: `fitBounds` leaves that transform alone and
moves the layers underneath, so a test watching the transform reports success
while the map visibly jumps. Before the fix two fixed pins sat 518px apart
after zooming in, and 129px the moment a pin was opened; after it, 518px
before, during and after.

Pins are `divIcon`s carrying the category emoji and colour — no image assets, so
nothing to bundle or break. Note `vite.config.js` gives non-CSS assets their own
filename: the single stable `assets/main[extname]` pattern would name every
image `main.png` and have them overwrite each other.

Tiles come from OpenStreetMap and need a connection; the rest of the app keeps
working offline.
