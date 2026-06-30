# Design Patterns — The LLD Vocabulary

> **Goal:** Master the Gang of Four (GoF) design patterns — reusable, named solutions to recurring design problems. Patterns are the *vocabulary* of LLD interviews: instead of explaining 50 lines, you say "use a Strategy here." These notes give the intent, structure, C++ code, mermaid diagrams, real-world examples, pitfalls, and interview questions for each.

---

## What Is a Design Pattern?

A design pattern is a **proven, reusable template** for solving a common design problem — not code you copy, but a structure you adapt. Each pattern has:
- **Intent** — the one-line problem it solves
- **Structure** — the classes/relationships involved
- **Trade-offs** — what it costs (indirection, complexity)

🔑 **Hook:** *Patterns = applied SOLID.* Strategy/Factory = OCP. DIP underlies most. If you know SOLID, patterns feel inevitable.

---

## The Three Families

| Family | Question it answers | Patterns |
|--------|--------------------|----------|
| **[Creational](./Creational/README.md)** | *How are objects created?* | Factory Method, Abstract Factory, Builder, Singleton, Prototype |
| **Structural** | *How are objects composed?* | Adapter, Decorator, Facade, Composite, Proxy, Bridge, Flyweight |
| **Behavioral** | *How do objects communicate?* | Strategy, Observer, Command, State, Template, Iterator, COR, Mediator, Memento, Visitor |

```mermaid
flowchart TD
    DP[Design Patterns] --> C[Creational<br/>object creation]
    DP --> S[Structural<br/>object composition]
    DP --> B[Behavioral<br/>object interaction]
    C --> c1[Factory · Abstract Factory<br/>Builder · Singleton · Prototype]
    S --> s1[Adapter · Decorator · Facade<br/>Composite · Proxy · Bridge · Flyweight]
    B --> b1[Strategy · Observer · Command<br/>State · Template · Iterator · ...]
```
**Reading the diagram.** A two-level **taxonomy**: `Design Patterns` at the root splits into the three GoF families, and each family lists its members. The split is by *intent* — **Creational** patterns are about *making* objects, **Structural** about *composing/wiring* them, **Behavioral** about *how they talk* at runtime. Use this tree as a map: first decide *which family* your problem lives in (creation? structure? communication?), then drill into that branch's README to pick the specific pattern. It's a navigation aid, not code.

> **UML arrow legend** (used in the class diagrams throughout these notes): `<|--` = inheritance (“is-a”) · `<|..` = implements an interface · `o-->` = composition/aggregation (“has-a”, owns) · `-->` = association (“uses / refers-to”) · `..>` = dependency (transient, “creates / operates-on”).

---

## When to Use a Pattern (and When NOT)

- ✅ Recurring problem with known trade-offs → use the named pattern.
- ❌ Don't force patterns where a simple function works — *"pattern fever"* over-engineers. YAGNI first.

---

## Section Map

- **[Creational Patterns](./Creational/README.md)** — current focus
- Structural Patterns — *coming next*
- Behavioral Patterns — *coming next*
