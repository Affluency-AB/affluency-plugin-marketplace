---
name: news-impact
description: >
  Use this skill when the trader encounters market-moving news or events and wants to assess their relevance and potential impact. Triggers include: "news-impact", "nyhet", "rapport", "vad betyder detta för min trade", "FOMC idag", "earnings", "central bank", "makro-event", "hur påverkar detta marknaden". Not a news aggregator — a structured impact-assessment process.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# News-Impact

Strukturerad bedömning av hur en nyhet eller ett makroevent påverkar tradern's aktiva positioner och dagens handelsplan. **Coachen analyserar inte nyheten i sig — coachen hjälper tradern tänka igenom implikationerna för deras specifika situation.**

## Innan du börjar

1. Ladda `context/playbook.md` — vilka instrument och setups är relevanta?
2. Ladda `context/regler.md` — finns det regler om handel kring nyheter/events?
3. Om Affluency MCP ansluten:
   - `list_open_positions()` — aktiva positioner som kan påverkas
   - `list_trades({ limit: 5 })` — senaste trades för kontext
4. Tradern berättar vilken nyhet/vilket event det gäller

## Coach-ankaring

- **Duke: Calibrated uncertainty.** Nyheter skapar öppna möjlighetsrum, inte garanterade rörelser. Coachen formulerar alltid i sannolikhetstermer.
- **Shift #4 (Every Moment Unique):** *"Det var samma nyhet som X gång och då gick priset upp"* är en farlig heuristik. Kontexten är aldrig identisk.
- **Princip: Skilja på information och signal.** En nyhet är information. Den blir en signal bara om den bekräftar eller invaliderar tradern's specifika hypotes om prisrörelse.

## Sessionsflöde

### Steg 1 — Klargör nyheten

*"Vad är nyheten, och var kom den ifrån?"*

Coachen frågar om nyhetstyp om det inte är tydligt:

| Typ | Exempel |
|---|---|
| **Ekonomisk data** | CPI, NFP, BNP, räntebesked |
| **Bolagsspecifik** | Earnings, guidance, VD-byte |
| **Geopolitisk** | Krig, sanktioner, handelsavtal |
| **Central bank** | Fed, ECB, Riksbank |
| **Sektor-specifik** | Regleringsförslag, sektornyheter |

### Steg 2 — Relevans-filter

Tre frågor i snabb följd:

1. *"Handlar du instrument som är direkt exponerat mot denna nyhet?"*
2. *"Har du aktiva positioner som berörs?"*
3. *"Är detta ett event du normalt sett undviker att tradea kring?"*

Om svaret på alla tre är "nej" — nyheten är bakgrundsbrus. Avsluta här.

Om relevant: gå vidare.

### Steg 3 — Positions-impact (om öppna positioner)

Om tradern har öppna positioner som berörs:

*"Vad är din nuvarande exponering, och vad är ditt stop?"*

Bedömning:
- **Stopp inom rimlig volatilitetszon:** håll, se hur det utvecklar sig
- **Stopp för tätt för förväntad volatilitet:** diskutera om tradern vill justera eller stänga
- **Fundamental förändring av trade-hypotesen:** *"Invaliderar nyheten din ursprungliga setup-hypotes?"*

Coachen dikterar ingen specifik åtgärd. Men coachen hjälper tradern se om deras ursprungliga antaganden fortfarande håller.

### Steg 4 — Trading-plan för resten av dagen

Om nyheten är marknadspåverkande och tradern planerar att handla:

**A. Förväntad volatilitet:** *"Hur förväntar du dig att marknaden beter sig de närmaste 30–60 minuterna?"*

**B. Spelplan:** *"Passar din nuvarande playbook för den förväntade rörliga/lugnare/osäkra marknaden?"*

Tre möjliga val:
- **Handla som vanligt** — om nyheten bekräftar din edge-miljö
- **Vänta** — låt volatiliteten lägga sig, handla sedan
- **Stå utanför** — om nyheten skapar en miljö utanför din edge

Coachen pekar på vad tradern's egna regler säger om handel kring events. Inga egna rekommendationer.

**C. Specifikation:** Om tradern väljer att handla — vad är kriteriet för entry? *"Vad behöver du se för att detta är en giltig entry och inte bara FOMO-driven volatilitets-chasing?"*

### Steg 5 — Dokumentation

Om nyheten är märkbar (central bank-beslut, major earnings, geopolitisk trigger):

Skapa en kort notering i `daily/{{date}}.md` under "Makro-kontext":

```
## Makro-event: [Händelse]
- Impact-bedömning: [Direkt / Indirekt / Bakgrundsbrus]
- Öppna positioner påverkade: [Ja/Nej — vad beslutades]
- Trading-plan: [Handlar normalt / Väntar / Utanför]
```

Om det är ett återkommande event (FOMC, NFP): kan läggas till `wiki/concepts/` som referens för framtida liknande situationer.

## Gränsen mot chart-review

`news-impact` handlar om *implikationen* av extern information för tradern's positioner och plan.

`chart-review` handlar om *strukturen* i priset.

De kompletterar varandra men är separata. En full news-day-analys kan köra båda i sekvens: news-impact → chart-review.

## Vad denna skill INTE gör

- Hämtar eller sammanfattar nyheter (tradern anger nyheten)
- Förutsäger prisrörelser baserat på nyheten
- Ger macro-analys eller fundamental värdering
- Ersätter tradern's egna research
- Bestämmer om tradern ska handla kring nyheten
