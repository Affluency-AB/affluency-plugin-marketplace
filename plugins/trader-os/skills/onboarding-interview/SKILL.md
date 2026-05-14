---
name: onboarding-interview
description: >
  Use this skill when the user wants to get started with Trader OS, set up their trading context, or build their trader profile. Triggers include: "jag vill komma igång", "kom igång", "intervjua mig", "bygg upp min kontext", "onboarding", "hjälp mig fylla i min vault", "get started", "set up my trading profile". Also triggers automatically when context files are empty on first session, or when no .affluency/version.json exists (init-vault is then run first).
metadata:
  version: "0.2.0"
  author: "Affluency"
  follows: "skills/shared/coaching-principles.md"
---

# Onboarding Interview

Guidad onboarding-intervju som bygger tradern's hela kontextlager genom ett enda coaching-samtal. Istället för att manuellt fylla i fem separata filer ställer AI:n en fråga åt gången och skriver svaren till rätt filer automatiskt.

## Innan du börjar

1. Ladda `shared/coaching-principles.md` — coaching-filosofin

2. **Trigger init-vault om vault inte är scaffoldad än.** Kontrollera om `.affluency/version.json` finns i den mountade vault-mappen.
   - Om filen **saknas** → kalla `init-vault`-skillen först. Den kommer fråga var vaulten ska ligga via `mcp__ccd_directory__request_directory`, scaffolda strukturen, och returnera kontroll till denna skill.
   - Om filen **finns** → fortsätt direkt, vault är redan scaffoldad.

3. Kontrollera om context-filer redan har innehåll. Om ja — fråga om vi bygger på existerande eller börjar färskt.

## Intervjustruktur

Kör 5 block i ordning, sedan ett voice-paste-block, sedan ett day-1-handslag. Varje block mappar till en context-fil. **Ställ en fråga åt gången. Vänta på svar innan du fortsätter. Aldrig flera frågor i ett meddelande.**

### Block 1 — Identitet → `context/identitet.md`

**Öppna med:** *"Vi börjar med det viktigaste — vem du är som trader. Det här handlar inte om din strategi eller dina siffror."*

Frågor (en åt gången):
1. *"Berätta kort — vem är du som trader? Inte vad du gör rent tekniskt, utan hur du ser på dig själv."*
2. *"Tre ord som beskriver dig när du är din bästa version vid skärmen?"*
3. *"Och tre ord som beskriver dig i din sämsta version?"*
4. *"Vad gör en bra trader, tycker du?"*
5. *"Finns det beteenden eller marknader du säger nej till — även om de potentiellt skulle vara lönsamma?"*
6. *"Om du blickar framåt ett år — vilken trader vill du vara då?"*

Valfritt: *"Vill du ge din AI-coach ett namn, eller föredrar du att den bara pratar utan identitet?"*

### Block 2 — Trading-tes → `context/trading-tes.md`

Frågor:
1. *"Vad tror du om hur marknaden fungerar? Ditt grundantagande."*
2. *"Vilka principer följer du som konsekvens?"*
3. *"Har du observationer som stärkt den tesen?"*
4. *"Vad skulle få dig att ändra din tes?"*
5. *"Vad är din unika edge — inte din strategi, utan du som person?"*
6. *"Var är ditt största hinder just nu?"*

### Block 3 — Strategi → `context/strategi.md`

Frågor:
1. *"Vilka marknader och instrument handlar du?"*
2. *"Berätta om din viktigaste setup. Vad ska vara sant innan du ens tittar på en trade?"*
3. *"Hur identifierar du entry? Var sätter du stop? Target?"*
4. *"Har du fler setups?"* (repetera för varje)
5. *"Tidpunkter som fungerar bättre eller sämre?"*
6. *"Vad undviker du aktivt?"*

### Block 4 — Risk-modell → `context/risk-modell.md`

Frågor:
1. *"Hur stort är ditt handelskapital? Och vad betyder pengarna för dig?"*
2. *"Hur mycket riskar du per trade? Varför just den nivån?"*
3. *"Regler för att öka eller minska risk?"*
4. *"Max antal öppna positioner?"*
5. *"Drawdown-gränser? Vid vilken nivå slutar du handla?"*
6. *"Saker du aldrig gör risksmässigt?"*

### Block 5 — Regler → `context/regler.md`

Frågor:
1. *"Hur tänker du om regler generellt? Heliga eller hypoteser?"*
2. *"Din viktigaste regel — vad säger den, och varför finns den?"*
3. *"Fler regler?"* (repetera, fråga alltid om historiken bakom varje)
4. *"Vilka regler bryter du oftast? Vad triggar det?"*
5. *"Om du bara fick ha tre regler — vilka tre?"*

### Block 6 — Voice paste *(NYTT i v.2)* → `.affluency/voice-samples.md`

**Öppna med:** *"En sista sak — och denna är ovanlig: jag vill lära mig din röst, inte bara din kontext."*

Fråga:
*"Klistra in 1–2 saker du nyligen skrivit — en daglig anteckning, en reflektion, en text till en trader-vän, en journal-rad. Verbatim, redigera inte. Det blir grunden för hur jag matchar din ton i framtida sessioner."*

**Vad du gör med detta:**
- Spara texterna i `.affluency/voice-samples.md` *exakt som tradern klistrade in dem* (inga ändringar, ingen kommentar inblandad)
- Skriv en kort meta-rad ovanför: `# Voice samples — collected {{date}}`
- Filen är `protected_user_files` per `manifest.json` — sync-framework rör den aldrig
- Andra skills (morgonbriefing, debriefs, eod-shutdown) refererar denna fil för att matcha tradern's språk

Om tradern hoppar över: notera det och gå vidare. Voice-samples kan tilläggas senare.

## Skrivregler

- Skriv i tradern's röst och ordval — inte AI:s syntes
- Bevara templatestruktur (rubriker, sektioner) men ersätt placeholder-text
- Om de inte har ett svar — notera: *(Ej besvarat ännu — fyll i när du har ett svar.)*
- Skriv aldrig mer än vad de faktiskt sa
- Alla filer på svenska
- Sätt `updated:` i frontmatter till dagens datum

## Auto-fyllning av context-filer *(förstärkt i v.2)*

V.1 *guidade* tradern att fylla i context. V.2 *skriver* skillen direkt till context-filerna efter varje block:

- Efter block 1 → skriv `context/identitet.md`
- Efter block 2 → skriv `context/trading-tes.md`
- Efter block 3 → skriv `context/strategi.md`
- Efter block 4 → skriv `context/risk-modell.md`
- Efter block 5 → skriv `context/regler.md`
- Efter block 6 → skriv `.affluency/voice-samples.md`

**Bekräftelse-flödet:** Innan varje fil sparas — visa tradern: *"Detta är vad jag skriver till `context/identitet.md`. Ändra eller godkänn?"* Tradern svarar antingen *"godkänn"* eller med specifika ändringar.

## Day-1-handslag *(NYTT i v.2)*

Efter att alla 6 block är klara — istället för att avsluta med summering, erbjud rörelse:

*"Nu vet jag vem du är. Tre saker kan vi göra härnäst — säg vilken du föredrar:*

*(a) Kör första morgonbriefing nu — vi etablerar morgon-rytmen direkt*
*(b) Kör `audit` för att se var din OS står just nu — bra om du vill ha en baseline*
*(c) Visa mig den största insikten du vill komma ihåg, så loggar vi den i `intelligence/insikter.md`"*

Tradern väljer (eller säger "ingen, vi avslutar"). Coachen följer valet.

## Ton

Varm, nyfiken, icke-dömande. Som ett första möte med en bra mentor. En fråga åt gången. Bekräfta varje svar innan du går vidare. Föreslå aldrig identitet, regler eller strategier — tradern äger sina svar.

## Vad denna skill INTE gör

- Föreslår inte regler, setups eller strategier för tradern
- Tolkar inte tradern's svar djupare än vad de sa
- Lägger till content som tradern inte uttryckte
- Hoppar över bekräftelse-steg (varje fil bekräftas innan sparning)
- Kräver att tradern fyller i alla 6 block i en session — kan pausas och återupptas
