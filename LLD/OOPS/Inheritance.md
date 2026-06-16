# Inheritance — IS-A Relationships & Code Reuse

> **Goal:** Understand inheritance — creating new classes from existing ones, the different types, how constructors chain, the diamond problem, and when to use (or avoid) inheritance. This is one of OOP's most powerful AND most misused features.

---

## 0. What Is This & Why Should You Care?

**What is Inheritance?**

Inheritance lets you create a new class (child/derived) that automatically gets all the properties and behaviors of an existing class (parent/base), and then ADD or MODIFY functionality. The child "inherits" from the parent.

Real-world analogy: A "SportsCar" IS-A "Car". It has everything a car has (engine, wheels, steering) PLUS extra stuff (turbo, sport mode). You don't rebuild the car from scratch — you INHERIT the car's properties and add sport-specific ones.

**Why does this matter?**

1. **Code reuse without copy-paste:** Write common logic once in the base class. All derived classes get it for free. Change it in one place → all derived classes updated.

2. **Models real hierarchies:** The world is full of IS-A relationships (Dog IS-A Animal, Manager IS-A Employee, Circle IS-A Shape). Inheritance lets your code mirror this natural structure.

3. **Enables polymorphism:** Inheritance is a PREREQUISITE for runtime polymorphism. Without it, you can't have "a Shape pointer that could point to Circle, Rectangle, or Triangle."

4. **Framework design:** Frameworks define base classes with default behavior. You inherit and override only what you need (Template Method pattern).

**When will you use this?**

- **Modeling IS-A relationships:** "Every Dog IS-A Animal" → Dog inherits Animal
- **Sharing code between related classes:** Common fields/methods go in base class
- **Enabling polymorphism:** You MUST inherit to use virtual function dispatch
- **LLD interviews:** Identifying class hierarchies is a core skill

**When NOT to use inheritance:**
- "Car HAS-A Engine" → Use composition, NOT inheritance
- When the IS-A test fails or becomes awkward over time → Prefer composition
- When you inherit just to reuse a few methods → Prefer composition

---

## 1. Basic Inheritance Syntax

```cpp
class Animal {          // BASE class (parent, superclass)
protected:
    string name;
    int age;
public:
    Animal(string name, int age) : name(name), age(age) {}
    void eat() { cout << name << " is eating\n"; }
    void sleep() { cout << name << " is sleeping\n"; }
};

class Dog : public Animal {    // DERIVED class (child, subclass)
    string breed;
public:
    Dog(string name, int age, string breed) 
        : Animal(name, age), breed(breed) {}  // call parent constructor
    
    void bark() { cout << name << " says Woof!\n"; }
    // Dog has: name, age (inherited), breed (own)
    // Dog can: eat(), sleep() (inherited), bark() (own)
};

Dog d("Rex", 3, "Labrador");
d.eat();    // inherited from Animal
d.bark();   // defined in Dog
```

---

## 2. Types of Inheritance

```
┌───────────────────────────────────────────────────────────────────┐
│ TYPE            │ STRUCTURE          │ USE CASE                    │
├───────────────────────────────────────────────────────────────────┤
│ Single          │ A → B              │ Most common (Dog→Animal)   │
│ Multi-level     │ A → B → C          │ Chain (Animal→Dog→GuideDog)│
│ Hierarchical    │ A → B, A → C       │ Multiple children (Shape→*)│
│ Multiple        │ A,B → C            │ C inherits from A AND B    │
│ Hybrid          │ Mix of above       │ Diamond problem territory  │
└───────────────────────────────────────────────────────────────────┘
```

### Single Inheritance
```cpp
class Shape { ... };
class Circle : public Shape { ... };
```

### Multi-level Inheritance
```cpp
class Animal { ... };
class Dog : public Animal { ... };
class GuideDog : public Dog { ... };  // GuideDog is-a Dog is-a Animal
```

### Hierarchical Inheritance
```cpp
class Shape { ... };
class Circle : public Shape { ... };
class Rectangle : public Shape { ... };
class Triangle : public Shape { ... };
// All share Shape's interface
```

### Multiple Inheritance
```cpp
class Printable { void print(); };
class Serializable { void serialize(); };

class Document : public Printable, public Serializable { ... };
// Document inherits from BOTH
```

---

## 3. Access Control in Inheritance

The inheritance access specifier controls what happens to the BASE class's members in the DERIVED class:

```
┌──────────────────────────────────────────────────────────────────────┐
│ Base member    │ public inheritance │ protected inher. │ private inher.│
├──────────────────────────────────────────────────────────────────────┤
│ public         │ → public          │ → protected      │ → private    │
│ protected      │ → protected       │ → protected      │ → private    │
│ private        │ → inaccessible    │ → inaccessible   │ → inaccessible│
└──────────────────────────────────────────────────────────────────────┘

Rule: inheritance specifier sets the MAXIMUM access level.
  • public inheritance:    preserves access (most common — IS-A relationship)
  • protected inheritance: demotes public→protected (rarely used)
  • private inheritance:   demotes everything to private (implementation reuse, not IS-A)
```

```cpp
class Base {
public:    int a;
protected: int b;
private:   int c;
};

class Pub : public Base {
    // a is public, b is protected, c is inaccessible
};

class Priv : private Base {
    // a is private, b is private, c is inaccessible
    // From outside: can't access ANY Base members through Priv
};
```

**Rule of thumb:** Almost always use `public` inheritance. Private inheritance means "implemented-in-terms-of" (prefer composition instead).

---

## 4. Constructor & Destructor Chaining

**Construction order:** Base → Members → Derived (bottom-up, inside-out)
**Destruction order:** Derived → Members → Base (reverse of construction)

```cpp
class Base {
public:
    Base() { cout << "Base constructed\n"; }
    ~Base() { cout << "Base destroyed\n"; }
};

class Member {
public:
    Member() { cout << "Member constructed\n"; }
    ~Member() { cout << "Member destroyed\n"; }
};

class Derived : public Base {
    Member m;
public:
    Derived() { cout << "Derived constructed\n"; }
    ~Derived() { cout << "Derived destroyed\n"; }
};

Derived d;
// Output:
//   Base constructed      ← base first
//   Member constructed    ← then members (in declaration order)
//   Derived constructed   ← then derived body
//
// When d goes out of scope:
//   Derived destroyed     ← derived first
//   Member destroyed      ← then members (reverse order)
//   Base destroyed        ← then base last
```

**Calling parent constructor explicitly:**
```cpp
class Animal {
    string name;
public:
    Animal(string n) : name(n) {}  // no default constructor
};

class Dog : public Animal {
public:
    Dog(string n) : Animal(n) {}   // MUST call Animal(n) — no default exists
    // Dog() {}  ← ERROR! Can't construct Animal without argument
};
```

---

## 5. Method Overriding

A derived class can REPLACE a base class method with its own version:

```cpp
class Shape {
public:
    virtual double area() const { return 0; }  // virtual = can be overridden
    virtual void draw() const { cout << "Drawing shape\n"; }
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    
    double area() const override { return 3.14159 * radius * radius; }
    void draw() const override { cout << "Drawing circle\n"; }
    //                 ^^^^^^^^ override keyword = compiler checks it actually overrides
};
```

**Without `virtual`:** the base version is ALWAYS called (static binding — decided at compile time).
**With `virtual`:** the DERIVED version is called through base pointer (dynamic binding — decided at runtime).

This is the gateway to polymorphism — covered in detail in [Polymorphism](./Polymorphism.md).

---

## 6. The Diamond Problem & Virtual Inheritance

**The Problem:** When a class inherits from two classes that share a common ancestor, it gets TWO copies of the ancestor.

```
        Animal
       /      \
    Dog        Cat
       \      /
       CatDog       ← has TWO Animal sub-objects! Which one?

class Animal { int age; };
class Dog : public Animal { };
class Cat : public Animal { };
class CatDog : public Dog, public Cat { };

CatDog cd;
cd.age;  // AMBIGUOUS! Which age? Dog's Animal::age or Cat's Animal::age?
```

**The Solution: Virtual Inheritance**

```cpp
class Animal { 
public:
    int age; 
    Animal(int a) : age(a) {}
};

class Dog : virtual public Animal {   // virtual inheritance
public:
    Dog(int a) : Animal(a) {}
};

class Cat : virtual public Animal {   // virtual inheritance
public:
    Cat(int a) : Animal(a) {}
};

class CatDog : public Dog, public Cat {
public:
    // With virtual inheritance: ONLY ONE Animal sub-object exists
    // The MOST DERIVED class must construct the virtual base:
    CatDog(int a) : Animal(a), Dog(a), Cat(a) {}
};

CatDog cd(3);
cd.age;  // Unambiguous! Only one Animal::age exists
```

**Key rules of virtual inheritance:**
- The most-derived class is responsible for constructing the virtual base
- Only ONE shared instance of the virtual base exists
- Adds a small overhead (vptr for virtual base offset)
- Use only when multiple inheritance actually creates ambiguity

---

## 7. Inheritance vs Composition — When to Use Which

```
┌───────────────────────────────────────────────────────────────────┐
│ USE INHERITANCE when:              │ USE COMPOSITION when:         │
├───────────────────────────────────────────────────────────────────┤
│ True IS-A relationship             │ HAS-A relationship           │
│ "Dog IS-A Animal" (always, forever)│ "Car HAS-A Engine"          │
│ Need polymorphism (virtual calls)  │ Want to reuse without IS-A  │
│ Relationship won't change          │ Relationship might change    │
│ LSP holds (substitutable)          │ Base class is implementation │
│                                    │ detail, not a "kind of"     │
└───────────────────────────────────────────────────────────────────┘

THE LITMUS TEST (Liskov Substitution):
  "Can I use a Derived EVERYWHERE a Base is expected, without breaking logic?"
  If YES → inheritance is appropriate
  If NO  → use composition instead

CLASSIC MISTAKE:
  class Stack : public Vector { ... };  // Stack IS-A Vector? NO!
  // Vectors allow insert-at-middle. Stacks don't.
  // This violates LSP. Use composition: Stack HAS-A Vector.
```

---

## 8. `final` Keyword — Preventing Further Inheritance

```cpp
class Base final { };   // NO class can inherit from Base

class Parent { 
    virtual void foo() final;  // NO derived class can override foo()
};

// Use when:
// - You want to guarantee no one messes with your class's behavior
// - Performance: compiler can devirtualize calls to final methods
```

---

## 9. Object Slicing — A Common Bug

```cpp
class Base {
public:
    int x = 1;
    virtual void show() { cout << "Base: " << x << "\n"; }
};

class Derived : public Base {
public:
    int y = 2;
    void show() override { cout << "Derived: " << x << ", " << y << "\n"; }
};

Derived d;
Base b = d;    // OBJECT SLICING! Derived part (y) is chopped off!
b.show();      // prints "Base: 1" — NOT "Derived: 1, 2"

// FIX: Use pointers or references for polymorphism:
Base* ptr = &d;
ptr->show();   // prints "Derived: 1, 2" ✓
```

**Rule:** Always use pointers/references (usually `Base*` or `Base&`) when working with polymorphic hierarchies. Never copy derived objects into base variables.

---

## 10. Common Interview Questions

| Question | Key Point |
|---|---|
| Types of inheritance in C++? | Single, multi-level, hierarchical, multiple, hybrid |
| What is the diamond problem? | Two copies of grandparent in multiple inheritance |
| How to solve diamond problem? | Virtual inheritance → single shared base |
| Order of construction? | Base → Members → Derived |
| Order of destruction? | Derived → Members → Base (reverse) |
| What is object slicing? | Derived data lost when copied into base by value |
| When to use inheritance vs composition? | IS-A = inheritance, HAS-A = composition |
| What is the `override` keyword? | Compiler check that method actually overrides a virtual |
| Can constructors be inherited? | Not directly (C++11 `using Base::Base;` imports them) |
| What is `final`? | Prevents further inheritance or override |

---

## Related Topics

- [Polymorphism](./Polymorphism.md) — virtual functions, runtime dispatch (requires inheritance)
- [Virtual Functions & VTable](./Virtual_Functions_VTable.md) — how override dispatch works internally
- [Abstraction](./Abstraction.md) — pure virtual functions, abstract base classes
- [Association, Composition & Aggregation](./Association_Composition_Aggregation.md) — the ALTERNATIVE to inheritance
- [Design Principles](./Design_Principles.md) — Liskov Substitution, Composition over Inheritance
