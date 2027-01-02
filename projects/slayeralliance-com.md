---
id: slayeralliance-com
type: site
bijgewerkt: 2027-01-02
---
# slayeralliance.com

## Wat het is
Website van de Slayer Alliance (WoW-gilde en Discord-community). Nieuwe WordPress met een eigen plugin **slayer-portal 0.18.1** en eigen thema **slayer-alliance 0.9.2**, live. De oude Slayer Alliance Master Suite is vervangen. Het plan van 2026-12-31 voor een site zonder WordPress is dezelfde dag vervallen: de hosting kan alleen WordPress draaien.

## Onderdelen
- Tabs Retail, Forever en Classic (plaatshouder). Engels is de standaard, zeven talen.
- Forever: leden en characterpagina's, recepten, achievements, statistieken, veilinghuis met winst per beroep, kaart, kampvuur, levelgids, rares, NPC's.
- Agenda als maand. Events maken op de site, CoreBot zet ze in Discord; een kopieerregel brengt ze in het spel (`[DOUI Event]`, zie `docs/api/dieouwe-addons-api.md`).
- Nieuws met eigen editor, nieuwsbalk en doorplaatsen naar Discord; Twitch met live-bolletje.
- Inloggen met Battle.net, Discord, Google en Twitch, gekoppeld aan één account.
- Beheer: blokken slepen, menu's, bloktitels, koppelingen, Discord, Twitch, inloggen.
- Wie er in de spraakkanalen zit komt van CoreBot (https://www.corebot.info), plugin event 1.6.0. Discord heeft geen bruikbare widget meer: niet opnieuw voorstellen.

## Techniek
- Werkmap `D:\dieouweweb\wordpress` (geen git). `python maak.py` bouwt de zips en neemt de rekencode van het veilinghuis over uit de werkmap van [dieouwe.nl](dieouwe-nl.md): daar aanpassen, niet in de plugin.
- PHP 8.1. Getest in een wegwerp-WordPress in Docker. De host bewaart pagina's voor bezoekers; de plugin zet zelf kortere tijden.
- Blizzard-gegevens: `docs/api/blizzard-forever-web-api.md`. Hooguit 30 dagen bewaren; privacypagina staat er.
- Kaart- en NPC-gegevens komen elk uur van dieouwe.nl.

## Openstaande punten
- PHP 8.1 naar een nieuwere versie: eerst lokaal testen.
- Retail Horde: servernaam van de guild is nog onbekend.
- Na 11 januari 2027 de lijst met wereldevents bijwerken uit de spelkalender.
