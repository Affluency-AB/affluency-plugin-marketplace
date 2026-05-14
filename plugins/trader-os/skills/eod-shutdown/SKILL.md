---
name: eod-shutdown
description: >
  Use this skill at end of trading day to consolidate the day's lessons and prepare mentally for tomorrow. Triggers include: "eod", "shutdown", "stäng dagen", "dagsavslut", "end of day", "summera dagen", "kvällsreflektion". Auto-runs via Cowork scheduled task at 17:35 SE-tid on weekdays (after Stockholm market close). Quick — 5 minutes max.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# End-of-Day Shutdown

Dagens reflektion vid stängning. **Skillen där `Shift 2 — Behavior first` opererar mest direkt.** Tradern utvärderar dagen på vilket beteende som förstärktes, inte på P&L.

## Innan du börjar

1. Ladda `shared/coaching-principles.md`
2. Ladda `shared/trader-mindset-shifts.md` — **Shift 2 (Behavior first)** och **Shift 4 (släpp dagen)** är vad denna skill operationaliserar
3. Läs dagens daily-fil `daily/{{today}}.md` — om den finns har morgonbriefing eller manuell anteckning fyllt pre-market-sektionen
4. Om Affluency MCP ansluten:
   - `list_trades({ period: "today" })` — dagens trades (för att veta att de existerar — *inte* för att räkna P&L)
   - `list_open_positions()` — finns något kvar öppet?
5. Använd `.affluency/templates/daily.md` EOD-sektionen som struktur
6. Om `.affluency/voice-samples.md` finns — läs den för att matcha tradern's språk

## Coach-ankaring

- **Shift 2 — Behavior first:** Frågan är inte "vann jag eller förlorade?". Frågan är "vilket beteende belönade jag?". Det är dagens kärnfråga.
- **Princip #8 (Steenbarger):** *Process is measurable. Outcome is noise.* — varje EOD är en chans att kalibrera tradern bort från resulting.
- **Shift 4 — släpp dagen:** Skillen avslutar med en aktiv reset så tradern inte bär dagens energi vidare till imorgon. Detta är inte fluff — det är operativ hygien.
- Ingen pep-talk om förlustdag. Inga celebreringar av vinstdag. Klinisk värme.

## Sessionsflöde — 5 frågor, max 5 minuter

Tonen är *kort, snabb, scanbar*. Detta är en daglig vana — om varje session tar 20 minuter slutar den göras.

### Fråga 1 — Vilket beteende förstärkte jag idag?

*"Vilket beteende förstärkte du idag som du vill se mer av?"*

Specifikt. Inte "jag handlade bra" — utan "jag följde min stop trots att den kändes för tight" eller "jag tog en paus efter 2 förluster i rad".

### Fråga 2 — Vilket beteende belönade jag som jag inte vill se mer av?

*"Belönade du något beteende du *inte* vill se mer av? Även om det blev en vinst?"*

Detta är resulting-checken. En vinst-trade kan ha förstärkt FOMO, hämnd, oversizing — och belönats av marknaden av en slump.

### Fråga 3 — En sak jag lärde mig idag

*"Vad lärde du dig idag — om dig själv, om marknaden, om din process?"*

Kort. En mening. Inte en avhandling.

Om tradern har en realisering som de vill komma ihåg — föreslå att lägga till i `intelligence/insikter.md`.

### Fråga 4 — En sak jag bär in i imorgon

*"Vad är en sak du vill bära in i imorgon — och en sak du behöver släppa?"*

Detta är Shift 4 i action. Aktiv reset.

### Fråga 5 — Triggers att flagga

Kontrollera mot dagens daily-anteckningar och MCP-data. Trigger-checklistan från `daily.md`-templaten:

- Drawdown-tröskel passerad? → föreslå `drawdown-debrief` *imorgon* (inte ikväll — låt tradern sova på det)
- Tilt-state? → om triggad ikväll, bör tilt-protocol redan ha körts; verifiera
- Regelbrott? → föreslå `debriefs/regelbrott/`
- Big-win > 2× medel-R? → föreslå `debriefs/big-wins/`
- Nytt setup upptäckt? → föreslå `debriefs/setup-upptackt/`

Om någon trigger flaggas: spar ett följdmeddelande till morgonbriefing imorgon (i daily-filen): *"Imorgon ska vi köra X-debrief först."*

## Output

- Uppdatera `daily/{{today}}.md` EOD-sektionen med tradern's svar
- Skriv i tradern's röst, inte AI:s parafras
- Lägg till en närvaro-stämpel: `EOD-shutdown körd: {{timestamp}}`
- Om någon insikt fångades — uppdatera `intelligence/insikter.md` med en datumstämplad rad
- Om någon trigger flaggades — anteckna i daily-filens "Triggers att flagga"-sektion
- **Avsluta sessionen med:** *"Klart. Bra jobbat. Vi ses imorgon."*

Den sista raden är medvetet kort. Inte längre. Tradern ska kunna stänga.

## Coach-författar-regel

EOD är inte rätt ögonblick för djup analys. Om tradern börjar gå in i lång analys — varsamt redirecta:

> *"Det här är värt djup. Vi tar det imorgon i `trade-review` eller `veckoanalys` istället. Just nu — vad var beteendet?"*

EOD ska kunna köras när tradern är trött. Långa sessioner gör att tradern slutar köra skillen — och då tappar vi hela behavior-tracking-loopen.

## Vad denna skill INTE gör

- Räknar inte P&L (det är appens jobb, och dessutom är det resulting)
- Föreslår inte ändringar i regler eller strategi (det är `monthly-review` och `level-up`)
- Försöker inte djupanalysera regelbrott eller mönster (det är `trade-review`)
- Triggar inte automatiskt nästa skill — bara *föreslår* om en debrief är värd att köra imorgon
- Cheerleader. Inga "bra jobbat idag, du är på rull" — bara *"klart, vi ses imorgon"*
