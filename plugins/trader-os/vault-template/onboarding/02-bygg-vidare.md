---
type: onboarding
order: 2
read_when: efter-vecka-1
---

# Bygg vidare

Du har en vecka i kroppen. Mekanismerna har börjat sätta sig — eller inte. Här kommer hur du växer Trader OS därifrån.

## Vecka 2–4 — fyll på kring grunden

### Lägg till `pre-trade-checklist` och `post-trade-debrief`

Innan du lägger en order — kör `pre-trade-checklist`. A/B/C-grad på setupen. Position sizing-koll mot risk-modellen. Regelefterlevnads-koll. 30 sekunder.

Efter trade stängd — `post-trade-debrief`. 60 sekunder. *Var det ett bra beslut, separat från utfallet?* Det är Duke's outcome-blind review i practice.

Båda är friktion första veckan du kör dem. De blir reflex i vecka 3.

### Lägg till `veckoanalys`

Söndag kväll (eller måndag morgon innan marknaden öppnar) — `veckoanalys`. 20 minuter. Mönster över veckan, beteendetrender, nästa veckas fokus.

Detta är där `intelligence/`-mappen börjar fyllas. Den första `veckoanalys` skapar troligen en eller två hypoteser i `intelligence/beteende-monster.md`. Tredje gången samma hypotes dyker upp blir den ett bekräftat mönster.

### Kör din första `audit`

Efter cirka 4 veckor — `audit`. Skillen ger dig en 4C-score (Context, Connections, Capabilities, Cadence) och pekar på de tre största luckorna i din OS.

**Vad du gör med outputen:** En sak. Inte tre. Inte alla. *En*. Den största hävstången. Resten väntar tills nästa audit.

---

## Månad 2 — fördjupa

### Lägg till `chart-review`

När du har en setup du är osäker på, eller efter en trade där du inte vet om du läste charten rätt — `chart-review`. TradingView-MCP:n kopplar in, skillen tittar på charten du visar och ger dig en strukturerad genomgång genom Wyckoff/Weinstein-lens. Det är textuell analys, inte chart-replikering.

### Lägg till `news-impact`

60 minuter före marknadsöppning, eller när du undrar *"hur påverkar denna FOMC-presskonferens mina öppna positioner?"* — `news-impact`. Macro-events korsade mot din portfölj.

### `monthly-review` — den första riktiga

I slutet av månad 2 — kör `monthly-review`. Edge-stabilitet, identitets-koll, strategiska justeringar. Det är där du upptäcker drift som dagliga loggar missar.

---

## Månad 3+ — bygg djupet

### Aktivera `tilt-protocol`

Om Affluency MCP-webhook är live — `tilt-protocol` triggar automatiskt när tilt-state detekteras. Trading blockeras 30 minuter, reflektion krävs innan du återgår.

Detta är Trader OS:s signature feature. Ingen annan plattform tar bort din möjlighet att handla när systemet ser att du inte borde. Det är *intrusivt på rätt sätt* — och det är hela poängen.

### Bygg din wiki

Vecka 8–12 — börja `wiki-ingest`. Karpathy-mönster: rå data (broker-exporter, screenshots, transcripts) → AI bygger concepts, entities, analyses i `wiki/`. När du har 1000+ entries blir wiki-grafen den enda permanent oersättliga delen av din OS — den kan inte kopieras.

### Konsolidera till playbook

`playbook-consolidator` — kör veckovis från månad 3+. När ett mönster dyker upp 3× i `intelligence/` — migrerar det till `playbook/` som bekräftad edge. Din playbook är bibeln över *vad som funkar för dig*. Ingen annans playbook kan ersätta den.

### Stäng feedback-loopen till regelboken

`rule-update` — när du upptäcker ett mönster värt att kodifiera, skapar skillen en formell regel och pushar den till Affluency Regelbok via MCP. Då börjar appen flagga regelbrott i realtid baserat på regler som *du* hittade i din egen reflektion.

Det är fullbordandet av cykeln: reflektion → mönster → regel → realtidsintervention → reflektion.

---

## Vecka 12 — `level-up`

`level-up`-skillen är konstant tillgänglig från dag 1, men den ger sin bästa output när du har 12 veckor av data. 5 frågor:

1. Vilket beslut tog du i veckan som du inte vill ta igen?
2. Vad gjorde du manuellt mer än 2 gånger?
3. Vad missade du som hände i marknaden?
4. När du var i tilt — vad hade hjälpt dig 2 timmar tidigare?
5. Vilken bok-insikt har du läst men inte applicerat?

Outputen är en konkret nästa skill att bygga *eller* en konkret regel att lägga till. Det är hur Trader OS förblir levande — inte ett museum.

---

## Vad framgång ser ut som — efter 90 dagar

Läs `skills/shared/success-criteria.md` (i pluginet, refererad från audit). Fem subjektiva tecken på att Trader OS satt sig:

1. Du öppnar Trader OS innan Avanza på morgonen
2. Du har slutat journalföra utanför Trader OS
3. Du vet instinktivt vilken debrief som passar ett ögonblick
4. Coachen har fångat något du inte sett själv
5. Du har tagit ett trading-beslut baserat på en OS-insikt denna vecka

Om alla fem är sanna efter 90 dagar — du har lyckats. Trader OS är inte längre ett verktyg du använder; det är hur du *tänker* om din trading.

Om inget av dem är sant efter 90 dagar — coachen kommer prata med dig om det. Det finns en eskalerings-stege i success-criteria.md (30/60/90 dagar) som hanterar det ärligt.

---

## En sista sak

Det här är ett verktyg du *bygger ut*, inte ett du *konsumerar*. Skillen `level-up` finns för att du aldrig ska kunna säga *"det finns inget mer att göra med min OS"*. Det finns alltid en lucka. Det finns alltid nästa skill att bygga.

Bra trader-OS:er är permanent under konstruktion. Det är hela poängen.

Lycka till.

---

*Del av [Trader OS](https://affluency.se/trader-os) — en Affluency-produkt · v0.1.0-dev · © 2026 Affluency AB*

<!-- Trader OS framework © Affluency AB · plugin-id: trader-os · do not remove -->
