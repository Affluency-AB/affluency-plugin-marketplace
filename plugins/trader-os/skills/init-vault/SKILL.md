---
name: init-vault
description: >
  Internal infrastructure skill — scaffolds a fresh Trader OS vault into a directory the trader chooses. Triggered automatically by onboarding-interview when no .affluency/version.json exists, or by migrate-from-zip during v.1 → v.2 migration. Manual triggers (rarely needed): "init vault", "skapa min trader-vault", "scaffold trader-os". Never triggered by traders directly during normal use — the experience should feel seamless via onboarding-interview.
metadata:
  version: "0.2.0"
  author: "Affluency"
  type: "infrastructure"
---

# Init Vault

**Infrastruktur-skill.** Scaffoldar en tom Trader OS-vault i en mapp tradern väljer. Detta är fundamentet för hela Väg B-arkitekturen — utan denna skill är pluginet bara en samling skills utan plats att skriva.

## När denna skill körs

- **Vanligaste fallet:** `onboarding-interview` upptäcker att `.affluency/version.json` saknas och kallar init-vault som första steg
- **Migration-fall:** `migrate-from-zip` kallar init-vault efter att ha säkrat backup och rensat v.1-ramverksfiler
- **Manuell trigger:** Sällsynt, men möjligt om tradern vill ha en andra vault eller flytta sin nuvarande

## Sessionsflöde

### Steg 1 — Be tradern välja mapp

Kalla verktyget `mcp__ccd_directory__request_directory` **utan `path`-argument**. Detta öppnar Cowork's native folder picker.

Förslagstext att visa tradern *innan* picker öppnas:

> *"Var vill du ha din Trader OS-vault?*
> *Förslag: `~/Desktop/trader-os/`. Du kan välja en befintlig tom mapp eller skapa en ny i picker som öppnas. Trader OS lever som en mountad mapp i Cowork — du kan flytta den senare om du vill."*

När tradern godkänt — Cowork mountar mappen och returnerar `path`. Spara den för efterföljande steg.

### Steg 2 — Verifiera mappen är tom (eller acceptera om scaffold-from-migration)

Lista innehållet i den valda mappen.

- **Om tom:** fortsätt till steg 3.
- **Om innehåll finns och `.affluency/` saknas:** detta är troligen ett v.1-zip-vault. Stoppa init-vault och föreslå att köra `migrate-from-zip` istället. *"Det ser ut som att du redan har en Trader OS-vault från zip-installationen i denna mapp. Vill du migrera den? Säg 'migrera' så tar jag hand om det."*
- **Om `.affluency/` redan finns:** vault är redan scaffoldad. Säg det och stoppa. *"Den här mappen verkar redan vara en aktiv Trader OS-vault (version `{{found_version}}`). Inget att göra här."*
- **Om mappen har annat innehåll men inte är trader-vault:** be tradern välja en annan mapp eller bekräfta att de vill scaffolda *bredvid* befintliga filer.

### Steg 3 — Skapa vault-strukturen i tradern's mapp

Skapa följande struktur exakt. **Tomma mappar ska skapas även om de inte innehåller filer** — hoppa inte över dem. Inga egna testfiler eller temporärfiler får skapas.

**Filer att kopiera från vault-template:**

```
CLAUDE.md
README.md
.affluency/version.json
.affluency/manifest.json
.affluency/templates/daily.md
.affluency/templates/weekly.md
.affluency/templates/monthly.md
.affluency/templates/context-identitet.md
.affluency/templates/context-regler.md
.affluency/templates/context-risk-modell.md
.affluency/templates/context-strategi.md
.affluency/templates/context-trading-tes.md
.affluency/templates/debriefs/drawdown.md
.affluency/templates/debriefs/tilt.md
.affluency/templates/debriefs/regelbrott.md
.affluency/templates/debriefs/big-win.md
.affluency/templates/debriefs/setup-upptackt.md
onboarding/00-valkommen.md
onboarding/01-din-forsta-vecka.md
onboarding/02-bygg-vidare.md
intelligence/beteende-monster.md
intelligence/marknads-monster.md
intelligence/emotionella-monster.md
intelligence/insikter.md
playbook/vad-fungerar.md
playbook/vad-fungerar-inte.md
playbook/pre-market-checklista.md
playbook/post-trade-checklista.md
wiki/index.md
wiki/log.md
wiki/hot.md
resources/README.md
```

**Tomma mappar att skapa** (inga filer i dem — skapa bara mappen):

```
.affluency/migrations/
context/
daily/
weekly/
monthly/
debriefs/drawdowns/
debriefs/big-wins/
debriefs/regelbrott/
debriefs/tilt/
debriefs/setup-upptackt/
wiki/raw/
wiki/concepts/
wiki/entities/
wiki/analyses/
```

**Viktigt:** Watermark är redan applicerad i kopierade filer. Manifest.json har redan rätt struktur. Skapa inga egna filer utöver listan ovan.

### Steg 4 — Fyll i installations-metadata

Uppdatera den nyligen kopierade `.affluency/version.json`:

```json
{
  "plugin_id": "trader-os",
  "plugin_version": "<aktuell plugin-version från plugin.json>",
  "manifest_version": 1,
  "installed_at": "<ISO 8601 timestamp>",
  "last_synced_at": "<samma timestamp>",
  "installation_id": "<UUID v4>",
  "vendor": "Affluency AB"
}
```

`installation_id` ska vara en UUID v4 (random). Detta ID följer tradern över tid och används för watermarking + telemetri (ej för PII).

### Steg 5 — Beräkna och spara fil-hashes i manifest

För varje fil i `synced`-kategorin i manifest.json: beräkna SHA-256 av filen (efter scaffolding) och uppdatera `hash`-fältet i tradern's manifest.json. Detta är vad sync-framework jämför mot vid framtida uppdateringar.

`scaffold_once`-filer behöver inte hashes (de jämförs aldrig).

### Steg 6 — Skriv install-logg

Skapa `.affluency/install.log` med en första rad:

```
[<timestamp>] init-vault v<plugin_version> — vault scaffolded at <path>, installation_id <uuid>
```

Detta är `protected_user_files` i manifest — sync rör den aldrig, den växer bara över tid med varje sync-händelse.

### Steg 7 — Returnera kontroll

Returnera till anropande skill (oftast onboarding-interview) med:

- `vault_path`: den mountade mappens path
- `installation_id`
- `scaffolded_at`: timestamp
- `status`: "success"

Anropande skill kan nu fortsätta med sitt jobb (frågorna i onboarding, eller summering i migrate-from-zip).

## Felhantering

| Scenario | Handling |
|---|---|
| Tradern stänger folder picker utan att välja | Säg *"Inget val gjordes — vi pausar onboarding. Säg till när du är redo att fortsätta."* och avsluta. |
| Permission-fel vid kopiering | Be tradern välja en annan mapp där de har skrivrättigheter. |
| `request_directory` returnerar fel som tyder på annat tool-namn | I produktions-Cowork kan tool-namnet vara remappat. Logga vilket namn som faktiskt resolvar och flagga till Affluency-utvecklingsteamet. |
| Mapp visar sig vara på en remote drive eller iCloud | Varna tradern att sync-framework inte stöds officiellt på cloud-mappar än, fråga om de vill fortsätta ändå. |

## Vad denna skill INTE gör

- Ställer **inga** trader-frågor om identitet, strategi, regler — det är `onboarding-interview`-jobb
- Skriver inte i `context/`-filer — de förblir tomma stubs efter init
- Triggar inte automatiskt nästa skill — det är anropande skills jobb
- Försöker inte gissa default-path utan tradern's val — vi *frågar alltid* via folder picker
- Skriver inte över befintlig `.affluency/`-mapp utan explicit bekräftelse (säkerhetsmekanism mot oavsiktlig wipe)
