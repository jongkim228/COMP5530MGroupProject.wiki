# Repo guide

A longer explanation of how this repository is organised and how to use it. For the quick version, see the README in the repo.

## Who owns what

| Area | Folder | Owner |
|---|---|---|
| Task 1: Base mobility | `src/mobility/` | Krish |
| Task 2: Single arm | `src/arm/` | Kito |
| Task 3: Hand | `src/hand/` | Jong-hyun |
| Task 4: Bimanual | `src/bimanual/` | Kavisha |
| Task 5: LLM planning | `src/planning/` | Samuel |
| Shared collision checker | `src/collision/` | TBD |
| Shared robot model + scene | `models/` | TBD |
| CI + testing pipeline | `.github/workflows/` | TBD |

## Folders in more detail

### `models/`
Holds the **only** copy of the robot. If everyone tests on a slightly different robot, nothing fits together at integration.
- `robot.xml`: the full robot. Load this, never copy it.
- `scenes/`: the shared scene (rooms, table, objects, seated user) plus personal test scenes. A personal scene should *include* `robot.xml` rather than paste it in.
- Changing the robot model? Tell the group first; it affects everyone.

### `src/common/`
Shared pieces every task uses:
- **Interfaces:** the functions each task offers the others (see below)
- **Stubs:** simple fake versions of those functions, so you can test against a teammate's work before it exists
- **Shared types:** e.g. what a plan or a result looks like

### `src/collision/`
One shared collision checker: "is this robot pose safe?" Each task adds its own checks (base vs room, arm vs wheelchair/user, fingers vs object, arm vs arm), but there is only one module so everyone gets the same answer.

### Task code folders (`src/mobility/`, `src/arm/`, `src/hand/`, `src/bimanual/`, `src/planning/`)
Each task's own code. Keep MuJoCo details inside your folder; others should only call your interface functions.

### `tests/`
- `unit/`: one test file per module, testing single functions. Fast; run on every push.
- `integration/`: several tasks running together in the shared scene. Slower; run on `main`.
- `fixtures/plans/`: example plans from task 5 that everyone can use as test input.

### `examples/`
Short scripts that show something working (e.g. both arms reaching a box). Good for supervisor meetings and for recording poster videos.

### `docs/`
- `architecture.md`: diagrams of how the tasks depend on each other, plus the interface table.
- `conventions.md`: units, frames, timestep, naming. Read before writing code that talks to another task.
- `decisions.md`: the decision log, one file for the whole group (see below).

Meeting minutes, references and AI-usage logs live in this wiki: see [[Meetings]], [[References]] and [[AI Usage Disclosure]].

## How tasks talk to each other (interfaces)

Each task offers the others **a few functions they can call**. Agreeing them early means everyone can build at the same time.

Think of it like a menu: you don't need to know how the kitchen cooks, only what you can order and what you get back.

| Task | Function | You give it | You get back |
|---|---|---|---|
| 2. Arm | `solve_ik(arm, target)` | which arm and where to reach | joint angles |
| 3. Hand | `grasp(hand, object)` | which hand and which object | `True` if it worked |
| Collision | `is_valid(pose)` | a robot pose | `True` if nothing collides |
| 1. Base | `is_reachable(object)` *(name TBC)* | an object | `True` if an arm can reach it |
| 5. LLM | a plan | a command, e.g. "pour water" | a list of steps |

Until the real function is ready, its owner puts a stub in `src/common/` that returns a fixed answer. Build against the stub; nothing changes when the real one arrives.

**Every task reports results the same way:**

```python
{"success": False, "task": "grasp", "reason": "object_slipped"}
```

This lets the LLM re-plan after a failure and lets us count where things go wrong for the evaluation.

## Everyday workflow

1. Pick a card from **This sprint** on the Kanban board and move it to **In progress**.
2. Create a branch: `git checkout -b task4/arm-distance-check`
3. Write the code **and** its unit test.
4. Run `pytest` and `ruff check .` locally.
5. Commit: `task4: add arm distance check`
6. Push and open a pull request linked to the card (`closes #12`).
7. One teammate reviews; CI must pass; then merge.
8. Move the card to **Done**.

## Documentation habits

**Decision log** (`docs/decisions.md`): made a choice of library, algorithm or approach, or changed a plan? Add an entry at the bottom in this format:

```markdown
# Capsules for arm collision shapes (Task 4)

- **Date:** 2 December 2026
- **Decision:** Use simplified capsules instead of full meshes for arm collision checks.
- **Alternatives considered:** Full meshes; spheres.
- **Reason:** Much faster distance checks; accurate enough with a 5 cm margin.
```

Never delete an entry: if a decision changes, add a new one and note which earlier decision it replaces. That history is what the project-management marks look for.

**References** ([[References]] in this wiki): add the link, why it matters, and which task or card it's for.

**Testing rules:**
- Every function gets a unit test.
- Every bug gets a test before it's fixed, so it can't come back.
- Never merge with CI failing; fixing a broken `main` comes first.