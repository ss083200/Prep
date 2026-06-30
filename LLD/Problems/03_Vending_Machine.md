# Vending Machine — A State Machine You Can Touch

> **Goal:** Design a vending machine. Interviewers love it because the machine is a crisp **state machine** — *Idle → has money → dispensing* — where the same button (`insertCoin`, `selectProduct`) does different things depending on the current state. We clarify → model the states → choose patterns → code a runnable skeleton → dry run → curveballs. This is the deepest, cleanest use of the **State** pattern, with a dash of **Strategy** for change-making. Diagrams and full C++.

---

## 📖 Tiny Glossary (30 seconds)

- **State** = the machine's current mode (Idle, HasMoney, Dispensing). Behaviour depends on it.
- **Product / Slot** = an item with a price and a stock count.
- **Balance** = money inserted so far for the current transaction.
- **Change** = money returned when the inserted amount exceeds the price.

---

# LEVEL 1 — Beginner: clarify before you code

## 1.1 Requirements (say these out loud)

**Functional:**
- User inserts coins, selects a product. If enough money and in stock → dispense + return change.
- If not enough money → wait for more or allow cancel (refund).
- Track inventory per slot; reject sold-out items.

**Non-functional:** adding a new state (e.g. "maintenance") shouldn't force edits everywhere; change-making rule may vary (greedy vs exact).

**The change they'll ask next:** "What if the user cancels?" (refund from any money-holding state). "What if it's out of change?" (a change Strategy that can fail). "Add a maintenance mode."

🔑 **Remember:** *Same buttons, different behaviour per mode → that's the State pattern shouting your name.*

---

# LEVEL 2 — Intermediate: the states and transitions

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> HasMoney : insertCoin
    HasMoney --> HasMoney : insertCoin (more)
    HasMoney --> Dispensing : selectProduct (enough $ & in stock)
    HasMoney --> Idle : cancel (refund)
    Dispensing --> Idle : dispense done (+ change)
```
**Reading the diagram.** Rounded nodes are the machine's three modes; `[*]` is the start; each arrow is "on *event* (guard), move to this mode." Note the **guarded** transition `HasMoney --> Dispensing : selectProduct (enough $ & in stock)` — the same `selectProduct` event does *nothing* if the guard fails, which is why the logic can't be a naive linear flow. The `HasMoney --> HasMoney` self-loop captures "keep inserting coins," and `HasMoney --> Idle : cancel (refund)` is the escape hatch. This diagram is the *contract*; the class diagram below is how we implement it with one object per mode.

Why State (not a big `if`)? Because each action (`insertCoin`, `selectProduct`, `cancel`) behaves differently per mode. A giant `if(state==...)` in every method is the anti-pattern we're avoiding (see [State](../Design%20Patterns/Behavioral/05_State.md)).

## 2.1 Patterns and *why*
| Pattern | Where | Why |
|---------|-------|-----|
| **State** | Idle/HasMoney/Dispensing | per-mode behaviour + transitions live in state classes |
| **Strategy** | change-making | greedy vs exact-coins rule swappable, can fail gracefully |

```mermaid
classDiagram
    class Machine { +insertCoin(n); +select(code); +state }
    class State { +insertCoin(m,n)*; +select(m,code)* }
    class Idle
    class HasMoney
    class Dispensing
    Machine o--> State : current
    State <|-- Idle
    State <|-- HasMoney
    State <|-- Dispensing
```
**Reading the diagram.** This is the **State pattern** drawn structurally. `Machine o--> State` means the machine *holds one* current `State` object (the diamond = composition), and the three `<|--` arrows say `Idle`, `HasMoney`, `Dispensing` each *are* a `State`. The machine's methods (`insertCoin`, `select`) don't contain a big `switch` on the current mode \u2014 they simply forward to whatever `State` object currently fills the slot, and that state decides what happens *and* which state comes next. So \"insert a coin while Idle\" and \"insert a coin while Dispensing\" run totally different code because a *different object* is in the slot. (See the companion `stateDiagram-v2` above for the runtime transitions between these same three states.)

---

# LEVEL 3 — Advanced: the runnable skeleton

```cpp
#include <iostream>
#include <string>
#include <unordered_map>
#include <memory>

struct Product { std::string name; int price; int stock; };

class Machine;                                            // forward decl
struct State {                                            // STATE interface
    virtual void insertCoin(Machine& m, int amount)=0;
    virtual void select(Machine& m, const std::string& code)=0;
    virtual void cancel(Machine& m)=0;
    virtual const char* name() const=0;
    virtual ~State()=default;
};

class Machine {                                          // CONTEXT
    std::shared_ptr<State> state;
    int balance=0;
    std::unordered_map<std::string,Product> inv;
public:
    Machine();                                           // sets Idle (defined below)
    void setState(std::shared_ptr<State> s){ state=s; std::cout<<"  [state→"<<s->name()<<"]\n"; }
    void addProduct(const std::string& code, Product p){ inv[code]=p; }
    Product* get(const std::string& code){ auto it=inv.find(code); return it==inv.end()?nullptr:&it->second; }
    int  balanceOf() const { return balance; }
    void addBalance(int n){ balance+=n; }
    void resetBalance(){ balance=0; }

    // delegate to current state
    void insertCoin(int n){ std::cout<<"insert "<<n<<"\n"; state->insertCoin(*this,n); }
    void select(const std::string& code){ std::cout<<"select "<<code<<"\n"; state->select(*this,code); }
    void cancel(){ std::cout<<"cancel\n"; state->cancel(*this); }
};

// ---- concrete states ----
struct Idle : State {
    const char* name() const override { return "Idle"; }
    void insertCoin(Machine& m, int amount) override;     // → HasMoney
    void select(Machine&, const std::string&) override { std::cout<<"  insert money first\n"; }
    void cancel(Machine&) override { std::cout<<"  nothing to cancel\n"; }
};
struct HasMoney : State {
    const char* name() const override { return "HasMoney"; }
    void insertCoin(Machine& m, int amount) override { m.addBalance(amount); std::cout<<"  balance="<<m.balanceOf()<<"\n"; }
    void select(Machine& m, const std::string& code) override;   // → Dispensing or stay
    void cancel(Machine& m) override;                            // refund → Idle
};
struct Dispensing : State {                                      // transient
    const char* name() const override { return "Dispensing"; }
    void insertCoin(Machine&, int) override { std::cout<<"  wait, dispensing\n"; }
    void select(Machine&, const std::string&) override { std::cout<<"  wait, dispensing\n"; }
    void cancel(Machine&) override { std::cout<<"  too late to cancel\n"; }
};

// shared singletons-ish state instances
static auto IDLE       = std::make_shared<Idle>();
static auto HASMONEY   = std::make_shared<HasMoney>();
static auto DISPENSING = std::make_shared<Dispensing>();

Machine::Machine(){ state=IDLE; }

void Idle::insertCoin(Machine& m, int amount){
    m.addBalance(amount); std::cout<<"  balance="<<m.balanceOf()<<"\n";
    m.setState(HASMONEY);
}
void HasMoney::select(Machine& m, const std::string& code){
    Product* p = m.get(code);
    if(!p || p->stock<=0){ std::cout<<"  sold out / invalid\n"; return; }
    if(m.balanceOf() < p->price){ std::cout<<"  need "<<(p->price-m.balanceOf())<<" more\n"; return; }
    m.setState(DISPENSING);
    int change = m.balanceOf() - p->price;
    p->stock--;
    std::cout<<"  ** dispense "<<p->name<<", change="<<change<<" **\n";
    m.resetBalance();
    m.setState(IDLE);
}
void HasMoney::cancel(Machine& m){
    std::cout<<"  refund "<<m.balanceOf()<<"\n";
    m.resetBalance();
    m.setState(IDLE);
}

int main(){
    Machine m;
    m.addProduct("A1", {"Coke", 25, 1});

    m.select("A1");        // Idle: needs money first
    m.insertCoin(10);      // Idle → HasMoney, balance 10
    m.select("A1");        // not enough, need 15 more
    m.insertCoin(20);      // balance 30
    m.select("A1");        // dispense Coke, change 5 → Idle
    m.select("A1");        // Idle again, and stock now 0 → but Idle says insert money first
}
```
**Output:**
```
select A1
  insert money first
insert 10
  balance=10
  [state→HasMoney]
select A1
  need 15 more
insert 20
  balance=30
select A1
  [state→Dispensing]
  ** dispense Coke, change=5 **
  [state→Idle]
select A1
  insert money first
```

---

## Dry run (trace it)
```
state=Idle: select A1 → "insert money first" (no money)
insertCoin 10 @Idle → balance 10 → setState HasMoney
select A1 @HasMoney → price 25 > 10 → "need 15 more"
insertCoin 20 @HasMoney → balance 30
select A1 @HasMoney → 30≥25, stock 1>0 → Dispensing → dispense, change=5, stock→0, resetBalance → Idle
select A1 @Idle → "insert money first" (back to needing money)
```
Add a `MaintenanceState` or change the dispense action: you write a new state class and wire transitions — **no edits to existing states** beyond the transition that enters it.

## How this satisfies SOLID
- **S** — each state owns its own behaviour; `Machine` only holds context (balance, inventory, current state).
- **O** — add a `Maintenance` state → no edit to other states (Open/Closed via State).
- **L** — every `State` subtype is substitutable wherever `State` is used.
- **I** — `State` exposes just the actions a state must handle.
- **D** — `Machine` depends on the `State` abstraction, not concrete states.

## Pitfalls & interview curveballs
- **Out of change**: make change-making a `ChangeStrategy` that can *fail* → if it can't make exact change, refund and don't dispense. - **Concurrency**: one machine, one user at a time is fine; multi-threaded would need locking. - **Transient Dispensing state**: keep it short or model a real delay/timer in production. - **Don't let `Machine` grow logic** — push behaviour into states (otherwise you've rebuilt the if-soup).

## Exercises
1. (beg) add a `Sprite` product and buy it. 2. (mid) add `cancel()` mid-transaction and confirm refund + return to Idle. 3. (adv) add a `ChangeStrategy` (greedy coin selection) that refuses the sale if exact change is impossible; add a `MaintenanceState`.

## ✅ Takeaways — Vending Machine = the canonical **State** pattern: Idle/HasMoney/Dispensing each handle the same actions differently and own their transitions; **Strategy** handles change-making; new states/rules are additions, keeping `Machine` thin.

➡ Back to: [LLD Problems](./README.md)
