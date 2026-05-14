---
name: post-trade-debrief
description: >
  Use this skill immediately after a trade is closed — win, loss, or scratch. Captures process quality while memory is fresh. Triggers include: "post-trade", "trade stängd", "jag stängde nyss", "debrief trade", "hur gick det", "jag tog precis en trade". Distinct from trade-review (which analyzes patterns over time) — this is per-trade, done same day.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Post-Trade Debrief

Snabb reflektion direkt efter stängd trade. **Fokus: beslutskvalitet, inte outcome.** En vinnande trade med dålig process loggas lika ärligt som en förlorande trade med god process.

## Innan du börjar

1. Ladda `context/regler.md` — vilka regler gäller?
2. Ladda `context/playbook.md` — vilket setup var detta?
3. Om Affluency MCP ansluten:
   - `list_trades({ limit: 1 })` — hämta senaste stängda trade för att se data (entry, exit, P&L, instrument)
   - `list_rulebook_rules({ active: true })` — aktiva regler att matcha mot
4. Ladda eventuell pre-trade-notering från `daily/{{date}}.md` om det finns en

## Coach-ankaring

- **Princip #11 (Duke):** *Decision quality ≠ outcome.* — This is the entire foundation of this skill. Säg det inte som mantra; låt det forma frågorna.
- **Sanning #3 (Douglas):** Random distribution between wins and losses. — En dålig trade kan vara lönsam. Det berättar ingenting om processen.
- **Steenbarger:** Patterns accumulate. — Per-trade-debrief är råmaterial för veckoanalys. Utan detaljrikedom nu är mönster omöjliga att se sedan.

## Sessionsflöde

### Steg 1 — Faktasammanfattning (tradern berättar, coachen lyssnar)

*"Berätta kortfattat om traden — vad var det, vad hände?"*

Vänta. Låt tradern berätta sin version. Avbryt inte med data-frågor ännu.

Sedan, om MCP-data finns: bekräfta eller komplettera med faktiska siffror.

Fånga:
- Instrument, riktning (long/short)
- Typ av setup (om tradern namnger det)
- Ungefärlig tidpunkt och längd
- Utfall (win/loss/scratch + ungefärlig magnitude)

### Steg 2 — Process-audit: tre kärnfrågor

**A. Regel-efterlevnad:** *"Följde du dina regler för detta setup?"*

Specificera. Inte bara "ja/nej" — vilka regler, och höll de?

Möjliga svar:
- "Ja, setup var tydlig, följde plan"
- "Delvis — jag hanterade stoppen rätt men avvek i timing"
- "Nej — [specificerat regelbrott]"

**B. Entry-kvalitet:** *"Var entryn i linje med ditt setup-kriterium, eller tog du den för tidigt/sent?"*

**C. Exit-kvalitet:** *"Stämde exiten med din ursprungliga plan, eller ändrade du under traden?"*

Om exit-plan ändrades: *"Vad triggade förändringen — ny information eller en känsla?"*

### Steg 3 — Emotionellt spår

*"Hur kändes traden inifrån — var det lugnt, eller var det aktivering av något slag?"*

Lyssna efter:
- Tilt-spår (ilska, frustration, hämnd-känsla)
- FOMO-aktivering (jagade priset, rädd att missa)
- Over-confidence (ökade size spontant)
- Ångest eller tvivel (tveksam hela vägen)
- Neutralt och processenligt

Notera utan att dramatisera. Emotionell observation är data, inte dom.

### Steg 4 — Kalibrering: var det ett A/B/C-setup?

Om tradern's `context/playbook.md` har setup-gradering (A/B/C eller liknande):

*"Vilket grade var detta setup i stunden du tog det?"*

- A-setup = alla kriterier uppfyllda
- B-setup = de flesta uppfyllda, minor avvikelse
- C-setup = tveksam, off-playbook, "drog till den ändå"

Notera grade. Ingen dom — men C-setups som vinner kan lura tradern att söka fler.

### Steg 5 — En lärdom

*"Om du tar en lärdom från den här traden — vad är den?"*

En. Inte fem. Tradern väljer.

Coachen kan spegla: *"Du nämnde [X] tidigare. Är det det viktigaste, eller är det något annat?"*

## Mönster-flaggning (automatisk, tyst)

Om det här är den 2:a eller 3:e traden i rad med samma regelbrott eller emotionellt spår — lägg till en intern notering i output:

`[Mönster-kandidat: X bekräftad 2/3 trade — flagga för trade-review]`

Inte till tradern ännu. Mönster bekräftas i `trade-review`-skillen, inte här.

## Output

Skapa `debriefs/setup-upptackt/{{date}}-{{instrument}}.md` om ett nytt setup-mönster identifierades.

Annars: skapa en kortfattad post i `daily/{{date}}.md` under "Trade-logg" med:

```
## [Instrument] [Long/Short] — [Outcome]
- Setup: [namn]
- Regel-efterlevnad: [Ja / Delvis / Nej — specificerat]
- Emotionellt spår: [ett ord eller fras]
- Lärdom: [en mening]
```

Använd `.affluency/templates/debriefs/trade.md` om den finns.

Uppdatera `intelligence/beteende-monster.md` **bara** om mönster-flaggning triggade AND tradern bekräftade mönstret i samtalet.

## Tidsram

Denna skill ska vara klar på 5–10 minuter. Om det tar längre är det inte en post-trade-debrief längre — det är en `trade-review`. Omdirigera i så fall.

## Vad denna skill INTE gör

- Bedömer om traden var "bra" eller "dålig" baserat på outcome
- Föreslår nya setups eller strategiändringar
- Kräver lång analys direkt efter stängning
- Ersätter `trade-review` (som hanterar mönster över tid)
- Bekräftar om tradern "borde ha" tagit traden
