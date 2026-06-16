# Stacks & Queues — C++ Internals & Implementations

> **Goal:** Understand LIFO/FIFO at the memory level, implement each from arrays and linked lists (and from each other), and meet the monotonic variants that crack a whole class of "next greater / sliding window" problems.

---

## 1. Stack — LIFO (Last In, First Out)

Think of a stack of plates: you add and remove from the **top** only.

```mermaid
flowchart TD
    subgraph Stack["Stack (top at the top)"]
    direction TB
    T["30  ← top (last in, first out)"]
    M["20"]
    B["10  ← bottom (first in)"]
    end
    Push["push(40)"] -.adds above 30.-> T
    Pop["pop()"] -.removes 30.-> T
```

**All operations are O(1):** push, pop, top, empty.

### STL `std::stack`

```cpp
#include <stack>
stack<int> st;
st.push(10);
st.push(20);
st.top();        // 20 (peek)
st.pop();        // removes 20 (returns void!)
st.empty();      // false
st.size();       // 1
```

> **Gotcha:** `st.pop()` returns `void`. To use the value, read `st.top()` **then** `st.pop()`. Also, calling `top()`/`pop()` on an empty stack is **undefined behavior** — always guard with `!st.empty()`.

### Implementation A: Array-backed stack

```cpp
class ArrayStack {
    vector<int> data;
public:
    void push(int x) { data.push_back(x); }
    void pop()       { if (!data.empty()) data.pop_back(); }
    int  top()       { return data.back(); }
    bool empty()     { return data.empty(); }
    int  size()      { return data.size(); }
};
```

### Implementation B: Linked-list stack (push at head)

```cpp
class LinkedStack {
    struct Node { int val; Node* next; Node(int v): val(v), next(nullptr){} };
    Node* head = nullptr;
public:
    void push(int x) { Node* n = new Node(x); n->next = head; head = n; }
    void pop() {
        if (!head) return;
        Node* tmp = head; head = head->next; delete tmp;
    }
    int  top()   { return head->val; }
    bool empty() { return head == nullptr; }
};
```

**Where stacks show up:** function call stack, DFS, expression evaluation, undo, backtracking, matching brackets, monotonic-stack problems.

---

## 2. Queue — FIFO (First In, First Out)

Think of a line at a counter: add at the **back**, remove from the **front**.

```mermaid
flowchart LR
    Front["front<br/>(dequeue here)"] --> A["10"] --> B["20"] --> C["30"] --> Back["back<br/>(enqueue here)"]
```

**All operations O(1):** push (enqueue), pop (dequeue), front, back.

### STL `std::queue`

```cpp
#include <queue>
queue<int> q;
q.push(10);     // enqueue at back
q.push(20);
q.front();      // 10
q.back();       // 20
q.pop();        // dequeue front (removes 10), returns void
q.empty();
```

### Implementation: Circular array queue

A naive array queue wastes space as `front` advances. A **circular buffer** reuses freed slots by wrapping indices with modulo.

```mermaid
flowchart LR
    subgraph Ring["Circular buffer (cap=5)"]
    S0["[0]"] --- S1["[1] front"] --- S2["[2]"] --- S3["[3] rear"] --- S4["[4]"]
    end
    note["indices wrap: next = (i+1) % cap"]
```

```cpp
class CircularQueue {
    vector<int> buf;
    int head = 0, count = 0, cap;
public:
    CircularQueue(int k) : buf(k), cap(k) {}
    bool enqueue(int x) {
        if (count == cap) return false;
        buf[(head + count) % cap] = x;
        count++;
        return true;
    }
    bool dequeue() {
        if (count == 0) return false;
        head = (head + 1) % cap;
        count--;
        return true;
    }
    int front() { return count ? buf[head] : -1; }
    int rear()  { return count ? buf[(head + count - 1) % cap] : -1; }
    bool isEmpty() { return count == 0; }
    bool isFull()  { return count == cap; }
};
```

---

## 3. Deque — Double-Ended Queue

Insert/remove at **both** ends in O(1). The most flexible of the three. `std::deque` also supports random access `[]`.

```cpp
#include <deque>
deque<int> dq;
dq.push_back(1);    dq.push_front(2);   // {2, 1}
dq.pop_back();      dq.pop_front();
dq.front();  dq.back();  dq[0];
```

A deque can act as both a stack and a queue. It's the backbone of the **monotonic deque** sliding-window-max pattern.

---

## 4. Stack from Two Queues / Queue from Two Stacks

Classic interview puzzles that test your understanding of LIFO vs FIFO.

### Queue using two stacks (LC #232)

**Idea:** `in` stack receives pushes; `out` stack serves pops. When `out` is empty, dump `in` into `out` (reversing order → FIFO).

```mermaid
flowchart LR
    Push["push x"] --> In["stack 'in'<br/>(newest on top)"]
    In -.when out empty, pour all.-> Out["stack 'out'<br/>(oldest on top)"]
    Out --> Pop["pop / peek"]
```

```cpp
class MyQueue {
    stack<int> in, out;
    void shift() { while (!in.empty()) { out.push(in.top()); in.pop(); } }
public:
    void push(int x) { in.push(x); }
    int pop()  { if (out.empty()) shift(); int v = out.top(); out.pop(); return v; }
    int peek() { if (out.empty()) shift(); return out.top(); }
    bool empty() { return in.empty() && out.empty(); }
};
```

**Amortized O(1):** each element is moved from `in` to `out` at most once.

### Stack using two queues

**Idea:** Keep one queue; on push, enqueue then rotate all earlier elements behind the new one so the newest is always at the front.

```cpp
class MyStack {
    queue<int> q;
public:
    void push(int x) {
        q.push(x);
        for (int i = q.size() - 1; i > 0; i--) { q.push(q.front()); q.pop(); }
    }
    int pop() { int v = q.front(); q.pop(); return v; }
    int top() { return q.front(); }
    bool empty() { return q.empty(); }
};
```

---

## 5. Monotonic Stack — The Pattern Behind "Next Greater"

A stack that maintains elements in **sorted order** (increasing or decreasing). When a new element violates the order, pop until it fits. Each element is pushed and popped **once → O(n)** total.

**Use it for:** Next Greater Element, Next Smaller Element, Daily Temperatures, Largest Rectangle in Histogram, Stock Span.

```mermaid
sequenceDiagram
    participant Arr as Input [2,1,4]
    participant Stk as Monotonic Stack (decreasing)
    Note over Stk: find Next Greater Element
    Arr->>Stk: 2 → push (stack: [2])
    Arr->>Stk: 1 → 1<2, push (stack: [2,1])
    Arr->>Stk: 4 → pop 1 (NGE[1]=4), pop 2 (NGE[2]=4), push 4
    Note over Stk: stack: [4]; remaining have no NGE
```

```cpp
// Next Greater Element to the right; -1 if none
vector<int> nextGreater(vector<int>& a) {
    int n = a.size();
    vector<int> res(n, -1);
    stack<int> st;                 // stores indices, decreasing values
    for (int i = 0; i < n; i++) {
        while (!st.empty() && a[st.top()] < a[i]) {
            res[st.top()] = a[i];  // a[i] is the next greater for st.top()
            st.pop();
        }
        st.push(i);
    }
    return res;
}
```

> **Decision rule:** *Next greater → maintain a decreasing stack and pop when current is larger. Next smaller → maintain an increasing stack and pop when current is smaller.* See [Monotonic Stack pattern](../Patterns/11_Monotonic_Stack.md).

---

## 6. Monotonic Deque — Sliding Window Maximum

For each window, maintain a deque of **indices** whose values are decreasing. The front always holds the window's max. Pop expired indices from the front, pop smaller values from the back.

```mermaid
sequenceDiagram
    participant W as Window slides
    participant DQ as Deque (indices, values decreasing)
    Note over DQ: front = current window max
    W->>DQ: new element bigger than back → pop back, push new
    W->>DQ: front index left the window → pop front
    DQ->>W: front value = window maximum
```

```cpp
vector<int> maxSlidingWindow(vector<int>& a, int k) {
    deque<int> dq;                 // indices, a[dq] decreasing
    vector<int> res;
    for (int i = 0; i < (int)a.size(); i++) {
        if (!dq.empty() && dq.front() <= i - k) dq.pop_front();  // expire
        while (!dq.empty() && a[dq.back()] < a[i]) dq.pop_back();// maintain
        dq.push_back(i);
        if (i >= k - 1) res.push_back(a[dq.front()]);
    }
    return res;
}
```

**O(n):** each index enters and leaves the deque once.

---

## 7. Priority Queue ≠ Queue

`std::priority_queue` is a **heap**, not FIFO — it serves the max (or min) element, not the oldest. Covered fully in [Heaps & Priority Queue](Heaps_Priority_Queue.md). Don't confuse it with `std::queue`.

---

## 8. Complexity Recap

| Structure | push | pop | front/top | random access |
|---|---|---|---|---|
| Stack | O(1) | O(1) | O(1) | ❌ |
| Queue | O(1) | O(1) | O(1) | ❌ |
| Deque | O(1) both ends | O(1) both ends | O(1) | O(1) (`std::deque`) |
| Monotonic stack/deque | amortized O(1) | amortized O(1) | O(1) | — |

---

## Related Files
- Patterns: [Monotonic Stack](../Patterns/11_Monotonic_Stack.md), [Monotonic Queue/Deque](../Patterns/12_Monotonic_Queue_Deque.md), [Expression Parsing](../Patterns/13_Expression_Parsing_Stack.md)
- Problems: [Stack](../Problems/Stack/README.md), [Queue](../Problems/Queue/README.md)
