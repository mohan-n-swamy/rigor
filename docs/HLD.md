# High-Level Design (HLD) — Rigor v2 — Pre-Work Specification & Stop-Time Evidence Gates

Mechanical pre-work specification (`rigor-gate.sh`), executable checklist receipt verification (`bin/rigor-run` -> `.rigor.receipt.tsv`), and Stop-time evidence enforcement (`evidence-gate.sh`) for Claude Code and AI software engineering harnesses.

## 1. System Topology

```mermaid
flowchart LR
    Prompt["Task Prompt"] --> Pre["hooks/rigor-gate.sh"]
    Pre -->|"requires"| Doc[".rigor.md (Q0 + Q1..Q6)"]
    Doc --> Run["bin/rigor-run"]
    Run --> Receipt[".rigor.receipt.tsv (SHA-256)"]
    Receipt --> Stop["hooks/evidence-gate.sh"]
```

## 2. Architectural Decisions and Rejected Alternatives

| Decision | Why It Holds | Rejected Alternative |
|---|---|---|
| Executable backtick checks in `.rigor.md` (`bin/rigor-run`) | Turns prose requirements into machine-run exit codes bound to the SHA-256 of the specification. | Unchecked prose checklists ticked by hand |
| Pair Rigor with Ponytail anti-bloat rules | Prevents thoroughness from degenerating into over-engineered abstractions. | Unbounded ceremony on 5-line fixes (`rigor: small` escape hatch) |

## 3. Data Flow and Failure Boundaries

1. **Configuration Boundary:** Startup validates `.env` variables and declarative config schemas before accepting traffic or running scheduled jobs.
2. **Adapter Boundary:** External services (databases, chat channels, HRMS, warehouses, or LLM providers) sit behind explicit adapter modules so failures stay isolated and testable with local mocks.
3. **Observability and Audit:** State transitions and job executions emit structured logs and deterministic status records rather than mutating state silently.

## 4. Scaling Notes

- **1x to 10x load:** Single-node Docker Compose or process supervisor handles standard team workloads with indexed database queries and bounded worker concurrency.
- **First bottleneck at 10x+:** High-frequency webhook or batch ingestion queues; mitigate by separating the stateless HTTP receiver from background worker processes sharing Redis or PostgreSQL locks.
