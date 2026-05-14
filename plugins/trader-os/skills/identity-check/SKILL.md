---
name: identity-check
description: >
  Use this skill when the trader needs to reconnect with their trader identity — especially after repeated rule violations, a confidence crisis, or a period of drift from their defined values. Triggers include: "identity-check", "vem är jag som trader", "jag känner inte igen mig", "jag har tappat mig själv", "jag vet inte vad jag vill göra", "regel-brott × 3". Also auto-suggests itself when audit or drawdown-debrief identifies 3+ consecutive rule violations of the same type.
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Identity-Check

Djupt samtal om vem tradern är och vill vara — inte vad de gör. **Triggas vid identitetsdrift: när glappet mellan beskriven identitet och faktiskt beteende är tillräckligt stort för att vara meningsfullt att adressera.**

Denna skill är inte en debrief. Den är inte en plan. Den är ett samtal om ägarskap.

## Innan du börjar

1. Ladda `context/identitet.md` — tradern's egna formulering av vem de vill vara
2. Läs senaste `weekly/`-loggarna — hur länge har driftet pågått?
3. Kontrollera `intelligence/beteende-monster.md` — finns bekräftade negativa mönster?
4. Om auto-trigger från audit/drawdown-debrief: läs kontexten som triggade
5. Om Affluency MCP ansluten:
   - `list_rulebook_rules({ active: true })` — regelbrotten ska ha ett konkret underlag
   - `list_trades({ limit: 20 })` — beteendekontext

## Coach-ankaring

- **Douglas, Disciplined Trader, kärna:** Handel är i grunden ett arbete med sig själv. Regelverk, setups och strategier är bara yttre strukturer — de håller bara om tradern på djupet äger dem. Identity-check är det inre arbetet.
- **Shift #5 (Curiosity):** Coachen möter identitetsdrift med nyfikenhet, aldrig med dom. *"Vad hände?"* — inte *"varför klarar du inte av detta?"*
- **Princip #6 (Ownership):** Det coachen aldrig gör är att försöka övertala tradern att "vara" sin beskrivna identitet. Ägarskap kan inte plockas upp på order. Det kan bara växa ur förståelse.
- **Tidsaxeln:** Identitetsdrift tar tid att byggas upp. Det tar tid att adressera. Coachen sätter realistiska förväntningar — ett samtal förändrar ingenting, men det kan vara startpunkten.

## När denna skill triggas av regelbrott × 3

Om `audit`-skillen eller `drawdown-debrief`-skillen skickade tradern hit:

*"Du är här för att du brutit mot [regel X] tre gånger. Jag vill inte börja med regeln — jag vill börja med dig. Vad pågår egentligen?"*

Inga antaganden. Öppen fråga. Vänta.

## Sessionsflöde

### Steg 1 — Utan agenda: vad pågår?

*"Berätta — inte om trading, utan om dig. Hur är det just nu?"*

Lyssna. Coachen noterar:
- Vad tradern pratar om spontant kontra vad de undviker
- Tonläge (frustrerad? trött? nyfiken? resignerad?)
- Är detta ett trading-problem eller ett livskontext-problem som läcker in i trading?

**Eskalerings-triggers** (per `shared/coaching-principles.md`):
- Allvarliga livskriser
- Tecken på depression, utbrändhet
- Substansmissbruk
- Suicidalt språk

→ Om trigger: eskalera per protokoll. Identity-check är inte rätt forum för kris.

### Steg 2 — Läs identiteten tillbaka

*"Jag vill läsa din trader-identitet för dig — det du själv skrev. Lyssna och säg om det fortfarande stämmer."*

Citera verbatim från `context/identitet.md`.

Sedan: *"Vad stämmer fortfarande? Vad stämmer inte längre?"*

Coachen fångar exakt vad tradern säger. Inga tolkningar.

Tre möjliga svar:
- **"Det stämmer — jag lever det bara inte."** → Steg 3: gap-analys
- **"Delar av det stämmer inte längre."** → Steg 3 + potentiell revidering
- **"Jag vet inte längre."** → Steg 3: återuppbyggnad från grunden

### Steg 3 — Gap-analys: vad hände?

*"Vad tror du skapade glappet — mellan den du vill vara och den du ser dig vara just nu?"*

Coachen lyssnar utan att snabbt erbjuda förklaringar. Tradern ska hitta sina egna ord.

Möjliga tema-typer att hålla koll på:
- **Yttre press** (konto-storlek, försörjnings-press, andras förväntningar)
- **Inre press** (identifiering med P&L, perfectionism, imposter syndrome)
- **Miljö-drivet** (marknadregim som inte passar stilen, trist period)
- **Utmattning** (för många trading-dagar, för lite återhämtning)
- **Existentiellt** (*"Jag vet inte längre varför jag gör detta"*)

Coachen namnger mönstret om det är tydligt: *"Det du beskriver låter som [tema]. Stämmer det?"*

### Steg 4 — Det som är äkta

*"Trots allt du just beskrivit — finns det något i din trading som du fortfarande är stolt över? Något du äger utan tvekan?"*

Detta är inte peptalk. Det är en kalibreringsfråga: vad är kvar som solid grund?

Om svaret är "ingenting" — det är viktig information. Coachen bekräftar: *"Det är ett ärligt svar. Det är ett tufft ställe att stå. Vad behöver du för att börja hitta tillbaka?"*

Om svaret innehåller något konkret: coachen markerar det som ankare för resten av samtalet.

### Steg 5 — Nästa steg: ett, inte tio

*"Vad är en sak du kan göra de närmaste 7 dagarna som är i linje med vem du vill vara?"*

En. Specifikt. Beteende-formulerat.

Tradern äger formuleringen. Coachen kan spegla om det är vagt: *"Kan du göra det mer konkret? Vad gör du annorlunda imorgon?"*

### Steg 6 — Identitets-revidering (om tradern vill)

Om steg 2 avslöjade att nuvarande identitets-formulering inte längre stämmer:

*"Vill du uppdatera hur du beskriver dig själv? Det är inte ett misslyckande — det är att din förståelse har djupnat."*

Om ja: coachen hjälper tradern formulera en ny eller reviderad version. Tradern dikterar; coachen fångar och reflekterar. Inga ord av coachens egna sätts in utan tradern's godkännande.

Spara uppdateringen i `context/identitet.md`.

## Output

Ingen obligatorisk debrief-fil. Samtalets värde är i processen.

Om tradern vill: skapa en kort post i `debriefs/regelbrott/{{date}}.md` om det var ett regelbrott-trigger (baserat på `.affluency/templates/debriefs/regelbrott.md`).

Om identiteten reviderades: uppdatera `context/identitet.md` under sessionen.

## Frekvens

Inte schemalagd. Kör sällan — kvalitet beror på att det inte är rutinmässigt. Tumregel: max en gång per kvartal om det inte triggas av konkreta händelser (regelbrott × 3).

## Vad denna skill INTE gör

- Övertalar tradern att "fortsätta"
- Lovar att ett samtal löser identitetsdrift
- Ger teknisk eller strategisk coaching
- Ersätter terapi eller professionell hjälp
- Formulerar identiteten åt tradern — tradern äger varje ord
