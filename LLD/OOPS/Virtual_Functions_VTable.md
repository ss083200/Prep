# Virtual Functions & VTable — How Polymorphism Works Internally

> **Goal:** Understand the MECHANISM behind runtime polymorphism — how the compiler and runtime use vtables and vptrs to dispatch virtual function calls. Know the memory layout, performance implications, and edge cases that come up in interviews.

---

## 0. What Is This & Why Should You Care?

**What is a VTable?**

When you call a virtual function through a base pointer, the compiler doesn't know AT COMPILE TIME which version to call. So it builds a lookup table — the **VTable (Virtual Table)** — for each class. Each object with virtual functions carries a hidden pointer (**vptr**) pointing to its class's vtable. At runtime, the call goes: object → vptr → vtable → actual function. This is called **dynamic dispatch**.

Think of it like a restaurant menu board. Every restaurant (class) has its own menu (vtable). When you say "I'll have the special" (virtual call), the waiter looks at THIS restaurant's menu to find what "special" means here. The menu IS the vtable.

**Why does this matter?**

1. **Interview favorite:** "How does virtual function dispatch work?" is asked at almost every C++ systems interview. You MUST know vtable/vptr mechanics.

2. **Performance awareness:** Virtual calls have overhead — pointer indirection, cache misses, no inlining. Knowing this helps you decide when virtual functions are appropriate vs. templates/CRTP.

3. **Debugging & memory layout:** Understanding vptr placement helps when debugging memory corruption, computing sizeof, or working with binary serialization.

4. **Explains rules you memorized:** Why constructors can't be virtual, why virtual destructors are needed, why calling virtual in constructor calls base version — all explained by vtable mechanics.

**When will you use this knowledge?**

- **Interviews:** Explaining dynamic dispatch mechanism
- **Performance-critical code:** Avoiding virtual call overhead where it matters (game engines, HFT)
- **Understanding sizeof:** Objects with virtual functions are larger (by one pointer)
- **Understanding undefined behavior:** Calling virtual after partial destruction
- **Designing class hierarchies:** Knowing the cost of adding `virtual`

---

## 1. Memory Layout — What the Compiler Adds

```
WITHOUT virtual functions:              WITH virtual functions:
┌──────────────┐                       ┌──────────────┐
│  member_a    │                       │  vptr ──────────────┐  (hidden, added by compiler)
│  member_b    │                       │  member_a    │      │
│  member_c    │                       │  member_b    │      │
└──────────────┘                       │  member_c    │      │
sizeof = sum of members                └──────────────┘      │
  + padding                            sizeof = POINTER      │
                                         + members + padding  │
                                                              │
                                         VTable (one per CLASS):
                                         ┌──────────────────┐ │
                                         │ &typeinfo        │◀┘
                                         │ &virtual_func_1  │
                                         │ &virtual_func_2  │
                                         │ &virtual_func_3  │
                                         └──────────────────┘
```

**Key facts:**
- **One vptr per object** (stored as first 8 bytes typically)
- **One vtable per class** (shared by ALL objects of that class)
- vptr is set in the constructor
- sizeof increases by one pointer (8 bytes on 64-bit)

---

## 2. How Virtual Dispatch Works — Step by Step

```cpp
class Animal {
public:
    virtual void speak() { cout << "...\n"; }
    virtual void eat() { cout << "eating\n"; }
    virtual ~Animal() {}
};

class Dog : public Animal {
public:
    void speak() override { cout << "Woof!\n"; }
    // eat() NOT overridden — uses Animal::eat()
};

class Cat : public Animal {
public:
    void speak() override { cout << "Meow!\n"; }
    void eat() override { cout << "cat eating fish\n"; }
};
```

**Compiler generates these vtables:**

```
Animal's VTable:              Dog's VTable:               Cat's VTable:
┌─────────────────┐         ┌─────────────────┐        ┌─────────────────┐
│ &Animal::speak  │         │ &Dog::speak     │        │ &Cat::speak     │
│ &Animal::eat    │         │ &Animal::eat    │ ← inherited │ &Cat::eat  │
│ &Animal::~Animal│         │ &Dog::~Dog      │        │ &Cat::~Cat      │
└─────────────────┘         └─────────────────┘        └─────────────────┘
```

**Runtime call resolution:**

```cpp
Animal* a = new Dog();  // a's vptr → Dog's VTable

a->speak();
// Step 1: Follow a's vptr to Dog's VTable
// Step 2: Look up speak() entry (index 0)  
// Step 3: Found &Dog::speak → call it
// Result: "Woof!"

a->eat();
// Step 1: Follow a's vptr to Dog's VTable
// Step 2: Look up eat() entry (index 1)
// Step 3: Found &Animal::eat (Dog didn't override) → call it
// Result: "eating"
```

**In assembly-like pseudocode:**

```
// a->speak() compiles to something like:
vtable_ptr = *(a + 0)           // get vptr (first field)
func_ptr = *(vtable_ptr + 0)   // get speak() slot (index 0)
call func_ptr(a)                // call with 'this' = a
```

---

## 3. Virtual Destructors — Why They're Mandatory

```cpp
class Base {
public:
    ~Base() { cout << "~Base\n"; }  // NOT virtual (BUG!)
};
class Derived : public Base {
    int* data;
public:
    Derived() : data(new int[100]) {}
    ~Derived() { delete[] data; cout << "~Derived\n"; }
};

Base* p = new Derived();
delete p;  // Only calls ~Base! Derived::~Derived NEVER called!
           // data is LEAKED! Undefined Behavior!
```

**Fix — make destructor virtual:**

```cpp
class Base {
public:
    virtual ~Base() { cout << "~Base\n"; }  // VIRTUAL ✓
};

Base* p = new Derived();
delete p;  // vtable lookup → calls ~Derived() first, then ~Base()
           // Correct cleanup!
```

**Rule:** If a class has ANY virtual function, give it a virtual destructor. Always.

---

## 4. Why Constructors Can't Be Virtual

During construction:
1. Memory is allocated
2. Base class constructor runs → sets vptr to Base's vtable
3. Derived constructor runs → changes vptr to Derived's vtable

```
Timeline during `new Derived()`:
                                                                  
  Allocate memory → vptr = ???                                    
  Base::Base()    → vptr = &Base::VTable     ← virtual calls use Base versions!
  Derived::Derived() → vptr = &Derived::VTable  ← only NOW are virtual calls "correct"
```

If you call a virtual function INSIDE a base constructor, it calls the BASE version (not the derived version) — because the derived class hasn't been constructed yet!

```cpp
class Base {
public:
    Base() { 
        init();  // calls Base::init(), NOT Derived::init()!
    }
    virtual void init() { cout << "Base::init\n"; }
};

class Derived : public Base {
public:
    Derived() {}
    void init() override { cout << "Derived::init\n"; }
};

Derived d;  // prints "Base::init" — surprising but correct!
```

---

## 5. Multiple Inheritance & VTable

With multiple inheritance, an object may have MULTIPLE vptrs:

```cpp
class A { virtual void fa() {} };
class B { virtual void fb() {} };
class C : public A, public B { 
    void fa() override {} 
    void fb() override {} 
};

// C object memory layout:
// ┌────────────┐
// │ vptr_A ─────────→ C's vtable for A interface
// │ A's members │
// │ vptr_B ─────────→ C's vtable for B interface
// │ B's members │
// │ C's members │
// └────────────┘
// sizeof(C) includes TWO vptrs
```

---

## 6. Performance Cost of Virtual Functions

```
┌──────────────────────────────────────────────────────────────────┐
│ COST                          │ WHY                               │
├──────────────────────────────────────────────────────────────────┤
│ Extra indirection (2 loads)   │ Load vptr, then load func ptr    │
│ Cannot inline                 │ Compiler can't see the target    │
│ Branch prediction misses      │ Indirect call → unpredictable    │
│ Cache miss potential           │ vtable may not be in L1 cache    │
│ +8 bytes per object            │ vptr stored in each object       │
├──────────────────────────────────────────────────────────────────┤
│ In practice: ~2-5ns overhead per call on modern hardware          │
│ Matters in: hot loops, HFT, game engines, embedded               │
│ Doesn't matter for: most business logic, LLD designs             │
└──────────────────────────────────────────────────────────────────┘
```

**Alternatives when performance matters:**
- **CRTP (Curiously Recurring Template Pattern):** Static polymorphism, zero overhead
- **std::variant + std::visit:** Known set of types, no heap allocation
- **if/else on enum:** For very small hierarchies in hot paths

---

## 7. CRTP — Static Polymorphism (Zero-Cost Alternative)

```cpp
// Compile-time polymorphism via templates (no vtable!)
template<typename Derived>
class Shape {
public:
    double area() const {
        return static_cast<const Derived*>(this)->areaImpl();
    }
};

class Circle : public Shape<Circle> {
    double r;
public:
    Circle(double r) : r(r) {}
    double areaImpl() const { return 3.14159 * r * r; }
};

class Rect : public Shape<Rect> {
    double w, h;
public:
    Rect(double w, double h) : w(w), h(h) {}
    double areaImpl() const { return w * h; }
};

// Works at compile time — fully inlinable, zero vtable overhead
// But: cannot store in a homogeneous container (Shape<Circle> ≠ Shape<Rect>)
```

---

## 8. Edge Cases & Tricky Behavior

**Calling virtual functions in destructor (mirror of constructor issue):**

```cpp
class Base {
public:
    virtual void cleanup() { cout << "Base cleanup\n"; }
    virtual ~Base() { cleanup(); }  // calls Base::cleanup, NOT Derived!
};
class Derived : public Base {
public:
    void cleanup() override { cout << "Derived cleanup\n"; }
    ~Derived() { /* Derived destructor body */ }
};

// Destruction order for `delete (Base*)new Derived()`:
// ~Derived() body runs → vptr still points to Derived vtable
// ~Base() body runs → vptr NOW points to Base vtable
// ~Base() calls cleanup() → calls Base::cleanup (NOT Derived!)
```

**`final` keyword — devirtualization optimization:**

```cpp
class Base {
public:
    virtual void foo() {}
};

class Derived final : public Base {  // 'final' = no further inheritance
    void foo() override {}
};

// Compiler KNOWS no further override is possible for Derived::foo()
// Can devirtualize → inline → zero overhead!
```

---

## 9. Common Interview Questions

| Question | Key Point |
|---|---|
| What is a vtable? | Per-class lookup table of virtual function pointers |
| What is vptr? | Per-object hidden pointer to its class's vtable |
| Where is vptr stored? | Typically first 8 bytes of the object |
| How many vtables per class? | One (or more with multiple inheritance) |
| How many vptrs per object? | One per base class with virtual functions |
| Why can't constructors be virtual? | vptr not yet set to derived vtable during base construction |
| Why must destructors be virtual? | Ensure derived destructor runs when deleting through base ptr |
| What's the performance cost? | ~2-5ns per call (indirection, no inlining, cache miss risk) |
| What is CRTP? | Static polymorphism via templates — zero overhead alternative |
| Can virtual function be inlined? | Generally no (unknown target), but `final` enables devirtualization |
| Does calling virtual in constructor work? | Calls BASE version (derived not yet constructed) |

---

## 10. sizeof With Virtual Functions

```cpp
class Empty {};                       // sizeof = 1 (minimum)
class NoVirtual { int x; };          // sizeof = 4
class OneVirtual { virtual void f(){} int x; }; // sizeof = 16 (8 vptr + 4 int + 4 padding)
class TwoVirtual { virtual void f(){} virtual void g(){} int x; }; // sizeof = 16 (still one vptr!)
// Adding MORE virtual functions doesn't increase object size — vtable grows, not object!
```

---

## Related Topics

- [Polymorphism](./Polymorphism.md) — the concept that vtables implement
- [Inheritance](./Inheritance.md) — vtable entries are inherited/overridden
- [Memory Management & RAII](./Memory_Management_RAII.md) — smart pointers and virtual destructors
- [Classes & Objects](./Classes_and_Objects.md) — memory layout fundamentals
