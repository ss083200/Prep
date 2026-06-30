# Splitwise — Tracking Who Owes Whom

> **Goal:** Design an expense-sharing app (Splitwise). The interesting part isn't the UI — it's the **balance model**: when someone pays for a group, how do we record who owes whom, support different split types (equal / exact / percentage), and *minimize the number of transactions* needed to settle up? We clarify → model → choose patterns → code a runnable skeleton → dry run → the debt-simplification curveball. Diagrams and full C++.

---

## 📖 Tiny Glossary (30 seconds)

- **Expense** = one payment by one (or more) person, split among several people.
- **Split** = how an expense is divided: **equal**, **exact** amounts, or **percentage**.
- **Balance** = net amount between two people (positive = they owe you, negative = you owe them).
- **Settle up** = pay off a balance so it returns to zero.

---

# LEVEL 1 — Beginner: clarify before you code

## 1.1 Requirements (say these out loud)

**Functional:**
- Users add expenses: who paid, how much, who shares it, and *how* it splits.
- The system tracks net balances between every pair of users.
- A user can see "I owe X to A" / "B owes me Y."
- Support split types: equal, exact, percentage.

**Non-functional:** adding a new split type shouldn't touch existing code; balances must always stay consistent (sum of all balances = 0).

**The change they'll ask next:** "Add a percentage split." (→ Strategy). "Minimize the number of payments to settle a group." (→ debt-simplification algorithm). "Group expenses."

🔑 **Remember:** *An expense is split by a rule (Strategy); balances are a graph of edges between people.*

---

# LEVEL 2 — Intermediate: entities and the split strategy

## 2.1 Entities
`User`, `Expense`, `SplitStrategy` (Equal/Exact/Percent), `BalanceSheet` (the who-owes-whom ledger).

## 2.2 The core invariant
For any expense, **what the payer laid out = sum of everyone's shares.** And globally, **all balances sum to zero** (every debit has a matching credit). If your numbers ever break that, you have a bug.

```mermaid
classDiagram
    class Expense { +paidBy; +amount; +participants; +split() }
    class SplitStrategy { +computeShares(amount, parts)* }
    class EqualSplit
    class ExactSplit
    class PercentSplit
    class BalanceSheet { +addExpense(e); +show() }
    Expense --> SplitStrategy : uses
    SplitStrategy <|-- EqualSplit
    SplitStrategy <|-- ExactSplit
    SplitStrategy <|-- PercentSplit
    BalanceSheet ..> Expense : records
```
**Reading the diagram.** Two relationships do the heavy lifting. `Expense --> SplitStrategy : uses` (plain arrow) is the **Strategy** seam: an expense delegates *how to divide the amount* to a pluggable rule, and the three `<|--` arrows show `EqualSplit` / `ExactSplit` / `PercentSplit` each *are* a `SplitStrategy`. Add a \"split by shares\" rule later = one new subclass, zero edits to `Expense` (Open/Closed). The `BalanceSheet ..> Expense : records` is a **dashed dependency**: the sheet *consumes* expenses to update who-owes-whom, but doesn't own them. Read the flow as: an `Expense` computes shares via its strategy, then the `BalanceSheet` folds those shares into the running ledger.

## 2.3 Patterns and *why*
| Pattern | Where | Why |
|---------|-------|-----|
| **Strategy** | split calculation | equal/exact/percent vary; new ones are additions (Open/Closed) |
| **Observer** (optional) | notify users of new expense | members get alerts when an expense is added |

---

# LEVEL 3 — Advanced: the runnable skeleton

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <map>

// ---------- Split STRATEGY ----------
struct SplitStrategy {
    // given the total and the participants, return each participant's share (same order)
    virtual std::vector<int> shares(int amount, const std::vector<std::string>& people,
                                    const std::vector<int>& weights) const = 0;
    virtual ~SplitStrategy()=default;
};
struct EqualSplit : SplitStrategy {
    std::vector<int> shares(int amount, const std::vector<std::string>& people,
                            const std::vector<int>&) const override {
        int n = people.size(), each = amount / n;
        std::vector<int> out(n, each);
        out[0] += amount - each*n;                 // give remainder to first (keep sum exact)
        return out;
    }
};
struct PercentSplit : SplitStrategy {
    std::vector<int> shares(int amount, const std::vector<std::string>& people,
                            const std::vector<int>& pct) const override {
        std::vector<int> out;
        for(size_t i=0;i<people.size();i++) out.push_back(amount * pct[i] / 100);
        return out;
    }
};

// ---------- BalanceSheet: net balances between pairs ----------
class BalanceSheet {
    // balance[a][b] = how much a owes b (negative = b owes a)
    std::map<std::string, std::map<std::string,int>> bal;
public:
    void addExpense(const std::string& paidBy, int amount,
                    const std::vector<std::string>& people,
                    const SplitStrategy& strat, const std::vector<int>& weights={}){
        auto sh = strat.shares(amount, people, weights);
        for(size_t i=0;i<people.size();i++){
            const std::string& u = people[i];
            if(u==paidBy) continue;                // payer doesn't owe themselves
            bal[u][paidBy] += sh[i];               // u owes paidBy their share
            bal[paidBy][u] -= sh[i];               // mirror edge
        }
    }
    void show(){
        for(auto& [a, m] : bal)
            for(auto& [b, amt] : m)
                if(amt > 0) std::cout<<a<<" owes "<<b<<": "<<amt<<"\n";
    }
};

int main(){
    BalanceSheet sheet;
    std::vector<std::string> group = {"alice","bob","carol"};

    EqualSplit eq;
    // alice pays 300 dinner, split equally → bob & carol each owe alice 100
    sheet.addExpense("alice", 300, group, eq);

    PercentSplit pct;
    // bob pays 200 cab, alice 50% / bob 30% / carol 20%
    sheet.addExpense("bob", 200, group, pct, {50,30,20});

    std::cout<<"-- balances --\n";
    sheet.show();
}
```
**Output:**
```
-- balances --
carol owes alice: 100
carol owes bob: 40
```
The alice↔bob edges cancel to zero (bob owed alice 100 from dinner; alice owed bob 100 from the cab), so `show()` prints nothing for them — only carol's two debts remain.

---

## Dry run (trace it)
```
Expense 1: alice pays 300, EqualSplit → [100,100,100]
  bob owes alice 100; carol owes alice 100
Expense 2: bob pays 200, PercentSplit{50,30,20} → alice 100, bob 60, carol 40
  alice owes bob 100; carol owes bob 40 (bob's own 60 share ignored)
Net: bob↔alice: bob owed alice 100, now alice owes bob 100 → cancels to 0
     carol owes alice 100, carol owes bob 40
```
Add a new split type (e.g. `ShareSplit` by ratio) → write one `SplitStrategy` subclass; `BalanceSheet` is untouched. That's Open/Closed earning its keep.

## The curveball: debt simplification
"Minimize the number of transactions to settle the group." If A owes B \$10 and B owes C \$10, that's 2 payments — but A could just pay C \$10 directly (1 payment). The algorithm:
1. Compute each person's **net** balance (total owed − total owing).
2. Separate into **creditors** (net +) and **debtors** (net −).
3. Greedily match the biggest debtor to the biggest creditor, settle the min of the two, repeat.

```
net: alice +? , carol -140, bob +? ...   → debtors pay creditors greedily
```
This is a classic greedy/heap problem — mention it; full optimal minimization is NP-hard, greedy is the practical answer.

## How this satisfies SOLID
- **S** — `SplitStrategy` computes shares, `BalanceSheet` stores the ledger, `Expense` is data. One job each.
- **O** — add `ExactSplit`/`ShareSplit` → no edit to `BalanceSheet` (Open/Closed via Strategy).
- **L** — any `SplitStrategy` is substitutable in `addExpense`.
- **I** — `SplitStrategy` is a one-method interface.
- **D** — `BalanceSheet` depends on the `SplitStrategy` abstraction.

## Pitfalls & interview curveballs
- **Rounding**: \$100 / 3 = 33.33 — don't lose a cent; assign the remainder deterministically (here, to the first person). Sum of shares **must** equal the total. - **Validation**: exact splits must sum to the amount; percentages must sum to 100 — reject otherwise. - **Consistency**: keep mirrored edges (`a→b` and `b→a`) in sync, or store a single signed edge. - **Concurrency**: simultaneous expenses need the ledger guarded.

## Exercises
1. (beg) add an `ExactSplit` where each person's share is given explicitly (validate it sums to the total). 2. (mid) add a `netBalance(user)` that returns one number per user. 3. (adv) implement greedy debt simplification: build net balances, then settle biggest-debtor↔biggest-creditor with a max-heap.

## ✅ Takeaways — Splitwise = expenses split by a **Strategy** (equal/exact/percent) feeding a **balance ledger** (graph of signed edges); invariant: shares sum to the total and all balances sum to zero; the headline extension is greedy **debt simplification** to minimize settle-up payments.

➡ Back to: [LLD Problems](./README.md)
