# Flyweight — Share the Repeating Parts to Save Memory

> **Goal:** When you need *millions* of similar objects (every character in a document, every tree in a forest, every bullet in a game), storing the repeating data in each one wastes huge memory. Flyweight splits each object into **shared** data (same for many) and **unique** data (passed in per use), then keeps one shared copy in a pool. We start from the memory blowup, then share. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Intrinsic state** = data that's the *same* across many objects → store once, share (the letter `'a'`'s font/glyph).
- **Extrinsic state** = data that's *different* each time → pass in from outside (the `'a'`'s x,y position).
- **Flyweight** = the small shared object holding only intrinsic state.
- **Factory/pool** = a cache that hands out the *same* flyweight instead of making duplicates.

---

# LEVEL 1 — Beginner: a million near-identical objects

## 1.1 The problem

A document has 1,000,000 characters. If each `Character` stores its font, size, glyph bitmap *and* position, you copy the font data a million times.

```cpp
struct Char { std::string font; int size; Bitmap glyph; int x,y; }; // font+glyph repeated 1M× 😩
std::vector<Char> doc(1'000'000);   // font data duplicated everywhere → gigabytes
```

But the letter `'a'` always has the same font and glyph — only its **position** changes. The repeating part (font/glyph) is *intrinsic*; the position is *extrinsic*.

🔑 **Remember:** *"Store what repeats once; pass what differs."* One shared `'a'` glyph, a million positions.

---

# LEVEL 2 — Intermediate: a shared pool of glyphs

```cpp
#include <iostream>
#include <unordered_map>
#include <memory>
struct Glyph {                                   // FLYWEIGHT — intrinsic only
    char c;
    Glyph(char ch):c(ch){ std::cout<<"build glyph "<<c<<"\n"; } // expensive, want once
    void draw(int x,int y){ std::cout<<c<<" at "<<x<<","<<y<<"\n"; } // x,y are EXTRINSIC
};
struct Factory {                                 // POOL — reuse, never duplicate
    std::unordered_map<char,std::shared_ptr<Glyph>> pool;
    std::shared_ptr<Glyph> get(char c){
        if(!pool.count(c)) pool[c]=std::make_shared<Glyph>(c);
        return pool[c];
    }
};
int main(){
    Factory f;
    f.get('a')->draw(0,0);
    f.get('b')->draw(1,0);
    f.get('a')->draw(2,0);   // reuses the SAME 'a' glyph — no rebuild
    std::cout<<"unique glyphs="<<2<<"\n";
}
```
**Output:**
```
build glyph a
a at 0,0
build glyph b
b at 1,0
a at 2,0
unique glyphs=2
```
"build glyph a" prints **once** even though `'a'` is drawn twice — the pool returned the shared instance. Three draws, two glyph objects.

---

# LEVEL 3 — Advanced: why it scales

```mermaid
flowchart LR
    Cli[client] --> F[Factory]
    F --> A[Glyph a]
    F --> B[Glyph b]
    Cli -. x,y .-> A
    Cli -. x,y .-> B
```
**Reading the diagram.** Two kinds of arrow tell the whole story. The **solid** arrows (`client → Factory → Glyph a/b`) are how *shared* objects are obtained: the client always goes *through the `Factory`*, which keeps a pool and hands back the **same** glyph object for the same letter. The **dashed** `-. x,y .->` arrows are the *per-use* data — the position the client supplies on each call but which is **not stored** in the glyph. That split is the pattern: **intrinsic** state (the letter shape, shared, lives in the glyph) vs **extrinsic** state (the x,y, unique, passed in each time). Because many clients point at the *same* `Glyph a` box, a million characters reuse a handful of glyph objects.

1,000,000 characters → maybe **~100 glyph objects** (one per distinct letter) + a million tiny (x,y) pairs. Memory drops from "1M × glyph" to "100 × glyph + 1M × 2 ints."

```
get('a') → not in pool? build, cache. Later get('a') → in pool → return same ptr (no build).
```
Real uses: game engines sharing one tree/particle mesh across thousands of instances; text editors sharing glyphs; map renderers sharing icon sprites.

## Pitfalls
- Flyweights must be **immutable** (shared!) — never store per-use state inside them. - Only pays off with *many* duplicates; for a few objects it's needless complexity. - Extrinsic state must be supplied every call, which can clutter signatures.

## Exercises
1. (beg) add a counter proving only N glyphs built. 2. (mid) share `TreeType` (mesh+texture) across a forest, position extrinsic. 3. (adv) measure memory with/without the pool for 100k objects.

## ✅ Takeaways — Flyweight = split intrinsic (shared, immutable) from extrinsic (passed in); a factory pool reuses instances; massive memory savings when duplicates are many.

➡ Back to: [Structural Patterns](./README.md)
