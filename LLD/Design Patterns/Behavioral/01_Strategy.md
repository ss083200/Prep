# Strategy — Swap the Algorithm Without Touching the Caller

> **Goal:** Sometimes there are *many ways* to do one job — sort ascending or descending, pay by card or cash or crypto, compress with zip or rar. Strategy puts each "way" in its own object and lets you plug one in at runtime, so the caller stays the same while the behaviour changes. We start from a giant `if/else` of algorithms, then extract each into a swappable strategy. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Strategy** = one interchangeable algorithm wrapped in an object (e.g. "pay by card").
- **Context** = the class that *uses* a strategy but doesn't care which one (e.g. `Cart`).
- **Interface** = the shared method all strategies implement, so the context calls one signature.
- **Runtime swap** = change the algorithm while the program runs, not at compile time.

---

# LEVEL 1 — Beginner: the giant if/else of algorithms

## 1.1 The problem

A shopping cart needs to pay. With one method you cram every payment type into branches:

```cpp
void pay(std::string type, int amt){
    if(type=="card")  { /* card logic */ }
    else if(type=="cash"){ /* cash logic */ }
    else if(type=="crypto"){ /* crypto logic */ }   // add PayPal? edit this function 😩
}
```

Every new payment type means editing this function (breaks Open/Closed). The algorithms are tangled together and can't be reused or tested in isolation.

🔑 **Remember:** *"One job, many recipes — keep each recipe in its own box."* The cook (context) just picks a box.

---

# LEVEL 2 — Intermediate: each algorithm in its own object

```cpp
#include <iostream>
#include <memory>
struct Pay { virtual void pay(int amt)=0; virtual ~Pay()=default; };   // STRATEGY interface
struct Card   : Pay { void pay(int a) override { std::cout<<"card "<<a<<"\n"; } };
struct Cash   : Pay { void pay(int a) override { std::cout<<"cash "<<a<<"\n"; } };
struct Crypto : Pay { void pay(int a) override { std::cout<<"crypto "<<a<<"\n"; } };

struct Cart {                                                          // CONTEXT
    std::shared_ptr<Pay> method;
    void setMethod(std::shared_ptr<Pay> m){ method=m; }                // swap at runtime
    void checkout(int amt){ method->pay(amt); }                        // doesn't know which
};
int main(){
    Cart c;
    c.setMethod(std::make_shared<Card>());   c.checkout(100);
    c.setMethod(std::make_shared<Crypto>()); c.checkout(50);           // swapped live
}
```
**Output:**
```
card 100
crypto 50
```
`Cart::checkout` never changes. Adding PayPal = write one new class implementing `Pay`; the cart code stays untouched (Open/Closed honoured).

---

# LEVEL 3 — Advanced: how it's wired

```mermaid
classDiagram
    class Cart { +Pay method; +checkout() }
    class Pay { +pay() }
    class Card
    class Cash
    class Crypto
    Cart o--> Pay : holds
    Pay <|-- Card
    Pay <|-- Cash
    Pay <|-- Crypto
```
**Reading the diagram.** First, the UML arrows you'll see throughout these notes:
- `<|--` = **inheritance** ("is-a"): `Card`, `Cash`, `Crypto` are each a `Pay`.
- `o-->` = **composition/aggregation** ("has-a"): `Cart` *holds* a `Pay`.
- `-->` = a plain **association/uses** link.

So the picture says: `Cart` (the **context**) owns a reference to the `Pay` **interface** — not to any concrete class. The three concrete strategies (`Card`/`Cash`/`Crypto`) plug into that single slot. Because the arrow from `Cart` points at the *interface* (top box), swapping which strategy sits in the slot never changes `Cart`. That one detail — context → interface, concretes → interface — is the whole pattern in one image.

The context holds a *pointer to the interface*, not a concrete type — so any strategy fits.

```
setMethod(Card) → checkout(100) → method->pay(100) → "card 100"
setMethod(Crypto) → checkout(50) → method->pay(50) → "crypto 50"
```
Real uses: sort comparators (`std::sort` takes a strategy!), compression algorithms, route planners (drive/walk/transit), pricing rules. **Strategy vs State:** Strategy is *chosen by the client*; State *changes itself* based on internal conditions.

## Pitfalls
- For just one or two fixed options, a plain function or lambda may be enough — don't over-class. - The client must know enough to pick the right strategy. - Many tiny strategy classes can add boilerplate (lambdas / `std::function` can lighten it).

## Exercises
1. (beg) add a `PayPal` strategy without editing `Cart`. 2. (mid) make `Cart` take a strategy in its constructor. 3. (adv) sort a vector with ascending vs descending strategies passed in.

## ✅ Takeaways — Strategy = family of interchangeable algorithms behind one interface; context holds a pointer and swaps at runtime; new algorithms add classes, never edits.

➡ Next: [Observer](./02_Observer.md)
