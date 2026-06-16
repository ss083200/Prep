# Operator Overloading — Custom Operators for Custom Types

> **Goal:** Understand how to make C++ operators (+, -, ==, <<, [], etc.) work with YOUR classes. Know which operators can be overloaded, the rules for member vs non-member overloading, and common patterns used in real code.

---

## 0. What Is This & Why Should You Care?

**What is Operator Overloading?**

Operator overloading lets you define what `+`, `-`, `==`, `<`, `<<`, `[]`, `()` etc. mean for YOUR custom types. When you write `a + b` where `a` and `b` are your `Vector2D` objects, operator overloading makes that "just work" by calling a function you define.

The compiler sees `a + b` and translates it to `a.operator+(b)` (or `operator+(a, b)` for non-member). You provide the function, and now your type works naturally with that operator.

**Why does this matter?**

1. **Natural syntax:** `vec1 + vec2` is much more readable than `vec1.add(vec2)`. Math-heavy code (geometry, linear algebra, complex numbers) becomes clean.

2. **STL compatibility:** The STL expects operators to work. `std::sort` needs `operator<`. `std::map` needs `operator<`. `std::unordered_map` needs `operator==` and a hash. Without overloading, your types can't use the STL properly.

3. **Stream I/O:** `cout << myObj` requires `operator<<` overloading. Every debuggable class should have this.

4. **Smart pointers & iterators:** `operator*`, `operator->`, `operator++` are what make smart pointers and iterators behave like raw pointers.

**When will you use this?**

- **Mathematical types:** Complex numbers, vectors, matrices, fractions
- **Comparison:** Sorting custom objects, using them as map keys
- **Stream output:** Printing objects with `cout << obj`
- **Container access:** `operator[]` for custom array/map types
- **Function objects (functors):** `operator()` for callable objects
- **Iterator design:** `++`, `*`, `->`, `==` for custom iterators

---

## 1. Syntax — Member vs Non-Member

```cpp
class Vector2D {
    double x, y;
public:
    Vector2D(double x = 0, double y = 0) : x(x), y(y) {}
    
    // MEMBER operator: left operand = *this
    Vector2D operator+(const Vector2D& rhs) const {
        return Vector2D(x + rhs.x, y + rhs.y);
    }
    // a + b → a.operator+(b)
    
    // NON-MEMBER (friend): both operands are parameters
    friend ostream& operator<<(ostream& os, const Vector2D& v) {
        return os << "(" << v.x << ", " << v.y << ")";
    }
    // cout << v → operator<<(cout, v)
};
```

**When to use member vs non-member:**

```
┌──────────────────────────────────────────────────────────────────────┐
│ USE MEMBER WHEN:                   │ USE NON-MEMBER (friend) WHEN:   │
├──────────────────────────────────────────────────────────────────────┤
│ Left operand is YOUR type          │ Left operand is NOT your type   │
│ Modifies *this (+=, -=, ++, etc.) │ Symmetric operators (+, -, ==)  │
│ Assignment (=)                     │ Stream operators (<<, >>)       │
│ Subscript ([]), function call (()) │ Implicit conversion on left arg │
│ Arrow (->), dereference (*)       │                                  │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. Arithmetic Operators

```cpp
class Fraction {
    int num, den;
    void reduce() { int g = __gcd(abs(num), abs(den)); num /= g; den /= g; }
public:
    Fraction(int n = 0, int d = 1) : num(n), den(d) { reduce(); }
    
    // Compound assignment (modifies *this) — MEMBER
    Fraction& operator+=(const Fraction& rhs) {
        num = num * rhs.den + rhs.num * den;
        den = den * rhs.den;
        reduce();
        return *this;
    }
    
    // Binary addition — NON-MEMBER, implemented via +=
    friend Fraction operator+(Fraction lhs, const Fraction& rhs) {
        lhs += rhs;  // reuse += implementation
        return lhs;
    }
    
    // Unary minus
    Fraction operator-() const { return Fraction(-num, den); }
    
    // Multiplication
    Fraction& operator*=(const Fraction& rhs) {
        num *= rhs.num;
        den *= rhs.den;
        reduce();
        return *this;
    }
    friend Fraction operator*(Fraction lhs, const Fraction& rhs) {
        lhs *= rhs;
        return lhs;
    }
    
    friend ostream& operator<<(ostream& os, const Fraction& f) {
        return os << f.num << "/" << f.den;
    }
};

Fraction a(1, 2), b(1, 3);
cout << a + b << "\n";    // "5/6"
cout << a * b << "\n";    // "1/6"
cout << -a << "\n";       // "-1/2"
```

**Pattern:** Implement `+=` first (member), then implement `+` as non-member using `+=`. Same for `-=`/`-`, `*=`/`*`, etc.

---

## 3. Comparison Operators

```cpp
class Student {
    string name;
    double gpa;
public:
    Student(string n, double g) : name(n), gpa(g) {}
    
    // C++20: spaceship operator does ALL comparisons!
    auto operator<=>(const Student& other) const {
        return gpa <=> other.gpa;
    }
    bool operator==(const Student& other) const {
        return name == other.name && gpa == other.gpa;
    }
    
    // Pre-C++20: define each manually
    bool operator<(const Student& rhs) const { return gpa < rhs.gpa; }
    bool operator>(const Student& rhs) const { return rhs < *this; }
    bool operator<=(const Student& rhs) const { return !(rhs < *this); }
    bool operator>=(const Student& rhs) const { return !(*this < rhs); }
    // bool operator==(const Student& rhs) const { ... }
    // bool operator!=(const Student& rhs) const { return !(*this == rhs); }
};

vector<Student> students = {{"Alice", 3.8}, {"Bob", 3.5}, {"Carol", 3.9}};
sort(students.begin(), students.end());  // uses operator<
// Now sorted by GPA: Bob(3.5), Alice(3.8), Carol(3.9)
```

---

## 4. Stream Operators (<< and >>)

```cpp
class Point {
    double x, y;
public:
    Point(double x = 0, double y = 0) : x(x), y(y) {}
    
    // Output: cout << p
    friend ostream& operator<<(ostream& os, const Point& p) {
        return os << "(" << p.x << ", " << p.y << ")";
    }
    
    // Input: cin >> p
    friend istream& operator>>(istream& is, Point& p) {
        return is >> p.x >> p.y;
    }
};

Point p(3, 4);
cout << "Point: " << p << "\n";  // "Point: (3, 4)"
```

**Must be non-member (friend):** Because left operand is `ostream`/`istream`, not your type.

---

## 5. Subscript Operator []

```cpp
class DynamicArray {
    int* data;
    size_t sz;
public:
    DynamicArray(size_t n) : data(new int[n]()), sz(n) {}
    ~DynamicArray() { delete[] data; }
    
    // Non-const version (read + write)
    int& operator[](size_t idx) {
        if (idx >= sz) throw out_of_range("Index out of bounds");
        return data[idx];
    }
    
    // Const version (read-only)
    const int& operator[](size_t idx) const {
        if (idx >= sz) throw out_of_range("Index out of bounds");
        return data[idx];
    }
    
    size_t size() const { return sz; }
};

DynamicArray arr(5);
arr[0] = 42;          // calls non-const version (write)
cout << arr[0] << "\n"; // calls appropriate version (read)
```

---

## 6. Function Call Operator () — Functors

Objects that behave like functions. Used heavily with STL algorithms.

```cpp
// Functor: object that can be "called" like a function
class Multiplier {
    int factor;
public:
    Multiplier(int f) : factor(f) {}
    int operator()(int x) const { return x * factor; }
};

Multiplier triple(3);
cout << triple(5) << "\n";  // 15 — looks like a function call!
cout << triple(7) << "\n";  // 21

// Used with STL:
vector<int> v = {1, 2, 3, 4, 5};
transform(v.begin(), v.end(), v.begin(), Multiplier(10));
// v = {10, 20, 30, 40, 50}

// Custom comparator for sort:
class CompareByLength {
public:
    bool operator()(const string& a, const string& b) const {
        return a.length() < b.length();
    }
};
vector<string> words = {"hello", "hi", "hey"};
sort(words.begin(), words.end(), CompareByLength());
```

---

## 7. Increment/Decrement (++ and --)

```cpp
class Counter {
    int value;
public:
    Counter(int v = 0) : value(v) {}
    
    // PREFIX: ++c (increment, return new value)
    Counter& operator++() {
        ++value;
        return *this;
    }
    
    // POSTFIX: c++ (return old value, then increment)
    Counter operator++(int) {   // dummy int parameter distinguishes postfix
        Counter old = *this;
        ++value;
        return old;
    }
    
    friend ostream& operator<<(ostream& os, const Counter& c) {
        return os << c.value;
    }
};

Counter c(5);
cout << ++c << "\n";   // 6 (prefix: increment first)
cout << c++ << "\n";   // 6 (postfix: return old value)
cout << c << "\n";     // 7 (was incremented by postfix)
```

**Prefer prefix `++c`** — postfix creates a copy (slightly slower).

---

## 8. Assignment Operator

```cpp
class String {
    char* data;
    size_t len;
public:
    String(const char* s = "") {
        len = strlen(s);
        data = new char[len + 1];
        strcpy(data, s);
    }
    
    // Copy assignment — handle self-assignment!
    String& operator=(const String& rhs) {
        if (this != &rhs) {  // self-assignment check
            delete[] data;    // free old
            len = rhs.len;
            data = new char[len + 1];
            strcpy(data, rhs.data);
        }
        return *this;
    }
    
    // Move assignment
    String& operator=(String&& rhs) noexcept {
        if (this != &rhs) {
            delete[] data;
            data = rhs.data;
            len = rhs.len;
            rhs.data = nullptr;
            rhs.len = 0;
        }
        return *this;
    }
    
    ~String() { delete[] data; }
};
```

---

## 9. Conversion Operators

```cpp
class Fraction {
    int num, den;
public:
    Fraction(int n, int d) : num(n), den(d) {}
    
    // Implicit conversion to double
    operator double() const { return (double)num / den; }
    
    // Explicit conversion to bool (prevents accidental use in arithmetic)
    explicit operator bool() const { return num != 0; }
};

Fraction f(3, 4);
double d = f;          // 0.75 (implicit conversion)
if (f) { /* ... */ }   // works (explicit bool in boolean context)
// int x = f;          // ERROR if marked explicit
```

---

## 10. Rules & Restrictions

```
CANNOT overload:     ::  .  .*  ?:  sizeof  typeid

MUST be members:     =  []  ()  ->  (type)

CANNOT change:       • Precedence
                     • Associativity
                     • Number of operands (binary stays binary)

SHOULD follow:       • If you overload ==, also overload !=
                     • If you overload <, also overload >, <=, >=
                     • Implement + via +=, - via -=, etc.
                     • Don't overload && || , (breaks short-circuit)
```

---

## 11. Common Interview Questions

| Question | Key Point |
|---|---|
| What is operator overloading? | Giving custom meaning to operators for user types |
| Which operators can't be overloaded? | `::`, `.`, `.*`, `?:`, `sizeof`, `typeid` |
| Member vs non-member? | Member: left operand is *this. Non-member: when left operand is other type |
| Why is << a friend? | Left operand is ostream, not our type |
| Prefix vs postfix ++? | Prefix returns reference (&), postfix takes dummy int, returns copy |
| Why check self-assignment in =? | Avoid deleting own data before copying it |
| What is a functor? | Object with operator() — callable like a function |
| Why use explicit conversion? | Prevent accidental implicit conversions |
| C++20 spaceship operator? | `<=>` generates all 6 comparison operators automatically |

---

## Related Topics

- [Polymorphism](./Polymorphism.md) — operator overloading is compile-time polymorphism
- [Memory Management & RAII](./Memory_Management_RAII.md) — Rule of 3/5 and assignment operators
- [Classes & Objects](./Classes_and_Objects.md) — constructors that enable implicit conversion
