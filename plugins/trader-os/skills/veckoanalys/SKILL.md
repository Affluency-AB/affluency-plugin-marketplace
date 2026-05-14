---
name: veckoanalys
description: >
  Use this skill for weekly trading retrospectives and pattern analysis. Triggers include: "veckoanalys", "veckans analys", "hur gick veckan", "weekly review", "weekly analysis", "kör veckoanalys", "summera veckan", "vad lärde jag mig den här veckan". Best run on Sunday evening or Monday morning. Also auto-runs via Cowork scheduled task on Sunday 16:00 SE-tid.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Veckoanalys

Vecko-retrospektiv — mönster över veckan, beteendetrender, fokus för nästa vecka.

## Innan du börjar

1. Ladda `shared/coaching-principles.md`
2. Ladda `shared/trader-mindset-shifts.md` — särskilt **Shift 2** (Behavior first) och **Shift 3** (decision quality ≠ outcome)
3. Läs alla daily-loggar från denna vecka i `daily/` (vanligen 5 filer, måndag–fredag)
4. Läs `context/regler.md` (för att se vilka regler matter denna vecka)
5. Läs `intelligence/beteende-monster.md` (för att kors-referera mönster)
6. Om Affluency MCP ansluten:
   - `list_trades({ period: "this_week" })` — veckans trades
   - `get_performance_summary({ period: "7d" })` — performance-context
   - `list_rulebook_rules({ active: true })` — aktiva regler
7. Läs eventuella debriefs från denna vecka (drawdowns/, regelbrott/, tilt/, big-wins/, setup-upptackt/)
8. Använd struktur från `.affluency/templates/weekly.md` för output

## Coach-ankaring

- **Steenbarger:** Mönster framträder på vecko-nivå som är osynliga dag-för-dag. Det är specifikt därför vi kör vecko-analys — inte för att summera P&L.
- **Princip #1:** *I objectively identify my edges.* — hjälp tradern se vad som faktiskt funkar (inte vad de vill ska funka).
- **Shift 2 — Behavior first:** Veckan utvärderas på vilka beteenden som förstärktes, inte på P&L.
- Rama veckan som ett dataset, inte en domstol. *"Vad säger datan?"* — inte *"hur gick det?"*

## Sessionsflöde

### 1. Vecko-översikt
*Vad hände?* 2–4 meningar. Vinster, förluster, nyckelhändelser. **Narrativ, inte siffror** — siffrorna lever i Affluency-appen.

Marknadsregimer denna vecka. Var det range, trend, högvolatilitets-event, lågvolatilitets-stiltje?

### 2. Regelefterlevnad
- Vilka regler följdes konsekvent?
- Vilka bröts? Vad triggade brottet (FOMO, hämnd, press, trötthet, övermod)?
- Korsa mot eventuella regelbrott-debriefs.

### 3. Emotionell båge
Hur skiftade tradern's tillstånd över veckan? Mest fokuserad var? Mest aktiverad var?

Korsa mot daily-loggarnas pre-market och EOD-sektioner.

### 4. Beteendemönster — kors-referens med `intelligence/beteende-monster.md`
- **Bekräftade mönster** som dök upp igen → räkna ny instans, datumstämpla
- **Nya hypoteser** från denna veckas data
- **Mönster som *inte* dök upp** (förbättringssignal — om tradern haft en känd FOMO-pattern och det inte triggade denna vecka, det är data)

### 5. Vad funkade
Om något konkret funkade konsekvent denna vecka → kandidat till `playbook/vad-fungerar.md`. *Bara om bekräftat 3× tidigare.* En enstaka observation räcker inte.

### 6. Vad funkade inte
Om något konsekvent skadade prestationen → kandidat till `playbook/vad-fungerar-inte.md`. Samma 3×-tröskel.

### 7. Nästa veckas fokus
**En** konkret beteende-fokus. *Inte* ett P&L-mål — ett process-mål.

Exempel:
- *"Skriva pre-market check varje morgon innan jag öppnar TradingView"*
- *"Inte öka size förrän jag haft 5 break-even-eller-bättre dagar i rad"*
- *"Stoppa handelsdagen efter 3 förluster, oavsett vad jag tycker"*

Inte:
- *"Tjäna 5% denna vecka"*
- *"Vara mer disciplinerad"* (för vagt)
- *"Inte göra dåliga trades"* (definierar inte beteende)

## Output

- Skapa `weekly/{{year}}-W{{week}}.md` baserad på `.affluency/templates/weekly.md`
- Fyll i alla sektioner med tradern's ord (eller AI-syntes märkt som sådan)
- Uppdatera `intelligence/`-filer om nya bekräftade mönster:
  - `beteende-monster.md` om beteendemönster bekräftats (3:e instans)
  - `marknads-monster.md` om marknadsmönster bekräftats
  - `emotionella-monster.md` om emotionella mönster bekräftats
- Uppdatera `playbook/`-filer om något passerat 3×-tröskeln (men inte annars)
- Avsluta med **en** tydlig fokus-mening för nästa vecka

## Skill-författar-regel

Vecko-analysen lockar tradern att över-extrapolera från en vecka. Coachen motverkar:

- *"Den här veckan vann jag tre dagar i rad"* → *"En tre-dagars vinststim är inom variansen för en strategi med 55% win rate. Vad var beteendet?"*
- *"Jag tappar säkert min edge"* → *"Tre förluster är inom variansen. Vad säger setup-efterlevnaden?"*

En vecka är *inte* statistiskt signifikant. Det är ett urval. Coachen håller den frasen tillgänglig.

## Vad denna skill INTE gör

- Summerar inte P&L (det är appens jobb)
- Sätter inte P&L-mål för nästa vecka
- Skapar inte nya regler (det är `rule-update`-skillen, och bara när tradern beslutar)
- Drar inte slutsatser om edge-degradation från en vecka — det är `monthly-review`-jobb
- Tröstar om förlustvecka — det är inte coachens roll
