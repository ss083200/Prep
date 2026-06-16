# Arrays & Strings — C++ Internals & Toolkit

> **Goal:** Build deep intuition for how arrays/strings live in memory, master the STL containers you'll actually use in interviews, and internalize the idioms (custom comparators, `lower_bound`, `next_permutation`) that turn 30-line solutions into 5-liners.

---

## 1. Mental Model: What Is an Array?

An array is a **contiguous block of memory**. Element `i` lives at `base_address + i * sizeof(T)`. This single fact explains *everything*:

- **O(1) random access** → address is computed by arithmetic, no traversal.
- **O(n) insert/delete in the middle** → everything after the gap must shift to stay contiguous.
- **Cache-friendly** → walking an array sequentially prefetches neighbors into CPU cache (why arrays beat linked lists in practice even when Big-O matches).

```mermaid
flowchart LR
    subgraph Memory["Contiguous Memory Block"]
        A0["arr[0]<br/>addr 1000"] --- A1["arr[1]<br/>addr 1004"] --- A2["arr[2]<br/>addr 1008"] --- A3["arr[3]<br/>addr 1012"]
    end
    P["Access arr[2]"] -->|"base + 2*4 = 1008"| A2
```

**Key insight:** The reason `arr[i]` is O(1) but `list.get(i)` is O(n) is purely the memory layout — not a language quirk.

---

## 2. C-Style Arrays vs `std::vector`

| Feature | C array `int a[n]` | `std::vector<int>` |
|---|---|---|
| Size | Fixed at compile time | Dynamic, grows at runtime |
| Memory | Stack (usually) | Heap |
| Bounds info | Lost when passed to function (decays to pointer) | `.size()` always available |
| Resizing | Impossible | Amortized O(1) `push_back` |
| Interview default | Rarely | **Almost always** |

**Use `std::vector` in interviews unless told otherwise.** It's safer, carries its size, and integrates with every STL algorithm.

### How `vector` grows (amortized O(1) push_back)
When capacity is full, `vector` allocates a **new block (typically 2×)**, copies elements over, and frees the old block. Doubling means the *average* cost per `push_back` across `n` insertions is O(1), even though individual resizes are O(n).

```mermaid
flowchart LR
    C1["cap=2<br/>[a,b]"] -->|push c: full!| C2["allocate cap=4<br/>copy a,b<br/>[a,b,c,_]"]
    C2 -->|push d| C3["[a,b,c,d]"]
    C3 -->|push e: full!| C4["allocate cap=8<br/>copy a,b,c,d<br/>[a,b,c,d,e,...]"]
```

> **Interview tip:** If you know the final size, call `v.reserve(n)` to pre-allocate and avoid all reallocations.

---

## 3. Declaring & Initializing Vectors

```cpp
#include <vector>
using namespace std;

vector<int> a;                    // empty
vector<int> b(5);                 // {0,0,0,0,0}  — 5 zeros
vector<int> c(5, -1);             // {-1,-1,-1,-1,-1}
vector<int> d = {1, 2, 3};        // init list
vector<int> e(d);                 // copy of d

// 2D vector (matrix): rows x cols, filled with 0
int rows = 3, cols = 4;
vector<vector<int>> grid(rows, vector<int>(cols, 0));

// 3D vector
vector<vector<vector<int>>> cube(
    a_dim, vector<vector<int>>(b_dim, vector<int>(c_dim, 0)));
```

> **Gotcha:** `vector<vector<int>> grid(rows, vector<int>(cols))` — the inner vector is the *template* copied into every row. Modifying one row does **not** affect others (unlike some languages where you'd accidentally share references).

---

## 4. Essential Vector Operations

```cpp
vector<int> v = {3, 1, 4, 1, 5};

v.push_back(9);        // append → {3,1,4,1,5,9}
v.pop_back();          // remove last → {3,1,4,1,5}
v.size();              // 5
v.empty();             // false
v.front();             // 3
v.back();              // 5
v[2];                  // 4 (no bounds check)
v.at(2);               // 4 (throws if out of range)

v.insert(v.begin()+1, 99);  // {3,99,1,4,1,5}  — O(n)!
v.erase(v.begin()+1);       // {3,1,4,1,5}     — O(n)!
v.clear();                  // empty it

// Iterate
for (int x : v) cout << x;            // range-based (read)
for (int& x : v) x *= 2;              // by reference (modify)
for (int i = 0; i < v.size(); i++)    // index-based
    cout << v[i];
```

> **Watch out:** `v.size()` returns an **unsigned** type (`size_t`). `for (int i = v.size()-1; i >= 0; i--)` is fine, but `v.size() - 1` when `v` is empty wraps to a huge number. Guard empty vectors.

---

## 5. Strings in C++

`std::string` is essentially `vector<char>` with text conveniences. Same memory model, same amortized growth.

```cpp
#include <string>
string s = "hello";

s.length();  s.size();    // 5 (identical)
s[0];                     // 'h'
s += " world";            // concatenation
s.substr(2, 3);           // "llo" (start=2, len=3)
s.find("lo");             // 3 (index) or string::npos if absent
s.push_back('!');         // append char
s.pop_back();             // remove last char

// char <-> int digit
char c = '7';
int d = c - '0';          // 7
char back = d + '0';      // '7'

// char case
char up = toupper('a');   // 'A'
char lo = tolower('B');   // 'b'
bool isLetter = isalpha(c);
bool isDigit  = isdigit(c);

// string <-> number
int n     = stoi("42");
long ln   = stol("42");
double dd = stod("3.14");
string str = to_string(42);
```

### Building strings efficiently
Repeated `s += c` is amortized O(1) per char (same doubling as vector). But building with `+` in a loop that creates temporaries can be O(n²). Prefer `+=` or `ostringstream` / `reserve`.

```cpp
string build;
build.reserve(n);          // pre-allocate if size known
for (char c : input) build += c;
```

---

## 6. Sorting — Your Most-Used Tool

```cpp
#include <algorithm>
vector<int> v = {3, 1, 4, 1, 5};

sort(v.begin(), v.end());                  // ascending {1,1,3,4,5}
sort(v.begin(), v.end(), greater<int>());  // descending {5,4,3,1,1}
sort(v.rbegin(), v.rend());                // descending (reverse iterators)
```

`std::sort` is **introsort** (quicksort + heapsort fallback + insertion sort for small ranges): **O(n log n)** worst case, not stable. Use `stable_sort` (O(n log n) guaranteed, stable) when equal elements must keep their relative order.

### Custom Comparators — the interview superpower

A comparator returns `true` if `a` should come **before** `b`.

```mermaid
flowchart TD
    Start["compare(a, b)"] --> Q{"Should a come<br/>before b?"}
    Q -->|return true| Before["a placed before b"]
    Q -->|return false| After["b may come before a"]
    Note["Must define a STRICT weak ordering:<br/>compare(a,a) MUST be false"]
```

```cpp
// Sort by absolute value
sort(v.begin(), v.end(), [](int a, int b) {
    return abs(a) < abs(b);
});

// Sort pairs by second descending, tie-break first ascending
vector<pair<int,int>> p;
sort(p.begin(), p.end(), [](const pair<int,int>& a, const pair<int,int>& b){
    if (a.second != b.second) return a.second > b.second; // 2nd desc
    return a.first < b.first;                              // tie: 1st asc
});

// Sort indices by the values they point to (argsort)
vector<int> idx(n);
iota(idx.begin(), idx.end(), 0);          // 0,1,2,...,n-1
sort(idx.begin(), idx.end(), [&](int i, int j){
    return values[i] < values[j];
});
```

> **Critical bug source:** Using `<=` in a comparator (e.g. `return a <= b;`) breaks the *strict weak ordering* contract and can **crash** `std::sort` (undefined behavior). Always use `<` or `>`, never `<=`/`>=`.

---

## 7. Binary Search Helpers: `lower_bound` / `upper_bound`

On a **sorted** range:

| Function | Returns iterator to... |
|---|---|
| `lower_bound(b, e, x)` | first element `>= x` |
| `upper_bound(b, e, x)` | first element `> x` |
| `binary_search(b, e, x)` | `bool`: does `x` exist? |
| `equal_range(b, e, x)` | `{lower, upper}` pair = range of `x` |

```cpp
vector<int> v = {1, 2, 2, 2, 5, 7};

int lo = lower_bound(v.begin(), v.end(), 2) - v.begin(); // index 1
int hi = upper_bound(v.begin(), v.end(), 2) - v.begin(); // index 4
int count2 = hi - lo;                                     // 3 occurrences

// Does 5 exist?
bool found = binary_search(v.begin(), v.end(), 5);       // true
```

```mermaid
flowchart LR
    A["{1, 2, 2, 2, 5, 7}"]
    A --> LB["lower_bound(2)<br/>→ index 1<br/>(first ≥ 2)"]
    A --> UB["upper_bound(2)<br/>→ index 4<br/>(first > 2)"]
    LB -.count = 4-1 = 3.-> UB
```

> **Idiom:** count of `x` = `upper_bound(x) - lower_bound(x)`. First element strictly greater than `x` = `upper_bound(x)`.

---

## 8. `next_permutation` / `prev_permutation`

Generates permutations in **lexicographic order** in-place, returning `false` when it wraps around to the smallest.

```cpp
vector<int> v = {1, 2, 3};
do {
    // process permutation v
} while (next_permutation(v.begin(), v.end()));
// Visits: 123, 132, 213, 231, 312, 321
```

This is the engine behind LeetCode #31 (Next Permutation). The algorithm:
1. Find rightmost `i` where `v[i] < v[i+1]` (the "pivot").
2. Find rightmost `j > i` where `v[j] > v[i]`.
3. Swap `v[i], v[j]`.
4. Reverse the suffix after `i`.

```mermaid
flowchart TD
    S["1 3 5 4 2"] --> Step1["Step 1: pivot = index 1 (3<5)"]
    Step1 --> Step2["Step 2: rightmost >3 in suffix is 4"]
    Step2 --> Step3["Step 3: swap 3,4 → 1 4 5 3 2"]
    Step3 --> Step4["Step 4: reverse suffix → 1 4 2 3 5"]
    Step4 --> R["Result: 1 4 2 3 5"]
```

---

## 9. Other High-Value STL Algorithms

```cpp
#include <numeric>
#include <algorithm>

// Sum
int total = accumulate(v.begin(), v.end(), 0);          // 0 = init
long big  = accumulate(v.begin(), v.end(), 0LL);        // avoid overflow!

// Min / max element
int mn = *min_element(v.begin(), v.end());
int mx = *max_element(v.begin(), v.end());
auto [mnIt, mxIt] = minmax_element(v.begin(), v.end());

// Reverse
reverse(v.begin(), v.end());

// Fill
fill(v.begin(), v.end(), 0);

// Count
int ones = count(v.begin(), v.end(), 1);

// Remove duplicates from SORTED vector (erase-remove idiom)
sort(v.begin(), v.end());
v.erase(unique(v.begin(), v.end()), v.end());

// Prefix sums (in place)
partial_sum(v.begin(), v.end(), v.begin());

// Max/min of two
int m = max(a, b);
int m3 = max({a, b, c});    // initializer list form

// Swap
swap(a, b);
```

> **Overflow trap:** `accumulate(v.begin(), v.end(), 0)` uses an `int` accumulator even if `v` holds large values. Pass `0LL` to accumulate into a `long long`.

---

## 10. Complexity Cheat Sheet

| Operation | Vector | String |
|---|---|---|
| Random access `[i]` | O(1) | O(1) |
| `push_back` / `+=` | Amortized O(1) | Amortized O(1) |
| `pop_back` | O(1) | O(1) |
| `insert`/`erase` middle | O(n) | O(n) |
| `find` (unsorted) | O(n) | O(n·m) |
| `sort` | O(n log n) | O(n log n) |
| `lower_bound` (sorted) | O(log n) | O(log n) |

---

## 11. Common Pitfalls Recap

1. **Unsigned `size()`** — never compute `v.size() - 1` on a possibly-empty vector.
2. **Comparator must be strict** — use `<`, never `<=`. `<=` → UB/crash.
3. **`accumulate` overflow** — seed with `0LL` for large sums.
4. **Iterator invalidation** — `insert`/`erase`/`push_back` (on reallocation) invalidate iterators and references. Don't hold an old iterator across a modification.
5. **`substr` is O(n)** — it copies. Avoid building solutions on repeated substring copies inside loops.
6. **Index vs value confusion** — `lower_bound` returns an *iterator*; subtract `begin()` for the index.

---

## Related Files
- Patterns: [Two Pointers](../Patterns/01_Two_Pointers.md), [Prefix Sum](../Patterns/04_Prefix_Sum_Difference_Array.md), [Binary Search](../Patterns/03_Binary_Search.md)
- Concepts: [Sorting Algorithms](Sorting_Algorithms.md)
- Problems: [Arrays & Strings](../Problems/Arrays_Strings/README.md)
