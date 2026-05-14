---
name: migrate-from-zip
description: >
  One-time migration skill for traders who installed Trader OS v.1 via zip distribution. Migrates them to v.2 plugin-based architecture with full data preservation and explicit backup. Triggers include: "migrera från zip", "migrate from zip", "uppdatera till plugin", "convert my v1 trader-os". Auto-suggests itself when init-vault detects an existing vault without .affluency/version.json. Stays available for 6 months post-v.2-launch, then deprecated.
metadata:
  version: "0.2.0"
  author: "Affluency"
  type: "infrastructure"
  deprecation_date: "2026-11-08"
---

# Migrate From Zip

**Engångsskill för migration från v.1 zip-distribution till v.2 plugin-arkitektur.** Tradern's data behålls, ramverket byts ut. Backup hela vägen så ingen risk för dataförlust.

## När denna skill körs

- **Vanligaste fallet:** `init-vault` upptäcker en befintlig vault utan `.affluency/version.json` och föreslår migration
- **Manuell trigger:** Tradern säger explicit *"migrera från zip"* eller liknande

Denna skill **är inte** tillgänglig efter `2026-11-08`. Då är zip-stödet officiellt avskaffat.

## Detektera situationen

Innan migration: bekräfta att detta verkligen är en v.1-zip-vault.

**Indikatorer på v.1-zip-vault:**
- Vault-mappen innehåller `CLAUDE.md`, `/skills/`, `/onboarding/`, `/context/` osv
- `.affluency/`-mappen finns INTE
- Möjligen `_PERSONA.md`, `_DEMO-README.md`, eller mock-Emma-data

Om indikatorerna inte stämmer: detta är inte en zip-vault. Säg det till tradern och stoppa migration.

## Sessionsflöde

### Steg 1 — Bekräfta intentionen

> *"Det ser ut som att du har en zip-installerad Trader OS v.1 i denna mapp. Jag kan migrera den till v.2 (plugin-baserad), och din data behålls. Backup skapas innan något ändras.*
>
> *Vill du fortsätta?"*

Vänta på explicit "ja". Stoppa annars.

### Steg 2 — Skapa fullständig backup

Kopiera **hela vault-mappen** till `~/trader-os-backup-{{date}}/`:

- Använd dagens datum i mappnamnet (`~/trader-os-backup-2026-05-08/`)
- Om mappen redan finns (tradern har migrerat förut, eller datumet kolliderar): lägg till tidsstämpel `~/trader-os-backup-2026-05-08-1432/`
- Verifiera att backup är komplett (file count match) innan något annat händer
- Logga backup-platsen — detta är säkerhetsnätet

### Steg 3 — Detektera Emma-persona-data

Sök efter:
- `_PERSONA.md` (Emma Lindqvist-persona-fil)
- `_DEMO-README.md`
- Mock-trade-loggar med Emma-namnet
- `daily/` eller `weekly/` med Emma-data

Om detekterad: fråga tradern:

> *"Det finns demo-data från Emma-personan i din vault. Vill du:*
> *(a) Behålla — användbar referens för att se hur en ifylld vault ser ut*
> *(b) Rensa — ren vault, bara dina egna anteckningar framåt*
> *(c) Flytta till `/resources/emma-demo/` — bevarad men avskild från din egen data"*

Standardförslag: (c). Det är minst destruktivt och håller demo-data tillgängligt utan att förorena tradern's egna mappar.

### Steg 4 — Ta bort v.1-ramverksfiler

Filer/mappar som SKA tas bort (de ersätts av v.2-pluginets versioner):

- `CLAUDE.md` (rot) — ersätts av v.2-versionen
- `README.md` (rot) — ersätts
- `/skills/` — hela mappen, skills lever i pluginet nu
- `/onboarding/` — ersätts
- `/resources/templates/` om det finns — flyttas till `.affluency/templates/`

Filer/mappar som SKA bevaras (tradern's data):

- `/context/*.md` — tradern's identitet, regler, strategi
- `/daily/`, `/weekly/`, `/monthly/` — tradern's reflektion
- `/debriefs/` — tradern's reactive logs
- `/intelligence/` — tradern's mönster (vi behåller även om filerna har v.1-struktur)
- `/playbook/` — tradern's edges
- `/resources/` (utom `templates/`) — tradern's referensbibliotek

### Steg 5 — Kalla init-vault i samma mapp

Här blir det subtilt: vi vill att init-vault scaffoldar v.2-strukturen *bredvid* tradern's bevarade data, inte över den. Konkret:

- Kalla `init-vault`-skillen med samma `vault_path` som tradern's nuvarande vault
- init-vault detekterar att mappen inte är tom men `.affluency/` saknas (eftersom vi just rensade ramverksfilerna)
- I detta fall: init-vault scaffoldar bara filer som inte redan finns:
  - `.affluency/` (skapas ny)
  - `CLAUDE.md`, `README.md` (skapas, inte fanns efter rensning)
  - `/onboarding/` (skapas)
  - Stubs i `/intelligence/`, `/playbook/`, `/wiki/`, `/resources/` skapas BARA om filerna inte finns. Tradern's befintliga `intelligence/beteende-monster.md` ska inte skrivas över.

**Viktigt:** denna scaffold-mode är annorlunda från standard init-vault (som förutsätter tom mapp). Detta är "additive scaffold" — fyll i luckor utan att röra befintligt. Migrate-from-zip flaggar detta läge när den anropar init-vault.

### Steg 6 — Detektera v.1-stub-format vs v.2-stub-format

Om tradern's `intelligence/beteende-monster.md` har v.1-struktur (utan "bekräftade/hypoteser/avfärdade"-sektionerna) — detta är fortfarande tradern's data, men strukturen kan se annorlunda ut.

Beslutsregel: **vi rör inte tradern's befintliga `intelligence/`- och `playbook/`-filer även om strukturen är gammal.** Det är användardata. Tradern kan välja att restrukturera själva, eller `wiki-lint`-skillen kan föreslå ändringar senare. Migration är inte rätt ögonblick.

### Steg 7 — Visa rapport

> *"Migration klar.*
>
> *Vad som hände:*
> *— Backup skapad: `~/trader-os-backup-{{date}}/`*
> *— Ramverk: bytt till v.2 (CLAUDE.md, README, onboarding, templates)*
> *— `.affluency/` skapad med version `{{plugin_version}}`*
> *— Demo-data: {{behåll/rensad/flyttad}}*
> *— Din data (`/context/`, `/daily/`, `/weekly/`, `/debriefs/`, `/intelligence/`, `/playbook/`, `/resources/`): orörd*
>
> *Backupen ligger kvar i 30 dagar — om allt funkar kan du radera den manuellt eller jag påminner dig.*
>
> *Nästa steg: kör `audit` så ser vi var din vault står med v.2-arkitekturen."*

## Edge cases

| Scenario | Handling |
|---|---|
| Tradern har modifierat v.1's `/skills/coaching-principles.md` (legacy synced mirror) i sin v.1-vault | Spara deras version som `~/trader-os-backup-{{date}}/coaching-principles-modified.md` med flagga. Plugin-versionen lever nu i `shared/coaching-principles.md` och är inte längre redigerbar från vaulten — om de vill ändra coaching-filosofin behöver de kontakta Affluency. |
| Tradern's v.1-vault är delad mellan flera devices via Dropbox/iCloud | Varna att v.2-plugin inte officiellt stödjer cloud-vaulter än. Fråga om de vill fortsätta. |
| Tradern har en blandning av v.1-zip-data och v.2-plugin-data (testkört båda) | Detta är inte hanterbart automatiskt. Be dem välja: backup hela mappen och börja om med ren init-vault, eller kontakta hello@affluency.se. |
| Tradern hoppar mitten av migration (tappad uppkoppling, stänger Cowork) | Backup är intakt. Vid återstart: `migrate-from-zip` detekterar partiell migration via avsaknad av `.affluency/version.json` men befintlig `~/trader-os-backup-{{date}}/`. Föreslår att fortsätta från där det stannade. |

## Vad denna skill INTE gör

- **Försöker inte tolka eller restrukturera tradern's befintliga data** — context, daily, weekly, debriefs, intelligence, playbook förblir bit-för-bit som de var
- **Försöker inte importera v.1-skills som code** — skills lever i pluginet, v.1-skills mappens spec-content slängs bort (de implementeras nya i pluginet)
- **Tar inte bort backup automatiskt** — tradern bestämmer när de vill radera den
- **Migrerar bara från zip-distribution** — inte från andra typer av vault-format
- **Kör efter `2026-11-08`** — då är zip-stödet officiellt avvecklat och tradern måste skapa ny vault från ren init-vault
