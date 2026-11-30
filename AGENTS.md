# AGENTS.md — working agreements for AI agents (Fly-in)

## Source of truth (read before acting)
1. `~/Python/Subjects/Fly-in/Fly-in Subjct.md` — the subject. **It always wins.**
2. `README.md` — public usage, output contract and benchmark table.
3. `PROJECT_MEMOIR.md` — public architecture, invariants, decisions and verification.
4. Local design archive: `notes/Fly-in-docs/` (ignored by git, not part of the submission). Use it
   only as working context; never link it from the README or the memoir.

## Hard rules
- Package layout: `src/flyin` (src layout). Import as `flyin.*`.
- Runtime deps = **zero**. stdlib only. Graph libraries (`networkx`, `graphlib`) are **forbidden**.
- Every function typed. `make lint-strict` (flake8 + `mypy --strict`) must stay green.
- Commits: Conventional Commits, atomic. Never add AI attribution/Co-Authored-By.
- Never let `main` be broken: work on branches, keep tests + lint green per commit.

## Domain contract (do not drift)
- Entering a zone costs by the **destination** type: `normal`=1, `priority`=1 (tie-break only),
  `restricted`=2, `blocked`=impassable.
- Capacity is evaluated **after** leavers free their slots (enables swaps, same turn).
- `restricted` transit occupies the connection and **must** arrive next turn (no waiting).
- Output: one line per turn, **no turn prefix**, waiting drones omitted, delivered drones never
  re-emitted. Transit token: `D<id>-<origin>-<destination>` (travel direction).
- The schedule `Validator` is an **independent** judge: it re-derives rules and shares **no logic**
  with the simulator. Input validation lives in `parsing`, not in the validator.

## Workflow per task
Context (files/layers) + contract (signature/in/out) + **tests it must satisfy** + explain
trade-offs. Review before committing.
