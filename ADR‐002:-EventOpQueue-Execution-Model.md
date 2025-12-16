# ADR-002: EventOpQueue Execution Model
**Date:** 2025-10-13  
**Status:** Accepted  

---

## Context
Early prototypes executed events using **threads** and **recursive calls**.  
This caused several issues:

- Godot restricts scene modification to the main thread.  
- Recursion made event order unpredictable and debugging difficult.  
- Spontaneous or chain-triggered effects (e.g., “on damage taken”) could easily overflow the stack or re-enter themselves.

The system needed a **deterministic, single-threaded** execution model that could:
1. Guarantee safe main-thread processing.  
2. Allow new operations to be queued dynamically during execution.  
3. Preserve event order and avoid recursion.  
4. Remain extensible for possible multi-threading later.

---

## Decision
A dedicated **EventOpQueue** class was implemented to manage and sequence all event operations.  
The queue consists of two separate lists:

- **FIFO (First-In-First-Out)** — for normal, *patient* operations that can wait their turn.  
- **LIFO (Last-In-First-Out)** — for *immediate* operations that must execute before the next normal batch.  

The term *“barrier”* is currently used for this immediate queue but is being reconsidered.  
Future naming may switch to **“patience”**, where:
- The *patient queue* (FIFO) holds standard operations.  
- The *impatient queue* (formerly “barrier”) executes right away.

Each `EventOpQueue` executes deterministically on the main thread and can safely accept new operations mid-process without recursion.

---

## Structure
```gdscript
class_name EventOpQueue
extends RefCounted

var fifo: Array[EventOp] = []   # normal (patient) operations
var lifo: Array[EventOp] = []   # immediate (impatient) operations

# Accessor
var ops: Array[EventOp] : get = _get_ops
func _get_ops() -> Array[EventOp]: return fifo
```
### Core API

| Method                       | Purpose                                                                           |
| ---------------------------- | --------------------------------------------------------------------------------- |
| `push_normal_op(op)`         | Adds a standard operation to the FIFO queue.                                      |
| `push_barrier_op(op)`        | Adds an immediate operation to the LIFO queue.                                    |
| `enqueue_normal_ops(batch)`  | Merges another queue’s FIFO ops into this one.                                    |
| `enqueue_barrier_ops(batch)` | Appends another queue’s FIFO ops into this queue’s LIFO stack (in reverse order). |
Each queued operation is a subclass of `EventOp` (for example, `DamageFinalizeOp`, `ModStatOp`, `ApplyStatusOp`) created via the **`EventOpBuilder`**, which ensures that data is correctly typed and cloned.

---

## Execution (The Idea, might not reflect implementation, see ADR for Executing Effects)

The **Applier** is responsible for deciding when to pop operations from the queue and in what order.  
The general model:

1. The Applier checks the **LIFO** list first.
2. If empty, it processes the **FIFO** list.
3. Each popped operation executes it's effect.
4. During execution, new operations can be enqueued into either list.
5. Processing continues until both queues are empty.

This keeps all state changes deterministic and main-thread safe.

---

## Consequences

### Positive Outcomes
- **Deterministic sequencing** — operations execute in a predictable order.
- **Safe main-thread design** — no risk of scene corruption or threading issues.
- **Dynamic injection** — new operations can be queued mid-execution.
- **Priority control** — “immediate” (LIFO) vs “patient” (FIFO) behavior supports reactions such as counters or interrupts.
- **Extensible foundation** — works for combat, story, or AI events.
- **Debug-friendly** — queue state can be logged or visualized at any time.

### Negative / Neutral Effects
- Slight overhead from managing two arrays per queue.
- Developers must decide manually whether an operation belongs to the patient or immediate queue.
- Requires strict cloning of payloads to avoid shared references.
- Currently single-threaded, which may become a performance bottleneck at scale.

---

## Future Considerations
Re-introducing threads remains **postponed** until profiling confirms a need for additional performance.  
If required, the plan is as follows:

- A **secondary thread** prepares or fills EventOpQueues (producer).
- The **main thread** processes them deterministically (consumer).
- A synchronization flag confirms when the producer has completed its work.

This hybrid model would maintain determinism while offloading expensive preparation work.

The naming of “barrier” and “patience” will also be finalized after practical testing clarifies which semantics communicate intent best.

---

## Long-Term Impact
- Establishes a reliable scheduling backbone for the entire Event System.
- Enables safe, extensible event chains without recursion.
- Provides a clear interface for the Applier.
- Facilitates replay logging and save/load serialization.
- Serves as a reusable architecture for future subsystems like AI, cutscenes, or dialogue flow.

---

## Alternatives Considered
### 1. Threaded Execution (initial prototype)
- **Pros:** Can parallelize heavy event processing.
- **Cons:** Unsafe for scene modification; difficult to synchronize; nondeterministic results.

### 2. Recursive Dispatch
- **Pros:** Simple implementation.
- **Cons:** Stack overflow risk, difficult to trace order, impossible to guarantee determinism.

### 3. Single FIFO Queue Only
- **Pros:** Simplifies structure.
- **Cons:** Removes ability to schedule immediate reactions (e.g., Sequence Events, counterattacks etc.).