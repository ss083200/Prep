# Facade — One Simple Door to a Very Messy Room

> **Goal:** Learn to hide a complicated subsystem (many classes, called in a specific order) behind one friendly method, so callers don't need a PhD in your internals. We start from zero (*what's a "subsystem"?*), watch client code drown in setup steps, then put a clean facade in front. Diagrams, runnable code, expected output, dry runs.

---

## 📖 Tiny Glossary (read first, 30 seconds)

- **Subsystem** = a cluster of classes that only work together if you call them in the right order.
- **Facade** = one class with a simple method that performs that whole dance for you.
- **Coupling** = how many things a caller must know about. Facade lowers it from "20 classes" to "1 door."

---

# LEVEL 1 — Beginner: too many steps to do one thing

## 1.1 The problem

Starting a car *actually* involves: turn on the fuel pump, boot the engine computer (ECU), crank the starter, release. Imagine if every driver had to do this manually:

```cpp
Fuel f; Starter s; ECU e;
f.on();          // step 1
e.boot();        // step 2 — must be after fuel
s.crank();       // step 3 — must be after ECU
// forget the order → car doesn't start, or worse
```

Now imagine this in a real app: a video converter needs codecs, buffers, audio mixers, file writers — *seven* classes in a fragile sequence. Every caller copy-pastes the sequence. One reorders it, breaks everything.

```
client → Fuel → ECU → Starter → ...  (client must know ALL of this) 😩
```

🔑 **Remember:** *"Turn the key, not the wires."* You press start; you don't manually sequence the fuel pump.

---

# LEVEL 2 — Intermediate: one door does the dance

```cpp
#include <iostream>
struct Fuel   { void on(){    std::cout<<"fuel on\n"; } };
struct ECU    { void boot(){  std::cout<<"ecu boot\n"; } };
struct Starter{ void crank(){ std::cout<<"crank\n"; } };

struct Car {                                  // the FACADE
    Fuel f; ECU e; Starter s;
    void start(){ f.on(); e.boot(); s.crank(); std::cout<<"ready\n"; } // correct order, once
};
int main(){ Car().start(); }
```
**Output:**
```
fuel on
ecu boot
crank
ready
```
The right sequence lives in *one* place. Callers just `start()`. Three subsystems, one call.

```mermaid
flowchart LR
    Cli[client] --> Car[Car.start]
    Car --> F[Fuel]
    Car --> E[ECU]
    Car --> S[Starter]
```
**Reading the diagram.** A simple fan-out: the `client` touches **one** box (`Car.start`), and *that* box fans out to the three subsystems (`Fuel`, `ECU`, `Starter`). The shape is the whole message — the client has a single arrow, while all the messy multi-step wiring sits *behind* the facade. Compare it to a world without the facade, where the client would need three arrows of its own and have to know the right order. The facade doesn't hide the subsystems (they're still drawable); it just gives callers one tidy entry point.

---

# LEVEL 3 — Advanced: not a wall, just a door

## 3.1 Facade simplifies, it doesn't forbid
The facade is the *easy* path, not the *only* path. A power user can still reach a subsystem directly for an edge case. You add convenience without locking anyone out.

## 3.2 Real bigger example: a home theatre
```cpp
struct Lights{ void dim(){std::cout<<"dim\n";} }; struct Screen{ void down(){std::cout<<"screen\n";} };
struct Sound{ void on(){std::cout<<"sound\n";} }; struct Player{ void play(){std::cout<<"play\n";} };
struct Theatre{ Lights l; Screen sc; Sound a; Player p;
    void watch(){ l.dim(); sc.down(); a.on(); p.play(); } };
// Theatre().watch();  → one call, four subsystems
```

## 3.3 Coupling: before vs after
```
Before: client knows 4 classes + order        After: client knows 1 (Theatre)
   ●──►Lights ●──►Screen ●──►Sound ●──►Player     ●──► Theatre.watch()
```
Compilers expose `compile()` hiding lexer→parser→codegen; SDKs hide auth+http+retry behind one client.

## Pitfalls
- A facade that grows tentacles into everything becomes a **god-class** — keep it thin, delegate. - Don't hide so much that legit advanced use is impossible.

## Exercises
1. (beg) `watchMovie()` over lights+screen+sound. 2. (mid) add `endMovie()` reversing it. 3. (adv) wrap an order pipeline: inventory+payment+shipping behind `placeOrder()`.

## ✅ Takeaways — Facade = one clean entry hiding a multi-step subsystem; cuts coupling, keeps direct access optional, must stay thin.

➡ Next: [Composite](./04_Composite.md)
