# Interface Segregation Principle (ISP) — No Fat Interfaces

> **Goal:** Keep interfaces small and client-specific. No class should be forced to implement methods it doesn't use. ISP is SRP applied to interfaces, and it prevents the "implement-then-throw" anti-pattern.

---

## 0. What Is This & Why Should You Care?

**Definition:** *"Clients should not be forced to depend on methods they do not use."* Many small, focused interfaces beat one large general-purpose one.

**🔑 Hook:** *"Many slim contracts > one fat contract."* If implementing an interface forces empty/throwing methods, it's too fat.

**Why:** Fat interfaces couple unrelated clients. Change one method, recompile everyone. Implementers fake unused methods, hiding bugs.

---

## 1. The Smell — Fat Interface

```cpp
// ❌ One mega-interface; SimplePrinter forced to fake fax/scan
struct IMachine { virtual void print()=0; virtual void scan()=0; virtual void fax()=0; };
class SimplePrinter : public IMachine {
public: void print() override {}
    void scan() override { throw std::logic_error("no"); } // ☠ forced
    void fax()  override { throw std::logic_error("no"); } // ☠ forced
};
```

## 2. The Fix — Split by Role

```cpp
struct IPrinter { virtual void print()=0; };
struct IScanner { virtual void scan()=0; };
struct IFax     { virtual void fax()=0; };
class SimplePrinter : public IPrinter { public: void print() override {} };
class AllInOne : public IPrinter, public IScanner, public IFax { /* all 3 */ };
```

```mermaid
classDiagram
    class IPrinter { print() }
    class IScanner { scan() }
    class IFax { fax() }
    IPrinter <|.. SimplePrinter
    IPrinter <|.. AllInOne
    IScanner <|.. AllInOne
    IFax <|.. AllInOne
```
**Reading the diagram.** `<|..` (dashed inheritance) = "implements this interface." Read each box by *how many arrows it receives*. `SimplePrinter` implements **only** `IPrinter` — it isn't forced to provide `scan()` or `fax()` it can't do. `AllInOne` implements **all three** small interfaces because it genuinely can print, scan, and fax. The point is what's *absent*: there is no single fat `IMachine{ print; scan; fax }` that would compel `SimplePrinter` to stub out methods it doesn't support. Many **small, role-specific interfaces** let each client depend on exactly what it uses — that's Interface Segregation.

`SimplePrinter` depends only on what it uses. ISP and LSP team up: no throwing stubs.

## 3. Interview Questions
1. Refactor a `Worker{ work(); eat(); }` so a `Robot` need not `eat()`. *(Split IWorkable/IFeedable.)*
2. How does ISP relate to SRP? *(SRP for interfaces; one role per contract.)*

## ✅ Takeaways
- Split fat interfaces by client role. Smell: throwing/empty overrides.

➡ Next: [Dependency Inversion Principle](./05_Dependency_Inversion.md)
