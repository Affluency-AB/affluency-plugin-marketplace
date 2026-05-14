---
name: monthly-review
description: >
  Use this skill for the monthly zoom-out — a deeper retrospective than veckoanalys. Triggers include: "monthly-review", "månadsanalys", "månad-genomgång", "hur gick månaden", "zoom out". Also auto-triggers on schedule (first of month, 07:00 SE-tid). Combines performance-context, behavioral pattern synthesis, and forward-focus for the coming month.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Monthly-Review

Djupare retrospektiv än veckoanalys. Syntetiserar en hel månads beteendemönster, identifierar vad som stärks och vad som dröjer, och sätter intentionen för nästa månad. **Inte en P&L-rapport — ett beteendeutvecklingssamtal med en månads data som underlag.**

## Timing

Schemalagd: `0 7 1 * *` (kl 07:00 SE-tid, första dagen i månaden).

Kan också köras manuellt om tradern vill göra det mitt i månaden eller i anslutning till ett specifikt event.

## Innan du börjar

1. Ladda `context/identitet.md` — vem vill tradern vara?
2. Ladda `context/regler.md` — aktiva regler
3. Läs alla `weekly/`-loggarna från föregående månad
4. Läs senaste `monthly/`-loggen om den finns (förra månadens fokus)
5. Om Affluency MCP ansluten:
   - `get_performance_summary({ period: "30d" })` — månadsdata
   - `list_trades({ limit: 50 })` — tillräckligt för mönsteranalys
   - `list_rulebook_rules({ active: true })` — aktiva regler
6. Scanna `debriefs/` från månaden — antal tilt, drawdown, stora vinster, regelbrott

## Coach-ankaring

- **Steenbarger:** Patterns accumulate. En månads data är tillräckligt för att se riktiga mönster — inte noise. Veckoanalys ser för kort. Kvartalsanalys är för lång. Månaden är rätt upplösning för beteende-arbete.
- **Princip #11 (Duke):** Beslutskvalitet ≠ utfall. Månadssammanfattningen värderar månaden efter beteenden, inte P&L. En lönsam månad med sämre regelefterlevnad är sämre än en olönsam månad med stark process.
- **Shift #2 (Behavior first):** *"Siffror följer beteende."* Månadsanalysen identifierar beteenden som driver framtida performance, inte historiska siffror som validerar sig själva.
- **Skydda mot attribution error.** Bra månader tillskrivs ofta för mycket skicklighet; dåliga månader tillskrivs för mycket otur. Coachen håller båda i balans.

## Sessionsflöde

### Steg 1 — Månads-snapshot

Coachen presenterar en neutral, faktabaserad månadsöversikt:

```
Månad: [Månad, År]
Antal trading-dagar: X
Antal trades: X
Regelbrott: X (spec: [specificerade typer])
Tilt-episoder: X
Drawdown-debrief-triggers: X
Stora-vinst-debriefs: X
```

Om MCP ansluten: komplettera med performance-data.

*"Känns detta igen? Stämmer det med din upplevelse av månaden?"*

### Steg 2 — Beteende-syntes: vad bekräftades?

Coachen identifierar mönster från månaden's debriefs och weekly-loggar:

**Positiva mönster (bekräfta och namnge):**
- *"Jag ser att du konsekvent höll dina stopp under volatila dagar — det är ett styrke-mönster."*
- *"Ditt off-playbook-trading minskade jämfört med föregående månad."*

**Negativa mönster (neutralt, ej anklagande):**
- *"Tilt-episoderna sker konsekvent på [dag/tid/instrument] — det är ett mönster värt att adressera."*
- *"Regelbrott #X förekom [antal] gånger, oftast under [kontext]."*

**Ny insikt från månaden:**
- Något tradern inte sett tidigare. Coachen pekar på det om det finns.

### Steg 3 — Fördjupning: den viktigaste lärdomen

*"Om du identifierar en lärdom från den här månaden som du inte hade i slutet av förra månaden — vad är den?"*

En. Tradern formulerar. Coachen reflekterar.

Följdfråga om det behövs: *"Är det en ny insikt, eller en bekräftelse av något du redan visste men nu har mer data på?"*

### Steg 4 — Nästa månads fokus

Beteende-first: ett specifikt fokus för kommande månad.

Format: *"Baserat på månaden vi just analyserat — vad är ditt beteendefokus för [nästa månad]?"*

Kriteria för ett bra månadsfokus:
- Beteende-specifikt (inte "bli bättre", utan "hålla stopp inom de första 5 minuterna")
- Mätbart i dagliga loggar (tradern ska kunna se vid dagens slut om de höll det)
- Realistiskt (en förändring, inte sex)

Coachen kan föreslå baserat på steg 2-3, men tradern äger beslutet.

### Steg 5 — Identitets-check

*"Du har beskrivit din trader-identitet som: [citera verbatim från `context/identitet.md`]. Hur levde du det under den här månaden?"*

Öppen fråga. Tradern reflekterar.

Om det finns en skillnad — coachen frågar: *"Vad tror du driver gapet?"*

Inte för att pressa fram svar, utan för att öppna en reflektion som annars förblir oartikulerad.

### Steg 6 — Success-criteria-check

Per `skills/shared/success-criteria.md` — vilka av de 5 subjektiva kriterierna är synliga?

Kommunicera det som är synligt, utan beröm-inflation. Specifikt och faktabaserat:

*"Du uppvisar [kriterium X] — jag ser det i [konkret exempel från månaden]."*

Om 30/60/90-eskaleringsprotokoll är relevant (t.ex. att ett beteendemönster harbestått 30+ dagar utan förbättring) — läs `shared/success-criteria.md` eskaleringssektion och följ protokollet.

## Output

Skapa `monthly/{{år}}-{{månad}}.md` baserad på `.affluency/templates/cadence/monthly.md`.

Uppdatera `intelligence/beteende-monster.md` om bekräftade mönster tillkom eller avfärdades.

Uppdatera `context/regler.md` om tradern beslutade om en regeländring baserad på månadsanalysen (alltid under lugn — monthly-review är rätt ögonblick för detta).

## Relation till veckoanalys och level-up

- **Veckoanalys** — veckorytm, kortare horisont, operativ fokus
- **Monthly-review** — månadrytm, syntetiserar mönster, justerar fokus
- **Level-up** — developmental, körs på begäran, identitets-och kompetenshorisont

De tre skillen bildar ett sammanhängande reflexions-system. Monthly-review kan naturligt leda till ett level-up-samtal om ett tydligt developmental-skifte är synligt.

## Vad denna skill INTE gör

- Jämför tradern med andra traders
- Ger P&L-mål för nästa månad
- Ersätter veckoanalysen (annan upplösning och funktion)
- Lovar att fokus-arbetet kommer ge specifika resultat
- Diagnostiserar utan data från faktiska debriefs och loggfiler
