# Adapter — Making Two Things That Refuse to Fit, Fit

> **Goal:** Learn the most practical structural pattern there is: a little translator that lets code expecting interface **A** happily use a class that only speaks interface **B**. We start from absolute zero (*what even is an "interface mismatch"?*), suffer through the wrong fixes, and finish at two-way adapters and real unit conversion. Diagrams, runnable code, expected output. Read top to bottom — nothing skipped.

---

## 📖 Tiny Glossary (read this first, 30 seconds)

- **Interface** = the set of method names a caller expects (e.g. "I will call `.draw()`").
- **Adaptee** = the existing, useful class that has the *wrong* method names/shape (`.paint()`).
- **Target** = the interface your code *wants* to talk to (`Renderer` with `.draw()`).
- **Adapter** = a small wrapper that *is* a Target but *forwards* to the Adaptee, translating as it goes.
- **Composition** = an object holding another object (vs inheriting from it).

If those feel fuzzy, that's fine — every one is re-explained in context below.

---

# LEVEL 1 — Beginner: the plug doesn't fit the socket

## 1.1 A concrete, tiny problem

Your drawing app is built around one rule: every drawable has a `draw()` method. Your code calls `draw()` everywhere. Clean.

```cpp
void renderScene(Renderer& r){ r.draw(); r.draw(); }   // your code only knows draw()
```

Now your boss hands you a brilliant third-party graphics library. It draws gorgeous stuff. One catch: its class is called `LegacyArt` and the method is `paint()`, not `draw()`. You **cannot** edit the library (it's someone else's, shipped as a binary). So:

```
your code  ──wants──►  .draw()
library    ──has────►  .paint()        ❌ they don't line up
```

The shapes don't match. It's a UK plug in a US socket. The electricity (the drawing) is fine — the *connector* is wrong.

🔑 **Remember:** *"Travel plug adapter."* Different socket, same electricity. A small piece in the middle translates one shape into the other. Nobody rewires the laptop or the wall.

## 1.2 The tempting-but-wrong fixes

> **Wrong fix #1 — "I'll just edit my code to call paint() everywhere."** Now your whole app is glued to one library's naming. Swap libraries later and you edit a thousand call sites. You've spread the mismatch instead of containing it.
>
> **Wrong fix #2 — "I'll fork the library and rename paint()."** Congratulations, you now maintain a fork forever and lose every upstream update. Please don't.

We want the rest of the app to keep saying `draw()`, while the library keeps offering `paint()`, and **one** small piece bridges them. That piece is the Adapter.

---

# LEVEL 2 — Intermediate: wrap and translate

## 2.1 The whole thing, runnable

```cpp
#include <iostream>

// TARGET: the interface YOUR code already expects
struct Renderer { virtual void draw()=0; virtual ~Renderer()=default; };

// ADAPTEE: the useful class with the "wrong" method (pretend you can't change it)
struct LegacyArt { void paint(){ std::cout << "art painted\n"; } };

// ADAPTER: looks like a Renderer, secretly forwards to LegacyArt
struct ArtAdapter : Renderer {
    LegacyArt a;                       // composition: hold the adaptee
    void draw() override { a.paint(); }// translate draw() → paint()
};

void renderScene(Renderer& r){ r.draw(); }    // app code, blissfully unaware
int main(){
    ArtAdapter adapter;
    renderScene(adapter);              // app calls draw(); adapter calls paint()
}
```

**Output:**
```
art painted
```

Your `renderScene` only knows `Renderer::draw()`. The adapter *is-a* `Renderer`, so it fits the socket, and inside it quietly calls `paint()`. The mismatch now lives in exactly one tiny class.

```mermaid
classDiagram
    class Renderer { <<interface>> +draw() }
    class LegacyArt { +paint() }
    class ArtAdapter { +draw() }
    Renderer <|.. ArtAdapter : is-a
    ArtAdapter --> LegacyArt : has-a / forwards
    note for ArtAdapter "draw() calls a.paint()"
```
**Reading the diagram.** Three boxes, two arrow styles. `<|..` (dashed inheritance) means `ArtAdapter` *implements* the `Renderer` interface the app expects — so the app accepts it as a `Renderer`. `-->` (\"has-a / forwards\") means the `ArtAdapter` *holds* a `LegacyArt` inside it. Put together: the adapter wears the **interface the client wants** on the outside (`draw()`), and **forwards** to the **method the legacy class actually has** (`paint()`) on the inside. The `note` spells out that translation. The legacy `LegacyArt` box is never touched — that's the point: adapt, don't rewrite.

## 2.2 Dry run — follow the call
```
renderScene(adapter)
   r.draw()                 → ArtAdapter::draw()
       a.paint()            → LegacyArt::paint()  → prints "art painted"
done. app never knew paint() existed.
```

> **Aside:** notice the adapter *holds* a `LegacyArt` (composition) rather than inheriting from it. Holding is flexible — you can swap which adaptee you wrap, wrap an already-built one, even wrap several. This is the "object adapter," and it's the one to reach for 95% of the time.

---

# LEVEL 3 — Advanced: real units, object vs class, two-way

## 3.1 Adapters translate *values*, not just names

Names are the easy case. The juicy one is converting data. Your dashboard wants Fahrenheit; the sensor only gives Celsius:

```cpp
#include <iostream>
struct FahrenheitSensor{ virtual double f()=0; virtual ~FahrenheitSensor()=default; }; // target
struct CelsiusSensor{ double c(){ return 25.0; } };                                      // adaptee
struct TempAdapter:FahrenheitSensor{ CelsiusSensor s;
    double f() override { return s.c()*9.0/5.0 + 32.0; } };                              // translate
int main(){ FahrenheitSensor* d=new TempAdapter; std::cout<<d->f()<<"\n"; delete d; }
```
**Output:** `77`. The adapter does real math (25°C → 77°F) behind the expected interface.

## 3.2 Object adapter vs class adapter

```
Object adapter (preferred):   Adapter HAS-A adaptee  (composition) → flexible
Class adapter:                Adapter IS-A adaptee   (mult. inherit) → rigid, avoid
```
Class adapters bind to one concrete adaptee via multiple inheritance and can't wrap an existing instance. Use object adapters.

## 3.3 Two-way adapter
If both sides occasionally need to call each other, implement *both* interfaces in one adapter so either world can drive it. Handy when integrating two legacy systems.

```mermaid
flowchart LR
    A[System A wants Renderer] --> AD[Two-way Adapter]
    B[System B wants Painter] --> AD
    AD --> A
    AD --> B
```
**Reading the diagram.** Here the adapter in the middle has arrows going **both ways**. `System A` (which speaks `Renderer`) and `System B` (which speaks `Painter`) both point *into* the one `Two-way Adapter`, and the adapter points *back out* to both. That's the visual signature of a two-way adapter: it **implements both interfaces at once**, so either system can call it and it forwards to the other. Use this only when two worlds genuinely need to drive each other; a normal one-way adapter (the class diagram up top) is simpler when traffic flows in a single direction.

## Pitfalls
- An adapter should **only translate** — no business logic sneaking in. If it grows, that's a different pattern.
- A swarm of adapters is a smell: your interfaces disagree everywhere; fix the design.
- Don't confuse with Decorator (adds behaviour, same interface) or Facade (simplifies many classes).

## Exercises
1. (beginner) Wrap a `MediaPlayer::start()` so old code calling `play()` works. 2. (mid) 25°C→77°F adapter; add `m`→`feet`. 3. (advanced) Two-way adapter between a `Json` and an `Xml` printer.

## ✅ Takeaways
- Adapter = a translator so two mismatched interfaces cooperate without editing either side.
- Prefer object adapter (composition). It can translate names *and* values. Keep it logic-free.

➡ Next: [Decorator](./02_Decorator.md)
