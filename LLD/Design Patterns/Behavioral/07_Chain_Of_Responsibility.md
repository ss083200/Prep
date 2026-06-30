# Chain of Responsibility — Pass the Request Along Until Someone Handles It

> **Goal:** Sometimes a request could be handled by one of several handlers, and you don't want the sender to know *which*. Think tech support: tier 1 tries, if it can't, it escalates to tier 2, then tier 3. Or expense approval: a manager approves up to \$1k, a director up to \$10k, the CEO beyond. Chain of Responsibility links handlers together; each either handles the request or passes it to the next. We start from a sender hard-wired to every handler, then build a clean chain. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Handler** = an object that can either deal with a request or pass it on.
- **Successor / next** = the handler to forward to if this one can't cope.
- **Chain** = handlers linked in a line; the request travels down it.
- **Decoupling** = the sender knows only the *first* handler, not who finally handles it.

---

# LEVEL 1 — Beginner: the sender knows everyone

## 1.1 The problem

An expense request needs approval based on amount. The naive way makes the sender check every level:

```cpp
void approve(int amt){
    if(amt<=1000)       manager.ok(amt);
    else if(amt<=10000) director.ok(amt);
    else                ceo.ok(amt);            // 😩 sender knows the whole org chart
}
```

The sender is glued to all approvers and their limits. Add a "VP" tier between director and CEO? Edit this function. Re-order limits? Edit again. The routing logic is centralized and brittle.

🔑 **Remember:** *"Try it yourself; if you can't, pass it up."* Each handler only knows its own limit and the next person in line.

---

# LEVEL 2 — Intermediate: link handlers into a chain

```cpp
#include <iostream>
#include <memory>
struct Handler {                                             // HANDLER
    std::shared_ptr<Handler> next;
    void setNext(std::shared_ptr<Handler> n){ next=n; }
    void handle(int amt){                                    // try, else forward
        if(canApprove(amt)) approve(amt);
        else if(next)       next->handle(amt);
        else                std::cout<<"nobody can approve "<<amt<<"\n";
    }
    virtual bool canApprove(int amt)=0;
    virtual void approve(int amt)=0;
    virtual ~Handler()=default;
};
struct Manager  : Handler { bool canApprove(int a) override { return a<=1000; }
                            void approve(int a) override { std::cout<<"manager approves "<<a<<"\n"; } };
struct Director : Handler { bool canApprove(int a) override { return a<=10000; }
                            void approve(int a) override { std::cout<<"director approves "<<a<<"\n"; } };
struct CEO      : Handler { bool canApprove(int a) override { return true; }
                            void approve(int a) override { std::cout<<"ceo approves "<<a<<"\n"; } };
int main(){
    auto m=std::make_shared<Manager>(); auto d=std::make_shared<Director>(); auto c=std::make_shared<CEO>();
    m->setNext(d); d->setNext(c);                            // build chain m → d → c
    m->handle(500);     // manager
    m->handle(5000);    // passes to director
    m->handle(999999);  // passes to ceo
}
```
**Output:**
```
manager approves 500
director approves 5000
ceo approves 999999
```
The caller always talks to `m` (the chain head) and never knows who finally approves. Each handler knows only its limit and its successor.

---

# LEVEL 3 — Advanced: the request travels

```mermaid
flowchart LR
    Req[request] --> M[Manager ≤1k]
    M -->|too big| D[Director ≤10k]
    D -->|too big| C[CEO ∞]
```

```mermaid
classDiagram
    class Handler { +next; +handle(amt); +canApprove()*; +approve()* }
    class Manager
    class Director
    class CEO
    Handler <|-- Manager
    Handler <|-- Director
    Handler <|-- CEO
    Handler o--> Handler : next
```
**Reading the diagram.** The flowchart (above) shows the *runtime* path of one request hopping rightward until someone says \"I'll take it.\" The class diagram shows the *structure* that makes that possible. The eye-catcher is the **self-loop** `Handler o--> Handler : next` — a `Handler` *holds a pointer to another* `Handler`. That single recursive link is what forms the chain (a linked list of handlers). The `<|--` arrows say `Manager`/`Director`/`CEO` *are* `Handler`s, so any of them can sit in any other's `next` slot. Because every box only knows the `Handler` interface (never the concrete next tier), you reorder or insert tiers by re-pointing `next` — no class is edited.

Insert a `VP` between director and CEO by changing two `setNext` calls — no handler code changes. The chain can also let *every* handler act (e.g. logging → auth → validation middleware) rather than stopping at the first.

```
handle(5000) @Manager: canApprove? no → next.handle(5000)
            @Director: canApprove? yes → "director approves 5000"
```
Real uses: HTTP middleware pipelines (Express/ASP.NET), event bubbling in the DOM, logging levels, exception handlers, servlet filters.

## Pitfalls
- **Unhandled request**: if no handler accepts and there's no fallback, the request silently vanishes — add a default/end handler. - Long chains can hurt performance and are harder to debug. - Order matters; a misordered chain can shadow the right handler.

## Exercises
1. (beg) add a `VP` tier (≤50k) between director and CEO. 2. (mid) print "escalating..." each time a handler passes it on. 3. (adv) build a *logging middleware* chain where every handler runs in sequence (no early stop).

## ✅ Takeaways — Chain of Responsibility = link handlers; each handles or forwards; sender knows only the head; add/reorder handlers without touching the sender; always provide a fallback.

➡ Next: [Mediator](./08_Mediator.md)
