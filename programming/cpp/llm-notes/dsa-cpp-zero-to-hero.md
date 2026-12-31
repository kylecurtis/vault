# DSA in C++ — Zero to Hero (Hired)

> [!info]
> Generated with Claude Fable 5.2 (Extra)
> 
> **Data structures, algorithms, and the machine underneath them. One file.**

<br/>

> **What this is.** A single, opinionated path from *"what is a pointer?"* to *"I can pass a technical interview and write fast, correct code at work."* It covers the 20% of DSA that shows up 80% of the time, plus the low-level computer science that makes it make sense. Niche topics are left out on purpose and listed in [Chapter 27](#ch27), so you know what you are skipping.
>
> **What you need first.** You can write a loop, an `if`, and a function in any language. Everything else is here.
>
> **About the code.** All 96 C++ snippets were compiled with `g++ -std=c++20`, and the algorithms were run against tests under AddressSanitizer and UBSan.

## How to use this guide

| Marker | Meaning |
|:--:|---|
| 🧠 | **Mental model** — the picture to hold in your head |
| ⚙️ | **Under the hood** — what the machine is really doing |
| ⚠️ | **Pitfall** — a trap that bites real people in real interviews and code reviews |
| ✅ | **Best practice** — what good modern C++ looks like |
| ⏱️ | **Complexity** — time and space costs |
| 🎯 | **Interview Q&A** — click to reveal; say your answer out loud first |
| 🧪 | **Practice** — problems to solve (names match LeetCode; 🟢 easy · 🟡 medium · 🔴 hard) |

Each chapter opens with two ratings so you can prioritize: `Interviews ★★★★★` (how often it is tested) and `At work ★★★★★` (how often you will use it).

```
   READ the chapter ───► TYPE every snippet ───► CLOSE the guide and
          ▲              (no copy-paste)         REBUILD it from memory
          │                                               │
   REVIEW after 1 day,                                    ▼
   1 week, 1 month ◄──────────────────────── SOLVE the practice set
```

**Three rules that separate people who finish from people who don't:**

1. **Type, don't paste.** Your fingers learn the syntax that your eyes skip.
2. **Struggle for 25 minutes, then look.** Reading a solution after a real attempt sticks. Reading it immediately doesn't.
3. **Redo your misses.** A problem you failed and re-solved three days later is worth five new ones.

## Contents

| I · Foundations | II · Data Structures | III · Algorithms & Patterns | IV · Getting Hired |
|---|---|---|---|
| [1 · C++ Essentials](#ch1)<br>[2 · How the Machine Works](#ch2)<br>[3 · Complexity Analysis](#ch3) | [4 · Arrays & `vector`](#ch4)<br>[5 · Strings](#ch5)<br>[6 · Hash Tables](#ch6)<br>[7 · Linked Lists](#ch7)<br>[8 · Stacks, Queues, Deques](#ch8)<br>[9 · Trees & BSTs](#ch9)<br>[10 · Heaps](#ch10)<br>[11 · Tries](#ch11)<br>[12 · Graphs](#ch12) | [13 · Sorting](#ch13)<br>[14 · Binary Search](#ch14)<br>[15 · Two Pointers & Sliding Window](#ch15)<br>[16 · Prefix Sums](#ch16)<br>[17 · Recursion & Backtracking](#ch17)<br>[18 · Dynamic Programming](#ch18)<br>[19 · Greedy & Intervals](#ch19)<br>[20 · Bit Manipulation](#ch20)<br>[21 · Math Essentials](#ch21) | [22 · STL Cheat Sheet](#ch22)<br>[23 · Pattern Recognition Map](#ch23)<br>[24 · Interview Playbook](#ch24)<br>[25 · DSA at Work](#ch25)<br>[26 · Study Plan](#ch26)<br>[27 · What to Skip & Final Checklist](#ch27) |

> **Short on time?** Do chapters 1–8, 13–15, then 9, 12, 18. That is the core that most interviews draw from. The week-by-week plan is in [Chapter 26](#ch26).

---

# Part I · Foundations

<a id="ch1"></a>
## 1 · C++ Essentials for DSA

> `Interviews ★★★☆☆` · `At work ★★★★★`
>
> You don't need all of C++. You need this slice of it, cold.

### 1.1 Toolchain

```bash
g++ -std=c++20 -O2 -g -Wall -Wextra -Wshadow -fsanitize=address,undefined main.cpp -o main && ./main
```

| Flag | Why you want it |
|---|---|
| `-std=c++20` | Enables the modern features used in this guide |
| `-Wall -Wextra -Wshadow` | The compiler finds bugs for free. Fix every warning |
| `-fsanitize=address,undefined` | Catches out-of-bounds access, use-after-free, and integer overflow **at runtime**, with the exact line |
| `-O2` | Realistic speed. Remove the sanitizers when you are timing code |
| `-g` | Line numbers in sanitizer and debugger output |

### 1.2 The practice-file skeleton

```cpp
#include <bits/stdc++.h>   // GCC convenience header: pulls in the whole standard library
using namespace std;

int main() {
    ios::sync_with_stdio(false);   // faster cin / cout
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<int> a(n);
    for (int& x : a) cin >> x;

    cout << accumulate(a.begin(), a.end(), 0LL) << '\n';   // '\n', not endl (endl forces a slow flush)
}
```

> ⚠️ **Practice vs. production.** `#include <bits/stdc++.h>` and `using namespace std;` are fine in a single practice file or an interview. At work, include only what you use (`<vector>`, `<string>`, …) and write `std::` explicitly. **Every snippet in this guide assumes those two lines.**

### 1.3 Types and their limits

| Type | Size | Range | Use it for |
|---|:--:|---|---|
| `bool` | 1 byte | `true` / `false` | flags |
| `char` | 1 byte | −128 … 127 | characters (`'a'` is the number 97) |
| `int` | 4 bytes | ≈ ±2.1 × 10⁹ | the default integer |
| `long long` | 8 bytes | ≈ ±9.2 × 10¹⁸ | sums, products, anything that might exceed 2 billion |
| `size_t` | 8 bytes | 0 … 1.8 × 10¹⁹ (**unsigned**) | what `.size()` returns |
| `double` | 8 bytes | ~15 significant digits | real numbers (avoid when integers will do) |

```cpp
int a = 1'000'000, b = 1'000'000;
// long long bad = a * b;          // ❌ the multiply happens in int and overflows BEFORE the assignment
long long good = 1LL * a * b;      // ✅ promote to long long first

vector<int> v;                     // empty
// for (size_t i = 0; i <= v.size() - 1; ++i)   // ❌ 0 - 1 wraps to 18,446,744,073,709,551,615
for (int i = 0; i < (int)v.size(); ++i) {}      // ✅ cast once (or use std::ssize(v) in C++20)
```

> ⚠️ **The two integer bugs you will write this year**
> 1. **Signed overflow** is undefined behavior, not wrap-around. If the answer can exceed ~2 × 10⁹, use `long long`.
> 2. **Unsigned underflow.** `v.size() - 1` on an empty container is a gigantic positive number. Never subtract from `.size()` without thinking.
>
> Also: use `long long`, never `long`. `long` is 8 bytes on Linux and macOS but 4 on Windows.

### 1.4 Values, references, pointers

| | Syntax | Can be null? | Can be re-pointed? | Use when |
|---|---|:--:|:--:|---|
| **Value** | `T x` | — | — | Small, cheap types (`int`, `char`, pointers) |
| **Reference** | `T& x` | No | No | You want to modify the caller's object |
| **Const reference** | `const T& x` | No | No | You want to read a big object without copying it |
| **Pointer** | `T* p` | Yes | Yes | "No object" is a valid state, or you need to re-point (linked nodes) |

```cpp
void byValue(vector<int> v)             { v.push_back(1); }       // copies the whole vector: O(n)
void byRef(vector<int>& v)              { v.push_back(1); }       // modifies the caller's vector: O(1)
int  byConstRef(const vector<int>& v)   { return (int)v.size(); } // read-only, no copy
```

```cpp
int x = 42;
int* p = &x;      // p holds the ADDRESS of x
*p = 7;           // dereference: follow the address and write → x is now 7
int& r = x;       // r is another NAME for x
r = 9;            // x is now 9
p = nullptr;      // a pointer may point at nothing (always nullptr, never NULL or 0)
```

> ✅ **The parameter rule.** Cheap to copy → pass by value. Otherwise `const T&` to read, `T&` to modify. Forgetting the `&` on a `vector` parameter silently turns an O(1) call into O(n), and inside a recursive function it turns O(n) into O(n²).

### 1.5 `auto`, range-for, structured bindings

```cpp
vector<pair<string, int>> scores = {{"ana", 90}, {"bo", 85}};

for (auto p : scores) {}                  // copies every pair (and its string)
for (const auto& p : scores) {}           // ✅ read-only, no copy
for (auto& [name, score] : scores)        // ✅ structured bindings (C++17), modifies in place
    score += 5;

map<string, int> freq = {{"a", 2}};
for (const auto& [word, count] : freq)
    cout << word << ' ' << count << '\n';
```

### 1.6 Lambdas

A lambda is a function you define inline. You will pass them to `sort`, `count_if`, and priority queues constantly.

```cpp
vector<int> v = {5, 2, 8, 1};
sort(v.begin(), v.end(), [](int a, int b) { return a > b; });        // descending

int limit = 4;
auto small = count_if(v.begin(), v.end(), [&](int x) { return x < limit; });

// Recursive lambda: pass the lambda to itself
vector<vector<int>> adj(5);
vector<bool> seen(5, false);
auto dfs = [&](auto&& self, int u) -> void {
    seen[u] = true;
    for (int w : adj[u])
        if (!seen[w]) self(self, w);
};
dfs(dfs, 0);
```

| Capture | Meaning |
|---|---|
| `[]` | Captures nothing |
| `[&]` | Everything used, **by reference** (the usual choice for local helpers) |
| `[=]` | Everything used, **by copy** |
| `[x, &y]` | `x` by copy, `y` by reference |

> ⚠️ A lambda that captures by reference must not outlive the variables it captured. Returning a `[&]` lambda from a function gives you dangling references.

### 1.7 Structs, operators, templates

```cpp
struct Point {
    int x = 0, y = 0;
    bool operator<(const Point& o) const {              // needed for sort, set, and map keys
        return tie(x, y) < tie(o.x, o.y);               // compare x first, then y
    }
    bool operator==(const Point& o) const = default;    // C++20: compiler writes it
};

template <typename T>                                    // one function for every comparable type
T maxOf(const T& a, const T& b) { return a < b ? b : a; }
```

The trailing `const` on a member function promises "this does not modify the object." Only `const` member functions can be called through a `const T&`.

### 1.8 Ownership: RAII and smart pointers

**RAII** means a resource is acquired in a constructor and released in the destructor, so cleanup happens automatically when the object goes out of scope. `vector`, `string`, and smart pointers all work this way.

```cpp
// Manual: every new needs exactly one delete. Easy to leak, double-free, or dangle.
int* raw = new int(5);
delete raw;

// Modern: ownership is part of the type.
auto u = make_unique<int>(5);         // sole owner; freed automatically at scope exit
auto s = make_shared<int>(5);         // shared owner; freed when the last owner goes away
unique_ptr<int> u2 = move(u);         // ownership transfers; u is now nullptr
```

| Tool | Meaning | Use |
|---|---|---|
| `vector<T>`, `string` | Owns its elements | Your default. Most code needs no pointers at all |
| `unique_ptr<T>` | Exactly one owner | Tree and list nodes, polymorphic objects |
| `shared_ptr<T>` | Reference-counted owners | Only when ownership is truly shared |
| `T*`, `T&` | **Non-owning** observer | Pointing at something another object owns |

> **Interviews vs. production.** Interview platforms hand you raw `ListNode*` and `TreeNode*` built with `new`. Use them as given there. In production, a raw `new` or `delete` is a code-review flag.

### 1.9 Move semantics in 90 seconds

```cpp
vector<int> a(1'000'000);
vector<int> b = a;               // COPY: allocate and copy one million ints, O(n)
vector<int> c = move(a);         // MOVE: steal a's buffer pointer, O(1). a is left empty but valid

vector<string> names;
string s = "hello";
names.push_back(s);              // copies s
names.push_back(move(s));        // moves s (s is now unspecified, usually empty)
names.emplace_back(5, 'x');      // constructs "xxxxx" directly inside the vector
```

> ✅ Returning a local `vector` or `string` from a function is free: the compiler moves it or elides the copy entirely. Never write `return std::move(local);` because it blocks that optimization.

### 🎯 Interview Q&A

<details>
<summary><b>Pointer vs. reference: what is the difference?</b></summary>

A reference is an alias. It must be bound when created, cannot be null, and cannot be re-bound. A pointer is a variable that stores an address: it can be null, can be re-pointed, and supports arithmetic. Prefer references; use pointers when "nothing" is a valid state or you must re-point, as in linked structures.

</details>

<details>
<summary><b>What is RAII and why does it matter?</b></summary>

Resource Acquisition Is Initialization: tie a resource (memory, file, lock) to an object's lifetime. The constructor acquires it and the destructor releases it. Because destructors run automatically at scope exit, including during exceptions and early returns, leaks become structurally impossible instead of something you have to remember.

</details>

<details>
<summary><b><code>unique_ptr</code> vs. <code>shared_ptr</code>?</b></summary>

`unique_ptr` has one owner, cannot be copied (only moved), and has zero overhead compared with a raw pointer. `shared_ptr` keeps an atomic reference count in a separate control block, so copies cost more and cycles leak unless you break them with `weak_ptr`. Default to `unique_ptr`.

</details>

<details>
<summary><b><code>push_back</code> vs. <code>emplace_back</code>?</b></summary>

`push_back(x)` takes an existing object and copies or moves it in. `emplace_back(args...)` forwards the arguments and constructs the element in place, skipping the temporary. For an object you already have they are equivalent; `emplace_back` wins when you would otherwise build a temporary, such as `v.emplace_back(1, "a")` for a `vector<pair<int, string>>`.

</details>

<details>
<summary><b>Why <code>'\n'</code> instead of <code>endl</code>?</b></summary>

`endl` writes a newline **and** flushes the output buffer. Flushing on every line can make output-heavy programs many times slower. Use `'\n'` and let the buffer flush by itself.

</details>

---

<a id="ch2"></a>
## 2 · How the Machine Works

> `Interviews ★★★☆☆` · `At work ★★★★★`
>
> Data structures are just different ways of arranging bytes in memory. Once you can see the bytes, every complexity table stops being something to memorize.

### 2.1 🧠 The memory layout of a running program

```
  high addresses
 ┌────────────────────────────┐
 │           STACK            │  local variables, function call frames
 │             │              │  automatic, very fast, small (about 1–8 MB)
 │             ▼              │
 │                            │
 │             ▲              │
 │             │              │
 │            HEAP            │  new / malloc, and the element buffers of vector, string, map…
 │                            │  flexible and large, but slower and scattered
 ├────────────────────────────┤
 │      STATIC / GLOBAL       │  global and static variables (zero-initialized)
 ├────────────────────────────┤
 │        CODE (text)         │  your compiled machine instructions (read-only)
 └────────────────────────────┘
  low addresses
```

| | Stack | Heap |
|---|---|---|
| **Allocation cost** | One pointer bump (≈ free) | Allocator search plus bookkeeping (tens of nanoseconds or more) |
| **Lifetime** | Until the enclosing `}` | Until `delete`, or until the owning object is destroyed |
| **Size limit** | ~8 MB on Linux and macOS, ~1 MB on Windows | Limited by RAM |
| **Who frees it** | Automatic | You, or better, an RAII owner |
| **Typical bug** | Stack overflow | Leak, use-after-free, double free |

### 2.2 ⚙️ The call stack and recursion

Each function call pushes a **stack frame** holding its parameters, local variables, and the return address. Returning pops it.

```cpp
int factorial(int n) {
    if (n <= 1) return 1;              // base case
    return n * factorial(n - 1);       // each call pushes a new frame
}
```

```
  factorial(3) called from main — the stack at its deepest point:

 ┌─────────────────────┐
 │ factorial(1)   n=1  │ ◄── top: returns 1
 ├─────────────────────┤
 │ factorial(2)   n=2  │     waiting on factorial(1)
 ├─────────────────────┤
 │ factorial(3)   n=3  │     waiting on factorial(2)
 ├─────────────────────┤
 │ main()              │
 └─────────────────────┘
```

> ⚠️ **Stack overflow.** Recursion depth costs memory. A depth of ~10⁴ is normally safe; ~10⁵–10⁶ can crash (a segfault with no error message), depending on frame size. A skewed tree or a 10⁵-node linked list can reach that. The fix is an iterative version with an explicit `stack` or `vector`.
>
> The same limit applies to big local arrays: `int grid[5000][5000];` inside a function is 100 MB on a stack that holds 8. Use a `vector`.

### 2.3 ⚙️ What a `vector` really is

```
   vector<int> v = {10, 20, 30, 40};   v.reserve(8);

   STACK  (the vector object, 24 bytes)        HEAP  (the elements)
  ┌───────────────┐                           ┌────┬────┬────┬────┬────┬────┬────┬────┐
  │ data pointer ─┼─────────────────────────► │ 10 │ 20 │ 30 │ 40 │    │    │    │    │
  │ size     = 4  │                           └────┴────┴────┴────┴────┴────┴────┴────┘
  │ capacity = 8  │                            [0]  [1]  [2]  [3]  └ reserved, unused ┘
  └───────────────┘
```

The object you declare is tiny. The elements live in **one contiguous heap block**. That single fact explains why indexing is O(1), why iteration is fast, and why growing sometimes has to move everything.

### 2.4 ⚙️ Why indexing is O(1): pointer arithmetic

```cpp
int arr[4] = {10, 20, 30, 40};
int* p = arr;                 // an array name converts to a pointer to its first element
cout << *(p + 2) << '\n';     // 30. arr[i] literally means *(arr + i)
```

`arr[i]` compiles to `base_address + i * sizeof(int)`: one multiply and one add, regardless of `i`. That is also why indices start at 0 (the first element is zero steps from the base).

### 2.5 ⚙️ The CPU cache: why Big-O is not the whole story

RAM is slow compared with the CPU, so processors keep recently used memory in small, fast caches. Memory is fetched in **64-byte cache lines**, and the CPU predicts and pre-loads sequential access.

| Where the data is | Rough access time |
|---|---|
| L1 cache | ~1 ns |
| L2 cache | ~4 ns |
| L3 cache | ~10–40 ns |
| Main memory (a "cache miss") | ~100 ns |

```
 vector<int>   [1][2][3][4][5][6][7][8]…            16 ints per cache line → about 1 miss per 16 elements

 list<int>     [1|•]───► … [2|•]───► … [3|•]───►    every node lives somewhere else → up to 1 miss PER element
```

Both traversals are O(n). On large data the vector is often 10× faster or more.

> ✅ **Default to contiguous containers** (`vector`, `string`, `array`). Reach for node-based ones (`list`, `map`, `set`) only when you need what they offer. This is the most useful practical performance rule in this guide.

### 2.6 ⚙️ How integers and floats are stored

- An `int` is 32 bits in **two's complement**: the top bit carries a negative weight. In 8 bits, `5 = 00000101` and `-5 = 11111011` (flip the bits, add one).
- `INT_MAX = 2,147,483,647 ≈ 2.1 × 10⁹`. Memorize "about two billion."
- **Signed overflow is undefined behavior.** Unsigned overflow wraps around modulo 2ⁿ.
- A `double` is a binary fraction, so `0.1 + 0.2 != 0.3`. Never compare floating-point values with `==`. Use `abs(a - b) < 1e-9`, or better, stay in integers.

### 2.7 ⚙️ Struct layout and padding

The compiler aligns each member to a multiple of its own size, inserting padding where necessary.

```cpp
struct Loose { char a; double b; char c; };   // 1 + 7 pad + 8 + 1 + 7 pad = 24 bytes
struct Tight { double b; char a; char c; };   // 8 + 1 + 1 + 6 pad         = 16 bytes
```

> ✅ Order members from largest to smallest. With a million of these in a `vector`, that reordering saves 8 MB and fits 50% more objects in every cache line.

### 2.8 ⚠️ The memory-bug hall of fame

| Bug | What happened | Classic cause |
|---|---|---|
| **Out-of-bounds** | Read or wrote past the end of an array | `v[v.size()]`, off-by-one loops |
| **Dangling reference / pointer** | Used an object after it was destroyed | Returning `&local`; holding `v[0]` across a `push_back` |
| **Use-after-free** | Used heap memory after `delete` | Two raw pointers to one object |
| **Double free** | Deleted the same memory twice | Copying a class that owns a raw pointer |
| **Memory leak** | Never freed heap memory | `new` without `delete`, early `return` |
| **Uninitialized read** | Read a variable before writing it | `int x; cout << x;` |
| **Null dereference** | Followed a null pointer | `node->next->val` without checking `node->next` |

```cpp
vector<int> v = {1, 2, 3};
int& first = v[0];        // a reference INTO the vector's heap buffer
v.push_back(4);           // buffer is full → vector allocates a new one and frees the old
// cout << first;         // ❌ `first` now refers to freed memory (undefined behavior)
```

All of these are **undefined behavior**: the program may crash, print garbage, or appear to work until the demo. Sanitizers (`-fsanitize=address,undefined`) turn "appears to work" into an immediate, precise error. Use them on every practice problem.

### 🎯 Interview Q&A

<details>
<summary><b>Stack vs. heap?</b></summary>

The stack holds function frames: allocation is a pointer bump, lifetime ends at the closing brace, and size is limited to a few megabytes. The heap is for data whose size or lifetime is not known at compile time: allocation goes through an allocator and is slower, lifetime is controlled by the program, and size is limited by RAM. A `vector` object sits on the stack while its elements sit on the heap.

</details>

<details>
<summary><b>Two loops are both O(n). Why can one be 10× faster?</b></summary>

Memory locality. Traversing a contiguous array touches memory sequentially, so each cache line serves many elements and the prefetcher stays ahead. Traversing a linked list chases pointers to unrelated addresses, so nearly every step can miss the cache. Big-O counts operations and treats each memory access as equal; hardware does not.

</details>

<details>
<summary><b>What is undefined behavior?</b></summary>

Code the C++ standard places no requirements on: out-of-bounds access, signed overflow, dereferencing null or dangling pointers, reading uninitialized variables. The compiler is allowed to assume it never happens, so the result can be a crash, wrong output, or apparently correct output that breaks under a different optimization level.

</details>

<details>
<summary><b>What is a memory leak, and how do you prevent one in C++?</b></summary>

Heap memory that is never freed because the last pointer to it was lost. Prevent it by not owning memory manually: use containers and `unique_ptr` so destructors do the freeing, and verify with AddressSanitizer or Valgrind.

</details>

<details>
<summary><b>What causes a segmentation fault?</b></summary>

Accessing memory the process is not allowed to touch. Usual causes: dereferencing a null or dangling pointer, indexing far out of bounds, or overflowing the stack with deep recursion.

</details>

---

<a id="ch3"></a>
## 3 · Complexity Analysis

> `Interviews ★★★★★` · `At work ★★★★☆`
>
> Every interview answer ends with "What's the time and space complexity?" This chapter makes that question easy.

### 3.1 🧠 The idea

Big-O describes **how the work grows as the input grows**, ignoring constant factors and smaller terms. `3n² + 10n + 7` is O(n²), because for large `n` the `n²` term is all that matters.

| Notation | Meaning | Used in interviews as |
|---|---|---|
| **O(f)** | Grows no faster than `f` (upper bound) | "worst case," nearly always |
| **Ω(f)** | Grows at least as fast as `f` (lower bound) | rarely |
| **Θ(f)** | Grows exactly like `f` (tight bound) | when being precise |

### 3.2 ⏱️ The classes you will meet

| Big-O | Name | Typical source | Steps when n = 1,000,000 |
|---|---|---|---|
| O(1) | constant | array index, hash lookup | 1 |
| O(log n) | logarithmic | binary search, balanced tree | ~20 |
| O(n) | linear | one pass | 1,000,000 |
| O(n log n) | linearithmic | sorting | ~20,000,000 |
| O(n²) | quadratic | all pairs, nested loops | 10¹² (too slow) |
| O(2ⁿ) | exponential | all subsets | hopeless beyond n ≈ 25 |
| O(n!) | factorial | all permutations | hopeless beyond n ≈ 11 |

### 3.3 ⏱️ Reading the constraints backwards

A computer does roughly **10⁸ simple operations per second**. The input size in the problem statement therefore tells you which complexity the author expects.

| If n is at most… | You can afford… | Which usually means… |
|---|---|---|
| 10 – 12 | O(n!) | permutations, brute-force backtracking |
| 20 – 25 | O(2ⁿ) | subsets, bitmasks |
| 500 | O(n³) | triple loops |
| 5,000 | O(n²) | double loops, 2-D DP |
| 10⁵ – 10⁶ | O(n log n) | sorting, heaps, binary search |
| 10⁷ – 10⁸ | O(n) | one pass, hashing, two pointers |
| 10⁹ and beyond | O(log n) or O(1) | binary search on the answer, math |

### 3.4 How to calculate it

```cpp
int n = 1000, m = 500;
long long ops = 0;

for (int i = 0; i < n; ++i) ++ops;                 // O(n)        one loop

for (int i = 0; i < n; ++i)                        // O(n²)       nested loops multiply
    for (int j = i + 1; j < n; ++j) ++ops;         //             (n(n-1)/2 is still n²)

for (int i = 1; i < n; i *= 2) ++ops;              // O(log n)    i doubles → about log₂(n) steps

for (int i = 0; i < n; ++i)                        // O(n log n)  linear × logarithmic
    for (int j = 1; j < n; j *= 2) ++ops;

for (int i = 0; i < n; ++i) ++ops;                 // O(n + m)    sequential loops add;
for (int j = 0; j < m; ++j) ++ops;                 //             different inputs keep different letters
```

**Four rules cover nearly everything:**

1. **Sequential steps add**, nested steps multiply.
2. **Drop constants and smaller terms**: O(2n + 5) → O(n); O(n² + n) → O(n²).
3. **Halving (or doubling) gives log n.**
4. **Recursion: (branches)^(depth) calls**, unless memoized. Two branches at depth `n` is O(2ⁿ).

> ⚠️ **Nested loops are not always O(n²).** In two-pointer and sliding-window code the inner `while` advances a pointer that never moves backward, so it runs at most `n` times *in total*. Count how many times each pointer can move, not how many loops you see.

### 3.5 Amortized analysis

Some operations are usually cheap and occasionally expensive. **Amortized** cost is the average over a long sequence.

`vector::push_back` is the standard example. When the buffer is full, the vector allocates one twice as large and moves everything over, which costs O(n). But doubling means that happens only at sizes 1, 2, 4, 8, …, so `n` pushes cost `n + (1 + 2 + 4 + … + n) < 3n` in total: **O(1) amortized** per push.

### 3.6 Space complexity

Count the **extra** memory your algorithm allocates, as a function of input size.

- A hash set of the input: O(n). A fixed 26-element count array: O(1).
- **Recursion uses stack space proportional to its maximum depth.** A recursive DFS on a tree is O(height) space even though it declares no containers.

### 3.7 Recurrences worth recognizing

| Recurrence | Solves to | Example |
|---|---|---|
| T(n) = T(n/2) + O(1) | O(log n) | binary search |
| T(n) = T(n−1) + O(1) | O(n) | walking a list recursively |
| T(n) = 2T(n/2) + O(1) | O(n) | visiting every node of a tree |
| T(n) = 2T(n/2) + O(n) | O(n log n) | merge sort |
| T(n) = T(n−1) + O(n) | O(n²) | quicksort's worst case |
| T(n) = 2T(n−1) + O(1) | O(2ⁿ) | naive Fibonacci, subsets |

### 3.8 ⚠️ Hidden costs in innocent-looking C++

| This looks O(1)… | …but costs | Do this instead |
|---|---|---|
| `s = s + c` in a loop | O(n) each time → O(n²) overall | `s += c` |
| `s.substr(i, len)`, `a + b` on strings | O(length) | `string_view`, or pass indices |
| `v.insert(v.begin(), x)`, `v.erase(v.begin())` | O(n) shift | `deque`, or process in reverse |
| Passing a `vector` or `string` by value | O(n) copy per call | `const T&` |
| `find(v.begin(), v.end(), x)` | O(n) | `unordered_set` when called repeatedly |
| `std::lower_bound(s.begin(), s.end(), x)` on a `set` | O(n) | `s.lower_bound(x)` |
| `unordered_map` operations | O(n) in the worst case | usually fine; know that it exists |
| `pow(2, 40)` | returns a `double` and can round | integer arithmetic or bit shifts |

### 🎯 Interview Q&A

<details>
<summary><b>What does "amortized O(1)" mean? Give an example.</b></summary>

Averaged over any long sequence of operations, the cost per operation is constant even though a single operation may be expensive. `vector::push_back` occasionally reallocates in O(n), but because capacity doubles each time, the total cost of `n` pushes is O(n), so each is O(1) amortized. It is a guarantee about sequences, not about luck.

</details>

<details>
<summary><b>Is an O(n) algorithm always faster than an O(n²) one?</b></summary>

No. Big-O describes growth for large `n` and hides constants. For small inputs a simple quadratic algorithm with excellent locality can win, which is why real sort implementations switch to insertion sort for ranges of a few dozen elements.

</details>

<details>
<summary><b>What is the complexity of naive recursive Fibonacci, and how do you fix it?</b></summary>

Each call makes two more, with depth `n`, so time is O(2ⁿ) and space is O(n) for the stack. The same subproblems are recomputed over and over. Caching each result (memoization) or filling a table bottom-up makes it O(n) time; keeping only the last two values makes it O(1) space.

</details>

<details>
<summary><b>Best, average, and worst case: which one do you report?</b></summary>

Worst case by default, and mention the others when they differ in an important way. Quicksort is O(n log n) on average and O(n²) in the worst case. Hash-table lookup is O(1) on average and O(n) in the worst case.

</details>

<details>
<summary><b>What is the space complexity of a recursive function with no local containers?</b></summary>

O(maximum recursion depth), because each active call keeps a frame on the stack. For a balanced tree that is O(log n); for a degenerate tree or a linked list it is O(n).

</details>

---

# Part II · Data Structures

<a id="ch4"></a>
## 4 · Arrays & `std::vector`

> `Interviews ★★★★★` · `At work ★★★★★`
>
> The most important data structure in computing. Most interview problems are array problems, and `vector` is the right container in most production code.

### 4.1 🧠 Three kinds of array

| | C array `int a[5]` | `std::array<int, 5>` | `std::vector<int>` |
|---|---|---|---|
| Size | Fixed at compile time | Fixed at compile time | Grows at runtime |
| Lives | Where declared (usually stack) | Where declared | Elements on the heap |
| Knows its size | No (decays to a pointer) | `.size()` | `.size()` |
| Use | Legacy code, lookup tables | Small fixed tables such as `array<int, 26>` | **Everything else** |

### 4.2 ⏱️ The `vector` API you need

| Operation | Code | Cost |
|---|---|:--:|
| Create | `vector<int> v;` · `v(n)` zeros · `v(n, -1)` · `v = {1, 2, 3}` | O(n) |
| Read / write | `v[i]` unchecked · `v.at(i)` checked, throws | O(1) |
| First / last | `v.front()` · `v.back()` | O(1) |
| Append | `v.push_back(x)` · `v.emplace_back(args...)` | O(1)* |
| Remove last | `v.pop_back()` | O(1) |
| Insert / erase elsewhere | `v.insert(it, x)` · `v.erase(it)` | **O(n)** |
| Size | `v.size()` · `v.empty()` | O(1) |
| Pre-allocate | `v.reserve(n)` (capacity only) | O(n) |
| Resize | `v.resize(n)` (changes size) | O(n) |
| Empty it | `v.clear()` (capacity kept) | O(n) |
| 2-D grid | `vector<vector<int>> g(rows, vector<int>(cols, 0));` | O(rows · cols) |

<sub>* amortized, see [3.5](#ch3)</sub>

### 4.3 ⚙️ Growth and reallocation

```cpp
vector<int> v;
size_t lastCap = 0;
for (int i = 0; i < 100; ++i) {
    v.push_back(i);
    if (v.capacity() != lastCap) {             // a reallocation just happened
        lastCap = v.capacity();
        cout << "size " << v.size() << " -> capacity " << lastCap << '\n';
    }
}
// GCC and Clang print capacities 1, 2, 4, 8, 16, 32, 64, 128.  MSVC grows by 1.5× instead.
```

Every reallocation allocates a bigger block, moves every element, and frees the old block.

| | `reserve(n)` | `resize(n)` |
|---|---|---|
| Changes `size()` | No | Yes |
| Creates elements | No | Yes (zero or default) |
| Typical use | "I'm about to `push_back` n items" | "I want n slots to index right now" |

> ✅ When you know the final size, `reserve` it. One allocation instead of ~log₂(n), and no reallocation surprises.

### 4.4 ⚠️ Iterator and reference invalidation

| After this operation… | …these are invalid |
|---|---|
| `push_back`, `emplace_back` | **Everything**, if it reallocated (assume it did) |
| `insert`, `erase` | Everything at or after that position |
| `reserve`, `resize`, `clear`, assignment | Everything |
| `pop_back` | Only the last element |

> ✅ **Hold indices, not iterators or references, across anything that changes a vector's size.** An index survives reallocation. A pointer into the old buffer does not.

### 4.5 Grids and 2-D arrays

`vector<vector<int>>` is a vector of separately allocated rows: convenient, and fine for interviews. For performance-sensitive code, one flat `vector<int>` indexed as `r * cols + c` keeps the whole grid contiguous.

Grid problems reuse one idiom, the **direction array**:

```cpp
int countLandNeighbors(const vector<vector<int>>& grid, int r, int c) {
    static const int dr[4] = {-1, 1, 0, 0};
    static const int dc[4] = {0, 0, -1, 1};
    int rows = grid.size(), cols = grid[0].size(), count = 0;
    for (int d = 0; d < 4; ++d) {
        int nr = r + dr[d], nc = c + dc[d];
        if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;   // bounds check FIRST
        count += grid[nr][nc];
    }
    return count;
}
```

### 4.6 Removing elements correctly

```cpp
vector<int> v = {1, 2, 3, 4, 5, 6};

erase_if(v, [](int x) { return x % 2 == 0; });         // C++20: v = {1, 3, 5}

v.erase(remove(v.begin(), v.end(), 3), v.end());        // pre-C++20 "erase–remove" idiom: v = {1, 5}
```

`remove` does not remove anything: it shifts the keepers to the front and returns where the leftovers begin. `erase` then chops them off. Both lines are O(n). Calling `v.erase(it)` inside a loop is O(n²) and easy to get wrong.

### 4.7 A pattern to know by heart: Kadane's algorithm

Maximum sum of a contiguous subarray in one pass:

```cpp
int maxSubArray(const vector<int>& a) {
    int best = a[0], cur = a[0];
    for (size_t i = 1; i < a.size(); ++i) {
        cur = max(a[i], cur + a[i]);    // extend the current run, or start fresh here
        best = max(best, cur);
    }
    return best;
}
```

### 4.8 ⚠️ Pitfalls

- **Parentheses vs. braces.** `vector<int> v(5, 2)` is five 2s. `vector<int> v{5, 2}` is the two elements 5 and 2.
- **`vector<bool>` is not a normal vector.** It packs bits, so `v[i]` returns a proxy object, not a `bool&`. It works for visited-flags; use `vector<char>` when you need real references or raw speed.
- **`accumulate(v.begin(), v.end(), 0)` sums in `int`** because of the type of that `0`. Write `0LL`.
- **`front()`, `back()`, `pop_back()` on an empty vector** are undefined behavior, not exceptions.
- **`v.size() - 1`** underflows when `v` is empty (see [1.3](#ch1)).

### 🎯 Interview Q&A

<details>
<summary><b>How does a dynamic array grow, and why is <code>push_back</code> O(1) amortized?</b></summary>

It keeps a buffer larger than the current size. When the buffer fills, it allocates one a constant factor larger (typically 2×), moves the elements, and frees the old buffer. Because capacity grows geometrically, the total number of element moves across `n` pushes is bounded by a geometric series that sums to O(n), so the average per push is O(1). Growing by a fixed amount instead would make it O(n) per push.

</details>

<details>
<summary><b>Implement a minimal dynamic array.</b></summary>

```cpp
template <typename T>
class DynArray {
    T* data_ = nullptr;
    size_t size_ = 0, cap_ = 0;

    void grow() {
        size_t newCap = cap_ ? cap_ * 2 : 1;
        T* bigger = new T[newCap];
        for (size_t i = 0; i < size_; ++i) bigger[i] = std::move(data_[i]);
        delete[] data_;
        data_ = bigger;
        cap_ = newCap;
    }
public:
    DynArray() = default;
    ~DynArray() { delete[] data_; }
    DynArray(const DynArray&) = delete;              // owning a raw pointer: forbid copying
    DynArray& operator=(const DynArray&) = delete;   // (or implement all five special members)

    void push_back(const T& x) {
        if (size_ == cap_) grow();
        data_[size_++] = x;
    }
    void pop_back() { --size_; }
    T& operator[](size_t i) { return data_[i]; }
    const T& operator[](size_t i) const { return data_[i]; }
    size_t size() const { return size_; }
};
```

Talking points: geometric growth, the destructor, and why copying must be deleted or implemented (the "rule of five") so two objects never `delete[]` the same buffer.

</details>

<details>
<summary><b><code>size()</code> vs. <code>capacity()</code>? <code>reserve</code> vs. <code>resize</code>?</b></summary>

Size is how many elements exist; capacity is how many fit before the next reallocation. `reserve(n)` raises capacity without creating elements. `resize(n)` changes the size, constructing or destroying elements as needed.

</details>

<details>
<summary><b>When would you choose a linked list over a vector?</b></summary>

Rarely. When you need iterators and references that stay valid across insertions and removals, or O(1) splicing of whole ranges, as in an LRU cache. For plain "insert in the middle" workloads, a vector usually still wins on real hardware because shifting contiguous memory is cheaper than chasing pointers.

</details>

### 🧪 Practice

- [ ] 🟢 Best Time to Buy and Sell Stock
- [ ] 🟢 Move Zeroes
- [ ] 🟢 Merge Sorted Array
- [ ] 🟡 Maximum Subarray
- [ ] 🟡 Rotate Array
- [ ] 🟡 Product of Array Except Self
- [ ] 🟡 Spiral Matrix
- [ ] 🟡 Rotate Image

---

<a id="ch5"></a>
## 5 · Strings

> `Interviews ★★★★★` · `At work ★★★★★`
>
> A `std::string` is a `vector<char>` with text-specific helpers. Everything from Chapter 4 applies.

### 5.1 ⚙️ Inside `std::string`

Same layout as a vector (pointer, size, capacity) plus one optimization: **SSO (small string optimization)**. Short strings, up to 15 characters in GCC and MSVC and 22 in Clang's libc++, are stored inside the string object itself with no heap allocation.

### 5.2 ⏱️ The API you need

| Task | Code | Cost |
|---|---|:--:|
| Length | `s.size()` (or `s.length()`) | O(1) |
| Append | `s += "abc"` · `s.push_back('c')` | O(1)* per char |
| Remove last | `s.pop_back()` | O(1) |
| Substring | `s.substr(pos, len)` (**length**, not end index) | O(len) |
| Find | `s.find("ab")` → index or `string::npos` | O(n · m) |
| Compare | `s == t` · `s < t` (lexicographic) | O(n) |
| Reverse / sort | `reverse(s.begin(), s.end())` · `sort(s.begin(), s.end())` | O(n) / O(n log n) |
| Number ↔ string | `to_string(42)` · `stoi("42")` · `stoll("9000000000")` | O(digits) |

### 5.3 Characters are small integers

```cpp
char c = 'd';
int  index = c - 'a';                 // 3     maps 'a'..'z' to 0..25
char upper = c - 'a' + 'A';           // 'D'   (or toupper(c))
int  digit = '7' - '0';               // 7
bool alpha = isalpha(static_cast<unsigned char>(c));   // also isdigit, isalnum, isspace, tolower
```

Worth memorizing: `'0'` = 48, `'A'` = 65, `'a'` = 97.

### 5.4 The frequency-array pattern

When keys are lowercase letters, a 26-slot array beats any hash map.

```cpp
bool isAnagram(const string& s, const string& t) {
    if (s.size() != t.size()) return false;
    array<int, 26> freq{};                      // zero-initialized
    for (char c : s) ++freq[c - 'a'];
    for (char c : t)
        if (--freq[c - 'a'] < 0) return false;  // t has a letter s doesn't
    return true;
}
```

### 5.5 `string_view`: read-only access without copying

A `string_view` is a pointer plus a length that looks at someone else's characters. It never allocates.

```cpp
bool startsWith(string_view s, string_view prefix) {     // accepts std::string and "literals", copies nothing
    return s.substr(0, prefix.size()) == prefix;          // string_view::substr is O(1)
}
// C++20 has this built in: s.starts_with(prefix), s.ends_with(suffix)
```

> ✅ Take read-only string parameters as `string_view` (or `const string&`).
>
> ⚠️ A `string_view` does not own its data. Never return one that points at a local `string`, and never store one that outlives its source.

### 5.6 Splitting and building

```cpp
string line = "the quick brown fox", word;
istringstream words(line);
vector<string> tokens;
while (words >> word) tokens.push_back(word);          // split on whitespace

string csv = "a,b,c", cell;
istringstream cells(csv);
while (getline(cells, cell, ',')) tokens.push_back(cell);   // split on a delimiter

string out;
out.reserve(64);
for (int i = 0; i < 5; ++i) out += to_string(i);       // += appends in place. `out = out + x` copies everything each time
```

### 5.7 Two pointers on a string

```cpp
bool isPalindrome(string_view s) {
    int l = 0, r = (int)s.size() - 1;
    while (l < r)
        if (s[l++] != s[r--]) return false;
    return true;
}
```

### 5.8 ⚠️ Pitfalls

- **`find` returns `string::npos`**, not −1. Write `if (s.find(x) != string::npos)`.
- **`substr(pos, len)`** takes a length. Java and JavaScript take an end index; this trips up everyone who switches.
- **`"abc" + "def"` does not compile**, and `"abc" + 1` compiles into pointer arithmetic (it yields `"bc"`). Make one side a `std::string` first.
- **`s[i]` is a `char`.** To get a one-character string: `string(1, s[i])`.
- **`stoi` throws** on bad input or overflow. Validate first in interview code that parses.
- **Substring matching.** `s.find(t)` is all you need in practice. KMP and Rabin–Karp give guaranteed O(n + m); know that they exist, but you will rarely be asked to code them.

### 🎯 Interview Q&A

<details>
<summary><b>Why can building a string in a loop be O(n²)?</b></summary>

`s = s + piece` creates a brand-new string and copies all existing characters every iteration: 1 + 2 + … + n copies. `s += piece` appends into the existing buffer with amortized O(1) per character, exactly like `vector::push_back`.

</details>

<details>
<summary><b><code>std::string</code> vs. <code>string_view</code> vs. <code>const char*</code>?</b></summary>

`string` owns its characters and manages their memory. `const char*` is a raw pointer to a null-terminated C string with no length information. `string_view` is a non-owning pointer-and-length pair: it is cheap to copy, can refer to part of a string, and works with both of the others, but it is only valid while the underlying characters are alive.

</details>

<details>
<summary><b>What is the small string optimization?</b></summary>

Implementations reserve a small buffer inside the string object and store short strings there instead of on the heap. This avoids an allocation and a pointer chase for the very common case of short strings. A consequence: moving a short string copies its characters, and pointers into it are invalidated by a move.

</details>

### 🧪 Practice

- [ ] 🟢 Valid Anagram
- [ ] 🟢 Valid Palindrome
- [ ] 🟢 Longest Common Prefix
- [ ] 🟡 Reverse Words in a String
- [ ] 🟡 Longest Palindromic Substring
- [ ] 🟡 String to Integer (atoi)

---

<a id="ch6"></a>
## 6 · Hash Tables

> `Interviews ★★★★★` · `At work ★★★★★`
>
> The single most useful tool for turning O(n²) into O(n). When stuck in an interview, ask: "Would a hash map help?"

### 6.1 🧠 How a hash table works

```
  key "cat" ──► hash("cat") = 7739201 ──► 7739201 % 8 = 1 ──► bucket 1

  buckets
  ┌───┐
  │ 0 │──► ["dog", 3]
  │ 1 │──► ["cat", 5]
  │ 2 │
  │ 3 │──► ["emu", 9] ──► ["ant", 1]     ◄── collision: two keys, same bucket
  │ … │
  └───┘
```

1. A **hash function** turns the key into a large integer.
2. That integer modulo the bucket count picks a **bucket**.
3. Different keys can land in the same bucket: a **collision**.

| Collision strategy | How | Used by |
|---|---|---|
| **Separate chaining** | Each bucket holds a linked list of entries | `std::unordered_map` / `unordered_set` |
| **Open addressing** | On collision, probe other slots of one flat array | Faster third-party C++ maps (Abseil, Folly, Boost); Python's `dict`; Rust's `HashMap` |

**Load factor** = entries ÷ buckets. When it passes a threshold (1.0 by default), the table **rehashes**: it allocates more buckets and re-inserts everything, an O(n) step that makes insertion O(1) *amortized*.

### 6.2 ⏱️ Complexity

| Operation | Average | Worst case |
|---|:--:|:--:|
| Insert, find, erase | O(1) | O(n), when many keys collide |
| Iterate everything | O(n) | O(n) |

### 6.3 The API you need

```cpp
unordered_map<string, int> age;
age["ana"] = 30;                         // insert or overwrite
age["bo"]++;                             // operator[] creates missing keys with value 0, which is handy for counting
if (age.count("cy")) {}                  // 0 or 1
if (age.contains("cy")) {}               // C++20, reads better
if (auto it = age.find("ana"); it != age.end())        // one lookup, then use the iterator
    cout << it->first << " is " << it->second << '\n';
age.erase("bo");
for (const auto& [name, years] : age) {} // iteration order is ARBITRARY

unordered_set<int> seen;
if (seen.insert(42).second) {}           // .second is true when 42 was newly inserted
```

### 6.4 `unordered_map` vs. `map`

| | `unordered_map` / `unordered_set` | `map` / `set` |
|---|---|---|
| Built on | Hash table | Balanced binary search tree (red-black) |
| Find / insert / erase | O(1) average, O(n) worst | O(log n) guaranteed |
| Iteration order | Arbitrary | **Sorted by key** |
| "Smallest key ≥ x", min, max | Not available | `lower_bound`, `begin()`, `rbegin()` |
| Key must support | `hash` and `==` | `<` |
| **Choose it when** | You only need lookups (the default) | You need order, ranges, or nearest keys |

### 6.5 Custom keys

`pair`, `tuple`, and your own structs have no default hash. Three options, simplest first:

```cpp
// 1. Encode the key as a single integer:   long long key = 1LL * row * cols + col;
// 2. Use an ordered container instead:     set<pair<int, int>> visited;   (O(log n), no hash needed)
// 3. Supply a hash:
struct PairHash {
    size_t operator()(const pair<int, int>& p) const {
        uint64_t key = ((uint64_t)(uint32_t)p.first << 32) | (uint32_t)p.second;
        return hash<uint64_t>()(key);
    }
};
unordered_set<pair<int, int>, PairHash> visited;
```

### 6.6 Core patterns

**① Complement lookup.** "Have I already seen the thing that completes this one?"

```cpp
vector<int> twoSum(const vector<int>& nums, int target) {
    unordered_map<int, int> indexOf;                     // value → index
    for (int i = 0; i < (int)nums.size(); ++i) {
        auto it = indexOf.find(target - nums[i]);
        if (it != indexOf.end()) return {it->second, i};
        indexOf[nums[i]] = i;                            // insert AFTER checking, so i never pairs with itself
    }
    return {};
}
```

**② Group by a canonical key.** Items that should be grouped must map to the same key.

```cpp
vector<vector<string>> groupAnagrams(const vector<string>& words) {
    unordered_map<string, vector<string>> groups;
    for (const string& w : words) {
        string key = w;
        sort(key.begin(), key.end());                    // "tea" and "eat" both become "aet"
        groups[key].push_back(w);
    }
    vector<vector<string>> out;
    for (auto& [key, group] : groups) out.push_back(move(group));
    return out;
}
```

**③ Frequency counting** (`++count[x]`), **④ de-duplication** (`unordered_set`), and **⑤ prefix sum + map** ([Chapter 16](#ch16)) complete the set.

### 6.7 ⚠️ Pitfalls

- **`m[key]` inserts.** Merely reading `m[k]` creates the key if it is missing, which silently grows the map and breaks "does it exist?" logic. Use `find`, `contains`, or `at` for lookups.
- **Erasing while iterating** requires the iterator that `erase` returns:

```cpp
unordered_map<string, int> stock = {{"apple", 0}, {"pear", 4}};
for (auto it = stock.begin(); it != stock.end(); ) {
    if (it->second == 0) it = stock.erase(it);    // erase returns the next valid iterator
    else ++it;
}
```

- **Order is not stable.** Never rely on `unordered_map` iteration order. It can change after any insertion.
- **Don't hash small dense integers.** If keys are `0…n−1` or `'a'…'z'`, a `vector` or `array` is faster and simpler.
- **Worst case is real.** Adversarial or unlucky keys degrade it to O(n) per operation. If a guaranteed bound matters, use `map`.
- **Rehashing invalidates iterators** (references to elements stay valid). `m.reserve(n)` up front avoids rehashes.

### 🎯 Interview Q&A

<details>
<summary><b>Explain how a hash table achieves O(1) lookups.</b></summary>

It computes a hash of the key, reduces it to a bucket index, and looks only in that bucket. With a good hash function and a bounded load factor, each bucket holds a constant number of entries on average, so the work does not grow with the table size. Resizing keeps the load factor bounded, at an amortized O(1) cost per insertion.

</details>

<details>
<summary><b>What is a collision and how is it handled?</b></summary>

Two different keys mapping to the same bucket. Separate chaining stores a small list per bucket. Open addressing stores entries in the array itself and probes for another slot (linear, quadratic, or double hashing). Chaining is simple and tolerates high load; open addressing is more cache-friendly and usually faster.

</details>

<details>
<summary><b>What makes a good hash function?</b></summary>

Deterministic (equal keys always hash equally), uniform (spreads keys evenly across buckets), and fast. Objects that compare equal must produce equal hashes. For security-sensitive tables it should also resist attackers crafting colliding keys.

</details>

<details>
<summary><b>When would you pick <code>map</code> over <code>unordered_map</code>?</b></summary>

When I need keys in sorted order, range queries, or nearest-key lookups (`lower_bound`); when I need a guaranteed O(log n) worst case; or when the key type has a natural `<` but no convenient hash.

</details>

<details>
<summary><b>How would you design a hash map from scratch?</b></summary>

A `vector` of buckets, each a list of key-value pairs. `put` hashes the key, walks the bucket to update an existing key or append a new pair, and triggers a resize when size ÷ buckets exceeds a threshold. `get` and `remove` hash and walk the same bucket. Resizing doubles the bucket count and re-inserts every entry. Then discuss the load-factor threshold and the alternative of open addressing.

</details>

### 🧪 Practice

- [ ] 🟢 Two Sum
- [ ] 🟢 Contains Duplicate
- [ ] 🟢 Ransom Note
- [ ] 🟢 Design HashMap
- [ ] 🟡 Group Anagrams
- [ ] 🟡 Longest Consecutive Sequence
- [ ] 🟡 Top K Frequent Elements

---

<a id="ch7"></a>
## 7 · Linked Lists

> `Interviews ★★★★☆` · `At work ★★☆☆☆`
>
> Rare in production, common in interviews, because they test whether you can manipulate pointers without losing track.

### 7.1 🧠 The structure

```
  head
   │
   ▼
 ┌────┬───┐    ┌────┬───┐    ┌────┬───┐
 │ 10 │ •─┼───►│ 20 │ •─┼───►│ 30 │ ∅ │
 └────┴───┘    └────┴───┘    └────┴───┘
  val  next
```

```cpp
struct ListNode {
    int val;
    ListNode* next;
    ListNode(int v, ListNode* n = nullptr) : val(v), next(n) {}
};
```

Each node is a separate heap allocation at an unrelated address. A **doubly linked** list adds a `prev` pointer to every node.

### 7.2 ⏱️ Linked list vs. vector

| Operation | `vector` | Linked list |
|---|:--:|:--:|
| Access the i-th element | O(1) | O(n) |
| Insert / erase at the front | O(n) | **O(1)** |
| Insert / erase at the back | O(1)* | O(1) insert with a tail pointer; O(1) erase only if doubly linked |
| Insert / erase at a known node | O(n) | **O(1)**, but finding the node is O(n) |
| Extra memory per element | none | 8–16 bytes of pointers plus allocator overhead |
| Cache behavior | Excellent | Poor |

### 7.3 The four techniques that solve nearly every list problem

**① Reverse with three pointers.** Save, flip, advance.

```cpp
ListNode* reverseList(ListNode* head) {
    ListNode* prev = nullptr;
    while (head) {
        ListNode* next = head->next;    // 1. save the rest of the list
        head->next = prev;              // 2. flip this node's pointer
        prev = head;                    // 3. advance prev
        head = next;                    // 4. advance head
    }
    return prev;                        // prev is the new head
}
```

```
  start    prev=∅           head→[1]→[2]→[3]→∅
  step 1   ∅←[1]            head→[2]→[3]→∅
  step 2   ∅←[1]←[2]        head→[3]→∅
  step 3   ∅←[1]←[2]←[3]    head=∅     → return prev, which points at [3]
```

**② Fast and slow pointers.** One moves two steps while the other moves one.

```cpp
ListNode* middleNode(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) {        // check both before jumping two steps
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;                        // for even lengths, the second of the two middles
}

bool hasCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) return true;  // fast lapped slow: there is a cycle
    }
    return false;                       // fast fell off the end: no cycle
}
```

**③ The dummy head.** A throwaway node before the real head removes every "is this the first node?" special case.

```cpp
ListNode* mergeTwoLists(ListNode* a, ListNode* b) {
    ListNode dummy(0);                  // lives on the stack; we return dummy.next
    ListNode* tail = &dummy;
    while (a && b) {
        if (a->val <= b->val) { tail->next = a; a = a->next; }
        else                  { tail->next = b; b = b->next; }
        tail = tail->next;
    }
    tail->next = a ? a : b;             // attach whatever remains
    return dummy.next;
}
```

**④ The gap.** To find the k-th node from the end, advance one pointer `k` steps, then move both until the leader hits the end.

> ✅ **Draw it.** Three boxes and arrows on paper before coding prevents most pointer bugs. Interviewers like seeing it.

### 7.4 The classic design question: LRU cache

A cache that evicts the **least recently used** entry, with O(1) `get` and `put`. The trick is combining two structures: a doubly linked list keeps the usage order, and a hash map jumps straight to a key's node.

```cpp
class LRUCache {
    int cap_;
    list<pair<int, int>> items_;                                   // {key, value}; front = most recently used
    unordered_map<int, list<pair<int, int>>::iterator> pos_;       // key → its node in the list
public:
    explicit LRUCache(int capacity) : cap_(capacity) {}

    int get(int key) {
        auto it = pos_.find(key);
        if (it == pos_.end()) return -1;
        items_.splice(items_.begin(), items_, it->second);         // move node to the front in O(1)
        return it->second->second;
    }

    void put(int key, int value) {
        if (auto it = pos_.find(key); it != pos_.end()) {
            it->second->second = value;
            items_.splice(items_.begin(), items_, it->second);
            return;
        }
        if ((int)items_.size() == cap_) {                          // full: evict from the back
            pos_.erase(items_.back().first);
            items_.pop_back();
        }
        items_.emplace_front(key, value);
        pos_[key] = items_.begin();
    }
};
```

This is the one place `std::list` earns its keep: its iterators stay valid no matter what happens to other nodes, and `splice` relinks a node without allocating.

### 7.5 ⚠️ Pitfalls

- **Null dereference.** Before writing `p->next->next`, be sure both `p` and `p->next` are non-null.
- **Losing the rest of the list.** Save `node->next` *before* you overwrite it.
- **Forgetting to terminate.** After re-linking, the last node's `next` must be `nullptr`, or you have built a cycle.
- **Leaks.** If you unlink a node that you own, `delete` it. Say so in an interview even when the platform doesn't check.

### 🎯 Interview Q&A

<details>
<summary><b>Why does the fast/slow pointer method detect a cycle?</b></summary>

If there is no cycle, the fast pointer reaches the end. If there is one, both pointers eventually enter it, and from then on the fast pointer gains exactly one node per step on the slow one, so the gap between them shrinks to zero within one lap. Time O(n), space O(1), versus O(n) space for a hash set of visited nodes.

</details>

<details>
<summary><b>How do you find where the cycle begins?</b></summary>

After the two pointers meet, move one of them back to the head and advance both one step at a time. They meet again at the first node of the cycle. (The distance from the head to the cycle start equals the distance from the meeting point to the cycle start, modulo the cycle length.)

</details>

<details>
<summary><b>How do you delete a node when you are given only a pointer to that node?</b></summary>

Copy the next node's value into it, then unlink and delete the next node. This fails for the last node, which is why the problem statement always promises it isn't the tail.

</details>

<details>
<summary><b>Why are linked lists slow in practice even where their Big-O looks good?</b></summary>

Each node is a separate allocation, so traversal jumps around memory and misses the cache, each node carries pointer and allocator overhead, and allocation itself is costly. A vector's O(n) shift is a tight loop over contiguous memory that hardware handles extremely well.

</details>

### 🧪 Practice

- [ ] 🟢 Reverse Linked List
- [ ] 🟢 Merge Two Sorted Lists
- [ ] 🟢 Linked List Cycle
- [ ] 🟢 Middle of the Linked List
- [ ] 🟢 Palindrome Linked List
- [ ] 🟡 Remove Nth Node From End of List
- [ ] 🟡 Add Two Numbers
- [ ] 🟡 Reorder List
- [ ] 🟡 LRU Cache

---

<a id="ch8"></a>
## 8 · Stacks, Queues & Deques

> `Interviews ★★★★☆` · `At work ★★★★☆`
>
> Not new storage, but new *rules* about which end you may touch. The restriction is what makes them useful.

### 8.1 🧠 The models

```
   STACK  (LIFO: last in, first out)          QUEUE  (FIFO: first in, first out)

   push ──►┌───┐──► pop                       push ──► ┌───┬───┬───┬───┐ ──► pop
           │ C │  ◄ top                       (back)   │ D │ C │ B │ A │    (front)
           │ B │                                       └───┴───┴───┴───┘
           │ A │
           └───┘
   undo, recursion, matching brackets         BFS, scheduling, buffering
```

### 8.2 ⏱️ The STL versions (every operation is O(1))

| | `stack<T>` | `queue<T>` | `deque<T>` |
|---|---|---|---|
| Add | `push(x)` | `push(x)` | `push_back(x)` · `push_front(x)` |
| Remove | `pop()` | `pop()` | `pop_back()` · `pop_front()` |
| Look | `top()` | `front()` · `back()` | `front()` · `back()` · `d[i]` |
| Size | `size()` · `empty()` | `size()` · `empty()` | `size()` · `empty()` |

> ⚠️ **`pop()` returns nothing.** Read `top()` or `front()` first, then pop. Calling `top()`, `front()`, or `pop()` on an empty container is undefined behavior, so check `empty()`.
>
> ✅ A plain `vector` makes a fine stack: `push_back`, `back`, `pop_back`. It is often faster, and you can inspect it in a debugger.

### 8.3 ⚙️ Inside `deque`

```
   table of block pointers         fixed-size blocks
   ┌───┐
   │ •─┼────► [  ][  ][ a][ b]     ◄─ room to grow at the front
   │ •─┼────► [ c][ d][ e][ f]
   │ •─┼────► [ g][ h][  ][  ]     ◄─ room to grow at the back
   └───┘
```

A deque is a sequence of fixed-size blocks. That gives O(1) insertion at both ends and O(1) indexing (two lookups instead of one), and existing elements never move when it grows. It is the default storage beneath `stack` and `queue`.

### 8.4 Stack patterns

**① Matching and nesting.**

```cpp
bool isValid(const string& s) {
    vector<char> st;                                    // a vector used as a stack
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') { st.push_back(c); continue; }
        if (st.empty()) return false;                   // a closer with nothing open
        char open = st.back();
        st.pop_back();
        if ((c == ')' && open != '(') ||
            (c == ']' && open != '[') ||
            (c == '}' && open != '{')) return false;
    }
    return st.empty();                                  // leftovers are unclosed openers
}
```

**② Monotonic stack.** For "next greater / next smaller element" questions. Keep a stack of indices still waiting for their answer; each new element resolves everything it beats.

```cpp
vector<int> dailyTemperatures(const vector<int>& t) {
    int n = t.size();
    vector<int> ans(n, 0);
    vector<int> st;                                     // indices with no warmer day yet; their temps decrease
    for (int i = 0; i < n; ++i) {
        while (!st.empty() && t[i] > t[st.back()]) {    // today is warmer: resolve those days
            ans[st.back()] = i - st.back();
            st.pop_back();
        }
        st.push_back(i);
    }
    return ans;                                         // O(n): each index is pushed once and popped at most once
}
```

**③ Min stack.** Push pairs of `{value, minimum so far}` to answer `getMin()` in O(1).

### 8.5 Queue patterns

Queues drive breadth-first search ([Chapter 12](#ch12)). The classic warm-up is building one from two stacks:

```cpp
class MyQueue {
    vector<int> in_, out_;
    void refill() {                                     // only when out_ is empty
        if (out_.empty())
            while (!in_.empty()) { out_.push_back(in_.back()); in_.pop_back(); }
    }
public:
    void push(int x) { in_.push_back(x); }
    int pop()  { refill(); int x = out_.back(); out_.pop_back(); return x; }
    int peek() { refill(); return out_.back(); }
    bool empty() const { return in_.empty() && out_.empty(); }
};
```

Each element moves from `in_` to `out_` exactly once, so every operation is O(1) amortized.

### 8.6 Monotonic deque: the maximum of every window

```cpp
vector<int> maxSlidingWindow(const vector<int>& a, int k) {
    deque<int> dq;                                      // indices; their values decrease from front to back
    vector<int> ans;
    for (int i = 0; i < (int)a.size(); ++i) {
        if (!dq.empty() && dq.front() <= i - k) dq.pop_front();          // front has left the window
        while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back();       // smaller values can never be the max again
        dq.push_back(i);
        if (i >= k - 1) ans.push_back(a[dq.front()]);                    // the front is this window's max
    }
    return ans;
}
```

### 🎯 Interview Q&A

<details>
<summary><b>Where are stacks and queues used in real systems?</b></summary>

Stacks: the function call stack, undo/redo, expression parsing, backtracking, browser history. Queues: task and message queues, request buffering, BFS, printers and schedulers. Deques: sliding-window computations and work-stealing schedulers.

</details>

<details>
<summary><b>What is a monotonic stack, and how do you spot a problem that needs one?</b></summary>

A stack whose contents are kept sorted by popping anything that violates the order before each push. The signal is a question about the nearest element to the left or right that is larger or smaller: next greater element, daily temperatures, stock span, largest rectangle in a histogram. It is O(n) overall because each element is pushed and popped at most once.

</details>

<details>
<summary><b><code>deque</code> vs. <code>vector</code>?</b></summary>

`deque` gives O(1) push and pop at both ends and never relocates existing elements, but its storage is not contiguous, so indexing and iteration are a bit slower and it cannot be passed to APIs expecting a raw array. Use `vector` unless you need the front operations.

</details>

### 🧪 Practice

- [ ] 🟢 Valid Parentheses
- [ ] 🟢 Implement Queue using Stacks
- [ ] 🟡 Min Stack
- [ ] 🟡 Evaluate Reverse Polish Notation
- [ ] 🟡 Daily Temperatures
- [ ] 🔴 Largest Rectangle in Histogram
- [ ] 🔴 Sliding Window Maximum

---

<a id="ch9"></a>
## 9 · Trees & Binary Search Trees

> `Interviews ★★★★★` · `At work ★★★★☆`
>
> Trees are where recursion finally clicks. Nearly every tree problem is "solve it for the children, then combine."

### 9.1 🧠 Vocabulary

```
              (8)               ◄── root (depth 0)
            /     \
         (3)       (10)         ◄── 3 and 10 are siblings; children of 8
        /   \         \
     (1)     (6)      (14)      ◄── 1 and 14 are leaves (no children)
            /   \
          (4)   (7)             height of this tree = 3 (edges on the longest root-to-leaf path)
```

| Term | Meaning |
|---|---|
| **Binary tree** | Every node has at most two children |
| **Depth** of a node | Edges from the root down to it |
| **Height** of a tree | Edges on the longest path from root to a leaf |
| **Binary search tree (BST)** | Everything in the left subtree < node < everything in the right subtree |
| **Balanced** | Height is O(log n) |
| **Complete** | Every level full except possibly the last, which fills left to right (heaps) |

```cpp
struct TreeNode {
    int val;
    TreeNode* left = nullptr;
    TreeNode* right = nullptr;
    explicit TreeNode(int v) : val(v) {}
};
```

### 9.2 Depth-first traversals

```cpp
void inorder(TreeNode* node, vector<int>& out) {
    if (!node) return;                  // base case: an empty subtree
    inorder(node->left, out);           // Left
    out.push_back(node->val);           // Node    ← move this line up for preorder, down for postorder
    inorder(node->right, out);          // Right
}
```

| Order | Visit sequence | Result on the tree above | Use it for |
|---|---|---|---|
| **Preorder** | Node, Left, Right | 8 3 1 6 4 7 10 14 | Copying or serializing a tree |
| **Inorder** | Left, Node, Right | 1 3 4 6 7 8 10 14 | **A BST's inorder is sorted** |
| **Postorder** | Left, Right, Node | 1 4 7 6 3 14 10 8 | Deleting; computing a value from the children |
| **Level order** | Top to bottom (BFS) | 8 · 3 10 · 1 6 14 · 4 7 | Anything "per level," shortest depth |

Interviewers sometimes ask for the iterative version, which makes the call stack explicit:

```cpp
vector<int> inorderIterative(TreeNode* root) {
    vector<int> out;
    vector<TreeNode*> st;
    TreeNode* cur = root;
    while (cur || !st.empty()) {
        while (cur) { st.push_back(cur); cur = cur->left; }    // dive left, remembering the path
        cur = st.back();
        st.pop_back();
        out.push_back(cur->val);                                // visit
        cur = cur->right;                                       // then handle the right subtree
    }
    return out;
}
```

### 9.3 Breadth-first (level-order) traversal

```cpp
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> levels;
    if (!root) return levels;
    queue<TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int width = q.size();                    // snapshot: exactly the nodes on THIS level
        levels.emplace_back();
        for (int i = 0; i < width; ++i) {
            TreeNode* node = q.front();
            q.pop();
            levels.back().push_back(node->val);
            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }
    return levels;
}
```

### 9.4 🧠 The recursive recipe

> **Assume the function already works for both children. What do you do with their answers?**

```cpp
int maxDepth(TreeNode* node) {
    if (!node) return 0;
    return 1 + max(maxDepth(node->left), maxDepth(node->right));
}
```

A common twist: **return one thing to the parent while tracking another** as the overall answer.

```cpp
int diameterOfBinaryTree(TreeNode* root) {
    int best = 0;
    auto height = [&](auto&& self, TreeNode* node) -> int {
        if (!node) return 0;
        int l = self(self, node->left), r = self(self, node->right);
        best = max(best, l + r);           // longest path that bends at this node
        return 1 + max(l, r);              // what the parent needs: this subtree's height
    };
    height(height, root);
    return best;
}
```

### 9.5 Binary search trees

Each comparison discards an entire subtree, so search, insert, and delete all take **O(height)**: O(log n) when balanced, O(n) when the tree degenerates into a chain (for example, after inserting sorted data).

```cpp
TreeNode* searchBST(TreeNode* node, int target) {
    while (node && node->val != target)
        node = target < node->val ? node->left : node->right;
    return node;
}

TreeNode* insertBST(TreeNode* node, int val) {
    if (!node) return new TreeNode(val);
    if (val < node->val) node->left  = insertBST(node->left, val);
    else                 node->right = insertBST(node->right, val);
    return node;
}
```

**Validation, the classic trap.** Checking only `left->val < node->val < right->val` is wrong: every node must respect the bounds set by *all* of its ancestors.

```cpp
bool isValidBST(TreeNode* node, long long lo = LLONG_MIN, long long hi = LLONG_MAX) {
    if (!node) return true;
    if (node->val <= lo || node->val >= hi) return false;
    return isValidBST(node->left, lo, node->val) &&        // left side: everything must be < node
           isValidBST(node->right, node->val, hi);         // right side: everything must be > node
}
```

**Deletion** has three cases:

| The node has… | Do this |
|---|---|
| No children | Remove it |
| One child | Replace it with that child |
| Two children | Copy in its **inorder successor** (leftmost node of the right subtree), then delete that successor |

<details>
<summary><b>Show the deletion code</b></summary>

```cpp
TreeNode* deleteNode(TreeNode* node, int key) {
    if (!node) return nullptr;
    if (key < node->val)      node->left  = deleteNode(node->left, key);
    else if (key > node->val) node->right = deleteNode(node->right, key);
    else {
        if (!node->left || !node->right) {                    // zero or one child: splice the node out
            TreeNode* child = node->left ? node->left : node->right;
            delete node;
            return child;
        }
        TreeNode* succ = node->right;                         // two children: find the inorder successor
        while (succ->left) succ = succ->left;
        node->val = succ->val;                                // copy it up…
        node->right = deleteNode(node->right, succ->val);     // …and delete the duplicate below
    }
    return node;
}
```

</details>

### 9.6 Lowest common ancestor

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    TreeNode* l = lowestCommonAncestor(root->left, p, q);
    TreeNode* r = lowestCommonAncestor(root->right, p, q);
    if (l && r) return root;            // p and q are on different sides: this node is the answer
    return l ? l : r;                   // otherwise pass up whichever side found something
}
```

### 9.7 ⚙️ Balanced trees: what `std::set` and `std::map` are

A plain BST can degenerate. **Self-balancing** trees (red-black, AVL) restore balance with rotations after each update, guaranteeing O(log n). `std::set` and `std::map` are red-black trees. You will not implement one in an interview, but you must know how to use one:

```cpp
set<int> s = {10, 20, 30, 40};
s.insert(25);                              // O(log n)
s.erase(10);                               // O(log n)
int smallest = *s.begin();                 // 20
int largest  = *s.rbegin();                // 40
auto ge = s.lower_bound(25);               // first element >= 25  → 25
auto gt = s.upper_bound(25);               // first element >  25  → 30
if (ge != s.begin()) --ge;                 // step back: the largest element < 25  → 20

multiset<int> ms = {5, 5, 7};
ms.erase(ms.find(5));                      // removes ONE 5.  ms.erase(5) would remove ALL of them
```

> ✅ An ordered set is a "sorted array you can insert into": it answers minimum, maximum, predecessor, and successor in O(log n) while the data keeps changing.
>
> ⚙️ **B-trees**, used by databases and filesystems, apply the same idea with hundreds of keys per node. Each node fills a disk page, so a billion keys are reachable in three or four reads.

### 9.8 ⚠️ Pitfalls

- **Missing the null check.** Every recursive tree function starts with `if (!node) return …;`.
- **Recursion depth.** A skewed tree with 10⁵ nodes means 10⁵ nested calls. Mention the iterative alternative.
- **`int` bounds in BST validation.** Node values can equal `INT_MIN` or `INT_MAX`, which is why the code above uses `long long` limits.
- **Height defined two ways.** Some problems count edges, others count nodes. Read the examples.
- **Ownership.** Trees built with `new` must be freed (postorder). In production, use `unique_ptr<TreeNode>` children.

### 🎯 Interview Q&A

<details>
<summary><b>BST vs. hash table: when would you choose the tree?</b></summary>

A hash table gives O(1) average lookups but no ordering. A balanced BST gives O(log n) with keys kept sorted, so it supports in-order iteration, range queries, floor and ceiling, minimum and maximum, and a guaranteed worst case. Choose the tree when you need any of those.

</details>

<details>
<summary><b>DFS vs. BFS on a tree?</b></summary>

DFS uses O(height) memory and suits anything computed from subtrees: depth, path sums, validation. BFS uses O(width) memory and suits level-by-level questions and finding the shallowest node that satisfies a condition. Both visit every node once, O(n).

</details>

<details>
<summary><b>Why must a BST be balanced, and how do libraries keep it so?</b></summary>

Operations cost O(height). Inserting sorted keys into a naive BST produces a chain of height `n`, which is a slow linked list. Red-black and AVL trees perform local rotations after insertions and deletions to keep the height within a constant factor of log n.

</details>

<details>
<summary><b>What is the time and space complexity of a recursive tree traversal?</b></summary>

Time O(n), because each node is visited once. Space O(h) for the call stack, where `h` is the height: O(log n) for a balanced tree, O(n) in the worst case.

</details>

### 🧪 Practice

- [ ] 🟢 Maximum Depth of Binary Tree
- [ ] 🟢 Invert Binary Tree
- [ ] 🟢 Same Tree
- [ ] 🟢 Diameter of Binary Tree
- [ ] 🟢 Balanced Binary Tree
- [ ] 🟡 Binary Tree Level Order Traversal
- [ ] 🟡 Binary Tree Right Side View
- [ ] 🟡 Validate Binary Search Tree
- [ ] 🟡 Kth Smallest Element in a BST
- [ ] 🟡 Lowest Common Ancestor of a Binary Tree
- [ ] 🟡 Construct Binary Tree from Preorder and Inorder Traversal
- [ ] 🔴 Serialize and Deserialize Binary Tree

---

<a id="ch10"></a>
## 10 · Heaps & Priority Queues

> `Interviews ★★★★☆` · `At work ★★★★☆`
>
> When you repeatedly need "the smallest (or largest) thing right now" and nothing else, a heap gives it to you in O(log n).

### 10.1 🧠 A tree stored in an array

A **binary heap** is a complete binary tree where every parent is ≥ its children (max-heap) or ≤ them (min-heap). Because the tree is complete, it packs into an array with no pointers at all:

```
        tree view                         array view
           (50)                  index:   0    1    2    3    4    5
          /    \                 value: [ 50 | 30 | 40 | 10 | 20 | 35 ]
       (30)    (40)
       /  \    /                 parent(i) = (i - 1) / 2
    (10) (20)(35)                left(i)   = 2i + 1        right(i) = 2i + 2
```

A heap is **not sorted**. It promises only that the root is the extreme element.

### 10.2 ⏱️ Operations

| Operation | How | Cost |
|---|---|:--:|
| Peek at the top | Read index 0 | O(1) |
| Push | Append at the end, then **sift up** (swap with the parent while out of order) | O(log n) |
| Pop | Move the last element to the root, then **sift down** (swap with the better child) | O(log n) |
| Build from n elements | Sift down every non-leaf, bottom-up | **O(n)** |
| Search for an arbitrary value | Scan | O(n) |

<details>
<summary><b>Build it yourself: a min-heap in 30 lines</b></summary>

```cpp
class MinHeap {
    vector<int> a;

    void siftUp(size_t i) {
        while (i > 0) {
            size_t p = (i - 1) / 2;
            if (a[p] <= a[i]) break;
            swap(a[p], a[i]);
            i = p;
        }
    }
    void siftDown(size_t i) {
        for (;;) {
            size_t l = 2 * i + 1, r = l + 1, smallest = i;
            if (l < a.size() && a[l] < a[smallest]) smallest = l;
            if (r < a.size() && a[r] < a[smallest]) smallest = r;
            if (smallest == i) break;
            swap(a[i], a[smallest]);
            i = smallest;
        }
    }
public:
    void push(int x) { a.push_back(x); siftUp(a.size() - 1); }
    int  top() const { return a[0]; }
    void pop() {
        a[0] = a.back();
        a.pop_back();
        if (!a.empty()) siftDown(0);
    }
    bool empty() const { return a.empty(); }
    size_t size() const { return a.size(); }
};
```

</details>

### 10.3 `std::priority_queue`

```cpp
priority_queue<int> maxHeap;                                   // largest on top (the default)
priority_queue<int, vector<int>, greater<int>> minHeap;        // smallest on top

maxHeap.push(5); maxHeap.push(9); maxHeap.push(2);
int biggest = maxHeap.top();      // 9 (does not remove it)
maxHeap.pop();                    // removes 9 (returns nothing)

// Custom order. The comparator answers "does a have LOWER priority than b?", so it reads inverted:
auto cmp = [](const pair<int, string>& a, const pair<int, string>& b) {
    return a.first > b.first;                                  // '>' produces a MIN-heap on .first
};
priority_queue<pair<int, string>, vector<pair<int, string>>, decltype(cmp)> pq(cmp);
```

> ⚠️ **The comparator is backwards compared with `sort`.** `sort` with `a > b` gives descending order. `priority_queue` with `a > b` gives a **min**-heap. When in doubt, test with three numbers.
>
> ✅ Pairs and tuples compare lexicographically, so `priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>>` is an instant min-heap keyed on `.first`.
>
> ⚠️ There is no "update priority" operation. Push a new entry and skip outdated ones when they surface, as Dijkstra does in [Chapter 12](#ch12).

### 10.4 Heap patterns

**① Top K.** Keep a heap of size `k` holding the best candidates so far: O(n log k) time, O(k) space.

```cpp
int findKthLargest(const vector<int>& nums, int k) {
    priority_queue<int, vector<int>, greater<int>> heap;     // min-heap of the k largest seen so far
    for (int x : nums) {
        heap.push(x);
        if ((int)heap.size() > k) heap.pop();                // evict the smallest
    }
    return heap.top();                                       // smallest of the k largest = the k-th largest
}
```

**② K-way merge.** The heap always holds the current front of each list.

```cpp
ListNode* mergeKLists(const vector<ListNode*>& lists) {
    auto cmp = [](ListNode* a, ListNode* b) { return a->val > b->val; };   // min-heap by value
    priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);
    for (ListNode* head : lists)
        if (head) pq.push(head);

    ListNode dummy(0);
    ListNode* tail = &dummy;
    while (!pq.empty()) {
        ListNode* node = pq.top();
        pq.pop();
        tail->next = node;
        tail = node;
        if (node->next) pq.push(node->next);
    }
    return dummy.next;                                       // O(N log k) for N total nodes in k lists
}
```

**③ Two heaps.** A max-heap for the smaller half and a min-heap for the larger half keep the median at the tops.

```cpp
class MedianFinder {
    priority_queue<int> lo;                                   // max-heap: the smaller half
    priority_queue<int, vector<int>, greater<int>> hi;        // min-heap: the larger half
public:
    void addNum(int x) {
        lo.push(x);
        hi.push(lo.top());                                    // keep everything in lo ≤ everything in hi
        lo.pop();
        if (hi.size() > lo.size()) { lo.push(hi.top()); hi.pop(); }   // keep lo the same size or one larger
    }
    double findMedian() const {
        return lo.size() > hi.size() ? lo.top() : (lo.top() + hi.top()) / 2.0;
    }
};
```

### 🎯 Interview Q&A

<details>
<summary><b>Three ways to find the k-th largest element, with trade-offs?</b></summary>

Sort and index: O(n log n), simplest. Min-heap of size `k`: O(n log k) time, O(k) space, and it works on a stream. Quickselect (`nth_element`): O(n) on average, O(n²) in the worst case, and it reorders the input.

</details>

<details>
<summary><b>Why is building a heap O(n) and not O(n log n)?</b></summary>

Bottom-up heapify sifts each node *down*, and a node's cost is bounded by its height. Half of the nodes are leaves and move zero levels, a quarter move at most one, an eighth at most two, and so on. That sum converges to O(n). Inserting elements one at a time sifts *up* and does cost O(n log n).

</details>

<details>
<summary><b>Heap vs. balanced BST?</b></summary>

Both give O(log n) insertion and removal of the extreme element. A heap is a flat array with tiny constants and O(1) peek, but it cannot search, iterate in order, or remove an arbitrary element efficiently. A BST (`set` / `multiset`) does all of that at the cost of pointer-chasing. Use a heap when you only ever need the top.

</details>

### 🧪 Practice

- [ ] 🟢 Last Stone Weight
- [ ] 🟢 Kth Largest Element in a Stream
- [ ] 🟡 Kth Largest Element in an Array
- [ ] 🟡 K Closest Points to Origin
- [ ] 🟡 Task Scheduler
- [ ] 🔴 Merge k Sorted Lists
- [ ] 🔴 Find Median from Data Stream

---

<a id="ch11"></a>
## 11 · Tries

> `Interviews ★★★☆☆` · `At work ★★★☆☆`
>
> A tree keyed by characters. The go-to structure whenever the question involves **prefixes**.

### 11.1 🧠 The structure

```
   words: "car", "cat", "do"

                (root)
               /      \
              c        d
              |        |
              a        o*            * marks the end of a complete word
             / \
           r*   t*
```

Words that share a prefix share a path. Looking up a word of length `L` takes O(L), no matter how many words are stored.

### 11.2 Implementation

```cpp
class Trie {
    struct Node {
        array<unique_ptr<Node>, 26> next{};      // children for 'a'..'z'; unique_ptr frees the whole trie for us
        bool isWord = false;
    };
    Node root_;

    const Node* walk(string_view s) const {      // follow s from the root; nullptr if the path breaks
        const Node* cur = &root_;
        for (char c : s) {
            cur = cur->next[c - 'a'].get();
            if (!cur) return nullptr;
        }
        return cur;
    }
public:
    void insert(string_view word) {
        Node* cur = &root_;
        for (char c : word) {
            auto& child = cur->next[c - 'a'];
            if (!child) child = make_unique<Node>();
            cur = child.get();
        }
        cur->isWord = true;
    }
    bool search(string_view word) const {
        const Node* n = walk(word);
        return n && n->isWord;
    }
    bool startsWith(string_view prefix) const { return walk(prefix) != nullptr; }
};
```

| | Trie | Hash set of words |
|---|---|---|
| Exact lookup | O(L) | O(L) average |
| "Any word with this prefix?" | **O(L)** | O(total characters) |
| Memory | High (26 pointers per node) | Lower |
| Where you see it | Autocomplete, spell-check, IP routing tables, word games | Plain membership tests |

For large alphabets, replace the fixed array with `unordered_map<char, unique_ptr<Node>>`.

### 🧪 Practice

- [ ] 🟡 Implement Trie (Prefix Tree)
- [ ] 🟡 Design Add and Search Words Data Structure
- [ ] 🔴 Word Search II

---

<a id="ch12"></a>
## 12 · Graphs

> `Interviews ★★★★★` · `At work ★★★★☆`
>
> Anything with "things" and "connections" is a graph: maps, social networks, dependencies, grids, state machines. Two traversals and a handful of add-ons cover almost every problem.

### 12.1 🧠 Vocabulary and representations

| Term | Meaning |
|---|---|
| **Vertex / edge** | A thing / a connection between two things |
| **Directed / undirected** | Edges are one-way / two-way |
| **Weighted** | Each edge carries a cost |
| **Cycle** | A path that returns to its start |
| **DAG** | Directed acyclic graph (dependency graphs) |
| **Connected component** | A maximal group of mutually reachable vertices |

```
     0 ─── 1            Adjacency list           Adjacency matrix        Edge list
     │   ╱ │            0: [1, 2]                    0 1 2 3             (0,1) (0,2)
     │ ╱   │            1: [0, 2, 3]             0 [ 0 1 1 0 ]           (1,2) (1,3)
     2     3            2: [0, 1]                1 [ 1 0 1 1 ]
                        3: [1]                   2 [ 1 1 0 0 ]
                                                 3 [ 0 1 0 0 ]
```

| | Adjacency list | Adjacency matrix |
|---|:--:|:--:|
| Memory | O(V + E) | O(V²) |
| "Is there an edge u–v?" | O(degree) | O(1) |
| Iterate over the neighbors of u | O(degree) | O(V) |
| Use it | **By default** | Dense graphs with small V |

```cpp
vector<vector<int>> buildGraph(int n, const vector<pair<int, int>>& edges) {
    vector<vector<int>> adj(n);
    for (auto [u, v] : edges) {
        adj[u].push_back(v);
        adj[v].push_back(u);           // leave this line out for a DIRECTED graph
    }
    return adj;
}
// Weighted version: vector<vector<pair<int, int>>> adj;   adj[u].push_back({v, weight});
```

### 12.2 Breadth-first search (BFS)

Explores in rings: everything at distance 1, then distance 2, and so on. That is why it finds **shortest paths in unweighted graphs**.

```cpp
vector<int> bfsDistances(const vector<vector<int>>& adj, int src) {
    vector<int> dist(adj.size(), -1);          // -1 doubles as "not visited yet"
    queue<int> q;
    dist[src] = 0;
    q.push(src);
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        for (int v : adj[u]) {
            if (dist[v] != -1) continue;       // already reached
            dist[v] = dist[u] + 1;             // mark when PUSHING, not when popping
            q.push(v);
        }
    }
    return dist;                               // fewest edges from src to each vertex
}
```

### 12.3 Depth-first search (DFS)

Goes as deep as possible, then backs up.

```cpp
void dfs(const vector<vector<int>>& adj, int u, vector<bool>& seen) {
    seen[u] = true;
    for (int v : adj[u])
        if (!seen[v]) dfs(adj, v, seen);
}

int countComponents(const vector<vector<int>>& adj) {
    vector<bool> seen(adj.size(), false);
    int components = 0;
    for (int u = 0; u < (int)adj.size(); ++u)
        if (!seen[u]) {                        // each unvisited start reveals one whole new component
            ++components;
            dfs(adj, u, seen);
        }
    return components;
}
```

| | BFS | DFS |
|---|---|---|
| Data structure | Queue | Recursion or an explicit stack |
| Finds shortest paths (unweighted) | **Yes** | No |
| Memory | O(width of the frontier) | O(depth) |
| Natural for | Minimum steps, level-by-level spread | Connectivity, cycles, topological order, backtracking |
| Time | O(V + E) | O(V + E) |

### 12.4 Grids are graphs

Each cell is a vertex and its 4 (or 8) neighbors are its edges. No adjacency list is needed.

```cpp
int numIslands(vector<vector<char>> grid) {              // taken by value: we overwrite cells as "visited"
    int rows = grid.size(), cols = grid[0].size(), islands = 0;
    const int dr[] = {-1, 1, 0, 0}, dc[] = {0, 0, -1, 1};
    for (int r = 0; r < rows; ++r)
        for (int c = 0; c < cols; ++c) {
            if (grid[r][c] != '1') continue;
            ++islands;                                   // unvisited land: a new island. Flood-fill it:
            queue<pair<int, int>> q;
            q.push({r, c});
            grid[r][c] = '0';
            while (!q.empty()) {
                auto [cr, cc] = q.front();
                q.pop();
                for (int d = 0; d < 4; ++d) {
                    int nr = cr + dr[d], nc = cc + dc[d];
                    if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || grid[nr][nc] != '1') continue;
                    grid[nr][nc] = '0';
                    q.push({nr, nc});
                }
            }
        }
    return islands;
}
```

### 12.5 Topological sort and cycle detection

An ordering of a DAG in which every edge points forward: "take prerequisites before the courses that need them." **Kahn's algorithm** repeatedly removes vertices that have no remaining prerequisites.

```cpp
vector<int> topoSort(int n, const vector<vector<int>>& adj) {    // edge u → v means "u must come before v"
    vector<int> indeg(n, 0);
    for (int u = 0; u < n; ++u)
        for (int v : adj[u]) ++indeg[v];

    queue<int> q;
    for (int u = 0; u < n; ++u)
        if (indeg[u] == 0) q.push(u);                            // nothing blocks u

    vector<int> order;
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        order.push_back(u);
        for (int v : adj[u])
            if (--indeg[v] == 0) q.push(v);                      // v's last prerequisite is done
    }
    if ((int)order.size() != n) return {};                       // some vertices never freed up: there is a cycle
    return order;
}
```

| Detecting a cycle in… | Method |
|---|---|
| A **directed** graph | Kahn's algorithm leaves vertices unprocessed; or DFS that meets a vertex still on the current recursion path |
| An **undirected** graph | DFS that meets a visited vertex other than its parent; or Union-Find when an edge joins two already-connected vertices |

### 12.6 Shortest paths with weights: Dijkstra

BFS with a priority queue: always expand the closest unfinished vertex.

```cpp
vector<long long> dijkstra(const vector<vector<pair<int, int>>>& adj, int src) {   // adj[u] holds {v, weight}
    const long long INF = LLONG_MAX;
    vector<long long> dist(adj.size(), INF);
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> pq;   // {distance, vertex}, nearest first
    dist[src] = 0;
    pq.push({0, src});
    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();
        if (d > dist[u]) continue;                 // outdated entry: a shorter path to u was already processed
        for (auto [v, w] : adj[u]) {
            if (d + w < dist[v]) {
                dist[v] = d + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;                                   // O((V + E) log V); INF means unreachable
}
```

| The graph has… | Use | Time |
|---|---|:--:|
| No weights (or all equal) | BFS | O(V + E) |
| Non-negative weights | **Dijkstra** | O((V + E) log V) |
| Negative weights | Bellman–Ford (know that it exists) | O(V · E) |
| No cycles (DAG) | Relax edges in topological order | O(V + E) |

### 12.7 Union-Find (disjoint set union)

Tracks which items belong to the same group, supporting "merge two groups" and "are these connected?" in near-constant time.

```cpp
struct DSU {
    vector<int> parent, sz;
    int components;

    explicit DSU(int n) : parent(n), sz(n, 1), components(n) {
        iota(parent.begin(), parent.end(), 0);          // everyone starts as their own root
    }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];              // path compression: point at the grandparent
            x = parent[x];
        }
        return x;
    }
    bool unite(int a, int b) {
        a = find(a);
        b = find(b);
        if (a == b) return false;                       // already in one group (in a graph: this edge closes a cycle)
        if (sz[a] < sz[b]) swap(a, b);                  // union by size: hang the smaller tree under the larger
        parent[b] = a;
        sz[a] += sz[b];
        --components;
        return true;
    }
};
```

Its best-known application is **Kruskal's minimum spanning tree**: take edges from cheapest to most expensive, skipping any that would close a cycle.

```cpp
long long kruskal(int n, vector<array<int, 3>> edges) {     // each edge is {weight, u, v}
    sort(edges.begin(), edges.end());                       // cheapest first
    DSU dsu(n);
    long long total = 0;
    for (auto [w, u, v] : edges)
        if (dsu.unite(u, v)) total += w;                    // keep the edge only if it joins two components
    return total;
}
```

### 12.8 ⚠️ Pitfalls

- **No visited set** → infinite loop on any cycle.
- **Marking visited when popping** instead of when pushing → the same vertex enters the queue many times, and time and memory blow up.
- **Using DFS for shortest paths.** DFS finds *a* path, not the shortest.
- **Dijkstra with negative edges** gives wrong answers. It assumes a finished vertex can never be improved.
- **Forgetting disconnected graphs.** Loop over every vertex as a possible start.
- **Recursive DFS on 10⁵+ vertices** can overflow the stack. Use an explicit stack, or BFS.
- **1-indexed input.** Size your arrays `n + 1` or subtract 1 on input, and be consistent.

### 🎯 Interview Q&A

<details>
<summary><b>Why does BFS find the shortest path in an unweighted graph?</b></summary>

A queue processes vertices in the order they were discovered, so all vertices at distance `d` are handled before any at distance `d + 1`. The first time a vertex is reached is therefore along a path with the fewest possible edges.

</details>

<details>
<summary><b>Why does Dijkstra fail with negative weights?</b></summary>

When it pops a vertex, it treats that distance as final, reasoning that any other route would pass through a vertex that is already farther away. A negative edge breaks that reasoning: a longer-looking route can later become shorter. Bellman–Ford handles negative edges by relaxing every edge V − 1 times.

</details>

<details>
<summary><b>What is a topological sort used for?</b></summary>

Ordering tasks that have dependencies: build systems, package managers, course scheduling, spreadsheet recalculation, database migrations. It exists only for DAGs; failing to produce a full ordering is itself a cycle detector.

</details>

<details>
<summary><b>How fast is Union-Find, and what makes it fast?</b></summary>

With path compression and union by size or rank, a sequence of operations costs O(α(n)) each, where α is the inverse Ackermann function, below 5 for any input that fits in the universe. Path compression flattens trees during `find`; union by size keeps them shallow in the first place.

</details>

<details>
<summary><b>BFS or DFS to count connected components? Union-Find?</b></summary>

All three work in near-linear time. DFS or BFS is simplest when the whole graph is known up front. Union-Find is better when edges arrive one at a time and you must answer connectivity queries in between.

</details>

### 🧪 Practice

- [ ] 🟢 Flood Fill
- [ ] 🟡 Number of Islands
- [ ] 🟡 Max Area of Island
- [ ] 🟡 Clone Graph
- [ ] 🟡 Rotting Oranges
- [ ] 🟡 Course Schedule
- [ ] 🟡 Course Schedule II
- [ ] 🟡 Number of Provinces
- [ ] 🟡 Redundant Connection
- [ ] 🟡 Network Delay Time
- [ ] 🟡 Pacific Atlantic Water Flow
- [ ] 🔴 Word Ladder

---

# Part III · Algorithms & Patterns

<a id="ch13"></a>
## 13 · Sorting

> `Interviews ★★★★☆` · `At work ★★★★★`
>
> At work you call `std::sort`. In interviews you call `std::sort` *and* explain how merge sort and quicksort work. "Sort it first" is also one of the most effective problem-solving moves there is.

### 13.1 Sorting in practice

```cpp
vector<int> v = {5, 2, 9, 1};
sort(v.begin(), v.end());                               // ascending
sort(v.begin(), v.end(), greater<>());                  // descending
ranges::sort(v);                                        // C++20: no begin/end noise

struct Employee { string name; int age; };
vector<Employee> staff = {{"Ana", 31}, {"Bo", 25}, {"Cy", 31}};

sort(staff.begin(), staff.end(), [](const Employee& a, const Employee& b) {
    if (a.age != b.age) return a.age > b.age;           // oldest first…
    return a.name < b.name;                             // …ties broken by name
});
ranges::sort(staff, {}, &Employee::age);                // C++20 projection: sort by one field
```

> ⚠️ **The comparator contract (strict weak ordering).** `comp(a, b)` must mean "a goes strictly before b." Therefore `comp(x, x)` must be `false`. Writing `<=` or `>=` in a comparator is undefined behavior and can crash `std::sort` on inputs with duplicates. Always use `<` or `>`.

### 13.2 ⏱️ The STL sorting family

| Function | What it does | Cost |
|---|---|:--:|
| `sort` | Sorts. Equal elements may be reordered | O(n log n) |
| `stable_sort` | Sorts, keeping equal elements in their original order | O(n log n), uses extra memory |
| `partial_sort(b, b + k, e)` | Puts the smallest `k` in order at the front | O(n log k) |
| `nth_element(b, b + k, e)` | Puts the k-th element in its sorted position; smaller before it, larger after | O(n) average |
| `is_sorted` | Checks | O(n) |
| `unique` | Removes *adjacent* duplicates (sort first) | O(n) |

```cpp
vector<int> v = {3, 1, 3, 2, 1};
sort(v.begin(), v.end());
v.erase(unique(v.begin(), v.end()), v.end());           // sort + unique + erase: v = {1, 2, 3}

vector<int> score = {70, 95, 80};
vector<int> idx(score.size());
iota(idx.begin(), idx.end(), 0);                        // 0, 1, 2
sort(idx.begin(), idx.end(), [&](int a, int b) { return score[a] > score[b]; });
// idx = {1, 2, 0}: positions ranked by score, with the original array untouched
```

### 13.3 ⏱️ The algorithms you must be able to explain

| Algorithm | Best | Average | Worst | Extra space | Stable | Remember it as |
|---|:--:|:--:|:--:|:--:|:--:|---|
| Insertion | n | n² | n² | 1 | ✅ | Best for tiny or nearly-sorted input |
| **Merge** | n log n | n log n | n log n | n | ✅ | Guaranteed; the choice for linked lists and external sorting |
| **Quick** | n log n | n log n | n² | log n | ❌ | Fastest in practice; in-place and cache-friendly |
| Heap | n log n | n log n | n log n | 1 | ❌ | Guaranteed and in-place, but slower constants |
| Counting | n + k | n + k | n + k | k | ✅ | Integers in a small range `k`; not comparison-based |
| Bubble / selection | n² | n² | n² | 1 | — | Teaching tools. Know why they are slow |

**Stable** means elements that compare equal keep their original relative order. It matters when sorting by one field after another (sort by name, then stable-sort by department).

> ⚙️ **What `std::sort` really is.** In the major standard libraries, a hybrid in the **introsort** family: quicksort for speed, a switch to heapsort if recursion gets suspiciously deep (which guarantees O(n log n)), and insertion sort for small ranges. `std::stable_sort` is a merge sort. No comparison-based sort can beat Ω(n log n).

### 13.4 Merge sort: divide, sort halves, merge

```cpp
void mergeSort(vector<int>& a, int lo, int hi, vector<int>& tmp) {     // sorts the half-open range [lo, hi)
    if (hi - lo < 2) return;
    int mid = lo + (hi - lo) / 2;
    mergeSort(a, lo, mid, tmp);
    mergeSort(a, mid, hi, tmp);

    int i = lo, j = mid, k = lo;
    while (i < mid && j < hi) tmp[k++] = (a[j] < a[i]) ? a[j++] : a[i++];   // on ties take the left one → stable
    while (i < mid) tmp[k++] = a[i++];
    while (j < hi)  tmp[k++] = a[j++];
    copy(tmp.begin() + lo, tmp.begin() + hi, a.begin() + lo);
}
// Usage:  vector<int> tmp(a.size());  mergeSort(a, 0, a.size(), tmp);
```

### 13.5 Quicksort: partition around a pivot, recurse on both sides

```cpp
void quickSort(vector<int>& a, int lo, int hi) {          // sorts the closed range [lo, hi]
    if (lo >= hi) return;
    int pivot = a[lo + (hi - lo) / 2];                    // middle element: no worst case on sorted input
    int i = lo, j = hi;
    while (i <= j) {
        while (a[i] < pivot) ++i;                         // find something on the left that belongs right
        while (a[j] > pivot) --j;                         // find something on the right that belongs left
        if (i <= j) swap(a[i++], a[j--]);
    }
    quickSort(a, lo, j);
    quickSort(a, i, hi);
}
// Usage:  quickSort(a, 0, (int)a.size() - 1);
```

**Quickselect** uses the same partition step but recurses into only the side containing index `k`, finding the k-th smallest in O(n) on average. That is `nth_element`.

### 13.6 Counting sort: when values are small integers

```cpp
void countingSort(vector<int>& a, int maxValue) {         // every value is in [0, maxValue]
    vector<int> count(maxValue + 1, 0);
    for (int x : a) ++count[x];
    int k = 0;
    for (int value = 0; value <= maxValue; ++value)
        while (count[value]-- > 0) a[k++] = value;
}
```

### 13.7 ⚠️ Pitfalls

- **`<=` in a comparator** (see the warning above).
- **Sorting loses the original positions.** If you need them afterward, sort indices or pairs of `{value, index}`.
- **`std::sort` needs random access.** It does not work on `std::list`; call `myList.sort()`.
- **Assuming stability.** `std::sort` is not stable. Use `stable_sort` or add a tie-breaker.
- **Expensive comparators.** The comparator runs O(n log n) times; precompute keys when they are costly.

### 🎯 Interview Q&A

<details>
<summary><b>Quicksort vs. merge sort: when do you choose each?</b></summary>

Quicksort sorts in place with excellent cache behavior and is usually fastest on arrays, but it is unstable and O(n²) in the worst case without safeguards. Merge sort guarantees O(n log n) and is stable, at the cost of O(n) extra memory. Choose merge sort for linked lists (no random access needed, no extra memory), for data too big for RAM, and whenever stability is required.

</details>

<details>
<summary><b>What triggers quicksort's O(n²) worst case, and how is it avoided?</b></summary>

Consistently bad pivots that split the range into sizes 0 and n − 1, such as choosing the first element on already-sorted input. Remedies: a random or median-of-three pivot, and falling back to heapsort when recursion gets too deep, which is what introsort does.

</details>

<details>
<summary><b>Can you sort faster than O(n log n)?</b></summary>

Not with comparisons alone: distinguishing n! possible orderings needs about log₂(n!) ≈ n log n comparisons. Counting sort and radix sort avoid comparisons by using the keys as array indices, reaching O(n + k) when keys are integers in a limited range.

</details>

<details>
<summary><b>How would you sort a 100 GB file with 8 GB of RAM?</b></summary>

External merge sort. Read chunks that fit in memory, sort each, and write them out as sorted runs. Then merge all the runs with a k-way merge driven by a min-heap, reading and writing sequentially through buffers.

</details>

### 🧪 Practice

- [ ] 🟡 Sort an Array (write merge sort and quicksort yourself)
- [ ] 🟡 Sort Colors
- [ ] 🟡 Sort List
- [ ] 🟡 Largest Number

---

<a id="ch14"></a>
## 14 · Binary Search

> `Interviews ★★★★★` · `At work ★★★★☆`
>
> Twenty steps to search a million items. Easy to describe, notoriously easy to get wrong by one. Learn one template and never improvise.

### 14.1 🧠 The real requirement: a monotonic yes/no question

Binary search does not need a sorted array as such. It needs a question whose answers look like `F F F F T T T T`: false up to some point, then true forever. Binary search finds that boundary.

```
   index:       0   1   2   3   4   5   6   7
   a[i] >= 7?   F   F   F   F   T   T   T   T
                                ▲
                    the first T is what we are looking for
```

### 14.2 The one template

```cpp
// First index whose value is >= target, or a.size() if there is none.  Identical to std::lower_bound.
int lowerBound(const vector<int>& a, int target) {
    int lo = 0, hi = a.size();              // the answer lies in [lo, hi]; hi starts ONE PAST the end
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;       // never (lo + hi) / 2: that sum can overflow
        if (a[mid] < target) lo = mid + 1;  // mid answers "F": the boundary is to the right of mid
        else                 hi = mid;      // mid answers "T": the boundary is mid or to its left
    }
    return lo;                              // lo == hi == the first "T"
}
```

**Why it can't loop forever:** `mid` is always strictly less than `hi`, so `hi = mid` shrinks the range, and `lo = mid + 1` obviously does. Every variation in this chapter is this loop with a different yes/no question.

### 14.3 Use the STL when you can

```cpp
vector<int> a = {1, 3, 3, 3, 7, 9};
auto first = lower_bound(a.begin(), a.end(), 3);     // first element >= 3   → index 1
auto after = upper_bound(a.begin(), a.end(), 3);     // first element >  3   → index 4
int  count = after - first;                          // number of 3s         → 3
int  index = first - a.begin();                      // iterator → index     → 1
bool found = binary_search(a.begin(), a.end(), 7);   // true
```

| You want… | Expression |
|---|---|
| First element ≥ x | `lower_bound(x)` |
| First element > x | `upper_bound(x)` |
| Last element ≤ x | `upper_bound(x) - 1` (check it isn't `begin()` first) |
| Last element < x | `lower_bound(x) - 1` (same check) |
| How many equal x | `upper_bound(x) - lower_bound(x)` |
| Does x exist | `binary_search(x)` |

### 14.4 Binary search on the answer

When a problem asks for the **minimum value that works** (or the maximum), and "works" is monotonic, search over the answers themselves.

> *Koko has piles of bananas and `h` hours. Each hour she eats up to `speed` bananas from one pile. Find the minimum speed that finishes in time.*

```cpp
int minEatingSpeed(const vector<int>& piles, int h) {
    auto canFinish = [&](int speed) {                      // monotonic: if a speed works, every faster one does too
        long long hours = 0;
        for (int p : piles) hours += (p + speed - 1) / speed;      // ceil(p / speed) in integers
        return hours <= h;
    };
    int lo = 1, hi = *max_element(piles.begin(), piles.end());
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canFinish(mid)) hi = mid;                      // works: try something slower
        else                lo = mid + 1;                  // too slow
    }
    return lo;
}
```

**Recipe:** ① What quantity am I minimizing or maximizing? ② If value `x` is feasible, is `x + 1` also feasible (or `x − 1`)? ③ Write `feasible(x)`. ④ Binary search over the range of possible answers. Total cost: O(cost of `feasible` × log(range)).

### 14.5 Rotated sorted arrays

At least one half around `mid` is always properly sorted. Decide which, then check whether the target lies inside it.

```cpp
int searchRotated(const vector<int>& a, int target) {
    int lo = 0, hi = (int)a.size() - 1;                    // closed range [lo, hi] this time
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[lo] <= a[mid]) {                             // the left half [lo, mid] is sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1;
            else                                    lo = mid + 1;
        } else {                                           // the right half [mid, hi] is sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1;
            else                                    hi = mid - 1;
        }
    }
    return -1;
}
```

### 14.6 ⚠️ Pitfalls

- **Infinite loop.** With `mid` rounded down, never write `lo = mid`. (If you truly need it, round `mid` up.)
- **Mixing conventions.** Half-open (`hi = size`, `while (lo < hi)`, `hi = mid`) or closed (`hi = size − 1`, `while (lo <= hi)`, `hi = mid − 1`). Pick one per function.
- **Overflow in `(lo + hi) / 2`.** Use `lo + (hi - lo) / 2`.
- **Searching unsorted data.** The result is meaningless and there is no error message.
- **`std::lower_bound` on a `set` or `map`** is O(n), because their iterators cannot jump. Use the member function `s.lower_bound(x)`.

### 🎯 Interview Q&A

<details>
<summary><b>Why is binary search O(log n)?</b></summary>

Each step halves the remaining range. Starting from `n`, the range reaches size 1 after log₂(n) halvings: about 20 steps for a million elements and 30 for a billion.

</details>

<details>
<summary><b>Can you binary search a linked list?</b></summary>

Not usefully. Reaching the middle of a list takes O(n), so the total is O(n) instead of O(log n). Binary search needs O(1) random access; structures such as skip lists and balanced trees exist to give linked data that ability.

</details>

<details>
<summary><b>How do you binary search over real numbers, such as a square root?</b></summary>

There is no "next" value, so iterate a fixed number of times (for example, 100) or until `hi - lo` is below a tolerance, setting `lo = mid` or `hi = mid` according to the predicate. Do not use `lo < hi` with `mid + 1`.

</details>

### 🧪 Practice

- [ ] 🟢 Binary Search
- [ ] 🟢 Search Insert Position
- [ ] 🟢 First Bad Version
- [ ] 🟡 Find First and Last Position of Element in Sorted Array
- [ ] 🟡 Search in Rotated Sorted Array
- [ ] 🟡 Find Minimum in Rotated Sorted Array
- [ ] 🟡 Search a 2D Matrix
- [ ] 🟡 Koko Eating Bananas
- [ ] 🟡 Capacity To Ship Packages Within D Days
- [ ] 🔴 Median of Two Sorted Arrays

---

<a id="ch15"></a>
## 15 · Two Pointers & Sliding Window

> `Interviews ★★★★★` · `At work ★★★☆☆`
>
> Two indices that only ever move forward (or toward each other) turn a quadratic "check every pair" into a single linear pass.

### 15.1 🧠 Three flavors of two pointers

| Flavor | Movement | Typical problems |
|---|---|---|
| **Opposite ends** | `l` rightward, `r` leftward, until they meet | Pair sum in a sorted array, palindromes, container with most water |
| **Read / write** | Both forward; `write` trails `read` | Remove duplicates or elements in place, move zeroes |
| **Two sequences** | One pointer per sequence | Merging sorted arrays, checking a subsequence |

```cpp
pair<int, int> pairWithSum(const vector<int>& sorted, int target) {
    int l = 0, r = (int)sorted.size() - 1;
    while (l < r) {
        int sum = sorted[l] + sorted[r];
        if (sum == target) return {l, r};
        if (sum < target) ++l;          // need a bigger sum: only moving l right can do that
        else              --r;          // need a smaller sum: only moving r left can do that
    }
    return {-1, -1};
}

int removeDuplicates(vector<int>& a) {              // sorted input; returns the new length
    if (a.empty()) return 0;
    int write = 1;
    for (int read = 1; read < (int)a.size(); ++read)
        if (a[read] != a[write - 1]) a[write++] = a[read];
    return write;
}
```

**3Sum** is "sort, fix one element, then run opposite-ends on the rest," with care to skip duplicates:

```cpp
vector<vector<int>> threeSum(vector<int> a) {
    sort(a.begin(), a.end());
    vector<vector<int>> out;
    int n = a.size();
    for (int i = 0; i < n - 2; ++i) {
        if (i > 0 && a[i] == a[i - 1]) continue;                // skip duplicate first elements
        int l = i + 1, r = n - 1;
        while (l < r) {
            int sum = a[i] + a[l] + a[r];
            if (sum < 0) ++l;
            else if (sum > 0) --r;
            else {
                out.push_back({a[i], a[l], a[r]});
                ++l;
                --r;
                while (l < r && a[l] == a[l - 1]) ++l;          // skip duplicate second elements
            }
        }
    }
    return out;                                                 // O(n²)
}
```

### 15.2 🧠 Sliding window

A window `[l, r]` over a contiguous run. `r` expands it one element at a time, `l` shrinks it when needed, and a small piece of state (a sum, a count table) is updated incrementally instead of being recomputed.

```
   a:   [ 2   3   1   2   4   3 ]
              └───────┘              window [l=1, r=3], sum = 6
              l       r
                  └───────┘          slide: add a[4], drop a[1], sum = 7
```

**Fixed-size window:**

```cpp
int maxSumOfK(const vector<int>& a, int k) {
    int window = 0, best = INT_MIN;
    for (int r = 0; r < (int)a.size(); ++r) {
        window += a[r];                             // one element enters on the right
        if (r >= k) window -= a[r - k];             // one element leaves on the left
        if (r >= k - 1) best = max(best, window);   // the window is full: record it
    }
    return best;
}
```

**Variable-size window, longest valid:** expand, then shrink *until valid*, then record.

```cpp
int lengthOfLongestSubstring(const string& s) {
    array<int, 256> count{};
    int best = 0;
    for (int l = 0, r = 0; r < (int)s.size(); ++r) {
        ++count[(unsigned char)s[r]];                       // 1. expand: take s[r]
        while (count[(unsigned char)s[r]] > 1)              // 2. shrink until no character repeats
            --count[(unsigned char)s[l++]];
        best = max(best, r - l + 1);                        // 3. [l, r] is valid: record its length
    }
    return best;
}
```

**Variable-size window, shortest valid:** expand, then *while valid*, record and shrink.

```cpp
int minSubArrayLen(int target, const vector<int>& a) {      // all numbers positive
    int best = INT_MAX;
    long long sum = 0;
    for (int l = 0, r = 0; r < (int)a.size(); ++r) {
        sum += a[r];
        while (sum >= target) {                             // valid: record it, then try to do better
            best = min(best, r - l + 1);
            sum -= a[l++];
        }
    }
    return best == INT_MAX ? 0 : best;
}
```

> ⏱️ Both loops together are O(n): `l` and `r` each move forward at most `n` times.
>
> ⚠️ **A sliding window needs monotonicity:** growing the window must only push it toward (or away from) validity. With negative numbers in a sum problem, that breaks. Use prefix sums and a hash map instead ([Chapter 16](#ch16)).

### 🎯 Interview Q&A

<details>
<summary><b>Why is the two-pointer pair-sum correct? Couldn't it skip the answer?</b></summary>

When `sorted[l] + sorted[r]` is too small, `sorted[l]` cannot pair with anything, because `sorted[r]` is the largest candidate left; discarding `l` is safe. Symmetrically for `r` when the sum is too large. Each step discards an element that provably belongs to no solution, so nothing is missed.

</details>

<details>
<summary><b>How do you recognize a sliding-window problem?</b></summary>

The words "contiguous subarray" or "substring," combined with "longest," "shortest," or "number of" windows satisfying a condition that can be maintained incrementally: at most k distinct characters, sum at least S, no repeats. If elements can be negative and the condition is about sums, it is usually a prefix-sum problem instead.

</details>

### 🧪 Practice

- [ ] 🟢 Remove Duplicates from Sorted Array
- [ ] 🟡 Two Sum II - Input Array Is Sorted
- [ ] 🟡 3Sum
- [ ] 🟡 Container With Most Water
- [ ] 🟡 Longest Substring Without Repeating Characters
- [ ] 🟡 Longest Repeating Character Replacement
- [ ] 🟡 Permutation in String
- [ ] 🟡 Minimum Size Subarray Sum
- [ ] 🔴 Trapping Rain Water
- [ ] 🔴 Minimum Window Substring

---

<a id="ch16"></a>
## 16 · Prefix Sums

> `Interviews ★★★★☆` · `At work ★★★☆☆`
>
> Spend O(n) once, then answer any range-sum question in O(1).

### 16.1 🧠 The idea

```
   a   =       [ 3,  1,  4,  1,  5 ]
   pre =  [ 0,   3,  4,  8,  9, 14 ]        pre[i] = sum of the first i elements

   sum of a[1..3]  =  pre[4] - pre[1]  =  9 - 3  =  6
```

```cpp
vector<long long> buildPrefix(const vector<int>& a) {
    vector<long long> pre(a.size() + 1, 0);              // one extra slot: pre[0] = 0 removes the edge cases
    for (size_t i = 0; i < a.size(); ++i) pre[i + 1] = pre[i] + a[i];
    return pre;
}
// Sum of a[l..r] inclusive  =  pre[r + 1] - pre[l]
```

### 16.2 Prefix sum + hash map

"How many subarrays sum to `k`?" A subarray ending here sums to `k` exactly when some earlier prefix equals `current prefix − k`. Count those as you go.

```cpp
int subarraySum(const vector<int>& a, int k) {
    unordered_map<long long, int> seen = {{0, 1}};       // prefix sum → how many times it has occurred
    long long prefix = 0;                                // the {0, 1} entry stands for the empty prefix
    int count = 0;
    for (int x : a) {
        prefix += x;
        if (auto it = seen.find(prefix - k); it != seen.end())
            count += it->second;                         // each such earlier prefix starts a valid subarray ending here
        ++seen[prefix];
    }
    return count;                                        // O(n), and it works with negative numbers
}
```

The same shape solves "longest subarray with sum k," "subarray sum divisible by k" (store `prefix % k`), and "equal number of 0s and 1s" (treat 0 as −1).

> ✅ **Related tools.** A **difference array** is the inverse trick: to add `v` to every element of `[l, r]`, do `diff[l] += v; diff[r + 1] -= v;` and take one prefix sum at the end. **2-D prefix sums** answer rectangle-sum queries in O(1) by inclusion–exclusion.

### 🧪 Practice

- [ ] 🟢 Range Sum Query - Immutable
- [ ] 🟢 Find Pivot Index
- [ ] 🟡 Subarray Sum Equals K
- [ ] 🟡 Contiguous Array

---

<a id="ch17"></a>
## 17 · Recursion & Backtracking

> `Interviews ★★★★☆` · `At work ★★★☆☆`
>
> Backtracking is how you generate "all possible" anything: a depth-first walk over a tree of decisions, undoing each choice on the way back up.

### 17.1 🧠 Recursion in three questions

1. **Base case:** what input is so small that the answer is immediate?
2. **Recursive case:** how do I reduce the problem to a smaller one of the same shape?
3. **Trust:** assuming the recursive call works, how do I use its result?

### 17.2 🧠 The backtracking template

```
   backtrack(state):
       if state is a complete solution:  record it, return
       for each choice available now:
           if the choice is invalid:     skip it            ← pruning
           make the choice
           backtrack(next state)
           undo the choice                                  ← the "back" in backtracking
```

```
   Decision tree for subsets of {1, 2, 3}:

                         []
              ┌──────────┼──────────┐
             [1]        [2]        [3]
           ┌──┴──┐       │
        [1,2]  [1,3]   [2,3]
          │
       [1,2,3]                         every node is one subset: 8 in total
```

### 17.3 The three canonical problems

**Subsets:** every node of the tree is an answer.

```cpp
vector<vector<int>> subsets(const vector<int>& nums) {
    vector<vector<int>> out;
    vector<int> cur;
    auto go = [&](auto&& self, int start) -> void {
        out.push_back(cur);                             // record the subset built so far
        for (int i = start; i < (int)nums.size(); ++i) {
            cur.push_back(nums[i]);                     // choose
            self(self, i + 1);                          // explore (i + 1: only look forward, so no duplicates)
            cur.pop_back();                             // un-choose
        }
    };
    go(go, 0);
    return out;                                         // 2ⁿ subsets
}
```

**Permutations:** fill positions one at a time by swapping each remaining element into place.

```cpp
vector<vector<int>> permutations(vector<int> nums) {
    vector<vector<int>> out;
    auto go = [&](auto&& self, int first) -> void {
        if (first == (int)nums.size()) { out.push_back(nums); return; }
        for (int i = first; i < (int)nums.size(); ++i) {
            swap(nums[first], nums[i]);                 // choose nums[i] for position `first`
            self(self, first + 1);
            swap(nums[first], nums[i]);                 // undo
        }
    };
    go(go, 0);
    return out;                                         // n! permutations
}
```

**Combination sum:** pruning cuts off branches that can no longer succeed.

```cpp
vector<vector<int>> combinationSum(vector<int> candidates, int target) {
    sort(candidates.begin(), candidates.end());
    vector<vector<int>> out;
    vector<int> cur;
    auto go = [&](auto&& self, int start, int remaining) -> void {
        if (remaining == 0) { out.push_back(cur); return; }
        for (int i = start; i < (int)candidates.size(); ++i) {
            if (candidates[i] > remaining) break;       // prune: sorted, so everything after is too big as well
            cur.push_back(candidates[i]);
            self(self, i, remaining - candidates[i]);   // i, not i + 1: a number may be reused
            cur.pop_back();
        }
    };
    go(go, 0, target);
    return out;
}
```

### 17.4 The variations at a glance

| Problem | Recurse with | Extra rule |
|---|---|---|
| Subsets / combinations | `i + 1` | — |
| Combinations with reuse | `i` | — |
| Input contains duplicates | `i + 1` | Sort first; skip when `i > start && a[i] == a[i - 1]` |
| Permutations | every unused element | A `used[]` array, or the swap trick above |
| Grid paths (Word Search) | each of 4 neighbors | Mark the cell visited before recursing, unmark after |
| Constraint puzzles (N-Queens, Sudoku) | next row or cell | Check validity *before* placing |

> ⏱️ Backtracking is exponential by nature: O(n · 2ⁿ) for subsets, O(n · n!) for permutations. That is acceptable because the constraints are small (n ≤ 20 or so). If n is large, the problem wants DP or greedy instead.

### 17.5 ⚠️ Pitfalls

- **Forgetting to undo.** Every `push_back` needs its `pop_back`, every mark its unmark.
- **Passing the working vector by value.** That copies it on every call. Share one by reference and undo your changes.
- **Missing or unreachable base case** → infinite recursion and a stack overflow.
- **Duplicate results** when the input has repeated values. Sort and skip equal siblings.

### 🎯 Interview Q&A

<details>
<summary><b>Backtracking vs. dynamic programming?</b></summary>

Backtracking enumerates candidates and is the right tool when you must *list* all solutions or when choices constrain each other in complicated ways. DP applies when you only need a count or an optimum and the same subproblems recur, so their answers can be stored and reused. Many DP solutions start life as a backtracking recursion to which you add a cache.

</details>

<details>
<summary><b>Recursion vs. iteration?</b></summary>

Anything recursive can be written iteratively with an explicit stack. Recursion is clearer for tree-shaped problems but uses call-stack memory proportional to its depth and risks overflow on deep inputs. C++ does not guarantee tail-call optimization, so don't rely on it.

</details>

### 🧪 Practice

- [ ] 🟡 Subsets
- [ ] 🟡 Subsets II
- [ ] 🟡 Permutations
- [ ] 🟡 Combination Sum
- [ ] 🟡 Generate Parentheses
- [ ] 🟡 Letter Combinations of a Phone Number
- [ ] 🟡 Word Search
- [ ] 🟡 Palindrome Partitioning
- [ ] 🔴 N-Queens

---

<a id="ch18"></a>
## 18 · Dynamic Programming

> `Interviews ★★★★★` · `At work ★★☆☆☆`
>
> The topic people fear most, and the most learnable. DP is recursion that remembers. If you can write the brute-force recursion, you are one cache away from the answer.

### 18.1 🧠 What DP is

```
                        fib(5)
                      /        \
                 fib(4)        fib(3)          fib(3) is computed twice,
                /      \       /    \          fib(2) three times…
            fib(3)   fib(2) fib(2) fib(1)
            /    \                              naive:     O(2ⁿ)
        fib(2) fib(1)                           memoized:  O(n)
```

A problem is a DP problem when it has both:

- **Overlapping subproblems:** the recursion asks the same question many times.
- **Optimal substructure:** the best answer to the whole is built from best answers to its parts.

### 18.2 The five-step method

| Step | Ask yourself | Example: Climbing Stairs (1 or 2 steps at a time) |
|:--:|---|---|
| 1 | **State.** What does `dp[i]` mean, in one plain sentence? | `dp[i]` = number of ways to reach step `i` |
| 2 | **Transition.** How does a state follow from smaller ones? | `dp[i] = dp[i-1] + dp[i-2]` |
| 3 | **Base cases.** Which states are known outright? | `dp[0] = 1`, `dp[1] = 1` |
| 4 | **Order.** What must be computed before what? | Increasing `i` |
| 5 | **Answer.** Where is it? Can memory be reduced? | `dp[n]`; only the last two values are needed |

> ✅ **Step 1 is the whole game.** If you cannot state what `dp[i]` means in one sentence, stop and think; no amount of coding will rescue a vague state.

### 18.3 One problem, three implementations

```cpp
// ① Top-down (memoization): write the natural recursion, then cache each result.
long long climbMemo(int n, vector<long long>& memo) {     // call with memo = vector<long long>(n + 1, -1)
    if (n <= 1) return 1;
    if (memo[n] != -1) return memo[n];
    return memo[n] = climbMemo(n - 1, memo) + climbMemo(n - 2, memo);
}

// ② Bottom-up (tabulation): fill a table starting from the base cases.
long long climbTable(int n) {
    vector<long long> dp(n + 1, 1);                       // dp[i] = ways to reach step i
    for (int i = 2; i <= n; ++i) dp[i] = dp[i - 1] + dp[i - 2];
    return dp[n];
}

// ③ Space-optimized: dp[i] depends only on the previous two values.
long long climbOptimized(int n) {
    long long prev = 1, cur = 1;
    for (int i = 2; i <= n; ++i) {
        long long next = prev + cur;
        prev = cur;
        cur = next;
    }
    return cur;
}
```

| | Top-down (memoization) | Bottom-up (tabulation) |
|---|---|---|
| Written as | Recursion plus a cache | Loops filling a table |
| Easier to | Derive from the brute force | Optimize for space |
| Computes | Only the states it reaches | Every state |
| Risk | Stack overflow on deep recursion | Getting the loop order wrong |

**Interview workflow:** brute-force recursion → notice repeated states → add a memo → (if asked) convert to a table → (if asked) shrink the memory.

### 18.4 The DP families that cover most interviews

#### ① Linear: decide at each position

*House Robber: maximize loot without robbing two adjacent houses.*
State: `dp[i]` = best loot from the first `i` houses. Transition: skip house `i`, or rob it on top of `dp[i-2]`.

```cpp
int rob(const vector<int>& nums) {
    int prev2 = 0, prev1 = 0;                // best totals up to two houses back, and one house back
    for (int x : nums) {
        int cur = max(prev1, prev2 + x);     // skip this house, or rob it
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

#### ② Unbounded knapsack: unlimited copies of each item

*Coin Change: fewest coins to make an amount.*
State: `dp[a]` = fewest coins that sum to `a`. Transition: try each coin as the last one used.

```cpp
int coinChange(const vector<int>& coins, int amount) {
    const int INF = INT_MAX;
    vector<int> dp(amount + 1, INF);
    dp[0] = 0;
    for (int a = 1; a <= amount; ++a)
        for (int c : coins)
            if (c <= a && dp[a - c] != INF)          // guard: INF + 1 would overflow
                dp[a] = min(dp[a], dp[a - c] + 1);
    return dp[amount] == INF ? -1 : dp[amount];
}
```

#### ③ 0/1 knapsack: each item at most once

State: `dp[c]` = best value achievable with capacity `c` using the items seen so far.

```cpp
int knapsack(const vector<int>& weight, const vector<int>& value, int capacity) {
    vector<int> dp(capacity + 1, 0);
    for (size_t i = 0; i < weight.size(); ++i)
        for (int c = capacity; c >= weight[i]; --c)           // DOWNWARD, so item i is counted at most once
            dp[c] = max(dp[c], dp[c - weight[i]] + value[i]);
    return dp[capacity];
}
```

> ⚠️ **The direction of the inner loop is the whole difference.** Downward → each item used once (0/1). Upward → items reusable (unbounded). "Partition Equal Subset Sum" and "Target Sum" are 0/1 knapsacks in disguise.

#### ④ Longest increasing subsequence

The O(n²) version, which you should derive first: `dp[i]` = length of the longest increasing subsequence ending at `i` = 1 + the best `dp[j]` over all `j < i` with `a[j] < a[i]`. The O(n log n) version keeps the smallest possible tail for each length:

```cpp
int lengthOfLIS(const vector<int>& nums) {
    vector<int> tails;                                  // tails[k] = smallest tail of any increasing run of length k + 1
    for (int x : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x);      // x extends the longest run found so far
        else *it = x;                                   // x is a better (smaller) tail for that length
    }
    return tails.size();
}
```

#### ⑤ Two sequences: a 2-D table

*Longest Common Subsequence.* State: `dp[i][j]` = LCS of the first `i` characters of `a` and the first `j` of `b`.

```
            ""   a   b   c   d   e
       ""    0   0   0   0   0   0
       a     0   1   1   1   1   1
       c     0   1   1   2   2   2
       e     0   1   1   2   2   3      ◄── LCS("ace", "abcde") = 3
```

```cpp
int longestCommonSubsequence(const string& a, const string& b) {
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j)
            dp[i][j] = (a[i - 1] == b[j - 1])
                     ? dp[i - 1][j - 1] + 1                     // characters match: extend the diagonal
                     : max(dp[i - 1][j], dp[i][j - 1]);         // no match: drop one character from either string
    return dp[n][m];
}
```

**Edit Distance** uses the same table with a different transition: if the characters match, `dp[i-1][j-1]`; otherwise `1 + min(dp[i-1][j-1], dp[i-1][j], dp[i][j-1])` for replace, delete, insert.

#### ⑥ Grid paths

State: `dp[r][c]` = best cost to reach cell `(r, c)` moving only right or down. Each row depends only on the row above, so one row of memory is enough:

```cpp
int minPathSum(const vector<vector<int>>& grid) {
    int rows = grid.size(), cols = grid[0].size();
    vector<int> dp(cols, INT_MAX);                      // dp[c] = cheapest path to column c of the current row
    dp[0] = 0;
    for (int r = 0; r < rows; ++r) {
        dp[0] += grid[r][0];                            // first column: reachable only from above
        for (int c = 1; c < cols; ++c)
            dp[c] = min(dp[c], dp[c - 1]) + grid[r][c]; // from above (old dp[c]) or from the left (dp[c - 1])
    }
    return dp[cols - 1];
}
```

### 18.5 Recognizing DP

| The problem says… | Likely family |
|---|---|
| "Number of ways to…" | Counting DP (add the options) |
| "Minimum / maximum cost, profit, length…" | Optimization DP (min or max over the options) |
| "Can you reach / make / partition…?" | Boolean DP, often a knapsack |
| "Longest … subsequence" | LIS or LCS shape |
| Two strings | 2-D table indexed by a prefix of each |
| Choose items under a capacity or a sum | Knapsack |
| n ≤ a few thousand | O(n²) states or transitions are expected |

### 18.6 ⚠️ Pitfalls

- **A vague state.** Fix the one-sentence definition before writing code.
- **Off-by-one between `dp` and the input.** With `dp` sized `n + 1`, `dp[i]` usually refers to the first `i` items, so the current item is `a[i - 1]`.
- **`INT_MAX + 1` overflow** when "infinity" takes part in arithmetic. Guard it, or use a smaller sentinel such as `1e9`.
- **Wrong fill order.** Every state you read must already be final.
- **Hash-map memo on a dense state space.** A `vector` indexed by the state is several times faster.
- **Trying greedy where DP is needed.** If a small counterexample breaks the greedy choice, it is DP ([Chapter 19](#ch19)).

### 🎯 Interview Q&A

<details>
<summary><b>Memoization vs. tabulation: which do you prefer and why?</b></summary>

Memoization follows the recursive definition directly, computes only reachable states, and is quickest to get right under pressure. Tabulation has no recursion overhead or depth limit and makes space optimization easy because you control the order. I typically derive top-down, then convert if depth or memory becomes a concern.

</details>

<details>
<summary><b>How do you recover the actual solution, not just its value?</b></summary>

Either store, for each state, which choice produced its value (a parent pointer), or walk backward through the finished table from the answer, at each step re-deriving which transition matches. For LCS, start at `dp[n][m]` and move diagonally on a match, otherwise toward the larger neighbor.

</details>

<details>
<summary><b>DP vs. greedy vs. divide and conquer?</b></summary>

All three break a problem into subproblems. Divide and conquer has *independent* subproblems (merge sort). DP has *overlapping* subproblems whose answers are cached. Greedy commits to one locally best choice without exploring alternatives, which is valid only when that choice can be proven safe.

</details>

<details>
<summary><b>How do you work out the complexity of a DP solution?</b></summary>

Time = number of states × work per transition. Space = number of states kept. Coin Change has `amount` states and tries every coin for each: O(amount × coins) time, O(amount) space.

</details>

### 🧪 Practice

- [ ] 🟢 Climbing Stairs
- [ ] 🟡 House Robber
- [ ] 🟡 House Robber II
- [ ] 🟡 Coin Change
- [ ] 🟡 Longest Increasing Subsequence
- [ ] 🟡 Longest Common Subsequence
- [ ] 🟡 Word Break
- [ ] 🟡 Unique Paths
- [ ] 🟡 Partition Equal Subset Sum
- [ ] 🟡 Decode Ways
- [ ] 🟡 Maximum Product Subarray
- [ ] 🟡 Edit Distance

---

<a id="ch19"></a>
## 19 · Greedy & Intervals

> `Interviews ★★★★☆` · `At work ★★★☆☆`
>
> Greedy algorithms are short and fast. The hard part is knowing when they are *correct*.

### 19.1 🧠 Greedy: take the best-looking option and never look back

It works only when a locally optimal choice is guaranteed to be part of some globally optimal solution.

> **A quick sanity test.** Coins `{1, 3, 4}`, amount `6`. Greedy takes 4 + 1 + 1 (three coins). The optimum is 3 + 3 (two). One counterexample is enough: this problem needs DP.
>
> ✅ Before trusting a greedy idea, spend one minute trying to break it with a tiny input. If you can't, say in one sentence why the greedy choice is safe (the "exchange argument": any optimal solution can be rewritten to include the greedy choice without getting worse).

```cpp
bool canJump(const vector<int>& nums) {                 // nums[i] = longest jump allowed from index i
    int farthest = 0;
    for (int i = 0; i < (int)nums.size(); ++i) {
        if (i > farthest) return false;                 // index i cannot be reached at all
        farthest = max(farthest, i + nums[i]);
    }
    return true;
}
```

### 19.2 Intervals: sort, then sweep

Two intervals `[a, b]` and `[c, d]` overlap exactly when `a <= d && c <= b`. Nearly every interval problem begins with a sort.

| Goal | Sort by | Then |
|---|---|---|
| Merge overlapping intervals | **Start** | Extend the last merged interval, or begin a new one |
| Fit in the most non-overlapping intervals | **End** | Take each interval that starts after the last one taken ends |
| Rooms needed at the busiest moment | Start, with a min-heap of end times | Reuse the room that frees up earliest |

```cpp
vector<vector<int>> mergeIntervals(vector<vector<int>> intervals) {
    sort(intervals.begin(), intervals.end());                        // by start
    vector<vector<int>> merged;
    for (const auto& cur : intervals) {
        if (!merged.empty() && cur[0] <= merged.back()[1])
            merged.back()[1] = max(merged.back()[1], cur[1]);        // overlaps the last one: extend it
        else
            merged.push_back(cur);                                   // a gap: start a new interval
    }
    return merged;
}

int maxNonOverlapping(vector<pair<int, int>> meetings) {             // {start, end}
    sort(meetings.begin(), meetings.end(),
         [](const auto& a, const auto& b) { return a.second < b.second; });   // earliest finish first
    int count = 0, lastEnd = INT_MIN;
    for (auto [start, end] : meetings)
        if (start >= lastEnd) {                                      // compatible with everything taken so far
            ++count;
            lastEnd = end;
        }
    return count;
}
```

Why earliest-finish-first is right: finishing sooner leaves the most room for everything that follows, so swapping any other first choice for the earliest-finishing one never hurts.

### 🎯 Interview Q&A

<details>
<summary><b>How do you decide between greedy and DP?</b></summary>

Try to find a counterexample to the greedy choice. If one exists, or the choice now clearly restricts later options in ways that matter, use DP. If you can argue that swapping any optimal solution's first choice for the greedy one keeps it optimal, greedy is correct and far cheaper.

</details>

### 🧪 Practice

- [ ] 🟡 Merge Intervals
- [ ] 🟡 Insert Interval
- [ ] 🟡 Non-overlapping Intervals
- [ ] 🟡 Minimum Number of Arrows to Burst Balloons
- [ ] 🟡 Jump Game
- [ ] 🟡 Jump Game II
- [ ] 🟡 Gas Station

---

<a id="ch20"></a>
## 20 · Bit Manipulation

> `Interviews ★★★☆☆` · `At work ★★★☆☆`
>
> A small toolkit. Know the operators, a few standard tricks, and the XOR property.

### 20.1 The operators

| Operator | Name | 4-bit example | Use |
|:--:|---|---|---|
| `a & b` | AND | `1100 & 1010 = 1000` | Test or clear bits (masking) |
| `a \| b` | OR | `1100 \| 1010 = 1110` | Set bits |
| `a ^ b` | XOR | `1100 ^ 1010 = 0110` | Toggle bits; find differences |
| `~a` | NOT | `~1100 = 0011` | Invert every bit |
| `a << k` | Shift left | `0011 << 2 = 1100` | Multiply by 2ᵏ |
| `a >> k` | Shift right | `1100 >> 2 = 0011` | Divide by 2ᵏ |

### 20.2 The standard tricks

```cpp
unsigned x = 0b1011'0100;
int k = 2;

bool     isSet      = (x >> k) & 1;       // is bit k set?
unsigned withBit    = x | (1u << k);      // set bit k
unsigned withoutBit = x & ~(1u << k);     // clear bit k
unsigned flipped    = x ^ (1u << k);      // toggle bit k
unsigned lowest     = x & (~x + 1);       // isolate the lowest set bit
unsigned dropped    = x & (x - 1);        // remove the lowest set bit
bool     powerOfTwo = x != 0 && (x & (x - 1)) == 0;    // exactly one bit set
int      ones       = popcount(x);        // C++20 <bit>; also countl_zero, countr_zero, has_single_bit, bit_width
```

### 20.3 XOR: the canceling operator

`a ^ a = 0`, `a ^ 0 = a`, and order does not matter. So XOR-ing a whole collection cancels everything that appears an even number of times.

```cpp
int singleNumber(const vector<int>& nums) {      // every value appears twice, except one
    int x = 0;
    for (int v : nums) x ^= v;                   // pairs cancel; the loner remains
    return x;
}
```

### 20.4 A bitmask is a tiny set

An `n`-bit integer can represent any subset of `n` items: bit `i` set means item `i` is included. Counting from `0` to `2ⁿ − 1` enumerates every subset.

```cpp
vector<vector<int>> subsetsByMask(const vector<int>& nums) {
    int n = nums.size();
    vector<vector<int>> out;
    for (int mask = 0; mask < (1 << n); ++mask) {            // each mask is one subset
        vector<int> cur;
        for (int i = 0; i < n; ++i)
            if ((mask >> i) & 1) cur.push_back(nums[i]);     // bit i set: item i is in
        out.push_back(move(cur));
    }
    return out;
}
```

### 20.5 ⚠️ Pitfalls

- **Precedence.** `x & 1 == 0` parses as `x & (1 == 0)`. Parenthesize every bitwise expression: `(x & 1) == 0`.
- **`1 << 40` overflows `int`.** Write `1LL << 40`.
- **Shifting by a negative amount, or by ≥ the type's width,** is undefined behavior.
- **Right-shifting a negative number** copies the sign bit. Do bit tricks on unsigned types.

### 🧪 Practice

- [ ] 🟢 Single Number
- [ ] 🟢 Number of 1 Bits
- [ ] 🟢 Counting Bits
- [ ] 🟢 Reverse Bits
- [ ] 🟢 Missing Number
- [ ] 🟢 Power of Two
- [ ] 🟡 Sum of Two Integers

---

<a id="ch21"></a>
## 21 · Math Essentials

> `Interviews ★★☆☆☆` · `At work ★★☆☆☆`
>
> A short list. This much is enough for general software interviews.

```cpp
long long g = gcd(12LL, 18LL);       // 6     <numeric>, C++17
long long l = lcm(4LL, 6LL);         // 12

const long long MOD = 1'000'000'007; // the prime that "return the answer modulo 10⁹ + 7" refers to

long long modPow(long long base, long long exp, long long mod) {     // base^exp % mod in O(log exp)
    long long result = 1 % mod;
    base %= mod;
    while (exp > 0) {
        if (exp & 1) result = result * base % mod;    // this bit of the exponent is set: multiply it in
        base = base * base % mod;                     // square for the next bit
        exp >>= 1;
    }
    return result;
}

vector<bool> sieve(int n) {                           // isPrime[i] for every i in 0..n, in O(n log log n)
    vector<bool> isPrime(n + 1, true);
    isPrime[0] = false;
    if (n >= 1) isPrime[1] = false;
    for (long long i = 2; i * i <= n; ++i)
        if (isPrime[i])
            for (long long j = i * i; j <= n; j += i) isPrime[j] = false;
    return isPrime;
}
```

| Need | Idiom |
|---|---|
| Ceiling of `a / b` (positive integers) | `(a + b - 1) / b` |
| Safe midpoint | `lo + (hi - lo) / 2` |
| Modular add / multiply | `(a + b) % m` · `(a * b) % m` with `long long` operands |
| Modular subtract | `((a - b) % m + m) % m`, since `%` can return a negative result in C++ |
| Is `n` prime? | Trial-divide by every `i` with `i * i <= n` |
| Sum 1 + 2 + … + n | `n * (n + 1) / 2` in `long long` |
| Integer square root | Binary search, or `sqrtl` followed by a correction check |

### 🧪 Practice

- [ ] 🟢 Sqrt(x)
- [ ] 🟡 Pow(x, n)
- [ ] 🟡 Count Primes

---

# Part IV · Getting Hired

<a id="ch22"></a>
## 22 · STL Cheat Sheet

> One page to review the night before.

### 22.1 Which container?

| I need… | Reach for | Because |
|---|---|---|
| A sequence of things | `vector` | Contiguous and cache-friendly. The default |
| A small table of fixed size | `array<T, N>` | No heap allocation |
| Push and pop at both ends | `deque` | O(1) at front and back |
| LIFO / FIFO | `stack` / `queue` (or a `vector` / `deque`) | Clear intent |
| Lookup by key | `unordered_map` | O(1) average |
| "Have I seen this?" | `unordered_set` | O(1) average |
| Keys in sorted order, nearest key, min and max | `map` / `set` | O(log n), ordered |
| Sorted with duplicates | `multiset` | Ordered bag |
| Repeatedly take the smallest or largest | `priority_queue` | O(log n) push and pop |
| Counts over a tiny key range (`a`–`z`, 0–n) | `array<int, 26>` / `vector<int>` | Beats any map |
| Stable iterators with O(1) splice | `list` | Rare; LRU caches |
| Text / read-only text parameter | `string` / `string_view` | |
| Two or three values together | `pair` / `tuple` / a small `struct` | Prefer a `struct` with real names at work |
| "A value or nothing" | `optional<T>` | Clearer than magic values like −1 |

### 22.2 ⏱️ Container complexity

| Container | Index | Search | Insert | Erase | Ordered |
|---|:--:|:--:|:--:|:--:|:--:|
| `vector` | O(1) | O(n) | end O(1)* · middle O(n) | end O(1) · middle O(n) | insertion |
| `deque` | O(1) | O(n) | ends O(1) · middle O(n) | ends O(1) · middle O(n) | insertion |
| `list` | O(n) | O(n) | O(1) at an iterator | O(1) at an iterator | insertion |
| `unordered_map` / `unordered_set` | — | O(1) avg | O(1) avg | O(1) avg | none |
| `map` / `set` / `multiset` | — | O(log n) | O(log n) | O(log n) | **sorted** |
| `priority_queue` | top only, O(1) | — | O(log n) | top only, O(log n) | heap |
| `stack` / `queue` | ends only, O(1) | — | O(1) | O(1) | — |

### 22.3 The algorithms you will call most

In this table `b` = `v.begin()` and `e` = `v.end()`. Headers: `<algorithm>` and `<numeric>`.

| Task | Call | Cost |
|---|---|:--:|
| Sort | `sort(b, e)` · `sort(b, e, cmp)` · `stable_sort(b, e)` | O(n log n) |
| Reverse | `reverse(b, e)` | O(n) |
| Smallest / largest | `*min_element(b, e)` · `*max_element(b, e)` | O(n) |
| Sum | `accumulate(b, e, 0LL)` | O(n) |
| Count | `count(b, e, x)` · `count_if(b, e, pred)` | O(n) |
| Linear search | `find(b, e, x)` → iterator, `e` if absent | O(n) |
| Binary search (sorted) | `lower_bound(b, e, x)` · `upper_bound(b, e, x)` · `binary_search(b, e, x)` | O(log n) |
| Remove adjacent duplicates | `v.erase(unique(b, e), e)` | O(n) |
| Remove by condition | `erase_if(v, pred)` (C++20) | O(n) |
| Any / all / none | `any_of(b, e, pred)` · `all_of` · `none_of` | O(n) |
| Fill / number sequence | `fill(b, e, x)` · `iota(b, e, 0)` | O(n) |
| k-th element | `nth_element(b, b + k, e)` | O(n) avg |
| Next permutation | `next_permutation(b, e)` | O(n) |
| Running totals | `partial_sum(b, e, out.begin())` | O(n) |
| Rotate left by k | `rotate(b, b + k, e)` | O(n) |
| Small utilities | `swap(a, b)` · `min({a, b, c})` · `max(a, b)` · `clamp(x, lo, hi)` · `abs(x)` | O(1) |

C++20 ranges accept the container directly: `ranges::sort(v)`, `ranges::reverse(v)`, `ranges::find(v, x)`, `ranges::max(v)`, `ranges::count(v, x)`.

### 22.4 Idioms worth memorizing

```cpp
vector<int> v = {4, 1, 3, 1};

int  biggest   = *max_element(v.begin(), v.end());
long long sum  = accumulate(v.begin(), v.end(), 0LL);           // 0LL, or the sum is computed in int
int  onesCount = count(v.begin(), v.end(), 1);
bool anyNeg    = any_of(v.begin(), v.end(), [](int x) { return x < 0; });
auto [lowIt, highIt] = minmax_element(v.begin(), v.end());      // iterators to the min and the max

sort(v.rbegin(), v.rend());                                     // descending, via reverse iterators
v.erase(unique(v.begin(), v.end()), v.end());                   // dedupe (after sorting)

string text  = to_string(42);                                   // number → string
int    value = stoi("42");                                      // string → number

vector<vector<int>> grid(3, vector<int>(4, 0));                 // 3 rows × 4 columns of zeros
priority_queue<int, vector<int>, greater<>> minHeap;            // min-heap
unordered_map<string, vector<int>> groups;                      // the "group by key" map
```

---

<a id="ch23"></a>
## 23 · Pattern Recognition Map

> Interview problems are rarely new. They are familiar patterns in costume. This chapter is the lookup table.

### 23.1 If the problem says… think…

| Clue in the problem | Reach for | Chapter |
|---|---|:--:|
| Sorted array; "find," "search," "first / last position" | Binary search | [14](#ch14) |
| "Minimize the maximum," "smallest value such that…" | Binary search on the answer | [14](#ch14) |
| Pair or triplet with a target sum | Hash map, or sort + two pointers | [6](#ch6), [15](#ch15) |
| "Contiguous subarray / substring" + longest, shortest, at most k | Sliding window | [15](#ch15) |
| Subarray sums with negatives; many range-sum queries | Prefix sums (+ hash map) | [16](#ch16) |
| "Have I seen this?", counting, duplicates, grouping | Hash map / set | [6](#ch6) |
| "Top k," "k-th largest," "k closest," running median | Heap | [10](#ch10) |
| "Next greater / smaller element," spans, histograms | Monotonic stack | [8](#ch8) |
| Brackets, nesting, undo, evaluating expressions | Stack | [8](#ch8) |
| Maximum or minimum of every window | Monotonic deque | [8](#ch8) |
| Linked list: cycle, middle, k-th from the end | Fast and slow pointers | [7](#ch7) |
| Linked list: reorder, reverse, merge | Pointer rewiring with a dummy head | [7](#ch7) |
| Any binary tree question | Recursive DFS (BFS if it says "level") | [9](#ch9) |
| "Minimum steps / moves," shortest path without weights, grids | BFS | [12](#ch12) |
| Shortest path with weights | Dijkstra | [12](#ch12) |
| Prerequisites, ordering, dependencies | Topological sort | [12](#ch12) |
| "Connected," "groups," "islands," merging accounts | DFS / BFS or Union-Find | [12](#ch12) |
| "All combinations / permutations / subsets," puzzles | Backtracking | [17](#ch17) |
| "Number of ways," "minimum cost," "can you reach," with choices | Dynamic programming | [18](#ch18) |
| Intervals, meetings, overlaps | Sort, then a greedy sweep | [19](#ch19) |
| Prefix lookups, autocomplete, a dictionary of words | Trie | [11](#ch11) |
| "Appears once," powers of two, toggling states | Bit manipulation (XOR) | [20](#ch20) |
| "In place," "O(1) extra space" on an array | Two pointers, swaps, reversal tricks | [15](#ch15) |

### 23.2 If your brute force is… ask…

| The slow part | Question to ask yourself |
|---|---|
| Checking every pair, O(n²) | Can a hash map remember what I've seen? Would sorting enable two pointers? |
| Re-summing or re-scanning each range | Prefix sums? A sliding window? A monotonic deque? |
| Repeated linear searches | Sort once and binary search? A hash set? |
| Repeatedly finding the minimum or maximum | A heap? An ordered set? |
| Exponential recursion revisiting the same states | Memoize it: that's DP |
| Trying every candidate answer | Is feasibility monotonic? Binary search on the answer |
| Re-traversing a graph for each query | Precompute with BFS / DFS, or use Union-Find |

> ✅ And always check [the constraints table in 3.3](#ch3). The input size tells you the complexity the author expects before you have had a single idea.

---

<a id="ch24"></a>
## 24 · Interview Playbook

> Interviews measure how you solve problems *with another person watching*. A correct solution delivered in silence scores worse than a nearly correct one explained well.

### 24.1 The 45-minute timeline

| Minutes | Phase | What you do | What it sounds like |
|:--:|---|---|---|
| 0–5 | **Understand** | Restate the problem. Ask clarifying questions. Write one or two examples | "So I'm given… and I return… Can the array be empty? Can values repeat?" |
| 5–10 | **Brute force** | State the obvious solution and its complexity. Don't code it | "The direct approach checks every pair: O(n²) time, O(1) space." |
| 10–15 | **Optimize** | Find the bottleneck, name a pattern, get agreement before coding | "The repeated scan is the waste. A hash map makes that lookup O(1). Shall I code that?" |
| 15–35 | **Code** | Write top-down in clean, named pieces. Keep talking | "I'll keep a map from value to index… this loop maintains the invariant that…" |
| 35–40 | **Test** | Trace a small example line by line, then the edge cases | "Let me walk through [2, 7, 11] with target 9…" |
| 40–45 | **Analyze** | State time and space. Mention trade-offs and extensions | "O(n) time and O(n) space. If the input were sorted, two pointers would give O(1) space." |

### 24.2 Clarifying questions worth asking

- **Size:** How large can the input get? (That fixes the target complexity.)
- **Values:** Negative numbers? Zero? Duplicates? Only lowercase ASCII?
- **Shape:** Sorted? Can it be empty? Is the graph connected? Is the tree balanced?
- **Output:** Any valid answer, or all of them? What should I return when there is none?
- **Rules:** May I modify the input? Is extra memory acceptable?

### 24.3 Edge cases to test before saying "done"

| Input type | Try |
|---|---|
| Array / string | Empty · one element · all equal · already sorted · reversed · duplicates · negatives · values near `INT_MAX` |
| Linked list | Null head · one node · two nodes · the operation at the head and at the tail |
| Tree | Null root · single node · completely skewed · duplicate values |
| Graph | No edges · disconnected · a cycle · a self-loop · a single vertex |
| Numbers | 0 · negative · `INT_MIN` and `INT_MAX` · `k` larger than `n` |

### 24.4 When you are stuck

1. **Solve a small example by hand** and watch what your brain does. That procedure is often the algorithm.
2. **Simplify the problem.** Solve it for a sorted array, or for `k = 1`, or in one dimension, then generalize.
3. **Walk the pattern table** in [Chapter 23](#ch23) out loud: "Would sorting help? A hash map? Two pointers? Is this a graph?"
4. **Think about what you'd want to know instantly,** then ask which data structure would give you that.
5. **Say what you're thinking.** Interviewers give hints to candidates they can follow, not to silent ones.

### 24.5 What is being scored

| Signal | Strong | Weak |
|---|---|---|
| **Problem solving** | Starts simple, finds the bottleneck, improves methodically | Jumps to code, or waits silently for inspiration |
| **Coding** | Clean names, small helpers, correct use of the language | Messy, repetitive, syntax struggles |
| **Verification** | Traces the code and finds their own bugs | Declares "done" and waits for the interviewer to find them |
| **Communication** | Explains reasoning and trade-offs; takes hints well | Silent, defensive, or ignores hints |
| **Fundamentals** | States complexity unprompted; knows what the containers cost | Guesses at complexity |

> ✅ **Habits that pay off in the room**
> - Write the function signature and a one-line plan as comments before any logic.
> - Name things for what they hold (`indexOf`, `seen`, `left`), not `m`, `s`, `x`.
> - Take big parameters by `const&`. It signals you know what a copy costs.
> - If you spot a bug mid-way, say so and fix it. Finding your own bug is a positive signal.
> - Unsure of an API name? Say "I believe this is `lower_bound`; I'd confirm in the docs" and keep going.

---

<a id="ch25"></a>
## 25 · DSA at Work

> Interviews ask you to implement structures. Jobs ask you to *choose* them, and to notice when someone chose badly.

### 25.1 Where this material shows up in real systems

| Structure or algorithm | You are using it when you touch… |
|---|---|
| Dynamic array | Nearly everything: buffers, batches, columnar data |
| Hash table | Caches, database hash joins, deduplication, symbol tables, sharding by key |
| Balanced tree / B-tree | Database and filesystem indexes, ordered maps, range scans, leaderboards |
| Heap | Schedulers, timers, top-K analytics, merging sorted files, route planning |
| Queue / deque | Job queues, message brokers, request buffering, rate limiters |
| Stack | Parsers, interpreters, undo, iterative traversals |
| Graph traversal, topological sort | Build systems, package managers, dependency resolution, garbage collection |
| Trie | Autocomplete, IP routing (longest-prefix match) |
| Hash map + linked list (LRU) | Almost every cache: page caches, CDNs, database buffer pools |
| Binary search | `git bisect`, lookups in sorted indexes, version resolution |
| Sorting | Reports, merge joins, deduplication, preparing data for binary search |
| Union-Find | Clustering, image segmentation, network connectivity |
| Bit masks | Permission and feature flags, Bloom filters, compact state |
| Dynamic programming | Diff tools, spell-checkers, sequence alignment, query planners |

### 25.2 Engineering rules of thumb

1. **Default to `vector` and `unordered_map`.** Switch only when you can state the reason.
2. **Measure before optimizing.** Profile, find the hot 5%, fix that. Intuition about performance is wrong often enough to be dangerous.
3. **Hunt accidental O(n²).** The most common real-world performance bug is a linear search, `erase`, or string concatenation hiding inside a loop. It passes every test with 100 rows and falls over with 100,000.
4. **Respect constant factors.** Contiguous memory, fewer allocations (`reserve`), fewer copies (`const&`, `std::move`, `string_view`, `std::span`).
5. **Know your data.** For 20 elements, a linear scan of a `vector` beats a hash map. Sizes and access patterns decide the right structure more than a Big-O table does.
6. **Prefer standard algorithms to hand-written loops.** `sort`, `lower_bound`, and `any_of` are tested, tuned, and say what they mean.
7. **Express ownership in types.** Values and containers first, `unique_ptr` next, raw pointers only to observe.
8. **Correct, then clear, then fast.** In that order. Clever code that nobody can review is a liability.
9. **Test the edges.** Empty, one element, duplicates, maximum size. Run CI with warnings and sanitizers enabled.

### 25.3 Tools professionals lean on

| Tool | What it is for |
|---|---|
| AddressSanitizer, UBSan | Memory errors and undefined behavior, caught as they happen |
| Valgrind | Leaks and invalid accesses without recompiling |
| `gdb` / `lldb` | Stepping through code and inspecting state |
| `perf`, Instruments, VTune | Finding where the time goes |
| Compiler Explorer (godbolt.org) | Seeing the assembly your code becomes |
| Google Benchmark, Quick Bench | Micro-benchmarks done properly |
| `clang-tidy`, `clang-format` | Static checks and consistent style |
| GoogleTest, Catch2 | Unit tests |
| cppreference.com | The reference for every container and algorithm |

---

<a id="ch26"></a>
## 26 · Study Plan

> 137 practice problems are listed across this guide. The plan below fits them into ten weeks at roughly 10–15 hours a week.

### 26.1 Ten weeks

| Week | Read | Rebuild from memory | Solve |
|:--:|---|---|:--:|
| 1 | Ch 1–3 | The practice skeleton; `DynArray`; run something under the sanitizers | 4 from Ch 4 |
| 2 | Ch 4–6 | Kadane, `twoSum`, `groupAnagrams`, frequency array | rest of Ch 4, Ch 5, Ch 6 (17) |
| 3 | Ch 7–8 | Reverse a list, fast/slow, `LRUCache`, monotonic stack | Ch 7, Ch 8 (16) |
| 4 | Ch 13–14 | Merge sort, quicksort, `lowerBound`, search on the answer | Ch 13, Ch 14 (14) |
| 5 | Ch 15–16 | Both window templates, `threeSum`, `subarraySum` | Ch 15, Ch 16 (14) |
| 6 | Ch 9–10 | All four traversals, `isValidBST`, `MinHeap`, top-K | Ch 9, Ch 10 (19) |
| 7 | Ch 11–12 | BFS, DFS, `topoSort`, `dijkstra`, `DSU`, `Trie` | Ch 11, Ch 12 (15) |
| 8 | Ch 17, 19 | `subsets`, `permutations`, `mergeIntervals` | Ch 17, Ch 19 (16) |
| 9 | Ch 18 | One problem from each of the six DP families | Ch 18 (12) |
| 10 | Ch 20–25 | Everything on your redo list | Ch 20, Ch 21 (10) + 3 mock interviews |

> **Only four weeks?** Do chapters 1–8 and 13–15 in weeks 1–2, chapters 9 and 12 in week 3, chapter 18 plus mock interviews in week 4. Solve the 🟢 and 🟡 problems and skip the 🔴 ones.

### 26.2 How to work a single problem

```
   1. UNDERSTAND   (5 min)    restate it, write examples, read the constraints → target complexity
   2. ATTEMPT      (20 min)   brute force first, then optimize. Talk out loud, even alone
   3. STUCK?                  read ONLY the name of the technique, then try 10 more minutes
   4. FINISH                  code it, trace an example by hand, state time and space
   5. REFLECT      (2 min)    write one line: "pattern = …, the key insight was …"
   6. REDO                    anything not solved unaided goes on the redo list: 3 days later, then 1 week
```

### 26.3 A log that makes review effortless

| Date | Problem | Pattern | Solved alone? | Key insight (one line) | Redo on |
|---|---|---|:--:|---|---|
| Jan 5 | Two Sum | Hash map: complement lookup | ✅ | Store value → index; check before inserting | — |
| Jan 6 | 3Sum | Sort + two pointers | ❌ | Fix one, squeeze the other two; skip duplicates | Jan 9 |

> ✅ **Mock interviews matter.** Solving quietly at your desk and solving aloud under a clock are different skills. Do at least three timed sessions with a friend or a recording before the real thing.

---

<a id="ch27"></a>
## 27 · What to Skip & Final Checklist

### 27.1 Deliberately left out

| Topic | Why it can wait | What to know anyway |
|---|---|---|
| Segment trees, Fenwick trees | Competitive-programming staples; rare in general interviews | They answer range queries *with updates* in O(log n) |
| KMP, Z-algorithm, suffix arrays | `s.find()` covers real needs | Linear-time substring search exists |
| Implementing AVL / red-black trees | You use `set` and `map` | They rebalance by rotations to stay O(log n) |
| Bellman–Ford, Floyd–Warshall, A* | Seldom asked to implement | When each applies (see [12.6](#ch12)) |
| Network flow, bipartite matching | Specialist topics | They model assignment and capacity problems |
| Bitmask DP, digit DP, DP optimizations | Beyond typical interview scope | Core DP ([Chapter 18](#ch18)) comes first |
| Strongly connected components, bridges | Rare | DFS-based linear-time algorithms exist |
| Skip lists, splay trees, treaps | Alternatives you won't need to write | Skip lists back some databases' in-memory indexes |
| Computational geometry | Domain-specific | Graphics, GIS, and robotics roles ask for it |
| Heavy number theory (modular inverse, CRT, FFT) | Domain-specific | Cryptography and signal-processing roles ask for it |
| Bloom filters, consistent hashing | System-design topics, not coding rounds | Worth a short read before design interviews |

If a specific company or role is known for one of these, add it after the core is solid.

### 27.2 You are ready when you can…

- [ ] Draw the memory layout of a `vector` and explain stack vs. heap
- [ ] State the time and space complexity of any code you write, without prompting
- [ ] Pick a container and justify the choice in one sentence
- [ ] Explain why `vector` usually beats `list`, when a hash map degrades, and what a comparator must guarantee
- [ ] Write each of these from a blank file in under ten minutes:
  - [ ] Binary search (lower bound)
  - [ ] Reverse a linked list
  - [ ] Iterative inorder traversal and level-order BFS
  - [ ] Merge sort and quicksort
  - [ ] BFS and DFS on a graph or grid
  - [ ] Topological sort
  - [ ] Dijkstra
  - [ ] Union-Find
  - [ ] Both sliding-window templates
  - [ ] Backtracking: subsets and permutations
  - [ ] A 1-D and a 2-D DP (Coin Change, LCS)
- [ ] Solve an unseen 🟡 problem in about 25 minutes while explaining your thinking
- [ ] Complete three mock interviews out loud

### 27.3 Where to go next

- **System design basics:** caching, load balancing, databases, queues. Mid-level interviews add this round.
- **Concurrency:** threads, mutexes, atomics, data races. The next layer of "how the machine works."
- **Build something real in C++** with tests, sanitizers, and a profiler. Nothing cements this material like using it.
- **Deeper references:** *Effective Modern C++* (Meyers) for the language; *The Algorithm Design Manual* (Skiena) or *Introduction to Algorithms* (CLRS) for theory.

---

<div align="center">

**Read it. Type it. Rebuild it. Solve with it.**

Consistency beats intensity: one focused hour every day for ten weeks will get you there.

</div>
