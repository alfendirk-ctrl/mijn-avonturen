> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Rijafstand

`lib/rijden.js` and `useRijden.js` put "🚗 32 km · 28 min" on every card, in the
detail view and on the "Verras me" card.

**This is the only place in the app that asks anything of a service outside the
door**, which goes against two rules that hold everywhere else, so both are
bought consciously:

- *Derived, not stored.* A real road distance cannot be computed from what is
  already there. What it does do is treat the result as a **cache and not as
  data**: it hangs off coordinates rather than off an adventure, it is not part
  of the sync, and `av_routes` can be deleted without anything being lost.
- *Works offline.* Without a connection whatever was already computed stays,
  and for the rest nothing appears. Nothing breaks; there is just less to see.

Details that matter:

- **One request for the whole list.** OSRM's `table` service answers one origin
  against many destinations in a single call, so ~35 places are one request and
  not one per card. Distances hang off the **place**, so twenty outings in
  Rotterdam share one calculation.
- **Sorting, not filtering.** The list gets a toggle between "🚗 Dichtbij"
  (nearest first) and "A↓ Naam"; it only appears once some ride is actually
  known, and it defaults to distance the moment one is. A *filter* was the
  first instinct and the wrong one: a large minority have no known drive — 19
  of 79 resolve to no place at all (the ones still carrying only a verb for a
  name, like "Bowlen" and "Picknicken"), and of the 60 that do, OSRM cannot
  reach several by road (Thailand, the Pacific Crest Trail). A "max 45 min" filter
  would therefore silently empty the Reizen tab. Sorting puts the unknowns at the
  bottom instead — nothing is hidden.
  In distance order **distance beats favourite**: a star that jumps the queue
  makes "nearest first" mean something else. Done items used to sink to the
  bottom in both orders; that is gone — see "Done is a label, not a
  strikethrough". Hikes and reizen are grouped by distance class first,
  so the km order holds *within* a group and resets at each heading — measure
  it per group, or the check fails on a correct list.
- **The distance slider switches to kilometres** as soon as any ride is known
  (`KM_STAPPEN` / `binnenBereik` in `AfstandSlider.jsx`): 15, 30, 50, 75, 120,
  ∞. The coarse Nederland / buurlanden / Europa / overal scale stays for when
  there is no home address. The two positions are **kept separately**, so the
  slider does not land on "tot 15 km" when the rides come in while you were on
  "Nederland".
  On the highest stop everything joins in, including the 46 adventures with no
  known drive; move it down and they drop out, because "tot 50 km" cannot mean
  anything else. The slider therefore **starts at the highest stop**: you only
  lose something once you move it yourself. In kilometres the scale under the
  slider is labels and not buttons — six more 23px targets would double the one
  exception to the 44px rule, and the slider itself is the control.
- **The cache key contains the home coordinates**, so moving house invalidates
  everything by itself — there is no cleanup step that can be forgotten.
- A failed request is remembered in a ref for the session. Without that, a
  service that is down is retried on every render, forever.
- Destinations OSRM cannot reach by road (Thailand, the Pacific Crest Trail)
  come back null and are simply skipped.

**The home address is never in the repository.** This repo is public, so an
address in a source file is published permanently. It is a setting the user
types in the app, it lives in `av_thuis`, and it is **not synced** —
`synchroniseer()` only touches `av_db` and `av_cats`. It leaves the device once,
at the moment it is saved, to be geocoded; the settings panel says so in plain
words, because quietly sending someone's address somewhere is not an
implementation detail. A place the gazetteer already knows is resolved locally
and never leaves at all.

The settings panel is reached from the ⚙ in the header (see "Layout en
dichtheid"). The "Thuis" block in it is **one collapsible row** by design:
the panel has to open on the categories (see "Layout en dichtheid"), and an
address field with three lines of explanation above it pushed those below the
fold. You set your address once.
