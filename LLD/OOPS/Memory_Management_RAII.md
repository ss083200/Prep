# Memory Management & RAII — Ownership, Lifetimes, and Smart Pointers

> **Goal:** Understand C++ memory management — stack vs heap, manual allocation pitfalls, and how RAII (Resource Acquisition Is Initialization) and smart pointers eliminate memory leaks and dangling pointers. Master the Rule of 3/5/0.

---

## 0. What Is This & Why Should You Care?

**What is RAII?**

RAII is the most important C++ idiom: tie every RESOURCE (memory, file handle, mutex, socket) to an OBJECT'S LIFETIME. When the object is created, it acquires the resource. When the object is destroyed (goes out of scope), it releases the resource. Automatically. Always. Even if exceptions are thrown.

This is how C++ achieves memory safety WITHOUT a garbage collector.

Real-world analogy: A hotel key card. When you check in (construct), you get access (acquire resource). When you check out (destruct), access is revoked (resource released). You can't forget to release — checkout is automatic when you leave.

**Why does this matter?**

1. **Memory leaks are the #1 C++ bug.** In production systems, a slow leak means your server crashes after 3 days. RAII prevents this by making deallocation automatic and exception-safe.

2. **Smart pointers replaced raw `new`/`delete`.** Modern C++ (C++11+) uses `unique_ptr`, `shared_ptr`, `weak_ptr`. If you're writing `delete` in 2024, you're doing it wrong (with rare exceptions).

3. **Rule of 3/5/0** dictates whether you need custom destructors, copy/move constructors. Getting this wrong = double-free, use-after-free, memory leaks.

4. **Interview staple:** "What are smart pointers? When use unique vs shared? What is RAII? Explain Rule of 5." — appears in every C++ interview.

**When will you use this?**

- **Every C++ program** — memory management is not optional
- **unique_ptr:** Default choice for owned heap objects (single owner)
- **shared_ptr:** Multiple owners need the same object (reference counted)
- **weak_ptr:** Breaking cycles in shared_ptr graphs, caches
- **RAII wrappers:** Files, mutexes (lock_guard), database connections, GPU buffers

---

## 1. Stack vs Heap

```
┌──────────────────────────────────────────────────────────────────────┐
│ STACK                              │ HEAP                             │
├──────────────────────────────────────────────────────────────────────┤
│ Automatic allocation/dealloc       │ Manual (new/delete) or smart ptr│
│ Fast (just move stack pointer)     │ Slower (allocator overhead)      │
│ Limited size (~1-8 MB)             │ Large (GB available)             │
│ LIFO order                         │ Any order                        │
│ Scope-based lifetime               │ Programmer-controlled lifetime   │
│ Objects destroyed at }             │ Destroyed when you say so        │
│ Contiguous memory                  │ Fragmentation possible           │
│                                    │                                  │
│ USE FOR: local variables, small    │ USE FOR: large objects, dynamic  │
│ objects with predictable lifetime  │ lifetime, polymorphic objects    │
└──────────────────────────────────────────────────────────────────────┘
```

```cpp
void example() {
    int x = 5;                    // STACK: destroyed at end of scope
    vector<int> v = {1,2,3};      // STACK (but vector's data is on heap internally)
    
    int* p = new int(42);         // HEAP: lives until delete
    Dog* d = new Dog("Rex");      // HEAP: polymorphic object
    
    // If exception thrown here → p and d LEAK! (no delete reached)
    
    delete p;
    delete d;
}  // x, v destroyed automatically (RAII for v handles its heap data)
```

---

## 2. Problems with Raw new/delete

```cpp
// Problem 1: Forgetting to delete → MEMORY LEAK
void leak() {
    int* p = new int[1000];
    if (someCondition) return;  // LEAK! delete never reached
    delete[] p;
}

// Problem 2: Double delete → UNDEFINED BEHAVIOR
int* p = new int(42);
int* q = p;
delete p;
delete q;  // BOOM: double-free!

// Problem 3: Use after free → UNDEFINED BEHAVIOR
int* p = new int(42);
delete p;
cout << *p;  // BOOM: dangling pointer access!

// Problem 4: Exception safety
void unsafe() {
    Resource* r = new Resource();
    riskyOperation();  // throws! → r is leaked!
    delete r;
}
```

---

## 3. RAII — The Solution

**Principle:** Wrap every resource in an object. Constructor acquires, destructor releases.

```cpp
// RAII file handle
class FileHandle {
    FILE* fp;
public:
    FileHandle(const char* path, const char* mode) {
        fp = fopen(path, mode);
        if (!fp) throw runtime_error("Cannot open file");
    }
    
    ~FileHandle() {
        if (fp) fclose(fp);  // ALWAYS closed, even on exception
    }
    
    void write(const string& data) { fputs(data.c_str(), fp); }
    
    // Prevent copying (who would own the file handle?)
    FileHandle(const FileHandle&) = delete;
    FileHandle& operator=(const FileHandle&) = delete;
};

void process() {
    FileHandle f("data.txt", "w");  // acquire
    f.write("hello");
    riskyOperation();  // even if this throws...
}  // ~FileHandle() called automatically → file closed! No leak!
```

**Standard RAII wrappers you should use:**

```cpp
// Memory: smart pointers
unique_ptr<Dog> dog = make_unique<Dog>("Rex");   // auto delete

// Mutex: lock_guard
mutex m;
{
    lock_guard<mutex> lock(m);  // acquire lock
    // critical section
}  // lock released automatically

// File: fstream
{
    ofstream file("out.txt");  // opens file
    file << "data";
}  // file closed automatically
```

---

## 4. unique_ptr — Exclusive Ownership

**One owner, one lifetime.** When the unique_ptr is destroyed, the object is deleted. Cannot be copied, only moved.

```cpp
#include <memory>

// Creating
unique_ptr<Dog> dog = make_unique<Dog>("Rex");  // PREFERRED
unique_ptr<int[]> arr = make_unique<int[]>(100); // array version

// Using — just like a raw pointer
dog->bark();
cout << *dog << "\n";

// Transferring ownership (MOVE, not copy)
unique_ptr<Dog> owner2 = move(dog);  // dog is now nullptr!
// dog->bark();  // CRASH — dog is null after move

// In containers
vector<unique_ptr<Shape>> shapes;
shapes.push_back(make_unique<Circle>(5));
shapes.push_back(make_unique<Rectangle>(3, 4));
for (auto& s : shapes) s->draw();  // polymorphism works!

// Custom deleter
unique_ptr<FILE, decltype(&fclose)> fp(fopen("f.txt", "r"), fclose);
```

**When to use:** Default choice for heap objects. Use unique_ptr unless you specifically need shared ownership.

---

## 5. shared_ptr — Shared Ownership (Reference Counting)

**Multiple owners.** Object deleted when the LAST shared_ptr to it is destroyed. Uses reference counting.

```cpp
// Creating
shared_ptr<Dog> dog1 = make_shared<Dog>("Rex");  // refcount = 1
{
    shared_ptr<Dog> dog2 = dog1;   // refcount = 2 (shared ownership)
    shared_ptr<Dog> dog3 = dog1;   // refcount = 3
    dog2->bark();  // works fine
}  // dog2, dog3 destroyed → refcount = 1
// Dog still alive! (dog1 still owns it)

dog1.reset();  // refcount = 0 → Dog destroyed!

// Practical use: shared cache
class Cache {
    unordered_map<string, shared_ptr<Texture>> textures;
public:
    shared_ptr<Texture> get(const string& name) {
        if (textures.count(name)) return textures[name];
        auto t = make_shared<Texture>(name);
        textures[name] = t;
        return t;  // caller and cache both own it
    }
};
```

**Overhead:** +16 bytes per shared_ptr (control block: strong count + weak count), atomic refcount operations (thread-safe but slower).

---

## 6. weak_ptr — Non-Owning Observer

**Observes a shared_ptr WITHOUT preventing destruction.** Use to break circular references.

```cpp
// THE PROBLEM: circular reference → memory leak
struct Node {
    shared_ptr<Node> next;  // if A→B and B→A, neither ever reaches refcount 0!
};

// THE SOLUTION: use weak_ptr for back-references
struct Node {
    shared_ptr<Node> next;
    weak_ptr<Node> prev;   // doesn't count toward refcount!
};

// Using weak_ptr:
shared_ptr<Dog> owner = make_shared<Dog>("Rex");
weak_ptr<Dog> observer = owner;  // doesn't increase refcount

// To use: must convert to shared_ptr first (checks if still alive)
if (auto locked = observer.lock()) {  // returns shared_ptr or nullptr
    locked->bark();  // safe — object guaranteed alive in this scope
} else {
    cout << "Dog was already destroyed\n";
}

owner.reset();  // Dog destroyed
// observer.lock() now returns nullptr — object is gone
```

**Use cases:** Caches (don't prevent cleanup), parent pointers in trees, observer pattern.

---

## 7. Rule of 3 / Rule of 5 / Rule of 0

```
┌──────────────────────────────────────────────────────────────────────┐
│ RULE OF 3 (C++98):                                                   │
│ If you define ANY of these, define ALL THREE:                        │
│   1. Destructor                                                      │
│   2. Copy constructor                                                │
│   3. Copy assignment operator                                        │
│                                                                      │
│ RULE OF 5 (C++11):                                                   │
│ Also add:                                                            │
│   4. Move constructor                                                │
│   5. Move assignment operator                                        │
│                                                                      │
│ RULE OF 0 (Modern best practice):                                    │
│ Don't manage resources manually at all!                              │
│ Use smart pointers & RAII containers → compiler-generated            │
│ defaults work correctly. No custom destructor/copy/move needed.      │
└──────────────────────────────────────────────────────────────────────┘
```

```cpp
// Rule of 5 example (managing raw resource):
class Buffer {
    int* data;
    size_t size;
public:
    // Constructor
    Buffer(size_t n) : data(new int[n]()), size(n) {}
    
    // 1. Destructor
    ~Buffer() { delete[] data; }
    
    // 2. Copy constructor (deep copy)
    Buffer(const Buffer& other) : data(new int[other.size]), size(other.size) {
        copy(other.data, other.data + size, data);
    }
    
    // 3. Copy assignment (copy-and-swap idiom)
    Buffer& operator=(Buffer other) {  // pass by value = copy
        swap(data, other.data);
        swap(size, other.size);
        return *this;
    }  // other destroyed here, frees old data
    
    // 4. Move constructor (steal resources)
    Buffer(Buffer&& other) noexcept : data(other.data), size(other.size) {
        other.data = nullptr;
        other.size = 0;
    }
    
    // 5. Move assignment
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data;
            data = other.data;
            size = other.size;
            other.data = nullptr;
            other.size = 0;
        }
        return *this;
    }
};
```

```cpp
// Rule of 0 (PREFERRED in modern C++):
class ModernBuffer {
    vector<int> data;  // vector handles everything!
public:
    ModernBuffer(size_t n) : data(n, 0) {}
    // No destructor, copy/move constructors, or assignment needed!
    // Compiler generates correct versions automatically.
};
```

---

## 8. Deep Copy vs Shallow Copy

```
SHALLOW COPY (default):               DEEP COPY (what you usually want):
                                       
obj1.ptr ──→ [data on heap]           obj1.ptr ──→ [data on heap]
obj2.ptr ──↗  (same memory!)          obj2.ptr ──→ [COPY of data]
                                       
Problem: delete obj1 → obj2.ptr       Both objects own independent copies.
is now DANGLING! Double-free on       Delete either one safely.
obj2 destruction.
```

```cpp
class ShallowBad {
    int* data;
public:
    ShallowBad(int val) : data(new int(val)) {}
    ~ShallowBad() { delete data; }
    // No copy constructor → compiler generates SHALLOW copy
    // ShallowBad a(42); ShallowBad b = a; → DOUBLE FREE!
};

class DeepGood {
    int* data;
public:
    DeepGood(int val) : data(new int(val)) {}
    ~DeepGood() { delete data; }
    
    // Deep copy:
    DeepGood(const DeepGood& other) : data(new int(*other.data)) {}
    DeepGood& operator=(const DeepGood& other) {
        if (this != &other) {
            *data = *other.data;  // copy value, not pointer
        }
        return *this;
    }
};
```

---

## 9. Move Semantics — Steal Instead of Copy

```cpp
// EXPENSIVE: copying a vector (copies all elements)
vector<int> createBig() {
    vector<int> v(1000000, 42);
    return v;  // Before C++11: COPIES all 1M elements!
}

// CHEAP: moving a vector (steals internal pointer)
// After C++11: move constructor steals v's guts — O(1)!
vector<int> result = createBig();  // move, not copy

// Manual move with std::move:
vector<int> a = {1, 2, 3, 4, 5};
vector<int> b = move(a);  // b steals a's data. a is now empty.
// a.size() == 0, b.size() == 5
```

**Move = transfer ownership of resources.** The source object is left in a valid but unspecified state (usually empty/null).

---

## 10. Smart Pointer Decision Guide

```
Do I need heap allocation?
  │
  ├─ NO → use stack allocation (automatic RAII)
  │
  └─ YES → Who owns the object?
       │
       ├─ ONE owner → unique_ptr (DEFAULT CHOICE)
       │
       ├─ MULTIPLE owners → shared_ptr
       │     │
       │     └─ Circular reference? → break with weak_ptr
       │
       └─ NON-OWNING reference → raw pointer or weak_ptr
             (just observing, doesn't control lifetime)
```

---

## 11. Common Interview Questions

| Question | Key Point |
|---|---|
| What is RAII? | Tie resource lifetime to object lifetime. Constructor acquires, destructor releases. |
| unique_ptr vs shared_ptr? | unique = single owner, zero overhead. shared = multiple owners, reference counted. |
| What is weak_ptr for? | Non-owning observer, breaks shared_ptr cycles |
| What is Rule of 5? | If you define destructor/copy/move, define all 5 |
| What is Rule of 0? | Use RAII types (smart ptrs, containers) so you need no custom special members |
| Deep vs shallow copy? | Deep = copy the data. Shallow = copy the pointer (dangerous). |
| What is a memory leak? | Allocated memory never freed (lost all pointers to it) |
| What is a dangling pointer? | Pointer to freed memory — UB on access |
| When to use new/delete directly? | Almost never in modern C++. Use make_unique/make_shared. |
| What is move semantics? | Transfer ownership instead of copying — O(1) for containers |

---

## Related Topics

- [Classes & Objects](./Classes_and_Objects.md) — constructors/destructors where RAII lives
- [Operator Overloading](./Operator_Overloading.md) — copy/move assignment operators
- [Virtual Functions & VTable](./Virtual_Functions_VTable.md) — virtual destructor necessity
- [Association, Composition, Aggregation](./Association_Composition_Aggregation.md) — ownership modeling
