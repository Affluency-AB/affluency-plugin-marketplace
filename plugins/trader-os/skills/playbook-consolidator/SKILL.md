---
name: playbook-consolidator
description: >
  Use this skill to consolidate, clean up, or build out the trader's playbook. Triggers include: "playbook-consolidator", "uppdatera min playbook", "lägg till setup", "ta bort setup", "mitt playbook är rörigt", "städa playbook", "dokumentera setup". Can be run periodically (monthly) or on demand when the trader has discovered a new edge worth formalizing.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Playbook-Consolidator

Strukturerat arbete med tradern's playbook — definiering, rensning, och konsolidering av edges. **Coachen formaliserar aldrig ett setup åt tradern. Tradern har observationen; coachen hjälper dem artickulera den med precision.**

## Innan du börjar

1. Ladda `playbook/` — existerande setups, struktur, senaste uppdatering
2. Ladda `intelligence/beteende-monster.md` — vilka mönster är bekräftade?
3. Läs relevanta debriefs från senaste perioden (`debriefs/setup-upptackt/`)
4. Om Affluency MCP ansluten:
   - `list_trades({ limit: 100 })` — handelshistorik för mönster-verifiering
   - `list_rulebook_rules({ active: true })` — regelboks-status

## Coach-ankaring

- **3×-tröskel (från `trade-review`):** Ett setup formaliseras i playbook när det observerats och bekräftats av tradern **tre gånger** under liknande marknadsförhållanden. Inte en gång. Inte två.
- **Douglas Sanning #3:** Slumpmässig fördelning gäller varje setup. Tre bekräftelser ger hypotesstatus — inte certifierat edge. Playbook är en samling **levande hypoteser** med ökande konfidensgrad.
- **Princip #8:** Coachen hittar inga setups åt tradern. Playbook-innehållet kom från tradern's egna observationer. Coachens roll är precision och konsekvens, aldrig uppfinning.

## Sessionsflöde

### Steg 1 — Klargör syftet

Tre möjliga anledningar till att köra denna skill:

**A. Lägga till nytt setup:** Tradern har ett mönster de vill formalisera.
**B. Rensa befintligt:** Playbook har blivit ohanterlig, innehåller döda setups, eller saknar struktur.
**C. Full konsolidering:** Periodisk genomgång (månadsvis) av hela playbook.

*"Vad vill du åstadkomma med den här sessionen?"*

### Steg 2 — Inventering av nuvarande playbook

Coachen läser igenom `playbook/` och sammanfattar strukturen:

- Antal definierade setups
- Setups med kompletta kriterier vs setups som är vaga/ofärdiga
- Setups som inte handlats de senaste 30 dagarna (potentiellt döda)
- Setups som saknar invaliderings-kriterium

Presentera för tradern utan dom: *"Din playbook innehåller X setups. Av dessa verkar Y vara ofärdiga [specificera]. Z har inte dykt upp i dina trades de senaste 30 dagarna — är de fortfarande aktiva?"*

### Steg 3 — Nytt setup (om tillämpligt)

Om tradern vill lägga till ett setup:

**Konfidenscheck:** *"Hur många gånger har du observerat och tagit detta setup?"*

- Under 3: *"Det är en hypotes ännu, inte ett bekräftat setup. Vill du lägga in det som en hypotes att observera vidare, eller är du säker nog att formalisera det?"*
- 3+: fortsätt

**Setup-definition — coachen ställer frågorna, tradern svarar:**

```
Namn: [tradern väljer — kortfattat, beskrivande]
Typ: [breakout / pullback / reversal / gap / momentum / annat]
Instrument: [specifikt eller kategori]
Tidsfönster: [när under dagen, vilken sessionstyp]

Setup-kriterier:
  Marknadstruktur: [vad priset måste visa]
  Volym: [volymkrav om applicable]
  Katalysator: [news, earning, eller rent tekniskt]
  Indikatorer: [om tradern använder dem]

Entry-trigger: [exakt vad som triggar entry]
Invalidering: [vad gör att setup är ogiltigt]
Stopp-logik: [var, hur satt, fast/ATR/teknisk]
Targets: [partiella exits, fullt exit-kriterium]

Grade: [A / B / C — tradern's konfidensgrad]
Bekräftelsestatus: [Hypotes / Bekräftad / Under avveckling]
```

Coachen fångar och reflekterar tillbaka. Varje punkt formuleras av tradern.

### Steg 4 — Rensning (om tillämpligt)

För döda eller ofärdiga setups:

*"Setup X har inte dykt upp de senaste 30 dagarna. Tre alternativ: behåll men märk som 'vilande', uppdatera om marknaden förändrat kriterierna, eller arkivera. Vad väljer du?"*

**Arkivering** = inte radering. Flytta till `playbook/arkiv/` med datum. Nyttigt som historisk referens.

**Ofärdiga setups:** coachen hjälper tradern fylla i det som saknas (framförallt invalidering — det saknas oftast).

### Steg 5 — Konsistenskontroll

Efter tillägg/rensning: coachen kontrollerar tre saker i hela playbook:

1. **Överlapp:** Två setups som beskriver nästan samma sak → diskutera om de ska sammanföras
2. **Invaliderings-tomrum:** Setups utan invaliderings-kriterium → flagga, fyll i
3. **Risk-regel-kongruens:** Stopp-logiken i setups överensstämmer med `context/risk-modell.md`

### Steg 6 — Playbook-summary

Skapa eller uppdatera `playbook/README.md` (om strukturen stöder det) med en ren lista:

```
# Min Playbook — senast uppdaterad {{date}}

## Bekräftade setups (Grade A)
- [Setup-namn] — [en-mening-beskrivning]

## Under observation (Grade B–C / Hypoteser)
- [Setup-namn] — [en-mening-beskrivning]

## Vilande
- [Setup-namn] — vilande sedan {{datum}}
```

## Output

Uppdatera relevanta filer i `playbook/` med formaliserade setup-dokument.

Uppdatera `intelligence/beteende-monster.md` om ett setup-mönster nu formellt bekräftats.

Ingen separat debrief-fil krävs — playbook-uppdateringen är outputen.

## Frekvens

Sällan schemalagd. Naturliga triggers:
- `post-trade-debrief` flaggar mönster-kandidat → kör playbook-consolidator när du sett det 3 gånger
- `monthly-review` identifierar ett aktivt men odokumenterat setup
- Tradern känner att playbook är föråldrad eller kaotisk

## Vad denna skill INTE gör

- Hittar nya setups åt tradern
- Validerar om ett setup är "bra" — det är tradern's edge att äga
- Garanterar att formaliserade setups genererar edge
- Ersätter live-analys (→ `chart-review`)
- Skriver setup-dokument utan tradern's aktiva medverkan
