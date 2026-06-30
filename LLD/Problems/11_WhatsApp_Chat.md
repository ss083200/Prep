# 💬 Design WhatsApp / a Chat System

> **Goal:** model users who exchange messages in **one-to-one** and **group** chats, where messages move through a delivery lifecycle (**sent → delivered → read**) and nobody talks to anyone *directly* — everything goes through a room.

The defining insight of a chat system is **decoupling**: in a 50-person group, user A should *not* hold pointers to the other 49. Instead everyone talks to a **room** that routes messages. That room is the textbook **Mediator** pattern, and the little ticks (✓, ✓✓, blue ✓✓) are a **State** machine on each message.

---

## 📖 Tiny Glossary (read first, 60 seconds)

| Term | Plain meaning |
|------|---------------|
| **Message** | Text from a sender, with an id and a delivery status. |
| **Chat / Room** | A container of participants that *routes* messages between them. |
| **Mediator** | The room object — the only thing that knows all members, so members don't know each other. |
| **Broadcast** | Send one message to every member except the sender. |
| **Delivery status** | `SENT` → `DELIVERED` → `READ` (the one / two / blue ticks). |
| **Presence** | Whether a user is online (drives "last seen" and delivery). |

One sentence: **users talk to the room, the room talks to users — never user-to-user.** That's what keeps an N-person group from becoming N² spaghetti.

---

# LEVEL 1 — Beginner: why a Mediator?

Imagine a 4-person group where everyone holds a direct reference to everyone else:

```mermaid
flowchart LR
    A((alice)) --- B((bob))
    A --- C((carol))
    A --- D((dan))
    B --- C
    B --- D
    C --- D
```

**Reading the diagram.** Every person is wired to every other person — 6 links for 4 people, and it grows as N²/2. Add a member and you must update everyone. This is the mess Mediator exists to kill.

Now route everything through a central room:

```mermaid
flowchart TD
    A((alice)) --> R[Group Room]
    B((bob)) --> R
    C((carol)) --> R
    D((dan)) --> R
    R --> A
    R --> B
    R --> C
    R --> D
```

**Reading the diagram.** Now there are only N links (one per member, in/out). `alice.send()` hands the message *to the room*; the room broadcasts to the others. Adding a member is one new link, not N. The room is the **Mediator**: it centralises the "who talks to whom" knowledge so participants stay dumb and decoupled.

---

# LEVEL 2 — Intermediate: relationships, message state machine

## Class relationships

```mermaid
classDiagram
    class ChatMediator { <<interface>> +send(msg, sender); +join(user) }
    class GroupChat { +send(msg, sender); +join(user) }
    class User { +send(text); +receive(msg); +read(msg) }
    class Message { +int id; +string from; +string text; +string status }

    ChatMediator <|.. GroupChat
    User --> ChatMediator : talks to
    GroupChat o--> User : knows members
    User ..> Message : creates/receives
```

**Reading the diagram.** Legend: `<|..` implements, `-->` association, `o-->` owns, `..>` transient.

- `User --> ChatMediator`: each user holds a reference to its room and **only** talks to that. Users do **not** reference each other.
- `GroupChat o--> User`: the room **knows its members** (the centralised knowledge). This is the asymmetry that makes Mediator work — the room knows everyone, members know only the room.
- `User ..> Message`: users create messages when sending and operate on them when receiving.

## Message delivery state machine

```mermaid
stateDiagram-v2
    [*] --> SENT : user hits send
    SENT --> DELIVERED : reached recipient's device
    DELIVERED --> READ : recipient opened chat
    READ --> [*]
```

**Reading the diagram.** Each message carries a status that only moves *forward*: `SENT` (one tick) → `DELIVERED` (two ticks) → `READ` (blue ticks). There's no arrow back from `READ` to `DELIVERED` — once read, always read. In a *group*, status is tracked **per recipient** (delivered to bob, read by carol), and the UI shows the *minimum* across members. Modelling status as an explicit field (or, at scale, a State object) beats scattering booleans like `isDelivered`, `isRead`.

| Requirement | Pattern | Why |
|-------------|---------|-----|
| "Members shouldn't reference each other" | **Mediator** | Room centralises routing; N links not N². |
| "Ticks: sent → delivered → read" | **State** | Forward-only lifecycle in one place. |
| "Notify on new message / presence change" | **Observer** | Push events to subscribed clients. |
| "Encrypt / compress before send" | **Decorator / Strategy** | Wrap the transport pluggably. |

---

# LEVEL 3 — Advanced: a runnable implementation

The program builds a group, sends two messages (each broadcast to all *other* members by the mediator), then walks a single message through its `SENT → DELIVERED → READ` lifecycle.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <unordered_map>

// ---------- Message with delivery status ----------
struct Message {
    int id;
    std::string from;
    std::string text;
    std::string status = "SENT";   // SENT -> DELIVERED -> READ
};

class User;

// ---------- Mediator interface ----------
struct ChatMediator {
    virtual void send(Message& m, User& sender) = 0;
    virtual void join(User& u) = 0;
    virtual ~ChatMediator() = default;
};

// ---------- Participant ----------
class User {
    std::string name_;
    ChatMediator& room;          // the ONLY thing a user talks to
    static int seq;
public:
    User(std::string n, ChatMediator& r): name_(std::move(n)), room(r) { room.join(*this); }
    const std::string& name() const { return name_; }

    void send(const std::string& text) {
        Message m{++seq, name_, text};
        std::cout << name_ << " sends: \"" << text << "\" (#" << m.id << ")\n";
        room.send(m, *this);     // hand to mediator; never talk to peers directly
    }

    void receive(Message& m) {
        std::cout << "   " << name_ << " received #" << m.id
                  << " from " << m.from << ": \"" << m.text << "\"\n";
        m.status = "DELIVERED";
    }

    void read(Message& m) {
        m.status = "READ";
        std::cout << "   " << name_ << " read #" << m.id
                  << " -> status=" << m.status << "\n";
    }
};
int User::seq = 0;

// ---------- Concrete mediator: a group chat ----------
class GroupChat : public ChatMediator {
    std::string title;
    std::vector<User*> members;          // the room knows everyone
public:
    explicit GroupChat(std::string t): title(std::move(t)) {}
    void join(User& u) override { members.push_back(&u); }
    void send(Message& m, User& sender) override {
        for (auto* u : members)
            if (u != &sender) u->receive(m);     // broadcast to all except sender
        std::cout << "   [" << title << "] delivered #" << m.id
                  << " status=" << m.status << "\n";
    }
};

int main() {
    GroupChat group("Project Avengers");
    User alice("alice", group);
    User bob("bob", group);
    User carol("carol", group);

    alice.send("standup at 10?");
    bob.send("works for me");

    // Show the status lifecycle on a single message object:
    Message dm{99, "alice", "ping"};
    std::cout << "\nDM lifecycle:\n";
    std::cout << "   status=" << dm.status << "\n";
    bob.receive(dm);
    std::cout << "   status=" << dm.status << "\n";
    bob.read(dm);
}
```

**Output:**

```
alice sends: "standup at 10?" (#1)
   bob received #1 from alice: "standup at 10?"
   carol received #1 from alice: "standup at 10?"
   [Project Avengers] delivered #1 status=DELIVERED
bob sends: "works for me" (#2)
   alice received #2 from bob: "works for me"
   carol received #2 from bob: "works for me"
   [Project Avengers] delivered #2 status=DELIVERED

DM lifecycle:
   status=SENT
   bob received #99 from alice: "ping"
   status=DELIVERED
   bob read #99 -> status=READ
```

### Dry run — follow the routing

1. `GroupChat` created; alice, bob, carol each `join` in their constructor → room's `members = [alice, bob, carol]`.
2. `alice.send("standup at 10?")` builds message #1, hands it to `room.send(m, alice)`.
3. The mediator loops members and calls `receive` on **everyone except alice** → bob and carol receive #1; status flips to DELIVERED.
4. `bob.send("works for me")` → mediator delivers to alice and carol.
5. **Notice:** alice never called bob, and bob never called carol. All routing went through the room. Add a 4th member and *nothing in `User` changes* — that's Mediator paying off.
6. DM lifecycle: a fresh message starts `SENT`; `bob.receive` → `DELIVERED`; `bob.read` → `READ`. Forward-only, exactly the tick progression.

### Scaling notes (real WhatsApp)

- **Per-recipient status.** In a group, "delivered/read" is tracked *per member*; the UI shows the weakest tick across the group. Model status as a `map<userId, status>` on the message.
- **Offline delivery.** If bob is offline, the server **queues** the message and delivers on reconnect. The mediator becomes a server with a per-user inbox.
- **End-to-end encryption.** Wrap the payload with an encryption **Decorator** before it touches the transport; the mediator only sees ciphertext.
- **Ordering.** Messages need a per-chat sequence number so clients render them in order even when the network reorders packets.
- **Fan-out at scale.** A 200k-member broadcast group uses the same fan-out-on-read trick as Twitter celebrities.

---

# How this satisfies SOLID

- **S — Single Responsibility.** `User` sends/receives, `GroupChat` routes, `Message` holds data + status. None overlaps.
- **O — Open/Closed.** Add a `BroadcastChannel` mediator or an `EncryptedMessage` decorator without editing `User`.
- **L — Liskov.** Any `ChatMediator` works wherever a room is expected; a `User` swapped for a `BotUser` still satisfies the participant contract.
- **I — Interface Segregation.** `ChatMediator` has just `send` and `join` — small and focused.
- **D — Dependency Inversion.** `User` depends on the `ChatMediator` abstraction, not on `GroupChat`.

---

# Interview Q&A bank

**Q1. Which pattern stops the N² mess in a group chat?**
Mediator. Members talk only to the room; the room knows everyone and routes. N links instead of N².

**Q2. How do you model the ticks (sent/delivered/read)?**
A forward-only State machine per message. In groups, track status per recipient and display the minimum.

**Q3. A user is offline — where does the message go?**
The mediator (server) queues it in the user's inbox and delivers on reconnect; status stays SENT until then.

**Q4. How does end-to-end encryption fit without rewriting routing?**
Decorator: wrap the message payload with an encrypting layer before send. The mediator routes opaque ciphertext.

**Q5. How do you guarantee message order?**
Per-chat monotonic sequence numbers; the client sorts by sequence, not arrival time.

**Q6. Why does `User` hold a `ChatMediator&` and not a list of peers?**
So adding/removing members never touches `User`. All "who's in the room" knowledge lives in the mediator (Dependency Inversion + Open/Closed).

**Q7. How would you add typing indicators / presence?**
Observer: clients subscribe to presence events; the server pushes "typing"/"online" without coupling it to message routing.

---

# Pitfalls & curveballs

- **Users referencing users.** The whole point is to avoid this. If `User` has a `vector<User*> peers`, you've rebuilt the N² mess.
- **Single global status for a group message.** Status is per-recipient; collapsing it loses "read by 3 of 5".
- **Delivering to the sender.** Broadcast must skip the sender (`if (u != &sender)`), or you echo messages back.
- **Doing encryption inside `User`.** Keep transport concerns (encrypt/compress) in a decorator, not the participant.
- **Assuming everyone is online.** Design for offline queueing from the start.

---

# Exercises

**Beginner**
1. Add `leave(User&)` to remove a member from the group.
2. Add a one-to-one `DirectChat` mediator (exactly two members).

**Intermediate**
3. Track delivery status **per recipient** with a `map<string,string>` on `Message`; print "read by 2/3".
4. Add an `EncryptedMessage` Decorator that transforms text before broadcast and back on receive.

**Advanced**
5. Add offline queueing: an offline user's messages buffer in the mediator and flush when they `reconnect()`.
6. Add presence + typing indicators via Observer without changing the message-routing code.

---

# 📚 References / further reading
- *Design Patterns* (GoF) — Mediator, State, Observer, Decorator.
- *Head First Design Patterns* — the chat-room Mediator walkthrough.
- Signal Protocol docs — how real end-to-end encryption layers onto messaging.

---

# ✅ Takeaways
- **Mediator** turns an N² peer mesh into N spokes through a room — members never reference each other.
- **State** models the ticks: `SENT → DELIVERED → READ`, forward-only, per-recipient in groups.
- The room (mediator) is where routing, offline queueing, and ordering live.
- Keep cross-cutting concerns (encryption, compression) in **Decorators**, not in `User`.

➡ Next: [Notification System](./12_Notification_System.md)
