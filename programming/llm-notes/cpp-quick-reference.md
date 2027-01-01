# C++ Quick Reference

> [!info]
> Generated with ChatGPT Astra 6.3 (Medium)
> 
> **C++20 · examples, rules and common errors**

<br/>

## First program

Save this program as `hello.cpp`.

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, world!\n";
    return 0;
}
```

### Build and run

| Platform | Compiler | How to get it |
|---|---|---|
| Linux | GCC (`g++`) or Clang (`clang++`) | Your package manager, for example `sudo apt install g++` |
| macOS | Apple Clang | `xcode-select --install` |
| Windows | MSVC (`cl`) | Visual Studio with the "Desktop development with C++" workload |
| Windows (Linux tools) | GCC or Clang | WSL (Windows Subsystem for Linux) |

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -g hello.cpp -o hello
./hello
```

On macOS substitute `clang++` for `g++`. In a Visual Studio Developer PowerShell use the following.

```powershell
cl /std:c++20 /EHsc /W4 /Zi hello.cpp
.\hello.exe
```

| Piece | Meaning |
|---|---|
| `#include <iostream>` | Pastes in the declarations for input and output streams. |
| `int main()` | The function where every C++ program starts. It returns an `int` to the operating system. |
| `{ ... }` | A **block**. Braces group statements. |
| `std::cout` | The standard output stream. `std::` means it lives in the standard library's namespace. |
| `<<` | Sends the value on its right to the stream on its left. |
| `"Hello, world!\n"` | A string literal. `\n` is a newline character. |
| `;` | Ends a statement. |
| `return 0;` | Exit code 0 means success. In `main` only, you may leave this line out. |

**Reading examples.** **Run** marks a complete program. Other blocks can be fragments or alternatives. Put executable statements inside a function and supply the indicated headers. `// error` marks a deliberate compile failure. `// UB` means undefined behavior. Never rely on its output.

### Input and output

```cpp
#include <iostream>
#include <string>

int main() {
    std::string name;   // text
    int age{};          // whole number, starts at 0

    std::cout << "Name and age: ";
    std::cin >> name >> age;   // reads whitespace-separated values
    if (!std::cin || age < 0 || age > 150) return 1;
    /* A block comment
       can span lines. */
    std::cout << "Hi " << name << ", next year you turn " << age + 1 << '\n';
}
```

`>>` reads a whitespace-delimited value. `<<` writes a value. A failed extraction makes the stream test false. Validate before doing arithmetic.

| Kind | When it appears | Example |
|---|---|---|
| Compile error | Compiling | Missing `;`, misspelled name, type mismatch |
| Link error | Linking | `undefined reference to 'foo()'`: declared but never defined |
| Runtime error | Running | Crash, uncaught exception |
| Logic error | Running | The program runs but gives the wrong answer |
| Undefined behavior | Maybe never, maybe in production | Reading past the end of an array |

**Try** changing the input to `Ada x`. The guard exits with status 1 before printing the greeting.

### Common headers

| Include | Provides |
|---|---|
| `<iostream>`, `<fstream>`, `<sstream>` | Terminal, file and string streams |
| `<string>`, `<string_view>` | Owning and borrowed text |
| `<vector>`, `<array>`, `<span>` | Sequences and views |
| `<algorithm>`, `<numeric>`, `<ranges>` | Search, sorting, accumulation and views |
| `<memory>`, `<utility>` | Smart pointers, move and forward |
| `<limits>`, `<cmath>`, `<bit>` | Numeric limits, math and bit operations |
| `<stdexcept>`, `<cassert>` | Standard exceptions and assertions |

## Variables and expressions

A variable names an object. Its type determines allowed operations and representation. Initialization gives it a starting value.

| Category | Types | Typical size |
|---|---|---|
| Boolean | `bool` | 1 byte |
| Character | `char`, `char8_t`, `char16_t`, `char32_t`, `wchar_t` | 1 to 4 bytes |
| Integer | `short`, `int`, `long`, `long long` and their `unsigned` forms | 2 to 8 bytes |
| Floating point | `float`, `double`, `long double` | 4, 8, and 8 to 16 bytes |
| Nothing | `void` | has no values |

```cpp
int a = 5;    // copy initialization
int b(5);     // direct initialization
int c{5};     // brace (list) initialization
int d{};      // value initialization: zero
int e;        // uninitialized for an ordinary local int
```

**Default choice** • Initialize on declaration. Braces catch narrowing conversions. Reading an uninitialized automatic `int` is undefined in C++20.

```cpp
std::vector<int> a(3, 7);   // three elements: 7 7 7
std::vector<int> b{3, 7};   // two elements:   3 7
```

```cpp
std::string s();    // declares a function named s that returns std::string
std::string t{};    // an empty string
std::string u;      // also an empty string
```

### Arithmetic and comparisons

```cpp
int a = 17, b = 5;

a + b;   // 22
a - b;   // 12
a * b;   // 85
a / b;   // 3   (integer division)
a % b;   // 2   (remainder; integers only)

a += 3;  // same as a = a + 3. Also -=, *=, /=, %=
```

```cpp
int i = 5;
int x = ++i;   // pre-increment:  i becomes 6, then x gets 6
int y = i++;   // post-increment: y gets 6, then i becomes 7
```

```cpp
a == b;  a != b;  a < b;  a <= b;  a > b;  a >= b;   // each yields a bool

!ready             // NOT
ready && valid     // AND
ready || valid     // OR
```

Built-in `&&` stops at the first false operand. Built-in `||` stops at the first true operand. Put the safety check first.

```cpp
if (count > 0 && total / count > 2) { /* safe for positive count */ }
bool inside = 1 < x && x < 10;  // 1 < x < 10 compares a bool with 10
int largest = a > b ? a : b;    // choose one branch
```

```cpp
7 / 2      //  3   integer division truncates toward zero
-7 / 2     // -3
7 % 2      //  1   remainder
-7 % 2     // -1   the remainder takes the sign of the left operand
7.0 / 2    //  3.5 one floating-point operand makes it floating-point division
```

Integer division truncates toward zero. Avoid division or remainder by zero and `INT_MIN / -1` or `INT_MIN % -1`. Test oddness with `n % 2 != 0`.

### Precedence and evaluation

| Level | Operators |
|---|---|
| Postfix | `a++` `a--` `a()` `a[]` `.` `->` |
| Prefix and unary | `++a` `--a` `!` `~` `-a` `*a` `&a` `sizeof` |
| Multiplicative | `*` `/` `%` |
| Additive | `+` `-` |
| Shift | `<<` `>>` |
| Relational | `<` `<=` `>` `>=` |
| Equality | `==` `!=` |
| Bitwise | `&` then `^` then `\|` |
| Logical | `&&` then `\|\|` |
| Conditional and assignment | `?:` `=` `+=` and the rest |

Precedence groups expressions. It rarely tells you which operand runs first. Put dependent side effects in separate statements.

```cpp
int f();
int g();
int total = f() + g();       // f or g may be called first
print(next_id(), next_id()); // the two calls may happen in either order
```

## Decisions and loops

Conditions convert to `bool`. Zero is false and nonzero is true. Use `==` to compare and `=` to assign.

```cpp
if (score >= 90) {
    grade = 'A';
} else if (score >= 80) {
    grade = 'B';
} else {
    grade = 'C';
}
```

The first true branch wins. A variable declared in the `if` initializer is visible through the `else` branch.

```cpp
if (auto it = users.find(id); it != users.end()) {
    use(it->second);
}   // it is no longer visible here
```

```cpp
switch (command) {
    case 'q':
        quit();
        break;
    case 'h':
    case '?':                 // two labels sharing one body
        show_help();
        break;
    case 's':
        save();
        [[fallthrough]];      // deliberate: after saving, also print status
    case 'p':
        print_status();
        break;
    default:
        std::cout << "Unknown command\n";
}
```

A `switch` continues into the next case unless control leaves it. Use `break`, `return` or explicit `[[fallthrough]]`.

### Loops

`for` combines initialization, condition and update. `while` checks before each pass. `do ... while` executes its body at least once.

```cpp
while (condition) {          // tests first; may run zero times
    work();
}

do {                         // tests last; runs at least once
    line = read_line();
} while (!line.empty());

for (int i = 0; i < 10; ++i) {   // init; condition; step
    std::cout << i << ' ';
}
```

`break` exits the nearest loop or switch. `continue` skips the rest of the current iteration. `return` leaves the function.

### Range-based loops

```cpp
std::vector<std::string> names{"Ada", "Bjarne", "Grace"};

for (const auto& name : names) {   // read each element without copying
    std::cout << name << '\n';
}

for (auto& name : names) {         // modify elements in place
    name += "!";
}

for (auto name : names) {          // each iteration COPIES the element
    name += "?";                   // changes the copy only
}
```

Use `auto x` for a copy, `auto& x` to modify an element and `const auto& x` for read-only access without copying.

**Check** • Trace a loop for zero, one and many elements. Identify the step that makes it terminate.

## Functions

A function groups a calculation or action. Parameters are its inputs. The return type describes its result. `void` means no result.

**Run • functions.cpp**

```cpp
#include <iostream>
#include <string>
int add(int a, int b) {     // return type, name, parameters
    return a + b;
}

void greet(const std::string& name) {   // void: returns nothing
    std::cout << "Hello, " << name << '\n';
}

int main() {
    std::cout << add(2, 3) << "\n";
    greet("Ada");
}
```

A declaration gives the compiler the signature. A definition adds the body. A call must see a suitable declaration.

```cpp
int add(int a, int b);            // declaration (also called a prototype)

int main() { return add(2, 3); }  // fine: the compiler knows the signature

int add(int a, int b) {           // definition
    return a + b;
}
```

### Parameter passing

```cpp
void by_value(int x)             { x = 99; }   // changes a local copy
void by_reference(int& x)        { x = 99; }   // changes the caller's variable
void by_const_ref(const int& x)  { /* can read x, cannot change it */ }
void by_pointer(int* x)          { if (x) *x = 99; }  // may be null; changes the caller's variable

int n = 1;
by_value(n);       // n is still 1
by_reference(n);   // n is now 99
by_pointer(&n);    // pass the address
```

| Intent | Parameter type | Example |
|---|---|---|
| Read a cheap-to-copy value (numbers, pointers, `std::string_view`, `std::span`) | By value | `int n`, `std::string_view s` |
| Read a larger object | `const T&` | `const std::vector<int>& v` |
| Modify the caller's object | `T&` | `std::string& out` |
| Optional object (may be absent) | `T*` or `const T*` | `const Config* cfg` |
| Take ownership of the value and keep it | By value, then `std::move` | `std::string name` |
| Read text | `std::string_view` | `std::string_view name` |
| Read a contiguous sequence | `std::span<const T>` | `std::span<const int> data` |

### Return values

Return an owning value for new data. Returning a reference requires a live object beyond the call. Returning a reference to an ordinary local leaves it dangling.

```cpp
std::vector<int> make_squares(int n) {  // 0 <= n <= 46341 for 32-bit int
    std::vector<int> result;
    for (int i = 0; i < n; ++i) result.push_back(i * i);
    return result;      // no copy is made
}
```

```cpp
struct MinMax { int min; int max; };

MinMax find_min_max(const std::vector<int>& v) {  // requires nonempty input
    return {*std::min_element(v.begin(), v.end()), *std::max_element(v.begin(), v.end())};
}

auto [lo, hi] = find_min_max(data);
```

### Default Arguments

```cpp
void log(std::string_view msg, int level = 1, bool timestamp = true);

log("started");            // level = 1, timestamp = true
log("failed", 3);          // timestamp = true
```

### Overloading

```cpp
void print(int x);
void print(double x);
void print(const std::string& s);

print(42);        // print(int)
print(3.14);      // print(double)
print("hi");      // print(const std::string&), via an implicit conversion
```

Different parameter lists can share a name. Return type alone cannot distinguish overloads. A default argument can make a previously valid call ambiguous.

```cpp
[[nodiscard]] bool save(const Data& d);   // warning if the caller ignores the result
void f([[maybe_unused]] int debug_level); // no unused-parameter warning
[[noreturn]] void fatal(std::string_view msg);
[[deprecated("use save_v2")]] void save_v1();
```

### Calls and recursion

A running call needs its own state, often a stack frame. Recursion calls the same function on a smaller problem. Supply a base case and bound the depth.

```cpp
int sum_to(int n) {                 // precondition: 0 <= n <= 100
    if (n == 0) return 0;
    return n + sum_to(n - 1);
}
// sum_to(3) = 3 + 2 + 1 + 0
```

For unbounded input prefer a loop or explicit work stack. Tail-call optimization is optional.

## Arrays and vectors

| Type | Owns elements | Length | Use |
|---|---|---|---|
| `T[N]` | Yes | Fixed | C interfaces, low-level layouts |
| `std::array<T,N>` | Yes | Fixed | Small fixed collections |
| `std::vector<T>` | Yes | Dynamic | Default growable sequence |
| `std::span<T>` | No | Fixed or dynamic | Borrow contiguous elements |

### Fixed size

```cpp
#include <array>

std::array<int, 5> scores{90, 85, 70, 95, 60};

scores.size();          // 5: it knows its own size
scores[1];              // unchecked access
scores.at(9);           // checked: throws std::out_of_range
auto copy = scores;     // copies all elements
if (copy == scores) {}  // element-wise comparison
```

Indices start at zero. `at(i)` checks bounds and throws. `operator[]` requires a valid index. A built-in array usually converts to a pointer when passed to a function, losing its length.

### Dynamic size

```cpp
#include <vector>

std::vector<int> v{1, 2, 3};

v.push_back(4);         // append:            1 2 3 4
v.pop_back();           // remove the last:   1 2 3
v.size();               // 3
v.empty();              // false
v.front(); v.back();    // first and last elements
v[0] = 10;              // unchecked access
v.at(0) = 10;           // checked access
for (int x : v) { std::cout << x << ' '; }  // 10 2 3
v.clear();              // size becomes zero
```

```cpp
std::vector<int> v;
v.reserve(1000);     // capacity becomes at least 1000; size is still 0
v.resize(10);        // size becomes 10; new elements are zero-initialized
```

**Size** counts live elements. **Capacity** counts available slots. `reserve` alone never makes index zero valid in an empty vector. `front`, `back` and `pop_back` require a nonempty vector.

```cpp
std::vector<std::pair<std::string, int>> people;

people.push_back({"Ada", 36});       // builds a pair, then moves it into the vector
people.emplace_back("Grace", 45);    // forwards the arguments and builds the pair in place
```

### Invalidation and erasure

Reallocation relocates elements and invalidates all outstanding references, pointers and iterators into the old sequence. Without reallocation, insertion or erasure invalidates positions at and after the change.

```cpp
std::vector<int> v{1, 2, 3};
int& first = v[0];
auto it = v.begin();

v.push_back(4);          // may reallocate

first = 99;              // UB if reallocation happened
*it = 99;                // UB if reallocation happened
```

```cpp
v.erase(v.begin() + 2);                // remove one element: O(n), later elements shift left

std::erase(v, 42);                     // remove every 42            (C++20)
std::erase_if(v, [](int x) { return x < 0; });   // remove by predicate (C++20)
```

```cpp
for (auto it = v.begin(); it != v.end(); ) {
    if (*it % 2 == 0) it = v.erase(it);   // continue from the element after the erased one
    else ++it;
}
```

`std::vector<bool>` can pack bits and return proxy objects. Use a byte vector if you need addressable elements.

### Borrowing with span

```cpp
#include <span>

int sum(std::span<const int> values) {     // pass spans by value
    int total = 0;
    for (int v : values) total += v;
    return total;
}

std::vector<int> vec{1, 2, 3};
std::array<int, 3> arr{4, 5, 6};
int raw[] = {7, 8, 9};

sum(vec); sum(arr); sum(raw);              // all three convert to a span
sum(std::span{vec}.subspan(1));            // a view of everything after the first element
```

`std::span<const T>` provides read-only element access. The owner must outlive every use. A span cannot track reallocation.

### A complete loop with bounds checks

**Run • sequence.cpp**

```cpp
#include <iostream>
#include <vector>

constexpr int capacity = 10'000;

int after(int current, int delta) {
    if (delta < -current || delta > capacity - current) {
        return current;
    }
    return current + delta;
}

int main() {
    const std::vector<int> changes{8, -3, -6, 0, 2};
    int stock{};
    for (int change : changes) {
        const int next = after(stock, change);
        if (next == stock) {
            std::cout << "rejected ";
        }
        stock = next;
        std::cout << stock << '\n';
    }
    if (after(0, -1) != 0 || after(9'999, 1) != capacity) {
        return 1;
    }
}
```

Balances are 8, 5, 5, 5, 7. The third and fourth changes leave the balance unchanged. Checking before addition prevents signed overflow.

**Invariant** • Initially `0 ≤ stock ≤ capacity`. Rejection preserves the old value. Acceptance requires `−stock ≤ delta ≤ capacity − stock`. Adding stock to all three terms proves the bounds still hold.

## Machine representation and arithmetic

Examples assume eight-bit bytes, 32-bit `int`, and common IEEE binary32 and binary64 floating-point formats. Check your target.

### Bits and storage

A bit holds 0 or 1. With n bits there are 2ⁿ patterns. One hexadecimal digit represents four bits. `sizeof` counts C++ bytes. `CHAR_BIT` from `<climits>` gives bits per byte.

```cpp
int a = 42;          // decimal
int b = 0x2A;        // hexadecimal (prefix 0x)
int c = 0b0010'1010; // binary (prefix 0b); ' is a digit separator
```

| Type | Guaranteed minimum | Linux and macOS (64-bit) | Windows (64-bit) |
|---|---|---|---|
| `char` | 8 bits | 8 | 8 |
| `short` | 16 bits | 16 | 16 |
| `int` | 16 bits | 32 | 32 |
| `long` | 32 bits | **64** | **32** |
| `long long` | 64 bits | 64 | 64 |
| pointer | n/a | 64 | 64 |

`sizeof(char)` is 1. Integer widths vary by platform. Use `<cstdint>` for exact-width types when available and `<limits>` to inspect values.

| Type | Meaning |
|---|---|
| `std::int8_t`, `std::int16_t`, `std::int32_t`, `std::int64_t` | Signed, exactly that many bits |
| `std::uint8_t`, `std::uint16_t`, `std::uint32_t`, `std::uint64_t` | Unsigned, exactly that many bits |
| `std::int_least32_t` and similar | Smallest type with at least that many bits |
| `std::int_fast32_t` and similar | Fastest type with at least that many bits |
| `std::intmax_t`, `std::uintmax_t` | Widest integer types |
| `std::intptr_t`, `std::uintptr_t` | Integers wide enough to hold a pointer |

```cpp
#include <limits>

std::numeric_limits<int>::max();        // 2147483647 where int is 32 bits
std::numeric_limits<int>::min();        // -2147483648
std::numeric_limits<unsigned>::max();   // 4294967295
std::numeric_limits<int>::digits;       // 31: value bits, not counting the sign
```

### Signed and unsigned

Unsigned N-bit arithmetic wraps modulo 2ᴺ. Signed arithmetic outside its representable range is undefined. In two’s complement the top bit contributes −2ᴺ⁻¹.

```cpp
unsigned int u = 4294967295u;   // max
u = u + 1;                      // 0: unsigned arithmetic wraps, guaranteed

int i = 2147483647;             // max
i = i + 1;                      // UB: signed overflow
```

| | On overflow |
|---|---|
| Unsigned | Wraps around modulo 2ᴺ. Well defined. |
| Signed | **Undefined behavior.** |

```cpp
auto big = 3'000'000'000;                  // too large for int, so long (or long long)
std::int64_t ms = 1000 * 60 * 60 * 24 * 30;    // UB: the multiplication happens in int and overflows
std::int64_t ok = 1000LL * 60 * 60 * 24 * 30;  // correct: computed in 64 bits
```

The right-hand expression is evaluated before conversion to the destination type. Widen an operand before multiplying.

### Promotions

- Small integer types usually promote to `int`, or `unsigned int` if needed.
- For matching signedness, use the higher conversion rank.
- For mixed signs, unsigned wins when its rank is at least as high. Otherwise use the signed type if it covers the unsigned range, or its unsigned counterpart.

```cpp
std::uint8_t a = 200, b = 100;
auto sum = a + b;                 // sum is int with value 300, not uint8_t
std::uint8_t wrapped = a + b;     // 300 converted back to 8 bits: 44
```

```cpp
std::vector<int> v;                          // empty
for (std::size_t i = 0; i < v.size() - 1; ++i) { /* ... */ }
// v.size() - 1 is 0 - 1, which wraps to the maximum size_t on typical targets. The loop runs wild.

for (std::size_t i = v.size() - 1; i >= 0; --i) { /* ... */ }
// i >= 0 is always true for an unsigned type. This loop never ends.
```

```cpp
std::cmp_less(-1, 1u);     // true. Correct mixed comparison (C++20, <utility>)
std::ssize(v);           // size as a signed integer (C++20)
for (auto i = std::ssize(v) - 1; i >= 0; --i) { /* reverse loop, safely */ }
```

`std::size_t` represents sizes. `std::ptrdiff_t` represents pointer differences that fit. Avoid unsigned countdown tests such as `i >= 0`.

### Bits and masks

| Operator | Name | Example (low four bits) |
|---|---|---|
| `&` | AND | `1100 & 1010` is `1000` |
| `\|` | OR | `1100 \| 1010` is `1110` |
| `^` | XOR | `1100 ^ 1010` is `0110` |
| `~` | NOT | `~1100` is `0011` (in the low four bits) |
| `<<` | Left shift | `0001 << 2` is `0100` |
| `>>` | Right shift | `1000 >> 2` is `0010` |

```cpp
std::uint32_t flags = 0;
const std::uint32_t mask = 1u << 3;   // a 1 in bit position 3

flags |= mask;                     // set the bit
flags &= ~mask;                    // clear the bit
flags ^= mask;                     // toggle the bit
bool is_set = (flags & mask) != 0; // test the bit
```

```cpp
std::popcount(0b1011u);        // 3: number of set bits
std::has_single_bit(64u);      // true: is a power of two
std::countl_zero(1u);          // 31: leading zero bits
std::bit_width(5u);            // 3: bits needed to represent the value
```

Use unsigned masks. Shift counts must be nonnegative and smaller than the promoted left operand’s width. Parenthesize `(flags & mask) != 0`.

### Floating point

| Type | Size | Significant decimal digits | Approximate largest value |
|---|---|---|---|
| `float` | 32 bits | about 7 | 3.4 × 10³⁸ |
| `double` | 64 bits | about 15 to 17 | 1.8 × 10³⁰⁸ |
| `long double` | varies by platform | at least as many as `double` | platform dependent |

```cpp
std::cout << (0.1 + 0.2 == 0.3);                          // 0 (false)
std::cout << std::setprecision(17) << 0.1 + 0.2;          // 0.30000000000000004
```

Binary fractions cannot represent most decimal fractions exactly. Spacing grows with magnitude. Binary32 represents every integer through 2²⁴ and binary64 through 2⁵³.

```cpp
std::numeric_limits<double>::max();      // about 1.8e308: largest finite value
std::numeric_limits<double>::lowest();   // about -1.8e308: most negative value
std::numeric_limits<double>::min();      // about 2.2e-308: smallest POSITIVE normal value
std::numeric_limits<double>::epsilon();  // about 2.2e-16: gap between 1.0 and the next double
```

```cpp
double nan = std::numeric_limits<double>::quiet_NaN();
nan == nan;          // false
std::isnan(nan);     // true: the correct test (<cmath>)
std::isfinite(nan);  // false: neither NaN nor infinity passes
```

Use exact comparison for exact requirements. For rounded results choose tolerances from the application. Absolute tolerance handles values near zero. Relative tolerance scales with magnitude.

```cpp
bool nearly_equal(double a, double b, double rel_tol = 1e-9, double abs_tol = 1e-12) {
    if (a == b) return true;
    if (!std::isfinite(a) || !std::isfinite(b)) return false;
    double diff = std::abs(a - b);
    return diff <= abs_tol || diff <= rel_tol * std::max(std::abs(a), std::abs(b));
}
```

Equal infinities pass the first check. NaN compares unequal even to itself. For money with fixed precision, consider integer units and define a rounding rule.

### Characters and text

```cpp
char c = 'A';
int code = c;                    // 65: the character's numeric code
char next = static_cast<char>(c + 1);   // 'B'
int digit = '7' - '0';           // 7: digit characters are consecutive
```

```cpp
char c = static_cast<char>(200);
int i = c;    // -56 where char is signed, 200 where it is unsigned
```

A UTF-8 `std::string` counts bytes. One Unicode code point can occupy one to four bytes. A visible character can combine several code points. Byte indexing can split a character.

```cpp
unsigned char byte = static_cast<unsigned char>(ch);
bool digit = std::isdigit(byte) != 0;   // <cctype> requires unsigned char values or EOF
```

### Explicit conversions

```cpp
int total = 7, count = 2;
double avg = static_cast<double>(total) / count;   // 3.5 instead of 3
```

| Operation | Use and restriction |
|---|---|
| `static_cast` | Explicit conversion. Check range and downcast assumptions yourself. |
| `dynamic_cast` | Checked polymorphic downcast. Failure returns null for pointers or throws for references. |
| `const_cast` | Adjust cv-qualification. Writing an originally const object is undefined. |
| `reinterpret_cast` | Low-level conversions. No permission to access unrelated objects. |
| `std::bit_cast` | Copy representation between equal-size trivially copyable types. Ensure valid destination bits. |

```cpp
float f = 1.0f;
auto bits = std::bit_cast<std::uint32_t>(f);   // 0x3F800000
```

## Constants and type deduction

| Keyword | Meaning |
|---|---|
| `const` | Cannot modify through this access path. Initialization may run at runtime. |
| `constexpr` variable | Requires constant initialization under the constant-expression rules. |
| `constexpr` function | Can participate in constant evaluation when its evaluation qualifies. |
| `consteval` | Immediate function. Ordinary calls must be constant expressions. |
| `constinit` | Enforces static initialization for static or thread storage. Can still be mutable. |

```cpp
constexpr int square(int x) { return x * x; }

constexpr int a = square(12);   // evaluated by the compiler: 144
int b = square(n);              // evaluated at run time
```

| Keyword | Applies to | Meaning |
|---|---|---|
| `const` | Variables, member functions | Cannot be modified after initialization |
| `constexpr` | Variables, functions | Usable at compile time. Variables are also `const`. |
| `consteval` | Functions | **Must** run at compile time. Called an *immediate function*. |
| `constinit` | Static and thread-local variables | Must be initialized at compile time, but stays **mutable** afterward |

### auto, decltype and using

```cpp
auto count = 10;               // int
auto ratio = 0.5;              // double
auto name = std::string{"x"};  // std::string
auto it = scores.begin();      // std::map<std::string, int>::iterator, without the typing
```

```cpp
const std::string& ref = get_name();

auto a = ref;          // std::string: a COPY
const auto& b = ref;   // const std::string&: no copy
auto& c = ref;         // const std::string&: const is kept because it is not top-level
```

```cpp
int x = 0;
decltype(x) y = 5;       // int
```

```cpp
using UserId = std::int64_t;
using ScoreTable = std::unordered_map<std::string, std::vector<int>>;

UserId id = 42;
```

`auto` by value drops top-level const and references. `decltype(name)` gives the declared type for an unparenthesized variable name. `decltype((name))` reflects the expression category and often yields a reference.

## Strings and input

### Owning text

```cpp
#include <string>

std::string s = "hello";
s += ", world";                    // append
s.size();                          // 12 (length() is a synonym)
s[0] = 'H';                        // index access
s.empty();

std::string sub = s.substr(7, 5);  // "world": start position, length. Makes a copy.
if (s == "Hello, world") {}        // compares contents
if (s < "Zebra") {}                // lexicographic comparison
```

```cpp
std::size_t pos = s.find("world");
if (pos != std::string::npos) {     // npos means "not found"
    // found at index pos
}

s.starts_with("Hello");     // C++20
s.ends_with("world");       // C++20
s.contains("lo, w");        // C++23
```

Check `find` against `std::string::npos` before using the returned index. Append with `+=` to reuse storage. Short strings may fit inside the string object.

### Borrowed text

| Need | Use |
|---|---|
| Own and modify text | `std::string` |
| Read-only function parameter | `std::string_view` |
| Class data member | `std::string` (a view member risks dangling) |
| Compile-time constant | `constexpr std::string_view` |
| Calling a C API | `s.c_str()` |

A `string_view` is a pointer and length. It neither owns the characters nor guarantees a trailing null. Avoid storing a view across owner destruction or changes that invalidate storage.

**Run • snapshot.cpp**

```cpp
#include <string>
#include <string_view>
#include <vector>

std::string_view key(std::string_view row) {
    return row.substr(0, row.find(' '));
}

int main() {
    std::vector<std::string> rows{"BOLT 8"};
    std::string snapshot{key(rows.front())};
    rows.clear();
    return snapshot == "BOLT" ? 0 : 1;
}
```

**Why the explicit string?** `auto snapshot = key(rows.front())` would keep a view. Clearing the vector destroys its strings. Copy the text before that point.

### Lines, tokens and stream state

```cpp
int value{};
while (std::cin >> value) { /* runs once per number until end of input or bad input */ }

std::string line;
while (std::getline(std::cin, line)) { /* runs once per line */ }
```

`>>` leaves trailing delimiters. A following `getline` can read an empty remainder. Use `std::getline(std::cin >> std::ws, line)` only if discarding all leading whitespace is intended.

```cpp
int age{};
while (!(std::cin >> age)) {
    if (std::cin.bad()) return 2;
    if (std::cin.eof()) return 0;
    std::cin.clear();
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');  // discard the bad line
    std::cout << "Please enter a number: ";
}
```

A format failure can be recoverable. Stop at EOF or a device error. Clearing the flags alone does not remove the invalid input.

### Parsing whole numbers

`std::optional<int>` holds an integer or no value. A contained zero is still a value. `from_chars` reports both a conversion error and the first unconsumed character.

**Run • parse.cpp**

```cpp
#include <charconv>
#include <iostream>
#include <optional>
#include <string>
#include <string_view>
#include <system_error>

std::optional<int> parse_delta(std::string_view text) {
    if (text.empty()) return std::nullopt;
    int value{};
    const auto end = text.data() + text.size();
    const auto [ptr, ec] = std::from_chars(text.data(), end, value);
    if (ec != std::errc{} || ptr != end) return std::nullopt;
    return value;
}

int main() {
    std::string line;
    unsigned long long number{};
    bool failed{};
    while (std::getline(std::cin, line)) {
        ++number;
        if (line.ends_with('\r')) line.pop_back();
        if (auto n = parse_delta(line)) {
            std::cout << *n << '\n';
        } else {
            std::cerr << "invalid line " << number << '\n';
            failed = true;
        }
    }
    if (std::cin.bad() || !std::cin.eof()) return 2;
    return failed ? 1 : 0;
}
```

| Line | Result |
|---|---|
| `08`, `-3`, `0` | 8, −3, 0 |
| `4x` | Reject trailing characters |
| Empty, `+1`, ` 1` | Reject invalid spelling for this parser |
| 100 nines | Reject out-of-range integer |

**Check** • Redirect an empty file and a file with no final newline. Only the second can contain a final record.

### Files and formatting

```cpp
#include <fstream>

std::ifstream in{"input.txt"};
if (!in) {                                   // always check that the file opened
    std::cerr << "cannot open input.txt\n";
    return 1;
}

std::string line;
while (std::getline(in, line)) { /* process each line */ }

std::ofstream out{"output.txt"};             // creates or truncates the file
out << "result: " << 42 << '\n';

std::ofstream log{"app.log", std::ios::app}; // append instead of truncating
```

```cpp
#include <sstream>

std::istringstream iss{"10 20 30"};
int a, b, c;
iss >> a >> b >> c;

std::istringstream csv{"red,green,blue"};
std::string field;
while (std::getline(csv, field, ',')) { /* red, then green, then blue */ }
```

```cpp
#include <iomanip>

std::cout << std::fixed << std::setprecision(2) << 3.14159;   // 3.14
std::cout << std::setw(8) << 42;                              // right-aligned in 8 columns
std::cout << std::hex << 255;                                 // ff
std::cout << std::boolalpha << true;                          // true
```

Stream flags such as `std::hex` persist. `std::setw` typically applies to one formatted field. Check open, write and close failures when saving data.

```cpp
#include <format>

std::string s = std::format("{} scored {} points", name, score);
std::string t = std::format("{:.2f}", 3.14159);        // 3.14
std::string u = std::format("{:>8}|{:<8}|", "ab", "cd");   // "      ab|cd      |"
std::string w = std::format("{:#x} {:b} {:05}", 255, 5, 42);   // 0xff 101 00042
std::string x = std::format("{1} before {0}", "a", "b");   // b before a
```

`std::format` builds a string in C++20. `std::print` and `std::println` write formatted output in C++23. Check library support.

### Files and Directories

```cpp
#include <filesystem>
namespace fs = std::filesystem;

fs::path p = fs::path{"data"} / "logs" / "app.log";    // joins with the right separator
p.filename();  p.extension();  p.parent_path();

if (fs::exists(p)) { auto bytes = fs::file_size(p); }
fs::create_directories("data/logs");

for (const auto& entry : fs::directory_iterator{"data"}) {
    std::cout << entry.path() << '\n';
}
```

## Results and failure handling

| Type | Meaning | Header |
|---|---|---|
| `pair<A,B>` | Two values | `<utility>` |
| `tuple<Ts...>` | Fixed group of values | `<tuple>` |
| `optional<T>` | Value or absence | `<optional>` |
| `variant<Ts...>` | One active alternative, with a possible exceptional valueless state | `<variant>` |
| `expected<T,E>` | Success or a typed error, C++23 | `<expected>` |

```cpp
std::pair<std::string, int> entry{"Ada", 36};
entry.first; entry.second;

std::tuple<int, double, std::string> record{1, 2.5, "x"};
std::get<0>(record);                       // 1
auto [id, score, label] = record;          // structured bindings
```

```cpp
#include <variant>

using Value = std::variant<int, double, std::string>;

Value v = 42;
v = std::string{"hello"};

if (std::holds_alternative<std::string>(v)) {}
if (auto* s = std::get_if<std::string>(&v)) { std::cout << *s; }   // a pointer, or nullptr
```

Use `get_if` when an alternative may be absent. `visit` applies a callable to the active alternative.

```cpp
template <typename... Ts> struct overloaded : Ts... { using Ts::operator()...; };

std::visit(overloaded{
    [](int i)                { std::cout << "int " << i; },
    [](double d)             { std::cout << "double " << d; },
    [](const std::string& s) { std::cout << "string " << s; },
}, v);
```

### Typed errors in C++23

```cpp
#include <expected>

enum class ParseError { empty, not_a_number };

std::expected<int, ParseError> parse_int(std::string_view text) {
    if (text.empty()) return std::unexpected{ParseError::empty};
    int value{};
    auto [ptr, ec] = std::from_chars(text.data(), text.data() + text.size(), value);
    if (ec != std::errc{} || ptr != text.data() + text.size()) return std::unexpected{ParseError::not_a_number};
    return value;
}

if (auto r = parse_int("42")) { use(*r); }
else { report(r.error()); }
```

### Exceptions

```cpp
#include <stdexcept>

double divide(double a, double b) {
    if (b == 0.0) throw std::invalid_argument{"division by zero"};
    return a / b;
}

try {
    double r = divide(10, 0);
    std::cout << r << '\n';              // skipped
} catch (const std::invalid_argument& e) {
    std::cerr << "bad argument: " << e.what() << '\n';
} catch (const std::exception& e) {      // any other standard exception
    std::cerr << "error: " << e.what() << '\n';
}
```

Throw by value. Catch by const reference, specific types before general ones. During unwinding, already constructed automatic objects on the unwound path are destroyed in reverse construction order.

| Guarantee | Promise if an exception is thrown |
|---|---|
| **No-throw** | It never throws. |
| **Strong** | The state is exactly as it was before the call: commit or roll back. |
| **Basic** | No leaks and all invariants hold, but the state may have changed. |
| None | Anything may be broken. Unacceptable. |

A failing constructor destroys completed members and bases. The incomplete object’s own destructor normally does not run. Give resources to owners immediately.

### noexcept and assertions

An exception escaping a `noexcept` function calls `std::terminate`. Declare the guarantee only when justified. Destructors should release resources without throwing.

```cpp
#include <cassert>

double average(std::span<const double> xs) {
    assert(!xs.empty() && "average of an empty range");
    return std::accumulate(xs.begin(), xs.end(), 0.0) / static_cast<double>(xs.size());
}

static_assert(sizeof(int) == 4, "this code assumes a 32-bit int");   // checked at compile time
```

`NDEBUG` can remove assertions entirely. Keep state changes and external input validation outside `assert`.

## Classes and data design

### Grouping values

```cpp
enum class Color : std::uint8_t { red, green, blue };   // the underlying type is optional; default is int

Color c = Color::green;

int n = c;                          // error: no implicit conversion to int
int m = static_cast<int>(c);        // 1
auto u = std::to_underlying(c);     // 1, as std::uint8_t (C++23)
```

```cpp
struct Config {
    std::string host = "localhost";
    int port = 8080;
    bool verbose = false;
};

Config a{"example.com", 443, true};          // positional
Config b{.host = "example.com", .port = 443}; // designated initializers (C++20); verbose keeps its default
```

```cpp
struct Point { int x; int y; };
Point origin();

auto [x, y] = origin();                       // copies

std::map<std::string, int> ages{{"Ada", 36}};
for (const auto& [name, age] : ages) {        // no copies
    std::cout << name << " is " << age << '\n';
}

auto [it, inserted] = ages.insert({"Bob", 41});   // unpack a returned pair
```

`enum class` scopes names and avoids implicit conversion to integers. Aggregate designated initializers follow declaration order. Use `auto& [a,b]` to bind to existing members.

### Protecting an invariant

`struct` defaults to public access and inheritance. `class` defaults to private. A private field plus a small public interface limits the ways state can change.

**Run • balance.cpp**

```cpp
#include <limits>

enum class Result { accepted, zero, shortage, full };

class Balance {
    int count_{};
public:
    static constexpr int limit = 10'000;
    [[nodiscard]] int count() const noexcept { return count_; }

    [[nodiscard]] Result apply(int delta) noexcept {
        if (delta == 0) return Result::zero;
        if (delta < -count_) return Result::shortage;
        if (delta > limit - count_) return Result::full;
        count_ += delta;
        return Result::accepted;
    }
};

int main() {
    Balance b;
    if (b.apply(8) != Result::accepted) return 1;
    if (b.apply(std::numeric_limits<int>::min()) != Result::shortage) return 2;
    if (b.apply(std::numeric_limits<int>::max()) != Result::full) return 3;
    if (b.count() != 8) return 4;
    auto copy = b;
    if (copy.apply(-8) != Result::accepted) return 5;
    return copy.count() == 0 && b.count() == 8 ? 0 : 6;
}
```

The balance stays between 0 and 10,000. Invalid changes leave it untouched. The test returns zero on success and distinct nonzero codes for failures.

### Construction

```cpp
class Person {
public:
    Person(std::string name, int age) : name_{std::move(name)}, age_{age} {}   // initialize: good

    // Person(std::string name, int age) { name_ = name; age_ = age; }         // assign: wasteful
private:
    std::string name_;
    int age_;
};
```

Members initialize in declaration order. Use the initializer list for direct construction, especially for references and const members. `explicit` blocks unwanted implicit conversions.

```cpp
class Buffer {
public:
    explicit Buffer(std::size_t size);
};

void send(const Buffer& b);

send(1024);           // error with explicit. Without it, this would silently build a Buffer.
send(Buffer{1024});   // intent is clear
```

```cpp
class Timer {
public:
    Timer() : Timer{60} {}                       // delegates to the constructor below
    explicit Timer(int seconds) : seconds_{seconds} {}
private:
    int seconds_;
};
```

### Member functions

```cpp
class Circle {
public:
    explicit Circle(double r) : radius_{r} {}
    double area() const { return 3.141592653589793 * radius_ * radius_; }   // does not modify
    void scale(double f) { radius_ *= f; }                                   // modifies
private:
    double radius_;
};

void report(const Circle& c) {
    c.area();        // fine
    c.scale(2.0);    // error: cannot call a non-const function on a const object
}
```

| Feature | Meaning |
|---|---|
| `this` | Pointer to the current object in an ordinary nonstatic member |
| Trailing `const` | Restricts changes through the current object |
| `mutable` | Allows selected members such as a cache to change in a const operation |
| `static` member | Associated with the class, independent of any one instance |
| `friend` | Grants access to otherwise private or protected members |

### Operators

Keep familiar meanings. Return a reference from compound assignment and an independent value from ordinary addition. Defaulted comparison compares members in declaration order.

```cpp
#include <compare>

struct Version {
    int major = 0;
    int minor = 0;
    int patch = 0;

    auto operator<=>(const Version&) const = default;
};

Version a{1, 2, 0}, b{1, 3, 0};
a < b;      // true
a == b;     // false
a >= b;     // false
```

```cpp
struct Vec2 { int x, y; };
std::ostream& operator<<(std::ostream& os, const Vec2& v) {
    return os << '(' << v.x << ", " << v.y << ')';
}

std::cout << Vec2{1, 2} << '\n';     // (1, 2)
```

Overloading `&&` or `||` loses short-circuiting. Operator overloading cannot change precedence or operand count.

## Lifetime, pointers and references

Scope determines where a name is visible. Lifetime determines when an object exists. Storage duration describes how long the underlying storage persists.

| Storage duration | Typical declaration | Storage persists | Typical location |
|---|---|---|---|
| Automatic | Local variables | Until the enclosing block ends | Stack |
| Static | Globals, `static` locals, `static` class members | The whole program run | Data segment |
| Thread | `thread_local` | The lifetime of the thread | Per-thread storage |
| Dynamic | Created with `new` or by containers and smart pointers | Until explicitly released | Heap |

### Addresses

```cpp
int x = 42;
int* p = &x;      // & is "address of": p holds the address of x

std::cout << p;   // an address such as 0x7ffc1a2b3c44
std::cout << *p;  // 42: * is "dereference", the value at that address
*p = 7;           // writes through the pointer: x is now 7
```

```cpp
struct Point { int x; int y; };

Point pt{1, 2};
Point* pp = &pt;

(*pp).x = 10;     // dereference, then access the member
pp->x = 10;       // the arrow operator: shorthand for the line above
```

`&x` obtains an address. `*p` accesses the pointed-to object. `p->field` is shorthand for `(*p).field`. Dereference only a valid pointer to a live object.

```cpp
int arr[4] = {10, 20, 30, 40};
int* p = arr;         // an array name converts to a pointer to its first element

*(p + 2);             // 30: moves 2 * sizeof(int) bytes
p[2];                 // 30: p[i] is defined as *(p + i)
++p;                  // now points at arr[1]

int* end = arr + 4;   // one past the last element: legal to form, illegal to dereference
std::ptrdiff_t n = end - arr;   // 4: subtracting pointers gives an element count
```

Arithmetic stays within the same array or one position past its end. Never dereference the one-past position.

### Const placement

```cpp
int x = 1, y = 2;

const int* p1 = &x;         // pointer to const int: cannot change x through p1
int* const p2 = &x;         // const pointer to int: cannot point p2 elsewhere
const int* const p3 = &x;   // both

p1 = &y;      // fine: the pointer itself is not const
*p1 = 5;      // error: the pointee is const through p1
*p2 = 5;      // fine: the pointee is not const
p2 = &y;      // error: the pointer is const
```

### References

```cpp
int x = 5;
int& r = x;     // r is an alias for x

r = 10;         // x is now 10
int y = r;      // reads x
&r == &x;       // true: same address
```

| | Reference | Pointer |
|---|---|---|
| Must be initialized | Yes | No (but always should be) |
| Can be null | No | Yes |
| Can be changed to refer to something else | No | Yes |
| Syntax to reach the object | Plain name | `*p` and `p->` |
| Arithmetic | No | Yes |
| Can be stored in a container | No | Yes |

A local `const T&` or `T&&` can extend a directly bound temporary’s lifetime. Passing a reference back through a function generally does not extend it again.

```cpp
int& broken() {
    int local = 5;
    return local;                    // local dies when the function returns (C++23 rejects this line)
}

int* p = nullptr;
{
    int inner = 5;
    p = &inner;
}                                    // inner is gone; p dangles

std::vector<int> v{1, 2, 3};
int& first = v[0];
v.push_back(4);                      // may move the elements to a new buffer
std::cout << first;                  // UB if push_back reallocated
```

### Dynamic storage and ownership

```cpp
int* p = new int{42};        // allocate and construct one int
delete p;                    // destroy and free
p = nullptr;                 // optional, but prevents accidental reuse

int* arr = new int[100]{};   // allocate an array, zero-initialized
delete[] arr;                // arrays MUST be freed with delete[]
```

Match `new` with `delete` and `new[]` with `delete[]`. In application code choose an owning type so early returns and exceptions use the same cleanup path.

| Type | Meaning |
|---|---|
| `T` (a value) | I contain this object directly. |
| `std::unique_ptr<T>` | I am the sole owner of this heap object. |
| `std::shared_ptr<T>` | I am one of several owners. The object dies with the last of us. |
| `std::weak_ptr<T>` | I can check whether a shared object still exists, without keeping it alive. |
| `T&`, `T*` | I am borrowing this. Someone else owns it and keeps it alive. |

### RAII · Resource Acquisition Is Initialization

An owner acquires a resource during construction and releases it during destruction. This works for memory, locks, files and operating system handles.

```cpp
class File {
public:
    File(const char* path, const char* mode) : handle_{std::fopen(path, mode)} {
        if (!handle_) throw std::runtime_error{"cannot open file"};
    }
    ~File() { std::fclose(handle_); }

    File(const File&) = delete;              // copying would close the same handle twice,
    File& operator=(const File&) = delete;   // so forbid it

    std::FILE* get() const { return handle_; }

private:
    std::FILE* handle_;
};

void write_log(const char* path) {
    File f{path, "w"};
    std::fputs("started\n", f.get());
    if (something_wrong()) return;           // file is closed
    risky_operation();                       // file is closed if this throws
}                                            // file is closed
```

The file wrapper forbids copying to prevent two owners closing one handle. If a write or close error matters, expose a checked operation while the caller can still respond.

### Exclusive ownership

```cpp
#include <memory>

auto w = std::make_unique<Widget>(arg1, arg2);   // allocate and construct
w->draw();                                       // use it like a pointer
(*w).draw();
if (w) { /* non-null */ }
Widget* raw = w.get();                           // borrow the raw pointer; ownership stays with w
```

```cpp
auto a = std::make_unique<Widget>();
auto b = a;                  // error: copy constructor is deleted
auto c = std::move(a);       // ownership moves to c; a is now null
```

Use `std::make_unique<T>` for one owner. `get()` borrows, `release()` hands off responsibility, and `reset()` replaces or destroys the owned object.

### Shared ownership

```cpp
auto a = std::make_shared<Widget>();    // count = 1
{
    auto b = a;                         // count = 2 (copying shares ownership)
    std::cout << a.use_count();         // 2
}                                       // b destroyed: count = 1
                                        // when a is destroyed: count = 0, Widget deleted
```

A control block tracks owners. The last owner releases the resource. A cycle of owning references prevents that point from arriving. Break the cycle with `weak_ptr` and acquire a temporary owner through `lock()`.

```cpp
struct Node {
    std::shared_ptr<Node> next;
    std::weak_ptr<Node> prev;       // back-pointer does not own: no cycle
};
```

Never construct a second independent owning `shared_ptr` from the same raw address. Shared lifetime alone offers no synchronization for the object’s contents.

| The function... | Parameter |
|---|---|
| Only uses the object | `Widget&` or `const Widget&` (or `Widget*` if it may be null) |
| Takes over ownership | `std::unique_ptr<Widget>` by value |
| Will keep a share of ownership | `std::shared_ptr<Widget>` by value |
| Might replace which object the caller's pointer owns | `std::unique_ptr<Widget>&` |

### Undefined behavior

| Category | Meaning | Example |
|---|---|---|
| Well defined | The standard says exactly what happens | Unsigned overflow wraps |
| Implementation-defined | The compiler chooses and must document it | `sizeof(int)`, whether `char` is signed |
| Unspecified | One of several allowed outcomes; no documentation required | Evaluation order of function arguments |
| **Undefined behavior (UB)** | **The standard places no requirements at all** | Out-of-bounds access, signed overflow |

| Category | Examples |
|---|---|
| Memory | Out-of-bounds read or write; use after free; double free; dereferencing a null or dangling pointer |
| Initialization | Reading an uninitialized variable |
| Arithmetic | Signed integer overflow; integer division by zero; shifting by too many bits |
| Lifetime | Returning a reference to a local; using an iterator after its container changed |
| Types | Violating strict aliasing; modifying an object that was declared `const` |
| Concurrency | Data races: two threads touching one variable, at least one writing, with no synchronization |
| Functions | Reaching the end of a non-void function without `return` |

Compiler optimizations assume defined executions. A seemingly correct result proves little. Check lifetimes and bounds, enable warnings and run instrumented tests.

## Copy and move semantics

### Copying

Initialization creates a new object. Assignment replaces the state of an existing one. Copying a vector of integers gives independent values. Copying a shared handle preserves sharing.

| Operation | Signature | Runs when |
|---|---|---|
| Copy constructor | `T(const T& other)` | A **new** object is created from an existing one |
| Copy assignment operator | `T& operator=(const T& other)` | An **existing** object is overwritten with another |

```cpp
Widget a;
Widget b = a;     // copy constructor (b is being created, despite the = sign)
Widget c{a};      // copy constructor
c = a;            // copy assignment (c already exists)
take(a);          // copy constructor, when take's parameter is by value
```

### Rule of Zero

Use members that manage their own resources. Their operations determine which special functions the containing type can use.

```cpp
class Buffer {
public:
    explicit Buffer(std::size_t n) : data_(n) {}
private:
    std::vector<int> data_;      // the vector handles copy, move, and destruction
};
```

| Rule | Design question |
|---|---|
| Zero | Can standard owners supply all special operations? |
| Three | If managing a raw resource, what should destruction, copy construction and copy assignment do? |
| Five | What about move construction and move assignment? Define, default or delete deliberately. |

A user-declared destructor or copy operation suppresses implicit move operations. An rvalue can still bind to a copy constructor. Declaring a move operation makes implicit copy operations deleted.

### Value categories

| Category | Meaning | Example |
|---|---|---|
| lvalue | Identifies an object that persists independently of the expression | `x`, `*p` |
| prvalue | Computes a value or initializes a result object | `42`, `Widget{}` |
| xvalue | Identifies an object whose resources may be reused | `std::move(x)` |

`std::move` is a cast. The selected constructor or assignment performs any transfer. Moving a const object often selects a copy. A named rvalue reference is itself an lvalue expression.

```cpp
std::string a = "a long string that lives on the heap";
std::string b = std::move(a);     // move construction, often transfers storage

// a is now in a "valid but unspecified" state. You may assign to it or destroy it.
a = "reused";                     // fine
```

| Type | Cost of a move |
|---|---|
| `std::vector`, `std::string` (long), `std::unique_ptr`, `std::map` | Typically constant-time move construction |
| `int`, `double`, a struct of plain numbers | Same as a copy |
| `std::array<int, 1000>` | Copies all 1000 elements |
| `std::string` (short, stored inline) | Copies the small buffer |

Standard library objects generally remain valid with unspecified values after moving unless documented otherwise. Check preconditions before reuse.

### Implementing a move

```cpp
class Buffer {
public:
    explicit Buffer(std::size_t n) : size_{n}, data_{new int[n]{}} {}
    ~Buffer() { delete[] data_; }

    Buffer(Buffer&& other) noexcept                 // move constructor
        : size_{other.size_}, data_{other.data_} {
        other.size_ = 0;
        other.data_ = nullptr;                      // leave the source safely destructible
    }

    Buffer& operator=(Buffer&& other) noexcept {    // move assignment
        if (this != &other) {
            delete[] data_;
            size_ = other.size_;
            data_ = other.data_;
            other.size_ = 0;
            other.data_ = nullptr;
        }
        return *this;
    }

    // copy operations omitted here for brevity

private:
    std::size_t size_;
    int* data_;
};
```

Reset the source to a destructible state. Move assignment also handles the destination’s previous resource. For vector growth, a potentially throwing move can cause copying when a copy is available.

### Return value optimization

```cpp
Widget make_widget() { return Widget{}; }    // unnamed temporary
Widget w = make_widget();                    // no copy, no move: guaranteed since C++17

Widget make_named() {
    Widget result;
    result.configure();
    return result;                           // named local: elision is allowed and usual, not guaranteed
}
```

A matching prvalue can construct the result directly. Elision for a named local is optional. Writing `return std::move(local)` usually prevents named return value optimization.

### Size, alignment and storage

| Type | Typical size | Typical alignment |
|---|---|---|
| `char`, `bool` | 1 | 1 |
| `short` | 2 | 2 |
| `int`, `float` | 4 | 4 |
| `double`, `long long`, pointers | 8 | 8 |

```cpp
struct Loose {
    char a;      // offset 0, then 7 bytes of padding
    double b;    // offset 8
    int c;       // offset 16, then 4 bytes of tail padding
};               // sizeof = 24

struct Tight {
    double b;    // offset 0
    int c;       // offset 8
    char a;      // offset 12, then 3 bytes of tail padding
};               // sizeof = 16
```

Member order can change padding. Measure with `sizeof` and `alignof` on the target. A trivially copyable type can still contain padding or pointers. Define field widths and byte order for persisted data.

```cpp
if (std::endian::native == std::endian::little) { /* ... */ }   // <bit>, C++20
auto swapped = std::byteswap(value);                            // C++23
```

### Short-lived allocations

A monotonic memory resource groups allocations. Declare its backing storage first, then the resource, then clients. Reverse destruction keeps each dependency alive.

**Run • arena.cpp**

```cpp
#include <array>
#include <cstddef>
#include <memory_resource>
#include <vector>

int main() {
    alignas(std::max_align_t) std::array<std::byte, 4096> bytes{};
    std::pmr::monotonic_buffer_resource pool{
        bytes.data(), bytes.size(), std::pmr::null_memory_resource()};
    std::pmr::vector<int> ids{&pool};
    ids.reserve(100);
    for (int i = 0; i < 100; ++i) ids.push_back(i);
    return ids.back() == 99 ? 0 : 1;
}
```

The null upstream resource turns exhaustion into allocation failure. Repeated vector growth consumes space until the arena resets. Keep clients out of released storage.

## Containers and iterators

| Container | Index access | Insert or erase at end | Insert or erase in middle | Find by value or key |
|---|---|---|---|---|
| `vector` | O(1) | Amortized O(1) | O(n) | O(n) |
| `deque` | O(1) | O(1) at both ends | O(n) | O(n) |
| `list` | None | O(1) | O(1) given an iterator | O(n) |
| `map`, `set` | None | n/a | O(log n) | O(log n) |
| `unordered_map`, `unordered_set` | None | n/a | O(1) average, O(n) worst | O(1) average, O(n) worst |

Choose `vector` first for dense traversal, `deque` for both ends, `map` for sorted keys, and `unordered_map` for average constant-time lookup. Include key comparison or hashing costs.

### Ordered and hashed lookup

```cpp
#include <map>

std::map<std::string, int> ages;

ages["Ada"] = 36;                       // insert or overwrite
ages.insert({"Grace", 45});             // insert only if the key is absent
ages.try_emplace("Linus", 28);          // same, building the value in place (C++17)
ages.insert_or_assign("Ada", 37);       // insert or overwrite, with a result that says which (C++17)

if (auto it = ages.find("Ada"); it != ages.end()) {
    std::cout << it->first << " is " << it->second << '\n';
}

if (ages.contains("Bob")) {}            // C++20
ages.erase("Grace");

for (const auto& [name, age] : ages) {  // visits keys in sorted order
    std::cout << name << ": " << age << '\n';
}
```

`operator[]` inserts a default mapped value for a missing key. Use `find` for conditional access, `contains` for presence, and `at` to reject missing keys.

```cpp
#include <unordered_map>

std::unordered_map<std::string, int> word_count;
for (const auto& word : words) ++word_count[word];     // here the auto-insert of operator[] is what we want
```

Equivalent keys must produce equal hashes. Collisions are allowed. Rehashing invalidates iterators but preserves element references. Avoid changing a key while it belongs to the table.

### Stack, queue and priority queue

```cpp
#include <queue>
#include <stack>

std::stack<int> s;                 // last in, first out
s.push(1); s.top(); s.pop();

std::queue<int> q;                 // first in, first out
q.push(1); q.front(); q.pop();

std::priority_queue<int> pq;       // largest element first (a binary heap)
pq.push(3); pq.push(9); pq.top();  // 9

std::priority_queue<int, std::vector<int>, std::greater<>> min_heap;   // smallest first
```

### Iterator ranges

An iterator represents a position. `[first,last)` includes first and excludes last. Empty ranges have `first == last`. Never dereference the end iterator.

```cpp
std::vector<int> v{10, 20, 30};

auto it = v.begin();     // points at the first element
*it;                     // 10: dereference to reach the element
++it;                    // advance to the next element
it != v.end();           // end() is ONE PAST the last element; never dereference it
```

| Category | Can do | Provided by |
|---|---|---|
| Input / output | Single pass, read or write | Streams |
| Forward | Multi-pass, `++` | `forward_list`, `unordered_map`, `unordered_set` |
| Bidirectional | Also `--` | `list`, `map`, `set` |
| Random access | Also `it + n`, `it[n]`, `<` | `deque` |
| Contiguous *(C++20)* | Also guarantees elements are adjacent in memory | `vector`, `array`, `string` |

```cpp
v.cbegin(), v.cend();                 // const iterators: read-only access
v.rbegin(), v.rend();                 // reverse iterators: walk backward

auto third = std::next(v.begin(), 2); // a new iterator, 2 steps ahead
auto dist = std::distance(v.begin(), third);   // 2
std::advance(third, -1);              // move an iterator in place
```

For `list`, `map` and `set`, insertion preserves iterators. Erasure invalidates iterators to erased elements. For `deque`, insertion at either end invalidates iterators while preserving element references.

## Lambdas and algorithms

A lambda creates a callable object. The capture list selects outside state, the parameter list receives inputs, and the body runs on invocation.

```cpp
auto add = [](int a, int b) { return a + b; };
add(2, 3);     // 5

std::vector<int> v{5, 2, 8, 1};
std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });   // descending order
```

```cpp
int threshold = 10;
int count = 0;

auto by_value = [threshold](int x) { return x > threshold; };   // a copy, taken when the lambda is created
auto by_ref   = [&count](int x) { if (x > 0) ++count; };        // refers to the original variable

threshold = 100;
by_value(50);       // true: the lambda still holds its copy of 10
```

A value capture stores a copy. A reference capture borrows. `mutable` permits changing captured copies. In a member function, capturing `this` stores a pointer and requires a live object.

```cpp
std::function<int()> make_counter() {
    int count = 0;
    return [&count] { return ++count; };     // UB when called: count is gone
}

std::function<int()> make_counter_fixed() {
    return [count = 0]() mutable { return ++count; };   // the lambda owns its own count
}
```

A returned callback should own the state it needs. Use a template parameter for an arbitrary callable or `std::function` for a common copyable wrapper with a fixed signature.

### Find, count and sort

```cpp
std::vector<int> v{4, 8, 15, 16, 23, 42};

auto it = std::ranges::find(v, 15);                               // iterator to 15, or v.end()
auto even = std::ranges::find_if(v, [](int x) { return x % 2 == 0; });
auto n = std::ranges::count_if(v, [](int x) { return x > 10; });  // 4

bool any = std::ranges::any_of(v, [](int x) { return x > 40; });  // true
bool all = std::ranges::all_of(v, [](int x) { return x > 0; });   // true
bool none = std::ranges::none_of(v, [](int x) { return x < 0; }); // true

auto [lo, hi] = std::ranges::minmax(v);                           // 4 and 42
auto biggest = std::ranges::max_element(v);                       // iterator to 42
```

```cpp
std::ranges::sort(v);                                // ascending
std::ranges::sort(v, std::greater{});                // descending
std::ranges::sort(people, {}, &Person::age);         // by a member, using a projection
std::ranges::stable_sort(people, {}, &Person::name); // keeps the order of equal elements
```

A comparison must define a strict weak ordering. In particular `less(x,x)` must be false. Compare primary fields first and break ties consistently. `stable_sort` preserves the input order of equivalent elements.

### Copy, transform and deduplicate

```cpp
std::vector<int> in{1, 2, 3};
std::vector<int> out;

std::ranges::transform(in, std::back_inserter(out), [](int x) { return x * x; });   // out: 1 4 9
std::ranges::copy_if(in, std::back_inserter(out), [](int x) { return x > 1; });     // appends 2 3

std::ranges::reverse(out);
std::ranges::fill(out, 0);
std::ranges::replace(in, 2, 20);
```

```cpp
std::erase_if(v, [](int x) { return x % 2 == 0; });   // remove matching elements (C++20)

std::ranges::sort(v);                                 // unique only removes ADJACENT duplicates,
auto tail = std::ranges::unique(v);                   // so sort first
v.erase(tail.begin(), tail.end());
```

`unique` keeps one item from each adjacent run of equal values and returns the new logical end. To remove all duplicates when order can change, sort, call `unique`, then erase the tail.

### Accumulation

```cpp
#include <numeric>

std::vector<double> prices{1.5, 2.5, 3.0};

double total = std::accumulate(prices.begin(), prices.end(), 0.0);   // 7.0

std::vector<int> ids(5);
std::iota(ids.begin(), ids.end(), 1);        // 1 2 3 4 5

std::gcd(12, 18);                            // 6
std::lcm(4, 6);                              // 12
```

The starting value determines the accumulator type for `accumulate`. Use `0.0` for floating sums or `0LL` for a wider signed integer sum. Ensure each intermediate value fits.

### Ranges and views

```cpp
#include <ranges>

std::vector<int> v{1, 2, 3, 4, 5, 6, 7, 8};

auto result = v
    | std::views::filter([](int x) { return x % 2 == 0; })   // 2 4 6 8
    | std::views::transform([](int x) { return x * x; })     // 4 16 36 64
    | std::views::take(3);                                   // 4 16 36

for (int x : result) std::cout << x << ' ';
```

Views often compute lazily and borrow storage. Check owner lifetime and iterator invalidation before saving a pipeline. Materialize a new container when the result must be independent.

### Worked report

**Run • report.cpp**

```cpp
#include <algorithm>
#include <iostream>
#include <map>
#include <string>
#include <vector>

struct Row {
    std::string id;
    int count;
};

template<class Predicate>
std::vector<Row> report(const std::map<std::string, int>& stock,
                        Predicate include) {
    std::vector<Row> result;
    for (const auto& [id, n] : stock) {
        if (include(n)) result.push_back({id, n});
    }
    std::ranges::sort(result, [](const Row& a, const Row& b) {
        if (a.count != b.count) return a.count < b.count;
        return a.id < b.id;
    });
    return result;
}

int main() {
    const std::map<std::string, int> stock{{"NUT", 3}, {"PIN", 1}, {"BOLT", 3}};
    const int threshold = 4;
    for (const auto& row : report(stock, [threshold](int n) {
        return n < threshold;
    })) {
        std::cout << row.id << ' ' << row.count << '\n';
    }
}
```

Output order is PIN, BOLT, NUT. The predicate selects quantities below 4. The comparator orders by quantity, then ID. The copied rows remain usable after the map dies.

## Templates and constraints

Templates parameterize code by types or values. Instantiation creates a specialization when required. Keep definitions visible to the point of instantiation, usually in a header.

```cpp
template <typename T>
T larger(T a, T b) {
    return (a < b) ? b : a;
}

larger(3, 7);                  // T deduced as int
larger(2.5, 1.5);              // T deduced as double
larger<std::string>("a", "b"); // T given explicitly
larger(1, 2.5);                // error: T cannot be both int and double
```

```cpp
template <typename T, std::size_t N>
class FixedBuffer {
    T data_[N];
public:
    constexpr std::size_t capacity() const { return N; }
};

FixedBuffer<int, 64> buf;        // N is part of the type
```

### Concepts and requires

A concept names a compile-time requirement. A `requires` expression tests whether operations are well formed. Semantic properties such as transitivity still need reasoning and tests.

```cpp
template <std::integral T> T f1(T x);
template <typename T> requires std::integral<T> T f2(T x);
template <typename T> T f3(T x) requires std::integral<T>;
auto f4(std::integral auto x);
```

```cpp
template <typename T>
concept Printable = requires(std::ostream& os, const T& value) {
    { os << value } -> std::same_as<std::ostream&>;
};

template <typename T>
concept Container = requires(T c) {
    c.begin();
    c.end();
    { c.size() } -> std::convertible_to<std::size_t>;
};

void show(const Printable auto& x) { std::cout << x << '\n'; }
```

### Compile-time selection

```cpp
template <typename T>
std::string to_text(const T& value) {
    if constexpr (std::is_arithmetic_v<T>) {
        return std::to_string(value);       // only compiled for number types
    } else {
        return std::string{value};          // only compiled for everything else
    }
}
```

```cpp
std::is_integral_v<int>;                    // true
std::is_pointer_v<int*>;                    // true
std::is_same_v<int, std::int32_t>;          // true on typical platforms
std::is_trivially_copyable_v<std::string>;  // false

using A = std::remove_const_t<const int>;   // int
using B = std::decay_t<const int&>;         // int

static_assert(sizeof(void*) == 8, "64-bit platforms only");   // compile-time check with a message
```

In a template, `if constexpr` discards the inactive branch during instantiation. Type traits expose properties of a type. In legacy code, SFINAE removes candidates when substitution fails in the immediate context.

### Parameter packs and forwarding

```cpp
template <typename... Args>
void print_all(const Args&... args) {
    (std::cout << ... << args) << '\n';       // fold expression (C++17)
}

print_all(1, " + ", 2.5, " = ", 3.5);          // 1 + 2.5 = 3.5

template <typename... Ts>
auto sum(Ts... values) { return (values + ...); }   // sizeof...(Ts) gives the number of arguments

sum(1, 2, 3, 4);                               // 10
```

```cpp
template <typename T>
void wrapper(T&& arg);       // forwarding reference: T is deduced

void plain(std::string&& s); // rvalue reference: the type is fixed
```

A deduced `T&&` can bind lvalues and rvalues. Inside the function the parameter name is an lvalue. Use `std::forward<T>` to preserve the caller’s category exactly where you pass it onward.

```cpp
template <typename T, typename... Args>
std::unique_ptr<T> make(Args&&... args) {
    return std::unique_ptr<T>{new T(std::forward<Args>(args)...)};
}
```

This illustrates forwarding. Prefer `std::make_unique` in ordinary code.

### Dependent names

```cpp
template <typename Container>
void print_first(const Container& c) {
    typename Container::value_type first = *c.begin();   // typename is required here
    std::cout << first << '\n';
}
```

Use `typename` where necessary to identify a dependent type and `template` to disambiguate a dependent template call.

## Polymorphism and interface design

Use composition when a type uses another object. Public inheritance promises the derived type can fulfill the base contract. A pure virtual member makes a class abstract.

```cpp
class Logger {
public:
    virtual ~Logger() = default;
    virtual void write(std::string_view message) = 0;
};

class ConsoleLogger : public Logger {
public:
    void write(std::string_view message) override { std::cout << message << '\n'; }
};

class NullLogger : public Logger {            // for tests: discards everything
public:
    void write(std::string_view) override {}
};
```

Pass `Logger&` to a function to choose the implementation at runtime. `override` asks the compiler to verify the signature. `final` prevents further overriding or derivation.

### Slicing and destruction

```cpp
void show_by_value(Employee e);      // takes a copy
void show_by_ref(const Employee& e);

Manager m{"Grace", 150'000, 8};
show_by_value(m);     // sliced: the function receives a plain Employee
show_by_ref(m);       // fine: still a Manager underneath

std::vector<Employee> staff;
staff.push_back(m);   // sliced: the vector holds plain Employee objects
```

- Passing by base value discards the derived portion. Use a reference or pointer for virtual dispatch.
- For ordinary deletion through a base pointer, use a public virtual destructor. A protected nonvirtual destructor can prevent such deletion.
- Construction proceeds through bases, then members in declaration order, then the body. Destruction reverses that order. Virtual calls during construction or destruction dispatch within the current construction or destruction stage.

### Choosing an abstraction

| Requirement | Candidate | Trade-off |
|---|---|---|
| One algorithm, many known types | Function template | Instantiation cost and compile time |
| Runtime choice, extensible implementations | Abstract interface | Indirection and lifetime management |
| Closed alternatives, frequent new operations | `variant` and `visit` | Visitors must handle the alternatives |
| Replace one operation | Callable strategy | Define capture lifetime and error policy |
| Hide implementation dependencies | Pimpl | Indirection, often an allocation |
| Notify subscribers | Observer | Define who unsubscribes and when callbacks run |

```cpp
class Car {
    Engine engine_;                   // a car HAS an engine
    std::array<Wheel, 4> wheels_;
};
```

### Pimpl

A public class can own a forward-declared implementation through `unique_ptr`. Define destruction where the implementation is complete.

```cpp
// file: widget.h
class Widget {
public:
    Widget();
    ~Widget();                     // declared here, defined in the .cpp
    Widget(Widget&&) noexcept;
    Widget& operator=(Widget&&) noexcept;
    void draw();
private:
    struct Impl;                   // forward declaration only
    std::unique_ptr<Impl> impl_;
};
```

```cpp
// file: widget.cpp
struct Widget::Impl {
    std::vector<int> data;
    // any private members and helper includes go here
};

Widget::Widget() : impl_{std::make_unique<Impl>()} {}
Widget::~Widget() = default;       // Impl is a complete type here, so unique_ptr can delete it
Widget::Widget(Widget&&) noexcept = default;
Widget& Widget::operator=(Widget&&) noexcept = default;
void Widget::draw() { /* uses impl_->data */ }
```

## Algorithms and complexity

Identify the input size and operation counted. State whether the cost is worst-case, expected or amortized. Include auxiliary storage.

| Symbol | Meaning | Example |
|---|---|---|
| O | Asymptotic upper bound | `3n + 7 ≤ 4n` for n ≥ 7 |
| Ω | Asymptotic lower bound | Reading n records takes at least n reads |
| Θ | Matching upper and lower bounds | A full scan is Θ(n) |

| Work for n items | n = 1,024 | If n doubles |
|---|---:|---|
| log₂ n | 10 | Add one |
| n | 1,024 | Multiply by two |
| n log₂ n | 10,240 | Slightly more than double |
| n² | 1,048,576 | Multiply by four |
| 2ⁿ | Over 300 decimal digits | Square the previous value |

**Amortized** • With doubling capacity, reaching nine elements relocates 1 + 2 + 4 + 8 = 15 old elements. Across n appends, total moves stay linear. A single append can still cost O(n).

### Data structure invariants

| Structure | Invariant | Operation to implement | Test that reveals a mistake |
|---|---|---|---|
| Singly linked list | Each node owns its successor, last points nowhere | Reverse by detaching the next link before redirecting it | Reverse twice, verify original order and node identities |
| Circular queue | Head denotes first item, count distinguishes full from empty | Insert at (head + count) modulo positive capacity | Fill, pop twice, wrap, drain |
| Binary search tree | Left keys smaller, right keys larger under a unique-key policy | Delete a two-child node using its in-order successor | Delete root, compare in-order traversal with a set |
| Binary min-heap | Parent no greater than either child | Append then sift up using (i−1)/2 while i > 0 | Drain and compare with sorted input |
| Disjoint sets | Parent links form a forest, roots point to themselves | Union smaller tree under larger, compress visited paths | Repeated union must preserve component count |

A search tree lookup costs O(height). Ascending insertions can turn an unbalanced tree into a chain. A balanced tree keeps logarithmic height. A heap orders parents relative to children, leaving siblings unordered.

### Binary search

Find the first element ≥ target in a sorted range. Keep smaller elements below `lo` and qualifying elements at or above `hi`.

**Run • boundary.cpp**

```cpp
#include <algorithm>
#include <cstddef>
#include <span>
#include <vector>

std::size_t boundary(std::span<const int> a, int target) {
    std::size_t lo = 0, hi = a.size();
    while (lo < hi) {
        const auto mid = lo + (hi - lo) / 2;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

int main() {
    for (int n = 0; n <= 64; ++n) {
        std::vector<int> a;
        for (int i = 0; i < n; ++i) a.push_back(i / 3);
        for (int t = -1; t <= 24; ++t) {
            auto it = std::lower_bound(a.begin(), a.end(), t);
            auto expected = static_cast<std::size_t>(it - a.begin());
            if (boundary(a, t) != expected) return 1;
        }
    }
}
```

`[2,4,4,9,11]` with target 4 gives index 1. When no element qualifies the result equals the size. Advancing past `mid` on a smaller value ensures progress even with one element left.

**Production choice** • Use `std::lower_bound`. This test compares a hand-written implementation with it across empty inputs, duplicates and absent keys.

### Sorting

| Algorithm | Time | Key idea |
|---|---|---|
| Insertion sort | O(n²) worst | Extend a sorted prefix. Useful for tiny or nearly ordered inputs. |
| Merge sort | O(n log n) | Merge sorted halves, taking left on ties for stability. Typical array version uses O(n) scratch. |
| Heap sort | O(n log n) | Repeatedly remove the root into its final position. |
| Counting sort | O(n + k) | Count k possible keys. Can waste space for sparse ranges. |

Comparison sorting must distinguish n! possible orders. A binary decision tree needs at least log₂(n!) height in the worst case, giving Ω(n log n). Counting sort uses key values as indices.

### Graph traversal

Use adjacency lists for O(V + E) storage or a matrix for O(V²) storage with direct edge lookup. V counts vertices and E counts edges.

| Task | Algorithm | Key condition |
|---|---|---|
| Fewest edges | Breadth-first search | Mark discovered vertices when enqueuing |
| Explore dependencies | Depth-first search | An edge to an active ancestor reveals a directed cycle |
| Dependency order | Topological sort | Repeatedly remove vertices with zero incoming edges. Leftovers imply a cycle. |
| Least total cost | Dijkstra | Nonnegative edge weights. Relax shorter routes using a min-heap. |

**Run • rooms.cpp**

```cpp
#include <cstddef>
#include <optional>
#include <queue>
#include <vector>

using Graph = std::vector<std::vector<std::size_t>>;
using Distance = std::optional<std::size_t>;

std::vector<Distance> distances(const Graph& g, std::size_t start) {
    std::vector<Distance> d(g.size());
    std::queue<std::size_t> q;
    d.at(start) = 0;
    q.push(start);
    while (!q.empty()) {
        auto u = q.front();
        q.pop();
        for (auto v : g[u]) {
            if (d.at(v)) continue;
            d[v] = *d[u] + 1;
            q.push(v);
        }
    }
    return d;
}

int main() {
    Graph g{{1, 2}, {3}, {3}, {0}, {}};
    return distances(g, 0) == std::vector<Distance>{
        0, 1, 1, 2, std::nullopt} ? 0 : 1;
}
```

The queue visits 0, then 1 and 2, then 3. Vertex 4 is unreachable. Each vertex enters at most once, each reachable edge is examined once. Time is O(V + E).

**Recover a path** • Save a parent at first discovery. Follow parents back from the destination and reverse the result.

### Dynamic programming

Minimize the number of boxes of sizes 1, 3 and 4 that hold exactly six units. Greedy gives 4 + 1 + 1. The optimum is 3 + 3.

**Run • boxes.cpp**

```cpp
#include <algorithm>
#include <array>
#include <cstddef>

int main() {
    constexpr std::array<std::size_t, 3> sizes{1, 3, 4};
    std::array<int, 7> best{};
    for (std::size_t x = 1; x < best.size(); ++x) {
        best[x] = 7;
        for (auto s : sizes) {
            if (s <= x) best[x] = std::min(best[x], 1 + best[x - s]);
        }
    }
    return best == std::array{0, 1, 2, 1, 1, 2, 2} ? 0 : 1;
}
```

`best[0] = 0`. For each feasible final size s, try one box plus `best[x−s]`. Evaluating smaller totals first gives O(kT) time and O(T) space for k sizes and target T.

If size 1 is unavailable, track impossible states. Store the winning final size to reconstruct a solution. Require positive sizes so reconstruction terminates.

### Choosing an algorithm

| Problem | First approach | Check |
|---|---|---|
| Two values sum to a target | Store previously seen values in a hash table | Check before inserting to avoid reusing one index. Use sufficiently wide arithmetic. |
| Largest k values in a stream | Min-heap holding up to k candidates | Handle k = 0 before reading the top. |
| Start of a sorted prefix | Lower bound, then scan while keys match | Empty prefix matches all keys. |
| Repeated subproblems | Memoization or bottom-up dynamic programming | Define a base case and progress toward it. |

## Compilation and linking

| Stage | What happens |
|---|---|
| Preprocess | Handles lines starting with `#`. `#include` pastes in the text of another file. |
| Compile | Translates one source file into an **object file** of machine code. Each file is compiled on its own. |
| Link | Joins object files and libraries into one executable and connects every function call to its definition. |
| Load and run | The operating system copies the executable into memory, sets up a stack, and calls `main`. |

A translation unit is the source after preprocessing. Headers share declarations. Source files usually hold definitions. The linker resolves references across object files and libraries. Linkage determines whether declarations in different scopes or files can denote the same entity.

### Headers and the one definition rule

```cpp
#ifndef PROJECT_SHAPE_H   // the portable traditional form
#define PROJECT_SHAPE_H
// ... contents ...
#endif
```

- Include guards prevent repeated inclusion inside one translation unit.
- An ordinary non-inline function with external linkage that is used generally needs one definition in the program.
- Inline functions and templates can appear in multiple translation units under the one definition rule. Keep tokens and name lookup consistent.
- `inline` permits certain repeated definitions. Optimization decisions remain with the compiler.

### Scope and linkage

```cpp
// helper.cpp
namespace {                      // unnamed namespace: everything inside is file-private
    int call_count = 0;
    void log_call() { ++call_count; }
}

static int legacy_helper();      // older way to do the same for a single name
```

Use an unnamed namespace for implementation details in a source file. Avoid `using namespace` in headers. Forward declarations suffice for many pointer or reference declarations, while storing an object by value requires a complete type.

```cpp
class Engine;                 // forward declaration

class Car {
    Engine* engine_;          // fine: a pointer's size does not depend on Engine
public:
    void attach(Engine& e);   // fine: references and pointers only need the name
};
```

### Libraries and interfaces

| | Static library | Shared (dynamic) library |
|---|---|---|
| File extension | `.a` (Unix), `.lib` (Windows) | `.so` (Linux), `.dylib` (macOS), `.dll` (Windows) |
| Linked | Copied into the executable at build time | Loaded when the program starts or on demand |
| Executable size | Larger | Smaller |
| Deployment | Library code included in the executable | The library must be present on the target machine |
| Updates | Rebuild the executable | Replace with an ABI-compatible library |
| Sharing | Executable code pages may be shared | Library code pages may be shared across different programs |

The ABI includes calling conventions, symbol naming and object layout. Changing a public class layout can force client rebuilds. `extern "C"` selects C language linkage for supported declarations.

```cpp
extern "C" {
    int legacy_compute(int x);     // has a plain C symbol name
}
```

C++20 modules allow explicit exports and imports. Building them requires a compatible compiler and build configuration.

```cpp
// file: math.cppm
export module math;

export int add(int a, int b) { return a + b; }
int helper();                  // not exported: invisible to importers
```

```cpp
// file: main.cpp
import math;

int main() { return add(2, 3); }
```

## Operating systems and persistence

### Process memory

| | Process | Thread |
|---|---|---|
| Memory | Private | Shared with the other threads of the process |
| Creation cost | High | Lower |
| Communication | Pipes, sockets, shared memory | Reading and writing the same variables |
| A crash affects | That process only | The whole process |

| Term | Meaning |
|---|---|
| Virtual address | Process-visible location mapped to physical storage |
| Page | Fixed-size unit of address translation |
| TLB | Cache of recent translations |
| Page fault | The operating system must resolve a memory access or report failure |
| CPU cache | Nearby storage for recently accessed data and instructions |

**Example** • With 4 KiB pages, virtual address `0x12345` has page `0x12` and offset `0x345`. Mapping to frame `0xAB` gives physical address `0xAB345`.

A local vector can have automatic storage while its elements occupy dynamic storage. Both can have good locality. Automatic lifetime does not require a physical stack slot.

### Files and durability

A stream may buffer output. Checking `close` detects some delayed errors. Successful close alone gives no portable guarantee that bytes survive power loss.

```cpp
std::ofstream out{"report.txt"};       // creates or truncates this file
if (!out) return 1;
out << "BOLT 5\n";
out.close();
if (!out) return 2;
```

A temporary file plus platform-appropriate replacement can keep incomplete versions away from readers. Crash durability may also require file and directory synchronization.

### Relational data

A primary key identifies a row. A foreign key connects rows. An index speeds selected reads at a cost in space and updates.

**SQLite example** • Use a fresh database with `PRAGMA foreign_keys = ON;`. Each event has a unique delivery ID.

```sql
CREATE TABLE product (
    id TEXT PRIMARY KEY NOT NULL,
    label TEXT NOT NULL
);
CREATE TABLE event (
    seq INTEGER PRIMARY KEY,
    delivery TEXT UNIQUE NOT NULL,
    product_id TEXT NOT NULL REFERENCES product(id),
    delta INTEGER NOT NULL CHECK (delta BETWEEN -10000 AND 10000 AND delta <> 0)
);
CREATE INDEX event_by_product ON event(product_id, seq);
INSERT INTO product VALUES ('BOLT', 'Bolt'), ('NUT', 'Nut');
INSERT INTO event VALUES (1, 'R1', 'BOLT', 8), (2, 'R2', 'BOLT', -3);
SELECT p.id, COALESCE(SUM(e.delta), 0) AS balance
FROM product AS p LEFT JOIN event AS e ON e.product_id = p.id
GROUP BY p.id ORDER BY p.id;
```

Expected rows are BOLT 5 and NUT 0. `LEFT JOIN` retains products without events. `COALESCE` converts an absent sum to zero.

### Transactions and retries

1. Begin a write transaction with appropriate isolation.
2. Check the request ID. For a retry, compare payloads and return the stored outcome if identical.
3. Validate and apply the update, saving the event and outcome together.
4. Commit before acknowledging. Roll back failed work and retry the whole transaction on retryable conflicts.

A final sum can hide invalid intermediate balances. Validate changes in sequence. A timeout alone cannot tell a client whether the server committed.

### TCP streams

TCP delivers ordered bytes. A read can contain part of one message or several messages. Choose a delimiter or length prefix, bound the buffer and define how to handle incomplete input.

```text
Input chunk       Emit           Keep
"BO"              —              BO
"LT 8\nN"         BOLT 8         N
"UT 2\n"          NUT 2          empty
```

**Check** • Split the same bytes at every possible position. Decoded records must agree. Bound pending output too, so a slow reader cannot cause unlimited growth.

## Concurrency

Build Linux thread examples with `-pthread`. A thread can share memory with other threads. A join waits for completion and makes completed writes visible to the joining thread.

```cpp
#include <iostream>
#include <thread>

void work(int id) { std::cout << "worker " << id << '\n'; }

int main() {
    std::thread t{work, 1};        // starts running immediately
    t.join();                      // wait for it to finish
}
```

Destroying a joinable `std::thread` terminates the program. A joinable `std::jthread` requests stop and joins during destruction. Cancellation requires cooperation.

### Data races and logical races

Conflicting accesses with at least one non-atomic operation and no happens-before ordering can form a data race. A data race gives undefined behavior.

**Logical race** • Locking a read and a later withdrawal separately still lets two callers decide the last item is theirs. Guard the decision and update together.

**Run • reserve.cpp**

```cpp
#include <array>
#include <mutex>
#include <thread>

class Bin {
    mutable std::mutex mutex_;
    int remaining_ = 1;
public:
    bool take_one() {
        std::lock_guard guard{mutex_};
        if (remaining_ == 0) return false;
        --remaining_;
        return true;
    }
    int remaining() const {
        std::lock_guard guard{mutex_};
        return remaining_;
    }
};

int main() {
    Bin bin;
    std::array<int, 2> won{};
    {
        std::jthread a{[&] { won[0] = bin.take_one(); }};
        std::jthread b{[&] { won[1] = bin.take_one(); }};
    }
    return won[0] + won[1] == 1 && bin.remaining() == 0 ? 0 : 1;
}
```

Either thread may win. The sum must be one. Each worker writes a different array element. Leaving the inner scope joins both before the reads.

### Locks and deadlock

| Lock type | Use |
|---|---|
| `std::lock_guard` | The simple case: lock for one scope |
| `std::unique_lock` | Can be unlocked early, moved, and used with condition variables |
| `std::scoped_lock` *(C++17)* | Locks several mutexes at once without deadlocking |
| `std::shared_lock` with `std::shared_mutex` | Many concurrent readers, or one writer |

Acquire multiple distinct mutexes together with `std::scoped_lock` or use a consistent global order. Avoid calling unknown code under a lock. Protect the entire invariant.

### Condition variables and shutdown

A condition variable wakes waiters. The shared predicate determines whether they can proceed. Use the same mutex for checking and changing that state.

**Run • drain.cpp**

```cpp
#include <condition_variable>
#include <mutex>
#include <optional>
#include <queue>
#include <thread>

class Queue {
    std::mutex m;
    std::condition_variable ready;
    std::queue<int> q;
    bool closed{};
public:
    bool push(int x) {
        {
            std::lock_guard lock{m};
            if (closed) return false;
            q.push(x);
        }
        ready.notify_one();
        return true;
    }
    void close() {
        {
            std::lock_guard lock{m};
            closed = true;
        }
        ready.notify_all();
    }
    std::optional<int> pop() {
        std::unique_lock lock{m};
        ready.wait(lock, [&] { return closed || !q.empty(); });
        if (q.empty()) return std::nullopt;
        int x = q.front();
        q.pop();
        return x;
    }
};

int main() {
    Queue q;
    int total{};
    q.push(2);
    q.push(3);
    {
        std::jthread consumer{[&] {
            while (auto x = q.pop()) total += *x;
        }};
        q.close();
    }
    return total == 5 && !q.push(1) && !q.pop() ? 0 : 1;
}
```

- `pop` waits for data or closure. An empty, closed queue signals completion.
- `close` wakes all waiters. Close before joining workers that could be blocked.
- For a bounded queue, producers also wait for space or closure. Wake them after removal and on shutdown.

### Atomics

```cpp
#include <atomic>

std::atomic<int> counter{0};

void increment() {
    for (int i = 0; i < 1'000'000; ++i) ++counter;      // atomic: no data race
}

std::atomic<bool> done{false};
done.store(true);
if (done.load()) { /* ... */ }
```

```cpp
if (counter.load() < limit) ++counter;       // another thread can act between the check and the increment
```

An atomic read followed by an atomic increment still has a gap. Combine them with a compare-and-exchange loop when only one atomic value determines the decision.

```cpp
int expected = counter.load();
while (expected < limit && !counter.compare_exchange_weak(expected, expected + 1)) {
    // on failure, expected is refreshed with the current value; the loop retries
}
```

| Ordering | Reason to use it |
|---|---|
| Sequential consistency | Default, with a single total order for these atomic operations |
| Release and acquire | Publish earlier writes when the acquire observes the release |
| Relaxed | Atomicity for an independent value without publishing other state |

`volatile` supplies no thread synchronization. Prefer a mutex for constraints spanning multiple values.

### Futures and tasks

```cpp
#include <future>

std::future<int> f = std::async(std::launch::async, [] { return expensive_compute(); });

do_other_work();
int result = f.get();        // blocks until ready; rethrows any exception from the task
```

| Tool | Purpose |
|---|---|
| `thread_local` | A separate copy of a variable for each thread |
| `std::call_once`, `static` locals | Thread-safe one-time initialization |
| `std::counting_semaphore`, `std::latch`, `std::barrier` *(C++20)* | Limiting concurrency; waiting for a group of threads |
| Parallel algorithms: `std::sort(std::execution::par, ...)` *(C++17)* | Standard algorithms using several cores |
| Coroutines: `co_await`, `co_yield`, `co_return` *(C++20)* | Functions that can suspend and resume; the basis of asynchronous I/O libraries and generators |

`future::get` obtains the result or rethrows the stored exception. The default `std::async` policy can defer execution. Specify `std::launch::async` if concurrency is required.

## Performance

### Measure before changing code

1. Choose representative data, expected results and a metric.
2. Build optimized with symbols, for example `-O2 -g`. Profile the complete operation.
3. Change one factor. Check equivalent results, repeat trials and retain the raw measurements.

```cpp
#include <chrono>
using namespace std::chrono_literals;

auto timeout = 250ms;                         // std::chrono::milliseconds
std::chrono::seconds s = 2min;                // implicit conversion that loses nothing: 120 s

auto start = std::chrono::steady_clock::now();
do_work();
auto elapsed = std::chrono::steady_clock::now() - start;
auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(elapsed).count();
```

Prefer `steady_clock` for elapsed time. Keep results observable so the compiler cannot discard the work. Separate setup, timed work and verification.

### Locality and allocation

```cpp
for (int r = 0; r < rows; ++r)          // fast: consecutive addresses
    for (int c = 0; c < cols; ++c)
        sum += grid[r * cols + c];

for (int c = 0; c < cols; ++c)          // slow on large grids: jumps a whole row each step
    for (int r = 0; r < rows; ++r)
        sum += grid[r * cols + c];
```

Contiguous traversal helps caches and prefetching. An array of structures keeps fields together. A structure of arrays packs a single hot field densely.

```cpp
struct Particle { double x, y, z; double mass; std::string name; /* ... */ };
std::vector<Particle> particles;        // array of structs: a loop over x drags everything else along

struct Particles {                      // struct of arrays: a loop over x touches only x
    std::vector<double> x, y, z, mass;
};
```

- Reserve once when a useful size estimate is available. Repeatedly reserving exactly one more slot can force quadratic relocation.
- Avoid accidental copies of large objects in loops.
- False sharing occurs when separate writes contend on the same cache line. Measure before padding data.

### Interpreting results

**Amdahl’s law** • If 40% of runtime becomes four times faster, total time becomes 0.60 + 0.40/4 = 0.70 of baseline. Overall speedup is about 1.43×.

**Latency** • Samples 2, 2, 3, 3, 50 ms have mean 12 ms and median 3 ms. Neither captures the 50 ms stall. Collect enough samples before reporting tail percentiles.

## Build, debug and review

| Purpose | GCC and Clang | MSVC |
|---|---|---|
| Language standard | `-std=c++20` | `/std:c++20` |
| Warnings | `-Wall -Wextra -Wpedantic` | `/W4` |
| Extra diagnostics | `-Wshadow -Wconversion -Wnon-virtual-dtor` | `/permissive-` for stricter conformance |
| Warnings as errors | `-Werror` | `/WX` |
| Debug information | `-g` | `/Zi` |
| Optimized build | `-O2 -DNDEBUG` | `/O2 /DNDEBUG` |

### Debugger commands

| Action | GDB | LLDB |
|---|---|---|
| Start | `gdb ./app` | `lldb ./app` |
| Set a breakpoint | `break file.cpp:42` or `break func` | `b file.cpp:42` |
| Run | `run` | `run` |
| Step over / into / out | `next` / `step` / `finish` | `next` / `step` / `finish` |
| Continue | `continue` | `continue` |
| Print a value | `print x` | `p x` |
| Show the call stack | `backtrace` | `bt` |
| Break when a variable changes | `watch x` | `watchpoint set variable x` |

Start from the smallest failing input. Compare the actual state with your prediction. Find the first divergence, fix it and retain that input as a test.

**First session** • Build with debug symbols. In GDB use `break main`, `run`, `next` and `print name` after the variable exists. For a crash start with `backtrace`.

### Runtime diagnostics

| Sanitizer | Flag | Finds | Slowdown |
|---|---|---|---|
| AddressSanitizer | `-fsanitize=address` | Out-of-bounds access, use after free, double free, leaks | about 2× |
| UndefinedBehaviorSanitizer | `-fsanitize=undefined` | Signed overflow, bad shifts, null dereference, misaligned access | small |
| ThreadSanitizer | `-fsanitize=thread` | Data races | 5 to 15× |
| MemorySanitizer (Clang) | `-fsanitize=memory` | Reads of uninitialized memory | about 3× |

```bash
g++ -std=c++20 -g -O1 -fno-omit-frame-pointer -fsanitize=address,undefined app.cpp -o checked
g++ -std=c++20 -g -O1 -pthread -fsanitize=thread app.cpp -o race_check
```

Run the builds separately. Diagnostics cover executed paths and supported checks. A clean run does not establish correctness. Leak detection varies by platform.

### Version control

```bash
git init                         # once for a new project
git status
git switch -c fix/input-limit
git diff
git add parser.cpp tests.cpp     # substitute the files you changed
git diff --cached
git commit -m "Reject an oversized record before updating stock"
```

| Activity | Practical default |
|---|---|
| Format and analyze | `clang-format` for style, `clang-tidy` for selected diagnostics |
| Dependencies | Record versions and build options in a manifest or lockfile |
| Review | State the violated rule, smallest reproducer and proof of the fix |
| CI | Clean checkout, Debug and Release builds, tests, separate sanitizer jobs |
| Regression search | `git bisect` between known good and bad revisions using a reliable test |

### Failure checklist

| Symptom | Smallest useful observation | Repair and regression |
|---|---|---|
| Reverse loop freezes | Inspect an unsigned index immediately after zero | Use a reverse range and test an empty sequence |
| Empty file prompts forever | Inspect EOF before clearing flags | Exit on EOF, test redirected empty input |
| Copy changes original | Draw both ownership paths | Choose explicit sharing or independent values and mutate the copy |
| Output differs by machine | Compare sizeof, byte order and format version | Encode fields explicitly and test golden bytes |
| Test passes only in Debug | Look for work hidden inside assert | Move effects outside assertions, rerun Release |
| Program fails only under load | Trace shared state and lock ownership | Establish synchronization and verify allowed histories |
| Service hangs on shutdown | Identify each wait predicate and who wakes it | Include closure in predicates, test idle and full shutdown |
| Report changes across runs | Inspect iteration order and tie handling | Add deterministic ordering and compare complete output |
| Link succeeds locally only | Build from empty output directory | Declare missing dependencies and test a fresh build |
| Optimization changes totals | Compare the first mismatching prefix | Inspect overflow, lifetime, floating order and data races before blaming the compiler |

## Complete example · Tested command-line importer

Save these five files in one directory. The library reads streams, the executable connects the terminal, and tests supply in-memory inputs.

| Contract | Rule |
|---|---|
| Record | 1–12 uppercase ASCII letters, one space, decimal integer with optional minus |
| Balance | Starts at zero per ID. Reject zero changes and results outside 0–10,000. |
| Rejection | Preserve state, report the line number and continue. A failed initial withdrawal creates no product. |
| Output | Sorted IDs, including products that returned to zero |
| Exit code | 0 success, 1 rejected records, 2 I/O or caught runtime failure |

Assumes an ASCII-compatible system and local input that fits memory. Each run starts empty. A trailing carriage return is stripped to accept CRLF.

### stock.hpp

```cpp
#ifndef STOCK_HPP
#define STOCK_HPP
#include <iosfwd>

namespace stock {
int run(std::istream& input, std::ostream& report, std::ostream& errors);
}
#endif
```

### stock.cpp

```cpp
#include "stock.hpp"
#include <algorithm>
#include <charconv>
#include <cstddef>
#include <functional>
#include <istream>
#include <map>
#include <ostream>
#include <string>
#include <string_view>
#include <system_error>

namespace stock {
namespace {
using Inventory = std::map<std::string, int, std::less<>>;
constexpr int capacity = 10'000;

bool apply_record(Inventory& items, std::string_view line) {
    const auto pos = line.find(' ');
    if (pos == line.npos || pos == 0 || pos > 12) return false;
    const auto id = line.substr(0, pos);
    if (!std::ranges::all_of(id, [](char c) { return c >= 'A' && c <= 'Z'; }))
        return false;

    const auto token = line.substr(pos + 1);
    if (token.empty()) return false;
    int delta{};
    const auto end = token.data() + token.size();
    const auto [p, ec] = std::from_chars(token.data(), end, delta);
    if (ec != std::errc{} || p != end || delta == 0) return false;

    auto it = items.find(id);
    const int old = it == items.end() ? 0 : it->second;
    if (delta < -old || delta > capacity - old) return false;
    if (it == items.end()) items.emplace(std::string{id}, delta);
    else it->second += delta;
    return true;
}
}

int run(std::istream& input, std::ostream& report, std::ostream& errors) {
    Inventory items;
    std::string line;
    std::size_t number{};
    bool rejected{};
    while (std::getline(input, line)) {
        ++number;
        if (line.ends_with('\r')) line.pop_back();
        if (!apply_record(items, line)) {
            errors << "invalid line " << number << '\n';
            rejected = true;
        }
    }
    if (input.bad() || !input.eof()) return 2;
    for (const auto& [id, n] : items) report << id << ' ' << n << '\n';
    report.flush();
    errors.flush();
    if (!report || !errors) return 2;
    return rejected ? 1 : 0;
}
}
```

### main.cpp

```cpp
#include "stock.hpp"
#include <exception>
#include <iostream>

int main() {
    try {
        return stock::run(std::cin, std::cout, std::cerr);
    } catch (const std::exception& e) {
        std::cerr << e.what() << '\n';
        return 2;
    }
}
```

### tests.cpp

```cpp
#include "stock.hpp"
#include <iostream>
#include <sstream>
#include <string>

bool check(std::string input, int code, std::string out, std::string err) {
    std::istringstream in{input};
    std::ostringstream report, errors;
    const int actual = stock::run(in, report, errors);
    if (actual == code && report.str() == out && errors.str() == err)
        return true;
    std::cerr << "Failed input [" << input << "] status " << actual
              << " report [" << report.str() << "] errors ["
              << errors.str() << "]\n";
    return false;
}

int main() {
    if (!check("", 0, "", "")) return 1;
    if (!check("BOLT 8\nBOLT -3\nNUT -1\nBOLT 4x\nNUT 10\nBOLT -5\n",
               1, "BOLT 0\nNUT 10\n", "invalid line 3\ninvalid line 4\n"))
        return 2;
    if (!check("Z 10000\r\nZ 1\nZ -10000", 1, "Z 0\n", "invalid line 2\n"))
        return 3;
    if (!check("A -2147483648\nA 2147483647\nA 0\n", 1, "",
               "invalid line 1\ninvalid line 2\ninvalid line 3\n")) return 4;
    if (!check("a 1\nA +1\nA  1\n\nA 003", 1, "A 3\n",
               "invalid line 1\ninvalid line 2\ninvalid line 3\ninvalid line 4\n"))
        return 5;
    std::istringstream bad;
    bad.setstate(std::ios::badbit);
    std::ostringstream out, err;
    if (stock::run(bad, out, err) != 2) return 6;
}
```

### CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.20)
project(Stockroom LANGUAGES CXX)
set(CMAKE_CXX_EXTENSIONS OFF)
add_library(stock_core STATIC stock.cpp)
target_compile_features(stock_core PUBLIC cxx_std_20)
target_include_directories(stock_core PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
add_executable(stock main.cpp)
target_link_libraries(stock PRIVATE stock_core)
include(CTest)
if(BUILD_TESTING)
    add_executable(stock_tests tests.cpp)
    target_link_libraries(stock_tests PRIVATE stock_core)
    add_test(NAME stock_contract COMMAND stock_tests)
endif()
install(TARGETS stock RUNTIME DESTINATION bin)
```

### Build directly with GCC

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -g stock.cpp tests.cpp -o stock_tests
./stock_tests
g++ -std=c++20 -Wall -Wextra -Wpedantic -g stock.cpp main.cpp -o stock
printf 'BOLT 8\nBOLT -3\n' | ./stock
```

The test executable is silent on success. The example command prints `BOLT 5`.

### Build with CMake

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build --prefix stage
```

For a multi-configuration generator, select `--config Debug` for building and installing and `-C Debug` for CTest. Repeat in Release. The checks stay active with `NDEBUG`.

### Three maintenance exercises

| Change | Test or answer |
|---|---|
| Verify the 12-letter boundary | Accept `ABCDEFGHIJKL 1` and reject `ABCDEFGHIJKLM 1` |
| Replace `find` with indexing | `A -1` exposes unwanted insertion if the missing key is created before validation |
| Process records concurrently | Parse in parallel, commit in input order. Reversing `A -1` and `A 1` changes the result. |

## Language versions at a glance

| Standard | Features you should know |
|---|---|
| **C++11** | `auto`, range-based `for`, lambdas, move semantics and rvalue references, smart pointers, `nullptr`, `constexpr`, `enum class`, `override` and `final`, uniform initialization, variadic templates, `std::thread`, `std::array`, `unordered_map`, `static_assert`, `noexcept` |
| **C++14** | Generic lambdas, `std::make_unique`, lambda init captures, return type deduction, digit separators, binary literals, relaxed `constexpr` |
| **C++17** | Structured bindings, `if` with initializer, `std::optional`, `std::variant`, `std::string_view`, `std::filesystem`, class template argument deduction, `if constexpr`, fold expressions, `inline` variables, guaranteed copy elision, `[[nodiscard]]`, parallel algorithms, `std::scoped_lock` |
| **C++20** | Concepts, ranges, `<=>`, modules, coroutines, `std::format`, `std::span`, `std::jthread`, designated initializers, `consteval` and `constinit`, `<bit>`, `std::ssize`, `contains`, `starts_with`, required two's complement |
| **C++23** | `std::expected`, `std::print`, `import std`, deducing `this`, `std::flat_map`, `std::mdspan`, more range views (`zip`, `enumerate`) and `ranges::to`, `std::byteswap`, `std::to_underlying`, `string::contains`, `std::generator` |