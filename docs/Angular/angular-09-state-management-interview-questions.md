# Angular State Management — Quick Comparison Guide

This page is a compact revision aid, not a second question bank. Detailed interview answers belong to the canonical [Angular Q&A index](angular-qa-index.md), especially the [RxJS guide](angular-03-rxjs-reactive-patterns-qa.md), [state management and architecture guide](angular-05-state-management-architecture-qa.md), and [Signals guide](angular-08-signals-qa.md).

---

## Choose the right state primitive

| Requirement | Good starting point | Why |
|---|---|---|
| State used by one component | Component field or Signal | Keep state close to its owner; avoid unnecessary global state |
| Synchronous state shared by a few services/components | Signal in a service | Simple reads/writes, derived state with computed(), and template integration |
| A stream of asynchronous values or events | RxJS Observable | Natural fit for HTTP, WebSockets, form events, timers, cancellation, and stream composition |
| Shared state that must also be exposed as an Observable | BehaviorSubject in a service | Holds a current value and emits it to new subscribers; useful when RxJS interoperability is central |
| Complex application-wide state with many coordinated updates | NgRx or another store | Explicit actions, predictable reducers, selectors, effects, and tooling support |

These options solve related but different problems. Signals are a state primitive; Observables model streams over time; NgRx is an application state-management architecture built around explicit state transitions and side effects.

## Signal vs BehaviorSubject vs NgRx

| Dimension | Signal | BehaviorSubject | NgRx Store |
|---|---|---|---|
| Main purpose | Reactive value | RxJS value stream with a current value | Structured shared application state |
| Read | Call the signal, e.g. state() | Subscribe or use async pipe | Select a state slice |
| Update | set() / update() | next() | Dispatch an action; reducer produces next state |
| Derived values | computed() | RxJS operators | Selectors |
| Async workflows | Usually compose with RxJS or service methods | RxJS operators | Effects commonly handle side effects |
| Typical complexity | Low | Low to medium | Medium to high |
| Best fit | Local/shared synchronous state | Shared state when stream composition is useful | Large state domains with traceability and coordinated transitions |

## Practical decision rules

- Start with local component state. Promote it to a service only when multiple parts of the application genuinely need to share it.
- Prefer Signals for synchronous state that Angular templates consume directly.
- Prefer RxJS for asynchronous streams, cancellation, retries, timing, and event composition. Signals do not replace these stream capabilities.
- Use BehaviorSubject when an RxJS stream needs to expose and update a current shared value; do not use it automatically for every state field.
- Introduce NgRx when explicit actions, reducer-based transitions, effects, debugging, and team-wide conventions solve real complexity. Do not add it solely because the application has multiple components.
- Avoid maintaining the same source of truth independently in a Signal, BehaviorSubject, and NgRx store. Define one owner and derive or adapt other representations at clear boundaries.

## Interview-ready summary

"Signals are a lightweight way to represent reactive state in Angular, while RxJS is for composing asynchronous streams and events. A service with a Signal or BehaviorSubject is often enough for modest shared state. NgRx becomes useful when state transitions are complex, shared widely, and need explicit actions, reducers, effects, selectors, and strong debugging conventions. The choice depends on the shape and complexity of the state—not on a rule that every Angular app must use one library."
