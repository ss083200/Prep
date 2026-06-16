# Polymorphism — One Interface, Many Forms

> **Goal:** Understand polymorphism — writing code that works with objects of different types through a unified interface. Master both compile-time (overloading, templates) and runtime (virtual functions) polymorphism, and know when to use each.

---

## 0. What Is This & Why Should You Care?

**What is Polymorphism?**

Polymorphism (Greek: "many forms") means the SAME code can behave DIFFERENTLY depending on what type of object it's working with. You write ONE function that accepts a "Shape", and it automatically does the right thing whether the shape is a Circle, Rectangle, or Triangle — without any if/else chain checking types.

Real-world analogy: A universal remote's "Play" button works on any device — TV, Blu-ray, streaming box. The button (interface) is the same, but the BEHAVIOR (what plays) depends on the device (type). That's polymorphism.

**Why does this matter?**

1. **Write EXTENSIBLE code:** Add new types WITHOUT modifying existing code. Have 5 shapes and need a 6th? Just add a new class. NO changes to drawing code, area calculation code, etc. This is the Open/Closed Principle in action.

2. **Eliminate type-checking if/else chains:** Without polymorphism, you'd write `if (type == CIRCLE) ... else if (type == RECT) ...` everywhere. With polymorphism, you just call `shape->draw()` and the right version runs automatically.

3. **Design patterns REQUIRE it:** Strategy, Observer, Factory, State, Template Method — virtually every design pattern depends on polymorphism. You cannot do LLD without it.

4. **Frameworks and libraries use it:** You extend frameworks by overriding virtual methods. The framework calls YOUR code through base class pointers.

**When will you use this?**

- **Compile-time polymorphism:** Function/operator overloading (same name, different params), templates
- **Runtime polymorphism:** Virtual functions — when the actual type is only known at RUNTIME (e.g., processing a list of shapes, handling user-selected payment methods)
- **LLD interviews:** Every design uses polymorphism (payment processors, notification channels, vehicle types, etc.)
- **Strategy pattern:** Swap algorithms at runtime via polymorphic interface
- **Plugin architectures:** Load new behavior without recompiling

---

## 1. Two Types of Polymorphism

```
┌────────────────────────────────────────────────────────────────────┐
│                      POLYMORPHISM                                    │
├──────────────────────────────────┬─────────────────────────────────┤
│   COMPILE-TIME (Static)          │   RUNTIME (Dynamic)             │
│   Resolved by compiler           │   Resolved at execution         │
│                                  │                                  │
│   • Function overloading         │   • Virtual functions            │
│   • Operator overloading         │   • Function overriding          │
│   • Templates                    │   • Base pointer → derived obj   │
│                                  │                                  │
│   FASTER (no overhead)           │   FLEXIBLE (works with unknown  │
│   But: types fixed at compile    │   types at runtime)             │
└──────────────────────────────────┴─────────────────────────────────┘
```

---

## 2. Compile-Time Polymorphism — Function Overloading

Same function name, different parameter lists. The compiler picks the right version based on arguments.

```cpp
class Printer {
public:
    void print(int x)       { cout << "Integer: " << x << "\n"; }
    void print(double x)    { cout << "Double: " << x << "\n"; }
    void print(string x)    { cout << "String: " << x << "\n"; }
    void print(int x, int y){ cout << "Point: (" << x << "," << y << ")\n"; }
};

Printer p;
p.print(42);        // calls print(int)
p.print(3.14);      // calls print(double)
p.print("hello");   // calls print(string)
p.print(1, 2);      // calls print(int, int)
```

**Overloading resolution rules:**
1. Exact match (best)
2. Promotion (char→int, float→double)
3. Standard conversion (int→double)
4. User-defined conversion (constructors, conversion operators)
5. Ambiguous → compile error

**What you CANNOT overload on:**
- Return type alone (ambiguous to compiler)
- `const` on a passed-by-value parameter

---

## 3. Compile-Time Polymorphism — Templates

Templates let you write ONE function/class that works with ANY type — the compiler generates type-specific versions.

```cpp
// Function template — works with any type that supports <
template<typename T>
T maxOf(T a, T b) {
    return (a > b) ? a : b;
}

maxOf(3, 5);           // compiler generates maxOf<int>
maxOf(3.14, 2.71);     // compiler generates maxOf<double>
maxOf(string("abc"), string("xyz"));  // maxOf<string>

// Class template
template<typename T>
class Stack {
    vector<T> data;
public:
    void push(T val) { data.push_back(val); }
    T pop() { T v = data.back(); data.pop_back(); return v; }
};

Stack<int> intStack;
Stack<string> strStack;
```

---

## 4. Runtime Polymorphism — Virtual Functions

This is the BIG one. A base class pointer/reference calls the DERIVED class's version of a method — decided at RUNTIME based on the actual object type.

```cpp
class Shape {
public:
    virtual double area() const = 0;      // pure virtual
    virtual void draw() const = 0;        // pure virtual
    virtual ~Shape() {}                   // virtual destructor (ESSENTIAL!)
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    double area() const override { return 3.14159 * radius * radius; }
    void draw() const override { cout << "Drawing circle (r=" << radius << ")\n"; }
};

class Rectangle : public Shape {
    double w, h;
public:
    Rectangle(double w, double h) : w(w), h(h) {}
    double area() const override { return w * h; }
    void draw() const override { cout << "Drawing rect (" << w << "x" << h << ")\n"; }
};
```

**The magic — using through base pointer:**

```cpp
void renderAll(const vector<Shape*>& shapes) {
    for (Shape* s : shapes) {
        s->draw();    // calls Circle::draw() or Rectangle::draw()
        cout << "Area: " << s->area() << "\n";
    }
    // This function NEVER needs to change when you add new shapes!
}

// Usage:
vector<Shape*> shapes;
shapes.push_back(new Circle(5));
shapes.push_back(new Rectangle(3, 4));
shapes.push_back(new Circle(2));

renderAll(shapes);  // each shape draws itself correctly
```

```
WITHOUT polymorphism (TERRIBLE):           WITH polymorphism (ELEGANT):
                                           
void render(Shape* s) {                    void render(Shape* s) {
  if (s->type == CIRCLE)                       s->draw();  // ONE LINE!
    drawCircle(s);                         }
  else if (s->type == RECT)                
    drawRect(s);                           // Add Triangle? Just:
  else if (s->type == TRI)                 // class Triangle : public Shape
    drawTri(s);                            // { void draw() override {...} };
  // Add new shape? EDIT THIS!             // NO changes to render()!
}
```

---

## 5. Virtual vs Non-Virtual — The Critical Difference

```cpp
class Base {
public:
    void nonVirtual() { cout << "Base::nonVirtual\n"; }
    virtual void isVirtual() { cout << "Base::isVirtual\n"; }
};

class Derived : public Base {
public:
    void nonVirtual() { cout << "Derived::nonVirtual\n"; }  // HIDES, not overrides
    void isVirtual() override { cout << "Derived::isVirtual\n"; }
};

Derived d;
Base* ptr = &d;

ptr->nonVirtual();  // "Base::nonVirtual"    ← calls Base version (static binding)
ptr->isVirtual();   // "Derived::isVirtual"  ← calls Derived version (dynamic binding)
```

**Rule:** If a method MIGHT be overridden by derived classes, make it `virtual`. Otherwise, calling through a base pointer will ignore the derived version.

---

## 6. Pure Virtual Functions & Abstract Classes

A **pure virtual function** has no implementation in the base class — derived classes MUST provide one.

A class with at least one pure virtual function is **abstract** — you CANNOT create objects of it.

```cpp
class Shape {  // ABSTRACT — can't instantiate
public:
    virtual double area() const = 0;  // = 0 makes it pure virtual
    virtual void draw() const = 0;
    
    // Can still have non-pure virtual methods with default implementation:
    virtual string color() const { return "black"; }
    
    virtual ~Shape() {}
};

// Shape s;           ← ERROR! Cannot instantiate abstract class
// Shape* p = new Circle(5);  ← OK! Pointer to abstract type is fine
```

**Abstract class = Interface contract.** It says "any Shape MUST be able to compute area() and draw()." It doesn't say HOW — that's up to each derived class.

---

## 7. Overriding vs Overloading vs Hiding

```
┌──────────────────────────────────────────────────────────────────────┐
│ CONCEPT        │ WHAT                        │ WHEN                  │
├──────────────────────────────────────────────────────────────────────┤
│ Overloading    │ Same name, different params │ Same class            │
│                │ Compile-time resolution     │ (or free functions)   │
│                │                             │                       │
│ Overriding     │ Same name AND same params   │ Derived class         │
│                │ Runtime resolution          │ Base method is virtual │
│                │ Use `override` keyword      │                       │
│                │                             │                       │
│ Hiding         │ Same name in derived        │ Base method NOT virtual│
│ (Name hiding)  │ Base version inaccessible   │ Usually a BUG!        │
│                │ through derived             │ Use `using Base::foo` │
└──────────────────────────────────────────────────────────────────────┘
```

```cpp
class Base {
public:
    virtual void foo(int x) { cout << "Base::foo(int)\n"; }
    void bar(int x) { cout << "Base::bar(int)\n"; }  // NOT virtual
};

class Derived : public Base {
public:
    void foo(int x) override { cout << "Derived::foo(int)\n"; }  // overriding ✓
    void bar(int x) { cout << "Derived::bar(int)\n"; }  // HIDING (not override!)
};

Base* p = new Derived;
p->foo(1);   // "Derived::foo(int)"  — override works (virtual)
p->bar(1);   // "Base::bar(int)"     — hiding: base version called through base ptr
```

---

## 8. Covariant Return Types

A derived class can return a MORE SPECIFIC type than the base:

```cpp
class Base {
public:
    virtual Base* clone() const { return new Base(*this); }
};

class Derived : public Base {
public:
    Derived* clone() const override { return new Derived(*this); }
    //  ^^^^^^^ more specific return type — allowed! (covariant)
};
```

---

## 9. Real-World Example — Payment System (LLD Style)

```cpp
// Abstract base — defines the contract
class PaymentProcessor {
public:
    virtual bool processPayment(double amount) = 0;
    virtual bool refund(double amount) = 0;
    virtual string getName() const = 0;
    virtual ~PaymentProcessor() {}
};

// Concrete implementations
class CreditCardProcessor : public PaymentProcessor {
    string cardNumber;
public:
    CreditCardProcessor(string card) : cardNumber(card) {}
    bool processPayment(double amount) override {
        // connect to card network, charge card...
        cout << "Charged $" << amount << " to card " << cardNumber << "\n";
        return true;
    }
    bool refund(double amount) override { /* ... */ return true; }
    string getName() const override { return "Credit Card"; }
};

class UPIProcessor : public PaymentProcessor {
    string upiId;
public:
    UPIProcessor(string id) : upiId(id) {}
    bool processPayment(double amount) override {
        cout << "UPI payment of $" << amount << " from " << upiId << "\n";
        return true;
    }
    bool refund(double amount) override { /* ... */ return true; }
    string getName() const override { return "UPI"; }
};

// CLIENT CODE — works with ANY payment type, now and in future
void checkout(PaymentProcessor* processor, double amount) {
    cout << "Processing via " << processor->getName() << "...\n";
    if (processor->processPayment(amount))
        cout << "Payment successful!\n";
}

// Adding PayPal, Crypto, etc. requires ZERO changes to checkout()
```

---

## 10. Common Interview Questions

| Question | Key Point |
|---|---|
| What is polymorphism? | Same interface, different behaviors based on type |
| Compile-time vs runtime polymorphism? | Overloading/templates vs virtual functions |
| What is a virtual function? | Enables dynamic dispatch through base pointer |
| What is a pure virtual function? | `= 0`, no implementation, makes class abstract |
| Can constructor be virtual? | NO (object type unknown during construction) |
| Can destructor be virtual? | YES and it MUST be for polymorphic base classes |
| What is the `override` keyword? | Compiler-checked promise that you're overriding |
| What is object slicing? | Derived data lost when assigned to base by value |
| Difference between overloading and overriding? | Overloading = same class, different params. Overriding = derived class, same signature + virtual |
| Why use virtual functions instead of if/else? | Open/Closed Principle — extensible without modification |

---

## Related Topics

- [Inheritance](./Inheritance.md) — prerequisite for runtime polymorphism
- [Virtual Functions & VTable](./Virtual_Functions_VTable.md) — HOW virtual dispatch works internally
- [Abstraction](./Abstraction.md) — pure virtual functions as interfaces
- [Operator Overloading](./Operator_Overloading.md) — compile-time polymorphism for operators
