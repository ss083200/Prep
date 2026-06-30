# Composite — Treat One Thing and a Pile of Things the Same Way

> **Goal:** Build **tree** structures (files/folders, menus, UI panels, org charts) where a *single item* and a *group of items* respond to the same commands. We start from "what's a tree?", feel the pain of `if (file) ... else if (folder) ...`, then make folders and files share one interface so the client stops caring which is which. Recursion, diagrams, runnable code, expected output, dry run.

---

## 📖 Tiny Glossary (30 seconds)

- **Tree** = data shaped like a folder system: one root, branches, leaves.
- **Leaf** = a thing with no children (a file). Does the real work.
- **Composite** = a thing that *holds* children (a folder). Delegates work to them.
- **Component** = the shared interface both Leaf and Composite implement, so the client treats them identically.
- **Recursion** = a folder asks its children for their size; folders inside ask *their* children; turtles all the way down.

---

# LEVEL 1 — Beginner: one item vs a bag of items

## 1.1 The problem

A folder's size = sum of everything inside. A file's size = its own bytes. You want `size()` to work on *either*, without writing:

```cpp
int totalSize(void* x){
    if (isFile(x))   return ((File*)x)->bytes;
    if (isFolder(x)) { int s=0; for(auto c:children) s+=totalSize(c); return s; } // 😩 branching everywhere
}
```

Every operation (size, print, count) repeats this `if file / if folder` split. Add a "symlink" type? Edit *every* function. The client must always know which kind it's holding.

🔑 **Remember:** *"A folder is just a file that contains files."* If both look the same to the caller, the `if`s vanish.

---

# LEVEL 2 — Intermediate: one interface, two shapes

```cpp
#include <iostream>
#include <vector>
#include <memory>
struct Node {                               // COMPONENT
    virtual int size() const = 0;
    virtual ~Node() = default;
};
struct File : Node {                         // LEAF
    int bytes; File(int b):bytes(b){}
    int size() const override { return bytes; }
};
struct Folder : Node {                       // COMPOSITE
    std::vector<std::unique_ptr<Node>> kids;
    void add(Node* n){ kids.emplace_back(n); }
    int size() const override {              // delegates to children → recursion
        int s=0; for(auto& k:kids) s+=k->size(); return s;
    }
};
int main(){
    auto root=new Folder; root->add(new File(10));
    auto sub=new Folder; sub->add(new File(5)); sub->add(new File(20));
    root->add(sub);
    std::cout<<"total="<<root->size()<<"\n";
    delete root;
}
```
**Output:**
```
total=35
```
`root->size()` doesn't check types — it asks each child for *its* size. The file returns bytes; the folder recurses. Same call, both work.

---

# LEVEL 3 — Advanced: the recursion, drawn

```mermaid
flowchart TD
    Root[Folder] --> A[File 10]
    Root --> Sub[Folder]
    Sub --> B[File 5]
    Sub --> C[File 20]
```
**Reading the diagram.** It's a **tree**: arrows point from a parent down to its children. Notice the two *kinds* of node — `Folder` (a **composite**, can have children) and `File` (a **leaf**, the line ends there). The magic is that the client treats both the same: it calls `size()` on the `Root` `Folder` exactly the way it would on a single `File`. Each `Folder` answers by asking its children and summing, so the call **recurses down the tree** and the totals bubble back up (here `10 + (5+20) = 35`). Because composite and leaf share one `Node` interface, no loop or `if (isFolder)` ever appears in client code.

`Root.size()` → 10 + Sub.size() → 10 + (5+20) = **35**.

```
Root.size()
 ├─ File(10) → 10
 └─ Sub.size()
     ├─ File(5)  → 5
     └─ File(20) → 20   ⇒ Sub=25  ⇒ Root=35
```
The client never wrote a loop or a type-check. Add a UI menu tree, an org chart, nested HTML — same pattern. New node type? Implement `Node`, done; no existing code edits.

## Pitfalls
- Leaf must still *answer* group methods (e.g. ignore `add()`) — keep the interface honest. - Deep trees → deep recursion; watch stack on huge nesting.

## Exercises
1. (beg) add `count()` files. 2. (mid) add `print()` with indentation. 3. (adv) add a Composite menu where items + submenus share `render()`.

## ✅ Takeaways — Composite = uniform interface for leaf + group; recursion replaces type-checks; trees grow without touching client code.

➡ Next: [Proxy](./05_Proxy.md)
