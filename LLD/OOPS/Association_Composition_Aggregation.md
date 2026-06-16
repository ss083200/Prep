# Association, Composition & Aggregation — HAS-A Relationships

> **Goal:** Understand the different ways objects can RELATE to each other beyond inheritance. Master composition, aggregation, and association — know when to use each, their ownership/lifetime semantics, and why "composition over inheritance" is a core design principle.

---

## 0. What Is This & Why Should You Care?

**What are these relationships?**

These describe how objects USE or CONTAIN other objects — the HAS-A relationships (as opposed to inheritance's IS-A). When a Car has an Engine, a University has Students, or a Person uses a Phone — these are all different flavors of object relationships with different ownership and lifetime rules.

- **Association:** "X uses Y" — loose connection, no ownership (Teacher teaches Students)
- **Aggregation:** "X has Y, but Y can exist without X" — shared ownership (Department has Professors, but professors exist independently)
- **Composition:** "X owns Y, and Y dies with X" — strong ownership (House has Rooms, rooms don't exist without the house)

**Why does this matter?**

1. **Most relationships in software are HAS-A, not IS-A.** If you only know inheritance, you'll force everything into awkward hierarchies. Composition is used FAR more often in good designs.

2. **"Composition over Inheritance"** is one of the most important design principles. It gives you more flexibility, less coupling, and avoids the fragile base class problem.

3. **Memory management depends on relationship type.** Composition = owner destroys owned. Aggregation = don't destroy shared objects. Getting this wrong = memory leaks or use-after-free.

4. **LLD interviews test this directly.** "What's the relationship between Library and Book? Hotel and Room? Order and OrderItem?" — you need to identify: ownership? lifetime? multiplicity?

**When will you use this?**

- **Composition:** Car has-a Engine (engine doesn't exist alone), Order has-a OrderItem
- **Aggregation:** Team has-a Player (player exists independently of team)
- **Association:** Doctor treats Patient (neither owns the other)
- **Every LLD design** uses these relationships to model the real world

---

## 1. The Three Relationships — Comparison

```
┌──────────────────────────────────────────────────────────────────────┐
│ RELATIONSHIP   │ STRENGTH │ OWNERSHIP │ LIFETIME    │ UML ARROW     │
├──────────────────────────────────────────────────────────────────────┤
│ Association    │ Weakest  │ None      │ Independent │ ───────────>  │
│ Aggregation    │ Medium   │ Weak/Shared│ Independent│ ◇──────────>  │
│ Composition    │ Strongest│ Exclusive │ Dependent   │ ◆──────────>  │
└──────────────────────────────────────────────────────────────────────┘

Key question: "If X is destroyed, does Y also die?"
  YES → Composition (X ◆──> Y)
  NO  → Aggregation (X ◇──> Y) or Association (X ──> Y)
```

---

## 2. Association — "Uses"

Objects interact with each other but don't own each other. Either can exist independently.

```cpp
// Teacher and Student KNOW each other but neither OWNS the other
class Student; // forward declaration

class Teacher {
    string name;
    vector<Student*> students;  // knows about students (NOT owns)
public:
    Teacher(string n) : name(n) {}
    void addStudent(Student* s) { students.push_back(s); }
    // ~Teacher() does NOT delete students — they're not owned!
};

class Student {
    string name;
    vector<Teacher*> teachers;  // knows about teachers (NOT owns)
public:
    Student(string n) : name(n) {}
    void addTeacher(Teacher* t) { teachers.push_back(t); }
};

// Both exist independently
Student s("Alice");
Teacher t("Prof. Smith");
t.addStudent(&s);
s.addTeacher(&t);
// Deleting teacher doesn't affect student and vice versa
```

**Real-world examples:** Doctor-Patient, Passenger-Taxi, User-Product (browsing)

---

## 3. Aggregation — "Has, but doesn't own exclusively"

The container HAS the parts, but parts can outlive the container. Parts may be shared.

```cpp
// A Team HAS Players, but players exist independently of the team
class Player {
    string name;
    int jerseyNumber;
public:
    Player(string n, int j) : name(n), jerseyNumber(j) {}
    string getName() const { return name; }
};

class Team {
    string teamName;
    vector<Player*> players;  // aggregation: has players, doesn't own them
public:
    Team(string name) : teamName(name) {}
    
    void addPlayer(Player* p) { players.push_back(p); }
    void removePlayer(Player* p) {
        players.erase(remove(players.begin(), players.end(), p), players.end());
    }
    
    // Destructor does NOT delete players — they exist independently!
    ~Team() { /* just clear the vector, don't delete */ }
};

// Players exist independently of teams
Player p1("Messi", 10);
Player p2("Ronaldo", 7);

Team t1("Team A");
t1.addPlayer(&p1);
t1.addPlayer(&p2);
// Team disbanded → players still exist and can join another team
```

**Real-world examples:** Department-Employee, Playlist-Song, Library-Book

---

## 4. Composition — "Owns exclusively, controls lifetime"

The container CREATES, OWNS, and DESTROYS the parts. Parts cannot exist without the container.

```cpp
// A House HAS Rooms — rooms don't exist without the house
class Room {
    string type;  // "bedroom", "kitchen", etc.
    double area;
public:
    Room(string type, double area) : type(type), area(area) {}
    string getType() const { return type; }
};

class House {
    string address;
    vector<Room*> rooms;  // composition: house OWNS rooms
public:
    House(string addr) : address(addr) {
        // House CREATES its own rooms
        rooms.push_back(new Room("living room", 25.0));
        rooms.push_back(new Room("bedroom", 15.0));
        rooms.push_back(new Room("kitchen", 12.0));
    }
    
    void addRoom(string type, double area) {
        rooms.push_back(new Room(type, area));
    }
    
    // Destructor DESTROYS all rooms — they can't exist without the house
    ~House() {
        for (Room* r : rooms) delete r;
    }
    
    // Prevent copying (or implement deep copy)
    House(const House&) = delete;
    House& operator=(const House&) = delete;
};

// When house is destroyed, all its rooms are destroyed too
```

**Modern C++ composition (preferred — use unique_ptr):**

```cpp
class House {
    string address;
    vector<unique_ptr<Room>> rooms;  // unique_ptr = exclusive ownership!
public:
    House(string addr) : address(addr) {
        rooms.push_back(make_unique<Room>("living room", 25.0));
        rooms.push_back(make_unique<Room>("bedroom", 15.0));
    }
    // No explicit destructor needed — unique_ptr handles cleanup!
};
```

**Real-world examples:** Car-Engine, Human-Heart, Order-OrderItem, File-FileContent

---

## 5. Composition Over Inheritance — The Golden Rule

```
┌───────────────────────────────────────────────────────────────────┐
│ "PREFER COMPOSITION OVER INHERITANCE"                              │
│                                                                    │
│ INHERITANCE problems:                                             │
│   • Tight coupling: change base → ALL derived classes affected   │
│   • Fragile: base class changes can break subclasses silently    │
│   • Rigid: can't change parent at runtime                        │
│   • Explosion: deep hierarchies become unmanageable              │
│                                                                    │
│ COMPOSITION benefits:                                             │
│   • Loose coupling: components are independent                   │
│   • Flexible: swap components at runtime                         │
│   • Simple: flat structure, easy to understand                   │
│   • Reusable: same component used by different classes           │
└───────────────────────────────────────────────────────────────────┘
```

**Example: Inheritance approach (rigid, problematic):**

```cpp
// BAD: What if we need a FlyingSwimmingDuck? RobotDuck? Explosive class hierarchy!
class Duck : public Bird {
    void fly() { /* flap wings */ }
    void swim() { /* paddle */ }
};
class RubberDuck : public Duck {
    void fly() { /* can't fly! */ }  // forced to override with empty/throwing impl
};
```

**Example: Composition approach (flexible, extensible):**

```cpp
// GOOD: Behaviors are pluggable components
class FlyBehavior { public: virtual void fly() = 0; virtual ~FlyBehavior(){} };
class SwimBehavior { public: virtual void swim() = 0; virtual ~SwimBehavior(){} };

class FlapWings : public FlyBehavior { void fly() override { cout << "Flapping!\n"; } };
class NoFly : public FlyBehavior { void fly() override { cout << "Can't fly\n"; } };
class Paddle : public SwimBehavior { void swim() override { cout << "Paddling\n"; } };

class Duck {
    unique_ptr<FlyBehavior> flyBehavior;      // HAS-A fly behavior
    unique_ptr<SwimBehavior> swimBehavior;    // HAS-A swim behavior
public:
    Duck(unique_ptr<FlyBehavior> fb, unique_ptr<SwimBehavior> sb)
        : flyBehavior(move(fb)), swimBehavior(move(sb)) {}
    
    void performFly() { flyBehavior->fly(); }
    void performSwim() { swimBehavior->swim(); }
    
    // Can CHANGE behavior at runtime!
    void setFlyBehavior(unique_ptr<FlyBehavior> fb) { flyBehavior = move(fb); }
};

// Now: RubberDuck = Duck(NoFly, Paddle) — no inheritance needed!
// New rocket-powered duck? Just: Duck(RocketFly, NoSwim)
```

---

## 6. Identifying Relationships in LLD Interviews

**Questions to ask:**

```
1. "Does X OWN Y exclusively?" (Can Y exist without X?)
   YES, owns exclusively → COMPOSITION
   
2. "Does X contain/reference Y, but Y has independent life?"
   YES → AGGREGATION
   
3. "Do X and Y interact but neither owns the other?"
   YES → ASSOCIATION

Examples:
  Library ◇── Book        (aggregation: books exist independently)
  Book ◆── Chapter        (composition: chapters die with book)
  Author ── Book          (association: author writes books)
  
  University ◇── Professor (aggregation: profs exist independently)
  University ◆── Department (composition: dept dies with university)
  Professor ── Student     (association: teaches)
  
  Car ◆── Engine          (composition: engine built for THIS car)
  Garage ◇── Car          (aggregation: cars exist without garage)
  Driver ── Car           (association: drives)
```

---

## 7. Multiplicity

```
1    — exactly one
0..1 — zero or one (optional)
*    — zero or more
1..* — one or more
n..m — between n and m

Examples:
  Person 1──────* PhoneNumber  (person has many phone numbers)
  Order  1──────1..* OrderItem (order has at least one item)
  Student *─────* Course       (many-to-many)
  Person 1──────0..1 Passport  (optional passport)
```

---

## 8. Common Interview Questions

| Question | Key Point |
|---|---|
| Difference between composition and aggregation? | Composition = owns, part dies with whole. Aggregation = has, part lives independently |
| Difference between association and aggregation? | Association = uses. Aggregation = has (contains) |
| What is "composition over inheritance"? | Prefer HAS-A (flexible, swappable) over IS-A (rigid, coupled) |
| When to use inheritance vs composition? | IS-A + need polymorphism → inheritance. Otherwise → composition |
| What is the relationship between Car and Engine? | Composition (engine doesn't exist without car, car owns it) |
| Library and Book relationship? | Aggregation (books exist independently, library has them) |
| How to implement composition in C++? | unique_ptr member (exclusive ownership, auto cleanup) |
| How to implement aggregation in C++? | Raw pointer or shared_ptr (no ownership or shared) |

---

## Related Topics

- [Inheritance](./Inheritance.md) — IS-A relationships (the alternative to composition)
- [Memory Management & RAII](./Memory_Management_RAII.md) — smart pointers for ownership
- [Design Principles](./Design_Principles.md) — Composition over Inheritance principle
- [Classes & Objects](./Classes_and_Objects.md) — the building blocks being related
