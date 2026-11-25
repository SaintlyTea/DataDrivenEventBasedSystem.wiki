# System Overview

This page describes the **current structure and intended responsibilities** of the
DataDrivenEventBasedSystem repository.

It is meant to provide orientation:
- where files live
- why they exist
- how the core system works today

This is **not** a final specification. Several parts of the system are still evolving; the
[ADRs](#documentation-structure) record the decisions that are settled.

---

## Purpose of the System

The goal is a **data-driven, event-based foundation**, primarily for **turn-based games**.

- Gameplay behavior is expressed through **events and data**, not tightly coupled logic.
- Complex behavior is **composed from small, generic events**: a Firebolt is `DealDamage` + `ApplyStatus`, not a `Firebolt` class.
- New abilities and mechanics are added as data plus, at most, a small new event type. The core execution machinery does not change to extend the game.
- The system orchestrates execution; concrete behavior lives in the events themselves.

The backend is written in **C++20** and has **no Godot dependency**, so it builds and is tested on its own.
**Godot (GDExtension)** is the planned frontend. The first consumer will be a turn-based card-combat proof of concept.

Other uses (other game types, non-game systems that need deterministic event-driven logic) are possible later, but are not designed for yet.

---

## Current Status

**Built and tested:** the event execution core.
- queueing and execution
- deterministic ordering of reactions
- announcements
- follow-up triggers
- cancellation
- payload propagation, including gathering modifiers
- type-correct context derivation
- loop safety

Catch2 tests cover each part, plus an end-to-end test that plays one full turn with announcements, modifiers, a nested damage calculation and a counterspell.

**Next:**
1. Data loading: how content is stored and loaded. A concept session comes first, then implementation.
2. Units and world state.
3. Targeting.
4. A turn driver.

**Not yet:** Godot integration, real content data, composite (`Sequence`) events.

---

## Directory Structure

```
docs/
├── ADRs/                 Architecture Decision Records
src/
├── main.cpp              Small smoke run
├── Scripts/
│   ├── Constants/        Shared enums (e.g. TargetingStrategy)
│   ├── Handlers/         Execution: queue handler, sorter, firing entry points, targeting
│   ├── Helpers/          Shell-side builders (e.g. Context/ContextBuilder)
│   ├── Models/           Events, contexts, payloads, the queue, event owners
│   └── States/           Global stores (EventStore, ExpressionStore)
└── Tests/                Catch2 tests, one file per area
```

The split:
- **Models** hold data and per-type behavior.
- **Handlers** run the system.
- **Helpers** are the place to extend it without touching the core.
- **States** hold what lives for the whole session.

---

## Core System Components

### Events — `EventBase`, `EventCombatBase`

An event represents **something that can happen**: dealing damage, applying a status, reacting to another event.

- Each event has an `id` (its **definition id**, shared by every instance built from the same definition) and an `instance_id` (this occurrence).
- An event lists the **triggers** it listens to and a **condition** (an expression string). It can also have:
  - a **priority**
  - a **follow-up trigger**, fired after it runs
  - an **announcement trigger**, fired before it runs
- `execute()` is the single gate. An event runs only if it is not cancelled and its condition holds **at that moment**. Subclasses implement `execute_()`; combat events implement `execute_combat_()`.
- `EventCombatBase` adds an owner, a targeting strategy, stacks, duration and cooldown.

Anything that can own events (a unit, an item) implements `IEventOwner`.

### Contexts — `EventContext`, `EventCombatContext`, `ContextBuilder`

A context carries the information an event runs with: what triggered it, the shared loop-safety tracker, and **payloads** (typed data such as `DamageCalcData` or `CancellationPayload`).

- Every queued event gets **its own context, of the type its class needs**, derived from the context that caused it ([ADR-005](https://github.com/SaintlyTea/DataDrivenEventBasedSystem/tree/feature/event-execution/docs/ADRs/ADR-005-context-construction-and-chain-derivation.md)).
- `ContextBuilder` picks the context type from the event's class. Each context class copies only the fields it introduces, then delegates to its base.
- Each payload type declares how it travels into derived contexts ([ADR-008](https://github.com/SaintlyTea/DataDrivenEventBasedSystem/tree/feature/event-execution/docs/ADRs/ADR-008-cancellation-and-propagating-payloads.md))
  - **not at all**
  - **shared** (e.g. cancellations, so a cancel issued deep in a chain is seen everywhere)
  - **copied**
  - **gathered**: shared only with the modifier events of a gathering sub-run, so two calculations never mix.

### Queue — `EventQueue`, `QueuedEvent`

The queue has two lanes ([ADR-003](https://github.com/SaintlyTea/DataDrivenEventBasedSystem/tree/feature/event-execution/docs/ADRs/ADR-003-event-execution.md)):
- **FIFO, patient:** work that waits its turn.
- **LIFO, immediate:** reactions, follow-ups and announcements, which run before anything pending.

Each entry is a `QueuedEvent`:
- the event, held weakly: if it no longer exists when popped (its unit died, say), it is skipped
- its own context
- the context that triggered it
- a flag saying whether it has already announced

### Handler — `EventQueueHandler`

Drains one queue. One handler is one level of a run. For each popped event it:
1. Checks the loop-safety limits.
2. Handles the announcement: the event goes back on the stack with its sorted reactions on top, so they resolve first ([ADR-007](https://github.com/SaintlyTea/DataDrivenEventBasedSystem/tree/feature/event-execution/docs/ADRs/ADR-007-announcement-and-reaction-ordering.md)).
3. Executes the event on its own context.
4. Queues its follow-up reactions.

The handler knows nothing about gameplay.

### Ordering — `EventSorter`

When several events react to one trigger, a fixed **priority chain** orders them ([ADR-004](https://github.com/SaintlyTea/DataDrivenEventBasedSystem/tree/feature/event-execution/docs/ADRs/ADR-004-determenistic-ordering-enqueueing.md)):
1. priority
2. whether the event's owner caused the trigger
3. whether the event's owner is targeted
4. event definition id
5. a type-specific comparison
6. owner definition id
7. registration order
8. owner instance id

The same input always gives the same order.

### Firing — `EventFiring`

The entry points for starting reactions ([ADR-006](https://github.com/SaintlyTea/DataDrivenEventBasedSystem/tree/feature/event-execution/docs/ADRs/ADR-006-event-firing-and-enqueu-entry-points.md)):
- `queue_trigger`: places a trigger's sorted events into the **current** run's immediate lane.
- `fire_trigger`: runs a trigger's events to completion in a **fresh sub-run**.
- `gather_trigger`: like `fire_trigger`, but every answering event is a **modifier** that writes into the caller's gathered payloads. This is how `DealDamage` collects bonuses.

### Stores and conditions — `EventStore`, `Expression`, `ExpressionStore`

- `EventStore` registers events by trigger. Owned events are held weakly, so they disappear with their owner.
- Conditions are strings such as `{"STATUS","burning"}` combined with AND, OR, XOR and NOT. They are evaluated lazily, and parsed expressions are shared through `ExpressionStore` ([ADR-001](https://github.com/SaintlyTea/DataDrivenEventBasedSystem/tree/feature/event-execution/docs/ADRs/ADR-001-expression-evaluator.md), [ADR-002](https://github.com/SaintlyTea/DataDrivenEventBasedSystem/tree/feature/event-execution/docs/ADRs/ADR-002-expression-atom-parsing.md)).

### Loop safety — `EventDepthTracker`

Combos can loop. The run stops them without crashing:
- **Depth:** a maximum nesting depth for sub-runs.
- **Visit tolerance:** limits how often one depth may be re-entered.
- **Width:** a per-handler limit on how often one event definition may execute. Exceeding it **bans** that definition.
  - A banned event still gets a small, configurable number of runs in other handlers, so the rest of a composite can finish.
  - Announcements are counted the same way, since announcing alone never executes or nests.

---

## Example Execution Flow (Firebolt)

This shows how the current model resolves an ability. Composite events are not built yet; that step is marked.

1. The player casts Firebolt. Firebolt is queued with its own context.
2. When it is popped, Firebolt has an announcement trigger (`OnSpellCast`). It goes back on the immediate lane, and the events reacting to `OnSpellCast` are sorted and placed on top of it.
3. The reactions run. Their conditions are judged **now**, so one reaction can enable the next: Ignite sets a target burning, then Flameburst, which needs a burning target, still fires. A reaction may also cancel Firebolt.
4. Firebolt executes. As a composite (planned), it runs its children in order: `DealDamage`, then `ApplyStatus` (Burning).
5. `DealDamage` puts a `DamageCalcData` into a fresh context and calls `gather_trigger`. Every modifier adds to it. If a modifier triggers something of its own (for example its own damage), that runs separately and never touches Firebolt's calculation. The total is then applied.
6. Firebolt's follow-up trigger fires. Those reactions run before any other pending work.
7. Execution continues with the rest of the queue.

This gives:
- announcement-based reactions and counters
- combos whose order matters
- abilities composed from generic parts
- modifiers that stack without interfering
- fully deterministic results

---

## Documentation Structure

- **Overview** (this page): structure and intent.
- **ADRs** (`docs/ADRs/`, listed in the sidebar): the decisions and how the system works, one decision each.
- **Concepts** (`docs/Concepts/`, planned): high-level solution documents for larger features. ADRs refine them.

---

## Contributing

- **Toolchain:** Windows, MinGW GCC, Ninja, CMake. Build with the CMake preset `mingw-gcc-ninja`.
- **Tests:** a separate `tests` executable (Catch2). `tests -s -o results.txt` writes the full report.
- **Git:** feature branches off `dev`, pull requests into `dev`, then `dev` into `main`.
