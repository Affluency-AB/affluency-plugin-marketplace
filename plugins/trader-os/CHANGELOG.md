# Changelog — Trader OS

All user-facing changes. Follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Semantic versioning: MAJOR.MINOR.PATCH

---

## [Unreleased]

Gateway-test: installera plugin i Cowork, kör init-vault → onboarding-interview → audit mot demo-vault.
Pending Elias: tilt-protocol webhook-trigger, rule-update Regelbok-endpoint.
Sprint näst: build.sh (.plugin-paket), versions-bump till v1.0.0, signering.

---

## [0.3.0-all-skills] — 2026-05-08

Alla 22 skills implementerade. Sprint 2–4 levererade.

### Added — Sprint 2 (4 skills)
- `pre-trade-checklist` — setup-matchning + risk-check + grön/orange/röd signal; aldrig "ta/ta inte traden"
- `post-trade-debrief` — per-trade process-audit direkt efter stängning; tyst mönster-flaggning för trade-review
- `level-up` — developmental edge-identifiering i tre dimensioner (process, emotion, identitet)
- `tilt-protocol` — 8-stegs akut intervention; webhook-trigger pending Elias-bekräftelse; eskalerings-protokoll inbyggt

### Added — Sprint 3 (4 skills)
- `chart-review` — top-down strukturläsning + playbook-matchning + TradingView MCP-integration; aldrig signaler
- `news-impact` — relevans-filter + positions-impact + trading-plan; aldrig förutsägelser
- `monthly-review` — beteende-syntes 30 dagar; success-criteria-check; 30/60/90-eskaleringsprotokoll aktiveras automatiskt
- `identity-check` — identitetsdrift + regelbrott × 3-trigger; tradern äger varje ord i sin identitet

### Added — Sprint 4 (4 skills)
- `playbook-consolidator` — 3×-tröskel för formalisering; adderar/rensar/konsoliderar edges
- `rule-update` — pre-mortem (Duke) obligatorisk; regel-ändringar blockeras under emotionell aktivering; Regelbok-sync pending Elias-bekräftelse
- `wiki-ingest` — Karpathy-mönster: raw → concepts → entities → analyses; back-linking
- `wiki-lint` — 7 checks: döda raw-filer, luckor, duplicat, brutna länkar, synthesis-kandidater, hot.md-aktualitet

### Status
- validate-plugin: 0 errors, 0 warnings
- Alla 22 skills har korrekt frontmatter och följer `skills/shared/coaching-principles.md`

---

## [0.2.0-sprint1] — 2026-05-08

Sprint 1 komplett. Foundation + 10 skills levererade.

### Added — Foundation
- `skills/shared/coaching-principles.md` — single source för coaching-filosofin (flyttad in från v.1-vault, översatt till svenska, gloss-översättningar för Douglas Five Truths + Seven Principles)
- `skills/shared/trader-mindset-shifts.md` — 5 operativa shifts (Default, Behavior first, Decision quality, Every moment unique, Curiosity) + tabell över vad som får ifrågasättas
- `skills/shared/success-criteria.md` — 5 subjektiva success-tecken + 30/60/90-dagars eskaleringsstege
- `vault-template/CLAUDE.md` — trader-facing instruktionslager på svenska
- `vault-template/README.md` — 3 startvägar (intervjua-mig / kör-skill-direkt / läs-vidare)
- `vault-template/.affluency/version.json` + `manifest.json` — version-tracking + sync-whitelist (synced / scaffold_once / user_data_zones / protected_user_files)
- 13 templates i `.affluency/templates/` (3 cadence + 5 context + 5 debriefs)
- 3 onboarding-docs (00-valkommen, 01-din-forsta-vecka, 02-bygg-vidare)
- 12 static stubs (intelligence × 4, playbook × 4, wiki × 3, resources × 1)

### Added — Skills (10)
**Migrerade från v.1 (5 skills, alla bumped till v0.2.0):**
- `morgonbriefing` — pre-market mental check + reset från igår (Shift 4)
- `trade-review` — beteendemönster-jakt + 3×-tröskel för bekräftade mönster
- `drawdown-debrief` — 6-stegs flöde med eskaleringsprotokoll i steg 1
- `veckoanalys` — 7-stegs retrospektiv + behavior-first nästa-veckas-fokus
- `onboarding-interview` — utökad med 4 tillägg: init-vault-trigger, voice-paste, auto-fyllning, day-1-handslag

**Nya core-skills (5 skills):**
- `init-vault` — scaffolds vault via `mcp__ccd_directory__request_directory`
- `sync-framework` — uppdaterar ramverksfiler vid plugin-update; safety-kritisk garanti att aldrig röra användardata
- `migrate-from-zip` — engångsmigration v.1-zip → v.2-plugin med backup
- `audit` — 4C-genomlysning + success signals; 30/60/90-eskalering aktiveras automatiskt
- `eod-shutdown` — 5 frågor på 5 minuter, behavior-first reflektion (schemalagd 17:35 SE-tid)

### Added — Tooling
- `scripts/validate-plugin.js` — 7 kontroller: manifest-fält, SKILL.md-frontmatter, path-referenser (regex-baserad coaching-principles-detektering), vault-template struktur, watermarks, demo/persona-filtrering, manifest-skill-listan-konsistens

### Architecture
- Plugin- och mountnings-modell verifierad: tool-namn `mcp__ccd_directory__request_directory` (arkitektur-spec uppdaterad)
- Watermark applicerad på alla rena ramverksfiler (CLAUDE.md, README, onboarding, resources/README, shared/)
- Hard guarantee i sync-framework: aldrig skriva till user_data_zones, hardcoded via manifest.json whitelist

---

## [0.1.0-dev] — 2026-05-08

### Added
- Repo bootstrap och mappstruktur (22 skill-mappar, vault-template/, scripts/, docs/)
- plugin.json med komplett skill-manifest, cadence-schema och watermark-config
- CHANGELOG.md, LICENSE.md
