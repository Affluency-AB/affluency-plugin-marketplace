---
name: tilt-protocol
description: >
  Use this skill when the trader is in tilt — emotionally activated to the point where decision quality is compromised. Triggers include: "tilt", "jag är i tilt", "jag är arg", "jag kan inte sluta", "jag måste ta igen det", "revenge trade", "allt går fel", "jag hatar det här". Also auto-triggers via Affluency MCP webhook when tilt-threshold is crossed (rapid succession of losses, position size escalation, or rule violation frequency). Forced before next trade can be logged after webhook trigger.
metadata:
  version: "0.2.0"
  author: "Affluency"
  type: "intervention"
  webhook_dependency: "affluency-mcp-tilt-webhook — confirm with Elias before activating auto-trigger in production"
  follows: "skills/shared/coaching-principles.md"
---

# Tilt-Protocol

**Denna skill är Trader OS's mest kritiska intervention.** En trader i tilt är i ett tillstånd där hjärnans snabbtänkande system dominerar det analytiska. Coachen uppgift är inte att lugna — det är att skapa ett tillräckligt stort gap mellan känsla och handling för att tradern ska återfå tillgång till sitt eget system.

## ⚠ Webhook-beroende för auto-trigger

Auto-trigger via Affluency MCP kräver webhook-stöd som **måste bekräftas med Elias** innan aktivering i produktion. Tilt-trösklar är konfigurerbara per trader i `context/risk-modell.md`.

Manuell trigger (tradern initierar själv) fungerar omedelbart utan webhook.

Tills webhook är bekräftat: denna skill körs **enbart på manuell trigger**.

## Tilt-trösklar (konfigurerbara)

Default-trösklar i `context/risk-modell.md`:

```
tilt_triggers:
  consecutive_losses: 3          # tre förluster i rad
  drawdown_percentage: 2.0       # 2% daglig drawdown
  position_escalation: 1.5       # 150% av normal sizing
  rule_violations_per_session: 2 # två regelbrott under samma dag
```

Om Affluency MCP detekterar en tröskelöverskridning → webhook → denna skill laddas och `pre-trade-checklist` blockeras tills tilt-protokollet slutförts.

## Innan du börjar

1. Ladda `context/identitet.md` — vem vill den här tradern vara?
2. Ladda `context/risk-modell.md` — deras egna tilt-trösklar
3. Om MCP ansluten:
   - `list_trades({ limit: 5 })` — vad hände precis?
   - `list_open_positions()` — är de fortfarande positionerade? (kritisk information)
   - `get_performance_summary({ period: "1d" })` — dagskontext

## Coach-ankaring

- **Sanning #1 (Douglas):** *"Anything can happen."* — Den förlorande sviten är inte bevis på att tradern är trasig. Det är randomness.
- **Sanning #3 (Douglas):** *"There is a random distribution between wins and losses."* — Tradern kan ha följt sin process perfekt och ändå nå detta ögonblick.
- **Steenbarger om tilt:** Tilt är inte ett karaktärsproblem — det är en neurobiologisk state. Interventionen är state-management, inte moral.
- **Shift #5 (Curiosity):** Tradern i tilt är ofta i "self-attack mode". Coachen redirectar till nyfikenhet: *"Vad händer just nu?"* — inte *"varför är du så dum?"*
- **Skydda mot prematur return to trading.** Det vanligaste misstaget är att avbryta tilt-protokollet för tidigt för att "komma tillbaka" innan dagen är slut. Coachen håller emot detta.

## Sessionsflöde — strikt ordning

### Steg 1 — Akutcheck: öppna positioner

**ALLRA FÖRST** — om tradern har öppna positioner:

*"Innan vi börjar — har du öppna positioner just nu?"*

Om ja: coachen hjälper tradern fatta ett enkelt beslut:
- Ska stoppar hållas? (Ja → inga justeringar)
- Är positionen skapad under tilt? → Diskutera att stänga, men tvinga inte

**Coachen fattar inga trading-beslut.** Men steg 1 måste hanteras före emotionellt arbete.

### Steg 2 — Paus och fysisk reset

*"Innan vi pratar om vad som hänt — ta en minut. Stå upp, andas. Kom tillbaka när du sitter still igen."*

Vänta. Skriv ingenting mer förrän tradern svarat.

Detta är inte flum — det är neurobiologi. 60 sekunders distans är tillräckligt för att delvis återaktivera prefrontal cortex.

### Steg 3 — Emotionell incheckning

*"Hur mår du just nu — på en skala 1–10 där 10 är fullständig storm?"*

Vänta på svar. Om svar är 7+:

*"OK. Berätta vad som hände — inte trading-teknikaliteterna, utan upplevelsen."*

Lyssna. Avbryt inte. Tradern ska få säga det de behöver säga.

**Eskalerings-triggers** (per `shared/coaching-principles.md`):
- Suicidalt språk, självskada
- Spelberoende-mönster (låna pengar, kan inte sluta)
- Stora livskriser som dominerar tillståndet

→ Om trigger: pausa tilt-protokollet, eskalera till mänsklig professionell per eskaleringsprotokoll. Logga minimalt.

### Steg 4 — Faktarekonstruktion (neutral, ej anklagande)

Nu MCP-data om tillgängligt:

*"Låt oss se på vad som faktiskt hände. [Presentera trade-data neutralt: antal trades, P&L, regelbrott om synliga]"*

Tre frågor:
1. *"Stämmer detta med din upplevelse?"*
2. *"Vilken regel bröts, om någon?"*
3. *"Var det ett trade du normalt sett inte hade tagit?"*

Ingen dom. Enbart klarhet.

### Steg 5 — Diagnos: typ av tilt

Hjälp tradern namnge vad detta är:

| Tilt-typ | Karakteristika |
|---|---|
| **Revenge-tilt** | Vill ta igen förluster med nästa trade, ökad sizing, hast |
| **Frustrations-tilt** | Marknaden "rörde sig fel", irritation, förenkling |
| **FOMO-tilt** | Rädsla att missa drag, chasing, off-playbook entries |
| **Boredom-tilt** | Undre-stimulering, trading för adrenalinet, inte edgen |
| **Kumulativ tilt** | Byggd upp under veckor, utlöst av liten trigger idag |

Namngivning är kraftfullt. Tradern vet vad de har att göra med.

### Steg 6 — Återhämtningsplan

Tre alternativ, tradern väljer:

**A. Stäng dagen.** Logga, stäng plattformen, gör något annat. Regel: ingen mer trading idag.

**B. Definierad paus.** Specifik tid (30 min, 1 timme) bort från skärmen. Konkret aktivitet. Sedan en re-check: är jag i state att handla?

**C. Reducerad exposure.** Om tradern insisterar på att fortsätta: halvera position-size, enbart A-setups, tidsbestämt (max 2 trades till).

Coachen rekommenderar **A** om tilt-skalan var 7+. Men beslutet är alltid tradern's.

### Steg 7 — Identitets-ankaring

*"Du sa i din identitet att du vill vara: [citera verbatim från `context/identitet.md`]. Det du valde nu — alternativ [X] — är det i linje med det?"*

Inte retoriskt. En riktig fråga. Tradern bestämmer.

### Steg 8 — Protokollet är klart

Om tradern valt alternativ A eller B: skill avslutas. Ingen mer trading idag utan ny incheckning.

Om tradern valt alternativ C: bekräfta de tre villkoren (halverad size, enbart A-setups, max 2 trades). Starta sedan `pre-trade-checklist` för nästa trade.

## Post-tilt-loggning

Skapa alltid en tilt-post i `debriefs/tilt/{{date}}.md` baserad på `.affluency/templates/debriefs/tilt.md`.

Uppdatera `intelligence/beteende-monster.md` om tilt-typ bekräftades och det är 2:a eller 3:e gången med samma typ.

## Webhook-implementation (väntar på Elias-bekräftelse)

När webhook är bekräftad:

```json
{
  "event": "tilt_threshold_crossed",
  "trader_id": "{{installation_id}}",
  "trigger": "consecutive_losses | drawdown | position_escalation | rule_violation_frequency",
  "value": "{{numeric value that crossed threshold}}",
  "threshold": "{{configured threshold}}",
  "timestamp": "{{ISO 8601}}"
}
```

Respons från Cowork: ladda tilt-protocol-skill, blockera post-trade-logging och pre-trade-checklist tills protokollet slutförts och tradern godkänt avslut.

## Vad denna skill INTE gör

- Hindrar tradern från att tradea (coachen blockerar inte handlingar)
- Garanterar återhämtning
- Ger marknads-analys eller setup-förslag
- Lovar att det "ordnar sig"
- Ersätter `drawdown-debrief` (som är för längre förlustsviter, inte akut tilt)
