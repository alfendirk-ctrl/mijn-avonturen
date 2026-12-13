> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Layout en dichtheid

The list view puts **one row of controls** above the results: search, category
chips, and a single **Filters** button. Status, tags and the distance slider
live in the panel behind it, with a badge counting what is active — without
that badge a filtered list looks like missing data.

That is a correction, not a preference. All three used to sit expanded above
the list, which on a 360px phone meant roughly **600px of controls before the
first adventure**, and the tag bar grew with every tag the user invented.

Related rules, each paid for once:

- **"Verras me" draws per category.** The dice used to sit next to two
  buttons, "Uitjes" and "Alles", deciding whether hikes and reizen joined in —
  which on a screen asking "what shall we do *now*?" could hand you the
  Pacific Crest Trail. Those are gone: hikes and reizen never join, and the
  space went to a row of category chips (the same `.cats-row` chips as the
  list, so a category looks the same everywhere). Only categories that would
  actually yield something are offered, with their counts.
- **Done is a label, not a strikethrough.** A finished adventure used to be
  dimmed, struck through and sunk to the bottom of the list. That reads as
  "handled, out of the way", but a place you have been is a place you can go
  back to. It now keeps its position and normal weight and carries a
  `✓ gedaan` label with its stars. The "Nog te doen" filter is there for when
  you do want them out of sight.
- **"Verras me" has a tag row, capped at six buttons** plus whatever is
  selected. This is the home screen: every extra row of controls pushes the
  first adventure further down, and the tag bar grows with every tag the user
  invents. The counts come from what actually fits right now, so a tag that
  would yield nothing is not offered. Its empty state is a third cause next to
  "nothing yet" and "range too narrow".
- **The tab bar scrolls itself** (`overflow-x:auto`). With five tabs it is
  428px wide at 360px, and without its own scroll container the *whole
  document* shifted sideways when a tab scrolled into view — the header slid
  off the left edge. Check `document.scrollWidth - clientWidth` on every tab,
  not just the first, after any change to the tab bar.
- **Cards show a maximum of two tags** (three on the roomier `WishCard`), the
  rest as `+n`, and the `type` field is not on the card at all. Everything
  used to render as identically-weighted pills — type, every tag, the period —
  so the eye had nothing to hold on to. Only the **period** carries accent
  colour, because it is the one field that answers "can we do this now?".
- **Tap targets are at least 44px.** Where something must stay visually small
  (the tick on a card is 32px, and larger would dominate the card), the hit
  area is stretched with a transparent `::after` instead. Two conditions make
  that shim silently useless, so **measure it, don't assume it**: an ancestor
  that clips (`.cats-row` has `overflow-x:auto`, and CSS then computes the
  other axis to `auto` too, so it clipped the chips' shim top and bottom —
  fixed with 3px of vertical padding on the row), and a container that
  **wraps**, where a 44px shim on a 28px button reaches 8px into the line below
  and swallows taps there. The tag bar wraps, so those buttons get real height
  instead. Test by hit-testing `document.elementFromPoint` at the centre ±20px
  and checking it returns the button itself — and skip elements whose test
  point falls outside the viewport or outside a horizontally scrolled row,
  because `elementFromPoint` returns `null` there and every off-screen card
  looks like a failure.
- **A confirmation always sits on top.** `.ov.ov-boven` is z-index 400 against
  the settings panel's 300. Without it "Verwijder categorie?" opened *behind*
  the panel: dimmed but visible through the overlay, and completely untappable,
  because every tap landed on the panel underneath.
- **The settings panel does not scroll as a whole.** Header and footer are
  fixed flex items and only `.p-body` scrolls. It used to scroll as one piece
  with a `position:sticky` footer — and a sticky element keeps its place in
  flow *and* covers whatever is at the bottom of the viewport, so any category
  row scrolled to there became unclickable. Padding underneath does not fix
  this; it only helps the last row.
- **The settings panel is opened from the header**, next to the share button,
  not from a list's filter bar. It sat there while it only held categories,
  which was fair — but once it also held the home address, it was reachable
  from three of the five tabs and from "Nu" and "Kaart" you simply could not
  get at it. One entry point, present everywhere.
- **The panel opens on the existing categories**, not on the new-category form.
  Forty emoji and a colour picker above the fold buried the thing you actually
  came for, and pushed the list behind that sticky footer.
- On phones the header stats and the season watermark are hidden: the counts
  already sit in the tab bar, and the watermark was clipped at the right edge
  in a way that read as a rendering fault rather than decoration. The tab
  counts are hidden below 520px as well — accepted, because each tab already
  states its own count (the filter bar in a list, `.teller` on "Wat doen we?",
  the line above the map); what is lost on a phone is only comparing tabs at a
  glance.
- **Every colour, font-size and radius is a token in `:root`** (`--kop`,
  `--muted`, `--t-14`, `--r-12`, `--gevaar-28`, …). The stylesheet used to carry
  33 literal hex values — eight greys where this file promises three — twenty
  distinct font sizes including half-steps like 12.5 and 13.5 that existed only
  because one element wanted them, and sixteen radii including `99px` and
  `100px` side by side for the same pill. Each literal was defensible alone;
  together they were no longer a system. `DESIGN.md` documents the resulting
  scale and `impeccable detect` checks the code against it.
  **The category palette is the deliberate exception**: `COLOR_PALETTE` and each
  category's `kleur`/`gradient` in `data/seed.js` are *content* the user picks,
  not chrome, so they stay outside the token set and the detector still reports
  them. Read a category colour from the record; never hard-code one.
- **Do not put `border-radius` in the `:focus-visible` rule.** It is a universal
  selector, so it overrode the shape of every focused element — a chip visibly
  morphed from a pill to a rounded rectangle when you tabbed to it, and
  `transition:all` animated the morph. The outline follows the element's own
  radius already.
- **Never retype the accent as a hex code.** `--accent` shifts with the season
  (autumn is `#EA7C3C`), so a copied `#6366F1` stays winter-indigo while
  everything around it turns orange. Two places had done exactly that. Mix
  against the token instead: `color-mix(in srgb, var(--accent) 45%, #FFFFFF)`.
  Note Chromium reports such a value from `getComputedStyle` as
  `color(srgb 0.96 0.77 0.66)` — channels 0–1, not 0–255 — so a contrast
  checker that assumes `rgb()` will read every mixed colour as near-black.
