# 2026 Agentic Verification & Spec-Driven Development Research

## 1. Closing the Plan-to-Receipt Gap

Spec-driven coding workflows in 2026 frequently generate long Markdown design docs that drift immediately during implementation because nothing executes the plan's assertions before turn completion. Rigor v2 closes that gap mechanically: `hooks/rigor-gate.sh` blocks multi-file sprawl until `.rigor.md` names Question 0, Flawless criteria, and Must-Not failure modes with backtick shell commands, and `bin/rigor-run` executes every check into `.rigor.receipt.tsv` bound to the SHA-256 of the plan.

## 2. Evidence Doctrine (`V1–V14`) & Anti-Bloat Balance

- **Broken-Fixture Testing (`V11`):** Every gate script ships with `--self-test` proving it rejects a known-bad fixture and accepts a known-good fixture.
- **Ponytail Counterweight:** Pairing Rigor with `canon/PONYTAIL.md` ensures pre-work thought produces smaller, simpler code rather than enterprise boilerplate.
