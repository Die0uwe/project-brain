# Blizzard web-API voor WoW Forever: veilinghuis, prijsverloop en beroepen
> Regio EU · Laatste update: 2027-01-02 · Labels: VERIFIED (zelf gezien op dieouwe.nl), PROBABLE (bron uit de community), UNVERIFIED (nog testen)

Dit is de bouwtekening van `/veiling/` op dieouwe.nl, ook in gebruik op [slayeralliance.com](../../projects/slayeralliance-com.md). Forever staat niet in de officiële documentatie van Blizzard; wat hier VERIFIED heet, draait op de site.

## Toegang

- Eigen client aanmaken: zie `docs/tokens-and-keys/blizzard-oauth.md`. Voor een nieuwe site een **nieuwe client** maken, nooit de sleutel van een andere site overnemen.
- Token: `POST https://oauth.battle.net/token` met `grant_type=client_credentials`, ongeveer 24 uur geldig. Bij een 401 één keer opnieuw ophalen.
- Gegevens: `https://eu.api.blizzard.com<pad>?namespace=<naam>&locale=en_US` met `Authorization: Bearer`.
- De sleutel staat alleen op de server, in een afgeschermd bestand buiten git en buiten elk updatepakket. Hij wordt alleen in `/admin/` ingevuld en nergens getoond.

## Adressen

| Wat | Pad | Namespace | Label |
|---|---|---|---|
| Veilingen van een huis | `/data/wow/ruleset/{rs}/auctions/{huis}` | `dynamic-forever-eu` | VERIFIED |
| Handelswaar van een huis | idem + `/commodities` | `dynamic-forever-eu` | VERIFIED |
| Item: naam, soort, kwaliteit | `/data/wow/item/{id}` | `static-forever-eu`, dan `static-classic1x-eu`, dan `static-eu` | VERIFIED |
| Servers | `/data/wow/ruleset/index` | `dynamic-forever-eu` | PROBABLE |
| Plaatje van een item | `/data/wow/media/item/{id}` | `static-forever-eu` | VERIFIED |
| Beroepen | `/data/wow/profession/index` | `static-forever-eu` | VERIFIED |
| Guild, leden | `/data/wow/guild/{naam}`, `/roster` | `profile-forever-eu` | VERIFIED |
| Guild: prestaties en activiteit | `/achievements`, `/activity` | `profile-forever-eu` | VERIFIED, maar leeg |
| Character | `/profile/wow/character/{voornaam}-{achternaam}` + `/equipment`, `/professions`, `/character-media`, prestaties, reputatie, quests, PvP | `profile-forever-eu` | VERIFIED |
| Eigen characters na inloggen | `/profile/user/wow` | `profile-forever-eu` | VERIFIED |

- Forever heeft geen realms in het adres. Items vanaf 200000 zijn van Forever zelf: vraag die nooit in een andere namespace, daar is het een ander item.
- Characters verschijnen vanaf level 10 (gezien op slayeralliance.com, 2026-12-31). Forever geeft geen achievementpunten en geen itemlevel.
- Volgens de community bestaan niet (404): realm-index, WoW-token, PvP-seizoenen en ranglijsten.

## Huisnummers

| Server | ruleset | Alliance | Horde | Neutraal |
|---|---|---|---|---|
| Normal | 2 | 111 | 114 | 117 |
| PvP | 1 | 110 | 113 | 116 |
| Roleplay | 3 | 119 | 120 | 121 |
| Roleplay PvP | 15 | 123 | 124 | 125 |

Normal is VERIFIED met een eigen scan in het spel; de rest PROBABLE.

## Voorwaarden van Blizzard

- Gegevens hooguit 30 dagen bewaren. Blizzard duidelijk als bron noemen, zonder te doen alsof Blizzard de site steunt.
- Niet verkopen, niet achter een betaalmuur, geen reclame ermee. Geen merknaam van Blizzard in de sitenaam of het adres.
- Hooguit 36.000 opvragen per uur. Voor spelergegevens is een privacyverklaring nodig, en verwijderen op verzoek.

## Zo werkt het ophalen

- Eén huis per aanroep (`?update=1`), met een slot zodat er nooit twee tegelijk lopen. Een antwoord is ongeveer 9 MB: lees het veiling voor veiling, nooit in één keer uitpakken.
- `If-Modified-Since` meesturen: Blizzard ververst ongeveer elk uur, een 304 kost niets. Na een fout 10 minuten wachten. Een leeg of afgebroken antwoord overschrijft nooit goede prijzen.
- De pagina vraagt zelf om verversen als iemand hem opent; een cronjob elke 5 minuten houdt het prijsverloop zonder gaten.
- Per item bewaren: laagste prijs per stuk, aantal, en of er verschillende soorten zijn ("of the Eagle"). Verschillende soorten zijn niet te vergelijken.

## Rekenregels

| Regel | Waarde |
|---|---|
| Kosten eigen huis / neutraal | 5% / 15% |
| Gewone prijs | midden van de laagste prijzen in de factiehuizen (minstens 3) |
| Grapprijs | meer dan 3x de gewone prijs telt niet; gewone prijs onbekend: meer dan 10x de inkoop |
| Genoeg aanbod | minstens 3 te koop waar je verkoopt |
| Winst tonen | minstens 10% en 50 koper |
| Normale prijs per huis | midden van de vorige dagen, vanaf 3 hele dagen, hooguit 29 dagen |
| Koopje | minstens 25% onder de normale prijs |

## Winst per beroep

- Recepten en reagentia komen uit de tabellen van de spelclient (SkillLineAbility, SpellReagents, SpellEffect), niet uit de API.
- Per reagens telt het goedkoopste: eigen veilinghuis, handelaar of zelf maken met hetzelfde beroep.
- Handelaarsprijzen komen uit DieOuweDB (gedeeld door spelers, ODbL: bron noemen). Kruiden, erts en onderdelen niet meerekenen: daar heeft een handelaar er maar een paar van.
- Transmuteren, Mooncloth en Cured Rugged Hide hebben een wachttijd en tellen niet als "zelf maken".

## Code en gegevens

Werkmap `D:\dieouweweb\site` (geen git; elke versie staat als zip in `D:\dieouweweb`).

| Bestand | Doet |
|---|---|
| `inc/veiling.php` | alles van de API: token, ophalen, opslag, prijsverloop, rekenen, `ah_craft` (beroepen), `ah_probe` (proefknop) |
| `veiling/index.php`, `veiling/beroepen/index.php` | de twee pagina's |
| `veiling/basis.php`, `kop.php`, `voet.php`, `teksten.php` | gedeeld begin, boven- en onderkant, vijf talen |
| `veiling/veiling.js`, `veiling.css` | bladeren zonder herladen, telefoon; alles werkt ook zonder JavaScript |
| `veiling/items.json`, `recepten.json` | itemlijst en recepten, gemaakt met `tools/build_ah_items.py` en `tools/build_ah_recipes.py` in de addon-map |
| `tests/veiling_test.php`, `veiling_fake.php` | tests tegen een nagebouwde Blizzard-server |

`inc/veiling.php` leunt alleen op `inc/core.php` (map voor gegevens, afscherming, versienummer) en voor de database op drie functies uit `inc/nodehound.php` (`nh_store`, `nh_pdo`, `nh_is_mysql`). Tabellen: `nh_ah` (laatste prijzen) en `nh_ah_dag` (prijs per dag).

## Bronnen

Blizzard Developer Portal: https://community.developer.battle.net/ (officieel; geen hoofdstuk over Forever, gezien 2027-01-01); Blizzard API Terms of Use (gelezen 2026-12-31); Blizzard-forum en community-pagina's over de Forever-namespaces; eigen metingen op dieouwe.nl.
