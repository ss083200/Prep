# Abstract Factory — From "Make One Thing" to "Make a Matching Set"

> **Goal:** Once you can make one object with a factory, the next headache is making *several that must match* — a button and a checkbox that should both be "Windows" or both "Mac," never a clashing mix. We start from zero and finish at swappable theme/driver families. Read top to bottom; each level adds one idea.

---

## 📖 Tiny Glossary (30 seconds)
- **Product** = a thing the factory makes (Button, Checkbox).
- **Variant** = a flavour of a product (WinButton vs MacButton).
- **Family** = a matching set of variants (all-Windows or all-Mac).
- **Consistency** = the rule "don't mix families." That's the whole point here.

---

# LEVEL 1 — Beginner: things that must match

## 1.1 The problem in one picture

You're drawing a screen with a button and a checkbox. They must share a look. If you create each with its own factory, nothing stops you mixing them:

```cpp
auto b = makeButton("win");     // Windows button
auto c = makeCheckbox("mac");   // Mac checkbox  ☠ mismatched UI
```

Two factories that don't know they're a team. One stray `"mac"` and your app looks assembled from spare parts. The consistency rule lives only in *your memory*, not the code — so it *will* break.

> 🪑 **Plain-English:** buying a furniture *set* vs random chairs and tables that clash. You want guaranteed-matching pieces.

🔑 **Remember:** *"Pick the factory once; everything it gives you matches."*

---

# LEVEL 2 — Intermediate: bundle the factories

## 2.1 Each product is an interface with variants

```cpp
struct Button  { virtual void render()=0; virtual ~Button()=default; };
struct Checkbox{ virtual void render()=0; virtual ~Checkbox()=default; };
struct WinBtn:Button  { void render()override{std::cout<<"[Win Button]\n";} };
struct MacBtn:Button  { void render()override{std::cout<<"(Mac Button)\n";} };
struct WinChk:Checkbox{ void render()override{std::cout<<"[x] Win check\n";} };
struct MacChk:Checkbox{ void render()override{std::cout<<"(o) Mac check\n";} };
```

## 2.2 One factory makes the WHOLE set

Instead of one factory per product, one factory makes every part of a family:

```cpp
struct GUIFactory{ virtual std::unique_ptr<Button> button()=0;
                   virtual std::unique_ptr<Checkbox> check()=0; virtual ~GUIFactory()=default; };
struct WinFactory:GUIFactory{
    std::unique_ptr<Button>   button()override{return std::make_unique<WinBtn>();}
    std::unique_ptr<Checkbox> check() override{return std::make_unique<WinChk>();} };
struct MacFactory:GUIFactory{
    std::unique_ptr<Button>   button()override{return std::make_unique<MacBtn>();}
    std::unique_ptr<Checkbox> check() override{return std::make_unique<MacChk>();} };
```

Pick `WinFactory` → only Windows parts come out. A Mac/Win mix is now physically impossible to write.

```mermaid
classDiagram
    class GUIFactory{ <<abstract>> +button() +check() }
    GUIFactory <|-- WinFactory
    GUIFactory <|-- MacFactory
    Button <|-- WinBtn
    Button <|-- MacBtn
    Checkbox <|-- WinChk
    Checkbox <|-- MacChk
```
**Reading the diagram.** Three inheritance ladders (`<|--` = is-a), one per concept: a `GUIFactory` ladder, a `Button` ladder, and a `Checkbox` ladder. The `WinFactory` / `MacFactory` are the **kits** — each one knows how to build a *whole matching set* (`button()` + `check()`). Read it as columns by family: everything `Win*` belongs together, everything `Mac*` belongs together. The factory is what *guarantees the set stays consistent* — ask a `MacFactory` and you can only ever get `MacBtn` + `MacChk`, never a `WinBtn` mixed with a `MacChk`. That \"families of related products, never mixed\" is exactly what separates Abstract Factory from a plain Factory Method (which makes *one* product).

---

# LEVEL 3 — Advanced: full program + swap families

```cpp
#include <iostream>
#include <memory>
#include <string>
struct Button{virtual void render()=0;virtual ~Button()=default;};
struct Checkbox{virtual void render()=0;virtual ~Checkbox()=default;};
struct WinBtn:Button{void render()override{std::cout<<"[Win Button]\n";}};
struct MacBtn:Button{void render()override{std::cout<<"(Mac Button)\n";}};
struct WinChk:Checkbox{void render()override{std::cout<<"[x] Win check\n";}};
struct MacChk:Checkbox{void render()override{std::cout<<"(o) Mac check\n";}};
struct GUIFactory{virtual std::unique_ptr<Button>button()=0;virtual std::unique_ptr<Checkbox>check()=0;virtual ~GUIFactory()=default;};
struct WinFactory:GUIFactory{std::unique_ptr<Button>button()override{return std::make_unique<WinBtn>();}std::unique_ptr<Checkbox>check()override{return std::make_unique<WinChk>();}};
struct MacFactory:GUIFactory{std::unique_ptr<Button>button()override{return std::make_unique<MacBtn>();}std::unique_ptr<Checkbox>check()override{return std::make_unique<MacChk>();}};

void buildScreen(GUIFactory& f){ f.button()->render(); f.check()->render(); } // OS-blind
std::unique_ptr<GUIFactory> pick(std::string os){
    if(os=="mac") return std::make_unique<MacFactory>();
    return std::make_unique<WinFactory>(); }
int main(){ auto f=pick("mac"); buildScreen(*f); }
```
**Output:**
```
(Mac Button)
(o) Mac check
```
Change `"mac"`→`"win"` and the entire UI flips together. OS is decided in exactly one line.

## A second example: database drivers
A driver family hands out a matching connection + command. Pick Postgres → you can never fire a MySQL command on it. That's literally why `connection.createCommand()` exists — the connection *is* the abstract factory.

```cpp
struct Conn{virtual void open()=0;}; struct Cmd{virtual void exec()=0;};
struct DB{virtual std::unique_ptr<Conn>conn()=0; virtual std::unique_ptr<Cmd>cmd()=0;};
struct PG:DB{/* postgres conn+cmd */}; struct MY:DB{/* mysql conn+cmd */};
```

## Factory Method vs Abstract Factory
One product via subclass vs a whole matching family. Abstract Factory = several factory methods on one interface.

## Honest weakness (know this for interviews)
Adding a *family* (Linux) is easy — one new factory. Adding a *product* (Slider) is painful — edit every factory. Open to families, closed to products. Pick the right axis.

## Pitfalls
Don't use it for a single product (that's just Factory Method dressed up); never mix parts from two factories.

## Exercises
1. add `Slider` (feel the pain) then `LinuxFactory` (feel the ease). 2. theme: Dark/Light fonts+colours. 3. combine with [Builder](./03_Builder.md): factory makes parts, builder assembles. 4. DB family with a result-reader product.

✅ Matching families behind one chosen factory; mismatch unwriteable. Add families easily, products painfully.

➡ Next: [Builder](./03_Builder.md)
