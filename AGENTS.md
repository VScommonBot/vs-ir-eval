# AGENTS.md

Rules for AI agents (and humans) editing this repository. This is a **public** repository: a VentureSquare-style mentoring framework for reviewing startup IR decks and business plans. It is not an investment decision tool.

## Canonical files and copies

- The root prompt files are canonical: `VS_IR_EVAL.prompt.md` (English) and `VS_IR_EVAL.ko.prompt.md` (Korean).
- `web-app/VS_IR_EVAL.prompt.md` and `web-app/VS_IR_EVAL.ko.prompt.md` are copies the demo web app reads. Never edit the copies directly. Edit the root file first, then copy it over:

  ```bash
  cp VS_IR_EVAL.prompt.md web-app/VS_IR_EVAL.prompt.md
  cp VS_IR_EVAL.ko.prompt.md web-app/VS_IR_EVAL.ko.prompt.md
  diff VS_IR_EVAL.prompt.md web-app/VS_IR_EVAL.prompt.md
  diff VS_IR_EVAL.ko.prompt.md web-app/VS_IR_EVAL.ko.prompt.md
  ```

  Both `diff` commands must print nothing before you commit.

## Bilingual pairs stay in sync

English and Korean files are maintained side by side. When you change one, apply the equivalent change to its pair in the same commit:

| English | Korean |
|---|---|
| `README.md` | `README.ko.md` |
| `SKILL.md` | `SKILL.ko.md` |
| `VS_IR_EVAL.prompt.md` | `VS_IR_EVAL.ko.prompt.md` |
| `NOTICE.md` | `NOTICE.ko.md` |
| `scripts/README.md` | `scripts/README.ko.md` |

Do not delete the Korean files when updating the English version, or vice versa. Stage weights and grade bands must match across `SKILL.md`, `SKILL.ko.md`, and `scripts/ir_calc.py` (a test checks the weight tables).

## Public / internal boundary

- Public: founder coaching, public demos, externally shareable critique, evidence-based preparation guidance, the number calculator, and synthetic examples.
- Internal only: anything that needs internal system integration — private data lookup, relationship history, investment committee workflow, internal messaging, report upload/delivery, internal review gates, revision logging.
- Never commit secrets (API keys, tokens, passwords), personal information, confidential IR materials, contracts, cap tables, shareholder lists, internal hostnames or paths, or session/work logs. API keys are injected through environment variables only.
- Do not name specific internal tools, agents, or systems in public docs. Describe the boundary generically ("internal system integration").
- The web app's model bridge (`OPENCLAW_BRIDGE`) is not part of this repository. Do not commit a bridge script, an API key, or a default model name; `OPENCLAW_BRIDGE`/`OPENCLAW_MODEL` (bridge mode) and `OPENAI_API_KEY`/`OPENAI_MODEL`/`OPENAI_BASE_URL` (direct API mode) come from the server environment only. Bridge mode takes precedence when `OPENCLAW_BRIDGE` is set.

## Change history

Record user-visible changes in `CHANGELOG.md` under `Unreleased`. Keep dated change notes out of the README body; the README describes current behavior only.

## Verification

Run before committing:

```bash
python3 -m unittest discover -s tests -v        # or: npm test
python3 scripts/ir_calc.py score    examples/score.json
python3 scripts/ir_calc.py metrics  examples/metrics.json
python3 scripts/ir_calc.py market   examples/market.json
python3 scripts/ir_calc.py captable examples/captable.json
php -l web-app/index.php                        # if PHP is available
```

The calculator uses only the Python 3 standard library and prints Korean output. Examples in `examples/` are synthetic data; keep them that way.

## Report output convention

When producing a review report as a file, use one Markdown file per company and date:

```text
reports/<company-slug>-<YYYY-MM-DD>-<mode>.md   # mode: coaching | screening | full
```

State the mode, output language, input materials, and whether external verification was performed in the report header. Never overwrite an earlier report; add a version suffix (`-v2`). Reports based on confidential materials go to private storage, never into this repository.
