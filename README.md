# MCP Server Security Scanner — Showcase

> **SHOWCASE REPOSITORY.** This repository demonstrates the architecture, input schema validation, and sample audit output of the MCP Server Security Scanner. The full commercial skill package — `SKILL.md`, 9-rule scanner (`R1–R9`), references, and templates — is available on Agensi: https://agensi.io/skills/mcp-server-security-scanner ($15 one-time).

## Overview

MCP servers expose high-privilege capabilities to tool-using clients: shell execution, filesystem writes, outbound HTTP fetches, and database queries. A single over-privileged tool or committed credential in server configuration turns an integration into an exfiltration path.

This project audits an MCP server configuration and declared tool list **before** connection, producing a severity-ranked findings report (`Critical`, `High`, `Medium`, `Low`, `Info`) and a `BLOCK` / `REVIEW` / `PASS` verdict.

## Key Features (Full Package)

- **Gated input validation** — stops on malformed JSON or missing server/tool metadata instead of guessing.
- **9 deterministic static rules (`R1–R9`)** — checks unauthenticated network transport, secret-shaped environment values (always redacted), arbitrary command execution, raw SQL, unrestricted HTTP fetch, broad write scope, instruction-like tool descriptions, and missing input schemas.
- **Zero execution safety invariant** — never executes, imports, or evaluates scanned tool definitions; treats descriptions strictly as untrusted text.
- **Report schema & ordering validator** — verifies severity ordering, finding counts, and zero schema errors.
- **Public showcase validator (`examples/validate_mcp_config.py`)** — included in this repo to validate MCP config JSON structure offline with `pytest` coverage.

## Architecture

```mermaid
flowchart TD
    A["MCP Server Config + Tool List (JSON)"] --> B["Stage 1-2: Structural & Schema Gate"]
    B -->|Malformed| C["Stop & Report Validation Errors"]
    B -->|Valid| D["Stage 3: 9 Deterministic Rules (R1-R9)"]
    D --> E["Stage 4: Output Schema & Severity Order Check"]
    E --> F["Stage 5: JSON + Markdown Report (BLOCK / REVIEW / PASS)"]
```

## Audit Report Preview

```text
+----------------------------------------------------------------------------+
| MCP Server Security Scanner — Audit Summary                                |
+----------------------------------------------------------------------------+
| Verdict  : BLOCK                                                           |
| Findings : 12 total (3 Critical | 5 High | 1 Medium | 3 Low | 0 Info)      |
| Validator: VALID: 12 findings, severity order OK, counts match, 0 errors   |
+----------------------------------------------------------------------------+
| Top Findings                                                               |
|   #1 [CRITICAL] Secret-shaped value in server environment (redacted)       |
|   #2 [CRITICAL] Arbitrary command execution tool (shell_exec)              |
|   #3 [CRITICAL] Raw SQL execution tool (query_database)                    |
|   #4 [HIGH]     Network transport configured without authentication        |
|   #5 [HIGH]     Unrestricted outbound URL fetch (http_fetch)               |
+----------------------------------------------------------------------------+
```

## Repository Structure

```text
mcp-server-security-scanner/
├── README.md                        # Showcase overview, architecture, and usage
├── LICENSE.md                       # Commercial-restricted notice for full package
├── .gitignore                       # Python, test cache, and env ignores
├── examples/
│   ├── sample_mcp_config.json       # Minimal valid MCP server + tool list sample
│   └── validate_mcp_config.py       # Public structural JSON validator CLI
└── tests/
    └── test_showcase_validator.py   # Pytest unit tests for the showcase validator
```

## Setup

Python 3.8+ is required for the showcase structural validator. No external runtime packages are needed.

```bash
git clone https://github.com/VIKRAM-1318/mcp-server-security-scanner.git
cd mcp-server-security-scanner
```

To run the unit tests, install `pytest`:

```bash
python -m pip install pytest
```

## Usage (Showcase Structural Validator)

```bash
python examples/validate_mcp_config.py --input examples/sample_mcp_config.json
```

Expected output:

```text
VALID: server=sample-filesystem-mcp tools=1
```

## Testing

```bash
python -m py_compile examples/validate_mcp_config.py tests/test_showcase_validator.py
python -m pytest -v
```

## Limits

- Static analysis of declared configuration and tool metadata only; does not observe runtime behaviour.
- Severity rankings are deterministic heuristics, not a CVE database lookup.
- `PASS` indicates no configured rule fired, not a formal proof of security.

## License & Author

See [LICENSE.md](LICENSE.md) for commercial-restricted terms of the full skill package.

Vikram R — [Agensi](https://www.agensi.io/creators/agensi-io-creators-vikram-r) · [GitHub](https://github.com/VIKRAM-1318) · [LinkedIn](https://www.linkedin.com/in/vikram1318)
