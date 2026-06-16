# Classes & Objects — The Foundation of OOP

> **Goal:** Understand what classes and objects are, how they're laid out in memory, how constructors/destructors manage lifecycle, and how static members work. This is the bedrock everything else builds upon.

---

## 0. What Is This & Why Should You Care?

**What are Classes and Objects?**

A **class** is a blueprint — a template that describes what data something holds and what operations it can perform. An **object** is an actual instance created from that blueprint, living in memory with real values.

Think of it like this: a class is like an architectural plan for a house. The plan describes rooms, dimensions, and features. An object is an actual house built from that plan — it exists physically, has a real address, and you can live in it. You can build many houses (objects) from the same plan (class).

**Why does this matter?**

Classes and objects are the FUNDAMENTAL unit of OOP. You literally cannot write object-oriented code without them. Every LLD interview starts with "identify the classes" — and if you don't deeply understand how classes work (memory layout, construction, destruction, copying), your designs will have bugs related to memory leaks, dangling pointers, and unexpected behavior.

**When will you use this?**

- **Every single OOP program** — this is not optional, it's the foundation
- **LLD interviews:** First step is always identifying entities → these become classes
- **Resource management:** Constructors acquire resources, destructors release them (RAII pattern)
- **Understanding copy/move semantics:** Why does copying an object sometimes cause bugs?
- **Static members:** Shared state across all instances (counters, caches, singletons)

---

## 1. Class — The Blueprint

A class bundles **data** (attributes/member variables) and **behavior** (methods/member functions) into a single unit.

```cpp
class Car {
private:
    // DATA (state) — what a car HAS
    string brand;
    int speed;
    bool engineOn;

public:
    // BEHAVIOR (methods) — what a car DOES
    void start() { engineOn = true; }
    void accelerate(int amount) { speed += amount; }
    int getSpeed() const { return speed; }
};
```

**Key insight:** A class defines a TYPE. Just like `int` is a type, `Car` is now a type. You can create variables of type `Car`, pass them to functions, store them in containers, etc.

---

## 2. Object — The Instance

```cpp
Car myCar;       // object created on STACK
Car* p = new Car; // object created on HEAP (you manage lifetime)

// myCar is a real car with its own brand, speed, engineOn values
// p points to another car with its own separate values
```

```
┌──────────────────────────────────────────────────────────┐
│ CLASS (blueprint)           │ OBJECT (instance)           │
├─────────────────────────────┼─────────────────────────────┤
│ No memory allocated         │ Occupies actual memory      │
│ Defines structure           │ Has actual values           │
│ Created once (compile-time) │ Created many (runtime)      │
│ Like: "a car has speed"     │ Like: "this car's speed=60"│
│ Cannot use directly         │ You interact with objects  │
└─────────────────────────────┴─────────────────────────────┘
```

---

## 3. Memory Layout of an Object

```
For class:
  class Point {
      int x;        // 4 bytes
      int y;        // 4 bytes
      double z;     // 8 bytes
  };

Object in memory (simplified):
┌─────────┬─────────┬─────────────────┐
│  x (4B) │  y (4B) │    z (8B)       │   sizeof(Point) = 16 bytes
└─────────┴─────────┴─────────────────┘
                                        (may include padding for alignment)

Key facts:
  • Member variables are stored IN ORDER of declaration
  • Methods are NOT stored in the object (they live in code segment, shared)
  • sizeof(EmptyClass) = 1 (not 0! — each object needs a unique address)
  • Adding virtual functions adds a vptr (usually 8 bytes on 64-bit)
```

**Padding & Alignment:**
```cpp
class Bad {
    char a;    // 1 byte + 3 padding
    int b;     // 4 bytes
    char c;    // 1 byte + 3 padding
};  // sizeof = 12 (wasted 6 bytes!)

class Good {
    int b;     // 4 bytes
    char a;    // 1 byte
    char c;    // 1 byte + 2 padding
};  // sizeof = 8 (only 2 bytes padding)

// Rule: order members from largest to smallest for minimal padding
```

---

## 4. Constructors — Object Initialization

A constructor is a **special method** that runs automatically when an object is created. Its job: initialize the object to a valid state.

**Why constructors matter:** Without them, objects would start with garbage values. Constructors guarantee that every object begins life in a known, valid state.

### Default Constructor

```cpp
class Dog {
    string name;
    int age;
public:
    Dog() : name("Unknown"), age(0) {   // default constructor
        // runs when: Dog d; or Dog d{};
    }
};

Dog d;  // default constructor called → name="Unknown", age=0
```

### Parameterized Constructor

```cpp
class Dog {
    string name;
    int age;
public:
    Dog(string n, int a) : name(n), age(a) {}  // parameterized
};

Dog d("Rex", 3);  // name="Rex", age=3
```

### Initializer List vs Assignment in Body

```cpp
// PREFER initializer list (more efficient, required for const/reference members)
class Foo {
    const int id;
    string& ref;
public:
    Foo(int i, string& r) : id(i), ref(r) {}  // ✓ GOOD — direct initialization
    
    // This would NOT compile for const/reference:
    // Foo(int i, string& r) { id = i; ref = r; }  // ✗ BAD
};

// Why initializer list is better even for normal members:
//   Body assignment: construct default THEN assign (2 operations)
//   Initializer list: construct directly with value (1 operation)
```

### Copy Constructor

```cpp
class Dog {
    string name;
    int* data;  // heap resource
public:
    // Copy constructor — called when: Dog d2 = d1; or Dog d2(d1);
    Dog(const Dog& other) : name(other.name) {
        data = new int(*other.data);  // DEEP copy (new allocation)
    }
    // Without this: default copies the POINTER (shallow copy)
    //   → two objects share same heap memory → double-free bug!
};
```

### Move Constructor (C++11)

```cpp
class Dog {
    string name;
    int* data;
public:
    // Move constructor — steals resources from a temporary/expiring object
    Dog(Dog&& other) noexcept : name(std::move(other.name)), data(other.data) {
        other.data = nullptr;  // leave source in valid but empty state
    }
    // WHY: avoid expensive deep copy when source is about to die anyway
};
```

### Constructor Overloading & Delegation

```cpp
class Rect {
    int w, h;
public:
    Rect() : Rect(1, 1) {}              // delegates to parameterized
    Rect(int side) : Rect(side, side) {} // square
    Rect(int w, int h) : w(w), h(h) {}  // main constructor
};
```

---

## 5. Destructors — Object Cleanup

A destructor runs automatically when an object's lifetime ends. Its job: release any resources the object acquired.

```cpp
class FileHandler {
    FILE* file;
public:
    FileHandler(const char* path) {
        file = fopen(path, "r");  // acquire resource
    }
    ~FileHandler() {              // destructor: ~ + class name
        if (file) fclose(file);   // release resource
    }
};

{
    FileHandler fh("data.txt");  // constructor opens file
    // ... use file ...
}   // fh goes out of scope → destructor closes file AUTOMATICALLY
    // No memory leak, no forgotten close, even if exception thrown!
```

**When destructors are called:**
```
Stack objects:   when they go out of scope (end of block {})
Heap objects:    when you call `delete ptr`
Array of heap:   when you call `delete[] arr`
Container items: when container is destroyed
```

---

## 6. The `this` Pointer

`this` is a **pointer to the current object** — available inside every non-static member function.

```cpp
class Counter {
    int count;
public:
    Counter(int count) {
        this->count = count;   // disambiguate: member vs parameter
    }
    
    Counter& increment() {
        count++;
        return *this;          // return reference to self (for chaining)
    }
};

Counter c(0);
c.increment().increment().increment();  // chaining! count = 3
```

**What `this` actually is:** `Counter* const this` — a constant pointer (you can't change what it points to, but you can modify the object it points to).

---

## 7. Static Members

Static members belong to the CLASS, not to any individual object. There's exactly ONE copy shared by all instances.

### Static Variables

```cpp
class Player {
    string name;
    static int playerCount;  // shared across ALL Player objects
public:
    Player(string n) : name(n) { playerCount++; }
    ~Player() { playerCount--; }
    static int getCount() { return playerCount; }
};

int Player::playerCount = 0;  // MUST define outside class (one definition)

Player p1("Alice"), p2("Bob");
cout << Player::getCount();   // 2 (called on CLASS, not object)
```

### Static Methods

```cpp
class Math {
public:
    static double pi() { return 3.14159; }     // no object needed
    static int max(int a, int b) { return a > b ? a : b; }
};

Math::pi();         // call without creating object
Math::max(3, 5);   // utility function
```

**Key rules:**
- Static methods cannot access non-static members (no `this` pointer)
- Non-static methods CAN access static members
- Static variables have ONE copy in memory regardless of how many objects exist

---

## 8. Access Modifiers (Preview — detailed in Encapsulation)

```
┌─────────────────────────────────────────────────────────────┐
│ MODIFIER   │ Same Class │ Derived Class │ Outside World     │
├─────────────────────────────────────────────────────────────┤
│ public     │     ✓      │      ✓        │       ✓          │
│ protected  │     ✓      │      ✓        │       ✗          │
│ private    │     ✓      │      ✗        │       ✗          │
└─────────────────────────────────────────────────────────────┘

Default access:
  class  → private  (data hidden by default — safer)
  struct → public   (everything exposed by default)
```

---

## 9. Struct vs Class in C++

```cpp
// The ONLY difference: default access level
struct Point {
    int x, y;       // public by default
};

class Point {
    int x, y;       // private by default
public:
    // ...
};

// Convention:
//   struct → simple data holders (POD), no invariants to protect
//   class  → complex types with behavior and invariants
```

---

## 10. Common Interview Questions

| Question | Key Point |
|---|---|
| Difference between class and object? | Blueprint vs instance |
| What is a constructor? | Special method for initialization, same name as class, no return type |
| Can constructor be private? | Yes! Used in Singleton pattern |
| What happens without a copy constructor? | Compiler generates shallow copy (dangerous with heap resources) |
| Difference between struct and class in C++? | Default access: struct=public, class=private |
| What is `this`? | Pointer to current object, `ClassName* const this` |
| Can destructor be virtual? | YES and it SHOULD BE for polymorphic base classes |
| What is sizeof empty class? | 1 byte (unique address requirement) |
| When is copy constructor called? | Pass by value, return by value, explicit copy initialization |
| Order of construction/destruction? | Construct: base→member→derived. Destruct: reverse order |

---

## 11. Pitfalls & Best Practices

```
┌───────────────────────────────────────────────────────────────┐
│ PITFALL                         │ FIX                          │
├───────────────────────────────────────────────────────────────┤
│ Forgot virtual destructor       │ Always virtual in base class│
│ Shallow copy of pointers        │ Write copy ctor + op=       │
│ Uninitialized members           │ Use initializer lists       │
│ Large objects by value           │ Pass by const reference     │
│ Raw new/delete                  │ Use smart pointers (RAII)   │
│ God class (does everything)     │ Single Responsibility Principle│
│ Members in random order          │ Largest→smallest (alignment)│
└───────────────────────────────────────────────────────────────┘
```

---

## Related Topics

- [Encapsulation](./Encapsulation.md) — protecting class data with access modifiers
- [Inheritance](./Inheritance.md) — building new classes from existing ones
- [Memory Management & RAII](./Memory_Management_RAII.md) — deep/shallow copy, smart pointers
- [Virtual Functions & VTable](./Virtual_Functions_VTable.md) — why virtual destructor matters
