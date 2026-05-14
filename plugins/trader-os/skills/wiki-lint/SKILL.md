---
name: wiki-lint
description: >
  Use this skill to audit and clean up the trader's wiki — finding broken links, duplicate concepts, stale entries, and synthesis opportunities. Triggers include: "wiki-lint", "städa min wiki", "kolla min wiki", "wiki är rörig", "hitta mönster i min wiki". Also auto-suggests itself after 10+ new raw-ingests since last lint run.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Wiki-Lint

Strukturell kvalitetsgranskning av tradern's wiki. Hittar luckor, inkonsekvenser, och synthesis-möjligheter. **Inte ett städjobb för städandets skull — wiki-lint letar efter mönster som är redo att lyftas till en ny insikt.**

## Innan du börjar

1. Läs `wiki/index.md` — komplett fil-förteckning
2. Scanna `wiki/raw/`, `wiki/concepts/`, `wiki/entities/`, `wiki/analyses/`
3. Läs `wiki/hot.md` — aktiv diskurs
4. Kontrollera datum på senaste lint-körning om det framgår av index

## Lint-kontroller

### Check 1 — Döda raw-filer

Filer i `wiki/raw/` som:
- Är äldre än 30 dagar
- Inte länkats från någon concept- eller entity-fil
- Inte dykt upp i `wiki/hot.md`

**Åtgärd:** Fråga tradern per fil: *"Denna raw-fil från [datum] ([titel]) har inte bearbetats. Vill du: (a) bearbeta nu, (b) arkivera, (c) ta bort?"*

Ingen fil raderas utan explicit bekräftelse.

### Check 2 — Concept-filer utan "Relevans för min trading"

Om en concept-fil saknar avsnittet "Relevans för min trading" är den ett akademiskt dokument, inte ett trading-verktyg.

**Åtgärd:** Fyll i det saknade avsnittet med tradern. En mening. Varför är detta begrepp relevant specifikt för dem?

### Check 3 — Entity-filer utan egna observationer

En entity-fil som bara innehåller extern information (kopierat från källa) men inga av tradern's egna observationer är ett referat, inte ett kunskaps-verktyg.

**Åtgärd:** *"Din entity-fil för [X] innehåller bara käll-information, inga egna observationer. Har du handlat eller observerat [X]? Vad vet du om det som inte finns i källan?"*

### Check 4 — Duplicerade koncept

Två eller fler concept-filer som beskriver samma sak med olika namn.

**Åtgärd:** Föreslå sammanslagning. Tradern väljer vilket namn som ska vara det kanoniska.

### Check 5 — Brutna back-links

Concept-filer som refererar till andra concept/entity-filer som inte finns (eller har bytt namn).

**Åtgärd:** Rätta länken eller ta bort referensen.

### Check 6 — Synthesis-kandidater

**Det viktigaste checken.** Identifiera om 3+ filer i wiki pekar på samma underliggande mönster.

Sök efter:
- Samma tag förekommer i 3+ index-rader
- Samma instrument eller mönster-namn dyker upp i 3+ entity/concept-filer
- Samma Steenbarger/Douglas-princip refereras i 3+ sammanhang

Om funnet: *"Jag ser att [tema X] förekommer i [fil A], [fil B], och [fil C]. Det verkar som en synthesis-kandidat — finns det en insikt här som är mer än summan av delarna?"*

Om tradern bekräftar: initiera en ny `wiki/analyses/`-fil.

### Check 7 — hot.md-aktualitet

Kontrollera om `wiki/hot.md` innehåller rader som är äldre än 14 dagar och fortfarande relevanta.

**Åtgärd:** Fråga tradern vilka rader som fortfarande är aktiva. Rensa de som inte är det.

## Sessionsflöde

### Steg 1 — Lint-rapport

Coachen kör alla 7 checks tyst och presenterar en samlad rapport:

```
Wiki-lint rapport — {{date}}

Råfiler:         X total, Y äldre än 30 dagar utan bearbetning
Concept-luckor:  X filer saknar "Relevans för min trading"
Entity-luckor:   X filer utan egna observationer
Duplicat:        X potentiella duplicat
Brutna länkar:   X
Synthesis-kand:  X möjliga (flaggar specifika teman)
hot.md:          X rader äldre än 14 dagar
```

### Steg 2 — Prioritering

*"Av detta — vad är viktigast att adressera nu?"*

Tradern väljer. Coachen kör inte alla åtgärder i ett svep om inte tradern vill det.

Rekommenderad prioritet:
1. Synthesis-kandidater (skapar nytt värde)
2. Concept-luckor (höjer nyttan av befintlig struktur)
3. Döda raw-filer (rensning)
4. Tekniska åtgärder (brutna länkar, duplicat)

### Steg 3 — Åtgärda det valda

Per vald åtgärd: följ respektive check-protokoll ovan.

För synthesis: gå direkt till `wiki-ingest`-flödets "Wiki-analyses"-sektion.

## Output

Uppdaterade wiki-filer per åtgärdad check.

Lägg till en lint-loggpost i `wiki/index.md`:

```
## Lint-körning {{date}}
- Åtgärdat: [kort lista]
- Kvarstår: [vad som inte adresserades och varför]
- Nya analyses: [om applicable]
```

## Vad denna skill INTE gör

- Raderar filer utan tradern's explicita bekräftelse
- Skapar analyses-filer på eget initiativ (kräver tradern's syn-bekräftelse)
- Ersätter `wiki-ingest` (som hanterar nytt material)
- Granskar trading-beteendet — det är `audit`-skillens domän
