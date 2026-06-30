# Prototype — From "Build New" to "Copy a Template"

> **Goal:** Sometimes building an object is slow, or you don't even know its exact type — but you already hold one. Prototype says: just copy it. We start from zero (what *is* a copy?) and finish at deep-copy registries, with diagrams for the part that bites everyone: shallow vs deep copy.

---

## 📖 Tiny Glossary (30 seconds)
- **Clone** = make an exact copy of an object.
- **Copy constructor** = the C++ function that copies: `Circle(const Circle&)`.
- **Shallow copy** = copies the pointer; both objects share the same inner buffer. Dangerous.
- **Deep copy** = copies the inner buffer too; the copy is fully independent. Safe.
- **Template/prototype** = a ready-made example you stamp copies from.

---

# LEVEL 1 — Beginner: copy instead of rebuild

Each enemy in your game takes 2 seconds to set up (load art, roll stats). You need 100. From scratch = 200 seconds. Or build **one**, copy it 99 times — near-instant.

```
Rebuild each:   [setup][setup][setup]... ×100   slow 🐌
Prototype:      [setup ONE] → copy,copy,copy...  fast ⚡
```

🔑 **Remember:** *"Copy, don't rebuild."* A cookie cutter: make one shape, press out many.

---

# LEVEL 2 — Intermediate: a clone() method

Give the base class a virtual `clone()` so you copy *without knowing the exact type*:

```cpp
#include <iostream>
#include <memory>
struct Shape{ virtual std::unique_ptr<Shape> clone() const=0;
              virtual void draw() const=0; virtual ~Shape()=default; };
struct Circle:Shape{ int r=5;
    std::unique_ptr<Shape> clone() const override{ return std::make_unique<Circle>(*this); } // copy ctor
    void draw() const override{ std::cout<<"circle r="<<r<<"\n"; } };
struct Square:Shape{ int s=3;
    std::unique_ptr<Shape> clone() const override{ return std::make_unique<Square>(*this); }
    void draw() const override{ std::cout<<"square s="<<s<<"\n"; } };
int main(){
    Circle c; c.r=7;
    Shape* proto=&c;            // we only know "a Shape"
    auto copy=proto->clone();   // clones the right type anyway
    copy->draw();
}
```
**Output:** `circle r=7`. You copied a Circle through a `Shape*` without ever typing "Circle" at the call site — that type-blindness is the whole point.

```mermaid
sequenceDiagram
    participant Cl as client
    participant P as proto: Shape*
    participant C as Circle
    Cl->>P: clone()
    P->>C: Circle(*this) copy ctor
    C-->>Cl: unique_ptr<Shape> (a Circle)
```
**Reading the diagram.** Time flows downward (a sequence diagram). The client holds only a `Shape*` (the `proto` lifeline) — it does **not** know it's a `Circle`. It sends `clone()`, and the prototype responds by invoking its **own copy constructor** (`Circle(*this)`), producing a brand-new `Circle` that's returned to the client *as a* `Shape`. The thing to notice: the client never names `Circle` anywhere — the object copies *itself*. That's what makes Prototype work when the concrete type is unknown at compile time: creation is delegated to the object, not to a `new Circle` the client would have to write.

---

# LEVEL 3 — Advanced: the shallow-vs-deep trap (with diagrams)

## 3.1 Why default copy is dangerous
If an object owns a raw pointer, the default copy duplicates the *pointer*, not the buffer. Two objects, one buffer → editing one changes both, and destruction frees it twice:

```
SHALLOW (bad):                       DEEP (good):
 a.buf ─┐                             a.buf ─► [####]
        ├─► [####]   ← shared          b.buf ─► [####]   ← separate
 b.buf ─┘                             independent, safe
   double free on destroy 💥           each frees its own ✅
```

Fix: copy the buffer in the copy constructor (or use smart pointers / Rule of 3-5, see OOPS/Memory_Management):
```cpp
struct Doc{ char* buf; Doc(const Doc& o){ buf=new char[100]; memcpy(buf,o.buf,100);} }; // deep
```

## 3.2 Registry of prototypes (create by name)
Keep ready templates; clone by key — types arrive as data:
```cpp
std::map<std::string,std::unique_ptr<Shape>> reg;
reg["circle"]=std::make_unique<Circle>();
reg["square"]=std::make_unique<Square>();
auto s = reg.at("circle")->clone();   // no idea of concrete type, still works
```

```mermaid
flowchart LR
    Reg[Registry] --> Cir[circle template]
    Reg --> Sq[square template]
    Cli[client] -->|clone circle| Cir --> New[fresh Circle]
```
**Reading the diagram.** The `Registry` box holds a set of ready-made **template** objects, one per key (`circle`, `square`). The client doesn't construct anything itself — it asks the registry for a key and follows the arrow: `client --clone circle--> circle template --> fresh Circle`. So the registry maps *names (data)* to *prototypes (objects)*, and cloning turns a string into a new object. Add a new shape by dropping one template into the map — no `if/else` on type names, no client changes. This is how "create by name at runtime" is achieved without a giant factory switch.

## Prototype vs Factory
Factory builds fresh from a class; Prototype copies a ready template. Use Prototype when setup is costly or the type is only known at runtime.

## Pitfalls
Forgetting deep copy; cloning objects with cycles; slicing if copied by value through the base.

## Exercises
1. (beg) add Triangle clone. 2. (mid) registry create-by-name. 3. (adv) deep-copy a shape owning a pointer; prove no double-free.

✅ Clone a template instead of rebuilding; deep-copy owned resources; registry = create-by-key.

➡ Back to [Creational overview](./README.md)
