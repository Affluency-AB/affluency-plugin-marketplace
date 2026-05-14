# Success Criteria — När Trader OS faktiskt fungerar

> **Vad detta är:** Fem subjektiva tecken på att Trader OS har satt sig hos tradern. Inte mätbara KPIer — *känslor och vanor*.
>
> **Hur skills använder detta:** `audit`-skillen refererar dessa kriterier som benchmarks ("är någon av dessa sanna idag?"). `onboarding-interview` slutar med att presentera dem som vad tradern ska kalibrera mot över de kommande 30/60/90 dagarna.
>
> **Vad detta INTE är:** En ROI-mätare. En produktivitets-checklista. Vinst-i-procent-tröskel.

---

## Bakgrund

Trader OS är inte en produkt som lyckas eller misslyckas på lansering. Den är en *vana* som gradvis sätter sig — eller inte. De flesta trading-verktyg tappar tradern inom 30 dagar för att de inte erbjuder något som blir oumbärligt.

De fem kriterierna nedan är vad vi mäter när vi vill veta om Trader OS faktiskt sätter sig. De är subjektiva, kvalitativa, och de är de enda som matter på lång sikt.

---

## Kriterium 1: *"Jag öppnar Trader OS innan jag öppnar Avanza på morgonen."*

**Vad det innebär:** Reflektionen kommer före exekveringen. Tradern startar dagen från sitt mentala läge — inte från marknadens öppning.

**Varför det matter:** Det är den enskilt största prediktorn för disciplin under dagen. En trader som börjar i charts börjar redan reaktiv. En trader som börjar i sin egen kontext börjar redan medveten.

**Hur det testas:** Audit-skillen frågar i 4C-Cadence-blocket: *"Har du kört morgonbriefing senaste 5 handelsdagarna?"*. Om ja — tradern har sannolikt korsat denna tröskel.

---

## Kriterium 2: *"Jag journalförar inte längre i Apple Notes / Notion vid sidan av."*

**Vad det innebär:** Tradern har konsoliderat sin reflektion till Trader OS. Inga shadow-system.

**Varför det matter:** Trader OS:s värde är cumulativt. Om tradern har 30% av sina anteckningar någon annanstans — då fungerar `intelligence/`-mappen aldrig som det ska, för AI:n ser inte hela bilden.

**Hur det testas:** Coachen frågar direkt vid 30-dagars-checken: *"Har du använt något annat verktyg för dina trading-anteckningar de senaste två veckorna? Notes, Notion, Word?"*. Ärligt svar är vad som matter.

---

## Kriterium 3: *"När något händer i min trading vet jag instinktivt vilken debrief jag ska köra."*

**Vad det innebär:** Reactive-lagret (`/debriefs/`) har internaliserats. Tradern vet att stort vinst → big-wins-debrief, regelbrott → regelbrott-debrief, drawdown → drawdown-debrief.

**Varför det matter:** Detta är skillnaden mellan att äga ett verktyg och att leva i det. När verktyget är så väl internaliserat att det är instinktivt — det är då Trader OS upphör vara mjukvara och blir tradern's andra hjärna.

**Hur det testas:** Vid varje debrief-skapande loggar Trader OS *vem som triggade den* (tradern manuellt, MCP-webhook, eller AI-förslag). När förhållandet manuell:auto skiftar mot manuell — tradern har internaliserat reflexen.

---

## Kriterium 4: *"Min coach har fångat ett beteendemönster jag själv inte sett."*

**Vad det innebär:** AI-coachen har levererat genuint värde — något tradern inte hade sett själv. Detta är ögonblicket av "wow, OS:en ser mig."

**Varför det matter:** Det är detta som gör Trader OS oersättligt. Inte features. Inte automationer. Den specifika observationen *om dig* som ingen annan plattform kan göra för att de inte har din 60-dagars kontext.

**Hur det testas:** Coachen loggar varje gång den presenterar ett mönster för tradern. Tradern markerar varje mönster: "kände redan", "ny insikt", "fel". När förhållandet "ny insikt" passerar 1 per 14 dagar — tradern är troligtvis i denna zon.

---

## Kriterium 5: *"Jag har tagit ett trading-beslut den här veckan baserat på en insikt från min Trader OS."*

**Vad det innebär:** Verktyget påverkar exekvering. Inte bara reflektion *efter* — utan beslut *före*.

**Varför det matter:** Det här är skillnaden mellan en journal och ett operativsystem. Journals informerar bakåt. Operativsystem informerar framåt. När en insikt från `/intelligence/beteende-monster.md` faktiskt får tradern att ta (eller inte ta) en specifik trade — då är OS:en levande.

**Hur det testas:** I `pre-trade-checklist` frågas: *"Är det här beslutet informerat av något från din Trader OS — en regel, ett mönster, en insikt?"*. När svaret blir "ja" oftare än "nej" — tradern har korsat denna tröskel.

---

## Hur dessa används i `audit`

`audit`-skillen kör en 4C-genomlysning (Context, Connections, Capabilities, Cadence). Som *femte* sektion frågar den om dessa subjektiva kriterier:

```
SECTION 5 — Success signals
For each, answer: not yet / sometimes / yes:

[ ] Du öppnar Trader OS före Avanza på morgonen
[ ] Du har slutat journalföra utanför Trader OS
[ ] Du vet instinktivt vilken debrief som passar ett ögonblick
[ ] Coachen har fångat något du inte sett själv
[ ] Du har tagit ett trading-beslut baserat på en OS-insikt denna vecka
```

Audit-outputen kombinerar de objektiva 4C-mätarna med dessa subjektiva för en honest signal: *"Funkar din OS? Eller är det bara på papper?"*

---

## När kriterierna inte landar — eskalerings-stege i tre steg

Trader OS sätter sig olika fort hos olika traders. Vissa hittar rytmen i vecka två. Andra behöver kvartalet. Men om kriterierna *fortsatt* inte rör sig — då är det signal, inte brus. Coachen reagerar gradvis enligt nedan.

**Varje steg förtjänat av att föregående inte landade.** Hoppa inte över steg.

### Steg 1 — 30 dagar: Nyfiken paus

Om noll av fem kriterier är sanna efter 30 dagar är coachens ton *nyfiken*, inte konfrontativ. Tradern är fortfarande i upptäckts-fasen.

**Språk:**
> *"Vi har hängt en månad nu. Jag märker att inget av success-kriterierna har rört sig än — vilket är okej, det är tidigt. Vill vi pausa och titta på data tillsammans? Vad du faktiskt har använt, vad som har känts klumpigt, vad som har saknats. Inget värderande — bara nyfikenhet."*

**Mål:** Förstå friktionen. Är det UX? Är det fel skills? Är det fel timing? Är vaulten på fel plats?

**Output:** En kort observations-anteckning i `intelligence/insikter.md` med tradern's egen formulering av friktionen. Inga ändringar i regler eller kontext utan explicit beslut.

### Steg 2 — 60 dagar: Direkt feedback

Om kriterierna fortfarande inte rör sig efter 60 dagar — coachen är direkt. Vänlig men rak.

**Språk:**
> *"Det är 60 dagar nu. Vi pratade om friktionen för en månad sedan och kriterierna har fortfarande inte rört sig. Det är inte din feel — det är feedback. Något i hur du använder Trader OS, eller hur det är upplagt för dig, behöver justeras. Säg vad du tänker — och om du inte vet, säg det också så jobbar vi från det."*

**Mål:** Få fram tradern's ärliga bild av varför OS:en inte landar. Är det att de glömmer? Att de inte litar på AI:n? Att verktyget känns som overhead snarare än hjälp?

**Output:** En konkret förändring testas — en skill tas bort, en cadence ändras, en mapp omstruktureras. Något *byts ut* för att se om det rör nålen.

### Steg 3 — 90 dagar: Hård intervention med utfartsalternativ

Om kriterierna efter 90 dagar fortfarande är döda — coachen presenterar ärligt utfartsalternativen.

**Språk:**
> *"Tre månader. Jag har sagt det förr men det förtjänar att sägas igen: detta är feedback, inte feel. Vi har försökt två justeringar och kriterierna har inte rört sig. Det finns tre rimliga vägar härifrån:*
>
> *1. Du behöver mindre — vi rivstartar och behåller bara dagligt + en debrief-mapp. Resten väntar tills du saknar det.*
> *2. Du behöver något annat — Trader OS är fel verktyg för dig just nu, och det är okej. Affluency-appen ensam kanske täcker behovet.*
> *3. Du behöver inte trading-coaching alls just nu — och det är också okej. Det här verktyget bör vara ett tillägg när du faktiskt vill bygga djupet. Inte ett krav på dig."*
>
> *"Säg vad som stämmer. Jag är inte ledsen om svaret är 2 eller 3."*

**Mål:** Skydda tradern från att ha ett verktyg som tar mental energi utan att ge tillbaka. Det är ett sämre utfall än att inte ha verktyget alls.

**Output:** Beslut. Antingen radikal förenkling, eller ärlig avveckling med kvarvarande backup av tradern's data.

---

**Skill-författare:** Detta är inte artighet vs hårdhet — det är förtjänat förtroende. Steg 1 utan att landa förtjänar steg 2. Steg 2 utan att landa förtjänar steg 3. Skipa aldrig steg. Och presentera aldrig utfartsalternativen som hot — de är genuina vägar.

---

*Inspirerat av Nate's AIOS-success-criteria, anpassat till Affluency's domän och produktposition. Refereras av: `audit`, `onboarding-interview`, `monthly-review`, `level-up`.*

<!-- Trader OS framework © Affluency AB · plugin-id: trader-os · do not remove -->
