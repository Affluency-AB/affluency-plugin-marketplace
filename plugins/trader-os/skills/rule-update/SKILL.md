---
name: rule-update
description: >
  Use this skill when the trader wants to add, modify, or remove a trading rule. Triggers include: "rule-update", "uppdatera regel", "ny regel", "ta bort regel", "ändra min regel", "jag vill lägga till en regel". Syncs with Affluency Regelbok via MCP when endpoint is available. Never runs during emotional activation — requires calm, deliberate state.
metadata:
  version: "0.2.0"
  author: "Affluency"
  type: "infrastructure"
  regelbok_dependency: "affluency-mcp-regelbok-endpoint — confirm with Elias before activating sync in production"
  follows: "skills/shared/coaching-principles.md"
---

# Rule-Update

Strukturerat samtal för att lägga till, förändra, eller ta bort en handelsregel. **Regler ändras aldrig under emotionell aktivering.** Denna skill avvisar rule-update-requests som görs mitt i drawdown, tilt, eller direkt efter en förlorande trade.

## ⚠ Regelbok-beroende för sync

Synkronisering med Affluency Regelbok via MCP kräver ett endpoint **som måste bekräftas med Elias** innan aktivering i produktion.

Tills endpoint är bekräftad: regel-ändringar sparas lokalt i `context/regler.md` och `playbook/`. Manuell import till Regelbok vid behov.

## Innan du börjar

1. Ladda `context/regler.md` — aktiva regler
2. Ladda `context/playbook.md` — relevant om regeln berör ett specifikt setup
3. Om Affluency MCP ansluten med Regelbok-endpoint:
   - `list_rulebook_rules({ active: true })` — sync-status
4. Kontrollera tradern's emotionella state

## Emotionellt state — hårdkodad check

**Innan allt annat:**

*"Hur mår du just nu? Är du i ett lugnt, reflektivt tillstånd, eller händer det saker i marknaden?"*

Om svaret indikerar:
- Aktiv tilt eller emotionell aktivering → avvisa: *"Regler ändras inte under emotionell aktivering. Det är en av dina egna regler. Kom tillbaka när du är i neutral state."*
- Direkt efter en förlust samma dag → försiktig: *"Du just haft en förlust idag. Är du säker på att detta är rätt tidpunkt för regeländring, eller är det en reaktion på vad som hände?"* Tradern kan välja att fortsätta, men coachen har ställt frågan.
- Lugnt, planerat, inte under marknadsöppet → fortsätt

## Coach-ankaring

- **Principen om lugn som villkor:** Regeländringar under press är nästan alltid reaktiva. Reaktiva regeländringar löser sällan det underliggande problemet — de försöker patcha resultaten av ett beteende snarare än beteendet självt.
- **Princip #8:** Coachen föreslår inga regler. Alla regler formuleras av tradern utifrån tradern's egna erfarenheter.
- **Duke: Pre-mortems.** Innan en regel läggs till: *"Tänk dig 30 dagar framåt — hur kan denna regel misslyckas? Vad är edge case:n där den faktiskt skadar dig?"*

## Sessionsflöde

### Steg 1 — Klargör rule-update-intentionen

Tre typer:

**A. Ny regel:** Tradern vill lägga till ett nytt beteendekrav.
**B. Modifiera regel:** Ändra formulering, tröskel, eller scope av existerande regel.
**C. Ta bort regel:** Avveckla en regel som inte längre tjänar sitt syfte.

*"Vilken typ av förändring är detta, och vad är bakgrunden?"*

### Steg 2 — Motivering: varför nu?

*"Vad är anledningen till att du vill göra denna förändring just nu?"*

Coachen lyssnar efter:
- **Erfarenhetsbaserat:** *"Jag har sett att [specifikt beteende] sker och jag vill adressera det"* → stark grund
- **Data-baserat:** *"Jag ser i mina loggar att [mönster X] kostar mig mer än det ger"* → stark grund
- **Reaktivt:** *"Jag förlorade på att göra X igår"* → varna, se emotionell state-check

### Steg 3 — Pre-mortem (Duke)

**Alltid, för alla regeltyper:**

*"Tänk dig 30 dagar framåt. Regeln är aktiv. Hur kan den gå fel — när skulle den hindra dig från något du faktiskt borde göra?"*

Tradern tänker. Coachen lyssnar.

Vanliga pre-mortem-insikter:
- *"Regeln är för snäv — den kommer stoppa mig i edge cases som är fine"*
- *"Regeln löser symptomet, inte orsaken — jag behöver en annan regel"*
- *"Det här är faktiskt tre separata regler — de ska formuleras separat"*

Om pre-mortem avslöjar en bättre formulering: använd den.

### Steg 4 — Formulering

Tradern formulerar regeln. Coachen ställer precisionsfrågor:

```
Regel: [vad tradern ska/inte ska göra]
Scope: [alltid / specifikt instrument / specifik tid / specifik marknadsregim]
Villkor: [när regeln gäller]
Brott-definition: [vad räknas som ett brott mot regeln?]
Konsekvens: [vad händer om regeln bryts? — frivilligt, men rekommenderat]
```

**Coachens precision-frågor om formuleringen är vag:**

*"'Inte trade för mycket' — vad är 'för mycket'? Kan du sätta ett konkret tal?"*

*"'Undvika volatile marknader' — hur definierar du volatile? Vad mäter du det på?"*

Vaga regler är bättre än inga regler, men konkreta regler håller under press. Precisionen sparar coachingminuter i framtiden.

### Steg 5 — Relation till befintliga regler

Coachen kontrollerar:

1. **Konflikt:** Kolliderar den nya regeln med en existerande? *"Du har redan en regel som säger [X] — den nya regeln verkar konflikta. Ska den gamla uppdateras eller är de kompatibla?"*

2. **Redundans:** Täcker en existerande regel redan detta? *"Är detta en ny regel, eller ett förtydligande av [befintlig regel]?"*

3. **Cascade:** Kräver den nya regeln ändringar i playbook-setups?

### Steg 6 — Bekräftelse och skrivning

Coachen läser tillbaka den slutliga formuleringen:

*"Här är regeln som vi formulerat den: [formulering]. Är det vad du vill ha, exakt?"*

Tradern bekräftar. Inga ändringar utan tradern's explicita godkännande.

## Output

Uppdatera `context/regler.md` med:
- Ny regel: lägg till med datum + motivering (en mening)
- Modifierad regel: uppdatera formulering, lägg till historiknot (gammal formulering + datum för ändring)
- Borttagen regel: flytta till `## Arkiverade regler` sektion med datum

Om Regelbok-MCP är aktivt: synka ändringen via `update_rulebook_rule()` eller `create_rulebook_rule()`.

## Vad denna skill INTE gör

- Föreslår regler åt tradern
- Kör under emotionell aktivering
- Garanterar att en ny regel löser beteendeproblemet bakom den
- Tar bort regler utan explicit bekräftelse
- Synkar med Regelbok utan bekräftad endpoint (se dependency-flagga ovan)
