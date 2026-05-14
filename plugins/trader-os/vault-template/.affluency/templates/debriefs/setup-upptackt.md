---
type: debrief
event: setup-upptackt
date: {{date}}
status: hypothesis
---

# Setup-upptäckt — {{date}}

> Triggers: manuell när tradern (eller AI under trade-review) ser ett återkommande mönster som potentiellt är en ny setup. Hör hemma i `/debriefs/setup-upptackt/`.
>
> **Status: hypotes.** En setup blir inte en setup förrän den är bekräftad i 3–5 fall under spårning. Detta är observation, inte regel.

## Vad observerade jag?

*(Beskriv mönstret konkret — inte abstrakt)*

---

## Hur många gånger har jag sett det?

**Bekräftade fall (med datum):**

**Total sample size:**

---

## Setup-hypotes

**Pre-condition (vad ska vara sant):**

**Trigger (vad utlöser entry):**

**Stop-placering:**

**Target / exit-logik:**

**Förväntad win rate (gissning):**

**Förväntad R:R:**

---

## Varför kan detta funka?

*(Vad är den mekaniska eller beteendemässiga grunden? Bara "jag har sett det" räcker inte.)*

---

## Varför kanske detta inte funkar

*(Vad skulle få mig att avfärda denna setup? — Duke kalibrering)*

**Vad skulle behöva vara sant för att detta INTE är en edge?**

---

## 20-trade-övning

> *Douglas: definiera setupen, ta nästa 20 förekomster mekaniskt, mät.*

**Plan:**
- Track de nästa 20 förekomster i `daily/`
- Tagga som `[setup-hypotes-{{date}}]`
- Efter 20: utvärdera win rate och R:R
- Om edge bekräftad → migrera till `context/strategi.md` som riktig setup
- Om inte → arkivera och lär av varför

---

## Loggning vid bekräftelse

*(Fylls i efter 20-trade-övning)*

**Resultat:**

**Bekräftad?** [ ] Ja → flyttas till strategi  [ ] Nej → arkiveras

**Lärdom:**
