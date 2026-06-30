# Liskov Substitution Principle (LSP) — Subtypes Must Be Substitutable

> **Goal:** Understand why inheritance must preserve behavioral contracts, not just compile. LSP is the principle most often violated by "obvious" inheritance (Square is-a Rectangle, Penguin is-a Bird) and the most dangerous when it fails — because the breakage is silent.

---

## 0. What Is This & Why Should You Care?

**Definition (Barbara Liskov):** *"If S is a subtype of T, objects of T may be replaced with objects of S without breaking the program."* Subclass instances must honor the **promises** the base class makes. Code written against the base must work with ANY subclass — no surprises.

**🔑 Hook:** *"If it needs an exception to fit, it's not a subtype."* When overriding forces you to throw, no-op, or weaken behavior, the IS-A relationship is a lie.

**Why it matters:**
1. **OCP depends on it** — substitution only works if subtypes are interchangeable.
2. **Silent bugs** — violations compile fine but crash at runtime in unexpected places.
3. **Trust** — callers shouldn't `dynamic_cast` to check "which subclass is this really?"

**When:** Every time you use inheritance. If a subclass *removes* capability, you have an LSP smell.

---

## 1. The Classic Trap — Square / Rectangle

```cpp
// ❌ Square IS-A Rectangle? Math says yes. LSP says NO.
class Rectangle {
public:
    virtual void setW(int w){ this->w=w; } virtual void setH(int h){ this->h=h; }
    int area(){ return w*h; } protected: int w,h;
};
class Square : public Rectangle {
public:
    void setW(int x) override { w=h=x; }  // forced to also set h!
    void setH(int x) override { w=h=x; }  // breaks Rectangle's promise
};
void test(Rectangle& r){ r.setW(5); r.setH(4); assert(r.area()==20); } // FAILS for Square (16)
```

A `Square` breaks code that trusts `Rectangle`'s contract ("width and height are independent"). Substitution fails — LSP violated.

```
 setW(5) ; setH(4)   →  Rectangle: 5×4 = 20  ✅
                        Square:    4×4 = 16  ☠ contract broken
```

**Fix:** they aren't subtypes. Use a common `Shape` abstraction with `area()`, don't make `Square` inherit `Rectangle`.

---

## 2. The Contract Rules (How Not To Break LSP)

| Rule | Subtype must... |
|------|------------------|
| **Preconditions** | NOT strengthen (don't demand more than base) |
| **Postconditions** | NOT weaken (deliver at least what base promises) |
| **Invariants** | preserve base's invariants |
| **No new exceptions** | don't throw what base wouldn't |
| **History** | don't allow state changes base forbids |

```mermaid
flowchart LR
    Base["Base contract: setW/setH independent"] -->|valid sub| OK["EqualSidedShape? separate type"]
    Base -->|invalid sub| Bad["Square: setW changes H<br/>strengthens coupling → ☠"]
```
**Reading the diagram.** Start from the `Base contract` box, which promises width and height move **independently**. Two branches show a *valid* vs *invalid* subtype against that promise. The good branch leads to a *separate* `EqualSidedShape` type — it doesn't pretend to be a `Rectangle`. The bad branch is `Square`, where `setW` secretly also changes `H`: it **strengthens** the coupling the base promised to keep loose, so any code written against `Rectangle` breaks when handed a `Square` (the ☠). Read the diagram as a test: a subtype is only substitutable if it *honours every promise of the box it descends from* — breaking one (even silently) is an LSP violation.

---

## 3. The Penguin Problem (Empty Override)

```cpp
class Bird { public: virtual void fly()=0; };
class Penguin : public Bird { public:
    void fly() override { throw std::logic_error("can't fly"); } // ❌ LSP break
};
```
Fix: split — `Bird` and `FlyingBird : Bird`. Penguin is a `Bird`, not a `FlyingBird`. (This is also Interface Segregation.)

---

## 4. Interview Questions
1. **Why** is Square/Rectangle an LSP violation, and how to redesign? *(Common Shape, area().)*
2. A subclass throws `NotSupported` for one method — which principle, which fix? *(LSP+ISP, split interface.)*
3. Define LSP in terms of preconditions/postconditions. *(can't strengthen pre, weaken post.)*

## ✅ Takeaways
- IS-A means substitutable, not "shares attributes."
- Smell: overrides that throw/no-op/strengthen requirements.
- Fix: split hierarchy or compose, don't force inheritance.

➡ Next: [Interface Segregation Principle](./04_Interface_Segregation.md)
