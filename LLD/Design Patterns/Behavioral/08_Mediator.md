# Mediator — Put a Traffic Controller Between Objects That Talk Too Much

> **Goal:** When many objects all talk directly to each other, you get a tangled web — every object references every other, and one change ripples everywhere. Mediator inserts a central hub that everyone talks *through*, turning a messy many-to-many graph into a tidy star. Think an air-traffic control tower: planes don't coordinate with each other, they all talk to the tower. We start from objects wired directly together, then route everything through a mediator. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Colleague** = an object that needs to communicate with others (a chat `User`, a UI widget).
- **Mediator** = the central hub colleagues talk through instead of talking to each other.
- **Many-to-many** = every object linked to every other (N×N references) — the mess.
- **Star topology** = every object linked only to the hub (N references) — the fix.

---

# LEVEL 1 — Beginner: everyone wired to everyone

## 1.1 The problem

In a chat room, if each user sends directly to every other user, each one must hold references to all the others:

```cpp
struct User {
    std::vector<User*> everyoneElse;          // each user knows ALL others 😩
    void send(std::string msg){ for(auto u:everyoneElse) u->receive(msg); }
};
```

With 5 users that's up to 20 directional links. Add a user → update everyone's lists. Want to add "mute" or "logging"? Touch every user. The objects are tightly knotted together (N×N coupling).

🔑 **Remember:** *"Don't shout across the room; tell the host, the host relays."* One hub instead of a web.

---

# LEVEL 2 — Intermediate: route through a hub

```cpp
#include <iostream>
#include <vector>
#include <string>
struct User;                                              // forward decl
struct ChatRoom {                                         // MEDIATOR
    std::vector<User*> users;
    void registerUser(User* u){ users.push_back(u); }
    void send(const std::string& from, const std::string& msg, User* sender); // defined below
};
struct User {                                             // COLLEAGUE
    std::string name; ChatRoom& room;
    User(std::string n, ChatRoom& r):name(n),room(r){ room.registerUser(this); }
    void send(const std::string& msg){ room.send(name, msg, this); }  // talk to hub only
    void receive(const std::string& from, const std::string& msg){
        std::cout<<name<<" sees "<<from<<": "<<msg<<"\n";
    }
};
void ChatRoom::send(const std::string& from, const std::string& msg, User* sender){
    for(auto u:users) if(u!=sender) u->receive(from, msg);  // hub relays to others
}
int main(){
    ChatRoom room;
    User a("alice", room), b("bob", room), c("carol", room);
    a.send("hi all");
}
```
**Output:**
```
bob sees alice: hi all
carol sees alice: hi all
```
Each `User` knows only the `ChatRoom`, not the other users. Adding a user touches nothing existing. "Mute," "logging," "history" — all go in the *one* mediator.

---

# LEVEL 3 — Advanced: web vs star

```mermaid
flowchart TD
    subgraph Without[Without Mediator: web]
        A1((A)) --- B1((B))
        A1 --- C1((C))
        B1 --- C1
    end
    subgraph With[With Mediator: star]
        H{{Hub}}
        A2((A)) --- H
        B2((B)) --- H
        C2((C)) --- H
    end
```
**Reading the diagram.** Two boxed scenes, same three colleagues `A`/`B`/`C`. On the **left (\"web\")** every node has a line to every other node — with 3 objects that's 3 links, but with 5 it's 10 and with 10 it's 45 (the `N×N` blow-up). On the **right (\"star\")** every node connects only to the central `Hub`; the colleagues never touch each other directly, so 3 objects = 3 links and 10 objects = 10 links. The whole pattern is literally *redrawing the wiring from a mesh into a star* by inserting one hub in the middle.

Links drop from **N×N** to **N**. The mediator centralizes interaction logic (routing, rules, who-can-talk-to-whom). The trade-off: that hub can grow complex — it becomes the single place all coordination lives (don't let it become a god-object).

```
alice.send("hi all") → room.send(...) → loop users ≠ alice → bob.receive, carol.receive
```
Real uses: GUI dialog coordinators (enabling/disabling widgets based on others), chat servers, air-traffic control, the controller in MVC, event buses. **Mediator vs Observer:** Observer is *one→many* broadcast; Mediator is *many↔many* coordination through a hub (often two-way, with logic).

## Pitfalls
- The mediator can swell into a **god-object** holding too much logic — split it if it grows. - Centralizing everything can create a single point of failure/bottleneck. - Don't use it for simple cases where two objects talking directly is fine.

## Exercises
1. (beg) add a `dave` and confirm he receives messages with no other changes. 2. (mid) add private messaging: `send(to, msg)` routed by the room. 3. (adv) add a mute list in the mediator so muted users don't receive a sender's messages.

## ✅ Takeaways — Mediator = central hub colleagues communicate through; turns N×N web into an N-link star; centralizes interaction rules; watch for the hub becoming a god-object.

➡ Back to: [Behavioral Patterns](./README.md)
