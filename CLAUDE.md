# CLAUDE.md

See **[AGENTS.md](./AGENTS.md)** for the full working agreements and domain contract.

Quick reference for this project (Fly-in, 42, strategy E2):

- Layout: `src/flyin` (src layout), tests in `tests/`.
- Zero runtime dependencies; stdlib only; `networkx`/`graphlib` forbidden.
- Tooling: `uv` + `flake8` + `mypy --strict` + `pytest`. Run `make lint` / `make test`.
- Public docs: `README.md` + `PROJECT_MEMOIR.md`. The subject (`~/Python/Subjects/Fly-in/`) always wins.
- The working design archive lives in `notes/Fly-in-docs/` (ignored); it is not part of the submission.
- Conventional Commits, atomic; no AI attribution.
