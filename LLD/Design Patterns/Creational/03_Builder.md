# Builder — From "What's an Object?" to Pro-Level Assembly

> **Goal:** Learn the Builder pattern starting from absolute zero. We assume you've barely written a class before. By the end you'll go from "make a pizza" to professional, immutable, validated builders. Read top to bottom — each level adds one new idea, slowly. Nothing skipped.

---

## 📖 Tiny Glossary (read this first, 30 seconds)

- **Class** = a blueprint. **Object** = a real thing made from that blueprint.
- **Constructor** = the special function that runs when you create an object, to fill it in.
- **Field / member** = a variable that lives inside an object (e.g. a pizza's `size`).
- **Method** = a function that lives inside a class.
- **Immutable** = can't be changed after it's created. Like a printed receipt.
- **Optional part** = something you *may* add (cheese) vs *must* have (size).

If those make sense, you're ready. We'll re-explain everything anyway.

---

# LEVEL 1 — Beginner: "I just want to make a pizza"

## 1.1 The simplest possible object

A pizza has a size. In C++ that's:

```cpp
class Pizza {
public:
    std::string size;        // one field
    Pizza(std::string s) { size = s; }   // constructor: fills it in
};

Pizza p("Large");            // make a Large pizza
```

`Pizza p("Large")` calls the constructor and sets `size = "Large"`. That's it. One ingredient, one slot. Life is good.

## 1.2 Now add toppings — and watch it get ugly

Real pizzas have toppings, and each is optional. So we add more fields, and the constructor grows to fill them:

```cpp
class Pizza {
public:
    std::string size;
    bool cheese, olives, pepperoni;
    Pizza(std::string s, bool c, bool o, bool p) {
        size = s; cheese = c; olives = o; pepperoni = p;
    }
};

Pizza p("Large", true, false, true);   // make one
```

Question: in `("Large", true, false, true)`, **which `true` is which?** Is the second one olives or pepperoni? You have to *memorise the order*. With 8 toppings you'd write 8 `true/false`s in a row. Forget the order once and you get pepperoni instead of cheese. The compiler won't warn you — both are `bool`.

> 🍕 **Plain-English problem:** ordering a pizza by shouting "Large, yes, no, yes, no, yes, no" instead of "Large, with cheese and pepperoni." The first is fragile; the second is how humans talk.

🔑 **Remember this line:** *"Build it like ordering at a counter: name each thing you add."*

## 1.3 The fix in one sentence

Instead of one giant constructor, use a **helper object** that lets you add ingredients **one at a time, by name**, and then says "ok, here's your pizza." That helper is the **Builder**.

---

# LEVEL 2 — Intermediate: building the Builder

## 2.1 First version — a builder you can read

```cpp
#include <iostream>
#include <string>

class Pizza {
public:
    std::string size = "Medium";
    bool cheese = false, olives = false;
    void describe() {
        std::cout << size << (cheese?" +cheese":"") << (olives?" +olives":"") << "\n";
    }
};

class PizzaBuilder {
    Pizza p;                                  // a half-made pizza we fill in
public:
    PizzaBuilder& setSize(std::string s){ p.size = s; return *this; } // add a part, give builder back
    PizzaBuilder& addCheese(){ p.cheese = true; return *this; }
    PizzaBuilder& addOlives(){ p.olives = true; return *this; }
    Pizza build(){ return p; }                // hand over the finished pizza
};

int main(){
    Pizza pie = PizzaBuilder().setSize("Large").addCheese().addOlives().build();
    pie.describe();
}
```

**Output:**
```
Large +cheese +olives
```

Read the build line in English: "Large, add cheese, add olives, build." *That's a sentence.* No mystery booleans.

## 2.2 The one weird trick: `return *this;`

Why does each method end with `return *this;`? So the **next** method can be glued onto the **same** builder. `*this` means "the builder I'm in." Returning it lets you write `.setSize().addCheese().addOlives()` in one chain instead of:

```cpp
PizzaBuilder b;
b.setSize("Large");
b.addCheese();
b.addOlives();
Pizza pie = b.build();
```

Same result — chaining is just nicer. That's all `return *this;` buys you.

### Step-by-step (dry run)
```
PizzaBuilder()      pizza: size=Medium cheese=F olives=F
 .setSize("Large")  size=Large            → returns builder
 .addCheese()       cheese=T              → returns builder
 .addOlives()       olives=T              → returns builder
 .build()           hand back the pizza
result: Large +cheese +olives
```

## 2.3 Required vs optional: put musts in the constructor

A pizza without a size is nonsense. Force the size; keep toppings optional:

```cpp
class PizzaBuilder {
    Pizza p;
public:
    PizzaBuilder(std::string size){ p.size = size; }  // MUST give size to even start
    PizzaBuilder& addCheese(){ p.cheese=true; return *this; }
    Pizza build(){ return p; }
};
// PizzaBuilder("Large").addCheese().build();   ✅
// PizzaBuilder().build();                       ❌ won't compile — good!
```

Beginner takeaway: required things go in the builder's constructor; optional things are the chainable methods.

---

# LEVEL 3 — Advanced: the professional builder

## 3.1 Make it immutable and validated

Pros want: once built, nobody can mutate it, and a bad pizza never exists. We hide the pizza's constructor and check rules in `build()`:

```cpp
#include <iostream>
#include <string>
#include <stdexcept>

class Pizza {
    std::string size; bool cheese, olives;
    Pizza(std::string sz,bool c,bool o):size(std::move(sz)),cheese(c),olives(o){} // private
    friend class PizzaBuilder;                       // only builder may construct
public:
    void describe() const { std::cout<<size<<(cheese?" +cheese":"")<<(olives?" +olives":"")<<"\n"; }
};
class PizzaBuilder {
    std::string size_; bool cheese_=false, olives_=false;
public:
    PizzaBuilder& setSize(std::string s){ size_=std::move(s); return *this; }
    PizzaBuilder& addCheese(){ cheese_=true; return *this; }
    PizzaBuilder& addOlives(){ olives_=true; return *this; }
    Pizza build(){
        if(size_.empty()) throw std::logic_error("size required");  // validate ONCE
        return Pizza(size_,cheese_,olives_);          // frozen, valid pizza
    }
};
int main(){
    Pizza pie = PizzaBuilder().setSize("Large").addCheese().build();
    pie.describe();
}
```
**Output:** `Large +cheese`. Try removing `setSize` → throws at `build()`. The pizza can never be born invalid, and once born it can't change.

```mermaid
classDiagram
    class PizzaBuilder { +setSize() +addCheese() +addOlives() +build() }
    class Pizza { -size -cheese +describe() }
    PizzaBuilder ..> Pizza : builds & freezes
    note for Pizza "private ctor: only builder builds"
```
**Reading the diagram.** Two boxes and a **dashed** arrow. `..>` is a **dependency** (\"builds & freezes\"): the `PizzaBuilder` *creates* a `Pizza` but doesn't permanently hold one — once `build()` returns the finished `Pizza`, the builder's job is done. The `note` is the enforcement detail: `Pizza`'s constructor is **private**, so *no one but the builder can make one*. Read together: all the messy step-by-step setup (`setSize`, `addCheese`, …) lives on the builder, and the resulting `Pizza` comes out fully-formed and immutable. The dashed (not solid) arrow is deliberate — it signals \"temporary creator,\" not \"has-a member,\" which is the heart of Builder.

## 3.2 A real production example: HTTP request

```cpp
#include <iostream>
#include <map>
#include <string>
class HttpRequest{ std::string method,url,body; std::map<std::string,std::string> h; int t=3000;
  HttpRequest()=default; friend class Req;
 public: void send()const{ std::cout<<method<<" "<<url<<" t="<<t<<"\n"; for(auto&[k,v]:h)std::cout<<"  "<<k<<": "<<v<<"\n"; if(!body.empty())std::cout<<"  body:"<<body<<"\n"; }};
class Req{ HttpRequest r; public:
  Req(std::string m,std::string u){ r.method=m; r.url=u; }   // required
  Req& head(std::string k,std::string v){ r.h[k]=v; return *this; }
  Req& body(std::string b){ r.body=b; return *this; }
  Req& timeout(int ms){ r.t=ms; return *this; }
  HttpRequest build(){ return r; } };
int main(){ Req("POST","/login").head("Accept","json").body("{u:sam}").timeout(5000).build().send(); }
```
**Output:**
```
POST /login t=5000
  Accept: json
  body:{u:sam}
```

## 3.3 Director — reuse a recipe
```cpp
struct Director{ static Pizza margherita(){ return PizzaBuilder().setSize("M").addCheese().build(); } };
```
Use only when the same recipe repeats; otherwise it's needless ceremony.

---

## Builder vs Factory
Factory: one call, give object now (few params). Builder: many steps + `build()` (many optional params).

## Pitfalls / edge cases
- Validate in `build()`, not setters. - Fresh builder per product (or `reset()`). - Overkill below ~4 fields — just use a constructor.

## Exercises
1. (beginner) add `addPepperoni()`. 2. (mid) reject empty size with a message. 3. (adv) immutable HTTP builder rejecting empty URL + `reset()`. 4. add Director `loaded()`.

## ✅ Takeaways
- Many `true/false` args = unreadable. Builder = name each part, then `build()`.
- `return *this;` enables chaining. Required→ctor, optional→methods. Pros validate+freeze.

➡ Next: [Singleton](./04_Singleton.md)
