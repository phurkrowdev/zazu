# Contributing to Zazu

## Principles
- Constitutional alignment is mandatory.
- Subsystems must remain orthogonal.
- No subsystem may rewrite its constraints.
- All changes require scenario tests.

## Workflow
1. Fork or branch from `main`.
2. Add or modify code in `subsystems/`, `orchestrator/`, or `tools/`.
3. Write scenario tests under `/tests`.
4. Run local safety suite.
5. Submit PR with rationale, subsystem impact notes, and traceability.

