# System Overview

This document describes the **current structure and intended responsibilities** of the
DataDrivenEventBasedSystem repository.

It is meant to provide orientation:
- where files live
- why they exist
- how the core system is currently intended to work

This is **not** a final specification.  
Several parts of the system are still evolving, and some concepts described here are subject to refinement.

---

## Purpose of the System

The goal of this system is to provide a **data-driven, event-based foundation** primarily for **turn-based games**.

The intent is that:
- Gameplay behavior is expressed through **events and data**, not tightly coupled logic
- New abilities, mechanics, UI interactions, or game events can be added by defining new event types or datasets
- The system orchestrates execution flow, while concrete behavior lives in events themselves

While the primary target is turn-based games, the system may later be adapted for:
- Tick-based games
- Other game genres
- Non-game systems that benefit from deterministic, event-driven logic

---

## Directory Structure (Current)

Scripts/  
├── Autoload/    
│  
├── Common/  
│ ├── Builders/  
│ ├── Constants/  
│  
├── Handler/  
├── Helper/  
│  
├── Models/  
│ ├── Effects/  
│ ├── EventContext/  
│ ├── EventOps/   
│  
└── States/  

The structure reflects a separation between:
- **core logic**
- **data models**
- **supporting infrastructure**
- **global state**

---

## High-Level Responsibilities

### Autoload

**Purpose:**  
Global access points and long-lived state.

- `Game.gd`  
  Entry point and high-level orchestration of the running game/session.

- `DataRepo.gd`  
  Central access to loaded data (events, units, abilities, etc.).  
  This may later evolve into or be backed by a database.

---

### Common

**Purpose:**  
Shared utilities and glue code used across the system.

- `Builders/`  
  Factory-style helpers used to construct EventContexts, EventOps, or other structured objects.

- `Constants/`  
  Shared constants and identifiers.

- `EventPostTriggers.gd`  
  Defines triggers that are emitted after certain operations or execution steps.

- `GetEventHandler.gd`  
  Temporary dispatch logic for routing operations.  
  This file is expected to change or be removed as execution logic moves fully into events.

---
### Handler
**Purpose:**
Contains code to Handle operations such as going through events, processing triggers.

---
### Helper
**Purpose:**
Converters and functions that help match Objects, for example numbers to weekdays.

---
### Models

**Purpose:**  
Core data and logic models.

This is where the **heart of the system** lives.

---

## Core System Components

### EventBase (currently EffectBase)

**Purpose:**  
Base class for all events.

An event represents **something that can happen** in the system:
- dealing damage
- applying a status
- triggering UI
- advancing time
- reacting to another event

Key ideas:
- Events are **objects**, not just data blobs
- Each event decides:
  - when it may execute (conditions)
  - how it enqueues work
  - what it does when executed

**Notes:**
- `EffectBase` is expected to be renamed to `EventBase`
- Some attributes currently on EffectBase may be moved to a more specific subclass (e.g. `EventCombatBase`)

---

### EventContext

**Purpose:**  
Carries contextual information for an event chain.

An EventContext typically includes:
- source (who caused the event)
- targets (who the event applies to)
- references to shared state
- additional payload data

The EventContext allows events to:
- reason about *why* they are executing
- access relevant information without global lookups

**Notes:**
- EventContext is expected to evolve
- Multiple specialized contexts may be introduced later (combat, UI, world events, etc.)

---

### Event Operations (EventOps)

**Purpose:**  
Represent **atomic executable steps**.

EventOps:
- Are created by events
- Carry all data required to perform a single action
- Are placed into queues for execution

They do **not** decide *when* they execute — they are executed by the Applier.

---

### EventOpQueue

**Purpose:**  
Controls execution order.

Responsibilities:
- Maintain a FIFO queue for normal execution
- Allow events to insert dependent operations that must complete before unrelated ones
- Prevent uncontrolled recursion

The queue ensures that:
- Execution is deterministic
- Complex event chains remain predictable

---

### Applier

**Purpose:**  
Executes queued operations.

Responsibilities:
- Pop operations from the queue
- Validate execution conditions
- Invoke the appropriate execution logic

The Applier is intended to be:
- generic
- minimal
- unaware of domain-specific behavior

Execution logic is being moved out of handlers and into the events themselves.

---

## Example Execution Flow (Firebolt)

This example illustrates the **intended execution model**, not a finalized implementation.

### Firebolt Ability

Firebolt is modeled as a **composite event** (a sequence):

- DealDamage
- ApplyStatusEffect (Burning)

### Simplified Flow

1. Player selects Firebolt and a target.
2. An EventContext is created.
3. A trigger such as `OnAbilityCastAnnounced` is emitted.
4. All events that react to the announcement and meet their conditions are enqueued into the fifo.
5. The Firebolt event itself is enqueued into the fifo.
6. The queue begins execution.
7. When Firebolt executes:
   - It expands into its child events
   - These child events are inserted into the lifo queue so they execute consecutively
1. DealDamage executes.
2. ApplyStatusEffect executes.
3. Execution continues with the remaining queue.

This approach allows:
- Announcement-based reactions
- Composite abilities
- Deterministic ordering
- Fine-grained control over execution flow

---

## Documentation Structure

Documentation is split into several categories:

- **Overview documents**  
  High-level explanations of structure and intent (this document).

- **TODOs / Tickets**  
  Track work that needs to be done and architectural tasks.

- **ADRs (Architecture Decision Records)**  
  Capture *why* certain decisions were made.

- **Concept Documents (planned)**  
  Explore and explain system concepts once they stabilize.

Documentation is expected to grow alongside the system.

---

## Scope Notes

This document intentionally:
- Does not describe cancellation/denial mechanics (tracked as TODOs)
- Does not describe tests (not implemented yet)
- Does not lock down final architecture

Its purpose is orientation, not specification.
