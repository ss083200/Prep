# Template Method — Fix the Recipe's Steps, Let Subclasses Fill the Blanks

> **Goal:** Many tasks follow the *same overall steps* but differ in the details. Making any hot drink is: boil water → add main ingredient → pour → add condiments. Tea and coffee differ only in two of those steps. Template Method puts the fixed skeleton in a base class and leaves "holes" for subclasses to fill — so the *order* is guaranteed and only the varying bits change. We start from duplicated procedures, then factor out the skeleton. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Template method** = the base-class method that defines the fixed sequence of steps (it's usually *not* overridden).
- **Primitive operation / step** = a step the base declares but subclasses implement (the "blanks").
- **Hook** = an optional step with a default (do-nothing) body a subclass *may* override.
- **Inversion of control** = the base class calls *your* steps ("don't call us, we'll call you").

---

# LEVEL 1 — Beginner: the same procedure copy-pasted

## 1.1 The problem

Making tea and making coffee share most steps. Written separately, you duplicate the skeleton:

```cpp
void makeTea(){    boilWater(); steepTea();   pour(); addLemon();  } // 😩
void makeCoffee(){ boilWater(); brewCoffee();  pour(); addSugar(); } // same shape, copied
```

The order (`boil → main → pour → condiment`) is duplicated. If you decide every drink should "warm the cup" first, you edit *both*. Nothing enforces that all drinks share the same shape.

🔑 **Remember:** *"Write the recipe once; leave blanks for the cook to fill."* The order is locked; only the fill-ins vary.

---

# LEVEL 2 — Intermediate: skeleton in the base, blanks in subclasses

```cpp
#include <iostream>
struct HotDrink {                                   // ABSTRACT base
    void make(){                                    // TEMPLATE METHOD — fixed order
        boilWater();
        brew();                                     // blank
        pour();
        addCondiments();                            // blank
    }
    void boilWater(){ std::cout<<"boil water\n"; }  // shared step
    void pour(){      std::cout<<"pour\n"; }         // shared step
    virtual void brew()=0;                           // subclass fills
    virtual void addCondiments()=0;                  // subclass fills
    virtual ~HotDrink()=default;
};
struct Tea : HotDrink {
    void brew() override { std::cout<<"steep tea\n"; }
    void addCondiments() override { std::cout<<"add lemon\n"; }
};
struct Coffee : HotDrink {
    void brew() override { std::cout<<"brew coffee\n"; }
    void addCondiments() override { std::cout<<"add sugar\n"; }
};
int main(){
    std::cout<<"-- Tea --\n";    Tea().make();
    std::cout<<"-- Coffee --\n"; Coffee().make();
}
```
**Output:**
```
-- Tea --
boil water
steep tea
pour
add lemon
-- Coffee --
boil water
brew coffee
pour
add sugar
```
`make()` is written **once**. Both drinks follow the exact same order; only `brew()` and `addCondiments()` differ. Want every drink to "warm the cup" first? Add it to `make()` once.

---

# LEVEL 3 — Advanced: skeleton + hooks

```mermaid
classDiagram
    class HotDrink { +make() template; +brew()*; +addCondiments()* }
    class Tea
    class Coffee
    HotDrink <|-- Tea
    HotDrink <|-- Coffee
```
**Reading the diagram.** Only `<|--` arrows here — pure **inheritance**: `Tea` and `Coffee` *are* `HotDrink`s. The `*` next to `brew()` and `addCondiments()` marks them **abstract** (the "blanks" subclasses must fill), while `make()` is concrete and *not* abstract — that's the **template method** that's written once in the base and inherited unchanged. So read it top-down: the parent owns the fixed algorithm (`make()`), the children supply only the varying steps. Unlike Strategy/State, there's no composition arrow — the variation comes through inheritance (compile-time), not a swappable held object (runtime).

A **hook** is an optional step with a default the subclass may override:
```cpp
virtual bool wantsCondiments(){ return true; }     // hook: default yes
void make(){ boilWater(); brew(); pour(); if(wantsCondiments()) addCondiments(); }
```
Now a "black coffee" subclass overrides the hook to return `false` — without touching the skeleton. The base class is in charge of the flow (inversion of control); subclasses only supply pieces.

```
Tea.make() → boilWater → brew(=steep) → pour → addCondiments(=lemon)
Coffee.make() → boilWater → brew(=coffee) → pour → addCondiments(=sugar)
```
Real uses: framework lifecycle methods (`onCreate`/`onStart`), sort routines calling your `compare()`, build pipelines, `std::sort` is *Strategy*; a unit-test base with `setUp()`/`tearDown()` around your `test()` is *Template Method*. **Template Method vs Strategy:** Template uses *inheritance* (compile-time, override steps); Strategy uses *composition* (runtime, swap whole algorithm).

## Pitfalls
- Inheritance-based → the structure is fixed at compile time and can get rigid; favour composition (Strategy) when you need runtime flexibility. - Too many abstract steps make subclasses tedious. - Don't let subclasses override the template method itself — keep the skeleton final/non-virtual.

## Exercises
1. (beg) add a `HotChocolate` drink. 2. (mid) add a `warmCup()` step to the skeleton — all drinks get it free. 3. (adv) add a `wantsCondiments()` hook and a `BlackCoffee` that skips condiments.

## ✅ Takeaways — Template Method = base class fixes the algorithm's skeleton & order, subclasses fill in the varying steps (and optional hooks); removes duplicated procedure; inheritance-based (cf. Strategy's composition).

➡ Next: [Chain of Responsibility](./07_Chain_Of_Responsibility.md)
