# Single Responsibility Principle (SRP) — One Class, One Reason to Change

> **Goal:** Understand why a class should have exactly one reason to change, how to spot violations, and how to split god classes into cohesive units. SRP is the foundation — get class boundaries wrong, and every other principle becomes harder to apply.

---

## 0. What Is This & Why Should You Care?

**Definition (Uncle Bob):** *"A class should have only one reason to change."* A "reason to change" maps to a **stakeholder / actor** — a person or role who would ask for that behavior to be different.

The naive reading is "a class should do one thing." That's misleading. The real test is: **how many different actors could demand a change to this class?** If your `Employee` class has business logic the accountants care about, formatting the operations team cares about, and persistence the DBAs care about, that's THREE reasons to change — three groups can break each other.

**🔑 Hook:** *"Gather things that change for the same reason; separate things that change for different reasons."*

**Why it matters:**

1. **No accidental breakage** — when accountants ask to change tax math, you won't risk breaking the SQL the DBAs depend on.
2. **Easier testing** — small focused classes need few mocks.
3. **Reuse** — a pure `TaxCalculator` is reusable; a `God-Employee` is not.
4. **Fewer merge conflicts** — different teams touch different files.

**When you'll use it:** Every class. Especially watch service classes, `Manager`, `Util`, `Helper`, and anything ending in `*Processor` — these attract responsibilities like magnets.

---

## 1. The Smell — A God Class

```
┌──────────────────────────────────────────────┐
│              class Employee                    │
│  ──────────────────────────────────────────   │
│  + calculatePay()   ← Accounting wants changes │  reason 1
│  + saveToDB()       ← DBA wants changes         │  reason 2
│  + generateReport() ← Ops wants changes         │  reason 3
│  + sendEmail()      ← Comms wants changes        │  reason 4
└──────────────────────────────────────────────┘
            ☠ 4 actors → 4 reasons → fragile
```

The classic disaster: two managers ask for changes to two methods, both touch a shared private helper, and one team breaks the other's feature. SRP prevents this **collision**.

---

## 2. Violation in Code

```cpp
// ❌ BAD: Employee mixes business logic, persistence, and reporting
class Employee {
    std::string name;
    double hours, rate;
public:
    double calculatePay() { return hours * rate; }       // accounting rule
    void saveToDatabase() { /* SQL insert */ }            // DB concern
    std::string generateReport() { /* HTML/CSV */ return ""; } // ops concern
};
```

If finance changes overtime rules and ops changes report format, both edit `Employee`. They share fields, risk regressions, and the class can never be reused without dragging the DB along.

---

## 3. The Fix — Split by Actor

```cpp
// ✅ GOOD: one responsibility per class, glued by a coordinator
class Employee {                 // pure data
    std::string name; double hours, rate;
public: /* getters */ double getHours() const; double getRate() const;
};

class PayCalculator {            // accounting's reason to change
public:
    double calculate(const Employee& e) { return e.getHours() * e.getRate(); }
};

class EmployeeRepository {       // DBA's reason to change
public:
    void save(const Employee& e) { /* SQL */ }
};

class EmployeeReporter {         // ops' reason to change
public:
    std::string report(const Employee& e) { /* format */ return ""; }
};
```

Now each stakeholder owns one file. Changing the report format cannot break payroll.

---

## 4. Before vs After

```mermaid
classDiagram
    class GodEmployee {
        +calculatePay()
        +saveToDB()
        +report()
    }
    note for GodEmployee "3 actors → fragile"

    class Employee
    class PayCalculator
    class EmployeeRepository
    class EmployeeReporter
    PayCalculator ..> Employee
    EmployeeRepository ..> Employee
    EmployeeReporter ..> Employee
```
**Reading the diagram.** The diagram contrasts *before* and *after*. The lone `GodEmployee` box stuffs three unrelated jobs (`calculatePay`, `saveToDB`, `report`) into one class — the `note` warns that three different *actors* (finance, DBA, reporting) now all have reasons to edit it, so a change for one can break the others. Below, the **same work is split** into focused classes, each connected to a plain data `Employee` by a **dashed** `..>` (dependency, "operates on"): `PayCalculator`, `EmployeeRepository`, `EmployeeReporter`. Read the fan of dashed arrows as "many small single-purpose classes share one data object" — each can now change independently. One responsibility per box = one reason to change per box.

---

## 5. How to Spot Violations

- "**And**" in a class description: *"handles users AND sends emails"* → two responsibilities.
- Methods grouped into clusters that never call each other.
- Class names like `Manager`, `Util`, `Processor`, `Handler` with 20+ methods.
- Imports from unrelated domains (SQL + HTML + crypto in one file).
- High test setup: many mocks to test one method.

## 6. Don't Over-Split

SRP is balance, not "one method per class." Splitting `Employee` into 50 micro-classes creates *navigation hell*. Cohesion is the counterweight: keep things that change **together** together. Ask "who asks for changes?" — group by actor, not by individual function.

---

## 7. Interview Questions

1. **Refactor:** Given an `Invoice` class that computes totals, prints PDFs, and emails customers — split it and justify each boundary. *(Answer: `Invoice` data, `InvoiceCalculator`, `InvoicePrinter`, `InvoiceMailer`.)*
2. **Conceptual:** "A class does one thing" is wrong — restate SRP correctly. *(Reason to change / actor, not literal single task.)*
3. **Trade-off:** When does splitting hurt? *(Over-fragmentation, low cohesion, indirection cost.)*

## ✅ Takeaways
- One class = one actor = one reason to change.
- Smell: god class, "and" in description, mixed imports.
- Balance with cohesion — group by who-changes-it.

➡ Next: [Open/Closed Principle](./02_Open_Closed.md)
