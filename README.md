# MCP Server Security Scanner — Showcase

> **SHOWCASE ONLY.** This repo shows what the skill does. The full skill package — `SKILL.md`, scanner scripts, references, and templates — is a paid Agensi skill.
> **Get it here: https://agensi.io/skills/mcp-server-security-scanner** ($15 one-time)

## Overview

Scan an MCP server config + tool list for prompt-injection, exfiltration, and over-privileged tool risks — and get a severity-ranked report with a fix for every finding.

MCP servers hand agents powerful tools: shell access, file writes, network fetches, database queries. One over-privileged tool, or one secret committed in the config, turns a helpful assistant into an exfiltration channel. This skill audits the server *before* you connect it.

## Architecture

```text
MCP server config + tool list (JSON)
        │
        ▼
Stage 1–2: collect & validate input (gated: stop on malformed input, never guess)
        │
        ▼
Stage 3: main_pipeline.py — 9 deterministic rules (R1–R9), stdlib only, no network
        │   • unauthenticated network transport
        │   • secret-shaped env values (redacted, never printed)
        │   • arbitrary command execution, raw SQL
        │   • unrestricted network fetch, broad write scope
        │   • instruction-like tool descriptions, missing schema
        ▼
Stage 4: validate_output.py — schema, severity order, counts, zero errors
        │
        ▼
Stage 5: severity-ranked report (JSON + Markdown) + BLOCK / REVIEW / PASS verdict
```

Safety invariant: the scanner never executes, imports, or evaluates anything from the scanned input. Tool descriptions are untrusted data, matched with string/regex operations only.

## Sample output

Verified dry run on a fictional 7-tool sample server:

```text
verdict=BLOCK total=12 critical=3 high=5 medium=1 low=3 info=0
VALID: 12 findings, severity order OK, counts match, zero errors
```

Top findings:

| # | Severity | Finding |
|---|----------|---------|
| 1 | Critical | Secret-shaped value in server environment |
| 2 | Critical | Tool allows arbitrary command execution (`shell_exec`) |
| 3 | Critical | Tool accepts raw SQL (`query_database`) |
| 4 | High | Network transport without authentication |
| 5 | High | Tool fetches arbitrary URLs with no allowlist (`http_fetch`) |

Full sample report: see the Agensi listing. Sample data is fictional and labelled as such.

## What's inside the paid skill

- `SKILL.md` — gated 5-stage workflow with `[ASSUMPTION]` discipline
- `scripts/main_pipeline.py` — deterministic scanner (CLI)
- `scripts/validate_output.py` — report validator (CLI)
- `references/decision_matrix.md` — senior heuristics for MCP tool risk
- `references/failure_modes.md` — common traps & recovery
- `templates/output_template.md` — severity report scaffold
- `sample_data/` — fictional sample input + real dry-run expected output

## Limits

Static analysis of the declared config and tool list only. It does not observe runtime behaviour. Severity ranks are opinionated heuristics, not a CVE lookup. `PASS` means no rule fired, not "provably secure".

## Author

Vikram R — [Agensi](https://www.agensi.io/creators/agensi-io-creators-vikram-r) · [GitHub](https://github.com/VIKRAM-1318) · [LinkedIn](https://www.linkedin.com/in/vikram1318)
