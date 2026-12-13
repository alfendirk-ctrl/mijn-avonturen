> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Delen (optional sync)

Two people can share one list. The design is **local-first**: `localStorage`
stays the working copy so the app is fully usable offline, and syncing merges
on top of it. Nothing here is required — with no key configured the app runs
purely locally and the share panel says so.

- **Access model**: a secret `ruimte_id` (uuid). It travels in an `x-ruimte`
  request header; Postgres RLS compares it against the row's `ruimte_id`, so
  knowing the uuid *is* the credential. There is no login. Anyone with the link
  can read and write the list — an accepted trade-off for a list of day trips,
  but do not put anything sensitive in it.
- **Merging** is last-write-wins per row on a `bijgewerkt` epoch-ms stamp.
  Every mutation in `App.jsx` goes through `stempel()` to set it. On a tie the
  remote row wins, which makes both sides converge.
- **Deletions** need tombstones, otherwise a delete on one device is undone by
  the other device pushing the row back. Local deletes are recorded in
  `av_verwijderd` (`{id: bijgewerkt}`) and pushed as rows with
  `verwijderd = true`.
- **Order matters**: `synchroniseer()` pulls, merges, *then* pushes the merged
  result. Pushing first would let a stale local row overwrite a newer remote one.
- The sync effect compares a JSON snapshot (`laatsteMomentopname`) before
  running, otherwise writing the merge result back into state would retrigger
  the effect forever.

`PUBLIEKE_SLEUTEL` in `sync.js` is the Supabase anon key. It is public by
design; it grants nothing without a `ruimte_id`. `syncBeschikbaar()` gates the
whole feature on it being set.

**`supabase/schema.sql` is the source of truth for the database side** — the two
tables, the `huidige_ruimte()` header reader, the RLS policies and the grants.
It is idempotent, so it can be pasted into the SQL editor of a fresh (or
restored) project. Keep it in step with any change made to the live database, so
that database stays reproducible rather than a thing that was configured once by
hand and can only be re-derived by guessing.

Supabase pauses a free project after about a week without traffic. Nothing
breaks when that happens — the app is local-first and keeps working entirely
offline; only syncing between the two devices stops until the project is resumed
from the dashboard. If the project is ever gone for good, `schema.sql` rebuilds
it and the local `localStorage` copies are still the real data.

`.github/workflows/wakker-houden.yml` tries to prevent the pause, every three
days. It reads the URL and the anon key out of `src/lib/sync.js` rather than
duplicating them.

**The first version of this did not work, and the evidence is worth keeping.**
It did an anonymous `select` with no `x-ruimte` header, so RLS returned an empty
list with status 200. The scheduled runs of 7, 10 and 13 August 2026 all
reported 200 — and the project was paused anyway, somewhere between 13 and 16
August. An empty read does not count as usage. Every run from 16 August on
failed with `curl: (6) Could not resolve host`, because a paused project loses
its DNS record.

So it now does a **write**: an upsert of one fixed row in a dedicated heartbeat
ruimte, which keeps exactly one row rather than growing a list. Whether that is
enough is unproven — if the project pauses again despite this, the honest
conclusion is that a free project cannot be kept awake from outside, and the
answer is to resume it from the dashboard when sharing is actually wanted.

Two details worth not re-learning: `curl` runs with `set +e` around it, because
under `bash -e` a DNS failure kills the step before the explanatory message and
all you see is "exit code 6"; and a successful upsert answers 201 or 204, not
only 200. Note GitHub also disables scheduled workflows after 60 days of repo
inactivity.
