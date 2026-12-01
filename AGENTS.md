# AGENTS.md — Rigor v2 — Pre-Work Specification & Stop-Time Evidence Gates

Read this file first before modifying `rigor`.

## Purpose

Mechanical pre-work specification (`rigor-gate.sh`), executable checklist receipt verification (`bin/rigor-run` -> `.rigor.receipt.tsv`), and Stop-time evidence enforcement (`evidence-gate.sh`) for Claude Code and AI software engineering harnesses.

## Commands

```bash
brew install mohan-n-swamy/tap/rigor && rigor install
bin/rigor self-test
bin/rigor-run .rigor.md --list
bash tests/test.sh
```

## Module Map

  - `bin/rigor`: CLI installer, uninstaller, status reporter, validator, and self-test driver
  - `bin/rigor-run`: Rigor v2 executable `.rigor.md` runner and `.rigor.receipt.tsv` generator
  - `hooks/rigor-gate.sh & evidence-gate.sh`: PreToolUse and Stop hooks for Claude Code
  - `canon/RIGOR-ALGORITHM.md & EVIDENCE-DOCTRINE.md`: Canonical specification and evidence rules
  - `tests/test.sh`: Throwaway-HOME end-to-end installer, validator, and hook test suite

## Invariants

1. Keep all organization names, credentials, domains, and thresholds in `.env` or external config files. Never hardcode company names, host IPs, or secrets in source files.
2. Deterministic business logic belongs in code and lookup tables, not inside LLM prompts.
3. Update `docs/HLD.md`, `docs/LLD.md`, and `.env.example` in the same commit whenever an interface or environment variable changes.
4. Run the repository smoke check and secret scan before opening a pull request.
