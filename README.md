*This project has been created as part of the 42 curriculum by laviles.*

# Fly-in

## Description

Fly-in routes a set of drones from a unique `start_hub` to a unique `end_hub` over a weighted,
capacitated graph, in the fewest possible simulation turns (makespan). Movement is discrete and
simultaneous; zones and connections have capacities; `restricted` zones cost two turns to enter.

The engine follows strategy **E2**: exact shortest paths (Dijkstra) → k candidate routes →
makespan estimator → capacity-reserving scheduler → independent schedule validator. An `A*`
pathfinder is implemented and tested behind the same `PathFinder` interface, but the shipped
pipeline uses `DijkstraPathFinder`.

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

### Detailed algorithm description

The pipeline is unidirectional and each layer has one reason to change:

```
map file → parsing → domain graph → pathfinding → route builder → estimator
         → scheduler → simulation → independent validator → official output
```

**1. Parsing and input validation.** `load_map()` reads the map with a context manager, parses it
line by line, validates syntax and semantic rules, and checks reachability from `start_hub` to
`end_hub`. Validation is independent from parsing and uses an unpruned snapshot, so a legal
reference to a `blocked` zone is not reported as an unknown zone. Errors report line and cause.

**2. Domain model.** Zones, connections and drones are typed dataclasses. The graph is navigable and
pruned of `blocked` zones. Connection keys are canonical (`tuple(sorted((a, b)))`) so `a-b` and
`b-a` are the same edge. Enter cost is paid by the **destination**: `normal=1`, `priority=1`,
`restricted=2`, `blocked=impassable`.

**3. Pathfinding.** The active pipeline uses `DijkstraPathFinder`. It computes shortest paths with a
`heapq` priority queue and destination-weighted costs. `priority` zones keep cost 1 but win ties.
`AStarPathFinder` is implemented and tested behind the same `PathFinder` interface, using a
reverse-Dijkstra heuristic (`h = dist_to_end`), but it is **not** the default route used by the
current CLI/scheduler pipeline.

**4. Route building.** `RouteBuilder` generates up to `k` candidate routes, with
`k <= min(4, nb_drones)`. It uses positive penalties on internal zones of previously selected routes
to encourage diversity. Start and end are never penalized. This is cheaper than full disjoint-path
enumeration and fits the small candidate budget.

**5. Makespan estimation (JUDGE 1).** `MakespanEstimator` computes an admissible lower bound for a
route/load/capacity assignment:

```text
route_bound(cost, load, cap) = cost + ceil(load / cap) - 1
```

The bottleneck `cap` is the minimum zone/link capacity along the route. The estimator ranks
subsets; it does not move drones.

**6. Scheduling and allocation.** `Scheduler` enumerates non-empty route subsets in deterministic
order `(bound, route_count, candidate_indices)`. For each subset it assigns drones with ETA-greedy
allocation (`Allocator`), then simulates the subset silently. Deadlocks or non-delivering attempts
are discarded. The winner is the valid schedule with the fewest real turns.

**7. Simulation.** `Simulation` runs discrete turns with a decide/apply/commit flow. It enforces
zone/link capacities, release-before-reserve swaps, restricted transit occupancy, pending arrivals,
forced landing, and deadlock detection. It emits official tokens through the formatter.

**8. Independent validation (JUDGE 2).** `Validator` re-derives the schedule from the official lines
and immutable map facts. It shares no logic with the simulator. It checks output coherence, full
delivery, deadlock, zone/link capacities, uncapped hubs, leaver-frees-capacity, restricted transit,
turn cost, blocked impassability and phase/commit coherence. The CLI gates stdout on this validator.

### Visual representation

The visual representation is optional and activated with `--visual`. It writes an ANSI panel to
**stderr** after each turn, so **stdout remains byte-for-byte official** and parseable.

Each panel shows:

- the turn number;
- every zone with its current occupants, colored by zone metadata/type;
- drones currently `in transit` toward a restricted destination;
- the official line for that turn.

Example:

```bash
uv run fly-in maps/easy/01_linear_path.txt --visual 1>/tmp/out.txt 2>/tmp/visual.txt
```

This keeps the evaluator contract intact: `out.txt` contains only the official schedule, while
`visual.txt` contains the human-friendly state trace. The visual layer never mutates simulation
state; the CLI injects an observer callback into `Simulation.run()`.

### Complexity and implementation strategy

- **Dijkstra:** `O((V + E) log V)` per search with a binary heap.
- **RouteBuilder:** up to `k` searches with penalty updates, `k <= 4`.
- **Subset selection:** at most `2^4 - 1 = 15` non-empty subsets.
- **Simulation/validation:** proportional to turns, drones and emitted tokens for the selected plan.

The strategy is correctness-first: parse/validate strictly, simulate with explicit invariants,
select by real validated makespan, and audit with an independent validator before printing.

## Resources

- 42 *Fly-in* subject (v1.6) — maps, capacity rules and output format.
- Graph algorithms: Dijkstra; A\* is implemented/tested behind the same interface, not used by the
  default pipeline.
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
