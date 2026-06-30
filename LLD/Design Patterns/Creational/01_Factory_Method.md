# Factory Method — From "What's `new`?" to Plugin-Style Object Creation

> **Goal:** Learn why typing `new Truck()` everywhere quietly ruins your code, and fix it starting from zero. We assume you only know how to make an object. We finish at registry-driven, plugin-style factories. Read top to bottom; each level adds exactly one new idea. Nothing skipped.

---

## 📖 Tiny Glossary (read this first, 30 seconds)

- **`new`** = keyword that makes an object (`new Truck()`).
- **Concrete class** = a real class you can build (`Truck`). **Abstract/interface** = a promise of behaviour with no body (`Transport`).
- **Coupling** = how stuck-together two pieces of code are. Tight coupling = bad, hard to change.
- **Polymorphism** = many classes share one interface, so one variable can hold any of them.
- **Factory** = an object whose only job is to make other objects, so your real code doesn't have to.

If those words feel fuzzy, don't worry — we re-explain everything in context.

---

# LEVEL 1 — Beginner: the boring line that betrays you

## 1.1 The simplest case

You run a parcel company. Parcels go by truck:

```cpp
class Truck { public: void deliver(){ std::cout << "by road\n"; } };

Truck t;
t.deliver();         // "by road" — perfect
```

One type, one line. Nothing to see. You feel productive.

## 1.2 A second type arrives

Boss buys a ship. Now delivery depends on the situation, so you reach for the obvious `if`:

```cpp
void planDelivery(std::string mode){
    if(mode=="road"){ Truck t; t.deliver(); }
    else if(mode=="sea"){ Ship s; s.deliver(); }
}
```

Still fine! Two cases, ten lines. But feel the shape of it. Next month: air. Then drones. Then "carrier pigeon" (the marketing team is excited). Every. single. time. you crack open this tested function and bolt on another `else if`. One bad edit and you break road shipping while adding pigeons.

> 🚚 **Plain-English problem:** you've *hard-wired* the word "Truck" into the brain of your shipping department. Adding ships needs brain surgery. We want shipping that accepts plug-ins.

🔑 **Remember this:** *"`new` is glue."* Every `new Truck()` welds that exact class into the surrounding code. A factory is the solvent.

> **Aside — why not just more constructors / overloads?** You can't overload your way out of "which class do I even make?" The decision is the problem, not the arguments. So we move the *decision* somewhere safe.

---

# LEVEL 2 — Intermediate: a Simple Factory

## 2.1 Give every transport the same shape

First, make every transport promise the same method, `deliver()`, so the rest of the code can hold "some transport" without caring which:

```cpp
struct Transport{ virtual void deliver()=0; virtual ~Transport()=default; }; // the promise
struct Truck:Transport{ void deliver()override{ std::cout<<"by road\n"; } };
struct Ship :Transport{ void deliver()override{ std::cout<<"by sea\n";  } };
```

`Transport` is the interface; `Truck`/`Ship` keep the promise. Now a variable of type `Transport*` can point at either. That's polymorphism doing the heavy lifting.

## 2.2 Quarantine the messy decision in ONE place

```cpp
#include <iostream>
#include <memory>
#include <string>
struct Transport{ virtual void deliver()=0; virtual ~Transport()=default; };
struct Truck:Transport{ void deliver()override{ std::cout<<"by road\n"; } };
struct Ship :Transport{ void deliver()override{ std::cout<<"by sea\n";  } };

struct TransportFactory{                                  // not GoF, just tidy
    static std::unique_ptr<Transport> create(std::string m){
        if(m=="road") return std::make_unique<Truck>();
        if(m=="sea")  return std::make_unique<Ship>();
        throw std::invalid_argument("unknown: "+m);
    }
};
int main(){
    auto t = TransportFactory::create("sea");
    t->deliver();
}
```

**Output:**
```
by sea
```

The `if` didn't vanish — we **quarantined** it. Your business logic now says "give me transport" and never types `Truck`. One place to look, one place to change. For a lot of real code, *this is the finish line.* Don't apologise for stopping here.

### Dry run
```
create("sea")  → m=="road"? no → m=="sea"? yes → make Ship
return         → unique_ptr<Transport> pointing at a Ship
t->deliver()   → Ship::deliver → "by sea"
```

---

# LEVEL 3 — Advanced: the real Factory Method + plugins

## 3.1 Let subclasses decide (the GoF pattern)

Simple Factory still has a switch. The GoF version deletes it: creation becomes a method each subclass overrides.

```cpp
class Logistics{ public:
  virtual std::unique_ptr<Transport> create()=0;   // factory method
  void plan(){ auto t=create(); t->deliver(); }     // workflow, NEVER edited again
  virtual ~Logistics()=default; };
struct Road:Logistics{ std::unique_ptr<Transport> create()override{return std::make_unique<Truck>();} };
struct Sea :Logistics{ std::unique_ptr<Transport> create()override{return std::make_unique<Ship>();}  };
```

New transport = new subclass. `plan()` stays closed. That's the Open/Closed Principle.

```mermaid
classDiagram
    class Logistics{ <<abstract>> +create()* +plan() }
    class Transport{ <<abstract>> +deliver()* }
    Logistics <|-- Road
    Logistics <|-- Sea
    Transport <|-- Truck
    Transport <|-- Ship
```
**Reading the diagram.** Two small inheritance families, read with `<|--` = \"is-a\". On the left, `Road` and `Sea` *are* `Logistics`; on the right, `Truck` and `Ship` *are* `Transport`. The link between the families is **not** an arrow here — it's the `create()*` method (the `*` marks it abstract): `Logistics.plan()` calls `create()`, and each subclass decides *which* `Transport` to return (`Road` → `Truck`, `Sea` → `Ship`). So the base class owns the *workflow* (`plan()`) but defers the *one product-creation step* to subclasses. That deferred, overridable `create()` is the \"factory method.\" Notice `plan()` never names `Truck` or `Ship` — it only knows the `Transport` abstraction.

## 3.2 A second example: a document app

```cpp
struct Doc{ virtual void open()=0; virtual ~Doc()=default; };
struct PdfDoc:Doc{ void open()override{std::cout<<"open pdf\n";} };
struct WordDoc:Doc{ void open()override{std::cout<<"open word\n";} };
struct App{ virtual std::unique_ptr<Doc> make()=0; void run(){ make()->open(); } };
struct PdfApp:App{ std::unique_ptr<Doc> make()override{return std::make_unique<PdfDoc>();} };
// new file type → new App subclass, run() untouched
```

## 3.3 Kill the switch entirely: a registry (plugin style)
```cpp
std::map<std::string,std::function<std::unique_ptr<Transport>()>> reg = {
  {"road",[]{return std::make_unique<Truck>();}},
  {"sea", []{return std::make_unique<Ship>();}}};
auto t = reg.at("road")();        // add "air" by inserting a line — zero edits to logic
```
This is true OCP: types register themselves; logic never changes.

## 3.4 Honest take
Subclass-to-create only pays off if a hierarchy already exists. No hierarchy? Simple Factory is less ceremony. Don't build creators to feel architectural.

## Pitfalls
- Switch is fine for small, stable sets. - Forgetting `virtual ~` leaks when deleting via base pointer. - One creator per trivial type = YAGNI.

## Exercises
1. (beg) `ShapeFactory` → Circle/Square. 2. (mid) add Triangle without editing the client. 3. (adv) registry version. 4. document-app example for PDF/Word/Markdown. 5. when does Simple Factory beat Factory Method?

✅ `new` is glue; quarantine it. Upgrade to Factory Method/registry only when types vary often. Serves OCP + DIP.

➡ Next: [Abstract Factory](./02_Abstract_Factory.md)
