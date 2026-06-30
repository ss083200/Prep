# Decorator — Adding Features by Wrapping, Not by Breeding Subclasses

> **Goal:** Learn to bolt extra behaviour onto an object *at runtime* by wrapping it in layers — like a gift, then a bow, then a ribbon. We start from zero (*why is a subclass a bad fix here?*), watch the subclass count explode into the dozens, then assemble the Decorator stack one layer at a time. Diagrams, runnable code, expected output, dry runs. Nothing skipped.

---

## 📖 Tiny Glossary (read first, 30 seconds)

- **Component** = the base interface everyone shares (`Coffee` with `cost()`/`desc()`).
- **Concrete component** = the plain real thing (`Espresso`).
- **Decorator** = a wrapper that *is-a* Component **and** *has-a* Component: it adds a little, then forwards the rest to the thing it wraps.
- **Runtime** = decided while the program runs, not when it's compiled. Important — combos are chosen on the fly.

---

# LEVEL 1 — Beginner: the subclass explosion

## 1.1 The setup

You sell coffee. Plain espresso costs $2. Customers want add-ons: milk, sugar, whip. First instinct: make a class per combo.

```cpp
class Espresso {};
class EspressoMilk {};
class EspressoMilkSugar {};
class EspressoMilkSugarWhip {};
// ...and EspressoSugar, EspressoWhip, EspressoSugarWhip, EspressoMilkWhip...
```

Count them. 3 toppings → 2×2×2 = **8 classes**. Five toppings → **32**. Add caramel → double again. This is the **class explosion**, and it grows like a chain letter.

```
toppings:   1 → 2 classes   2 → 4   3 → 8   4 → 16   5 → 32   ...combinatorial misery
```

> 🎁 **Plain-English:** you don't manufacture a different gift box for every possible wrap+bow+ribbon combination. You wrap *one* gift, then add a bow, then a ribbon. Layers, not 32 pre-made boxes.

🔑 **Remember:** *"Wrap, then add."* Stack toppings *around* the coffee instead of one class per combination.

## 1.2 Why inheritance is the wrong tool here

A subclass is fixed at compile time. But "milk + sugar, no whip" is a *runtime* choice the customer makes at the counter. You can't pre-bake every choice into a class hierarchy. We need composition that snaps together live.

---

# LEVEL 2 — Intermediate: building the wrap stack

## 2.1 The rule: every layer is a Coffee, and holds a Coffee

A topping *is* a coffee (so it has cost/desc) and *contains* a coffee (so it can add to it). That dual nature is the whole trick:

```cpp
#include <iostream>
#include <memory>
#include <string>

struct Coffee { virtual int cost()=0; virtual std::string desc()=0; virtual ~Coffee()=default; };
struct Espresso:Coffee{ int cost()override{return 2;} std::string desc()override{return "espresso";} };

struct Milk:Coffee{ std::unique_ptr<Coffee> c; Milk(std::unique_ptr<Coffee> x):c(std::move(x)){}
    int cost()override{ return c->cost()+1; }                 // add 1, then ask the inner one
    std::string desc()override{ return c->desc()+"+milk"; } };
struct Sugar:Coffee{ std::unique_ptr<Coffee> c; Sugar(std::unique_ptr<Coffee> x):c(std::move(x)){}
    int cost()override{ return c->cost()+1; }
    std::string desc()override{ return c->desc()+"+sugar"; } };

int main(){
    std::unique_ptr<Coffee> d = std::make_unique<Espresso>();
    d = std::make_unique<Milk>(std::move(d));     // wrap with milk
    d = std::make_unique<Sugar>(std::move(d));    // wrap with sugar
    std::cout << d->desc() << " $" << d->cost() << "\n";
}
```

**Output:**
```
espresso+milk+sugar $4
```

## 2.2 Picture the layers

```
   Sugar(  Milk(  Espresso  )  )
    +$1     +$1     $2          = $4
   outer    mid    core
```

```mermaid
flowchart LR
    S[Sugar +1] --> M[Milk +1] --> E[Espresso $2]
    style E fill:#ddd
```
**Reading the diagram.** Read it as nested layers, outermost on the left: `Sugar` wraps `Milk` wraps `Espresso` (the shaded box = the **core** object). Each arrow is \"wraps / delegates to.\" A call enters at the leftmost wrapper and **dives inward** to the core, then each layer adds its bit **on the way back out** — that's why the cost accumulates `2 → 3 → 4`. Crucially every box has the *same* `Coffee` interface, so a wrapper can wrap either the core *or another wrapper* interchangeably. That uniformity is what lets you stack any number of toppings in any order at runtime.

## 2.3 Dry run — how cost() unwinds
```
Sugar.cost() = Milk.cost() + 1
Milk.cost()  = Espresso.cost() + 1
Espresso     = 2
→ Milk = 3 → Sugar = 4         each layer adds, core terminates
```
Same idea for `desc()`: "espresso" → "+milk" → "+sugar". The call dives to the core, then each wrapper tacks on its bit on the way out.

---

# LEVEL 3 — Advanced: real world, ordering, vs inheritance

## 3.1 Toppings chosen at runtime, any count, any order
```cpp
std::vector<std::string> order = {"milk","sugar","whip"};   // from user input
std::unique_ptr<Coffee> d = std::make_unique<Espresso>();
for (auto& t: order) {
    if (t=="milk")  d = std::make_unique<Milk>(std::move(d));
    if (t=="sugar") d = std::make_unique<Sugar>(std::move(d));
}
```
Unlimited combinations, zero new classes. That's the payoff inheritance can't match.

## 3.2 You already use this: Java/C++ I/O streams
`new BufferedReader(new FileReader(file))` — `BufferedReader` decorates a reader with buffering. Encryption, compression, logging streams all stack the same way.

## 3.3 Decorator vs Adapter vs Proxy
```
Adapter:   changes the interface (B looks like A)
Decorator: same interface, ADDS behaviour, stackable
Proxy:     same interface, CONTROLS access (lazy/secure)
```

## Pitfalls
- Many tiny layers make stack traces noisy. - The wrapped object's identity ≠ the wrapper (equality/casts surprise you). - Don't decorate when one subclass would do.

## Exercises
1. (beg) add `Whip` (+2). 2. (mid) build the stack from a `vector<string>`. 3. (adv) a Buffered+Encrypted output-stream stack with expected output.

## ✅ Takeaways
- Decorator stacks wrappers to add features at runtime; defeats subclass explosion (pure OCP).
- Each layer *is-a* and *has-a* component: add a bit, forward the rest.

➡ Next: [Facade](./03_Facade.md)
