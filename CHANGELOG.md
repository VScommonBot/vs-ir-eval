# Changelog

All notable changes to this repository are recorded here. Dates are when the change was described in the project docs.

## Unreleased

- Synced the `web-app/` prompt copies with the canonical root prompt files (YC Requests for Startups fit section, expanded Nemotron-Personas-Korea output spec) and documented the root files as canonical.
- Added `AGENTS.md` with editing rules for agents: bilingual pair sync, prompt copy sync, public/internal boundary, verification commands, report output convention.
- README (EN/KO): runtime-neutral installation paths (skill directory, prompt-only, calculator-only), report saving convention, calculator Korean-output note in the English README, change history moved here from the README body.
- Generalized internal-system listings in README/SKILL/prompt docs to "internal system integration" wording.
- Web app: removed the baked-in default model name; `OPENCLAW_MODEL` is now required from the server environment. Documented that the bridge script is not included, so the web app is an internal-deployment demo unless a direct API call or own bridge is provided. Removed the unused `OPENAI_MODEL` variable from the setup examples.
- Added `npm test` script (`python3 -m unittest discover -s tests -v`).
- Removed the unexplained `quotes.txt` entry from `.gitignore`.

## 1.1.0 — 2026-11

- Number checks: `scripts/ir_calc.py` (Python 3 standard library only) recalculates stage-weighted scores, LTV/CAC, CAC payback, runway, burn multiple, TAM/SAM/SOM (top-down and bottom-up), round dilution, and exit waterfall. Review lenses, stage weights, and grade bands unchanged. Checks adapted from venture-capital-intelligence (MIT); see `THIRD_PARTY_NOTICES.md`.

## 2026-06

- Added David Kim's Do Gap / radical empathy lens (*Nobody Understands by Watching*, Field Edition, OPENSEE, 2026) as an evidence-quality cross-check separating heard / seen / done customer understanding.

## 2026-05

- Added public Sequoia, Y Combinator, a16z, Bessemer, marketplace, and SaaS evaluation lenses as supporting references.
- Replaced score-first public output with five grade bands (Excellent / Strong / Moderate / Weak / Needs Work; 최상 / 우수 / 보통 / 미흡 / 보완 필요) and separated founder claims from externally verified facts.
- Toned VCS investor/fund matching down to official search guidance plus public-information sample candidates, not confirmed recommendations.
