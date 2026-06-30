# Singleton — From "One Object" to "Exactly One, Forever" (and Why People Hate It)

> **Goal:** Learn how to guarantee a class has only one instance, starting from zero — and learn, with equal care, why this is the most argued-about pattern in the book. You'll be able to write a correct Singleton *and* know when to refuse to. Read top to bottom; every idea is introduced one at a time, with pictures.

---

## 📖 Tiny Glossary (read this first, 30 seconds)
- **Instance** = one object made from a class.
- **Static** = belongs to the class, not to any object; exists once for the whole program's life.
- **Global access** = reachable anywhere just by typing a name.
- **Thread-safe** = still correct if two threads do it at the same time.
- **Mock** = a fake stand-in swapped in during tests.

---

# LEVEL 1 — Beginner: "I want only one logger"

## 1.1 The problem

A logger writes messages to a file. You want **one** shared logger so every part of the app writes to the same place. But normal classes let anyone make as many as they like:

```cpp
Logger a;     // opens app.log
Logger b;     // opens app.log AGAIN — two handles, jumbled writes
```

```
What you wanted:                 What you got:
   ┌──────────┐                  ┌──────────┐   ┌──────────┐
   │  Logger  │◄── everyone      │ Logger a │   │ Logger b │  ← two!
   └──────────┘                  └────┬─────┘   └────┬─────┘
        ▲                              ▼              ▼
   app.log (one)                  app.log        app.log (clash)
```

Singleton's job: make a second one *impossible* and give everyone the **same** one.

🔑 **Remember:** *"One and only one."* Lock the door (private constructor), hand out a single key (static accessor).

> 🔌 Plain-English: a city has one power grid, not one per appliance. Everything plugs into the same socket.

---

# LEVEL 2 — Intermediate: building it step by step

## 2.1 Step 1: stop other people constructing it
Make the constructor **private**. Now `Logger a;` won't compile anywhere outside the class. Good — but how does *anyone* get one? Through a `static` door:

```cpp
#include <iostream>
#include <string>
class Logger{
    Logger()=default;                            // private: outsiders can't build one
public:
    Logger(const Logger&)=delete;                // and can't copy one
    Logger& operator=(const Logger&)=delete;
    static Logger& instance(){                    // the one and only door
        static Logger inst;                       // built once, first call, kept forever
        return inst;
    }
    void log(const std::string& m){ std::cout<<"[log] "<<m<<"\n"; }
};
int main(){
    Logger::instance().log("server up");
    Logger::instance().log("request handled");    // same object both times
}
```
**Output:**
```
[log] server up
[log] request handled
```

## 2.2 What actually happens in memory

The `static Logger inst;` lives in **static storage** (not stack, not heap). It is born on the first `instance()` call and dies when the program ends. Every later call returns a reference to the *same* bytes:

```
First call:    instance() ─► is inst built? NO ─► construct ─► return &inst
Later calls:   instance() ─► is inst built? YES ──────────► return &inst
                                                              (same address)
Memory:  [ static area ]──► inst  ◄── all callers point here
```

```mermaid
sequenceDiagram
    participant A as Caller A
    participant B as Caller B
    participant S as Logger::instance()
    A->>S: instance()
    S->>S: build inst (first time)
    S-->>A: same Logger&
    B->>S: instance()
    S-->>B: same Logger& (reused)
```
**Reading the diagram.** This is a **sequence diagram** — time flows downward, each vertical line is one participant's lifeline, and each horizontal arrow is a call (`->>`) or a return (`-->>`). Watch the right-most lifeline `Logger::instance()`: the **first** caller (`A`) triggers `build inst (first time)` — the object is created exactly once. The **second** caller (`B`) gets a return with **no build step** — it's handed the *same* `Logger&`. The single creation event near the top, and the absence of a second one lower down, is the whole guarantee drawn out: many callers, one object, built lazily on first use.

Private constructor + deleted copy + one static = genuinely one.

```mermaid
classDiagram
    class Logger{ -Logger() +instance() Logger& +log() }
    note for Logger "ctor private · one static instance · copy deleted"
```
**Reading the diagram.** A single box — and that's the point. The `note` lists the three locks that make "only one" enforceable by the *compiler*, not by convention: the constructor `-Logger()` is **private** (the leading `-` = private) so outsiders can't `new` one; there's **one static instance** living inside; and the copy constructor is **deleted** so you can't clone it. The only public door is `+instance()` (the leading `+` = public), which always returns the *same* `Logger&`. Read the box as "sealed except for one labelled entrance."

---

# LEVEL 3 — Advanced: why pros use it sparingly

## 3.1 The real downsides (with a picture)
Singleton is a hidden wire from every class to one global object:

```
WITHOUT DI (Singleton):              WITH DI (inject):
  OrderSvc ─┐                          OrderSvc ── needs ──► Logger&
  EmailSvc ─┼─► Logger::instance()     EmailSvc ── needs ──► Logger&
  CacheSvc ─┘   (hidden, untestable)   tests pass a FAKE Logger easily
```
- **Global state** = hidden coupling; any function may secretly depend on it.
- **Hard to test:** there's one, forever — you can't swap a fake.
- **Static init order fiasco:** two singletons in different files, one uses the other at startup → undefined order.

## 3.2 Better default: inject it (DI)
```cpp
class Service{ Logger& log; public: Service(Logger& l):log(l){}  // pass in, don't grab global
    void go(){ log.log("working"); } };
// prod:  Service s(Logger::instance());   tests: Service s(fakeLogger);
```
Reserve Singleton for genuinely-one resources (config, connection pool); inject everywhere else.

## 3.3 Naive thread bug to avoid
Pre-C++11 double-checked locking with a raw pointer races during construction. The Meyers static above is thread-safe by the standard — prefer it; don't hand-roll locks.

## Pitfalls
Hidden deps, untestable, init order, accidental copies (we deleted them on purpose).

## Exercises
1. (beg) write the thread-safe Singleton from memory. 2. (mid) explain why two `instance()` results share an address. 3. (adv) refactor a global Singleton into DI and add a fake for tests.

✅ Private ctor + static accessor = one instance. Powerful but coupling-heavy — prefer DI; keep Singleton for truly-single resources.

➡ Next: [Prototype](./05_Prototype.md)
