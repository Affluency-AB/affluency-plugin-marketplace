---
name: sync-framework
description: >
  Internal infrastructure skill — updates framework files in the trader's vault when the plugin has a newer version. Triggered automatically by Cowork when a session starts and detects a plugin version mismatch with the vault's .affluency/version.json. Manual triggers (rare): "synka mitt trader-os", "uppdatera ramverket", "sync framework". Hard guarantee: this skill MUST NEVER write to user-data zones — that constraint is enforced via manifest.json whitelist.
metadata:
  version: "0.2.0"
  author: "Affluency"
  type: "infrastructure"
---

# Sync Framework

**Infrastruktur-skill med safety-kritisk roll.** Uppdaterar ramverksfiler i tradern's vault när pluginet har en nyare version. **Får aldrig under några omständigheter röra användardata.** Den garantin är vad hela Väg B-arkitekturen vilar på.

## När denna skill körs

- **Automatiskt:** vid sessionsstart kontrollerar Cowork om plugin-versionen är nyare än vad tradern's `.affluency/version.json` har. Om ja — sync-framework triggas innan någon annan skill får köra.
- **Manuellt:** sällsynt, men möjligt om tradern vill tvinga en sync efter att ha ångrat något.

## Kärngaranti — *läs detta först varje gång*

> **Sync-framework får uppdatera filer i `synced`-listan från manifest.json. Inga andra. Att röra en fil utanför `synced`-listan är ett kritiskt buggar och måste stoppa körningen omedelbart.**

Innan varje skriv-operation: kontrollera att target-pathen finns i `synced`-listan. Om inte → avbryt. Logga vad som försökte hända. Visa fel till tradern. Be Affluency-utvecklingsteamet undersöka.

## Sessionsflöde

### Steg 1 — Versionsjämförelse

Läs:
- Pluginets nuvarande version från `plugin.json` i pluginet
- Tradern's installerade version från `.affluency/version.json` i mountad vault

| Scenario | Handling |
|---|---|
| Versioner är samma | Inget att göra. Logga "no sync needed" i `.affluency/install.log` och avsluta. |
| Plugin nyare (typisk) | Fortsätt till steg 2. |
| Plugin äldre än vaulten | Något är fel — skriv inte över. Visa varning till tradern. *Detta händer inte under normala omständigheter; flagga som potentiell rollback.* |
| Vault saknar `version.json` | Detta är inte en sync-situation — kalla `migrate-from-zip` eller `init-vault` istället. |

### Steg 2 — Bestäm syncmål per fil

Läs tradern's `.affluency/manifest.json`. För varje fil i `synced`-listan:

1. Beräkna SHA-256 av tradern's nuvarande version
2. Beräkna SHA-256 av pluginets motsvarande version i `vault-template/`
3. Om hashes är samma → ingen ändring, hoppa över
4. Om olika → lägg till på sync-todo-listan

För varje fil i `scaffold_once`-listan: gör **ingenting**. De är användardata nu.

För varje fil/zon i `user_data_zones`: verifiera att den nuvarande sync-todo-listan inte berör dem. **Om någon path matchar en user_data_zone — STOPPA körningen och rapportera buggen.**

### Steg 3 — Tillämpa migreringar (om finns)

Om plugin-versionsökningen är *minor* eller *major*, kontrollera `.affluency/migrations/v{old}-to-v{new}.md` i pluginet. Om en migrering finns:

- Läs migreringsfilen — den specificerar strukturella förändringar (omdöpningar, splits, merges)
- Tillämpa migreringarna *innan* fil-overwriting (annars overwriter vi filer som ska byta namn)
- Logga varje migrationsoperation i install.log

Migreringar kan kräva tradern's bekräftelse om de är destruktiva (t.ex. mappomdöpning). Om så — pausa, fråga tradern, vänta på explicit godkännande.

### Steg 4 — Skriv över ramverksfiler

För varje fil på sync-todo-listan:

1. Backup tradern's nuvarande version till `.affluency/sync-backup/{{old_version}}/{{path}}` (för rollback om något går fel)
2. Skriv över med pluginets version
3. Verifiera watermark-footer är intakt (footer + HTML-kommentar)
4. Logga `[<timestamp>] synced <path> from <old_hash> → <new_hash>` i install.log

### Steg 5 — Uppdatera manifest.json med nya hashes

Efter alla overwrites: skriv om tradern's `.affluency/manifest.json` så att alla `synced`-filers `hash`-fält reflekterar de nya filerna. `manifest.json` är *själv* en synced fil — den uppdateras sist, efter att alla andra synkningar bekräftats.

### Steg 6 — Uppdatera version.json

```json
{
  ...
  "plugin_version": "<ny version>",
  "last_synced_at": "<ISO 8601 timestamp>"
}
```

`installed_at` och `installation_id` får aldrig ändras av sync — bara av init-vault.

### Steg 7 — Visa rapport till tradern

Format:

> *"Trader OS uppdaterad till v{{new_version}}.*
> *Ändringar i denna version:*
> *— [Lista från CHANGELOG.md, plockat ut för v{{new_version}}]*
> *Filer som uppdaterades: {{count}}.*
> *Din data: orörd."*

Den sista raden är medvetet rak — det är vad tradern verkligen behöver höra.

Om migrering kördes, lägg till en rad: *"Strukturell migrering: {{description}}."*

## Vad sync-framework explicit INTE gör

- Skriver i `context/`, `daily/`, `weekly/`, `monthly/`, `debriefs/`, `intelligence/`, `playbook/`, `wiki/raw/`, `wiki/concepts/`, `wiki/entities/`, `wiki/analyses/`
- Skriver i `protected_user_files` (`.affluency/voice-samples.md`, `.affluency/install.log` är *append-only* — sync skriver bara *till slutet* av loggen, aldrig över)
- Återställer scaffold_once-filer som tradern editerat (de är användardata nu — vi accepterar att tradern's version finns kvar)
- Ber tradern bekräfta varje individuell fil — bara hela syncen som helhet rapporteras (annars blir det overwhelming)
- Försöker "smart-merga" tradern's ändringar med pluginets — om en synced fil är ändrad av tradern, plugin-versionen vinner (ramverk är källa-i-sanning, *inte* tradern's)

## Säkerhetsläge

Om något i steg 1–4 går fel:
- **Avbryt omedelbart**, skriv inte över något
- Återställ från backup om partial overwrite skedde
- Behåll gamla version.json (rapportera version-mismatch men kör inte sync)
- Logga full felinformation i install.log
- Visa tradern: *"Sync misslyckades — din vault är på samma version som innan. Kör `audit` för att verifiera tillstånd, eller maila hello@affluency.se om problemet kvarstår."*

Detta är medvetet konservativt. Hellre stanna kvar på äldre version än riskera vault-korruption.
