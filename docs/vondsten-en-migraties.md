> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Vondsten, bundels en verrijkingen


`lib/migratie.js` kent twee manieren om nieuwe vondsten op een bestaande
telefoon te krijgen, allebei eenmalig en allebei met een eigen markering:

- **`BUNDELS`** voegt avonturen toe die er nog niet zijn, herkend op id. Een
  nieuwe vondstenronde is één regel in die lijst. Hergebruik nooit de markering
  van een eerdere bundel: dan komt de nieuwe nooit aan op een telefoon die de
  vorige al verwerkte.
- **`VERRIJKINGEN` + `verrijkAvonturen()`** vult lege velden aan op een
  avontuur dat er *al* staat. Net als `BUNDELS` is dit een lijst van rondes,
  elk met een eigen markering, dus een nieuwe ronde is één regel erbij — en
  **hergebruik ook hier nooit de markering van een vorige ronde**, want die is
  op een bestaande telefoon al gezet. Nodig omdat de seed alleen gelezen wordt als
  `av_db` leeg is, terwijl sommige oude regels niets dan een naam bevatten —
  "Adventure Valley" stond er met locatie `"Europa"`, geen link en geen
  notities, en kreeg daarom ook geen speld op de kaart.

**Een verrijking overschrijft nooit iets dat is ingevuld.** Dezelfde regel als
bij de tekstherkenning: de aanvulling raadt, de gebruiker weet. De enige
uitzondering is `locatie`, waar een waarde die de kaart zelf te vaag vindt
(`TE_VAAG` in `lib/kaart.js`) als leeg telt — aan "Europa" heeft niemand iets.
Er is een browsertest voor alle vier de gevallen: kale regel, volledig zelf
ingevuld (niets mag wijzigen), deels ingevuld, en of hij echt maar één keer
draait.

- **`INGETROKKEN` + `trekIn()`** haalt een avontuur weg dat achteraf is
  ingetrokken. Dit is de **enige plek waar code data van de gebruiker
  weggooit**, dus er zitten twee sloten op: de naam moet nog kloppen (heb je het
  item hernoemd, of dat id inmiddels aan iets anders gegeven, dan blijft het
  staan), en het draait één keer met een eigen markering. Het zet ook een
  **grafsteen** in `av_verwijderd`, anders komt het item bij de eerstvolgende
  synchronisatie gewoon terug van het andere toestel. Vier browsertests:
  verse installatie, telefoon die het had, hernoemd, en hetzelfde id met een
  ander avontuur.

- **`CORRECTIES` + `corrigeer()`** zet velden recht die aantoonbaar FOUT
  stonden. Dit is het spiegelbeeld van een verrijking, en het bestaat omdat
  die twee elkaar uitsluiten: een verrijking raakt nooit een ingevuld veld
  aan, juist zodat jouw invoer veilig is, maar daardoor kan een fout die
  vanaf het begin in de standaardlijst zat ook nooit meer weg op een telefoon
  die hem al heeft. Rulantica stond op "zomer" terwijl het overdekt en het
  hele jaar open is; dat was met een aanvulling niet te repareren.
  Omdat dit wél overschrijft, zitten er dezelfde twee sloten op als bij
  `trekIn()`: **de naam moet nog kloppen én de huidige waarde moet nog exact
  de foute waarde zijn.** Heb jij het veld zelf aangeraakt, naar wat dan ook,
  dan blijft het van jou. Zo kan een correctie nooit een keuze terugdraaien,
  alleen een fout. Let op twee dingen: `corrigeer()` **filtert** en zoekt niet,
  want een avontuur kan meer dan één fout veld hebben en met `find` landt
  alleen de eerste; en de seed wordt in dezelfde wijziging meegecorrigeerd,
  zodat een verse installatie en een bestaande telefoon gelijk blijven.
  Dat laatste geldt ook voor een notitie die naar een gecorrigeerd veld
  verwijst: die tekst staat in twee versies, waarbij de oude wordt **afgeleid**
  van de nieuwe met één `replace`, zodat twee kopieën van duizend tekens niet
  uiteen kunnen lopen. Er is een controle die nagaat dat die twee echt
  verschillen — vindt de vervanging niets, dan zijn ze gelijk en herkent de
  correctie de oude tekst nooit meer.

**Een notitie draagt wat lang meegaat, geen momentopname.** Een prijs is over
een jaar fout maar ziet er in een notitie nog even gezaghebbend uit, en niemand
gaat hem nalopen. Daarom gaat de officiele link er altijd in — dat is wat de
notitie naslaanbaar maakt — plus het seizoensgat en de valkuil, en een prijs
alleen als je hem bij de bron zelf zag, met het jaartal erbij ("de entree was in
2026 EUR 18"). Spreken bronnen elkaar tegen, schrijf dat gewoon op: dat is
nuttiger dan een getal dat zeker lijkt. En gok nooit een link — een officiele
pagina die 404 geeft is erger dan geen link. Bij de derde ronde bleek ook hoe
snel feiten verlopen: de vier Jumpsquare-vestigingen in die regel heten
inmiddels deels anders of bestaan niet meer, en dat is precies het soort ding
dat in de notitie hoort en niet in je hoofd.

**Bij een jaarlijkse editie staat het patroon voorop en de datum erachter.**
Een kerstmarkt, een festival of een winterprogramma komt elk jaar terug, maar
op een datum die schuift - Kasteel Middachten was 11 t/m 15 december in 2024,
10 t/m 14 in 2025 en 9 t/m 13 in 2026. De datum van dit jaar is dus het minst
duurzame dat in de notitie kan staan. Schrijf daarom eerst dát het terugkomt en
ongeveer wanneer ("steeds in de tweede week van december"), en pas daarna de
datum van dit seizoen met het jaartal erbij, zodat je ziet wanneer hij
verouderd is. Zet er ook bij of die datum van de organisatie zelf komt of van
een uitjessite; bij dit soort kleine evenementen is dat vaak het laatste.

**Meet een afstand nooit vanaf een aangenomen thuisbasis.** Bij de ronde van
november 2026 rekende ik de afstanden vanaf Eindhoven, omdat Strandbad Nuenen,
De Splinter en GLOW daar liggen, en concludeerde dat de lijst scheef verdeeld
was: maar vier uitjes binnen 25 km. Vanaf het echte thuisadres klopt
de spreiding juist prima (5 binnen 25 km, 10 tussen 25 en 50). Die conclusie
was dus niet een beetje mis maar precies verkeerd om. Het thuisadres staat
alleen in `av_thuis` op het toestel zelf en hoort daar ook te blijven — dus
**vraag het als je het nodig hebt**, leid het niet af uit waar de avonturen
liggen. Wat wél klopte was de analyse per categorie: één museum tegenover
achttien keer de tag `binnen`.

**Controleer bij een nieuwe vondst eerst of hij er al staat.** "Adventure
Valley" zou anders als tweede regel naast zichzelf zijn geëindigd, en
"Netl Camping Kallumaan" stond er al sinds het begin — met niets dan een naam,
een plaats en "Kamperen". Een vondst die al in de lijst staat is meestal geen
bundel maar een **verrijking**: de regel is er, alleen nog leeg. En kijk of
de plaats in de gazetteer van `lib/kaart.js` zit, anders belandt het avontuur
onder de kaart in plaats van erop.

**En controleer de plaatsnaam zelf, ook als die in de vraag staat.** "Space
expo in Katwijk aan zee" staat op Keplerlaan 3 in **Noordwijk**, net over de
gemeentegrens; alleen de bushalte heet Katwijk. Overgenomen zoals gevraagd had
dat twee dingen gekost: een speld een eind van de werkelijke plek, en een
notitie die de eigenaar op de verkeerde plaatsnaam laat zoeken. Zet in zo'n
geval de juiste plaats in `locatie` en de verwarring zelf in de notitie — dat
is precies het soort ding dat lang meegaat, anders dan een prijs.
