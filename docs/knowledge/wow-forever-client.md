# WoW Forever-client: wat werkt, wat niet
> WoW Forever 1.60.x · Laatste update: 2026-12-22 · Labels: VERIFIED (in het spel of in de clientdata gezien), PROBABLE (één bron), UNVERIFIED (nog testen)

De client is de moderne Retail-client met vanilla-inhoud. Een functie in de API zegt dus niets over wat er in het spel zit.

## API-gedrag

| Onderwerp | Bevinding | Doe dit | Label |
|---|---|---|---|
| Combat log | `COMBAT_LOG_EVENT_UNFILTERED` registreren geeft ADDON_ACTION_FORBIDDEN, ook binnen `pcall` | Kills afleiden uit `UnitIsDead`, `UNIT_HEALTH` of looten | VERIFIED 2026-12-20 |
| `UnitExists("softinteract")` | Geeft `false` bij kruiden en erts | Ook `UnitGUID` en `UnitName` proberen | VERIFIED 2026-11-21 |
| `UnitName(unit)` | Tweede waarde is de **achternaam**, niet de realm | Post naar "Voornaam Achternaam" | VERIFIED 2026-11-23 |
| Geheime waarden | Leven, kracht en meer kunnen geheim zijn (`issecretvalue`) | Alleen doorgeven aan `SetValue`/`SetText`, nooit vergelijken of mee rekenen | VERIFIED |
| Levenspercentage | `UnitHealthPercent(unit, true, CurveConstants.ScaleTo100)` geeft een waarde die in een tekst mag | Zelf delen kan niet met een geheime waarde | PROBABLE |
| Aura's in gevecht | Eigen code mag ze niet lezen | Blizzards `AuraContainer` (`CustomAuraContainerTemplate`) laten tekenen | PROBABLE |
| Pet-ervaring | `GetPetExperience()` en `HasPetUI()` (tweede waarde = jagerspet) staan in de API-lijst | `UNIT_PET_EXPERIENCE` nog in het spel controleren | UNVERIFIED |
| GameTooltip | Vullen vanuit addoncode geeft taint | Een eigen tooltipframe gebruiken | VERIFIED |

## Blizzard-frames

| Onderwerp | Bevinding | Label |
|---|---|---|
| Edit Mode | Bestaat in Forever (`C_EditMode`, `EditModeManagerFrame`). Het chatvenster is een Edit Mode-onderdeel (`Enum.EditModeSystem.ChatFrame` = 8) | VERIFIED |
| Chatvenster verplaatsen | Kan via Esc > Edit Mode > klik op de chat. Een addon die `ChatFrame1` zelf verankert, zit in de indeling van code die geheime berichten verwerkt: kans op taint | PROBABLE |
| Edit Mode-indeling aanpassen vanuit een addon | `C_EditMode.GetLayouts`/`SaveLayouts`. De bibliotheek LibEditModeOverride (MIT) zegt dit zonder taint en zonder /reload te doen; `ApplyChanges` niet in gevecht; standaardindelingen zijn niet te bewerken. Label "AllowedWhenUntainted" op de wiki gaat over geheime argumenten | PROBABLE, nog niet in Forever getest |
| Speler- en doelwitframe vervangen | Aan `PlayerFrame` hangen petframe en totems, aan `TargetFrame` de castbalk en doelwit-van-doelwit. Verbergen haalt die ook weg. Oplossing: frame op alpha 0 en die onderdelen `SetIgnoreParentAlpha(true)` | UNVERIFIED (gebouwd in DieOuweUI 2.40.0) |
| 3D-modellen | Altijd vierkant, volgen `UIParent:SetAlpha(0)` niet | VERIFIED |

## Inhoud
- 19 klassieke dungeons en 9 nieuwe. Raids: Onyxia's Lair, The Barrow Deeps, Hyjal Summit. Geen MC, BWL of ZG.
- Slagvelden: Warsong Gulch, Arathi Basin, Alterac Valley, Darkspear Islands. Geen arena's.
- De groepzoekertabel van de client noemt ook raids die Blizzard niet bij Forever noemt: niet als bron gebruiken.

## Bronnen
- https://warcraft.wiki.gg/wiki/API:C_EditMode.SaveLayouts
- https://www.curseforge.com/wow/addons/libeditmodeoverride
- API-lijst van de client: forever-addon-kit (MIT)
