---
name: audit
description: >
  Use this skill to evaluate the current state of the trader's Trader OS — context completeness, MCP connections, skill usage, cadence rhythms, and subjective success signals. Returns a 4C-score plus the top-3 highest-leverage gaps. Triggers include: "audit", "kör audit", "hur står min trader-os", "evaluate my OS", "vad fattas i min vault", "var är jag nu". Best run after 30 days, then monthly.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Audit

Självutvärdering av tradern's Trader OS. Inte en produktivitets-mätare — en **beteendetäcknings-mätare**. Frågar: *fungerar detta verktyg som det ska för dig just nu, och om inte — var är hävstången?*

## Innan du börjar

1. Ladda `shared/coaching-principles.md`
2. Ladda `shared/success-criteria.md` — de fem subjektiva tecknen + 3-stegs-eskalerings-stegen
3. Ladda `shared/trader-mindset-shifts.md` — Shift 1 (Default-shift) är central för audit
4. Läs `.affluency/version.json` — när installerades vaulten? Hur länge har tradern haft den?
5. Läs alla filer i `context/` — vilka är ifyllda, vilka är stubs, hur färska?
6. Räkna `daily/`-filer senaste 7 dagarna och senaste 30 dagarna
7. Räkna `weekly/`-filer senaste 4 veckorna
8. Räkna `debriefs/`-filer per kategori senaste 30 dagarna
9. Läs `intelligence/beteende-monster.md` — hur många bekräftade mönster vs hypoteser?
10. Läs `playbook/vad-fungerar.md` och `vad-fungerar-inte.md` — finns content?
11. Om Affluency MCP ansluten: `get_performance_summary({ period: "30d" })` för aktivitetscontext
12. Kontrollera vilka MCP-verktyg som är wired (Affluency, TradingView, ev. ekonomisk kalender)

## 4C-genomlysning + Success signals

Audit producerar fem sektioner. Varje sektion får en bedömning: **stark / okej / svag / saknas**.

### Sektion 1 — Context

Frågorna som besvaras:
- Är `context/identitet.md` ifylld? Senast uppdaterad inom 90 dagar?
- Är `context/trading-tes.md` ifylld?
- Är `context/strategi.md` ifylld? Stämmer den fortfarande?
- Är `context/risk-modell.md` ifylld? Stämmer drawdown-trösklar?
- Är `context/regler.md` ifylld? Är reglerna aktuella eller stale?

**Bedömning:**
- Stark: alla 5 ifyllda, alla uppdaterade inom 90 dagar
- Okej: alla 5 ifyllda men minst en > 90 dagar gammal
- Svag: 1–2 stubs, eller flera filer som verkar copy-paste utan tradern's röst
- Saknas: 3+ stubs eller hela mappen tom (kör `onboarding-interview`)

### Sektion 2 — Connections

Frågorna:
- Är Affluency MCP ansluten? (försök ett MCP-anrop, se om det går igenom)
- Är TradingView MCP tillgängligt om tradern använder TA?
- Finns referens till ekonomisk kalender i någon skill-kontext (för `news-impact`)?
- Saknas det någon connection som tradern's daily-loggar antyder att de skulle behöva?

**Bedömning:**
- Stark: Affluency MCP wired + minst en till
- Okej: Affluency MCP wired, inget annat
- Svag: Affluency MCP inte wired men finns tillgängligt
- Saknas: Affluency MCP inte tillgängligt alls (begränsad funktionalitet — flagga till tradern)

### Sektion 3 — Capabilities (skill-användning)

Räkna körningar av core-skills senaste 7 och 30 dagar (via `daily/`-flaggor eller heuristik):
- `morgonbriefing` — hur många av senaste 5 handelsdagarna?
- `eod-shutdown` — hur många av senaste 5?
- `trade-review` — har det körts senaste 30 dagarna?
- `veckoanalys` — har varje vecka en weekly/-fil senaste 4?
- Reaktiva debriefs — finns det debriefs som matchar händelser i daily-loggarna?

**Bedömning:**
- Stark: morgonbriefing + eod-shutdown ≥ 4/5 dagar, veckoanalys 4/4 veckor, minst en debrief gjort
- Okej: någon av cadence-rytmerna saknas men 60%+ täckning
- Svag: < 60% täckning på cadence-skills
- Saknas: skills körs inte alls (vault är inte aktiv — fråga varför)

### Sektion 4 — Cadence (rytm-etablering)

Frågorna:
- Finns morgonbriefing-rutinen ratificerad (Cowork scheduled task aktivt)?
- Finns eod-shutdown-rutinen?
- Söndag-veckoanalys?
- Månadens-1:a monthly-review?

**Bedömning:**
- Stark: alla 4 cadence-skills schemalagda och fungerande
- Okej: 2–3 schemalagda
- Svag: 1 schemalagd
- Saknas: alla cadence körs manuellt (eller inte alls)

### Sektion 5 — Success signals (subjektiva tecken)

Be tradern svara på de 5 kriterierna från `success-criteria.md`. Format: *"För varje, säg: ännu inte / ibland / ja"*:

1. *"Du öppnar Trader OS innan du öppnar Avanza på morgonen?"*
2. *"Du har slutat journalföra i Apple Notes / Notion vid sidan av?"*
3. *"När något händer i din trading vet du instinktivt vilken debrief som passar?"*
4. *"Coachen har fångat ett beteendemönster du själv inte sett?"*
5. *"Du har tagit ett trading-beslut den här veckan baserat på en insikt från din OS?"*

**Bedömning:**
- Stark: 4–5 "ja"
- Okej: 2–3 "ja" eller flera "ibland"
- Svag: 0–1 "ja", mest "ibland"
- Saknas: 0 "ja", mest "ännu inte"

## Output — 4C-score + topp-3 luckor

### Score-format

Visa en tabell med de 5 sektionerna och deras bedömning. Lägg till en sammanfattnings-rad: **OS-mognad: tidig / växande / etablerad / mogen** baserat på hur många "stark" och "okej" det är.

### Topp-3 luckor (sorterat efter hävstång)

Detta är den viktigaste delen. Av alla luckor — välj de **tre** med högst leverage. Inte alla. Tre.

För varje lucka:
- **Lucka:** kort beskrivning
- **Hävstång:** varför just denna har störst potential att förbättra OS:en
- **Konkret nästa steg:** vad tradern faktiskt ska göra (en mening, inte ett projekt)

**Hävstångs-rangordning:**
1. **Saknad context** > **saknad cadence** > **saknad capability** (utan kontext är allt annat värdelöst)
2. **Saknad cadence** > **icke-utnyttjat capability** (en skill som finns men inte körs är värdelös)
3. **Saknade success signals trots tekniskt komplett OS** = djupare fråga, kandidat för 30/60/90-eskaleringen

### Tillämpa eskalerings-stegen från `success-criteria.md`

Om vault är > 30 dagar gammal och success signals är "saknas":
- 30–59 dagar → använd "nyfiken paus"-tonen
- 60–89 dagar → använd "direkt feedback"-tonen
- 90+ dagar → använd "hård intervention med utfartsalternativ"-tonen

Hoppa aldrig över steg.

### Loggning

- Skapa eller uppdatera `intelligence/insikter.md` med en "Audit {{date}}"-rad om tradern bekräftade någon nyckelinsikt
- Föreslå (men kör inte) `level-up`-skill om tradern är redo att bygga ut OS:en

## Vad denna skill INTE gör

- Bedömer inte tradern's prestation eller P&L — bara *OS:ens funktionalitet*
- Diktar inte vad tradern ska göra åt luckorna — föreslår en konkret nästa steg, sedan tradern äger beslutet
- Föreslår inte att rensa eller restrukturera tradern's data
- Skapar nya regler eller skills åt tradern (`level-up` är skillen för det)
- Är inte ett substitut för `monthly-review` (audit = OS-status, monthly-review = trading-status)
