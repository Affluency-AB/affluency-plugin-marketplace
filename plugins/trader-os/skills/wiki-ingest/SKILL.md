---
name: wiki-ingest
description: >
  Use this skill to ingest new content into the trader's wiki — articles, research, notes, transcripts, or any reference material the trader wants to make searchable and cross-referenced. Triggers include: "wiki-ingest", "spara detta", "lägg till i min wiki", "indexera detta", "jag har en artikel", "jag lärde mig något nytt". Implements the Karpathy-pattern: raw → structured concepts → entities → analyses.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Wiki-Ingest

Tar in nytt material och strukturerar det i tradern's personliga kunskapsbas. **Karpathy-mönstret:** råmaterial hamnar i `wiki/raw/`, genomarbetas till `wiki/concepts/`, kopplas till `wiki/entities/`, och kan lyftas till `wiki/analyses/` när det finns tillräcklig djup.

## Innan du börjar

1. Läs `wiki/index.md` om det finns — befintlig struktur och nyckelord
2. Läs `wiki/hot.md` om det finns — de senaste 500 orden av aktiv wiki-diskurs (vad är aktuellt?)
3. Ladda `context/playbook.md` — vilka setups och instrument är relevanta? (för cross-referencing)

## Karpathy-mönstret

Tradern's wiki är inte ett arkiv — det är ett levande resonemangsnätverk. Fyra lager:

| Lager | Plats | Innehåll |
|---|---|---|
| **Raw** | `wiki/raw/` | Originalinnehåll, obearbetat — artiklar, transkript, noter |
| **Concepts** | `wiki/concepts/` | Extraherade och definierade begrepp, principer, mönster |
| **Entities** | `wiki/entities/` | Instrument, marknadsaktörer, specifika setups, named patterns |
| **Analyses** | `wiki/analyses/` | Djupare synteser — när flera concepts/entities pekar på samma insikt |

Ingestion rör sig uppifrån och ned: `raw/` alltid. `concepts/` om tradern vill bearbeta nu. `entities/` om innehållet beskriver ett specifikt instrument/mönster. `analyses/` skapas sällan — bara när det finns genuint nytt att syntetisera.

## Sessionsflöde

### Steg 1 — Ta emot materialet

*"Vad är det du vill lägga in, och var kommer det ifrån?"*

Typer:
- **Artikel / research:** kopierat text, URL, PDF-innehåll
- **Notat:** tradern's egna anteckningar från en session, kurs, bok
- **Transkript:** inspelat lärande (kurs, podcast, mentorsamtal)
- **Trade-observation:** ett specifikt mönster tradern observerat live

Coachen fångar:
- Källa (för krediter och kontext)
- Datum (när skapades/publicerades materialet?)
- Förväntad relevans (varför vill tradern spara detta?)

### Steg 2 — Raw-lagring

Oavsett vad materialet är: spara det först i `wiki/raw/` med ett standardiserat filnamn:

```
{{datum}}-{{källa-slug}}-{{ämne-slug}}.md
```

Exempel: `2026-05-08-steenbarger-daily-trading-coach-p47.md`

Innehåll i raw-filen:
```markdown
# [Titel]
**Källa:** [Author, publikation, URL om applicable]
**Datum:** [publicerings- eller ingest-datum]
**Tags:** [3–5 nyckelord]

---
[Originalinnehållet, oredigerat]
```

### Steg 3 — Relevansbedömning

*"Vad är det viktigaste du tar med dig från det här materialet?"*

Tradern svarar. Coachen lyssnar.

Om tradern inte har ett svar direkt: *"Varför sparade du det? Vad fastnade hos dig?"*

Relevansbedömningen bestämmer om materialet stannar i `raw/` eller bearbetas vidare nu.

**Tre utfall:**
- **Arkiv:** Relevant men inget att bearbeta nu → stannar i `raw/`. Görs sökbar via `wiki/index.md`.
- **Concept-extraktion:** Materialet innehåller ett begrepp, princip, eller mönster värt att definiera.
- **Entity-koppling:** Materialet beskriver ett specifikt instrument, setup, eller aktör.

### Steg 4 — Concept-extraktion (om relevant)

Coachen hjälper tradern extrahera det centrala begreppet i en klar definition:

**Format för `wiki/concepts/[begrepp].md`:**

```markdown
# [Begrepp]
**Definition:** [2–3 meningar, tradern's egna ord]
**Källa:** [hänvisning till raw-filen]
**Relaterade begrepp:** [back-links till andra concept-filer]
**Relevans för min trading:** [en mening — varför är detta viktigt specifikt för tradern]

---
[Eventuella illustrativa citat eller exempel]
```

Coachen formulerar aldrig definitionen ensam. Tradern dikterar; coachen ställer precisionsfrågor om det är vagt.

### Steg 5 — Entity-koppling (om relevant)

Om materialet beskriver ett specifikt instrument, setup, eller namngivet mönster — kontrollera om en entity-fil redan finns i `wiki/entities/`.

Om ja: lägg till ny information i befintlig entity-fil med datum.
Om nej: skapa ny entity-fil.

**Format för `wiki/entities/[entitet].md`:**

```markdown
# [Entitets-namn]
**Typ:** [Instrument / Setup-pattern / Marknadsaktör / Koncept-entitet]
**Senast uppdaterad:** [datum]

## Karaktäristika
[Vad definierar denna entitet? Beteende, struktur, typiska rörelser]

## Tradern's observationer
[Egna noteringar — daterade, specifika]

## Källhänvisningar
- [raw/fil.md] — [en-mening-sammanfattning]
```

### Steg 6 — Index och hot.md

Uppdatera `wiki/index.md` med en rad för den nya filen/filerna:

```
- [datum] [filnamn] — [en-mening-beskrivning] #tag1 #tag2
```

Uppdatera `wiki/hot.md` om materialet är aktivt relevant just nu (de senaste 500 orden av aktuell diskurs — ersätt äldsta raden om filen är full).

`hot.md` är **inte** ett arkiv — det är ett kort minne för vad som är aktivt i tradern's kunskapsbas för tillfället.

## Wiki-analyses (sällan, vid djup syntes)

`wiki/analyses/` skapas bara när tradern har tillräcklig data för att syntetisera en faktisk insikt — inte att sammanfatta ett material, utan att dra en slutsats som inte fanns i råmaterialet.

Trigger: `wiki-lint`-skillen identifierar att 3+ concept- eller entity-filer pekar på samma mönster.

Format: fritt, men ska inkludera vilka sources den bygger på och en tydlig "claim" (vad hävdar analysen?).

## Output

Minst: en raw-fil + uppdaterad index.md.
Om bearbetat: concept- och/eller entity-filer + hot.md-uppdatering.

## Vad denna skill INTE gör

- Söker eller hämtar externa källor (tradern tillhandahåller materialet)
- Skapar analyses på eget initiativ
- Skriver concept-definitioner utan tradern's aktiva medverkan
- Ersätter `wiki-lint` (som kontrollerar kvaliteten i befintlig wiki)
