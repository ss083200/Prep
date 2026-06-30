# Proxy — A Stand-In That Guards the Real Thing

> **Goal:** Put a lookalike object in front of a real one so you can add behaviour — *delay loading until needed, check permission, cache, log* — without the client knowing the difference. We start from "what's a stand-in?", feel the cost of always loading a heavy object, then slip a proxy in front. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Real subject** = the heavy/sensitive object (a 50 MB image, a bank account, a DB).
- **Proxy** = a cheap stand-in with the *same interface*. Client talks to it, thinks it's the real thing.
- **Lazy load** = don't build the expensive object until the first time it's actually used.
- **Transparent** = proxy and real object share an interface, so the client code is identical for both.

---

# LEVEL 1 — Beginner: don't pay until you must

## 1.1 The problem

Loading a high-res image takes time and memory. If a gallery loads all 100 thumbnails up front, but the user only views 3, you wasted 97 loads.

```cpp
Image img("huge.jpg");   // loads 50 MB NOW, even if never displayed 😩
// ... user never scrolls down ...
```

You want the *same* `display()` call, but the load happens **only when display() is first called**. A stand-in can do that: hold the filename, and create the real image lazily.

🔑 **Remember:** *"Same handle, smarter behaviour."* The caller can't tell whether it's holding the real thing or a guard.

---

# LEVEL 2 — Intermediate: lazy-loading proxy

```cpp
#include <iostream>
#include <string>
#include <memory>
struct Image { virtual void display()=0; virtual ~Image()=default; };   // shared interface
struct Real : Image {                                                    // REAL SUBJECT
    std::string f;
    Real(std::string n):f(n){ std::cout<<"loading "<<f<<"\n"; }          // expensive
    void display() override { std::cout<<"show "<<f<<"\n"; }
};
struct Proxy : Image {                                                   // PROXY
    std::string f; std::unique_ptr<Real> real;
    Proxy(std::string n):f(n){}                                          // cheap, no load
    void display() override { if(!real) real=std::make_unique<Real>(f); real->display(); }
};
int main(){
    Image* p=new Proxy("huge.jpg");   // nothing loads yet
    std::cout<<"created\n";
    p->display();                     // loads NOW, then shows
    p->display();                     // already loaded, just shows
    delete p;
}
```
**Output:**
```
created
loading huge.jpg
show huge.jpg
show huge.jpg
```
"loading" appears *after* "created" and only *once* — proof of lazy + cached load.

---

# LEVEL 3 — Advanced: more flavours of stand-in

```mermaid
flowchart LR
    Cli[client] --> P[Proxy] -. lazy .-> R[Real Image]
```
**Reading the diagram.** A straight left-to-right pipe: the `client` calls the `Proxy`, and the `Proxy` *optionally* reaches the `Real Image` (the dashed `-. lazy .->` arrow means \"only when actually needed\"). The key visual: the client's arrow stops at the **Proxy**, not the real object — the client never holds the real thing directly. Because the proxy presents the **same interface** as the real image, the client can't tell the difference; the proxy is free to delay, guard, log, or cache the call to the real object behind it. Swap the proxy's job (lazy → auth → cache) and the client arrow is unchanged.

Same shape, different jobs: **Virtual** (lazy load, above) · **Protection** (check role before forwarding) · **Logging** (record every call) · **Cache** (return stored result). Client code never changes — the proxy decides.

```
display() → proxy: real==null? build it → forward.  2nd call: reuse → forward.
```
ORMs use proxies for lazy DB rows; gRPC/REST stubs are remote proxies; `shared_ptr` is a smart pointer = a proxy for raw memory.

## Pitfalls
- Proxy must keep the *same interface* or it's not transparent. - Over-caching → stale data; protection proxies must not leak the real object.

## Exercises
1. (beg) protection proxy: block `display()` unless `admin`. 2. (mid) count calls. 3. (adv) cache results so repeats are instant.

## ✅ Takeaways — Proxy = same-interface stand-in adding lazy/auth/log/cache; client unaware; only pay for expensive work when needed.

➡ Next: [Bridge](./06_Bridge.md)
