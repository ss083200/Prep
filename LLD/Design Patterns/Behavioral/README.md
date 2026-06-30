# Behavioral Patterns — How Objects Talk and Share Responsibility

> **Goal:** Creational asked *"how do I make objects?"*, Structural asked *"how do I connect them?"* — Behavioral patterns answer *"how do objects communicate and divide work?"* How to swap an algorithm at runtime, notify many listeners of a change, walk a collection without exposing it, pass a request down a chain, turn an action into an object you can undo, and more. All in beginner→advanced layers with diagrams and runnable C++.

---

## The Pattern Family at a Glance

| Pattern | One-liner | Use when |
|---------|-----------|----------|
| **[Strategy](./01_Strategy.md)** | Swap the algorithm at runtime | Many ways to do one job; pick one live |
| **[Observer](./02_Observer.md)** | Notify many when one changes | Event/subscription, UI updates |
| **[Command](./03_Command.md)** | Wrap an action as an object | Undo/redo, queues, macros |
| **[Iterator](./04_Iterator.md)** | Walk a collection without exposing it | Uniform traversal of any container |
| **[State](./05_State.md)** | Change behaviour as internal state changes | Objects that act like a state machine |
| **[Template Method](./06_Template_Method.md)** | Fix the skeleton, vary the steps | Same algorithm shape, different details |
| **[Chain of Responsibility](./07_Chain_Of_Responsibility.md)** | Pass a request along handlers | Many possible handlers, one (or more) acts |
| **[Mediator](./08_Mediator.md)** | Central hub for object communication | Many-to-many talk turns into a star |

🔑 **Family hook:** *Creational = birth. Structural = relationships. Behavioral = conversations.*

```mermaid
flowchart TD
    B[Behavioral] --> algo[swap behaviour: Strategy, State, Template Method]
    B --> notify[notify/route: Observer, Chain, Mediator]
    B --> action[actions & traversal: Command, Iterator]
```

## Files
1. [Strategy](./01_Strategy.md) 2. [Observer](./02_Observer.md) 3. [Command](./03_Command.md) 4. [Iterator](./04_Iterator.md) 5. [State](./05_State.md) 6. [Template Method](./06_Template_Method.md) 7. [Chain of Responsibility](./07_Chain_Of_Responsibility.md) 8. [Mediator](./08_Mediator.md)
