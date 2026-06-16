# Encapsulation — Data Hiding & Protection

> **Goal:** Understand encapsulation — bundling data with the methods that operate on it, and restricting direct access to internal state. This is what separates well-designed code from fragile "hope nobody touches my variables" code.

---

## 0. What Is This & Why Should You Care?

**What is Encapsulation?**

Encapsulation means wrapping data (variables) and the code that manipulates it (methods) into a single unit (class), and then **controlling who can access what**. The internal details are HIDDEN — the outside world interacts only through a well-defined public interface.

Think of a TV remote: you press "Volume Up" (public interface). You don't directly solder wires to the speaker circuit (internal implementation). The remote ENCAPSULATES the complexity — you get a simple interface, and the TV manufacturer can change the internals without breaking your experience.

**Why does this matter?**

1. **Protects invariants:** If `age` must be ≥ 0, making it private and providing a setter that validates ensures NOBODY can set `age = -5`. Without encapsulation, any code anywhere could corrupt your object's state.

2. **Reduces coupling:** External code depends only on public methods (the interface), not on how data is stored. You can change internal representation (e.g., store temperature in Kelvin internally, expose in Celsius) without breaking any caller.

3. **Makes debugging easier:** If a bug corrupts `balance`, you only need to check the 3 methods that can modify it — not the entire codebase.

4. **Enables evolution:** You can add logging, validation, caching, or thread-safety to a setter WITHOUT changing any code that calls it.

**When will you use this?**

- **Every class you design** should use encapsulation (private data + public methods)
- **LLD interviews:** Interviewers check if you make data private and expose only necessary operations
- **When data has rules:** "Balance can't go negative", "Name can't be empty", "Status must be one of {ACTIVE, INACTIVE}"
- **When you want to change internals later** without breaking users of your class

---

## 1. The Concept — Information Hiding

```
WITHOUT encapsulation:
┌─────────────────────────────────────────┐
│  class BankAccount {                    │
│  public:                                │
│      double balance;  // anyone can set │
│  };                                      │
│                                          │
│  account.balance = -1000;  // OOPS! 💀  │
│  // No validation, no logging, no rule  │
│  // Any code can corrupt the state      │
└─────────────────────────────────────────┘

WITH encapsulation:
┌─────────────────────────────────────────┐
│  class BankAccount {                    │
│  private:                               │
│      double balance;  // HIDDEN         │
│  public:                                │
│      bool withdraw(double amt) {        │
│          if (amt > balance) return false;│
│          balance -= amt;                │
│          return true;                   │
│      }                                  │
│  };                                      │
│                                          │
│  // Can't set balance directly          │
│  // All changes go through methods      │
│  // Invariants ALWAYS maintained        │
└─────────────────────────────────────────┘
```

---

## 2. Access Modifiers — The Mechanism

C++ provides three access levels to control visibility:

```
┌──────────────────────────────────────────────────────────────────┐
│ MODIFIER    │ Same Class │ Derived Class │ External Code         │
├──────────────────────────────────────────────────────────────────┤
│ private     │     ✓      │      ✗        │       ✗              │
│ protected   │     ✓      │      ✓        │       ✗              │
│ public      │     ✓      │      ✓        │       ✓              │
└──────────────────────────────────────────────────────────────────┘

Usage guidelines:
  private:    Data members (almost always), helper methods
  protected:  Members needed by derived classes (use sparingly)
  public:     The interface — methods the world can call
```

```cpp
class Employee {
private:
    string name;        // only this class can touch
    double salary;      // only this class can touch
    int id;

protected:
    string department;  // derived classes can access

public:
    // The PUBLIC INTERFACE — what the world sees
    Employee(string name, double salary, int id)
        : name(name), salary(salary), id(id) {}
    
    string getName() const { return name; }
    double getSalary() const { return salary; }
    
    bool raiseSalary(double percent) {
        if (percent < 0 || percent > 50) return false;  // validation!
        salary *= (1 + percent / 100);
        return true;
    }
};
```

---

## 3. Getters & Setters — Controlled Access

**Getters** (accessors): return data to the caller.
**Setters** (mutators): allow modification WITH validation.

```cpp
class Temperature {
private:
    double celsius;  // internal representation — could change later!

public:
    // Getter — read access
    double getCelsius() const { return celsius; }
    double getFahrenheit() const { return celsius * 9.0/5.0 + 32; }
    double getKelvin() const { return celsius + 273.15; }
    
    // Setter — write access WITH validation
    void setCelsius(double c) {
        if (c < -273.15) throw invalid_argument("Below absolute zero!");
        celsius = c;
    }
    
    void setFahrenheit(double f) {
        setCelsius((f - 32) * 5.0/9.0);  // reuses validation
    }
};

// BENEFIT: Internal storage is celsius, but user doesn't know/care.
// We could change to Kelvin internally without breaking any caller!
```

**When NOT to use getters/setters:**

```
┌───────────────────────────────────────────────────────────────┐
│ DON'T just blindly add get/set for every field!               │
│                                                               │
│ BAD (pointless encapsulation — same as public):              │
│   private: int x;                                            │
│   public:  int getX() { return x; }                         │
│            void setX(int v) { x = v; }  // no validation!   │
│                                                               │
│ GOOD (meaningful encapsulation):                             │
│   private: int age;                                          │
│   public:  int getAge() { return age; }                     │
│            void setAge(int a) {                             │
│                if (a < 0 || a > 150) throw ...;             │
│                age = a;  // VALIDATED                        │
│            }                                                 │
│                                                               │
│ BEST (behavior-oriented, not data-oriented):                 │
│   Instead of: account.setBalance(account.getBalance() - 50) │
│   Write:      account.withdraw(50)  // encapsulates logic   │
└───────────────────────────────────────────────────────────────┘
```

---

## 4. The `friend` Keyword — Controlled Rule-Breaking

Sometimes another class or function NEEDS access to private members. `friend` grants access without making things public.

```cpp
class Matrix {
private:
    vector<vector<double>> data;
    
    friend Matrix operator*(const Matrix& a, const Matrix& b); // friend function
    friend class MatrixSerializer;  // friend class — full access
    
public:
    // ... public interface ...
};

// This non-member function can access Matrix::data directly
Matrix operator*(const Matrix& a, const Matrix& b) {
    // can access a.data and b.data (private) because it's a friend
}
```

**Friend rules:**
- Friendship is NOT inherited (derived classes don't get friend access)
- Friendship is NOT mutual (A friends B ≠ B friends A)
- Friendship is NOT transitive (A friends B, B friends C ≠ A friends C)
- Use sparingly — every friend is a potential encapsulation violation

---

## 5. `const` Correctness — Enforcing Read-Only Access

Mark methods that don't modify the object as `const`. This is part of encapsulation — it documents and ENFORCES the promise "this operation only reads."

```cpp
class Circle {
    double radius;
public:
    Circle(double r) : radius(r) {}
    
    double getRadius() const { return radius; }        // ✓ doesn't modify
    double area() const { return 3.14159 * radius * radius; }  // ✓
    
    void setRadius(double r) { radius = r; }           // NOT const (modifies)
};

void printInfo(const Circle& c) {
    cout << c.area();       // ✓ area() is const
    // c.setRadius(5);      // ✗ ERROR — c is const, can't call non-const method
}
```

**Why this matters:** When you pass objects by `const&` (which you should for efficiency), you can ONLY call const methods. If you forget to mark getters as const, they become unusable with const references.

---

## 6. Mutable — The Exception to Const

Sometimes a member needs to change even in a const method (e.g., a cache):

```cpp
class Polygon {
    vector<Point> vertices;
    mutable double cachedArea = -1;  // can change even in const methods
    mutable bool areaDirty = true;
    
public:
    double area() const {  // logically const (returns same value)
        if (areaDirty) {
            cachedArea = computeArea();  // modifies mutable member — OK!
            areaDirty = false;
        }
        return cachedArea;
    }
};
```

---

## 7. Encapsulation in Practice — Design Example

```cpp
// A well-encapsulated class
class BankAccount {
private:
    string owner;
    double balance;
    vector<string> transactionLog;
    
    // Private helper — not part of public interface
    void logTransaction(const string& msg) {
        transactionLog.push_back(msg);
    }

public:
    BankAccount(string owner, double initial)
        : owner(owner), balance(initial) {
        if (initial < 0) throw invalid_argument("Initial balance can't be negative");
    }
    
    // Getters (read-only access)
    string getOwner() const { return owner; }
    double getBalance() const { return balance; }
    
    // Operations (behavior, not raw data access)
    bool deposit(double amount) {
        if (amount <= 0) return false;
        balance += amount;
        logTransaction("Deposit: " + to_string(amount));
        return true;
    }
    
    bool withdraw(double amount) {
        if (amount <= 0 || amount > balance) return false;
        balance -= amount;
        logTransaction("Withdraw: " + to_string(amount));
        return true;
    }
    
    bool transfer(BankAccount& to, double amount) {
        if (!withdraw(amount)) return false;
        to.deposit(amount);
        logTransaction("Transfer to " + to.owner + ": " + to_string(amount));
        return true;
    }
};

// NOTICE: No setBalance()! 
// The ONLY way to change balance is through deposit/withdraw/transfer.
// Invariant "balance >= 0" is ALWAYS maintained.
// Logging happens automatically — callers can't forget it.
```

---

## 8. Common Interview Questions

| Question | Key Point |
|---|---|
| What is encapsulation? | Bundling data + methods, hiding internals, controlling access |
| Difference between abstraction and encapsulation? | Abstraction = WHAT to show. Encapsulation = HOW to hide. |
| Why make data members private? | Protect invariants, reduce coupling, enable change |
| What is the friend keyword? | Grants another class/function access to private members |
| Can we achieve encapsulation without getters/setters? | Yes! Expose BEHAVIOR, not data (deposit/withdraw vs setBalance) |
| What is const correctness? | Mark read-only methods const, enforce at compile time |

---

## 9. Pitfalls & Best Practices

```
✓ DO:
  • Make all data members private by default
  • Provide behavior-oriented methods (withdraw, not setBalance)
  • Mark read-only methods as const
  • Validate in setters (don't blindly assign)
  • Return by value or const& from getters (not mutable reference!)
  
✗ DON'T:
  • Make everything public "for convenience"
  • Add get/set for every field mechanically (think about what's needed)
  • Return non-const pointer/reference to private data (breaks encapsulation!)
  • Use friend excessively (prefer public interface)
  • Expose implementation details in the interface
```

---

## Related Topics

- [Classes & Objects](./Classes_and_Objects.md) — the foundation encapsulation builds on
- [Inheritance](./Inheritance.md) — protected access for derived classes
- [Abstraction](./Abstraction.md) — abstraction decides WHAT to show; encapsulation decides HOW to hide
- [Design Principles](./Design_Principles.md) — Law of Demeter, information hiding
