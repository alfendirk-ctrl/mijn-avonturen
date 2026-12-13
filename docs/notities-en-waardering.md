> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Notities

`lib/notities.js` reads the free-text `notities` field as a list of blocks —
paragraphs of at most three sentences, plus separate "let op" blocks — and
`components/Notitie.jsx` renders them. As everywhere else in this app the text
is **derived, never stored**: a note the user types benefits the same way, and
nothing has to be migrated when the reader improves.

What it keys off is structure that is already in the data: a sentence that
starts with two or more words in capitals ("LET OP DE KOSTEN NAAST DE ENTREE")
is the writer announcing the one thing you need to know before you get in the
car. That becomes its own block, with the shouted opener set in bold instead of
capitals. `kop + scheiding + tekst` reassembles the original sentence exactly —
nothing is dropped or reworded, only set differently.

Three rules worth keeping:

- **Two words minimum.** One word in capitals is emphasis the writer meant
  ("maar GRATIS met Museumkaart", "zitten NIET bij de entree in") and stays as
  it is. With one word, nearly every sentence got a heading.
- **`EDENYA` must not become `edenya`.** Usually that same name appears
  elsewhere in the note as "Edenya", and that spelling is adopted. The **most
  frequent** variant wins, lowercase on a tie — otherwise "PAS OP MET DE PRIJS"
  came out as "Pas op met De prijs", because the article also starts a sentence
  somewhere. `AFKORTINGEN` holds the handful that must stay capitalised; note
  `DE` is deliberately *not* in it.
  **A capital at the start of a sentence is not evidence.** Occurrences that
  begin a sentence are skipped when counting, because their capital is
  grammar. Without that, "HET SEIZOEN BEPAALT WAT ER OPEN IS" came out as
  "Het seizoen bepaalt wat Er open is": "Er" began a sentence further down and
  plain "er" never stood alone mid-sentence. Same failure as "De prijs", but
  the tie-break could not catch it — 1 against 0 is not a tie. The cost is a
  name that *only* ever starts a sentence elsewhere, which loses its capital;
  that is the right trade, because a name nearly always also appears
  mid-sentence, the compound rule below still catches "Speulder-", and the
  first word of a heading gets its capital back anyway.
  A **compound** falls back to its first part: `SPEULDERBOS` appears nowhere
  else in its note, but `Speulder-` does, and that is enough to know it is a
  name. Without that rule the heading read "in het speulderbos". The rule only
  fires when nothing else matched, and it only restores the leading capital.
  **That fallback must skip sentence starts too**, and at first it did not — so
  it quietly undid the rule above. The counting correctly ignored the
  sentence-initial "Volwassenen betaalden EUR 10", found nothing, and then the
  fallback picked up that very same word as evidence: "Voor Volwassenen moet
  je…". Same for "Voorbij" (on the strength of a sentence beginning with
  "Voor") and "niet geschikt Voor een kinderwagen". One exception, applied in
  both places, or the second cancels the first.
- Sentences after a warning start a fresh paragraph rather than being pulled
  into it. Sometimes the next sentence belongs to the warning ("Ga er dus niet
  heen zonder…"), sometimes it is a new subject — directly underneath reads
  correctly either way.

Run the reader over every seeded record **and over every enrichment round**,
and check each one comes back out unchanged, bar the capitals of a heading. Of
the 110 adventures 92 carry an actual note once the enrichments have run; the
empty ones are part of the check, because `leesNotitie("")` must give an empty
list and not a block of nothing. Worth listing the headings the run produces
and looking at them: a capital in the middle of one should be a proper name,
and twice now it was not. That is the test worth
re-running after any change here.

# Waardering

A done adventure can carry 1–5 stars (`components/Sterren.jsx`, one component
for both reading and setting — the difference is the `onKies` prop). Zero means
**no opinion yet**, not a bad one, so a row of empty grey stars is never shown
where nothing has been said.

- Tapping the star you already chose **clears** the rating. Without that a
  mistap is permanent: you can move to another number but never back to
  "nothing said".
- The stars sit in the read-only view and save on the tap, no Edit first. After
  a day out you want one tap, not a form.
- **A rating of 3 or more brings a done adventure back into "Wat doen we?"**
  (`TERUG_VANAF` in `NuView.jsx`). That is the point of rating at all: a place
  that was good is a tip from yourself. Without a rating it stays out, because
  we do not know whether it was worth it.

That last rule is why **the detail window holds an id and not a copy of the
record**. It used to hold the object it was opened with, so rating from inside
the window saved the number but left the stars empty — and the same went for
any other change from outside. `App.jsx` looks the live item up by id on every
render.
