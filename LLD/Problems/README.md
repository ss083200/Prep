# LLD Practice Problems — Apply Everything

> **Goal:** OOPS gave you the vocabulary, SOLID gave you the rules, Design Patterns gave you the reusable moves. **Now we design whole systems.** Each problem is a complete, *beginner-to-advanced* walkthrough: tiny glossary → **Level 1 (zero-knowledge plain English)** → **Level 2 (intermediate model)** → **Level 3 (advanced + runnable C++ with real output)** → how it satisfies SOLID → interview Q&A bank → pitfalls → exercises → references. This is exactly what an LLD interview asks for.

---

## How to Approach ANY LLD Problem (the 6-step recipe)

```mermaid
flowchart TD
    R[1. Clarify requirements<br/>functional + non-functional] --> E[2. Identify entities<br/>nouns become classes]
    E --> Rel[3. Map relationships<br/>IS-A vs HAS-A]
    Rel --> A[4. Define abstractions<br/>interfaces/contracts]
    A --> P[5. Apply patterns<br/>where they earn their keep]
    P --> C[6. Code the skeleton<br/>+ walk a scenario]
```
**Reading the diagram.** A simple top-to-bottom **pipeline** — each box is a step and the arrow means "do this before the next." The order is the lesson: requirements → entities → relationships → abstractions → patterns → code. Beginners tend to jump straight to the last box; this diagram exists to remind you that *coding is step 6, not step 1*. The numbered list below expands each box.

1. **Clarify** — never start coding. Ask: scope, scale, who uses it, what can change later.
2. **Entities** — pull the nouns out of the requirements; those are your classes.
3. **Relationships** — "a car *is a* vehicle" (inheritance); "a lot *has* spots" (composition).
4. **Abstractions** — what are the stable contracts? (e.g. `PaymentStrategy`, `ParkingSpot`).
5. **Patterns** — Strategy for pricing, Factory for creation, Singleton for a registry, etc. Only where they reduce pain.
6. **Code + dry run** — a clean skeleton, then trace one real scenario end-to-end.

🔑 **Golden rule:** *Design for the change the interviewer will ask for next.* ("What if we add electric-car spots / surge pricing / multiple floors?")

---

## 🗂️ Problems by Category

Every problem below is a full, standalone, beginner→advanced solution. Pick a category, or follow the recommended order at the bottom.

### 🅿️ Category 1 — Machines & State Machines
*Skill: modeling physical devices, finite-state machines, transitions living inside state objects.*

| # | Problem | Core patterns | Headline challenge |
|---|---------|---------------|--------------------|
| 1 | [Parking Lot](./01_Parking_Lot.md) | Strategy, Factory, Singleton | Spots/vehicles, pricing that varies |
| 2 | [Elevator System](./02_Elevator_System.md) | State, Strategy, Observer | Scheduling, direction state machine |
| 3 | [Vending Machine](./03_Vending_Machine.md) | State, Strategy | Pure state machine, change-making |
| 20 | [ATM](./20_ATM.md) | State, Chain of Responsibility | Transaction states, cash dispensing |

### 🎟️ Category 2 — Booking & Reservation
*Skill: inventory, concurrency, "never double-sell".*

| # | Problem | Core patterns | Headline challenge |
|---|---------|---------------|--------------------|
| 4 | [BookMyShow](./04_BookMyShow.md) | Strategy, State, Singleton | Seat-locking, no double-sell (race condition) |

### 🎬 Category 3 — Media & Streaming
*Skill: content modeling, playback control, recommendation, subscriptions.*

| # | Problem | Core patterns | Headline challenge |
|---|---------|---------------|--------------------|
| 7 | [YouTube](./07_YouTube.md) | Observer, Strategy, State, Composite | Upload→transcode pipeline, subscriptions feed, recommendation |
| 8 | [Spotify](./08_Spotify.md) | State, Strategy, Iterator, Observer | Player state machine, playback queue, shuffle/repeat |

### 🛒 Category 4 — E-commerce & Payments
*Skill: catalog, cart, orders, inventory, money.*

| # | Problem | Core patterns | Headline challenge |
|---|---------|---------------|--------------------|
| 9 | [E-commerce (Amazon)](./09_Ecommerce.md) | Strategy, State, Observer, Factory | Cart→order→payment, inventory, discounts |
| 5 | [Splitwise](./05_Splitwise.md) | Strategy | Balance ledger, splits, debt simplification |

### 💬 Category 5 — Social Media & Messaging
*Skill: graphs (follows), feeds/timelines (fan-out), real-time delivery.*

| # | Problem | Core patterns | Headline challenge |
|---|---------|---------------|--------------------|
| 10 | [Twitter / X](./10_Twitter.md) | Observer, Strategy, Decorator | Follow graph, timeline fan-out (push vs pull) |
| 11 | [WhatsApp / Chat](./11_WhatsApp_Chat.md) | Observer, State, Mediator | Delivery/read receipts, group chat routing |
| 12 | [Notification System](./12_Notification_System.md) | Strategy, Observer, Decorator, Chain | Multi-channel (SMS/email/push), templates, retries |

### 🚗 Category 6 — Transport & Food
*Skill: matching, dispatch, real-time state, pricing.*

| # | Problem | Core patterns | Headline challenge |
|---|---------|---------------|--------------------|
| 15 | [Uber / Ride-Hailing](./15_Uber_Ride_Hailing.md) | Strategy, State, Observer | Driver-rider matching, trip state, surge pricing |
| 16 | [Food Delivery (Swiggy/Zomato)](./16_Food_Delivery.md) | State, Strategy, Observer | Order lifecycle, restaurant/agent assignment |

### 🎮 Category 7 — Games
*Skill: board modeling, turn engine, rules as objects, win detection.*

| # | Problem | Core patterns | Headline challenge |
|---|---------|---------------|--------------------|
| 17 | [Tic-Tac-Toe](./17_Tic_Tac_Toe.md) | Strategy, State, Factory | Board, turn loop, win-check, generalizing N×N |
| 18 | [Chess](./18_Chess.md) | Strategy, Factory, Command | Piece movement rules, validation, undo |
| 19 | [Snake & Ladder](./19_Snake_And_Ladder.md) | Strategy, Factory, Observer | Dice, jumps, multi-player turn engine |

### ⚙️ Category 8 — Systems & Infrastructure
*Skill: data-structure-heavy design, throughput, distribution.*

| # | Problem | Core patterns | Headline challenge |
|---|---------|---------------|--------------------|
| 6 | [Rate Limiter](./06_Rate_Limiter.md) | Strategy | Throttling algorithms, distributed counters |
| 13 | [LRU Cache](./13_LRU_Cache.md) | Strategy (eviction) | O(1) get/put with hashmap + doubly linked list |
| 14 | [URL Shortener (TinyURL)](./14_URL_Shortener.md) | Strategy, Singleton | Encoding, collisions, scale, custom aliases |

---

## 🧭 Recommended learning order

```mermaid
flowchart LR
    A[Machines<br/>1·2·3·20] --> B[Booking<br/>4]
    B --> C[Payments/Commerce<br/>5·9]
    C --> D[Media<br/>7·8]
    D --> E[Social/Messaging<br/>10·11·12]
    E --> F[Transport/Food<br/>15·16]
    F --> G[Games<br/>17·18·19]
    G --> H[Systems<br/>6·13·14]
```
**Reading the diagram.** Difficulty roughly increases left→right. **Machines** teach you the core loop (entities → relationships → state machine) on small, tangible devices. **Booking** adds the first hard topic: concurrency. **Commerce/Media/Social** scale up the *domain* (many entities, feeds, pipelines). **Transport/Food** add real-time matching and lifecycles. **Games** drill rules-as-objects and turn engines. **Systems** are data-structure- and distribution-heavy. You can hop categories freely — this is just a gentle ramp.

---

## What "good" looks like in an interview
- You **talk before you type** (requirements first).
- Your classes have **single responsibilities** and you can name them.
- You use **interfaces** so new types slot in without edits (Open/Closed).
- You can **point at a pattern** and justify it ("pricing varies → Strategy").
- You can **extend live** when the interviewer changes the requirements.
- You know the **scale story**: where state lives, what becomes the bottleneck, how it goes distributed.

➡ Start with [Parking Lot](./01_Parking_Lot.md), or jump to any category above.
