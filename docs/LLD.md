# Low-Level Design (LLD) & Operations Runbook — Rigor v2 — Pre-Work Specification & Stop-Time Evidence Gates

This document defines the module responsibilities, environment contract, and operational procedures for `rigor`.

## 1. Module and File Inventory

| Path | Responsibility |
|---|---|
| `bin/rigor` | CLI installer, uninstaller, status reporter, validator, and self-test driver |
| `bin/rigor-run` | Rigor v2 executable `.rigor.md` runner and `.rigor.receipt.tsv` generator |
| `hooks/rigor-gate.sh & evidence-gate.sh` | PreToolUse and Stop hooks for Claude Code |
| `canon/RIGOR-ALGORITHM.md & EVIDENCE-DOCTRINE.md` | Canonical specification and evidence rules |
| `tests/test.sh` | Throwaway-HOME end-to-end installer, validator, and hook test suite |

## 2. Environment Variable Contract

| Variable | Default / Example | Required | Description |
|---|---|---|---|
| `RIGOR_FILE_THRESHOLD` | `3` | Yes | Number of distinct edited files allowed before requiring `.rigor.md` |
| `RIGOR_GATE_OFF` | `0` | Yes | Set to `1` for one-off invocation bypass |

## 3. Extension Recipe

1. Install via Homebrew (`brew install mohan-n-swamy/tap/rigor && rigor install`) or `./install.sh`.
2. Use `bin/rigor-run .rigor.md` in CI or pre-PR checks to verify every promised invariant holds.

## 4. Operations Runbook

### 1. Run full throwaway-HOME test suite

```bash
bash tests/test.sh
```

### 2. Execute all AUTO checks in a project's `.rigor.md`

```bash
bin/rigor-run path/to/.rigor.md
```
