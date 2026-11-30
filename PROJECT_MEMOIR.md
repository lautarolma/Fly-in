# Fly-in — Project Memoir

This document is the engineering companion to [`README.md`](README.md). The README is the user
manual: how to build, run and read the output. This memoir explains **why** the implementation is
shaped the way it is: the problem model, the architecture, the domain invariants, the design
decisions and the verification strategy.

It is intentionally self-contained. The working design archive (specification, plans, schedule and
comparative study) is kept outside the submitted repository; nothing in this memoir requires access
to it.

---

## 1. Project at a Glance

Fly-in is a 42 curriculum project. A fleet of drones must travel from a unique `start_hub` to a
unique `end_hub` over a weighted, capacitated graph. Time is discrete: each simulation turn is a
line of output. The objective is to minimize the **makespan** — the turn in which the last drone
arrives — while respecting every capacity, transit and output rule.

The implementation follows strategy **E2**:

1. exact shortest paths (Dijkstra, with A\* available behind the same interface);
2. a bounded set of candidate routes (at most four);
3. a makespan lower bound to rank route subsets;
4. a capacity-reserving scheduler that simulates candidate subsets and keeps the shortest valid one;
5. an independent validator that re-derives the rules from the official output.

The problem is a capacitated Multi-Agent Path Finding (MAPF) variant with multi-turn transit. It is
NP-hard, so the project does not claim global optimality. It prioritizes **feasibility first**,
then engineering quality, then measured optimization.

### Delivery status

| Area | Status |
|---|---|
| F0–F4 — tooling, parser, pathfinding, simulation, output and visual panel | complete |
| F5 — candidate routes, makespan bound and ETA assignment | complete |
| F6 — per-turn capacity arbitration, deadlock detection and validated subset selection | complete |
| F7 — independent schedule validator | complete |
| F8 — delivery documentation, benchmarks and defense material | in progress |
| F9 — optional Space-Time A\* / challenger-specific optimization | not implemented |

The measured benchmark table lives in the README. The challenger map is solved in 40 turns, which
beats the subject's reference record of 45, but that result comes from the E2 heuristic — not from
the optional F9 extension.

---

## 2. Problem Model

### 2.1 Graph and time

- A graph `G = (V, E)` where vertices are zones and edges are bidirectional connections.
- Time advances in discrete turns `t = 1, 2, 3, ...`.
- All drones decide and move simultaneously within a turn.
- A turn is executed in three phases: **decide**, **apply** and **commit**. No decision observes a
  half-updated state.

### 2.2 Zone and connection rules

| Element | Rule |
|---|---|
| `normal` zone | entering costs 1 turn |
| `priority` zone | entering costs 1 turn; used only as a tie-break |
| `restricted` zone | entering costs 2 turns; the first turn is spent in transit on the connection |
| `blocked` zone | impassable; pruned from the navigable graph |
| Zone capacity | `max_drones`, default 1; `start_hub` and `end_hub` are uncapped |
| Connection capacity | `max_link_capacity`, default 1; bidirectional |
| Connection identity | canonical key `tuple(sorted((a, b)))`, so `a-b` and `b-a` are the same edge |

The entry cost belongs to the **destination**, not to the edge. `priority` is not a zero-cost zone;
it only decides ties between routes of equal cost.

### 2.3 Restricted transit

A move toward a `restricted` zone does not land immediately. The drone occupies the connection for
the transit and **must** land in the destination on the next turn. It cannot wait on the connection.

By default the connection capacity is occupied for the whole transit period (decision D2b), which is
the literal reading of the subject and is safe under both plausible interpretations: reserving more
capacity can cost a turn of pipelining, but it never exceeds a capacity. The duration is isolated
behind `transit_occupies_full_period` so the alternative can be measured without rewriting the
simulator.

### 2.4 Capacity release and swaps

Capacity is evaluated **after** the drones that leave a zone have released their slots in the same
turn. This makes a swap between two adjacent zones legal in one turn when both capacities allow it.
Evaluating capacity before releasing departures would reject valid swaps and inflate the makespan.

### 2.5 Start and end

`start_hub` and `end_hub` are the only uncapped zones. The parser does not create the fleet:
`ParsedMap` holds only map facts, and `make_fleet` creates fresh `D1..DN` drones at simulation start.
Keeping runtime state out of the parsed map prevents a second benchmark run from starting with
already-delivered drones.

---

## 3. Architecture

### 3.1 Pipeline

```
 map file
    │
    ▼
 parsing ──────────────► ParsedMap (graph + facts + unprunded snapshot)
    │
    ▼
 domain graph ─────────► zones, connections, capacities, neighbours
    │
    ▼
 pathfinding ──────────► shortest paths and distances
    │
    ▼
 route builder ────────► up to k distinct candidate routes (k ≤ 4)
    │
    ▼
 estimator ────────────► admissible makespan lower bound (JUDGE 1)
    │
    ▼
 scheduler ────────────► subset choice + ETA assignment + silent validation
    │
    ▼
 simulation ───────────► per-turn decide/apply/commit + official lines
    │
    ▼
 validator ────────────► independent re-derivation (JUDGE 2)
    │
    ▼
 stdout                 official lines, byte-for-byte
```

The optional ANSI panel runs on **stderr** and is fed by an observer injected by the CLI. The
simulator never imports the renderer, and stdout never contains ANSI codes or extra prose.

### 3.2 Module responsibilities

| Module | Single responsibility | It does **not** do |
|---|---|---|
| `parsing/parser.py` | text → `ParsedMap`; strict syntax; line + cause errors | create drones, route or simulate |
| `parsing/input_rules.py` | input validation and reachability on the pruned graph | audit a schedule |
| `domain/` | immutable zones, connections, graph queries and drone FSM | parse, search or simulate |
| `pathfinding/` | Dijkstra and A\* behind a `PathFinder` interface | know about drones or turns |
| `routing/route_builder.py` | generate up to k distinct routes with a positive penalty | assign drones to routes |
| `routing/estimator.py` | `route_bound`, bottleneck capacity and fleet bound | choose a subset |
| `routing/scheduler.py` | route-subset policy, allocation and validated retries | advance the clock |
| `routing/allocator.py` | ETA-greedy per-drone route vector | generate routes |
| `simulation/` | turn arbitration, reservations, deadlock detection | choose routes or parse maps |
| `validation/validator.py` | independent audit of official lines | import simulation logic |
| `rendering/` | official-line formatter and optional ANSI panel | mutate the simulation |

The dependency direction is one-way. The validator consumes only the official lines plus immutable
map facts; it does not call the simulator, the scheduler or the estimator.

### 3.3 Why this separation

- **Testability:** each layer can be tested alone. Parser tests use strings, pathfinding tests use
  hand-built graphs, simulation tests use small maps, and the validator can be fed synthetic lines.
- **Replaceability:** a different pathfinder (for example a future Space-Time A\*) can be plugged
  behind the same interface without touching the simulator.
- **Defensibility:** every layer is a self-contained topic that can be explained in a review.
- **Correctness:** the independent judge catches a class of bug that a simulator testing itself
  cannot catch.

---

## 4. Domain Invariants

These are the rules that must hold on every accepted schedule. They are enforced by construction,
by tests, and finally by the independent validator.

1. **Restricted transit:** a drone entering a `restricted` zone occupies the connection, emits the
   transit token on departure, and lands in the destination on the next turn.
2. **Swap:** a drone that leaves a zone frees its slot in the same turn, so capacity is checked after
   departures.
3. **Zone capacity:** no zone exceeds `max_drones` at the end of any turn.
4. **Connection capacity:** no connection exceeds `max_link_capacity` in any turn of its transit
   window.
5. **Uncapped hubs:** `start_hub` and `end_hub` are never capacity-limited.
6. **Reachability:** if `end_hub` is unreachable after pruning `blocked`, the program aborts with a
   clear error instead of looping.
7. **Output format:** one line per turn, no turn prefix, space-separated tokens.
8. **Transit token:** `D<id>-<origin>-<destination>` in travel direction, using the exact zone names
   from the input.
9. **Waiting and delivery:** waiting drones are omitted; delivered drones are never re-emitted.
10. **Atomic commit:** no drone is in two places or half-landed at the end of a turn.
11. **Deadlock:** a turn with no events and no transit is a controlled failure, not an empty line and
    not an infinite loop.
12. **Reservations:** link slots are write-once and pending arrivals are reserved, so two attempts
    cannot silently share a slot.

The validator's eleven checks cover the observable side of these invariants: output coherence, full
delivery, deadlock, zone capacity, link capacity, uncapped hubs, leaver-frees-capacity, restricted
transit, turn cost, blocked-zone pruning and atomic commit.

---

## 5. End-to-End Execution

### 5.1 Input

`load_map(path)` is the only public entry point. It performs:

1. syntax parsing (`parse_map`);
2. semantic input validation (`validate_input`);
3. reachability on the pruned graph (`check_reachability`).

Errors carry the line number and the cause. The CLI turns `FileNotFoundError`, `MapError`, `OSError`
and pipeline errors into a message on stderr and a non-zero exit code.

`ParsedMap` keeps an unprunded snapshot of zone declarations, all zones and all connection
declarations. Input validation uses that snapshot so a legal reference to a `blocked` zone is not
mistaken for an unknown zone. The navigable graph itself is pruned.

### 5.2 Candidate routes

`RouteBuilder` asks Dijkstra for the shortest route, then adds a positive penalty to the internal
zones of the chosen route and searches again. Start and goal are common to every route and are not
penalized.

The number of candidates is bounded by `min(k, 4, nb_drones)`. The cap keeps subset enumeration
tractable: at most `2^4 - 1 = 15` non-empty subsets. Penalizing internal zones is a deliberate
alternative to node-disjoint paths: zones can have capacity greater than one, so discarding every
shared zone would leave small maps without enough candidates.

### 5.3 Makespan bound (JUDGE 1)

For a route with travel cost `cost`, `load` drones and bottleneck capacity `cap`, the bound is:

```
route_bound(cost, load, cap) = cost + ceil(load / cap) - 1
```

The bottleneck is the minimum capacity among the route's zones and connections. The bound collapses
to the classic lem-in expression when `cap = 1`. It is admissible for the tested mandatory maps: it
never exceeds the real makespan. It is a lower bound, not a schedule.

### 5.4 Scheduler and validated selection

The scheduler enumerates every non-empty subset of candidates, ranked by:

1. lower bound;
2. number of routes;
3. candidate order.

`Allocator` then gives each drone the route whose bound is smallest after accepting it:
`route_bound(cost, load + 1, cap)`. Ties go to the less-loaded route and then to candidate order, so
the assignment is deterministic.

`plan_validated` simulates each ranked subset silently, catches `DeadlockError`, rejects attempts
that do not finish at `end_hub`, and keeps the attempt with the fewest real lines. Ties keep the
earlier subset. If every attempt fails, the last deadlock is re-raised. The winning fleet is returned
fresh so the CLI can simulate it again only when `--visual` needs to paint it. Failed retries never
produce output or render a turn.

### 5.5 Simulation

The simulator owns the per-turn state machine:

- advance forced landings;
- collect proposals from waiting drones;
- release every candidate's origin before checking arrivals;
- approve a proposal only if the destination zone (including pending arrivals) and the whole link
  window are free;
- commit the new state atomically;
- emit the official token through the formatter.

Dijkstra distances to `end_hub` are used only to order proposals: drones closer to the goal are
considered first. This is a deterministic arbitration rule, not a second pathfinder.

### 5.6 Validator (JUDGE 2)

`Validator` re-derives positions, departures, leavings, landings, link usage and structural errors
from the official lines. It shares no simulation code. It then runs eleven checks and returns every
violation, not just the first one, so a failure produces a complete autopsy.

The CLI calls `Validator.validate(lines)` **before** printing. If the schedule is invalid, stdout is
empty and the process exits with code 1. The evaluator therefore never sees an invalid schedule from
a successful run.

---

## 6. Design Decisions

| ID | Decision | Consequence |
|---|---|---|
| **D1** | Transit token is `D<id>-<origin>-<destination>` in travel direction | exact zone strings, unambiguous for the evaluator |
| **D2** | Transit consumes connection capacity | matches "occupies the connection during transit" |
| **D2b** | Occupancy covers the whole transit by default, behind a flag | safe under both readings; alternative can be measured |
| **D3** | Benchmark maps are the ones provided by the user | no reconstruction of figures; official maps are the source |
| **D4** | Mandatory maps before the optional challenger | correctness and grading first; bonus only after the core |
| **D5** | No turn prefix in output | one line per turn, only movement tokens |
| **D6** | Input validation lives in `parsing/input_rules.py` | separate from the schedule validator |
| **D7** | The parser does not create the fleet | `make_fleet` gives fresh runtime state per run |
| **D8** | Metadata is strict | unknown key, wrong line or empty/non-integer value is an error |
| **D9** | Edge rules for `nb_drones`, start/end metadata and colors | `nb_drones=0` errors, start/end `max_drones` ignored, unknown color falls back |
| **D10** | `ParsedMap` carries an unprunded snapshot | input validation can see declarations that the navigable graph pruned |

A note on D2b: the subject says the drone occupies the connection "during transit" but does not
state whether that means one turn or both. The project chooses the conservative full-period default,
which cannot under-reserve capacity. The flag exists to compare makespans, not because the decision
is still open.

---

## 7. Functional Inventory

| Requirement area | Implemented behaviour | Main modules |
|---|---|---|
| Parse (`REQ-PARSE`) | first-line `nb_drones`, hubs, metadata, comments, strict metadata | `parsing/parser.py` |
| Input validation (`REQ-VALID`) | one start/end, unique names, valid types, positive capacities, connection refs, duplicate links, blocked pruning | `parsing/input_rules.py` |
| Reachability (`REQ-REACH`) | abort with a clear error when `end_hub` is isolated | `parsing/input_rules.py` |
| Zones (`REQ-ZONE`) | destination-based enter costs; `priority` tie-break; `blocked` impassable | `domain/zone.py` |
| Connections (`REQ-CONN`) | bidirectional edges, canonical key, default capacity | `domain/connection.py`, `domain/graph.py` |
| Simulation (`REQ-SIM`) | discrete turns, simultaneous movement, decide/apply/commit | `simulation/simulator.py` |
| Capacities (`REQ-CAP`) | zone and link enforcement, uncapped start/end | `simulation/reservation_table.py` |
| Swaps (`REQ-SWAP`) | release-before-reserve | `simulation/simulator.py` |
| Restricted transit (`REQ-TRANSIT`) | link occupancy, forced landing, D2b flag | `simulation/simulator.py` |
| Output (`REQ-OUT`) | one line per turn, no prefix, transit token, waiting omitted | `rendering/formatter.py` |
| Visual (`REQ-VIS`) | optional ANSI panel on stderr; stdout stays pure | `rendering/renderer.py`, `cli.py` |
| CLI (`REQ-CLI`) | map path, `--visual`, exit 0/non-zero | `cli.py` |
| Build (`REQ-BUILD`) | Makefile targets, lint, README contract | `Makefile`, `README.md` |
| Errors (`REQ-ERR`) | line + cause, controlled exits, context managers | `parsing/errors.py`, `cli.py` |
| Benchmarks (`REQ-BENCH`) | ten maps measured; table in README | `maps/`, README |
| Objective (`REQ-OBJ`) | all drones delivered; makespan minimized by validated selection | scheduler, simulator, validator |

The optional visual requirement is satisfied by the per-turn ANSI panel, not by a graphical
interface. The official output is the parseable contract.

---

## 8. Verification Strategy

### 8.1 Two independent surfaces

| Surface | When | Module | What it proves |
|---|---|---|---|
| Input validation | before simulation | `parsing/input_rules.py` | the map is syntactically and semantically usable |
| Schedule audit | after simulation | `validation/validator.py` | the produced lines satisfy the domain rules |

They are deliberately separate. Input validation is not allowed to become a simulator, and the
schedule validator is not allowed to import simulator decisions.

### 8.2 Test suite

The suite is organized around behaviour, not around files:

- parser and input-rule tests for every accepted form and every rejected edge;
- pathfinding tests for costs, ties and restricted zones;
- reservation-table tests for write-once slots and pending arrivals;
- simulator tests for swaps, transit, forced landing, deadlock and capacities;
- routing tests for candidate generation, bound admissibility, allocation determinism and validated
  retries;
- validator tests for each check and for synthetic invalid schedules;
- end-to-end tests over the mandatory maps, with golden output where relevant;
- CLI tests for stdout purity and exit codes.

Current state at this commit:

```
uv run pytest          → 309 passed
make lint-strict       → flake8 clean + mypy --strict clean (53 files)
```

### 8.3 Benchmark evidence

All ten maps exit with code 0, no stderr and the expected line count. The README contains the
measured turns and the subject targets. The hard maps are comfortably below their ceilings, and the
challenger map is solved in 40 turns against the reference 45.

The benchmark result is evidence of the E2 heuristic's quality on the provided maps, not a proof of
optimality. It is also not the optional F9 Space-Time A\* result.

---

## 9. Limits and Trade-offs

- **Heuristic, not optimal:** the problem is NP-hard; the project optimizes the tested maps, not all
  graphs.
- **Bounded candidates:** at most four routes and fifteen subsets. This keeps runtime and reasoning
  manageable, but a globally better combination outside the candidate set is not considered.
- **Penalty-based diversity:** candidate generation is a positive-penalty heuristic, not a complete
  enumeration of disjoint paths.
- **A\* is available but not the default pipeline:** Dijkstra is the shipped pathfinder. A\* is
  implemented and tested behind the interface; claiming otherwise would overstate the design.
- **Validator scope:** the judge re-derives the observable schedule from the official lines and map
  facts. It is independent from the simulator, but it is still a program; the test suite and the
  gate are what make it trustworthy.
- **D2b ambiguity:** the full-period default is conservative. The alternative duration is available
  behind a flag for measurement, not silently mixed into the default policy.
- **No external graph library:** `networkx` and `graphlib` are forbidden. The graph, heap-based
  Dijkstra and the reservation logic are implemented with the standard library.
- **Optional F9 not implemented:** no time-expanded Space-Time A\*, no challenger-specific search.
  The 40-turn challenger result comes from the E2 pipeline.

---

## 10. References

- 42 *Fly-in* subject, version 1.6 — mandatory chapters VI–VIII and submission chapter X.
- E. W. Dijkstra, *A note on two problems in connexion with graphs* (1959).
- P. E. Hart, N. J. Nilsson and B. Raphael, *A Formal Basis for the Heuristic Determination of
  Minimum Cost Paths* (1968).
- Multi-Agent Path Finding literature for the capacitated MAPF framing.
- lem-in makespan bounds for the single-capacity case.
- Python 3.10+ standard library documentation.
- `pytest`, `mypy`, `flake8` and `uv` documentation for the verification and build workflow.

The project deliberately does not cite its private design archive as a requirement to understand
the implementation. This memoir and the README are the public explanation of the delivered code.
