*This project has been created as part of the 42 curriculum by laviles.*

# Fly-in

## Description

Fly-in routes a set of drones from a unique `start_hub` to a unique `end_hub` over a weighted,
capacitated graph, in the fewest possible simulation turns (makespan). Movement is discrete and
simultaneous; zones and connections have capacities; `restricted` zones cost two turns to enter.

The engine follows strategy **E2**: exact shortest paths (Dijkstra/A\*) → k candidate routes →
makespan estimator → capacity-reserving scheduler → independent schedule validator.

The companion document [`PROJECT_MEMOIR.md`](PROJECT_MEMOIR.md) explains the architecture,
the domain invariants, the design decisions and the verification strategy. It is not required to
build or run the project.

## Instructions

```bash
make install              # uv sync — install dependencies into .venv
make run MAP=maps/easy/01_linear_path.txt
make debug                # run under pdb
make lint                 # flake8 + mypy (subject flags)
make lint-strict          # flake8 + mypy --strict
make test                 # pytest
```

Direct usage:

```bash
uv run fly-in maps/easy/01_linear_path.txt
python -m flyin maps/easy/01_linear_path.txt
```

Add `--visual` to paint the per-turn state on **stderr**. The official output remains on **stdout**,
byte-for-byte free of ANSI codes and extra text:

```bash
uv run fly-in maps/hard/03_ultimate_challenge.txt --visual
```

The program prints one line per simulation turn (space-separated drone movements) and exits with
code `0` on success, non-zero on any input error.

### Example

Input (`maps/easy/01_linear_path.txt`):

```
nb_drones: 2
start_hub: start 0 0 [color=green]
end_hub: goal 5 0 [color=yellow]
hub: mid 2 0 [zone=normal color=blue]
connection: start-mid
connection: mid-goal
```

Output:

```
D1-mid D2-mid
D1-goal D2-mid
D2-goal
```

### Reading the output

Each **line is one simulation turn**. There is no turn prefix: the line count is the number of turns
the simulation needed. Tokens are space-separated and use one of two forms:

- `D<id>-<zone>` — the drone entered that zone during this turn.
- `D<id>-<origin>-<destination>` — the drone left `origin` and is now in transit toward the
  `restricted` zone `destination`. It must land there on the next turn.

Drones that wait, or that are already delivered, are omitted. A delivered drone is never emitted
again. Inside a line, drones are ordered by numeric ID (`D1`, `D2`, `D10`, not `D1`, `D10`, `D2`).

A drone may appear **twice in the same turn** only when a forced landing and its immediate next
departure coincide. The landing token comes first, then the departure token. For example, an excerpt
from `maps/hard/03_ultimate_challenge.txt`:

```
D1-dist_gate1 D5-dist_gate3
...
D4-overflow1 D4-overflow1-overflow2
D4-overflow2
```

- On the first line, `D1` and `D5` enter the distribution gates. The other drones are still waiting
  at `start`, so they do not appear.
- `D4-overflow1` is the forced landing in `overflow1` after a transit.
- `D4-overflow1-overflow2` means `D4` immediately leaves `overflow1` toward the `restricted` zone
  `overflow2` in that same turn. The next line, `D4-overflow2`, is its forced landing.
- Two tokens for one drone in one turn are valid only in this landing-then-departure case; the
  independent validator rejects any other duplication.

## Performance Benchmarks

Measured with `uv run fly-in <map>` on 2026-11-30. Every map exited with code `0`, produced the
expected number of lines and wrote nothing to stderr. Targets come from the subject (v1.6, §VII.7).

| Map | Drones | Target | Measured | Result |
|---|---:|---:|---:|---|
| `easy/01_linear_path.txt` | 2 | ≤ 6 | **4** | pass |
| `easy/02_simple_fork.txt` | 4 | ≤ 8 | **4** | pass |
| `easy/03_basic_capacity.txt` | 4 | ≤ 6 | **4** | pass |
| `medium/01_dead_end_trap.txt` | 5 | ≤ 12 | **8** | pass |
| `medium/02_circular_loop.txt` | 6 | ≤ 15 | **14** | pass |
| `medium/03_priority_puzzle.txt` | 5 | ≤ 12 | **6** | pass |
| `hard/01_maze_nightmare.txt` | 8 | ≤ 30 | **13** | pass |
| `hard/02_capacity_hell.txt` | 12 | ≤ 35 | **16** | pass |
| `hard/03_ultimate_challenge.txt` | 15 | ≤ 45 | **26** | pass |
| `challenger/01_the_impossible_dream.txt` | 25 | beat 45 | **40** | bonus |

The challenger result beats the subject's reference record of 45 turns. It is a bonus measurement,
not a claim that the optional Space-Time A\* extension has been implemented: the shipped pipeline
uses the E2 heuristic (Dijkstra candidates + bound + validated scheduling).

To count a map's turns:

```bash
uv run fly-in maps/hard/03_ultimate_challenge.txt | wc -l
```

## Architecture and Design

The pipeline is unidirectional and each layer has one reason to change:

```
map file → parsing → domain graph → pathfinding → route builder → estimator
         → scheduler → simulation → independent validator → official output
```

The **scheduler** enumerates the bounded candidate subsets, simulates each one silently, discards
deadlocks and non-delivering attempts, and keeps the schedule with the fewest real turns. The CLI
then prints that winning schedule. The **validator** is an independent judge: it re-derives positions,
capacities and transit rules from the official lines and shares no simulation logic. It gates stdout
before anything is printed, so an invalid schedule never reaches the evaluator.

`PROJECT_MEMOIR.md` covers the full architecture, the invariant list, the D1–D10 decisions, the
requirement-to-module map and the limits of the current heuristic. The benchmark table above is the
single source of measured performance.

## Resources

- 42 *Fly-in* subject (v1.6) — maps, capacity rules and output format.
- Graph algorithms: Dijkstra, A\*, node-disjoint paths.
- Scheduling: makespan bounds (lem-in style) and capacity reservations.
- [`PROJECT_MEMOIR.md`](PROJECT_MEMOIR.md) — architecture, invariants, decisions and verification.
- **AI usage:** AI agents (opencode + SDD) were used for scaffolding, tests and docs; all algorithm
  design, invariants and defense decisions were made and reviewed by the author.

## Structure

```
src/flyin/        domain · parsing · pathfinding · routing · simulation · validation · rendering
tests/            unit · integration · fixtures
maps/             easy · medium · hard · challenger
PROJECT_MEMOIR.md architecture, invariants, decisions and verification
Makefile          install · run · debug · clean · lint · lint-strict · test
```
