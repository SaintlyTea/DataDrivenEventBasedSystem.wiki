# ADR-003: Handler Dispatch & Role Simplification
**Date:** 2025-10-14  
**Status:** Accepted  
**Related:** [[ADR-000: Dynamic Abstract Events]], [[ADR-001: Evaluating Expressions]]

---

## Context
Until now, the **EventHandler** has acted as both the director of event flow and the executor of concrete event logic.  
While this setup worked initially, it violates the intended separation between **flow control** and **behavior definition**.  

The EventHandler currently receives operations, decides when they should execute, and often also defines *what happens* when they do.  
This overlap makes the system harder to maintain and extend, especially as more complex or composite events are added.

Additionally, the question arose of whether each `execute()` method should **return a queue** for the handler to process, or whether the **events themselves** should take responsibility for queuing their dependent operations directly.  
After analysis, the return-based approach was rejected due to unnecessary boilerplate, weaker clarity, and redundant flow control.

---

## Decision
The **EventHandler** will be simplified and stripped of direct execution logic.  
Execution responsibility will be moved entirely into the **EventBase** hierarchy, where each event class manages its own enqueue and execute behavior.

Each **EventBase** subclass will:
- Contain an `enqueue()` method that checks its own activation conditions and, if valid, calls an internal `_enqueue()` method.
- Contain an `execute()` method that re-checks its conditions before calling `_execute()`.
- Handle its own **queuing logic**, appending new operations or sub-events to the correct queue as needed.

### General Rules
- **`enqueue(...)`** → only append to the **patient (FIFO)** queue.  
  Used when the event is announced, prepared, or registered.
- **`execute(...)`** → may append to the **immediate queue** if dependent events must run directly after execution but the sub-queue must be **flipped** to ensure the right order (e.g. chained actions like `DealDamage → ModifyDamage → FinalizeDamage`).  
  Most events, however, will not enqueue anything during execution — they simply perform their defined effect and finish. 

For instance:
- `DealDamage` builds and queues several dependent events (damage calculation, defense modification, and final application) to the immediate queue so their sequence remains correct.
- `ApplyStatus` (like `Burn`) only applies a long-term effect to the target, so no additional events are queued during execution.

This design ensures that **only events that truly depend on sequential logic** append to the immediate queue, while others remain lightweight and self-contained.

---

## Rationale
- **Clarity of responsibility:** Each event knows when and how to act; no external handler needs to interpret or replicate that logic.  
- **Reduced coupling:** Events no longer rely on a central handler registry to determine flow or execution order.  
- **No unnecessary return values:** Execution methods perform their work directly; no more redundant subqueue returns.  
- **Better determinism:** The Applier still governs the order of operations globally, but event chaining happens naturally within execution scope.  
- **Maintainability:** New event types can be added without modifying the handler or global registries.

This approach turns the system into a **true data-driven event architecture**:  
- **EventBase** handles logic and control boundaries.  
- **Applier** governs deterministic queue processing and guards against infinite loops.  
- **TriggerHandler** still broadcasts triggers, but without embedding domain-specific logic.  
- The former EventHandler’s role is now limited to optional high-level logging or debugging hooks.

---

## Consequences
### Positive
-  **Simpler architecture:** No registry maintenance, no handler-specific flow duplication.  
-  **Clear ownership:** Each event fully defines its own lifecycle and dependencies.  
-  **Extensible:** Adding new event types no longer touches the core flow or requires handler registration.  
-  **Deterministic execution:** All operations are processed in strict FIFO/LIFO order controlled by the Applier.  
-  **Improved readability:** Flow can be understood directly by reading the event’s `_execute()` method.

### Negative / Trade-offs
-  **More internal responsibility per event:** Complex events must handle their own queuing logic and condition checks correctly.  
-  **Potential inconsistency risk:** Without careful conventions, developers could append to the wrong queue or forget to flip order in edge cases.  
-  **Loss of a central “observer”:** Without a handler registry, centralized logging or analytics must be implemented separately.

---

## Rationale for the Chosen Approach
Alternative approaches were considered:
- **Return-based queuing** would have required every `execute()` method to return a queue or null, creating noise and inconsistent flow.
- **Handler-based execution** would have preserved a central control point but kept logic detached from where it belongs.
  
By moving all queuing and execution logic directly into events:
- The system aligns with **object-oriented responsibility**: “each object manages itself.”  
- Composite or chained events naturally describe their own dependencies.  
- The **Applier** remains the only central deterministic processor.

---

## Migration Plan
1. Refactor all existing event classes to implement their own `_enqueue()` and `_execute()` methods.
2. Update the Applier to invoke `event.execute()` directly instead of routing through the handler.
3. Adjust all queue append calls according to the new rules (enqueue → FIFO, execute → immediate if needed).
4. Verify correct sequencing of multi-step events like `DealDamage`.
5. Deprecate and remove the EventHandler registry once all events are migrated.
6. Introduce lightweight logging in Applier or TriggerHandler if diagnostic tracking is still desired.

---

## Long-Term Considerations
- The system can later integrate a minimal **DispatchPolicy** or **middleware hook** for logging, analytics, or patience-based routing.
- The EventHandler concept may survive only as a non-executing observer or development tool.
- This decision forms the foundation for a **self-regulating event ecosystem**: predictable, scalable, and largely data-driven.

---

## Alternatives Considered
### 1. Keep the EventHandler and require `execute()` to return a queue  
Rejected — too much boilerplate, increased indirection, weaker clarity.  

### 2. Keep the EventHandler as a registry and logging hub only  
Rejected — adds maintenance burden without functional gain; logging can be handled elsewhere.  

### 3. Move execution entirely into Events (Chosen)  
Accepted — aligns responsibility with context, simplifies the system, and improves extensibility.

---

## Outcome
The EventHandler is effectively retired from the execution pipeline.  
Each event manages its own execution and dependent queuing, resulting in a cleaner and more intuitive system where behavior and flow are naturally aligned.
