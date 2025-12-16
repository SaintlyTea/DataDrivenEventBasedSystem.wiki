# TODOs & Backlog 
**Last Updated:** 2025-10-16  

This document tracks pending architectural, technical, and documentation work.

## Process Note
Changes that significantly affect:
- execution flow
- data ownership
- extensibility guarantees
- or public-facing behavior

**should be accompanied by an ADR**, and where appropriate, a **wiki-style documentation entry**
explaining intent, rationale, and usage.  

---

## Priority/Focus

The items in this section should be addressed **soon.**
If capacity allows, items from later sections may be pulled into this list.

---

### Move Execution Logic into Events
**Goal:**  
Ensure that execution behaviour lives in the event itself, not in handlers.

**Tasks:**
- Move all domain execution logic out of `EventHandler`
- Introduce `EventBase.execute()` → `_execute()` pattern
- Ensure:
  - `enqueue()` checks conditions
  - `execute()` re-checks conditions
- Update Applier to call event execution directly
- Re-evaluate the purpose of EventHandler (flow, logging, or removal)

---

### Replace Dictionaries with Strongly-Typed Objects
**Goal:**  
Eliminate ambiguous, loosely-typed data structures.

**Tasks:**
- Audit remaining dictionaries across the codebase
- Replace with explicit classes/resources where possible
- Focus areas:
  - `EventContext.additional_data`
  - trigger-related structures
  - save/load-related data
- Document any dictionaries that must remain dynamic

---

### Expression System – Tests & Validation
**Goal:**  
Establish confidence in expression evaluation.

**Tasks:**
- Add unit tests for:
  - tokenization
  - infix → postfix conversion
  - operator precedence
  - unary NOT
  - lazy evaluation
- Test edge cases:
  - invalid expressions
  - missing context values
  - memorization behaviour

---

##  General TODOs 

Other current TODOs that are not seen as important but might be moved to priority.

---

### Infinite / Deep Call Guard
**Goal:**  
Prevent uncontrolled recursive or indirect event chains.

**Tasks:**
- Add execution-depth tracking in the Applier
- Abort gracefully when exceeding a safe threshold
- Log context for debugging
- Decide whether depth tracking is global or scoped


---

### Payload Structure Improvements
**Tasks:**
- Move cloning logic into payload classes (`clone()` / `duplicate()`)
- Remove static cloning helpers from `EventOpBuilder`
- Introduce a `PayloadBuilder` for standardized payload creation


---

### Damage Flow Completion
**Goal:**  
Make DealDamage fully functional via events.

**Tasks:**
- Implement events for:
  - Modify_Damage
  - Finalize_Damage
  - Modify_Defense
  - Deal_Final_Damage
- Ensure deterministic ordering and payload propagation

---

### Event Triggering During Execution
**Goal:**  
Define behavior when events trigger while the Applier is running.

**Tasks:**
- Clarify how `On_Damage`, `On_Kill`, etc. behave mid-queue
- Decide:
  - FIFO vs immediate sub-queue behavior
- Validate no starvation or execution inversion

---

### Persistence & Data Access
**Tasks:**
- Implement lightweight local database + API
- Replace direct file reads with cached queries
- Allow unloading unused entities from memory
- Refactor `SaveState` to match current typed structures

---

## Deferred / Open Topics

These are intentionally unresolved and tracked for future design work:

- Event cancellation & dependency propagation (requires concept)
- EventContext specialization (combat vs UI vs world)
- Unit / StatBlock redesign
- Testing strategy beyond expressions
- UI event concepts and data-driven UI pipeline