# Creational Patterns — Controlling Object Creation

> **Goal:** Master the five creational patterns. They all answer one question — *"how do I create objects without coupling my code to concrete classes?"* — but each targets a different flavor of that problem.

---

## The Five at a Glance

| Pattern | One-liner | Use when |
|---------|-----------|----------|
| **[Factory Method](./01_Factory_Method.md)** | Subclass decides which object to create | One product family, vary subtype |
| **[Abstract Factory](./02_Abstract_Factory.md)** | Create families of related objects | Multiple product families (themes, OSes) |
| **[Builder](./03_Builder.md)** | Step-by-step construction of complex objects | Many optional params, immutable result |
| **[Singleton](./04_Singleton.md)** | Exactly one instance, global access | Config, logger, connection pool |
| **[Prototype](./05_Prototype.md)** | Clone existing object instead of new | Expensive creation; copy a template |

🔑 **Hook:** *"new is glue."* Every `new ConcreteClass()` welds your code to a type. Creational patterns replace `new` with an abstraction so you can swap, configure, or reuse.

```mermaid
flowchart LR
    Need{What's the<br/>creation problem?} --> A[one product,<br/>vary subtype] --> FM[Factory Method]
    Need --> B[families of products] --> AF[Abstract Factory]
    Need --> C[complex, many params] --> BU[Builder]
    Need --> D[only one ever] --> SG[Singleton]
    Need --> E[clone a template] --> PR[Prototype]
```
**Reading the diagram.** This is a **decision tree**, not a code diagram: start at the diamond (\"What's the creation problem?\") and follow the branch that matches your situation to the pattern on the right. One product whose subtype varies → **Factory Method**; whole *families* that must stay consistent → **Abstract Factory**; an object with many optional parameters → **Builder**; exactly one instance allowed → **Singleton**; copy a pre-built template → **Prototype**. Use it as a chooser to decide which file below to read.

---

## Files
1. [Factory Method](./01_Factory_Method.md)
2. [Abstract Factory](./02_Abstract_Factory.md)
3. [Builder](./03_Builder.md)
4. [Singleton](./04_Singleton.md)
5. [Prototype](./05_Prototype.md)
