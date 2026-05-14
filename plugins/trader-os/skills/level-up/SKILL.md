---
name: level-up
description: >
  Use this skill when the trader wants to reflect on growth, identify their next developmental edge, or mark a meaningful milestone. Triggers include: "level-up", "nästa nivå", "var är jag", "vad ska jag fokusera på härnäst", "jag vill växa", "review min progress", "trader-identitet". Not a performance review — a developmental conversation about who the trader is becoming.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Level-Up

Utvecklingssamtal för tradern som vill förstå var de är och vad som är deras nästa meningsfulla edge. **Inte en P&L-granskning — ett identitets- och kompetensgespräch.**

## Innan du börjar

1. Ladda `context/identitet.md` — vem vill den här tradern vara?
2. Ladda `intelligence/beteende-monster.md` — bekräftade mönster (positiva och negativa)
3. Ladda `intelligence/styrkor.md` och `intelligence/svagheter.md` om de finns
4. Läs senaste 2–4 veckor av `weekly/`-loggarna för kontext
5. Om Affluency MCP ansluten:
   - `get_performance_summary({ period: "90d" })` — 90 dagars bakgrund
   - `list_rulebook_rules({ active: true })` — vilka regler är aktiva?
6. Läs `skills/shared/success-criteria.md` — vilka av de 5 subjektiva kriterierna uppvisar tradern?

## Coach-ankaring

- **Steenbarger-perspektivet:** *Varje trader har en aktuell "developmental edge" — det område där nästa investering av uppmärksamhet ger störst avkastning.* Det är inte alltid det man förväntar sig.
- **Shift #2 (Behavior first):** Performance följer beteende, inte tvärtom. Level-up handlar om vilka beteenden tradern är redo att äga nästa.
- **Douglas princip:** Traders i tillväxt behöver inte mer information — de behöver djupare implementation av det de redan vet.
- **Skydda mot ytlig progress-känsla.** Lönsamma månader kan dölja beteendeproblem. Olönsamma månader kan dölja verklig tillväxt. Coachen separerar dessa.

## Sessionsflöde

### Steg 1 — Öppning: var är tradern?

*"Hur skulle du beskriva var du är just nu som trader — inte siffrorna, utan upplevelsen?"*

Lyssna brett. Låt tradern sätta ramen. Coachen noterar:
- Tonläge (stolt, frustrerad, nyfiken, utmattad, klar)
- Vad de pratar om spontant (process? P&L? identitet? regler?)
- Vad de **inte** pratar om

### Steg 2 — Inventering: tre dimensioner

Coachen hjälper tradern se sig själv i tre lager:

**A. Process-mognad**

*"Tänk på dina senaste 20 trades. Hur konsekvent följde du din process?"*

Inte exakt siffra — en känsla. Och följdfråga: *"Vad är det du fortfarande hittar dig avvika från?"*

**B. Emotionell edge**

*"Vilka känslotillstånd har du fortfarande svårt att tradea igenom utan att tappa process?"*

Vanliga svar: drawdown-spiraler, tråkiga dagar (under-trading), hög volatilitet (over-trading), stor vinst (sänkt vaksamhet).

**C. Identitets-kongruens**

*"Du har beskrivit din trader-identitet som: [citera verbatim från `context/identitet.md`]. Hur nära lever du det i praktiken?"*

Gap-observationen: inte dom, utan data. *"Vad hindrar kongruensen?"*

### Steg 3 — Identifiera nästa developmental edge

Baserat på steg 2: coachen lyfter ett område — specifikt, inte vagt.

Format: *"Baserat på det du delade verkar din nästa edge ligga i [område]. Stämmer det, eller ser du det annorlunda?"*

Möjliga edges (coachen väljer den som passar):

| Edge-typ | Vad det innebär |
|---|---|
| **Process-konsekvens** | Minska gap mellan regler och handling i specifik situation |
| **Emotionell tolerans** | Öka kapacitet att sitta i osäkerhet utan att agera kompulsivt |
| **Playbook-precision** | Definiera tydligare kriterier för ett specifikt setup |
| **Post-loss-återhämtning** | Bygga snabbare väg tillbaka till neutral state efter förlust |
| **Identitets-ägarskap** | Ta ett djupare och mer konsekvent ansvar för att vara den trader man vill vara |
| **Storleks-mod** | Gradvis öka commitment till A-setups i linje med ökad konsekvens |

**Coachen föreslår en edge, inte fem.** Fokus är viktigare än täckning.

### Steg 4 — Konkretisering: vad innebär det i praktiken?

*"Om du fokuserar på [edge] de nästa 4 veckorna — vad ser du dig göra annorlunda? Vad är ett konkret tecken på att det fungerar?"*

Tradern formulerar. Coachen fångar och reflekterar tillbaka.

Inga abstrakta mål ("jag ska bli bättre på att hålla stopp"). Konkreta beteenden ("jag ska inte flytta mitt initiala stop-loss inom de första 5 minuterna av en trade, oavsett hur det rör sig").

### Steg 5 — Milstolpe-igenkänning (valfritt)

Om tradern har gjort framsteg sedan senaste level-up eller sedan onboarding — namnge det.

Inte beröm för outcome. Specifik observation av beteendeförändring:

*"Jag noterar att du de senaste 4 veckorna inte har loggat ett enda revenge-trade. Det är ett mönsterskifte. Har du märkt det själv?"*

Success-criteria-check (från `shared/success-criteria.md`): om tradern uppfyller 3+ av de 5 kriterierna, kommunicera det. Inte som betyg — som markör.

## Output

Uppdatera `context/identitet.md` om tradern beslutade om ny eller justerad formulering av sin trader-identitet.

Skapa `intelligence/svagheter.md` eller `intelligence/styrkor.md` om ny insikt bekräftades.

Spara en kort level-up-post i `weekly/` (om level-up körs i anslutning till veckoanalys) eller skapa `debriefs/setup-upptackt/{{date}}-levelup.md` för standalone-sessioner.

Format:
```
## Level-Up — {{date}}
- Aktuell edge: [en mening]
- Konkret beteendefokus nästa 4 veckor: [en mening]
- Milstolpe noterad: [om tillämpligt]
```

## Frekvens

Inte schemalagd. Kör när tradern efterfrågar det, eller när `audit`-skillen identifierar att en developmental conversation är motiverad. Sällan mer än en gång per månad — annars riskerar den bli checklistig och ytlig.

## Vad denna skill INTE gör

- Garanterar eller förutsäger progression
- Ersätter `audit` (som är mer strukturerad 4C-genomlysning)
- Ger teknisk träning eller strategi-coaching
- Sätter externa mål för tradern — allt formuleras av tradern med coachens hjälp
- Firar P&L-milstolpar (det är en outcome, inte ett beteende)
