# Abstraction — Hide Complexity, Show Only What Matters

> **Goal:** Understand abstraction — exposing ONLY the essential features while hiding implementation details. Master abstract classes, pure virtual functions, and the concept of interfaces in C++. Know when to use abstraction to create clean, extensible designs.

---

## 0. What Is This & Why Should You Care?

**What is Abstraction?**

Abstraction means showing only the WHAT (what something does) and hiding the HOW (how it does it). You define a contract — "this thing can perform these operations" — without specifying the implementation. Anyone using your abstraction only sees the interface, not the guts.

Real-world analogy: When you drive a car, you interact with steering wheel, pedals, and gear shift (the ABSTRACT interface). You don't need to know how fuel injection, transmission gears, or ABS braking work internally. The car ABSTRACTS away the mechanical complexity.

**Why does this matter?**

1. **Manages complexity:** Real systems are complex. Abstraction lets you think at the RIGHT level — high-level when designing, low-level only when implementing specific pieces.

2. **Enables substitutability:** Define a `Database` interface with `save()` and `find()`. Now you can swap MySQL for MongoDB without changing any code that uses the interface. This is CRITICAL for testing (mock objects) and evolving systems.

3. **Forces completeness:** An abstract class with pure virtual functions FORCES derived classes to implement ALL required methods. You can't forget to implement `processPayment()` in your new payment processor — the compiler won't let you.

4. **Separates concerns:** The team writing the game engine defines abstract interfaces. The team writing game logic only codes to those interfaces. They can work independently.

**When will you use this?**

- **Defining contracts:** "Any Logger must support log(level, message)" → abstract Logger class
- **Plugin systems:** Define interface, let others implement plugins
- **LLD interviews:** Every design has abstract base classes (Vehicle, PaymentMethod, NotificationChannel)
- **Dependency inversion:** High-level modules depend on abstractions, not concrete classes
- **Testing:** Mock objects implement the same abstract interface as real ones

**Abstraction vs Encapsulation — they're different:**
- **Abstraction:** Decides WHAT to expose (design-level, choosing the interface)
- **Encapsulation:** Decides HOW to hide (implementation-level, using private/public)

---

## 1. Abstract Classes in C++

An abstract class has at least one **pure virtual function** (`= 0`). It CANNOT be instantiated — it exists ONLY to be inherited from.

```cpp
class Shape {  // ABSTRACT — defines the contract
public:
    virtual double area() const = 0;      // pure virtual — MUST override
    virtual double perimeter() const = 0; // pure virtual — MUST override
    virtual void draw() const = 0;        // pure virtual — MUST override
    
    // Can have concrete methods too:
    void printInfo() const {
        cout << "Area: " << area() << ", Perimeter: " << perimeter() << "\n";
    }
    
    virtual ~Shape() {}
};

// Shape s;  ← COMPILE ERROR: cannot instantiate abstract class

class Circle : public Shape {
    double r;
public:
    Circle(double r) : r(r) {}
    double area() const override { return 3.14159 * r * r; }
    double perimeter() const override { return 2 * 3.14159 * r; }
    void draw() const override { cout << "○ (r=" << r << ")\n"; }
};

// Circle provides ALL pure virtual implementations → can be instantiated ✓
Circle c(5);
c.printInfo();  // uses inherited concrete method + overridden area()/perimeter()
```

---

## 2. Interfaces in C++ (Pure Abstract Classes)

C++ doesn't have a separate `interface` keyword (unlike Java). An interface is simply a class with ONLY pure virtual functions and no data members.

```cpp
// INTERFACE — pure contract, no implementation at all
class Printable {
public:
    virtual void print() const = 0;
    virtual string toString() const = 0;
    virtual ~Printable() {}
};

class Serializable {
public:
    virtual string serialize() const = 0;
    virtual void deserialize(const string& data) = 0;
    virtual ~Serializable() {}
};

// A class can implement MULTIPLE interfaces (safe multiple inheritance)
class Document : public Printable, public Serializable {
    string content;
public:
    Document(string c) : content(c) {}
    
    // Printable interface
    void print() const override { cout << content; }
    string toString() const override { return content; }
    
    // Serializable interface
    string serialize() const override { return "DOC:" + content; }
    void deserialize(const string& data) override { content = data.substr(4); }
};
```

---

## 3. Abstract Class vs Interface — When to Use Which

```
┌──────────────────────────────────────────────────────────────────────┐
│ ABSTRACT CLASS                     │ INTERFACE (pure abstract)        │
├──────────────────────────────────────────────────────────────────────┤
│ Can have member variables          │ No member variables (typically) │
│ Can have concrete methods          │ Only pure virtual methods       │
│ Can have constructors              │ No constructors (no state)      │
│ Single inheritance (usually)       │ Multiple "interfaces" OK        │
│ Represents "partially complete"    │ Represents "pure contract"      │
│                                    │                                  │
│ USE WHEN: sharing common code      │ USE WHEN: defining a capability │
│ among related classes              │ that unrelated classes can have  │
│                                    │                                  │
│ Example: Animal with eat(),        │ Example: Printable, Comparable, │
│ breathe() implemented, but         │ Serializable — any class could  │
│ makeSound() left pure virtual      │ need these, unrelated to each   │
└──────────────────────────────────────────────────────────────────────┘
```

**Decision guide:**
- "These classes share a common BASE and common CODE" → Abstract class
- "These classes share a common CAPABILITY but are otherwise unrelated" → Interface

---

## 4. Levels of Abstraction — Layered Design

```
HIGH ABSTRACTION (user-facing)
  ┌─────────────────────────────────────┐
  │  ride.request(pickup, dropoff)      │  ← User only sees this
  └─────────────────────────────────────┘
                    │
MEDIUM ABSTRACTION (service layer)
  ┌─────────────────────────────────────┐
  │  RideService → find driver,         │
  │  compute route, estimate fare       │
  └─────────────────────────────────────┘
                    │
LOW ABSTRACTION (implementation details)
  ┌─────────────────────────────────────┐
  │  GPS coordinates, Dijkstra's,       │
  │  database queries, payment API      │
  └─────────────────────────────────────┘

Each layer only knows about the layer directly below it (through abstractions).
Higher layers are SIMPLER to understand. Lower layers have more DETAIL.
```

---

## 5. Real-World LLD Example — Notification System

```cpp
// ABSTRACTION: What notifications can do (the contract)
class NotificationChannel {
public:
    virtual bool send(const string& recipient, const string& message) = 0;
    virtual string getChannelName() const = 0;
    virtual bool isAvailable() const = 0;
    virtual ~NotificationChannel() {}
};

// CONCRETE: How each channel implements it
class EmailNotification : public NotificationChannel {
    string smtpServer;
public:
    EmailNotification(string server) : smtpServer(server) {}
    bool send(const string& to, const string& msg) override {
        // Connect to SMTP, compose email, send...
        cout << "Email to " << to << ": " << msg << "\n";
        return true;
    }
    string getChannelName() const override { return "Email"; }
    bool isAvailable() const override { return true; }  // check SMTP connection
};

class SMSNotification : public NotificationChannel {
    string apiKey;
public:
    SMSNotification(string key) : apiKey(key) {}
    bool send(const string& to, const string& msg) override {
        // Call SMS API with apiKey...
        cout << "SMS to " << to << ": " << msg << "\n";
        return true;
    }
    string getChannelName() const override { return "SMS"; }
    bool isAvailable() const override { return true; }
};

class PushNotification : public NotificationChannel {
public:
    bool send(const string& to, const string& msg) override {
        cout << "Push to " << to << ": " << msg << "\n";
        return true;
    }
    string getChannelName() const override { return "Push"; }
    bool isAvailable() const override { return true; }
};

// CLIENT CODE — works with the ABSTRACTION, not concrete types
class NotificationService {
    vector<NotificationChannel*> channels;
public:
    void addChannel(NotificationChannel* ch) { channels.push_back(ch); }
    
    void notifyAll(const string& user, const string& message) {
        for (auto* ch : channels) {
            if (ch->isAvailable()) {
                cout << "[" << ch->getChannelName() << "] ";
                ch->send(user, message);
            }
        }
    }
};

// Adding WhatsApp, Slack, Discord → ZERO changes to NotificationService!
```

---

## 6. Abstract Class with Template Method Pattern

An abstract class can define the SKELETON of an algorithm, with specific steps left to derived classes:

```cpp
class DataProcessor {  // Abstract — template method pattern
public:
    // Template method — defines the algorithm structure
    void process() {
        auto data = readData();       // step 1: varies by subclass
        auto cleaned = clean(data);    // step 2: common implementation
        auto result = transform(cleaned); // step 3: varies by subclass
        output(result);                // step 4: varies by subclass
    }
    
    virtual ~DataProcessor() {}

protected:
    virtual string readData() = 0;          // subclass provides
    virtual string transform(string) = 0;    // subclass provides
    virtual void output(string) = 0;         // subclass provides
    
    // Common implementation — shared by all
    string clean(string data) {
        // remove whitespace, normalize encoding...
        return data;
    }
};

class CSVProcessor : public DataProcessor {
protected:
    string readData() override { /* read CSV file */ return "csv_data"; }
    string transform(string d) override { /* parse CSV */ return d; }
    void output(string d) override { /* write to DB */ }
};

class JSONProcessor : public DataProcessor {
protected:
    string readData() override { /* read JSON file */ return "json_data"; }
    string transform(string d) override { /* parse JSON */ return d; }
    void output(string d) override { /* write to API */ }
};
```

---

## 7. Common Interview Questions

| Question | Key Point |
|---|---|
| What is abstraction? | Hiding HOW, showing only WHAT (essential features) |
| Abstraction vs Encapsulation? | Abstraction = what to show (design). Encapsulation = how to hide (implementation) |
| What is an abstract class? | Class with ≥1 pure virtual function, cannot instantiate |
| What is an interface in C++? | Pure abstract class (all pure virtual, no data members) |
| Can abstract class have constructors? | Yes! Called by derived class constructors |
| Can abstract class have concrete methods? | Yes! Shared implementation for derived classes |
| When use abstract class vs interface? | Abstract = shared code + IS-A. Interface = capability contract |
| What is a pure virtual function? | `virtual void f() = 0;` — no implementation, must override |
| Can you have a pointer to abstract class? | Yes! That's the whole point (polymorphism via base ptr) |

---

## 8. Pitfalls & Best Practices

```
✓ DO:
  • Define interfaces for things that might have multiple implementations
  • Use abstract classes to share common code in a hierarchy
  • Keep interfaces SMALL and focused (Interface Segregation Principle)
  • Always have a virtual destructor in abstract classes
  • Program to the interface, not the implementation
  
✗ DON'T:
  • Make everything abstract (adds unnecessary complexity)
  • Put too many methods in one interface (violation of ISP)
  • Use abstract class when composition would be simpler
  • Forget virtual destructor (undefined behavior on delete)
  • Expose implementation details through the abstract interface
```

---

## Related Topics

- [Polymorphism](./Polymorphism.md) — virtual functions that enable abstraction
- [Inheritance](./Inheritance.md) — mechanism through which abstraction is implemented
- [Encapsulation](./Encapsulation.md) — complementary concept (what to hide vs how to hide)
- [Design Principles](./Design_Principles.md) — Dependency Inversion, Interface Segregation
