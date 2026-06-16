# Type Casting & RTTI — Safe Type Conversions in C++

> **Goal:** Master the four C++ cast operators (static_cast, dynamic_cast, const_cast, reinterpret_cast), understand when to use each, and learn how RTTI (Runtime Type Information) enables safe downcasting and type inspection.

---

## 0. What Is This & Why Should You Care?

**What is Type Casting?**

Type casting means converting a value from one type to another. In C, you had one cast: `(int)x`. In C++, this is split into FOUR specific casts, each with a clear purpose and different safety guarantees. This isn't just style — it's about expressing INTENT and catching errors at compile time.

**Why does this matter?**

1. **Safety:** `dynamic_cast` checks at RUNTIME if a downcast is valid. C-style casts silently do undefined behavior. In large codebases, this catches bugs that would otherwise corrupt memory.

2. **Searchability:** `static_cast`, `dynamic_cast` etc. are easy to grep for. C-style casts like `(Type*)ptr` are invisible in searches. When hunting for casting bugs, named casts save hours.

3. **Intent communication:** Each cast says WHY you're casting. `const_cast` = removing const. `static_cast` = safe known conversion. `reinterpret_cast` = bit-level reinterpretation (dangerous, on purpose).

4. **Interviews:** "When do you use each cast?" is a standard C++ interview question. RTTI and dynamic_cast come up in every polymorphism discussion.

**When will you use this?**

- **static_cast:** Numeric conversions, upcasting, downcasting when you KNOW the type
- **dynamic_cast:** Safe downcasting in polymorphic hierarchies (when you DON'T know the type)
- **const_cast:** Interfacing with legacy APIs that forgot `const`
- **reinterpret_cast:** Low-level systems programming, serialization, hardware registers
- **typeid/RTTI:** Type inspection, factory patterns, debugging

---

## 1. The Four C++ Casts — Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│ CAST              │ PURPOSE              │ SAFETY   │ RUNTIME CHECK? │
├──────────────────────────────────────────────────────────────────────┤
│ static_cast       │ Known safe conversion│ Medium   │ No             │
│ dynamic_cast      │ Polymorphic downcast │ High     │ Yes (RTTI)     │
│ const_cast        │ Add/remove const     │ Low-Med  │ No             │
│ reinterpret_cast  │ Bit reinterpretation │ Dangerous│ No             │
├──────────────────────────────────────────────────────────────────────┤
│ C-style (Type)x   │ Does ALL of above    │ UNSAFE   │ No             │
│                   │ silently. AVOID IT!  │          │                │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. static_cast — The "Normal" Cast

Used for: conversions the compiler knows are valid (or that YOU guarantee are valid).

```cpp
// Numeric conversions
double pi = 3.14159;
int truncated = static_cast<int>(pi);  // 3 (explicit, intentional)

// Upcasting (derived → base) — always safe
Derived d;
Base* bp = static_cast<Base*>(&d);  // OK (implicit anyway)

// Downcasting (base → derived) — YOUR responsibility to verify!
Base* bp2 = new Derived();
Derived* dp = static_cast<Derived*>(bp2);  // OK if bp2 really points to Derived
// If bp2 actually points to Base → UNDEFINED BEHAVIOR! No runtime check!

// Enum conversions
enum Color { RED, GREEN, BLUE };
int val = static_cast<int>(GREEN);  // 1

// void* to typed pointer
void* vp = malloc(100);
int* ip = static_cast<int*>(vp);
```

**When to use:** Numeric conversions, enum↔int, void* casts, upcasting. For downcasting: ONLY when you are 100% certain of the actual type.

---

## 3. dynamic_cast — Safe Runtime Downcasting

Checks at runtime if the cast is valid. Requires polymorphic types (at least one virtual function).

```cpp
class Animal {
public:
    virtual ~Animal() {}  // MUST have virtual function for dynamic_cast
    virtual void speak() = 0;
};
class Dog : public Animal {
public:
    void speak() override { cout << "Woof!\n"; }
    void fetch() { cout << "Fetching!\n"; }  // Dog-specific
};
class Cat : public Animal {
public:
    void speak() override { cout << "Meow!\n"; }
    void purr() { cout << "Purrrr\n"; }  // Cat-specific
};

void handleAnimal(Animal* a) {
    // Try to downcast to Dog:
    Dog* dog = dynamic_cast<Dog*>(a);
    if (dog) {
        dog->fetch();  // SAFE — we verified it's actually a Dog
    }
    
    // Try to downcast to Cat:
    Cat* cat = dynamic_cast<Cat*>(a);
    if (cat) {
        cat->purr();   // SAFE — we verified it's actually a Cat
    }
}

Animal* a1 = new Dog();
Animal* a2 = new Cat();
handleAnimal(a1);  // fetch()!
handleAnimal(a2);  // purr()!
```

**Pointer vs Reference behavior:**

```cpp
// With POINTERS: returns nullptr on failure
Dog* d = dynamic_cast<Dog*>(animalPtr);
if (d) { /* safe to use d */ }

// With REFERENCES: throws std::bad_cast on failure
try {
    Dog& d = dynamic_cast<Dog&>(animalRef);
    d.fetch();
} catch (std::bad_cast& e) {
    cout << "Not a Dog!\n";
}
```

**Cost:** dynamic_cast has runtime overhead (traverses type hierarchy). Avoid in hot loops.

---

## 4. const_cast — Add/Remove const

The ONLY cast that can remove const. Use sparingly — removing const from a truly const object is undefined behavior.

```cpp
// Legitimate use: interfacing with legacy C API that forgot const
void legacyPrint(char* str) { printf("%s\n", str); }  // should be const char*

const char* msg = "hello";
legacyPrint(const_cast<char*>(msg));  // OK — legacyPrint doesn't modify str

// Adding const (always safe):
int x = 42;
const int* cp = const_cast<const int*>(&x);

// DANGEROUS — modifying truly const data:
const int MAGIC = 42;
int* evil = const_cast<int*>(&MAGIC);
*evil = 99;  // UNDEFINED BEHAVIOR! Compiler may have put MAGIC in read-only memory!
```

**Rule:** Only remove const if you KNOW the original object was not declared const.

---

## 5. reinterpret_cast — Raw Bit Reinterpretation

Treats the bits as a completely different type. Almost always dangerous. Used in systems programming.

```cpp
// Pointer to integer (storing address as number)
int x = 42;
uintptr_t addr = reinterpret_cast<uintptr_t>(&x);
cout << "Address: 0x" << hex << addr << "\n";

// Between unrelated pointer types (network programming, hardware)
struct Packet {
    uint8_t type;
    uint16_t length;
    uint8_t data[1024];
};
char buffer[1024];
recv(socket_fd, buffer, sizeof(buffer), 0);
Packet* pkt = reinterpret_cast<Packet*>(buffer);  // interpret raw bytes as Packet

// Type punning (better: use memcpy or std::bit_cast in C++20)
float f = 3.14f;
uint32_t bits = reinterpret_cast<uint32_t&>(f);  // see float's IEEE 754 bits
```

**When legitimate:** Network protocol parsing, memory-mapped I/O, interfacing with hardware, serialization/deserialization.

---

## 6. RTTI — Runtime Type Information

RTTI provides type information at runtime via `typeid` and `dynamic_cast`.

```cpp
#include <typeinfo>

class Base { public: virtual ~Base() {} };
class Derived : public Base {};
class Other : public Base {};

Base* p = new Derived();

// typeid — get type information
cout << typeid(*p).name() << "\n";  // implementation-defined (e.g., "7Derived")

// Compare types:
if (typeid(*p) == typeid(Derived)) {
    cout << "It's a Derived!\n";
}

// typeid on pointer vs object:
typeid(p)   // type of pointer itself: Base*
typeid(*p)  // type of actual object: Derived (uses RTTI, requires virtual)
```

**RTTI requirements:**
- Class must be **polymorphic** (at least one virtual function)
- RTTI must not be disabled (`-fno-rtti` disables it)

---

## 7. Cast Decision Flowchart

```
Need to cast?
    │
    ├─ Numeric conversion (int↔double, enum↔int)?
    │   └─ static_cast
    │
    ├─ Upcasting (Derived* → Base*)?
    │   └─ No cast needed (implicit) or static_cast
    │
    ├─ Downcasting (Base* → Derived*)?
    │   ├─ You KNOW the exact type? → static_cast
    │   └─ You DON'T know / need runtime check? → dynamic_cast
    │
    ├─ Removing const to interface with legacy code?
    │   └─ const_cast
    │
    ├─ Reinterpreting raw bits / pointer types?
    │   └─ reinterpret_cast (be very careful!)
    │
    └─ None of the above?
        └─ Reconsider your design. Casts are code smells.
```

---

## 8. C-Style Cast — Why to Avoid It

```cpp
// C-style cast tries EVERYTHING silently:
int* p = (int*)some_void_ptr;           // might be reinterpret_cast
const int* cp = &x; int* mp = (int*)cp; // might be const_cast
Base* bp = (Base*)derived_ptr;           // might be static_cast
Dog* dp = (Dog*)animal_ptr;             // might be dynamic_cast (but without check!)

// Problems:
// 1. No way to know WHICH conversion is happening
// 2. No compile-time safety — C cast never fails to compile
// 3. Can't search for specific cast types
// 4. Can accidentally remove const + reinterpret in one shot

// ALWAYS use named C++ casts in C++ code!
```

---

## 9. Common Interview Questions

| Question | Key Point |
|---|---|
| What are the 4 C++ casts? | static_cast, dynamic_cast, const_cast, reinterpret_cast |
| When to use static_cast? | Known-safe conversions: numeric, enum, void*, guaranteed downcasts |
| When to use dynamic_cast? | Runtime-checked downcast in polymorphic hierarchy |
| What does dynamic_cast return on failure? | nullptr (pointers) or throws bad_cast (references) |
| When to use const_cast? | Remove const for legacy API interop (only if object isn't truly const) |
| When to use reinterpret_cast? | Bit-level reinterpretation: raw buffers, hardware, serialization |
| What is RTTI? | Runtime Type Information — typeid and dynamic_cast |
| Why avoid C-style casts? | Unsafe, unclear intent, unsearchable, can accidentally combine casts |
| Does dynamic_cast work without virtual? | No — requires polymorphic type (≥1 virtual function) |
| Performance of dynamic_cast? | Runtime overhead (type hierarchy traversal) — avoid in hot paths |

---

## 10. Pitfalls

```
✓ DO:
  • Use static_cast for numeric and known conversions
  • Use dynamic_cast when you need runtime type safety
  • Check dynamic_cast result before using
  • Prefer redesign over casting (visitor pattern, virtual methods)
  
✗ DON'T:
  • Use C-style casts in C++ code
  • Use reinterpret_cast unless doing low-level systems work
  • Remove const from truly const objects (UB!)
  • Downcast with static_cast when you're not certain of the type
  • Overuse dynamic_cast (often indicates poor design)
```

---

## Related Topics

- [Virtual Functions & VTable](./Virtual_Functions_VTable.md) — RTTI depends on vtable
- [Polymorphism](./Polymorphism.md) — casting in polymorphic hierarchies
- [Inheritance](./Inheritance.md) — upcasting/downcasting in hierarchies
- [Memory Management & RAII](./Memory_Management_RAII.md) — smart pointers reduce need for casts
