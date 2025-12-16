# ADR-001: Evaluating Expressions

**Date:** 2025-10-13  
**Status:** Accepted

## Context
The event and effect systems require a **unified, data-driven way to evaluate complex activation conditions**.  
Conditions must be:

- **Serializable and human-readable** (so they can be written in JSON or data files),
- **Efficient** to evaluate during gameplay,
- **Composable** (support AND, OR, NOT, XOR, and parentheses),
- **Context-aware**, so they can reference current game state (flags, time of day, weekday, etc.).

Naively embedding GDScript `if` statements or hard-coded condition checks would quickly fragment logic across systems.  
A dedicated, declarative **expression engine** was therefore required to ensure that events, triggers, and conditions all speak a common “language”.

---

## Decision
We implemented a **lazy postfix expression evaluator** through the `MyExpression` class.
### Design Summary
1. **Input Format:**  
    Conditions are written in infix form (e.g., `(A AND B) OR NOT C`) using symbolic operators:
    - `*` → AND
    - `+` → OR
    - `^` → XOR
    - `-` → NOT
    Operands (atoms) are written as serialized pairs:  
    `{ "TYPE", "VALUE" }`  
    Example: ({ "WEEKDAY", "SUNDAY" } * { "TIMERANGE", "MIDDAY" })
2. **Parsing:**  
    The expression string is tokenized, and then converted from **infix** to **postfix** using the **shunting-yard algorithm**.  
    Operator precedence is defined as:  
    `OR < XOR < AND < NOT`
    
3. **Evaluation:**
    - Postfix tokens are processed into a stack of `Callable` thunks.
    - Each atom becomes a memoized callable that queries `GameMaster.state.eval(type, value, ctx)`.
    - Operators combine callables into new closures that implement **short-circuit logic** (`lazy_and`, `lazy_or`, etc.).
    - When `evaluate(ctx)` is called, only the minimal number of sub-conditions are executed.
4. **ExpressionStore Pool:**  
    Parsed expressions are cached globally by normalized source string.  
    This avoids repeated parsing for identical expressions, improving performance and memory reuse.
5. **Integration Point:**  
    All effect and event conditions call `Expression.evaluate(EventContext)` to decide activation.

---

## Consequences
### Positive Outcomes
- **Unified condition language** — all systems (combat, story, AI) can share the same expression format.
- **Data-driven design** — designers or external data files can define complex conditions without code.
- **Short-circuit evaluation** minimizes redundant checks (e.g., cheap conditions run first).
- **Memoization** of atomic evaluations makes repeated atom checks O(1) within one evaluation cycle.
- **Extensible** — new atom types can be added by expanding `GameMaster.state.eval()` (e.g., FLAGS, UNITSTATE, WEATHER).
- **Serialization-ready** — expressions are pure strings; saves and loads require no runtime recompilation.
- **Cache efficiency** — ExpressionStore ensures that identical conditions share a parsed structure.

### Negative / Neutral Effects
- Expressions are **opaque strings**, so debugging requires either developer tools or tracing output.
- Complex logical nesting can become hard to read; higher-level authoring syntax may be introduced later.
- Postfix parsing adds a small preprocessing step (but only once per unique string).
- Errors in brace or quote syntax are caught only at load time; malformed expressions can return empty results.

### Long-Term Impact
- Establishes a permanent **DSL for conditional logic** within the engine.
- Enables future features such as:
    - Conditional dialogue triggers,
    - Quest conditions,
    - Environmental or AI behavior rules.
- Serves as a model for other lazy-evaluated systems (numeric or probabilistic expressions).

---

## Alternatives Considered
1. **Direct GDScript Conditions**
    - Pros: Simple and readable in code.
    - Cons: Not data-driven; hard to serialize or safely parse from external files.
2. **Tree-based AST Representation (objects instead of postfix)**
    - Pros: Easier introspection and debugging.
    - Cons: More verbose, higher memory use, slower to construct; unnecessary for Boolean logic only.
3. **Embedded Scripting (e.g., Lua or GDScript eval)**
    - Pros: Most flexible.
    - Cons: Security risk, runtime overhead, breaks determinism; unsuitable for save-safe design.