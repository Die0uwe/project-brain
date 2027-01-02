# Datasheet: DieOuweUI, NodeHound en DieOuweDB met hun eigen API
> WoW Forever 1.60.x (interface 16001, 16002) · Stand: 2027-01-02 · DieOuweUI 2.45.0, NodeHound 0.18.1 (API 21), DieOuweDB 2027.01.02 (formaat 1)
> Kopie van `DATASHEET-ADDONS.md` in de repo foreverAddons. Daar wijzigen (een test vergelijkt hem met de code) en dan hierheen kopiëren.

Alles wat je nodig hebt om met onze drie addons te werken of er iets op te bouwen. De functies, velden en voorbeelden zijn
gecontroleerd door de echte bestanden buiten het spel te laden (VERIFIED, buiten het spel). Wat alleen in het spel te zien is, staat er als UNVERIFIED bij.

## 1. Overzicht

| | DieOuweUI | NodeHound | DieOuweDB |
|---|---|---|---|
| Wat | Complete interface | Leert plekken, quests, NPC's en rares; kaart en pijl | Gegevens die spelers deelden |
| Map in AddOns | `OuweUI` | `NodeHound` | `DieOuweDB` |
| CurseForge | `dieouweui` (1792573) | `nodehound` (1805088) | `dieouwedb` (1873513) |
| Globale naam | `OuweUI` | `NodeHound` (gebruik alleen `NodeHound.API`) | `DieOuweDB` |
| Opslag | `OuweUIDB` | `NodeHoundDB` | geen |
| Commando | `/ouwe`, `/ouweui` | `/nh`, `/nodehound`, `/way`, `/nhway`, `/waypoints` | geen |
| Nodig | NodeHound en DieOuweDB | niets; DieOuweDB is een aanvulling | niets |
| Licentie | code: alle rechten voorbehouden | code: alle rechten voorbehouden | gegevens: ODbL 1.0; code: alle rechten voorbehouden |

Questie, TomTom, Capping en Auctionator zijn nergens verplicht.

## 2. Hoe de gegevens lopen

1. NodeHound leert terwijl je speelt (`NodeHoundDB`).
2. **Alles delen** (`/nh share`) maakt een tekst; die plak je op www.dieouwe.nl/nodehound.
3. Na goedkeuring staat het op de webkaart en in de volgende DieOuweDB.
4. NodeHound leest DieOuweDB; DieOuweUI vraagt alles aan `NodeHound.API`.

Volgorde bij een vraag over een quest: zelf geleerd, het punt van het spel, mobs die het voorwerp lieten vallen, mobs op naam, DieOuweDB.
Gever en inleveraar: zelf geleerd, DieOuweDB, startlijst. De **startlijst** is de ingebouwde lijst van NodeHound. Die gaat nooit in DieOuweDB.

## 3. Gebruik voor spelers

| Toets of commando | Wat |
|---|---|
| F5 | Index: alle onderdelen als tegel |
| F6 of `/ouwe` | Instellingen |
| F7 of `/ouwe move` | Alles verplaatsen op het raster; muiswiel is grootte |
| `/ouwe status`, `/ouwe check`, `/ouwe errors`, `/ouwe db` | Versies, controle, fouten, stand van DieOuweDB |
| `/nh` | Instellingen van NodeHound |
| `/nh find <tekst>` | Zoeken waar iets te vinden is |
| `/nh quest <id>`, `/way 45.2 70.1 Naam` | Pijl naar een quest of plek |
| `/nh rare`, `/nh waypoints`, `/nh trainer` | Rares, lijsten met `/way`-punten, trainerzoeker |
| `/nh share`, `/nh import` | Alles delen, tekst inlezen |

## 4. Regels voor wie erop bouwt

- **Laadvolgorde:** zet `## OptionalDeps: NodeHound, DieOuweDB, OuweUI` in je TOC. Vraag gegevens pas vanaf `PLAYER_LOGIN`.
- **Eerst controleren of iets er is:** `NodeHound.API.caps.<naam>` of `API.version`. Roep nooit `NodeHound:Functie()` aan: dat is binnenwerk en kan elke versie veranderen.
- **Coördinaten lopen van 0 tot 1.** `SetWaypoint` controleert dat niet: 42 in plaats van 0.42 geeft stil een pijl naar nergens.
  Uitzondering: `TRAVEL` en `TransitSchedule` geven x en y in **procenten** (0 tot 100). Deel die eerst door 100.
- **Meerdere waarden:** schrijf `local m, x, y; if F then m, x, y = F() end`. Met `F and F()` blijft alleen de eerste waarde over.
- **Controleer altijd of x bestaat.** In NodeHound 0.18.1 geeft `QuestTarget` voor een open doel bij bron `dieouwedb`, en bij een bewaard punt van bron `game`, wel de kaart maar geen plek (bekende fout, zie deel 13).
- **Alleen lezen.** Wijzig nooit een tabel die je terugkrijgt: vaak is het de echte opslag of een gedeelde kopie.
- **Kaartnummer** is altijd het uiMapID van de client (bijvoorbeeld 1429 = Elwynn Forest).
- **Geen spelersnamen** in gedeelde teksten, berichten of exports.

## 5. NodeHound.API

Terug = wat je krijgt. `nil` of een lege tabel betekent: niet bekend. Namen komen in de taal waarin ze geleerd zijn.

### 5.1 Pijl en waypoints

| Functie | Terug |
|---|---|
| `SetWaypoint(kaart, x, y, titel, opties)` | handvat voor `RemoveWaypoint`, of nil |
| `RemoveWaypoint(handvat)`, `ClearWaypoints()` | niets; Clear haalt ook de punten van de speler weg |
| `Waypoints()` | lijst `{ m, x, y, t = titel, f = bron, p = voorrang }` |
| `ActiveWaypoint()` | titel, afstand in yards of nil, kaart, x, y |
| `UsesTomTom()` | true als de speler TomTom koos |
| `WayPoints(woord)` | opent of sluit het venster; woord: `"start"`, `"stop"`, `"next"`, `"new"` |

Opties van `SetWaypoint`: `from` (naam van je addon), `prio` (4 = keuze van de speler, 3 = quest of route, 2 = gewoon, 1 = verzamelen),
`queue` (achteraan), `replace` (vervangt je vorige punt met dezelfde from en prio), `quiet` (geen regel in de chat), `session` (weg na /reload),
`icon` (`"quest_obj"`, `"quest_turnin"`, `"quest_avail"`).

### 5.2 Quests

| Functie | Terug |
|---|---|
| `QuestTarget(qid, klaar, open)` | kaart, x, y, naam, bron. Bron: `learned`, `game`, `drops`, `mobs`, `dieouwedb`, `seed` |
| `GoQuest(qid)` | true als de pijl gezet is |
| `QuestGiver(qid)`, `QuestTurnIn(qid)` | `{ id, k = "npc"/"object", m, x, y, n }` |
| `QuestInfo(qid)` | uit de startlijst: `{ id, t = titel, l = level, rl = minimumlevel, g, r }` |
| `QuestObjectiveSpot(qid, open)` | kaart, x, y van het geleerde doelgebied |
| `QuestServerSpot(qid, klaar)` | kaart, x, y die het spel gaf (bewaard) |
| `QuestOpenObjectives(qid)` | `{ [doelnummer] = true }`, of nil als de quest niet in je log staat |
| `QuestSources(qid)` | geleerde doelen `{ [nr] = { txt, kind, need, cells, src } }` |
| `QuestRewards(qid)` | `{ i = vast, c = keuze, m = koper, x = xp }`; i en c: `{ id, aantal, naam }` |
| `QuestTipMobs(qid, nr)` | `{ [npcID] = keer }` volgens de tooltip van het spel |
| `QuestLowest(qid)` | laagste level waarop iemand hem kreeg |
| `QuestChain(qid)` | `{ pre, next, first, miss, refused }`, voor dit karakter (beta) |
| `QuestsIn(kaart)` | `{ qid, t, l, what = "giver"/"turnin"/"objective", x, y, n, done, active, faction, seed, db }` |
| `QuestFilter()`, `SetQuestFilter(sleutel, aan)` | `{ pins, done, same, low, green, pre }`; Set geeft false bij een onbekende sleutel |
| `QuestStats(kaart)`, `ServerStat()` | aantallen |

`open` is `{ [doelnummer] = true }`; laat je hem weg, dan kijkt `QuestTarget` zelf in je questlog.

### 5.3 NPC's, mobs en handel

| Functie | Terug |
|---|---|
| `NpcSearch(tekst, opties)` | rijen en het totale aantal. Opties: `filter` (`all`, `quest`, `vendor`, `trainer`, `service`, `mob`), `map`, `limit` (200) |
| `NpcInfo(id)` | `{ id, n, s = titel, fa, lv, best = plek, spots, quests, sells, drops, src }`; src: `you`, `db`, `seed` |
| `NpcLink(id, plek)` | zet een link in het chatvak; true of false |
| `NpcById(id)` | kort, uit de startlijst: `{ id, n, s, fa, f, spots }` |
| `Npcs(rol)` = `NpcsByRole(rol)` | `{ map, x, y, name, role, sub, skill }` |
| `NPC_ROLES` | lijst `{ key, label, icon }` |
| `Professions()`, `SkillOf(titel)` | beroepen met bekende trainers; skill-ID bij een titel |
| `TrainerAdvice()`, `GoTrainer(beroep)` | per beroep de volgende rang, `state` (`ready`, `level`, `skill`, `top`) en trainer; Go zet de pijl |
| `RoamsOn(kaart)`, `NpcLastSeen(id)` | looproutes; kaart, x, y, tijd |
| `ItemDropSources(id of naam)` | `{ id = npcID, n, c = keer }`, vaakst eerst |
| `MobSpots(npcID)`, `MobStats()` | `{ m, x, y, c }`; aantallen |
| `Sellers(itemID)` | `{ vendor, map, x, y, price = koper, limited, faction, seen }`, goedkoopste eerst |
| `ForSale(tekst, maximum, alleenRecepten)` | zelfde velden plus id en name |
| `Nodes(soort)` | `{ map, x, y, name, sub, faction }`; soort: `ore`, `herb`, `chest`, `fish`, `spirit`, `mail`, `npc` |
| `KindOfName(naam)` | `ore`, `herb`, `chest` of `fish` |

Rollen: prof, class, portal, weapon, inn, bank, flight, auction, stable, repair, battle, pvp, pet, riding, mount, guild, food, reagent, trade, general, ammo, vendor.
`MobSpots`, `ItemDropSources`, `Sellers`, `ForSale` en `Nodes` kennen alleen wat je zelf leerde of inlas, niet DieOuweDB.

### 5.4 Kaarten en reizen

| Functie | Terug |
|---|---|
| `Maps()` | kaartcatalogus `{ id, name, type, parent, kind }`; id kan een tekst zijn (`i:`, `c:`, `s:`) |
| `EntrancesIn(kaart)` | `{ name, kind = "cave"/"dungeon"/"raid"/"pvp", x, y, inside, all, seed }` |
| `EntranceFor(kaart of id, naam)` | `{ m, x, y, n }` |
| `ForgetEntrance(id)` | true als er iets weg is |
| `TRAVEL` | vaste havens `{ key, kind, map, x, y, where, to, faction }`, x en y in procenten |
| `TransitSchedule()` | per haven `{ zone, where, to, nextDep, arrive, dur, period }` en de servertijd; x en y in procenten |
| `TransitRoutes()` | `{ from, to, dur, n }` tussen havensleutels |
| `ServerTime()` | servertijd in seconden |
| `ImportGraveyards(lijst)` | aantal nieuwe |

### 5.5 Rares

| Functie | Terug |
|---|---|
| `OnRare(fn)` | fn krijgt `{ id, name, level, elite, map, x, y, kill, from, test, unit, drop }`. Geeft fn true terug, dan toont NodeHound geen eigen kaartje |
| `Rares()` | `{ id, rec, m, x, y, d = yards, here, seed }`; een rare uit de startlijst heeft `rec.npc` in plaats van `id` |
| `RareWay(id, kaart, x, y, naam)`, `RareMap(kaart)` | pijl; wereldkaart openen |
| `RareDrop(id, naam)` | buit als tekst |
| `RareToast()`, `RareRestyle()`, `SetRareWindow(fn)` | venstertje met de lijst; uiterlijk opnieuw; eigen venster |
| `RareSettings()` | **de echte instellingen**, geen kopie: alert, sound, mark, instances, tapped, flash, share, shareGuild, gap, mute, watch, ignore |
| `RareShowOnMap(aan)`, `RarePlatesOn()` | stand van de pins; staan naamplaatjes aan |
| `RareIgnore(id, naam, aan)`, `RareUnignoreAll()` | negeren; alles terug |
| `RareCommand(tekst)` | zelfde als `/nh rare <tekst>` |

### 5.6 Melden, stijl, delen

| Functie | Terug of werking |
|---|---|
| `OnRide(fn)` | fn(soort, van, naar, seconden) na elke gemeten boot, zeppelin of tram |
| `OnPlacesChanged(fn)` | fn() als er een ingang bij kwam |
| `SetStyle({ bg, border, accent, font })` | kleuren `{ r, g, b, a }`; nil = eigen stijl |
| `SetDresser(fn)` | fn(soort, frame); soort: `window`, `close`, `scroll`, `edit`, `check` |
| `SetMessages(toaster, bron)` | meldingen via een andere addon |
| `Shows(soort, minimap)` | tekent NodeHound deze laag nu? soort: `travel`, `spirit`, `npc` |
| `Stats(kaart)` | `{ ore, herb, chest, fish, spirit, npc, mail, gathered }` |
| `OpenOptions()`, `ShareAll()` | venster openen |
| `Export()`, `ExportQuests()`, `ExportMobs()`, `ExportDrops()`, `ExportFacts()`, `ExportServerPoints()` | deelbare tekst |
| `Import(tekst)` | nieuw, bekend, soort, per blok; of nil en de reden. Vult alleen aan |
| `DieOuweDBState()`, `DieOuweDB()` | `ok`, `off`, `format` of `missing`; versie en aantallen |
| `SeedVersion()` | versie van de startlijst |

`SetStyle`, `SetDresser`, `SetMessages` en `SetRareWindow` hebben plek voor één addon. DieOuweUI gebruikt ze al: niet overnemen.

### 5.7 Vlaggen in API.caps

`travel` `npcs` `transit` `docks` `rides` `waypoints` `trainers` `entrances` `maps` `seed` `quests` `questsIn` `questSources` `sellers` `forSale`
`exportQuests` `messages` `questObjectives` `questLoot` `serverPoints` `mobsAny` `shareMobs` `rares` `rareTarget` `rareToast` `wayLists`
`placesChanged` `roam` `questRewards` `dieouwedb` `dieouwedbState` `npcFacts` `npcInfo` `questChain`

Versies: 7 pijl, 8 kaarten, 12 questbuit, 13 punten van het spel, 14 trainers, 15 rares, 18 waypointlijsten, 19 NPC-info, 20 questfilter, 21 ShareAll.

## 6. DieOuweDB

Eén tabel, alleen lezen, zonder vensters of gebeurtenissen. Een regel wordt pas uitgepakt als je erom vraagt.

| Functie | Terug |
|---|---|
| `DieOuweDB:Quest(id)` | `{ id, l, t, g, r, o = doelen, rw = beloning, area = plekken, p = aantal melders }` |
| `DieOuweDB:Npc(id)` | `{ id, n, f = rol, fa = "A"/"H"/"N", spots }` |
| `DieOuweDB:Mob(id)` | `{ id, n, spots = { m, x, y, c } }`, vakjes van 2 % |
| `DieOuweDB:Item(id)` | `{ id, n, q = questitem, drops = { [npcID] = keer }, sells = { [npcID] = koper } }` |
| `DieOuweDB:Object(id)` | `{ id, n, spots }` |
| `DieOuweDB:Nodes(kaart, soort)` | `{ n, k, x, y, c, f }` |
| `DieOuweDB:Poi(soort, kaart)` | `{ t, n, m, e = ingangen, mi, iid }`; soort: `cave`, `dungeon`, `raid`, `scenario` |
| `DieOuweDB:QuestsOnMap(kaart)` | lijst quest-ID's |
| `DieOuweDB:MobsByName(naam)` | lijst npcID's |
| `DieOuweDB:Coverage(kaart)` | `{ quests, giver, turnin, area }` |
| `DieOuweDB:Summary()` | één regel tekst |

Velden: `format` (nu 1, controleer dit), `version`, `date`, `counts`. De ruwe tabellen `Q N M I O S P F L` staan beschreven bovenin `Core.lua`;
`F` (titel, factie, level van NPC's) en `L` (laagste level per quest) hebben nog geen eigen functie.

Stand 2027.01.02: 1232 quests, 1266 NPC's, 829 mobs, 1670 items, 56 objecten, 2430 plekken, 110 grotten en instances.

## 7. DieOuweUI

`OuweUI` is bedoeld voor eigen gebruik en kleine uitbreidingen. Er is geen versienummer voor deze functies: controleer of ze bestaan.

| Functie | Werking |
|---|---|
| `OuweUI:Print(...)` | melding in chat of kaartje, zoals de speler koos |
| `OuweUI:Popup(titel, tekst, { icon, hint, onClick, duration })` | kaartje op het scherm |
| `OuweUI:RegisterCommand(naam, uitleg, fn)` | nieuw `/ouwe <naam>`; fn(rest). Een bestaande naam wordt overschreven |
| `OuweUI:On(bericht, fn)` | luisteren, zie hieronder. Afmelden kan niet |
| `OuweUI:RegisterEvent(gebeurtenis, fn)`, `OuweUI:UnregisterEvent(...)` | veilig registreren; geeft false als Forever hem niet kent |
| `OuweUI:RunOutOfCombat(sleutel, fn)` | nu, of zodra het gevecht klaar is |
| `OuweUI:Debounce(sleutel, seconden, fn)` | pas uitvoeren als het even stil is |
| `OuweUI:SafeCall(naam, fn, ...)` | fouten naar `/ouwe errors` |
| `OuweUI:Window(naam, b, h, opties)`, `OuweUI:CreateMover(frame, sleutel, label, standaard)` | venster in de stijl; vak in F7 |
| `OuweUI:Color(naam)`, `OuweUI:ColorCode(naam)` | themakleur: `bg`, `border`, `accent`, `accentText`, `textMuted` |
| `OuweUI:AddonState(naam)`, `OuweUI:NodeHoundVersion()` | `loaded`, `disabled`, `missing`; API-nummer |

Berichten voor `On`: `THEME_CHANGED`, `PROFILE_CHANGED`, `LANGUAGE_CHANGED`, `SCALE_CHANGED`, `SCREEN_CHANGED`, `MOVER_MOVED` (sleutel), `MOVERS_TOGGLED` (aan),
`PANELS_READY`, `ALTS_UPDATED`, `LOOT_LOGGED`, `FISH_CAUGHT` (link, aantal), `FLIGHT_OPEN`, `FLIGHT_CLOSE`, `AFK_OPEN`, `AFK_CLOSE`, `ERROR_CAUGHT` (fout).

**Niet doen:** `OuweUI:NewModule` vanuit een andere addon. Modules krijgen hun opslag als DieOuweUI zelf laadt; een later toegevoegde module geeft bij het inloggen een fout.

Alle commando's: `/ouwe` gevolgd door move, status, modules, toggle, theme, lang, errors, debug, reset,
addons, afk, afkfit, ah, alts, am, assist, atlas, bank, bg, bgtimers, board, calcheck, calibrate, callbar, camp, char, check, config, conflicts, copy, credits, db, decor,
dungeonlog, dungeons, emotes, enemies, event, find, fish, flight, frameassist, framecheck, goldtips, grid, grouptest, gse, hidden, hitch, index, install, journal, layer,
layout, level, loot, macro, map, messages, meters, milestone, news, npc, ping, played, preview, profs, pvp, pvpmeet, qt, raidtest, rares, recruit, roster, route, salut,
screen, skillcheck, social, sparkle, splash, statcheck, statscan, ticker, today, todo, tools, tour, trades, trainer, travel, vendors, windows, wp, zonelevels.

## 8. Voorbeelden

Elk blok is echt uitgevoerd tegen de drie addons (buiten het spel).

Pijl naar het doel van een quest, met controle op de plek:
```lua
local api = NodeHound and NodeHound.API
if api and api.caps and api.caps.waypoints then
    local map, x, y, name, source = api.QuestTarget(7)
    if map and x and y then
        api.SetWaypoint(map, x, y, name or "Quest 7", { from = "MijnAddon", prio = 3, session = true })
    end
end
```

Herbergen op deze kaart, en wie water het goedkoopst verkoopt:
```lua
local api = NodeHound.API
local map = C_Map.GetBestMapForUnit("player")
for _, n in ipairs(api.NpcsByRole("inn")) do
    if n.map == map then print(n.name, n.x * 100, n.y * 100) end
end
local cheapest = api.Sellers(159)[1]
if cheapest then print(cheapest.vendor, cheapest.price) end
```

Zelf reageren op een rare (NodeHound houdt zijn eigen kaartje, want er komt geen true terug):
```lua
if NodeHound.API.caps.rares then
    NodeHound.API.OnRare(function(info)
        if not info.test then print(info.name, info.level, info.map) end
    end)
end
```

Volgende vertrekken, met procenten omgezet:
```lua
local list, now = NodeHound.API.TransitSchedule()
for _, d in ipairs(list) do
    if d.nextDep then print(d.where, d.to, d.nextDep - now) end
end
local dock = list[1]
NodeHound.API.SetWaypoint(dock.map, dock.x / 100, dock.y / 100, dock.where, { from = "MijnAddon" })
```

DieOuweDB rechtstreeks lezen, zonder NodeHound:
```lua
if DieOuweDB and DieOuweDB.format == 1 then
    local q = DieOuweDB:Quest(6)
    if q and q.g then print(q.t, q.l, q.g.n, q.g.m, q.g.x, q.g.y) end
    for _, id in ipairs(DieOuweDB:MobsByName("kobold vermin")) do
        print(DieOuweDB:Mob(id).n, #DieOuweDB:Mob(id).spots)
    end
end
```

Eigen commando en kaartje in DieOuweUI:
```lua
local O = OuweUI
if O and O.RegisterCommand then
    O:RegisterCommand("hallo", "mijn eigen commando", function(rest)
        O:Popup("Hallo", rest or "", { duration = 8 })
    end)
    O:On("THEME_CHANGED", function() print("nieuw thema") end)
end
```

## 9. Teksten en berichten

Elke deeltekst is `NAAM!controlegetal!inhoud`. Controlegetal: begin met 0; per byte `som = (som * 31 + byte) % 1000003`.

| Blok | Inhoud |
|---|---|
| `NH2` | plekken: kaart:naam,soort,x,y,keer[,rol];... |
| `NHQ2` | quests: qid^level^titel^gever^inleveraar^doelen^beloning |
| `NHV2` | verkooplijsten: kaart:naam,x,y,rol,id:prijs:naam |
| `NHI1` | grotten en instances |
| `NHR1` | looproutes van NPC's |
| `NHG1`, `NHM1`, `NHD1` | spelgebieden van quests, mobs in vakjes, buit |
| `NHN1`, `NHL1` | titel, factie en level van NPC's; laagste level per quest |
| `NHZ1` | alles samen, ingepakt (deflate en base64) |

x en y staan in deze teksten als 0 tot 10000. Inlezen: hooguit 1.000.000 bytes, 2.000 regels en 200.000 onderdelen per keer.

| Addonbericht (prefix) | Waarvoor |
|---|---|
| `NHRare` | rare delen: `R1^id^naam^kaart^x^y^level^elite`, x en y in duizendsten; standaard uit |
| `OuweQG` | questvoortgang in de groep (quest-ID's en getallen) |
| `OuweEvent` | guild-events en aanmeldingen |
| `DOUIROUTE`, `DOUIPROF`, `OuweMeet` | route delen, beroepen opvragen, PvP-meting |

Event in de gildechat: `[DOUI Event] Raid · Onyxia's Lair · 12-12-2026 20:00 · 40 · #1797102000 · tekst`. CoreBot (https://www.corebot.info) maakt er een Discord-event van.

## 10. Webadressen op dieouwe.nl

Alleen lezen, zonder sleutel. Vraag ze rustig op en bewaar het antwoord; er is geen belofte dat de vorm gelijk blijft.

| Adres | Terug |
|---|---|
| `/nodehound/?quest=33` | JSON met één quest; `{"id":0}` = onbekend |
| `/nodehound/?data` | JSON met alles van de kaart (groot; een dag bewaren) |
| `/nodehound/?export=1429` | NodeHound-tekst van één kaart |
| `/nodehound/?export=all&full=1` | alles, de bron voor DieOuweDB |
| `/nodehound/?export=all&lua=1` | alle plekken als `NodeHoundImport.lua`, voor in de addonmap |
| `/nodehound/quest/33`, `/nodehound/way/1429/42.0/66.0/Naam` | deelbare links; in het spel klikbaar met NodeHound |
| `/npc/?npc=240`, `/npc/?card=240` | NPC-pagina; kaartje als HTML |

Kaartgegevens vallen onder ODbL 1.0: noem "(c) NodeHound-spelers, dieouwe.nl/nodehound". Prijzen op `/veiling/` komen van Blizzard en vallen daar niet onder.
De koppeling tussen CoreBot en slayeralliance.com werkt met een koppelcode en is geen open API. Zie `blizzard-forever-web-api.md` in de project-brain voor de Blizzard-kant.

## 11. Opslag

| Tabel | Belangrijkste sleutels |
|---|---|
| `NodeHoundDB` | nodes, quests, mobs, drops, rares, roam, npcs, caves, instances, transit, way, wayLists, questPre, questNot, questSeen, questLv, cfg |
| `OuweUIDB` | version, global (hele account), profiles, profileKeys, chars, items, guilds, warband, ahHouses, pvp, errorLog, meta |

- Het spel schrijft deze bestanden pas bij uitloggen of `/reload`. Er staan spelersnamen in `OuweUIDB`: nooit delen.
- Bijna elk karakter heeft een eigen profiel. Een keuze voor alle karakters hoort in `global`.

## 12. Bouwen, testen en uitgeven

| Stap | Opdracht in `D:\Forever` |
|---|---|
| Alle tests | `sh tools/tests/run_all.sh` |
| Koppeling tussen de addons | `python -I tools/tests/coupling_test.py` |
| Deze datasheet | `sh tools/tests/datasheet_test.sh` |
| DieOuweDB bouwen | `python -I tools/build_dieouwedb.py <site-export> <eigen-share> --version JJJJ.MM.DD` |
| Releasemap | `tools/build_release.py`, `tools/build_nodehound_release.py`, `tools/build_dieouwedb_release.py` |

Nieuwe API-functie: nummer en regel in `NodeHound/Core.lua` ophogen, vlag in `caps`, en hier toevoegen. De datasheet-test geeft een fout zolang dat niet klopt.

## 13. Bekende fouten in deze versies

| Fout | Gevolg | Stand |
|---|---|---|
| Plek gaat verloren in `QuestTarget` (bron `dieouwedb`, `game`) | pijl valt terug of ontbreekt | reparatie klaar, niet ingebouwd |
| "Je bent hier" in de kaartkamer | speldje verschijnt niet | reparatie klaar, niet ingebouwd |
| Trades bij een lege of halve veilinglijst | veilingen verdwijnen uit beeld | reparatie klaar, niet ingebouwd |
