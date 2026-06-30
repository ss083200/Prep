# Object-Oriented Programming (OOPs) — Complete Guide

> Master OOP concepts for Low-Level Design interviews and building well-structured, maintainable software. These notes cover the "what, why, when, and how" of every OOP concept with C++ implementations.

---

## Topics

| # | Topic | File | Key Concepts |
|---|---|---|---|
| 1 | [Classes & Objects](./Classes_and_Objects.md) | Blueprint + Instance | Constructors, Destructors, `this`, static, memory layout |
| 2 | [Encapsulation](./Encapsulation.md) | Data Hiding | Access modifiers, getters/setters, friend, invariants |
| 3 | [Inheritance](./Inheritance.md) | IS-A Relationship | Types, constructor chaining, diamond problem, virtual inheritance |
| 4 | [Polymorphism](./Polymorphism.md) | One Interface, Many Forms | Overloading, overriding, virtual functions, abstract classes |
| 5 | [Abstraction](./Abstraction.md) | Hide Complexity | Abstract classes vs interfaces, pure virtual, real-world modeling |
| 6 | [Association, Composition & Aggregation](./Association_Composition_Aggregation.md) | HAS-A Relationships | Ownership, lifetime, UML notation, composition over inheritance |
| 7 | [Virtual Functions & VTable](./Virtual_Functions_VTable.md) | Runtime Dispatch Internals | vtable, vptr, virtual destructor, performance cost |
| 8 | [Operator Overloading](./Operator_Overloading.md) | Custom Operators | Rules, friend functions, stream operators, practical patterns |
| 9 | [Type Casting & RTTI](./Type_Casting_RTTI.md) | Safe Conversions | static_cast, dynamic_cast, const_cast, reinterpret_cast, typeid |
| 10 | [Memory Management & RAII](./Memory_Management_RAII.md) | Ownership & Lifetime | Stack vs heap, smart pointers, Rule of 3/5/0, deep vs shallow copy |
| 11 | [Design Principles](./Design_Principles.md) | Writing Good OOP | DRY, KISS, YAGNI, Law of Demeter, Composition over Inheritance |

---

## The Four Pillars of OOP

```
┌────────────────────────────────────────────────────────────────────┐
│                    OBJECT-ORIENTED PROGRAMMING                      │
├──────────────┬──────────────┬──────────────────┬──────────────────┤
│ ENCAPSULATION│ INHERITANCE  │  POLYMORPHISM    │  ABSTRACTION     │
│              │              │                  │                  │
│ Bundle data  │ Reuse code   │ One interface,   │ Hide complexity, │
│ + methods,   │ via parent-  │ multiple         │ show only what's │
│ hide internals│ child       │ behaviors        │ needed           │
│              │ hierarchy    │                  │                  │
│ WHY: Protect │ WHY: Avoid   │ WHY: Write code  │ WHY: Reduce     │
│ invariants,  │ duplication, │ that works with  │ cognitive load,  │
│ reduce       │ model real   │ FUTURE types     │ decouple systems│
│ coupling     │ relationships│ without changes  │                  │
└──────────────┴──────────────┴──────────────────┴──────────────────┘
```

---

## Learning Order (Prerequisite Graph)

```mermaid
flowchart TD
    CO[Classes & Objects<br/>Foundation] --> EN[Encapsulation<br/>Data Hiding]
    CO --> INH[Inheritance<br/>Code Reuse]
    EN --> INH
    INH --> POLY[Polymorphism<br/>Virtual Functions]
    POLY --> ABS[Abstraction<br/>Interfaces]
    POLY --> VT[VTable Internals<br/>How it works under the hood]
    CO --> ASSOC[Association/Composition<br/>HAS-A relationships]
    CO --> OP[Operator Overloading]
    CO --> MEM[Memory Management<br/>RAII, Smart Pointers]
    ABS --> DP[Design Principles<br/>DRY, KISS, etc.]
    ASSOC --> DP
    CO --> TC[Type Casting & RTTI]
    POLY --> TC
```
**Reading the diagram.** This is a **prerequisite graph** — an arrow `A --> B` means “learn A before B.” `Classes & Objects` is the root everything grows from. Follow the main trunk `CO → EN → INH → POLY`: each concept genuinely depends on the ones feeding into it (you can't understand polymorphism without inheritance, which needs encapsulation and classes first). Where a node has **two incoming arrows** (e.g. `INH` needs both `CO` and `EN`; `DP` needs both `ABS` and `ASSOC`), make sure you've covered *both* parents first. Branches that hang off `CO` directly (Operator Overloading, Memory Management) can be learned in parallel once you have the basics. Read it as your study order, not a class hierarchy.

**Start with:** Classes & Objects → Encapsulation → Inheritance → Polymorphism → Abstraction
**Then explore:** VTable internals, Association/Composition, Memory Management, Design Principles

---

## When You Need What

```
┌────────────────────────────────────────────────────────────────────┐
│ SCENARIO                            │ CONCEPT                      │
├────────────────────────────────────────────────────────────────────┤
│ "Model a real-world entity"         │ Classes & Objects            │
│ "Protect data from invalid access"  │ Encapsulation                │
│ "Reuse code across similar types"   │ Inheritance                  │
│ "Write code that handles future types"│ Polymorphism               │
│ "Define a contract/interface"       │ Abstraction (pure virtual)   │
│ "Object OWNS another object"        │ Composition                  │
│ "Object USES another object"        │ Association / Aggregation    │
│ "Why does virtual function work?"   │ VTable & VPtr                │
│ "Custom + - << >> for my class"     │ Operator Overloading         │
│ "Safely convert between types"      │ Type Casting (dynamic_cast)  │
│ "Manage heap memory safely"         │ RAII & Smart Pointers        │
│ "Is my design good?"               │ Design Principles            │
└────────────────────────────────────────────────────────────────────┘
```

---

## OOP in LLD Interviews

In Low-Level Design interviews, OOP is the LANGUAGE you use to express your design:

1. **Identify entities** → Classes
2. **Identify relationships** → Inheritance (IS-A) vs Composition (HAS-A)
3. **Define contracts** → Abstract classes / Interfaces
4. **Enable extensibility** → Polymorphism (new types without changing existing code)
5. **Protect invariants** → Encapsulation (private data + public methods)
6. **Apply principles** → SOLID, DRY, Composition over Inheritance

These notes give you the foundation. See [SOLID principles](../SOLID/README.md) for the SOLID principles and [Design Patterns](../Design%20Patterns/README.md) for pattern implementations (Creational, Structural, Behavioral).
