# Command — Turn an Action Into an Object You Can Store, Queue, and Undo

> **Goal:** Normally you *call* a function and it's gone. But what if you want to **save** an action for later, **queue** a bunch of them, **redo** them, or **undo** them? Command wraps "do this thing" into an object — so an action becomes data you can hold in a variable, push on a stack, and reverse. We start from buttons hard-wired to logic, then turn each action into a tidy command with undo. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Command** = an object that wraps a single action behind `execute()` (and often `undo()`).
- **Receiver** = the object that actually does the work (e.g. a `Light`, a `Document`).
- **Invoker** = the thing that triggers commands but doesn't know what they do (e.g. a `Button`, a remote).
- **Client** = wires a command to its receiver and hands it to the invoker.

---

# LEVEL 1 — Beginner: buttons glued to logic

## 1.1 The problem

A remote has buttons. The naive way bakes the action into the button:

```cpp
struct Button {
    void press(){ light.on(); }     // this button can ONLY turn a light on 😩
};
```

Want the same button to sometimes open a door, sometimes start music? You'd rewrite it. Want **undo**? There's nothing to reverse — the action already happened and left no record. Want a **macro** ("do these 5 things")? No way to collect actions.

🔑 **Remember:** *"Make the verb a noun."* Instead of *doing* "turn on," create a *thing* called `TurnOnCommand` you can pass around, store, and undo.

---

# LEVEL 2 — Intermediate: actions as objects, with undo

```cpp
#include <iostream>
#include <vector>
#include <memory>
struct Light { bool on=false;                                  // RECEIVER
    void turnOn(){ on=true;  std::cout<<"light on\n"; }
    void turnOff(){ on=false; std::cout<<"light off\n"; }
};
struct Command {                                               // COMMAND interface
    virtual void execute()=0;
    virtual void undo()=0;
    virtual ~Command()=default;
};
struct OnCmd : Command {
    Light& l; OnCmd(Light& x):l(x){}
    void execute() override { l.turnOn(); }
    void undo()    override { l.turnOff(); }                   // reverse of execute
};
struct Remote {                                                // INVOKER + history
    std::vector<std::unique_ptr<Command>> history;
    void run(std::unique_ptr<Command> c){ c->execute(); history.push_back(std::move(c)); }
    void undoLast(){ if(!history.empty()){ history.back()->undo(); history.pop_back(); } }
};
int main(){
    Light light; Remote r;
    r.run(std::make_unique<OnCmd>(light));   // do
    r.undoLast();                            // undo
}
```
**Output:**
```
light on
light off
```
The remote doesn't know what `OnCmd` does — it just calls `execute()` and remembers it so `undoLast()` can reverse it. Swap in a `DoorOpenCmd` and the same remote works.

---

# LEVEL 3 — Advanced: why this unlocks superpowers

```mermaid
classDiagram
    class Remote { +run(c); +undoLast() }
    class Command { +execute(); +undo() }
    class OnCmd
    class Light { +turnOn(); +turnOff() }
    Remote o--> Command : history
    Command <|-- OnCmd
    OnCmd --> Light : receiver
```
**Reading the diagram.** Follow the three roles. `Remote` (the **invoker**) `o-->` *holds* a history of `Command`s — it only knows the `Command` interface, not what any command does. `OnCmd` `<|--` *is a* `Command` (it implements `execute()`/`undo()`). And `OnCmd --> Light` shows the command points at its **receiver**, the object that actually does the work. So a request flows left-to-right: `Remote` → `Command` (interface) → `OnCmd` → `Light`. Because `Remote` depends only on the interface box, it can store, queue, and undo *any* command without knowing the `Light` exists.

Because an action is now an *object*, you get for free:
- **Undo/redo** — keep a history stack, call `undo()`.
- **Queues** — push commands to run later / on another thread.
- **Macros** — a command that holds a list of commands.
- **Logging/replay** — serialize commands, replay them after a crash.

```
run(OnCmd) → execute() → "light on", push to history
undoLast() → history.back().undo() → "light off", pop
```
Real uses: text editor undo, transaction logs, job queues, GUI menu/toolbar/shortcut all firing the *same* command object, the `Runnable`/`Task` abstraction.

## Pitfalls
- `undo()` must perfectly reverse `execute()` — store any state needed to restore (Memento pattern pairs well here). - A redo stack needs separate bookkeeping. - Too many tiny command classes can be heavy; lambdas / `std::function` can stand in for simple cases.

## Exercises
1. (beg) add an `OffCmd` and undo it. 2. (mid) add **redo** with a second stack. 3. (adv) build a `MacroCommand` that executes and undoes a list of commands in order.

## ✅ Takeaways — Command = wrap an action (+ its undo) as an object; the invoker triggers without knowing details; enables undo/redo, queues, macros, logging.

➡ Next: [Iterator](./04_Iterator.md)
