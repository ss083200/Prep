# Iterator — Walk Any Collection Without Knowing How It's Built

> **Goal:** You want to loop over a collection — but a `vector`, a linked list, and a tree are all stored *completely differently* inside. Iterator gives every collection one uniform "give me the next item" interface, so your loop code stays the same no matter what's underneath. We start from leaking the internals into every loop, then hide them behind an iterator. Diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Collection / Aggregate** = the container of items (vector, list, tree, set).
- **Iterator** = a little cursor object that knows how to step through *one* collection: `hasNext()` / `next()`.
- **Traversal** = the act of visiting each element once.
- **Encapsulation** = the loop doesn't see *how* items are stored, only "next one please."

---

# LEVEL 1 — Beginner: every container loops differently

## 1.1 The problem

A vector uses an index. A linked list follows `->next` pointers. A tree recurses. If your code loops directly, it must know each internal shape:

```cpp
for(int i=0;i<vec.size();i++)   use(vec[i]);     // index
for(Node* n=head; n; n=n->next) use(n->val);     // pointers 😩
// tree? totally different recursion
```

Switch a vector to a linked list and *every* loop breaks. The container's guts leak into all the calling code.

🔑 **Remember:** *"Ask for the next item, don't reach into the box."* The collection hands you a cursor; you just call `next()`.

---

# LEVEL 2 — Intermediate: one uniform cursor

```cpp
#include <iostream>
#include <vector>
#include <memory>
struct Iterator {                                        // ITERATOR interface
    virtual bool hasNext()=0;
    virtual int  next()=0;
    virtual ~Iterator()=default;
};
struct Collection {                                      // AGGREGATE interface
    virtual std::unique_ptr<Iterator> iterator()=0;
    virtual ~Collection()=default;
};
struct NumberList : Collection {
    std::vector<int> data;
    void add(int x){ data.push_back(x); }
    std::unique_ptr<Iterator> iterator() override;        // defined below
};
struct ListIter : Iterator {                             // CONCRETE ITERATOR
    const std::vector<int>& d; size_t i=0;
    ListIter(const std::vector<int>& v):d(v){}
    bool hasNext() override { return i < d.size(); }
    int  next()    override { return d[i++]; }
};
std::unique_ptr<Iterator> NumberList::iterator(){ return std::make_unique<ListIter>(data); }

int main(){
    NumberList list; list.add(10); list.add(20); list.add(30);
    auto it = list.iterator();                            // same loop for ANY collection
    while(it->hasNext()) std::cout<<it->next()<<" ";
    std::cout<<"\n";
}
```
**Output:**
```
10 20 30
```
The `while(it->hasNext())` loop knows nothing about vectors. Swap `NumberList` for a tree-backed collection that returns its own iterator — the loop is unchanged.

---

# LEVEL 3 — Advanced: separation of concerns

```mermaid
classDiagram
    class Collection { +iterator() }
    class Iterator { +hasNext(); +next() }
    class NumberList
    class ListIter
    Collection <|-- NumberList
    Iterator <|-- ListIter
    NumberList --> ListIter : creates
```
**Reading the diagram.** Two parallel `<|--` (inheritance) ladders: `NumberList` *is a* `Collection`, and `ListIter` *is an* `Iterator`. The `-->` from `NumberList` to `ListIter` ("creates") is the key link: a collection's job is to **hand you a matching cursor**. Your loop code only ever touches the two *interface* boxes on the left (`Collection.iterator()` then `Iterator.hasNext()/next()`), so it has no idea whether the storage underneath is a vector, list, or tree. Swap `NumberList`+`ListIter` for a tree pair and the loop is unchanged — that separation of *storage* (left-bottom) from *traversal* (right-bottom) is the whole idea.

The collection's job is *storage*; the iterator's job is *traversal*. Splitting them means: multiple simultaneous cursors over one collection, different traversal orders (forward/reverse/in-order) as separate iterators, and lazy/infinite sequences.

```
iterator() → ListIter{i=0}
hasNext()→i<3 true → next()→d[0]=10,i=1 ... until i==3 → hasNext false → stop
```
Real uses: this *is* the C++ STL (`begin()/end()`), Java's `Iterator`, Python's `__iter__/__next__`, C#'s `IEnumerator`, and every `for-each` loop you've ever written.

## Pitfalls
- **Invalidation**: modifying a collection while iterating can break the cursor (STL invalidates iterators on some inserts). - Each iterator holds a position — don't share one cursor across threads. - For built-in containers, just use the language's iterators; don't reinvent them.

## Exercises
1. (beg) add a `ReverseIter` that walks back-to-front. 2. (mid) give the collection a range-based `begin()/end()` so `for(auto x: list)` works. 3. (adv) write a tree collection with an in-order iterator behind the same interface.

## ✅ Takeaways — Iterator = uniform `hasNext()/next()` cursor that hides a collection's internal structure; the same loop works for any container; enables multiple/ordered/lazy traversals.

➡ Next: [State](./05_State.md)
