# ADR-000: Dynamic Abstract Events

**Date:** 2025-10-13  
**Status:** Accepted  
**Scope:** Core Event Architecture (Initial Iteration)

---

## Context
This decision establishes the initial structure and responsibilities of **Effects** (to be renamed **Events**) within the DataDrivenEventBasedSystem.

The system is intended to support a wide range of reactive behavior in turn-based games, such as:
- combat interactions (damage, status effects, modifiers),
- world or story events (time changes, random events),
- system-level reactions (UI updates, input-driven events).

At this stage of development, the primary goal is **flexibility and correctness**, not optimization or final naming.

The core questions addressed by this ADR are:
- What data and state should an effect/event instance own?
- How should events react to triggers and conditions?
- How much logic should live inside the event itself versus external systems?
- How can the design remain extensible while avoiding hard-coded behavior?

---

## Decision
### Terminology (Current State)
- The system currently uses the term **Effect** (`EffectBase`).
- This is a **provisional name**.
- The long-term direction is:
    - `EventBase` as the generic abstraction.
    - Domain-specific specializations (e.g. combat events) layered on top.
- This ADR documents the **first implemented iteration**, not the final taxonomy.

---

### Core Responsibilities of an Effect / Event

An Effect instance represents a **reactive unit of behavior** that:
1. Listens to a trigger.
2. Evaluates whether it is allowed to act.
3. Enqueues and/or executes domain-specific logic when appropriate.

---

### Core Attributes
#### Identity
- **Name**
    - Human-readable identifier for debugging, tooling, and eventual UI use.
- **ID**
    - Currently present as a string field.
    - Its long-term role (instance ID vs base definition reference) is **not finalized**.
    - Retained for now to avoid blocking serialization and lookup experiments.

---

#### Trigger
- Each Effect is associated with a **single trigger string**.
- When that trigger is emitted, the effect becomes eligible for evaluation.
- Trigger categorization (combat / story / system) is **planned but not yet implemented**.

---

#### Conditions
- Effects define **logical conditions** that must evaluate to `true` before acting.
- Conditions are expressed using a **logic expression system** (AND / OR / XOR / NOT).
- Evaluation is performed against the current `EventContext`.

Examples:
- Only trigger if the effect owner is the event source.
- Only trigger on specific weekdays or time ranges.
- Only trigger if certain flags or states are present.

---

#### Host and Source
- **Host**  
    The entity currently holding the effect.
- **Source**  
    The entity or system that created the effect.
- Host and source may be identical or different.
- This distinction is required for:
    - self-effects vs applied effects,
    - ownership checks,
    - later cancellation and dependency logic.

---

#### State & Lifecycle Data

The initial implementation includes support for common gameplay patterns:

- Stacking:
    - `current_stacks`
    - `max_stacks`
    - `enabled_stacks`
- Persistence:
    - whether the effect persists beyond combat
    - whether it resets on combat end
- Time-based control:
    - remaining duration in turns
    - cooldown tracking

**Important:**  
These fields reflect **combat-oriented needs** and may be moved into a specialized combat event base class in the future.

---

### Core Functions

#### `enqueue(context, queue)`
- Entry point when a trigger fires.
- Evaluates conditions.
- If valid, delegates to `_enqueue()` implemented by the concrete effect.
- Enqueueing currently targets the normal FIFO queue.

#### `execute(context, queue, op)`
- Entry point when an operation belonging to this effect is processed.
- Evaluates conditions again (context-sensitive).
- Delegates to `_execute()` implemented by the concrete effect.

#### `_enqueue(...)` / `_execute(...)`
- Implemented by child classes.
- Define _what_ the effect actually does.
- This separation allows:
    - shared lifecycle logic in the base class,
    - domain logic to remain local to the effect.

---

## Consequences
### Positive Outcomes
- Establishes a **single abstraction** for reactive behavior.
- Enables **data-driven extension** without modifying core systems.
- Supports complex activation logic via expressions.
- Allows effects to manage their own lifecycle state.
- Keeps the event flow explicit and inspectable.

---

### Neutral / Tradeoffs
- The base class currently includes **more state than some event types require**.
- Some attributes may later migrate into specialized subclasses.
- Naming (`Effect` vs `Event`) is temporary and will change.
- Execution responsibilities are still being actively refined.

---

### Long-Term Implications
- This design forms the **foundation** of the entire event-driven system.
- Future refactors are expected but **will preserve this conceptual split**:
    - trigger → condition → enqueue → execute.
- Clear ownership of logic inside events enables:
    - cancellation,
    - dependencies,
    - composite / sequence events,
    - domain separation (combat, UI, story).

---

## Alternatives Considered
1. **Procedural trigger handling**
    - Hard-coded logic per trigger.
    - Rejected due to poor extensibility and maintainability.
2. **Highly specialized effect classes**
    - One class per mechanic.
    - Rejected due to duplication and rigidity.
3. **Handler-only execution**
    - Effects as passive data containers.
    - Rejected because it centralizes logic and scales poorly.