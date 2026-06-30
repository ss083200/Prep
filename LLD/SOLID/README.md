# SOLID Principles — The Five Pillars of Good OOP Design

> **Goal:** Master the five SOLID principles — the foundation of maintainable, extensible object-oriented design. These are not abstract academic rules; they are battle-tested heuristics that turn rigid, fragile, tangled code into systems that bend instead of break. Every design pattern is an application of one or more SOLID principles.

---

## What Is SOLID?

SOLID is an acronym coined by Robert C. Martin ("Uncle Bob") for five design principles. Each one attacks a specific kind of "code rot":

| Letter | Principle | One-line essence | The smell it kills |
|--------|-----------|------------------|--------------------|
| **S** | [Single Responsibility](./01_Single_Responsibility.md) | A class should have one reason to change | God classes, shotgun surgery |
| **O** | [Open/Closed](./02_Open_Closed.md) | Open for extension, closed for modification | Endless `if/else`, editing tested code |
| **L** | [Liskov Substitution](./03_Liskov_Substitution.md) | Subtypes must be replaceable for their base | Broken inheritance, surprise crashes |
| **I** | [Interface Segregation](./04_Interface_Segregation.md) | No client forced to depend on unused methods | Fat interfaces, empty overrides |
| **D** | [Dependency Inversion](./05_Dependency_Inversion.md) | Depend on abstractions, not concretions | Tight coupling, untestable code |

---

## 🔑 The Memory Hook

> **"S**ome **O**ld **L**adies **I**nvert **D**esign"**
> But the deeper hook: SOLID is about making code **soft** — easy to change. The opposite of SOLID is **STUPID** (Singleton overuse, Tight coupling, Untestable, Premature optimization, Indescribable naming, Duplication).

---

## Why SOLID Matters

Software dies from **rot**, not bugs. Three symptoms of rotten code:

```
┌─────────────────┬──────────────────────────────────────────────┐
│ RIGIDITY        │ One change forces cascading changes elsewhere │
│ FRAGILITY       │ Change one thing, break unrelated things       │
│ IMMOBILITY      │ Can't reuse code; too tangled to extract       │
└─────────────────┴──────────────────────────────────────────────┘
```

SOLID is the antidote. Each principle reduces coupling and increases cohesion so you can add features by **adding code, not rewiring existing code**.

---

## How They Fit Together

```mermaid
flowchart TD
    SRP[S: Single Responsibility<br/>split classes by reason-to-change] --> ISP[I: Interface Segregation<br/>split interfaces by client]
    SRP --> OCP[O: Open/Closed<br/>extend via new classes]
    OCP --> LSP[L: Liskov Substitution<br/>safe inheritance]
    LSP --> OCP
    ISP --> DIP[D: Dependency Inversion<br/>depend on abstractions]
    OCP --> DIP
    DIP -.enables.-> TEST[Testable, swappable,<br/>mockable code]
    OCP -.enables.-> PATTERNS[Strategy, Factory,<br/>Observer, Decorator...]
```
**Reading the diagram.** Each box is one principle; a **solid** arrow means \"leads to / sets up,\" and the **dashed** `-.enables.->` arrows show the *payoff* once you've applied them. Trace the spine `SRP → OCP → LSP`: good class boundaries (S) make extension-by-new-class possible (O), which only stays safe if subclasses are substitutable (L) — note the two-way `OCP ↔ LSP` arrows because those two reinforce each other. On the sides, `SRP → ISP` carries the same \"split by responsibility\" idea down to interfaces, and both `ISP` and `OCP` feed `DIP`. The two dashed targets on the right are *why we bother*: DIP unlocks **testable/mockable** code, and OCP unlocks the **design patterns** chapter. Read the dashed boxes as the rewards, the solid chain as the path.\n\n**Read in order S → O → L → I → D.** SRP gives you the right class boundaries, OCP/LSP make inheritance safe and extensible, ISP keeps interfaces lean, and DIP wires it all together loosely.

---

## The 30-Second Summary (Interview Recall)

1. **SRP** — one class, one job. Don't merge report-generation with report-printing.
2. **OCP** — add a `PaypalPayment` class; don't edit a switch statement.
3. **LSP** — a `Square` that breaks `Rectangle`'s contract is NOT a valid subtype.
4. **ISP** — don't force a `Printer` to implement `fax()` and `scan()`.
5. **DIP** — `OrderService` depends on `IPaymentGateway`, not `StripeGateway`.

---

## Files in This Section

- [01 — Single Responsibility Principle](./01_Single_Responsibility.md)
- [02 — Open/Closed Principle](./02_Open_Closed.md)
- [03 — Liskov Substitution Principle](./03_Liskov_Substitution.md)
- [04 — Interface Segregation Principle](./04_Interface_Segregation.md)
- [05 — Dependency Inversion Principle](./05_Dependency_Inversion.md)
