# DieOuwe Ecosysteem — Project Brain CONTEXT
> **AI-sessie instructies** · Altijd als eerste lezen · Laatste update: 2027-01-02

---

## Wat is dit?

`Die0uwe/project-brain` is de centrale kennisbank voor het gehele DieOuwe ecosysteem.
Claude leest dit **vóór elke sessie** om context op te bouwen zonder herhaling.

---

## Projecten — Snel Overzicht

| Project | Taal | Repo | Status |
|---|---|---|---|
| SBWebUI (CMS met AI-chat, beeld, muziek) | PHP 8, MySQL (live); Next.js alleen als plan | `Die0uwe/SBwebui` | Actief, live |
| CoreBot (Discord-bot met plugins) + corebot.info | Python; PHP | `Die0uwe/SBwebui` (`tools/discord-bot`, `corebot/`) | Actief, live |
| Beeldserver (Fooocus, Flux), muziekserver (ACE-Step), Controlepaneel | Python, op de pc | `Die0uwe/SBwebui` (`tools/`) | Actief |
| DieOuweUI (2.45.0), NodeHound (0.18.1) en DieOuweDB (2027.01.02) | Lua (WoW Forever 1.60.x) | `Die0uwe/foreverAddons`; zie `projects/wow-forever-addons.md` | Actief, op CurseForge |
| WowTracker (actuele addon, v3.5.5) | Lua (WoW Retail 12.0.5) | `Die0uwe/WowTracker` (+ `-i18n`, `-Themes`) | Actief |
| DelveTracker (oudere addon-repo, 3.3.1-beta) | Lua (WoW Retail 12.0.5) | `Die0uwe/DelveTracker` | Verouderd, besluit open |
| CurseBot | Python 3.11+ | `Die0uwe/cursebot` | Actief |
| slayeralliance.com (plugin slayer-portal 0.18.1, thema 0.9.2) | PHP 8.1 (WordPress) | geen repo; werkmap `D:\dieouweweb\wordpress` | Actief, live; zie `projects/slayeralliance-com.md` |
| dieouwe.nl (1.28.0) | PHP 8.x, MariaDB | geen repo; werkmap `D:\dieouweweb\site` | Actief, live; zie `projects/dieouwe-nl.md` |
| Slayer Alliance Master Suite (oude plugin) | PHP (WordPress) | `Die0uwe/Slayer-Suite` | Vervangen door slayer-portal |
| ScriptSpace CMS (0.25.0) | PHP 8.x, MySQL | `Die0uwe/scriptspace-cms` (privé) + `scriptspace-releases` | In ontwikkeling |
| Blueprint CMS (1.28.0) | PHP 8.3, MariaDB | `Die0uwe/Blueprint-CMS` | Actief |
| PanicRoom CMS (0.2.0) | Python, PowerShell, HTML | `Die0uwe/panicroom` (privé) | In ontwikkeling |
| famfinder / SpotFam | Android (Kotlin, Compose) | `Die0uwe/famfinder` (privé) | In ontwikkeling |
| Project Brain | Markdown (Docs) | `Die0uwe/project-brain` | Actief |

---

## Navigatietabel — Wat staat waar

| Ik zoek... | Bestand |
|---|---|
| WoW Forever-client: wat werkt, wat niet | `docs/knowledge/wow-forever-client.md` |
| **Onze Forever-addons: gebruik, API, tekstformaten, voorbeelden** | `docs/api/dieouwe-addons-api.md` |
| Blizzard web-API voor Forever (veilinghuis, beroepen, guild) | `docs/api/blizzard-forever-web-api.md` |
| Map/zone IDs, portalen, routing | `docs/knowledge/maps-and-zones.md` |
| Quest IDs, NPC database, prey data | `docs/knowledge/prey-database.md` |
| Spell IDs, aura's, affix data | `docs/knowledge/spells-and-auras.md` |
| Currency IDs, reward systemen | `docs/knowledge/currencies-and-rewards.md` |
| Kompas wiskunde, hoekberekening | `docs/knowledge/compass-math.md` |
| Bekende bugs en regressions | `docs/knowledge/known-bugs.md` |
| Sessie-beslissingen en lessen | `docs/knowledge/session-history.md` |
| Blizzard API calls en events | `docs/api/blizzard-api-reference.md` |
| Deprecated API calls | `docs/api/deprecated-calls.md` |
| WoW events referentie | `docs/api/events-reference.md` |
| GitHub PAT aanmaken | `docs/tokens-and-keys/github-pat.md` |
| CurseForge API key | `docs/tokens-and-keys/curseforge-api-key.md` |
| Discord bot token | `docs/tokens-and-keys/discord-bot-token.md` |
| Blizzard OAuth en [Developer Portal](https://community.developer.battle.net/) | `docs/tokens-and-keys/blizzard-oauth.md` |
| Skill register (wie doet wat) | `docs/skills/skill-register.md` |
| Alle projecten, relaties, status | `manifest/projects.yml` + `projects/<id>.md` |
| SBWebUI, CoreBot, Fooocus, servers: actuele stand | `projects/sbwebui.md` |
| Hoe deze brain als RAG-bron werkt | `docs/RAG-ARCHITECTURE.md` (index: `index/llms.txt`) |

---

## Kritieke Constanten (WoW Retail)

Voor WoW Forever gelden andere waarden: interface 16001 en 16002, zie `docs/knowledge/wow-forever-client.md`.

```
WoW Target:        Retail 12.0.5.67314 (Midnight)
Interface header:  ## Interface: 120005
Prey Quest Range:  91095 – 91400
Dawncrest IDs:     3383, 3341, 3343, 3345, 3347
Extra Currencies:  3377, 2803, 3378
Warband Bags:      12-16
Player Bags:       0-4
CF Author ID:      1417946
CF Slug:           dieouwe
SA Keyring:        CurseBot-SlayerAlliance
```

---

## Verboden in Midnight 12.0.5

```lua
-- CRASH / VERBROKEN:
OptionsSliderTemplate      -- stille crash
Fonts\FRIZQT__.TTF         -- bestaat niet meer → gebruik Fonts\2002.ttf
UIDropDownMenu_* / EasyMenu -- gebruik MenuUtil.CreateContextMenu()
getglobal()                -- gebruik _G["naam"]
OnTooltipSetItem           -- gebruik TooltipDataProcessor.AddTooltipPostCall
GetCurrencyInfo(id)        -- gebruik C_CurrencyInfo.GetCurrencyInfo(id)
GetSpellInfo(id)           -- gebruik C_Spell.GetSpellInfo(id)
OnUpdate polling           -- gebruik C_Timer.NewTicker(interval, fn)
```

## Altijd Verplicht

```lua
local addonName, addonTable = ...     -- bovenaan elk bestand
frame:SetClampedToScreen(true)        -- alle verplaatsbare frames
InCombatLockdown() guard              -- alle drag/move functies
C_Timer.NewTicker(0.02, ...)          -- 50 FPS animaties
pcall() om alle C_* calls             -- crash-safe
```

---

## Slayer Alliance Visuele Identiteit

| Element | Waarde |
|---|---|
| Primair neon | `\|cffbf00ff` (Paars) |
| Secundair neon | `\|cff00dfff` (Blauw) |
| Gold accent | `\|cffccaa00` |
| Font | `Fonts\\2002.ttf` + `OUTLINE` |
| Media pad | `Interface\\AddOns\\DelveTracker\\Media\\` |
| Frame strata | `MEDIUM` (HUD) / `HIGH` (Registry) |

---

## Kompas Formule (HEILIG)

```lua
local angle = math.atan2(dx, -dy)
local relative = angle - GetPlayerFacing()
relative = relative % (math.pi * 2)
needle:SetRotation(-relative + needleOffset)
```

Compass_Arrow.tga moet punt OMHOOG (North) hebben.

---

## Ecosysteem Skills — Korte Routing

| Taak | Primaire Skill |
|---|---|
| WoW Lua code | wow-addon-architect |
| SBWebUI (alles) | sbwebui-project, daarna sbwebui-beta-bot of een andere sbwebui-* skill |
| CoreBot of plugin | sbwebui-project + discord-bot-architect |
| Python/CurseBot | discord-bot-architect |
| WordPress PHP | wp-sa-suite / wp-senior-dev |
| GitHub push | wow-git-manager |
| Kennisbank push | wow-brain-manager |
| Visueel/thema | wow-theme-artist / design-architect |
| Sessie afsluiten | wow-session-closer |
| Strategische beslissing | wow-bigboss-orchestrator |

Zie `docs/skills/skill-register.md` voor volledig overzicht.

---

*Beheerd door wow-brain-manager · Rapporteert aan wow-bigboss-orchestrator*
