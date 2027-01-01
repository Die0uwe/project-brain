<!-- ============================================================
     Project Brain — DieOuwe Ecosysteem Kennisbank
     © 2026 DieOuwe · www.dieouwe.nl · discord.gg/y8Pu5qsEbQ
     Licentie: CC BY-SA 4.0 — Vrij te delen met bronvermelding
     ============================================================ -->

# Blizzard OAuth2 — Hoe te gebruiken
> Beheerder: wow-brain-manager · Nooit echte credentials opslaan

---

## Waarvoor

- Armory data ophalen (guild roster, character info)
- Realm status controleren
- WoW game data API (items, spells, achievements)
- Slayer Alliance WordPress plugin (`sa_get_valid_token`)

---

## Blizzard Developer Portal (officiële bron)

Gecontroleerd op 2027-01-01 · VERIFIED. `develop.battle.net` stuurt door naar https://community.developer.battle.net/

| Wat | Adres |
|---|---|
| Startpagina | https://community.developer.battle.net/ |
| Eigen clients beheren | https://community.developer.battle.net/access/clients |
| Documentatie | https://community.developer.battle.net/documentation |
| Gids: beginnen | https://community.developer.battle.net/documentation/guides/getting-started |
| Gids: OAuth gebruiken | https://community.developer.battle.net/documentation/guides/using-oauth |
| World of Warcraft | https://community.developer.battle.net/documentation/world-of-warcraft |
| World of Warcraft Classic | https://community.developer.battle.net/documentation/world-of-warcraft-classic |
| Battle.net (account) | https://community.developer.battle.net/documentation/battle-net |
| Forum | https://us.forums.blizzard.com/en/blizzard/c/api-discussion |

- WoW Forever heeft er geen eigen hoofdstuk: zie `docs/api/blizzard-forever-web-api.md`.
- De site werkt alleen met JavaScript: open hem in een browser, een gewone paginalezer krijgt een lege pagina.
- Een wijziging aan een client kan tot 10 minuten duren voor hij werkt.
- Inloggen door spelers (authorization code): zet elk omleidingsadres op een eigen regel bij Redirect URLs. Het moet precies gelijk zijn, ook de schuine streep aan het eind.
- Het veld Intended Use moet kloppen met wat de site doet. Werk het bij als er iets bij komt, zoals inloggen of characters.

---

## Client Credentials aanmaken

```
1. Ga naar https://community.developer.battle.net/access/clients
2. Log in met je Battle.net account
3. Klik "Create Client"
4. Vul in:
   - Client Name: bijv. "SlayerAlliance-Plugin"
   - Redirect URI: https://slayeralliance.com/callback (of localhost voor test)
   - Service URL: https://slayeralliance.com
5. Sla op → kopieer Client ID en Client Secret
   ⚠️ Client Secret staat achter "Show Secret": nooit in een schermafdruk, chat of git zetten
```

---

## Token ophalen (Client Credentials Flow)

```python
import requests

def get_blizzard_token(client_id: str, client_secret: str, region: str = "eu") -> str:
    """Haal een Blizzard OAuth token op. Nooit client_id/secret hardcoden."""
    url = f"https://{region}.battle.net/oauth/token"
    response = requests.post(
        url,
        data={"grant_type": "client_credentials"},
        auth=(client_id, client_secret)
    )
    response.raise_for_status()
    return response.json()["access_token"]

# Gebruik (keys komen uit key_manager, nooit hardcoded):
token = get_blizzard_token(
    client_id=km.get_key("blizzard_client_id"),
    client_secret=km.get_key("blizzard_client_secret"),
    region="eu"
)
```

---

## WordPress implementatie (Slayer Alliance)

```php
// sa_get_valid_token() in sa-master.php
// Haalt token op uit wp_options, vernieuwt automatisch bij expiry
$token = sa_get_valid_token();
if (!$token) {
    // credentials ontbreken of API onbereikbaar
}
```

---

## Endpoints (EU region)

| Endpoint | Gebruik |
|---|---|
| `https://eu.api.blizzard.com/data/wow/...` | Game data |
| `https://eu.api.blizzard.com/profile/wow/...` | Character/guild data |
| `https://eu.battle.net/oauth/token` | Token ophalen |
| `https://eu.battle.net/oauth/check_token` | Token valideren |

---

## Token expiry & refresh

- Tokens verlopen na **24 uur**
- Implementeer altijd een refresh check vóór API calls
- Sla expiry timestamp op naast het token (nooit het token zelf in plaintext)

---

## Veiligheidsregels

- ❌ Client Secret nooit in PHP/Python broncode
- ❌ Nooit in WordPress `wp-config.php` als hardcoded string
- ✅ Opslaan via `cursebot-security` key_manager (Python)
- ✅ Opslaan via `sa_get_core_settings()` encrypted options (WordPress)
- ✅ Bij twijfel: nieuw secret maken op https://community.developer.battle.net/access/clients

<!-- ============================================================
     File    : docs/tokens-and-keys/blizzard-oauth.md
     Version : 1.0.0  Created: 2026-06-08  Updated: 2026-06-08
     Status  : New
     DieOuwe · www.dieouwe.nl · discord.gg/y8Pu5qsEbQ
     ============================================================ -->
