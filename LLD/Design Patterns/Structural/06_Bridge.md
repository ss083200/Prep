# Bridge — Split Two Things That Change Independently

> **Goal:** When an object varies along *two* axes at once (e.g. **shape** × **colour**, **remote** × **device**), inheritance explodes into a class for every combination. Bridge splits the two axes into separate hierarchies and connects them with a reference (the "bridge"), so each side grows on its own. We start from the combinatorial blowup, then bridge it. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Abstraction** = the side the client uses (e.g. `Shape`, `RemoteControl`).
- **Implementation** = the side that does the low-level work (e.g. `Color`, `Device`).
- **Bridge** = the abstraction *holds a pointer* to an implementation instead of inheriting from it.
- **Combinatorial explosion** = N×M subclasses when you mix two axes with inheritance.

---

# LEVEL 1 — Beginner: the class explosion

## 1.1 The problem

You have shapes (Circle, Square) and colours (Red, Blue). With inheritance you end up making one class per combination:

```
RedCircle  BlueCircle  RedSquare  BlueSquare        2 shapes × 2 colours = 4 classes
```

Add Green? Now 6. Add Triangle? Now 9. The count is **shapes × colours** — it multiplies. 😩

```cpp
struct RedCircle  : Shape { void draw(){ /* red + circle */ } };
struct BlueCircle : Shape { void draw(){ /* blue + circle */ } };  // copy-paste hell
struct RedSquare  : Shape { ... };  // ... and on, and on
```

🔑 **Remember:** *"Don't multiply — connect."* Keep shapes in one list, colours in another, and *link* them at runtime.

---

# LEVEL 2 — Intermediate: bridge the two sides

```cpp
#include <iostream>
#include <string>
#include <memory>
struct Color { virtual std::string name()=0; virtual ~Color()=default; };  // IMPLEMENTATION
struct Red  : Color { std::string name() override { return "red"; } };
struct Blue : Color { std::string name() override { return "blue"; } };

struct Shape {                                                             // ABSTRACTION
    std::shared_ptr<Color> color;                                          // the BRIDGE (a pointer)
    Shape(std::shared_ptr<Color> c):color(c){}
    virtual void draw()=0; virtual ~Shape()=default;
};
struct Circle : Shape {
    using Shape::Shape;
    void draw() override { std::cout<<"circle in "<<color->name()<<"\n"; }
};
struct Square : Shape {
    using Shape::Shape;
    void draw() override { std::cout<<"square in "<<color->name()<<"\n"; }
};
int main(){
    auto red=std::make_shared<Red>(); auto blue=std::make_shared<Blue>();
    Circle(red).draw();
    Circle(blue).draw();
    Square(red).draw();
}
```
**Output:**
```
circle in red
circle in blue
square in red
```
Two shapes + two colours = **4 combinations from 2+2 classes**, not 4 classes. Add Green: write *one* class, every shape can use it.

---

# LEVEL 3 — Advanced: addition, not multiplication

```mermaid
classDiagram
    class Shape { +Color color; +draw() }
    class Circle
    class Square
    class Color { +name() }
    class Red
    class Blue
    Shape <|-- Circle
    Shape <|-- Square
    Color <|-- Red
    Color <|-- Blue
    Shape o--> Color : bridge
```
**Reading the diagram.** Look for **two separate inheritance ladders**: on the left `Circle`/`Square` `<|--` *are* `Shape`s (the *abstraction* axis); on the right `Red`/`Blue` `<|--` *are* `Color`s (the *implementation* axis). The one arrow joining them, `Shape o--> Color`, is **the bridge** — a `Shape` *holds a* `Color` rather than inheriting from it. That single composition link is what stops the two axes from multiplying: without it you'd need `RedCircle`, `BlueCircle`, `RedSquare`, `BlueSquare` (2×2 classes); with it you write 2 shapes + 2 colors and combine them at runtime (2+2 classes). Add a `Green` and *every* shape can use it for free — no new shape classes.

Two independent ladders joined by one arrow. Counts add (**2 + 2**) instead of multiply (**2 × 2**).

```
Circle(red).draw() → Circle.draw() asks its color → "red" → "circle in red"
```
Classic real use: a `RemoteControl` (basic/advanced) bridging a `Device` (TV/Radio); a cross-platform GUI where `Window` bridges a `Platform` renderer. **Bridge vs Adapter:** Adapter retro-fits an *existing* mismatch; Bridge is *designed up front* to keep two axes apart.

## Pitfalls
- Only worth it when *both* sides really vary — for one axis it's over-engineering. - Don't confuse with Strategy (Strategy swaps *behaviour*; Bridge separates *two dimensions*).

## Exercises
1. (beg) add Green without touching Circle/Square. 2. (mid) add Triangle, reuse all colours. 3. (adv) build Remote × Device (TV/Radio) with `volumeUp()`.

## ✅ Takeaways — Bridge = split abstraction from implementation, link by pointer; turns N×M class explosion into N+M; each axis evolves alone.

➡ Next: [Flyweight](./07_Flyweight.md)
