# Structural Patterns — How Objects Fit Together

> **Goal:** Creational patterns answered *"how do I make objects?"* Structural patterns answer *"how do I connect them?"* — how to plug mismatched parts together, add features without subclass explosions, hide a scary subsystem, treat one-and-many alike, or stand in for an object. All in beginner→advanced layers with diagrams.

---

## The Seven at a Glance

| Pattern | One-liner | Use when |
|---------|-----------|----------|
| **[Adapter](./01_Adapter.md)** | Translate one interface into another | Two parts that should fit but don't |
| **[Decorator](./02_Decorator.md)** | Wrap to add features at runtime | Many optional add-ons, no subclass blowup |
| **[Facade](./03_Facade.md)** | One simple door to a messy subsystem | Hide complexity behind a clean API |
| **[Composite](./04_Composite.md)** | Treat one and many the same | Trees: files/folders, UI, menus |
| **[Proxy](./05_Proxy.md)** | Stand-in that controls access | Lazy load, cache, permission, remote |
| **[Bridge](./06_Bridge.md)** | Split abstraction from implementation | Two dimensions vary independently |
| **[Flyweight](./07_Flyweight.md)** | Share data to save memory | Millions of near-identical objects |

🔑 **Family hook:** *Creational = birth. Structural = relationships. Behavioral = conversations.*

```mermaid
flowchart TD
    S[Structural] --> wrap[wrap one: Adapter, Decorator, Proxy]
    S --> group[group many: Composite]
    S --> hide[hide many: Facade]
    S --> split[split axes: Bridge]
    S --> share[share data: Flyweight]
```
**Reading the diagram.** This is a mind-map, not a code diagram — `Structural` sits at the top and each branch groups the patterns by *what relationship they manage*. Read it as a decision hint: need to make one incompatible thing fit / add to it / stand in for it → **wrap one** (Adapter / Decorator / Proxy); need a tree of part-and-whole → **group many** (Composite); need a simple front door over a messy subsystem → **hide many** (Facade); need to stop two varying dimensions from multiplying → **split axes** (Bridge); need to dedupe huge numbers of similar objects → **share data** (Flyweight). Use it to pick *which* file to open below.

## Files
1. [Adapter](./01_Adapter.md) 2. [Decorator](./02_Decorator.md) 3. [Facade](./03_Facade.md) 4. [Composite](./04_Composite.md) 5. [Proxy](./05_Proxy.md) 6. [Bridge](./06_Bridge.md) 7. [Flyweight](./07_Flyweight.md)
