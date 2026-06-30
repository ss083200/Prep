# Open/Closed Principle (OCP) — Open for Extension, Closed for Modification

> **Goal:** Learn to add new behavior by writing NEW code rather than editing tested, working code. OCP is the principle that makes Strategy, Factory, and most other patterns work. It's the difference between a system that grows and one that calcifies.

---

## 0. What Is This & Why Should You Care?

**Definition (Bertrand Meyer):** *"Software entities should be open for extension but closed for modification."* You should be able to add new features **without touching** existing source files. New requirement → new class, not edited switch statement.

**🔑 Hook:** *"Add, don't edit."* Every time you reach for a new `else if`, ask: could this be a new class instead?

**Why it matters:**
1. **Don't break what works** — editing tested code risks regressions; adding a class can't break the old ones.
2. **Parallel teams** — devs add plugins without merge conflicts in one giant file.
3. **Foundation of patterns** — Strategy, Factory, Decorator, Observer all exist to satisfy OCP.

**When you'll use it:** Any time behavior varies by type: payment methods, shapes, file exporters, notification channels, discount rules. If you see a growing `switch`, OCP is calling.

---

## 1. The Smell — A Growing Switch

```cpp
// ❌ BAD: every new shape edits this function (modification)
double area(const Shape& s) {
    if (s.type == CIRCLE)    return 3.14 * s.r * s.r;
    else if (s.type == RECT) return s.w * s.h;
    // add Triangle? edit here again. ← closed-for-extension VIOLATED
}
```

Each new shape forces edits to a battle-tested function. Mistakes ripple to circles and rectangles.

---

## 2. The Fix — Polymorphism (Add a Class)

```cpp
// ✅ GOOD: base abstraction is closed; subclasses extend it
class Shape { public: virtual double area() const = 0; virtual ~Shape() = default; };

class Circle : public Shape { double r; public:
    double area() const override { return 3.14 * r * r; } };

class Rect : public Shape { double w,h; public:
    double area() const override { return w * h; } };

// New requirement: Triangle → ADD a class, edit NOTHING else
class Triangle : public Shape { double b,h; public:
    double area() const override { return 0.5 * b * h; } };

double total(const std::vector<Shape*>& v) {            // never changes
    double t = 0; for (auto s : v) t += s->area(); return t;
}
```

`total()` is **closed** — it never changes. The system is **open** — drop in `Triangle` and you're done.

---

## 3. Visual: Closed Core, Open Edges

```mermaid
classDiagram
    class Shape { <<abstract>> +area() }
    Shape <|-- Circle
    Shape <|-- Rect
    Shape <|-- Triangle
    note for Shape "CLOSED: never edited"
    note for Triangle "OPEN: add freely"
```
**Reading the diagram.** A single inheritance fan: `Circle`, `Rect`, `Triangle` all `<|--` *are* a `Shape`. The two notes capture the whole principle. The base `Shape` is marked **CLOSED — never edited**: callers compute area through `Shape.area()` and never need touching. `Triangle` is marked **OPEN — add freely**: a new shape is a *new subclass*, not an edit to existing code. So read the arrows as the extension points — growth happens by *adding boxes at the bottom*, never by reopening the box at the top. That's "open for extension, closed for modification" made visual.

---

## 4. The Mechanism: Abstraction Points

OCP works by predicting where change happens and placing an **abstraction** there. You can't be closed against *everything* — you choose the axis of variation. Picking the wrong axis = wasted indirection. So OCP is strategic: protect against the changes you reasonably expect (new payment types, new exporters), not imaginary ones.

## 5. OCP + Strategy (Pattern Preview)

```cpp
struct Discount { virtual int apply(int p) = 0; };
struct NoDiscount : Discount { int apply(int p) override { return p; } };
struct PercentOff : Discount { int apply(int p) override { return p * 9 / 10; } };
// New promo → new class; checkout code untouched.
```

---

## 6. Interview Questions

1. **Refactor:** A `PaymentProcessor::pay()` has `if/else` for cash/card/UPI. Make it OCP-compliant. *(Strategy: `IPayment` + subclasses.)*
2. **Limit:** Can code be 100% closed? *(No — choose variation axes; YAGNI vs OCP balance.)*
3. **Spot:** Which pattern is "OCP as a pattern"? *(Strategy / Factory.)*

## ✅ Takeaways
- Add classes, don't edit working code.
- Growing `switch` = OCP smell.
- Achieved via polymorphism/Strategy; pick variation axes wisely.

➡ Next: [Liskov Substitution Principle](./03_Liskov_Substitution.md)
