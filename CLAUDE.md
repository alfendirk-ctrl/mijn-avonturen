# CLAUDE.md

Richtlijnen voor Claude Code in deze repository. Dit bestand bevat alleen de kern. De uitgebreide achtergrond, met de bugs die al eens zijn opgelost en hoe dat gemeten is, staat in `docs/`. **Lees het bijbehorende docs-bestand voordat je aan een onderdeel werkt.**

## Wat dit is

"Mijn Avonturen": een Nederlandstalige database van uitjes, hikes en reizen. Het is een **client-side React + Vite SPA**, statisch gehost op **GitHub Pages** onder `/mijn-avonturen/`. Er is geen backend. Alle data staat in `localStorage`, met optionele sync via Supabase.

**Deze repo is publiek.** Zet nooit persoonsgegevens in code of docs: geen thuisadres, geen namen en geen e-mailadressen.

## Commando's

```bash
npm install
npm run build      # bouwt naar de repo-root: assets/main.js, assets/main.css
```

- Er is **geen `npm run dev`**. `index.html` in de root is met de hand geschreven en verwijst naar de gebouwde assets. Na elke wijziging moet je dus opnieuw bouwen.
- Er is geen linter en er zijn geen tests. Controleren doe je met wegwerpscripts in een headless browser, zie hieronder.

## Deployment (kort)

- Pages serveert de **repo-root** van `main`. Daarom wordt de build gecommit: `index.html`, `assets/`, `manifest.json` en `.nojekyll`.
- `vite.config.js` gebruikt vaste bestandsnamen (`assets/main.js`), `outDir: "."` en `emptyOutDir: false`.
- Alle asset-paden beginnen met `/mijn-avonturen/`. Laat `index.html` nooit naar `/src/main.jsx` wijzen, want dan krijg je een leeg scherm.
- `.github/workflows/deploy.yml` bouwt en commit de assets bij een push op source.
- `public/sw.js` werkt network-first met `cache: "no-cache"`. Verhoog `VERSIE` om oude caches op te ruimen.

Details: `docs/deployment-en-offline.md`

## Architectuur in één oogopslag

| Bestand | Rol |
|---|---|
| `src/App.jsx` | State, CRUD, tabbalk, alle overlays. Lees dit eerst. |
| `src/views/NuView.jsx` | "Wat doen we?": wat nu past, plus "Verras me" |
| `src/views/LijstView.jsx` | Eén lijstweergave voor alle drie de soorten |
| `src/views/KaartView.jsx` | Kaart (Leaflet, lazy geladen) |
| `src/lib/afleiden.js` | Leidt maanden, afstand, regio en soort af uit vrije tekst |
| `src/lib/migratie.js` | Eenmalige migraties, bundels, verrijkingen en correcties |
| `src/lib/sync.js` | Optioneel delen via Supabase |
| `src/data/seed.js` | Startdata, vaste lijsten en `sanitize*`/`schoon*`-functies |
| `src/styles.css` | Alle styling in platte CSS met tokens in `:root` |

Details: `docs/architectuur.md`

## Regels die je niet mag breken

1. **Hernoem nooit de opslagsleutels** `av_db` en `av_cats`, anders verliezen gebruikers hun data. `av_thuis` en `av_routes` mag je wissen zonder dat er iets verloren gaat.
2. **Afgeleid, niet opgeslagen.** Maanden, afstand, regio, coördinaten en de opmaak van notities worden berekend uit de vrije tekst (`periode`, `locatie`, `notities`). De vrije tekst is de bron van waarheid, dus er hoeft niets gemigreerd te worden als een parser beter wordt.
3. **Eén `categorie`, meerdere `tags`.** De categorie bepaalt de `soort` (`uitje` | `hike` | `reis`) en daarmee het tabblad. Categorieën benoemen een *soort ding*, nooit een doelgroep of sfeer. Koppel de soort nooit aan een categorienaam: de opgeslagen `soort` wint.
4. **Eén normaliseerfunctie per veld.** `schoonTags()` en `schoonWaardering()` worden gebruikt in de sanitizer, bij het opslaan en in beide richtingen van de sync. `tags` en `waardering` lopen in `sync.js` buiten `ITEM_VELDEN` om.
5. **Elke mutatie loopt via `stempel()`**, anders werkt de last-write-wins-sync niet.
6. **Migraties draaien één keer, met een eigen markering.** Hergebruik nooit de markering van een vorige ronde. Een verrijking overschrijft nooit een ingevuld veld. `trekIn()` en `corrigeer()` checken eerst of naam en huidige waarde nog kloppen.
7. **Het thuisadres staat nooit in de repo.** Het staat alleen in `av_thuis` op het toestel en wordt niet gesynchroniseerd. Leid het nooit af uit waar de avonturen liggen: vraag het.
8. **Het detailvenster houdt een id vast, geen kopie van het record.** `App.jsx` zoekt het live item bij elke render op, anders zie je wijzigingen van buitenaf (zoals sterren) niet.
9. **Foto's staan in IndexedDB en worden niet gesynchroniseerd.** Dat is een bewuste keuze van de eigenaar.

## Design-regels (kort)

- Elke kleur, fontgrootte en radius is een token in `:root`. Zie `DESIGN.md`, en `impeccable detect` controleert dit. De uitzondering is de categoriekleuren: dat is content die de gebruiker kiest.
- Typ het accent nooit over als hex, want `--accent` verandert met het seizoen. Gebruik `color-mix()` met de token.
- Tap targets zijn minimaal 44px. Waar iets klein moet blijven, gebruik je `::after`, maar **meet** of dat niet wordt afgeknipt of in de regel eronder valt.
- Eén rij bedieningselementen boven een lijst: zoeken, categoriechips en de knop **Filters** met een badge.
- Gedaan is een label, geen doorhaling. Bevestigingsdialogen staan altijd bovenop (`.ov.ov-boven`).
- Elke overlay is een echte dialog (`useDialoog`, focus trap, `aria-modal`).

Details: `docs/layout.md`, `docs/toegankelijkheid.md`

## Controleren: meten, niet aannemen

Werkwijze voor een check:
1. Draai `npm install && npm run build`. De container wordt geleegd, dus `vite: not found` betekent dat `node_modules` weg is.
2. Serveer de repo-root onder `/mijn-avonturen/`, niet onder `/`.
3. Gebruik `playwright-core`, geïnstalleerd in de **scratchpad** en niet als projectdependency.
4. Start Chromium via een glob op `/opt/pw-browsers/chromium-*/chrome-linux*/chrome`, met `--no-sandbox --no-proxy-server`.
5. Verzamel `pageerror`. Stub OSRM en Nominatim met `context.route()`, met **willekeurige** afstanden.

Valkuilen zoals bestaande data klaarzetten, de klok vastzetten en `MAX_SUGGESTIES` staan in `docs/testen.md`. Zeg er bij het rapporteren eerlijk bij wat een stub wel en niet bewijst.

## Waar staat wat

| Onderwerp | Bestand |
|---|---|
| Testen in een headless browser | `docs/testen.md` |
| Architectuur, datamodel, categorie vs tags | `docs/architectuur.md` |
| Deployment en PWA/offline | `docs/deployment-en-offline.md` |
| Foto's en tekstherkenning van screenshots | `docs/fotos-en-tekstherkenning.md` |
| Kaart en gazetteer | `docs/kaart.md` |
| Layout, dichtheid en design tokens | `docs/layout.md` |
| Nieuwe vondsten, bundels, verrijkingen, correcties en schrijfregels voor notities | `docs/vondsten-en-migraties.md` |
| Notities lezen en sterren/waardering | `docs/notities-en-waardering.md` |
| Rijafstand (OSRM) | `docs/rijafstand.md` |
| Toegankelijkheid en eerste gebruik | `docs/toegankelijkheid.md` |
| Delen/sync via Supabase en de keepalive-workflow | `docs/delen-sync.md` |
| Design-systeem | `DESIGN.md` |
| Productvisie | `PRODUCT.md` |

Voeg je nieuwe "lessen" toe, zet ze dan in het juiste docs-bestand. In dit bestand komen alleen regels die bij élke wijziging gelden.
