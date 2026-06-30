# Design Principles — Writing Code That Doesn't Rot

> **Goal:** Understand the fundamental design principles that guide good OOP code — DRY, KISS, YAGNI, Law of Demeter, Composition over Inheritance, and Program to Interface. These are the "why" behind design patterns and clean architecture.

---

## 0. What Is This & Why Should You Care?

**What are Design Principles?**

Design principles are guidelines for writing code that stays MAINTAINABLE as it grows. They're not strict rules — they're heuristics that experienced developers distilled from decades of watching code rot, become unmaintainable, and collapse under its own weight.

They answer: "When I have a choice between two approaches, which one will hurt less in 6 months?"

**Why does this matter?**

1. **Code changes MORE than it's written.** A feature written in 2 hours might be modified 50 times over 3 years. Principles optimize for CHANGE, not initial writing speed.

2. **LLD interviews evaluate these directly.** When you design a parking lot system and the interviewer says "what if we add motorcycle spots?" — your design should handle that WITHOUT rewriting existing code. That's SOLID principles in action.

3. **They explain WHY patterns exist.** Strategy pattern exists because of Open/Closed Principle. Observer exists because of Dependency Inversion. Understand principles = understand patterns.

4. **They prevent common traps.** Over-engineering, god classes, rigid hierarchies, copy-paste code — all prevented by applying the right principle.

**When will you use this?**

- **Every design decision** — should this be a new class? Should I add inheritance or composition?
- **LLD interviews** — your design is evaluated on these principles even if not named explicitly
- **Code reviews** — principles give vocabulary to explain what's wrong
- **Refactoring** — principles tell you WHAT to fix

---

## 1. SOLID Principles — Overview

```
┌────────────────────────────────────────────────────────────────────────┐
│ S — Single Responsibility     Each class has ONE reason to change      │
│ O — Open/Closed               Open for extension, closed for modification│
│ L — Liskov Substitution       Subtypes must be substitutable for base  │
│ I — Interface Segregation     Many small interfaces > one fat one      │
│ D — Dependency Inversion      Depend on abstractions, not concretions  │
└────────────────────────────────────────────────────────────────────────┘
```

> The overview below is a quick recap. For deep, layered explanations of each principle (with runnable C++, diagrams, and exercises) see the dedicated SOLID notes:
> [SRP](../SOLID/01_Single_Responsibility.md) · [OCP](../SOLID/02_Open_Closed.md) · [LSP](../SOLID/03_Liskov_Substitution.md) · [ISP](../SOLID/04_Interface_Segregation.md) · [DIP](../SOLID/05_Dependency_Inversion.md) · [SOLID overview](../SOLID/README.md)

---

## 2. Single Responsibility Principle (SRP)

**"A class should have only ONE reason to change."**

```cpp
// BAD: User class does EVERYTHING — changes for auth, DB, or email reasons
class User {
    string name, email, passwordHash;
public:
    bool authenticate(string pwd) { /* hash and compare */ }
    void saveToDatabase() { /* SQL insert */ }
    void sendWelcomeEmail() { /* SMTP logic */ }
};
// Problem: Change email provider? Edit User class. Change DB? Edit User class.

// GOOD: Each class has ONE job
class User {
    string name, email, passwordHash;
public:
    string getName() const { return name; }
    string getEmail() const { return email; }
    bool checkPassword(string pwd) const { /* hash compare */ }
};

class UserRepository {
public:
    void save(const User& u) { /* DB logic only */ }
    User findByEmail(string email) { /* DB query */ }
};

class EmailService {
public:
    void sendWelcome(const User& u) { /* email logic only */ }
};
```

**Test:** "Can I describe what this class does WITHOUT using 'and'?" If not, split it.

---

## 3. Open/Closed Principle (OCP)

**"Open for extension, closed for modification."** Add new behavior WITHOUT changing existing code.

```cpp
// BAD: Adding a new shape requires MODIFYING this function
double totalArea(vector<Shape*>& shapes) {
    double sum = 0;
    for (auto* s : shapes) {
        if (s->type == CIRCLE)
            sum += 3.14 * s->radius * s->radius;
        else if (s->type == RECT)
            sum += s->width * s->height;
        // NEW SHAPE? Must modify this function! Violates OCP!
    }
    return sum;
}

// GOOD: New shapes are EXTENSIONS, existing code unchanged
class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() {}
};

double totalArea(vector<Shape*>& shapes) {
    double sum = 0;
    for (auto* s : shapes)
        sum += s->area();  // NEVER changes regardless of new shapes
    return sum;
}
// Add Pentagon? Just: class Pentagon : public Shape { double area() override {...} };
// totalArea() is CLOSED for modification, OPEN for extension.
```

---

## 4. Liskov Substitution Principle (LSP)

**"If S is a subtype of T, then objects of type T can be replaced by objects of type S without altering correctness."**

```cpp
// BAD: Square "is a" Rectangle mathematically, but VIOLATES LSP!
class Rectangle {
protected:
    int width, height;
public:
    virtual void setWidth(int w) { width = w; }
    virtual void setHeight(int h) { height = h; }
    int getWidth() const { return width; }
    int getHeight() const { return height; }
    int area() const { return width * height; }
};

class Square : public Rectangle {
public:
    void setWidth(int w) override { width = height = w; }  // forces both equal
    void setHeight(int h) override { width = height = h; } // forces both equal
};

void doubleWidth(Rectangle& r) {
    int oldH = r.area() / r.getWidth();  // save height
    r.setWidth(r.getWidth() * 2);
    assert(r.area() == r.getWidth() * oldH);  // FAILS for Square!
}
// Square breaks the contract of Rectangle. LSP violated.

// GOOD: Don't make Square inherit Rectangle. Use separate classes or
// a Shape interface with area() only.
```

**Test:** Can I pass Derived wherever Base is expected and have ALL code still work correctly? If not, the inheritance is WRONG.

---

## 5. Interface Segregation Principle (ISP)

**"No client should be forced to depend on interfaces it doesn't use."**

```cpp
// BAD: Fat interface — forces all implementations to provide everything
class Machine {
public:
    virtual void print() = 0;
    virtual void scan() = 0;
    virtual void fax() = 0;
    virtual ~Machine() {}
};

class SimplePrinter : public Machine {
    void print() override { /* OK */ }
    void scan() override { /* can't scan! throw? empty? */ }  // FORCED to implement!
    void fax() override { /* can't fax! */ }                   // FORCED to implement!
};

// GOOD: Small, focused interfaces
class Printable { public: virtual void print() = 0; virtual ~Printable(){} };
class Scannable { public: virtual void scan() = 0; virtual ~Scannable(){} };
class Faxable   { public: virtual void fax() = 0; virtual ~Faxable(){} };

class SimplePrinter : public Printable {
    void print() override { /* only what it can do */ }
};

class AllInOne : public Printable, public Scannable, public Faxable {
    void print() override { /* ... */ }
    void scan() override { /* ... */ }
    void fax() override { /* ... */ }
};
```

---

## 6. Dependency Inversion Principle (DIP)

**"High-level modules should not depend on low-level modules. Both should depend on abstractions."**

```cpp
// BAD: High-level OrderService depends directly on low-level MySQLDatabase
class MySQLDatabase {
public:
    void insert(string table, string data) { /* MySQL-specific */ }
};

class OrderService {
    MySQLDatabase db;  // TIGHT coupling to MySQL!
public:
    void placeOrder(Order o) {
        db.insert("orders", o.serialize());  // can NEVER switch to Postgres!
    }
};

// GOOD: Both depend on abstraction
class Database {  // abstraction
public:
    virtual void insert(string table, string data) = 0;
    virtual ~Database() {}
};

class MySQLDatabase : public Database {
    void insert(string table, string data) override { /* MySQL */ }
};
class PostgresDatabase : public Database {
    void insert(string table, string data) override { /* Postgres */ }
};

class OrderService {
    Database* db;  // depends on ABSTRACTION, not concrete class
public:
    OrderService(Database* db) : db(db) {}  // injected!
    void placeOrder(Order o) {
        db->insert("orders", o.serialize());  // works with ANY database!
    }
};
```

---

## 7. Other Essential Principles

### DRY — Don't Repeat Yourself

**"Every piece of knowledge should have a single, authoritative representation."**

```cpp
// BAD: Validation logic duplicated
bool createUser(string email) {
    if (email.find('@') == string::npos) return false;  // duplicated!
    // ... create user
}
bool updateEmail(string email) {
    if (email.find('@') == string::npos) return false;  // duplicated!
    // ... update email
}

// GOOD: Single source of truth
bool isValidEmail(const string& email) {
    return email.find('@') != string::npos;
}
bool createUser(string email) {
    if (!isValidEmail(email)) return false;
    // ...
}
```

### KISS — Keep It Simple, Stupid

**"The simplest solution that works is the best solution."**

Don't use a design pattern when a simple if/else works. Don't create 5 classes when one function suffices. Complexity must be JUSTIFIED.

### YAGNI — You Ain't Gonna Need It

**"Don't add functionality until it's actually needed."**

```cpp
// BAD: "We MIGHT need to support XML someday..."
class DataParser {
    virtual void parseJSON() = 0;
    virtual void parseXML() = 0;   // YAGNI! Nobody asked for XML!
    virtual void parseYAML() = 0;  // YAGNI! Stop guessing the future!
};

// GOOD: Build what you need NOW. Add XML when someone actually needs it.
class JSONParser {
    Document parse(const string& json) { /* ... */ }
};
```

---

## 8. Law of Demeter (Principle of Least Knowledge)

**"Only talk to your immediate friends. Don't talk to strangers."**

```cpp
// BAD: Reaching through objects (train wreck)
void printZip(Order& order) {
    string zip = order.getCustomer().getAddress().getZipCode();
    //           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    //           Reaching 3 levels deep! If Address changes → this breaks
}

// GOOD: Ask, don't dig
void printZip(Order& order) {
    string zip = order.getShippingZip();  // Order knows how to get it
}
// Order internally delegates: return customer.getAddress().getZipCode();
// Now only Order needs to change if Address structure changes
```

**Rule:** A method should only call methods on:
1. Its own object (`this`)
2. Its parameters
3. Objects it creates
4. Its direct member objects

---

## 9. Composition Over Inheritance

**"Favor HAS-A over IS-A relationships."**

(See [Association, Composition, Aggregation](./Association_Composition_Aggregation.md) for full details)

```
INHERITANCE:                         COMPOSITION:
• Tight coupling                     • Loose coupling
• Fixed at compile time              • Can change at runtime
• Base class change → all break      • Components independent
• Deep hierarchies = pain            • Flat, simple structure
• IS-A (must be true ALWAYS)         • HAS-A (has capability)

USE INHERITANCE when:                USE COMPOSITION when:
• True IS-A + need polymorphism      • HAS-A relationship
• Substitutability (LSP) holds       • Want to swap behaviors
• Stable base class                  • Multiple behaviors from different sources
```

---

## 10. Program to Interface, Not Implementation

```cpp
// BAD: Depends on concrete type
void process(vector<int>& data) { /* ... */ }
// Can't pass a deque, list, or custom container

// GOOD: Depends on abstraction/concept
template<typename Container>
void process(Container& data) { /* works with any container */ }

// Or with abstract interface:
void notify(NotificationChannel* channel, string msg) {
    channel->send(msg);  // works with Email, SMS, Push, Slack...
}
// NOT:
void notify(EmailSender& email, string msg) {  // locked to Email only!
    email.sendEmail(msg);
}
```

---

## 11. Quick Reference — When to Apply Each

| Principle | Symptom it prevents | Apply when... |
|---|---|---|
| SRP | God classes, classes that change for many reasons | Class has >1 responsibility |
| OCP | Modifying existing code to add features | Adding new types/behaviors |
| LSP | Subtypes that break parent's contract | Designing inheritance hierarchies |
| ISP | Fat interfaces forcing empty implementations | Interface has too many methods |
| DIP | High-level tied to low-level details | Creating swappable components |
| DRY | Copy-paste code | Same logic appears twice |
| KISS | Over-engineered solutions | Choosing between approaches |
| YAGNI | Unused features, dead code | Tempted to "future-proof" |
| Law of Demeter | Long method chains, tight coupling | Accessing nested objects |

---

## 12. Common Interview Questions

| Question | Key Point |
|---|---|
| What is SRP? | Class has one reason to change |
| What is OCP? | Extend behavior without modifying existing code |
| What is LSP? | Derived must be substitutable for base without breaking |
| What is ISP? | Small focused interfaces, not fat ones |
| What is DIP? | Depend on abstractions, inject dependencies |
| What is DRY? | No duplicated knowledge |
| When to use inheritance vs composition? | IS-A + polymorphism → inheritance. Otherwise → composition |
| What is Law of Demeter? | Don't reach through chains of objects |
| How do SOLID principles help? | Reduce coupling, increase cohesion, enable change |

---

## Related Topics

- [Abstraction](./Abstraction.md) — interfaces and abstract classes (DIP, ISP)
- [Polymorphism](./Polymorphism.md) — enables OCP (extend via override)
- [Inheritance](./Inheritance.md) — when IS-A is appropriate (LSP)
- [Association, Composition, Aggregation](./Association_Composition_Aggregation.md) — composition over inheritance
