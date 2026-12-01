# Product Requirements Document — Rigor v2 — Pre-Work Specification & Stop-Time Evidence Gates

Mechanical pre-work specification (`rigor-gate.sh`), executable checklist receipt verification (`bin/rigor-run` -> `.rigor.receipt.tsv`), and Stop-time evidence enforcement (`evidence-gate.sh`) for Claude Code and AI software engineering harnesses.

## 1. Problem

AI coding agents jump straight into editing files before naming failure modes and routinely claim 'done, everything works' without running an end-to-end check. `rigor` wires two mechanical gates into your harness: answer Question 0 and the Six Questions before the third file edit, and prove every check ran before saying done.

## 2. Users and Jobs-to-be-Done

| Persona | Job-to-be-Done |
|---|---|
| AI-Native Software Engineer | Stop multi-file hallucination spirals before they start and require executable receipts before accepting 'done'. |
| Engineering Team Lead | Standardize `.rigor.md` specifications and V1-V14 evidence discipline across repositories via Homebrew or `./install.sh`. |

## 3. Core Capabilities

- `hooks/rigor-gate.sh` blocking the 3rd distinct edited file without a validated `.rigor.md`.
- **New in v2 — `bin/rigor-run`:** Executes every backtick command in `§1 FLAWLESS` and `§2 MUST NOT` and writes a SHA-bound `.rigor.receipt.tsv`.
- **New in v2 — `canon/EVIDENCE-DOCTRINE.md`:** V1-V14 rules for provenance, broken-fixture gate testing, and closed mechanism loops.
- `hooks/evidence-gate.sh` Stop hook blocking unbacked completion claims, paired with `canon/PONYTAIL.md` anti-bloat discipline.

## 4. Configurable Inputs

Adopters configure the system for their own organization without editing core application logic:

| Variable | Default / Example | Purpose |
|---|---|---|
| `RIGOR_FILE_THRESHOLD` | `3` | Number of distinct edited files allowed before requiring `.rigor.md` |
| `RIGOR_GATE_OFF` | `0` | Set to `1` for one-off invocation bypass |

## 5. Phasing and Stability Exit Criteria

1. **Phase 1 (Local Synthetic Run):** Clone the repository, copy `.env.example` to `.env`, and run the quickstart commands against synthetic seed data. Exit criterion: smoke checks pass with zero external credentials.
2. **Phase 2 (Read-Only Shadow Wiring):** Connect read-only credentials or webhook listeners in shadow/dry-run mode. Exit criterion: 100 consecutive events or queries reconcile cleanly against source records.
3. **Phase 3 (Production Cutover):** Enable live writes, alerts, or routing behind bounded retry and idempotency guards.

## 6. Non-Goals

- Shipping organization-specific business rules hardcoded in application source.
- Storing credentials, personal customer records, or tenant URLs inside version control.
- Replacing deterministic validation or arithmetic with unconstrained model prompts.
