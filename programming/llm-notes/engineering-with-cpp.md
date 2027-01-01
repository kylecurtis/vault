# Engineering with C++ • From first program to production

> [!info]
> Generated with ChatGPT Astra 6.3 (Medium)
>
> **A project course, computer science text and engineering field guide in one volume**  
> C++20 core · optional C++23 · independent study or team workshops

A mechanic asks whether the workshop has enough bearings for a repair. There were eight yesterday. Someone used three. A delivery file says another ten arrived, but the file appears twice. How many can you promise?

The arithmetic is easy. The engineering starts when the answer depends on whether two records describe the same delivery, whether a write survived a crash, and whether another mechanic can reserve the last box while you read the count. Over this course you will build **Stockroom**, a small inventory system, and keep revising your answer. You will also build independent programs so that you can tell whether the ideas transfer.

**Your first goal** is a working program today. Your graduation task is to change a system you did not design, preserve its contracts and supply evidence that another engineer can reproduce. Reading the whole book is neither necessary for the first goal nor sufficient for the second.

## How to use this book

1. Start each part with the studio. Predict the result on paper. Try the task before consulting the worked code. Save an attempt even when it fails.
2. Read the chapters you need. The chapter links below are also a field guide. On your first pass skip side trips into machine details until you have a running program. A chapter can introduce vocabulary developed more fully later.
3. Keep one Git repository. Put independent experiments in `labs/` and the evolving application in `stockroom/`. Tag each passed milestone. Keep a log with prediction, actual result, smallest counterexample, cause, correction and regression test.
4. Return the following day. Recreate the central function without copying. A week later change a requirement. A month later apply it to a different domain. Look up syntax freely. Explain the reasoning in your own words.
5. When stuck, shrink the input, read the first diagnostic, and compare one intermediate value with your trace. Ask for a hint before a solution. If a person or assistant writes code for you, review it, test it and rebuild the idea unaided.

**Reading routes** • New programmers should follow the studios in order. Experienced programmers should attempt each exit task first and study the chapters for any missed requirement. A study partner can hold the answer section back, critique a patch and supply one unexpected input. Solo learners can freeze an earlier version for a week and review the diff cold.

**Example conventions** • A block labelled **Run** is a standalone source file. Named files in the reference project belong together. Other code blocks are local excerpts, alternatives, shell commands, or diagnostic specimens. Some show several conflicting choices side by side. `// error` marks intended rejection. `// UB` describes undefined behavior. Analyze those lines on paper. No particular output is evidence that undefined behavior is safe. Unless stated otherwise, examples assume hosted C++20, eight-bit bytes, an ASCII-compatible execution encoding, a 32-bit `int`, ordinary IEEE binary32 and binary64 floating point, and valid inputs within the stated domain. Machine diagrams are models of common implementations. Verify target-specific details on your platform.

**What kind of claim is this?** A language guarantee travels with conforming implementations. An implementation-defined choice, such as the signedness of plain `char`, is documented by the implementation. An unspecified choice, such as which of two ordinary function arguments is evaluated first, need not be documented. Undefined behavior removes the standard's behavioral requirements for that execution. A team convention such as one type per file is a decision you can revisit. Label each claim in your notes.

### Your first seven study sessions

| Session | Work with the book open | Finish with the book closed |
|---|---|---|
| 1 | Build first.cpp and change the two quantities | Explain what happens after the compiler succeeds |
| 2 | Trace four requests and inspect them in the debugger | Write a test for an exact boundary |
| 3 | Study variables, conditionals and functions | Extract the decision into a function and call it twice |
| 4 | Process the five changes in Part 2 | Draw a trace with one row per iteration |
| 5 | Read the vector and integer sections selectively | Explain why the order of checking and adding matters |
| 6 | Run the parser from Part 3 on redirected input | Distinguish an empty line, EOF and a malformed number |
| 7 | Combine the parser with the balance rule | Rebuild from a fresh directory and demonstrate three failures |

Repeat a session whenever the last column requires copying. A session can take several sittings. For the rest of the course, alternate implementation days with review days. Use the last session of each part to revisit an older defect and demonstrate its regression test.

**How to read unfamiliar syntax.** In the first program, start with the lines inside main and say aloud what changes. When you meet a library type in angle brackets, read it from the outside in. A vector of integers owns a sequence, and an optional integer has either one value or no value. Learn to use these abstractions before implementing them. Defer template mechanics to Part 6.

## Course map

Follow a part link for the lesson, or select an individual reference chapter. Use your viewer's outline for smaller topics.

**[01 · Write, run and debug your first program](#p1)**  
[Setting Up and Your First Program](#c3) · [Variables and Initialization](#c4) · [Control Flow](#c12) · [Functions](#c13)

**[02 · Reason about loops, numbers and machine representation](#p2)**  
[Arrays, Vectors, and Spans](#c21) · [How a Computer Runs Your Program](#c2) · [Integers](#c5) · [Floating-Point Numbers](#c6) · [Characters, Booleans, and Text Encoding](#c7) · [Type Conversions and Casts](#c8) · [Constants and Compile-Time Evaluation](#c9) · [Type Deduction and Aliases](#c10) · [Operators and Expressions](#c11)

**[03 · Parse input and handle failures](#p3)**  
[Strings](#c22) · [Vocabulary Types](#c38) · [Input, Output, and Formatting](#c39) · [Error Handling](#c40)

**[04 · Design types that preserve their invariants](#p4)**  
[Enumerations, Aggregates, and Unions](#c29) · [Classes and Objects](#c23) · [Operator Overloading](#c27) · [Scope, Lifetime, and Linkage](#c14) · [The Compilation Model](#c15)

**[05 · Understand storage, lifetime and ownership](#p5)**  
[Memory: The Process Address Space](#c16) · [Pointers](#c17) · [References](#c18) · [Dynamic Memory](#c19) · [Undefined Behavior](#c20) · [RAII and Resource Management](#c24) · [Smart Pointers and Ownership](#c32) · [Copy Semantics](#c25) · [Move Semantics](#c26) · [Object Layout](#c28)

**[06 · Build reusable components and ordered reports](#p6)**  
[Standard Library Containers](#c35) · [Iterators](#c36) · [Lambdas and Callable Objects](#c34) · [Algorithms and Ranges](#c37) · [Templates and Generic Programming](#c33) · [Inheritance and Polymorphism](#c30) · [Object-Oriented Design in Practice](#c31) · [Idioms and Design Patterns](#c44)

**[07 · Analyze algorithms and data structures](#p7)**  
[Counting work](#counting-work) · [Binary search](#binary-search-from-a-proof) · [Graphs](#graphs-and-shortest-paths) · [Dynamic programming](#dynamic-programming-and-counterexamples)


**[08 · Connect processes, streams and persistent data](#p8)**  
[Handles](#streams-handles-and-failure-boundaries) · [Databases](#relational-thinking-and-transactions) · [Networking](#networking-as-another-stream)


**[09 · Build, test and maintain Stockroom](#p9)**  
[Tooling and Professional Workflow](#c43)

**[10 · Coordinate concurrent work](#p10)**  
[Concurrency](#c41)

**[11 · Measure and improve performance](#p11)**  
[Performance and the Machine](#c42)

**[12 · Deliver a professional capstone](#p12)**  
[C++ Standards at a Glance](#c45) · [Interview Preparation](#c46)

**[Worked answers, assessment and reference desk](#answers)**

## The Stockroom contract

Keep this page open as requirements evolve. You can build the first four stages without knowing the later vocabulary.

| Stage | Change | What must remain true |
|---|---|---|
| 01 | Calculate one remaining quantity | No negative result is accepted |
| 02 | Process a sequence of changes | A rejected change leaves stock unchanged |
| 03 | Import text | Reject a malformed line in full and identify its position |
| 04 | Introduce a domain type | Every public operation preserves the bounds |
| 05 | Choose storage and ownership | No borrowed object outlives its owner |
| 06 | Support multiple products | Different product IDs have independent balances |
| 07 | Search and plan restocking | Results have a documented deterministic order |
| 08 | Replay a file | The same ordered events reproduce the same state |
| 09 | Ship a tested command-line tool | A clean build reproduces the tests |
| 10 | Handle simultaneous requests | Accepted changes have a valid sequential explanation |
| 11 | Improve throughput | Output and error behavior stay equivalent |
| 12 | Hand the project to another engineer | They can build, change and recover it using your notes |

**Shared fixtures.** A balance starts at zero. Capacity is 10,000 per product. A change must be nonzero. For the single-product version, read one base-ten integer per line. For multiple products use an uppercase ASCII ID of 1–12 letters, one space, then an optional minus sign and decimal digits. No plus signs or extra whitespace. Leading zeros are allowed. Accept LF and CRLF line endings. Reject bad records individually, continue, print a line number for each rejection and return a nonzero status if any failed. Report products in ascending ID order. Create a product only on its first successful receipt. Retain products that return to zero.

```text
BOLT 8
BOLT -3
NUT -1
BOLT 4x
NUT 10
BOLT -5
```

The final report is `BOLT 0` followed by `NUT 10` on separate lines. Errors identify lines 3 and 4. Replaying a file means starting from empty. Importing the same file twice into a live system is a different operation. Save that distinction for the final design review.



<a id="p1"></a>

## Part 01 · Write, run and debug your first program

### First session • Make a decision executable

A program is a precise set of instructions. Its source file is plain text. A compiler translates it and a linker connects the pieces into an executable. Create an empty folder and save the following as `first.cpp`. Make sure your editor has not appended `.txt`. See [setup](#c3) for installation and the smallest possible program.

**Run • first.cpp**

```cpp
#include <iostream>

int main() {
    int on_hand{8};
    int requested{3};
    if (requested <= 0 || requested > on_hand) {
        std::cout << "Rejected\n";
        return 1;
    }
    std::cout << on_hand - requested << " remaining\n";
}
```

Open a terminal in that folder. On Linux with GCC, run these commands one line at a time. On macOS substitute `clang++` for `g++` with a C++20-capable toolchain.

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -g first.cpp -o first
./first
```

On Windows use a Visual Studio Developer PowerShell with the C++ workload.

```powershell
cl /std:c++20 /EHsc /W4 /Zi first.cpp
.\first.exe
```

You should see `5 remaining`. The first command produces the program. The second runs it. If the compiler cannot be found, check your installation and terminal. If the file cannot be found, list the current folder with `ls` or `Get-ChildItem`. If the build fails, do not run yesterday's executable by mistake.

Read from `main`. The braces enclose a block. Each `int` introduces a named whole number. The expression inside `if` asks whether either rejection condition holds. `return` exits the function, so rejected requests never reach the subtraction. A successful run falls off the end of `main` with status zero. The text between quotes is literal and `\n` ends a line.

**Trace before typing.** Keep eight on hand. Predict the branch, displayed text and status for requests 0, 1, 8 and 9. The crucial case is 8. Change `>` to `>=`. Which test detects the broken rule? Restore it. Now remove a semicolon and locate the first useful diagnostic. A compiler often notices a problem one line after the mistake.

**First debugger session.** With GDB installed, run `gdb ./first`, then `break main`, `run`, `next` twice, `print requested`, `print on_hand`, `continue` and `quit`. If your debugger stops on a different line, advance until both initializations have run. In an IDE click the margin beside the `if`, start debugging and inspect the same variables. Write down the first line where a wrong result becomes inevitable.

**First checkpoint in Git.** Install Git if needed. In your new project folder run the following once. Configure your author name and email locally if Git requests them. Stage only the source.

```bash
git init
git add first.cpp
git commit -m "Reject invalid withdrawals before subtracting"
git status
```

An untracked executable is normal. Use a dedicated build folder going forward and add `build/` to `.gitignore`. Change the condition and run `git diff`. Explain the patch before restoring the correct comparison manually.

**Exit task.** Read a request with `if (!(std::cin >> requested)) return 2;` before validation. Distinguish nonnumeric input, an invalid quantity and success. Test all three. Explain why `3x` may still succeed. Part 3 closes that gap. For transfer, calculate seats remaining in a theater with a fixed capacity and a minimum group size of two.

<a id="c3"></a>

### Setting Up and Your First Program

#### Choosing a Toolchain

A **toolchain** is a compiler plus the tools around it. There are three major compilers, and professional code is often built with more than one.

| Platform | Compiler | How to get it |
|---|---|---|
| Linux | GCC (`g++`) or Clang (`clang++`) | Your package manager, for example `sudo apt install g++` |
| macOS | Apple Clang | `xcode-select --install` |
| Windows | MSVC (`cl`) | Visual Studio with the "Desktop development with C++" workload |
| Windows (Linux tools) | GCC or Clang | WSL (Windows Subsystem for Linux) |

For an editor, use Visual Studio Code with the clangd or C/C++ extension, CLion, or Visual Studio. Any of them is fine.

For quick experiments, **Compiler Explorer** (godbolt.org) compiles code in the browser and shows the generated assembly. It is the standard tool for answering "what does the compiler actually do with this?"

#### Hello, World

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, world!\n";
    return 0;
}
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

#### Compiling and Running

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -g hello.cpp -o hello
./hello
```

| Flag | Purpose |
|---|---|
| `-std=c++20` | Selects the language standard. Without it you get the compiler's default, which varies. |
| `-Wall -Wextra` | Turns on the most useful warnings. |
| `-Wpedantic` | Warns about non-standard extensions. |
| `-g` | Adds debug information so a debugger can show your source. |
| `-o hello` | Names the output file. |
| `-O2` | Optimizes. Use for release builds; leave off while debugging. |
| `-Werror` | Turns warnings into errors. Common in professional builds. |

With Clang, replace `g++` with `clang++`. With MSVC the equivalent is `cl /std:c++20 /W4 /EHsc hello.cpp`.

> **Best practice**: Always compile with warnings on, and fix every warning. A C++ warning is very often a real bug.

#### Input, Output, and Comments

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

`std::cin >>` reads from the keyboard into a variable. `//` starts a comment that runs to the end of the line. Write comments that explain *why*, since the code already says *what*.

#### Kinds of Errors

| Kind | When it appears | Example |
|---|---|---|
| Compile error | Compiling | Missing `;`, misspelled name, type mismatch |
| Link error | Linking | `undefined reference to 'foo()'`: declared but never defined |
| Runtime error | Running | Crash, uncaught exception |
| Logic error | Running | The program runs but gives the wrong answer |
| Undefined behavior | Maybe never, maybe in production | Reading past the end of an array |

When the compiler prints many errors, fix the **first** one and recompile. Later errors are often side effects of the first. Each message has the form `file:line:column: error: description`.

#### Practice

- Install a compiler, then build and run Hello World with all the warning flags.
- Remove a semicolon and read the error. Misspell `main` as `mian` and note that the error now comes from the linker.
- Write a program that reads two integers and prints their sum, difference, and product.
- Convert 200 and 255 to binary and hex by hand, then check with a program that uses `0b` and `0x` literals.

<a id="c4"></a>

### Variables and Initialization

#### What a Variable Is

A **variable** is a named piece of memory with a type. The type fixes its size, how its bytes are interpreted, and which operations are allowed.

```cpp
int count = 3;        // 4 bytes, interpreted as a whole number
double price = 9.99;  // 8 bytes, interpreted as a floating-point number
char grade = 'A';     // 1 byte, interpreted as a character
bool done = false;    // true or false
```

C++ is **statically typed**: every variable's type is fixed at compile time and never changes. The compiler uses this to catch mistakes early and to generate fast code.

#### The Fundamental Types

| Category | Types | Typical size |
|---|---|---|
| Boolean | `bool` | 1 byte |
| Character | `char`, `char8_t`, `char16_t`, `char32_t`, `wchar_t` | 1 to 4 bytes |
| Integer | `short`, `int`, `long`, `long long` and their `unsigned` forms | 2 to 8 bytes |
| Floating point | `float`, `double`, `long double` | 4, 8, and 8 to 16 bytes |
| Nothing | `void` | has no values |

Everything else in the language (arrays, classes, pointers, `std::string`) is built from these.

#### Ways to Initialize

C++ has several initialization syntaxes for historical reasons.

```cpp
int a = 5;    // copy initialization
int b(5);     // direct initialization
int c{5};     // brace (list) initialization
int d{};      // value initialization: zero
int e;        // default initialization: NOT initialized for fundamental types
```

Brace initialization refuses **narrowing conversions**, meaning conversions that can lose information:

```cpp
int x = 3.9;     // compiles; x is 3, the fraction is silently dropped
int y{3.9};      // error: narrowing conversion from double to int
```

> **Best practice**: Initialize every variable at the point you declare it. Prefer braces, because they catch narrowing. Declare variables as late as possible, close to first use.

#### Uninitialized Variables

```cpp
int n;                  // holds whatever bytes were already in that memory
std::cout << n;         // UB: reading an indeterminate value
```

A local variable of fundamental type that you do not initialize contains garbage. Reading it is undefined behavior. The program may print a random number, appear to work, or misbehave only in optimized builds.

> **Under the hood**: C++ skips the zeroing because writing memory costs time, and the language does not charge you for work you did not ask for. Global and `static` variables are different: they are zero-initialized before the program starts.

> **Interview**: "What is the value of an uninitialized local `int`?" It is indeterminate, and reading it is undefined behavior. It is *not* guaranteed to be zero.

#### Two Brace Pitfalls

**Containers treat braces as a list of elements.**

```cpp
std::vector<int> a(3, 7);   // three elements: 7 7 7
std::vector<int> b{3, 7};   // two elements:   3 7
```

When a type has a constructor that takes a list, braces pick that constructor. Use parentheses when you mean "count and value".

**Empty parentheses declare a function.**

```cpp
std::string s();    // declares a function named s that returns std::string
std::string t{};    // an empty string
std::string u;      // also an empty string
```

This is nicknamed the *most vexing parse*.

#### Naming

- Names may contain letters, digits, and `_`, and cannot start with a digit.
- Names are case sensitive.
- Avoid names that begin with an underscore followed by a capital letter, or that contain a double underscore. Those are reserved for the compiler and standard library.

This guide uses `snake_case` for variables and functions, `PascalCase` for types, and a trailing underscore for private data members (`size_`). Whatever style your team uses, follow it consistently.

<a id="c12"></a>

### Control Flow

#### `if` and `else`

```cpp
if (score >= 90) {
    grade = 'A';
} else if (score >= 80) {
    grade = 'B';
} else {
    grade = 'C';
}
```

> **Best practice**: Always use braces, even for one-line bodies. An unbraced `if` is a classic source of bugs when someone adds a second line later.

**`if` with an initializer** *(C++17)* declares a variable that exists only inside the `if` and its `else` branches:

```cpp
if (auto it = users.find(id); it != users.end()) {
    use(it->second);
}   // it is no longer visible here
```

This keeps helper variables from leaking into the surrounding scope.

#### `switch`

`switch` selects a branch by comparing an integer or enumeration against constant cases.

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

- Without `break`, execution **falls through** into the next case. Forgetting `break` is a common bug. Mark intentional fallthrough with `[[fallthrough]]` so the compiler and reader know.
- Case labels must be compile-time constants. You cannot switch on strings.
- To declare a variable inside a case, wrap the case body in braces.

> **Best practice**: When switching on an `enum class`, handle every enumerator and omit `default`. The compiler can then warn you when someone adds a new enumerator and forgets to update the switch.

#### Loops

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

#### The Range-Based `for` Loop

To visit every element of a container, use the range-based form. It has no index to get wrong.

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

| Form | Use when |
|---|---|
| `const auto& x` | Reading. The default choice. |
| `auto& x` | Modifying the elements |
| `auto x` | Elements are cheap to copy (`int`, `char`, pointers) or you want a copy |

> **Pitfall**: Do not add or remove elements of a container while a range-based `for` loop is running over it. The loop holds iterators into the container, and changing its size can invalidate them.

When you need an index too, a classic loop is fine. C++23 offers `std::views::enumerate` for the same purpose.

#### `break`, `continue`, and Early Return

```cpp
for (int value : values) {
    if (value < 0) continue;     // skip to the next iteration
    if (value == 0) break;       // leave the loop entirely
    process(value);
}
```

`break` leaves only the innermost loop. To escape nested loops, move them into a function and `return`.

Handling special cases first and returning early keeps the main logic flat and readable:

```cpp
double average(const std::vector<double>& xs) {
    if (xs.empty()) return 0.0;          // guard clause

    double sum = 0.0;
    for (double x : xs) sum += x;
    return sum / static_cast<double>(xs.size());
}
```

`goto` exists. Do not use it; every legitimate use has a cleaner replacement.

#### Practice

- Write FizzBuzz for 1 to 100.
- Write `bool is_prime(int n)` and print the primes below 100.
- Write functions that set, clear, toggle, and test bit *n* of a `std::uint32_t`. Print results in binary with `std::bitset<32>`.
- Count the set bits of an integer three ways: a loop over all bits, the `x &= x - 1` trick, and `std::popcount`.
- Read integers until end of input and print the minimum, maximum, and average. Handle the case of no input.

<a id="c13"></a>

### Functions

#### Defining and Calling

A function is a named block of code with typed inputs and a typed output.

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

#### Declarations and Definitions

A **declaration** tells the compiler that a function exists and what its signature is. A **definition** supplies the body.

```cpp
int add(int a, int b);            // declaration (also called a prototype)

int main() { return add(2, 3); }  // fine: the compiler knows the signature

int add(int a, int b) {           // definition
    return a + b;
}
```

The compiler reads a file top to bottom, so a function must be declared before it is called. This split is what makes header files work: headers hold declarations, source files hold definitions.

#### Passing Arguments

How you pass a parameter decides whether the function gets a copy or the original.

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

Passing by value copies the argument. For an `int` that is free. For a `std::vector` with a million elements it allocates memory and copies a million elements.

**Choosing a parameter type:**

| Intent | Parameter type | Example |
|---|---|---|
| Read a cheap-to-copy value (numbers, pointers, `std::string_view`, `std::span`) | By value | `int n`, `std::string_view s` |
| Read a larger object | `const T&` | `const std::vector<int>& v` |
| Modify the caller's object | `T&` | `std::string& out` |
| Optional object (may be absent) | `T*` or `const T*` | `const Config* cfg` |
| Take ownership of the value and keep it | By value, then `std::move` | `std::string name` |
| Read text | `std::string_view` | `std::string_view name` |
| Read a contiguous sequence | `std::span<const T>` | `std::span<const int> data` |

"Cheap to copy" means roughly two or three machine words or less with no dynamic allocation.

> **Interview**: "What is the difference between passing by value, by reference, and by pointer?" By value copies. A reference is an alias for the caller's object; it cannot be null and cannot be reseated. A pointer holds an address; it can be null and can be changed to point elsewhere. Use `const T&` to avoid copies when reading, `T&` to modify, and a pointer when "no object" is a valid input.

#### Returning Values

Return by value. It is the simple and efficient choice.

```cpp
std::vector<int> make_squares(int n) {
    std::vector<int> result;
    for (int i = 0; i < n; ++i) result.push_back(i * i);
    return result;      // no copy is made
}
```

> **Under the hood**: Compilers construct the returned object directly in the caller's storage, an optimization called **return value optimization (RVO)**. When that is not possible, the object is *moved*, which for a vector means copying three pointers. Returning large objects by value is cheap.

**Do not return a reference or pointer to an automatic local object that dies at return.** The local is destroyed when the function returns, leaving a dangling reference.

```cpp
const std::string& bad() {
    std::string s = "temporary";
    return s;                       // UB when the caller uses it: s no longer exists
}
```

**Returning several values:** return a small struct, and unpack it with structured bindings *(C++17)*.

```cpp
struct MinMax { int min; int max; };

MinMax find_min_max(const std::vector<int>& v) {
    return {*std::min_element(v.begin(), v.end()), *std::max_element(v.begin(), v.end())};
}

auto [lo, hi] = find_min_max(data);
```

A named struct beats `std::pair` and `std::tuple` because `result.min` explains itself and `result.first` does not. Avoid "output parameters" (`void f(int& out)`) when a return value will do.

#### Default Arguments

```cpp
void log(std::string_view msg, int level = 1, bool timestamp = true);

log("started");            // level = 1, timestamp = true
log("failed", 3);          // timestamp = true
```

Defaults go on the rightmost parameters and are written once, in the declaration.

#### Overloading

Several functions may share a name if their parameter lists differ. The compiler picks the best match at compile time.

```cpp
void print(int x);
void print(double x);
void print(const std::string& s);

print(42);        // print(int)
print(3.14);      // print(double)
print("hi");      // print(const std::string&), via an implicit conversion
```

Overload resolution prefers, in order: an exact match, then a promotion (such as `char` to `int`), then a standard conversion (such as `int` to `double`), then a user-defined conversion. If two candidates tie, the call is ambiguous and does not compile.

- You cannot overload on return type alone.
- `nullptr` exists partly for overloading. With `void f(int)` and `void f(char*)`, the old-style `f(NULL)` calls the `int` version or is ambiguous. `f(nullptr)` correctly calls the pointer version.

#### `inline`

`inline` originally hinted that the compiler should paste a function's body at the call site. Modern compilers decide that themselves and ignore the hint.

What `inline` means today: **this function may be defined in more than one source file, as long as all the definitions are identical.** That is what allows a function to be defined in a header. Functions defined inside a class body, templates, and `constexpr` functions are implicitly inline.

#### Attributes Worth Knowing

```cpp
[[nodiscard]] bool save(const Data& d);   // warning if the caller ignores the result
void f([[maybe_unused]] int debug_level); // no unused-parameter warning
[[noreturn]] void fatal(std::string_view msg);
[[deprecated("use save_v2")]] void save_v1();
```

Mark functions `[[nodiscard]]` when ignoring the result is almost certainly a bug: error codes, allocation functions, and pure computations.

#### `main` and Command-Line Arguments

```cpp
#include <iostream>
int main(int argc, char* argv[]) {
    // argc: number of arguments, including the program name
    // argv: the arguments as C strings; argv[0] is the program name
    for (int i = 1; i < argc; ++i) {
        std::cout << argv[i] << '\n';
    }
}
```

#### The Call Stack

In a common machine model a thread uses a stack of call frames. Inlining and tail calls can change the physical picture.

A frame holds:

- the function's local variables
- the return address (where to continue in the caller)
- saved registers, and any arguments that did not fit in registers

```
        higher addresses
     ┌──────────────────────┐
     │ main()   locals      │
     ├──────────────────────┤
     │ parse()  locals      │   main called parse
     ├──────────────────────┤
     │ read()   locals      │   parse called read  ← top of stack
     └──────────────────────┘
        lower addresses (the stack grows downward on mainstream platforms)
```

Many implementations reserve space by adjusting a stack pointer. Optimizers can eliminate frames. A reference to an ordinary local object dangles after its lifetime ends regardless of physical placement.

The stack is small and fixed in size: typically 8 MiB for the main thread on Linux and 1 MiB on Windows. Exhausting it is a **stack overflow**, which crashes the program. The two usual causes:

```cpp
int count_down(int n) { return count_down(n - 1); }   // runaway recursion: no base case

void f() { double big[10'000'000]; }                  // 80 MB local array
```

Put large data on the heap, for example in a `std::vector`.

#### Recursion

A recursive function calls itself. It needs a **base case** that stops the recursion and a step that moves toward it.

```cpp
int factorial(int n) {
    if (n <= 1) return 1;            // base case
    return n * factorial(n - 1);     // recursive step
}
```

Each call uses a stack frame, so recursion depth is limited by stack size. Recursion fits naturally with trees and divide-and-conquer algorithms. For simple linear repetition, a loop is clearer and cannot overflow the stack.

> **Interview**: "What happens when a function is called?" Arguments are placed in registers or on the stack according to the platform's calling convention. The return address is pushed and control jumps to the function. The function reserves a frame for its locals, runs, puts the return value in a register, releases its frame, and jumps back to the return address.

[Course map](#course-map) · [Next studio](#p2)

<a id="p2"></a>

## Part 02 · Reason about loops, numbers and machine representation

### Studio • From a single value to a sequence

A sequence has an order. A vector owns a sequence that can grow. A loop is a way to state one rule for every element. A function gives the rule a name and describes its inputs and result. Here `after` returns the old quantity on failure. Since zero changes are forbidden, an unchanged quantity signals rejection.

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

Trace the balances 8, 5, 5, 5, 7. The third and fourth records are rejected. `int stock{}` starts at zero. The loop copies each small integer into `change`. `const` prevents reassignment to `next`. The digit separator has no numerical effect.

**Reasoning with an invariant.** A statement true before and after every iteration is a loop invariant. Here it is `0 ≤ stock ≤ capacity`. It holds initially. Rejection keeps the previous value. Acceptance means `−stock ≤ delta ≤ capacity − stock`. Add stock across both inequalities to obtain the invariant again. By induction it holds for every finite prefix, including the empty sequence. We check before adding because even evaluating an overflowing signed sum can invalidate the reasoning.

**Test design.** Divide inputs into equivalence classes. At stock 5 choose −6, −5, −4, 0, 9,995 and 9,996. Include the smallest and largest `int`. Never compute `-delta` for an unrestricted signed value. Write a second version with a loop from −20 to 20 for each possible initial balance and compare with a wider arithmetic oracle. On our assumed platform `long long` safely represents each tested sum.

**Exit task.** Report accepted count, rejected count, peak stock and final stock without saving the entire history. Empty input has zero counts and zero peak. For the fixture above expect 3, 2, 8, 7. Then add a rule that a zero change is a successful audit. Identify exactly why the current return type loses information. Design a result with separate quantity and status. In a different domain, track the minimum and maximum of a sequence of temperatures. An empty sequence has no minimum.

<a id="c21"></a>

### Arrays, Vectors, and Spans

#### C-Style Arrays

The language's built-in array is a fixed-size block of elements stored back to back.

```cpp
int scores[5] = {90, 85, 70, 95, 60};
int zeros[100]{};               // all elements zero
scores[0] = 100;                // indexes start at 0
scores[5] = 1;                  // UB: valid indexes are 0 to 4, and nothing checks
```

Built-in arrays have several defects:

- The size must be a compile-time constant.
- There is no bounds checking.
- They cannot be copied or assigned with `=`, or returned from functions.
- They **decay**: when passed to a function, an array silently becomes a pointer to its first element and the size is lost.

```cpp
void process(int arr[]) {            // really means: int* arr
    sizeof(arr);                     // size of a pointer (8), not of the array
}
```

> **Best practice**: Do not use C-style arrays in new code. Use `std::array` when the size is fixed and `std::vector` when it is not. You still need to read them, because older code and C APIs are full of them.

#### `std::array`

`std::array<T, N>` is a fixed-size array that behaves like a proper object. It has no overhead over a built-in array.

```cpp
#include <array>

std::array<int, 5> scores{90, 85, 70, 95, 60};

scores.size();          // 5: it knows its own size
scores[1];              // unchecked access
scores.at(9);           // checked: throws std::out_of_range
auto copy = scores;     // copies all elements
if (copy == scores) {}  // element-wise comparison
```

The elements live directly inside the object, so a local `std::array` lives on the stack.

#### `std::vector`

`std::vector<T>` is a resizable array and the most important container in C++. When you need a collection and have no specific reason to choose something else, use a vector.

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
v.clear();              // remove everything

for (int x : v) { std::cout << x << ' '; }
```

#### How a Vector Works

A vector object is small: three pointers, 24 bytes on a 64-bit system. The elements live in a separate heap buffer.

```
vector object (24 bytes)           heap buffer
┌──────────────────┐               ┌───┬───┬───┬───┬───┬───┐
│ begin            │──────────────▶│ 1 │ 2 │ 3 │   │   │   │
│ end              │──────────┐    └───┴───┴───┴───┴───┴───┘
│ end of capacity  │────────┐ └────────────────▲           ▲
└──────────────────┘        └──────────────────────────────┘
                                   size = 3     capacity = 6
```

- **Size** is the number of elements.
- **Capacity** is how many elements fit in the current buffer.

When you `push_back` and size equals capacity, the vector must **reallocate**:

1. Allocate a larger buffer, typically 1.5 or 2 times the old capacity.
2. Move or copy every element across.
3. Destroy the old elements and free the old buffer.

Because capacity grows geometrically, reallocation happens rarely. Averaged over many calls, `push_back` takes constant time. This is called **amortized O(1)**.

#### Reallocation Invalidates References

After a reallocation, every pointer, reference, and iterator into the vector refers to freed memory.

```cpp
std::vector<int> v{1, 2, 3};
int& first = v[0];
auto it = v.begin();

v.push_back(4);          // may reallocate

first = 99;              // UB if reallocation happened
*it = 99;                // UB if reallocation happened
```

> **Interview**: "When are vector iterators invalidated?" Any operation that reallocates (`push_back`, `insert`, `resize`, `reserve` beyond capacity) invalidates everything. `insert` and `erase` without reallocation invalidate everything at or after the position changed.

#### `reserve` and `resize`

```cpp
std::vector<int> v;
v.reserve(1000);     // capacity becomes at least 1000; size is still 0
v.resize(10);        // size becomes 10; new elements are zero-initialized
```

| Call | Changes size | Changes capacity | Creates elements |
|---|---|---|---|
| `reserve(n)` | No | Yes, if `n` is larger | No |
| `resize(n)` | Yes | If needed | Yes |

> **Best practice**: When you know roughly how many elements are coming, call `reserve` first. It replaces a series of reallocations with a single allocation.

> **Pitfall**: `reserve` does not create elements. Writing `v[0] = 1` after only `reserve` is undefined behavior, because the size is still zero.

#### `push_back` and `emplace_back`

```cpp
std::vector<std::pair<std::string, int>> people;

people.push_back({"Ada", 36});       // builds a pair, then moves it into the vector
people.emplace_back("Grace", 45);    // forwards the arguments and builds the pair in place
```

`emplace_back` passes its arguments to the element's constructor, so it can skip a temporary. When you already have the object, the two are equivalent, and `push_back` states the intent more plainly.

#### Removing Elements

```cpp
v.erase(v.begin() + 2);                // remove one element: O(n), later elements shift left

std::erase(v, 42);                     // remove every 42            (C++20)
std::erase_if(v, [](int x) { return x < 0; });   // remove by predicate (C++20)
```

Before C++20 the same thing was written as the **erase-remove idiom**, which you will see in existing code:

```cpp
v.erase(std::remove(v.begin(), v.end(), 42), v.end());
```

`std::remove` shifts the kept elements to the front and returns the new logical end; `erase` then trims the leftovers.

**Erasing while looping** requires care, because `erase` invalidates the iterator you are holding. It returns the next valid one:

```cpp
for (auto it = v.begin(); it != v.end(); ) {
    if (*it % 2 == 0) it = v.erase(it);   // continue from the element after the erased one
    else ++it;
}
```

For bulk removal, `std::erase_if` is simpler and faster: one pass instead of repeated shifting.

#### Cost Summary

| Operation | Cost |
|---|---|
| Index access `v[i]` | O(1) |
| `push_back`, `pop_back` | Amortized O(1) |
| Insert or erase in the middle or at the front | O(n) |
| Search in unsorted data | O(n) |
| Search in sorted data with binary search | O(log n) |

#### Two Dimensions

```cpp
std::vector<std::vector<int>> grid(rows, std::vector<int>(cols, 0));
grid[r][c] = 1;
```

A vector of vectors is convenient but makes one heap allocation per row and scatters the rows across memory. For performance-sensitive grids, use one flat vector and compute the index:

```cpp
std::vector<int> flat(rows * cols);
flat[r * cols + c] = 1;            // row-major layout: contiguous and cache-friendly
```

#### `std::vector<bool>`

`std::vector<bool>` is a special case that packs each value into a single bit. As a result `v[i]` does not return a real `bool&`, which breaks generic code in surprising ways. If that bites you, use `std::vector<char>` or `std::bitset`.

#### `std::span` *(C++20)*

`std::span<T>` is a **non-owning view** of a contiguous run of elements: a pointer and a length in one small object. It replaces the old pattern of passing a pointer and a size as two separate arguments.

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

A span does not keep its data alive. If the underlying container is destroyed or reallocates, the span dangles.

<a id="c2"></a>

### How a Computer Runs Your Program

C++ gives you direct control over the machine. That control only makes sense if you have a mental model of the machine, so start here.

#### Bits and Bytes

A **bit** is a single 0 or 1. A **byte** is 8 bits, which gives 2⁸ = 256 possible patterns. Everything a computer stores (numbers, text, images, your program) is bytes.

| Unit | Size |
|---|---|
| 1 byte | 8 bits |
| 1 KiB (kibibyte) | 1,024 bytes |
| 1 MiB | 1,024 KiB |
| 1 GiB | 1,024 MiB |

With *n* bits you can represent 2ⁿ distinct values. That single fact explains every numeric limit in this guide.

| Bits | Distinct values |
|---|---|
| 8 | 256 |
| 16 | 65,536 |
| 32 | 4,294,967,296 (about 4.29 billion) |
| 64 | 18,446,744,073,709,551,616 (about 1.8 × 10¹⁹) |

#### Binary and Hexadecimal

Decimal is base 10: each digit position is worth ten times the one to its right. **Binary** is base 2: each position is worth twice the one to its right.

```
place value:  128   64   32   16    8    4    2    1
bits:           0    0    1    0    1    0    1    0

                         32      +  8      +  2      = 42
```

Binary is long, so programmers use **hexadecimal** (base 16) as shorthand. One hex digit is exactly four bits, so one byte is exactly two hex digits.

| Decimal | Binary | Hex | | Decimal | Binary | Hex |
|---|---|---|---|---|---|---|
| 0 | 0000 | 0 | | 8 | 1000 | 8 |
| 1 | 0001 | 1 | | 9 | 1001 | 9 |
| 2 | 0010 | 2 | | 10 | 1010 | A |
| 3 | 0011 | 3 | | 11 | 1011 | B |
| 4 | 0100 | 4 | | 12 | 1100 | C |
| 5 | 0101 | 5 | | 13 | 1101 | D |
| 6 | 0110 | 6 | | 14 | 1110 | E |
| 7 | 0111 | 7 | | 15 | 1111 | F |

So `0010 1010` in binary is `2A` in hex. C++ lets you write the same number three ways:

```cpp
int a = 42;          // decimal
int b = 0x2A;        // hexadecimal (prefix 0x)
int c = 0b0010'1010; // binary (prefix 0b); ' is a digit separator
```

You will see hex constantly: memory addresses (`0x7ffd4c3a1b20`), bit masks (`0xFF`), colors (`0xFF8800`), and debugger output.

#### Memory and Addresses

Think of RAM as one long row of numbered boxes. Each box holds one byte, and its number is its **address**.

```
address:   1000   1001   1002   1003   1004   1005  ...
         ┌──────┬──────┬──────┬──────┬──────┬──────┐
value:   │ 0x2A │ 0x00 │ 0x00 │ 0x00 │ 0x41 │ 0x7F │
         └──────┴──────┴──────┴──────┴──────┴──────┘
```

A value larger than one byte occupies several consecutive boxes. A typical `int` takes four.

Bytes have no meaning on their own. The byte `0x41` is the number 65, or the letter `'A'`, or part of an image, depending on how the program reads it. In C++ the **type** of a variable tells the compiler how many bytes it occupies and how to interpret them. This is why types matter so much in this language.

On a 64-bit system an address is a 64-bit number. A variable that stores an address is called a **pointer**, and it is 8 bytes wide.

#### The CPU

The CPU executes **machine instructions**: tiny operations such as "load 4 bytes from this address", "add these two numbers", or "jump to that instruction if the result was zero". It repeats one loop billions of times per second: fetch the next instruction, decode it, execute it.

The CPU works on values held in **registers**, a handful of storage slots inside the processor itself. Registers are the fastest storage there is. Everything else is slower, in steps:

| Storage | Typical access time | Typical size |
|---|---|---|
| Register | under 1 ns | a few dozen values |
| L1 cache | about 1 ns | tens of KiB |
| L2 cache | about 4 ns | hundreds of KiB to a few MiB |
| L3 cache | about 10 to 40 ns | several MiB and up |
| Main memory (RAM) | about 100 ns | GiB |
| SSD | about 100,000 ns | hundreds of GiB |

A trip to RAM is around a hundred times slower than a trip to the L1 cache. Much of C++ performance work comes down to keeping the data you need close together so it stays in cache.

#### From Source Code to a Running Process

C++ is a **compiled** language. A program called the compiler translates your source code into machine instructions before the program ever runs. There is no interpreter and no virtual machine at run time, and no garbage collector managing memory for you.

```
main.cpp ─▶ preprocess ─▶ compile ─▶ main.o ─┐
util.cpp ─▶ preprocess ─▶ compile ─▶ util.o ─┼─▶ link ─▶ executable
                           libraries (.a, .so) ─┘
```

| Stage | What happens |
|---|---|
| Preprocess | Handles lines starting with `#`. `#include` pastes in the text of another file. |
| Compile | Translates one source file into an **object file** of machine code. Each file is compiled on its own. |
| Link | Joins object files and libraries into one executable and connects every function call to its definition. |
| Load and run | The operating system copies the executable into memory, sets up a stack, and calls `main`. |

Knowing which stage reported a problem tells you what kind of problem it is. A missing semicolon is a compile error. A function that was declared but never written is a link error.

#### Why C++

The design principle of C++ is **zero overhead**: you do not pay for features you do not use, and the features you do use are as fast as code you could write by hand. In exchange, you are responsible for correctness in ways that other languages handle for you.

This trade is why C++ runs game engines, browsers, databases, operating systems, trading systems, robotics, embedded devices, and the infrastructure underneath machine learning frameworks.

<a id="c5"></a>

### Integers

Integers look simple and cause a large share of real-world bugs. This section goes deep because the details are asked about in interviews and matter in production.

#### The Integer Types and Their Sizes

The C++ standard does **not** fix the sizes of `int`, `long`, and friends. It only guarantees minimums and an ordering.

| Type | Guaranteed minimum | Linux and macOS (64-bit) | Windows (64-bit) |
|---|---|---|---|
| `char` | 8 bits | 8 | 8 |
| `short` | 16 bits | 16 | 16 |
| `int` | 16 bits | 32 | 32 |
| `long` | 32 bits | **64** | **32** |
| `long long` | 64 bits | 64 | 64 |
| pointer | n/a | 64 | 64 |

The standard also guarantees `sizeof(char) == 1` and
`sizeof(short) <= sizeof(int) <= sizeof(long) <= sizeof(long long)`.

The combination of sizes a platform chooses is called its **data model**.

| Data model | `int` | `long` | `long long` | pointer | Used by |
|---|---|---|---|---|---|
| ILP32 | 32 | 32 | 64 | 32 | 32-bit systems |
| LP64 | 32 | 64 | 64 | 64 | 64-bit Linux, macOS, BSD |
| LLP64 | 32 | 32 | 64 | 64 | 64-bit Windows |

> **Pitfall**: `long` is 64 bits on Linux and 32 bits on Windows. Code that stores a large value or a pointer in a `long` works on one and breaks on the other. When the size matters, use a fixed-width type.

Use `sizeof` to ask the compiler for a size in bytes:

```cpp
std::cout << sizeof(int) << ' ' << sizeof(long) << '\n';  // 4 8 on Linux, 4 4 on Windows
```

#### Signed and Unsigned

Every integer type comes in two forms.

- **Signed** (the default): holds negative and positive values.
- **Unsigned**: holds only zero and positive values, reaching twice as high.

For an N-bit integer:

| | Minimum | Maximum |
|---|---|---|
| Unsigned | 0 | 2ᴺ − 1 |
| Signed | −2ᴺ⁻¹ | 2ᴺ⁻¹ − 1 |

| Bits | Signed range | Unsigned range |
|---|---|---|
| 8 | −128 to 127 | 0 to 255 |
| 16 | −32,768 to 32,767 | 0 to 65,535 |
| 32 | −2,147,483,648 to 2,147,483,647 | 0 to 4,294,967,295 |
| 64 | −9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | 0 to 18,446,744,073,709,551,615 |

Worth memorizing: a 32-bit signed `int` tops out at about **2.1 billion**, and a 64-bit signed integer at about **9.2 × 10¹⁸**.

#### Two's Complement

Signed integers are stored in **two's complement**. The top bit has a *negative* place value; every other bit works as usual.

```
8-bit place values:  -128   64   32   16    8    4    2    1

  0000 0101  =  5
  1111 1011  =  -128 + 64 + 32 + 16 + 8 + 2 + 1  =  -5
  0111 1111  =  127   (largest)
  1000 0000  =  -128  (smallest)
  1111 1111  =  -1
```

On a fixed-width bit pattern, invert all bits and add one modulo the width. Negating the minimum signed value in its own signed type would overflow.

Why hardware uses this scheme:

- There is exactly one representation of zero.
- Addition and subtraction use the same circuit for signed and unsigned numbers.
- The top bit doubles as the sign bit.

It also explains the lopsided range. There is one more negative value than positive, so the smallest value has no positive counterpart.

```cpp
int m = std::numeric_limits<int>::min();   // -2147483648
int bad = -m;                              // UB: +2147483648 does not fit in int
```

**How the C++ version affects this.** Before C++20 the standard also allowed two obsolete representations (ones' complement and sign-magnitude), so portable code could only assume a range of −(2ᴺ⁻¹ − 1) to 2ᴺ⁻¹ − 1. **C++20 requires two's complement.** As a result, since C++20:

| Operation | Before C++20 | Since C++20 |
|---|---|---|
| Representation of signed integers | Implementation-defined | Two's complement |
| Converting an out-of-range value to a signed type | Implementation-defined | Wraps modulo 2ᴺ |
| Right-shifting a negative value | Implementation-defined | Arithmetic shift (sign bit is copied) |
| Left-shifting a negative value | Undefined | Defined, provided the shift count is in range |
| **Signed arithmetic overflow** | Undefined | **Still undefined** |

In practice every mainstream compiler already used two's complement; C++20 made it official.

#### Querying Limits

Never hard-code limits. Ask the library.

```cpp
#include <limits>

std::numeric_limits<int>::max();        // 2147483647 where int is 32 bits
std::numeric_limits<int>::min();        // -2147483648
std::numeric_limits<unsigned>::max();   // 4294967295
std::numeric_limits<int>::digits;       // 31: value bits, not counting the sign
```

Older code uses macros from `<climits>` such as `INT_MAX`, `INT_MIN`, `UINT_MAX`, and `LLONG_MAX`. They hold the same values.

#### Overflow

**Overflow** is what happens when a result does not fit in its type. Signed and unsigned behave very differently.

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

> **Under the hood**: Because signed overflow is undefined, the compiler may assume it never happens. It can rewrite `x + 1 > x` as `true`, and it can assume a loop counter never wraps. That enables real optimizations, and it means an overflow bug may behave differently between debug and release builds.

Checking for overflow *after* it happened does not work, because the undefined behavior has already occurred. Check **before**:

```cpp
bool add_overflows(int a, int b) {
    if (b > 0) return a > std::numeric_limits<int>::max() - b;
    return a < std::numeric_limits<int>::min() - b;
}
```

Other defenses:

- Compute in a wider type: `std::int64_t wide = std::int64_t{a} * b;`
- GCC and Clang offer `__builtin_add_overflow` and `__builtin_mul_overflow`.
- Build tests with `-fsanitize=undefined`, which reports signed overflow at run time.
- For a midpoint, use `std::midpoint(a, b)` *(C++20)* or `lo + (hi - lo) / 2`. The naive `(lo + hi) / 2` overflows for large values; this is a famous binary search bug.

#### Fixed-Width Integers

When you need an exact size, use the types from `<cstdint>`.

| Type | Meaning |
|---|---|
| `std::int8_t`, `std::int16_t`, `std::int32_t`, `std::int64_t` | Signed, exactly that many bits |
| `std::uint8_t`, `std::uint16_t`, `std::uint32_t`, `std::uint64_t` | Unsigned, exactly that many bits |
| `std::int_least32_t` and similar | Smallest type with at least that many bits |
| `std::int_fast32_t` and similar | Fastest type with at least that many bits |
| `std::intmax_t`, `std::uintmax_t` | Widest integer types |
| `std::intptr_t`, `std::uintptr_t` | Integers wide enough to hold a pointer |

Use fixed-width types for file formats, network protocols, hardware registers, hashing, and any value whose range you have reasoned about (`std::int64_t` for a byte count or a timestamp).

> **Pitfall**: `std::int8_t` and `std::uint8_t` are usually aliases for character types, so streams print them as characters.
> ```cpp
> std::uint8_t level = 65;
> std::cout << level;        // prints A
> std::cout << +level;       // prints 65: unary + promotes to int
> ```

#### `std::size_t` and `std::ptrdiff_t`

| Type | Signed? | Meaning |
|---|---|---|
| `std::size_t` | Unsigned | The type of `sizeof` and of container sizes. Large enough for the size of any object: 64 bits on 64-bit systems. |
| `std::ptrdiff_t` | Signed | The result of subtracting two pointers. |

Every standard container reports its size as an unsigned `std::size_t`. This causes the most common unsigned bugs in C++.

#### The Trouble with Unsigned

```cpp
std::vector<int> v;                          // empty
for (std::size_t i = 0; i < v.size() - 1; ++i) { /* ... */ }
// v.size() - 1 is 0 - 1, which wraps to 18446744073709551615. The loop runs wild.

for (std::size_t i = v.size() - 1; i >= 0; --i) { /* ... */ }
// i >= 0 is always true for an unsigned type. This loop never ends.
```

Mixing signed and unsigned in one expression converts the signed value to unsigned:

```cpp
int a = -1;
unsigned b = 1;
std::cout << (a < b);    // prints 0: a became 4294967295
```

Ways to stay safe:

```cpp
std::cmp_less(a, b);     // true. Correct mixed comparison (C++20, <utility>)
std::ssize(v);           // size as a signed integer (C++20)
for (auto i = std::ssize(v) - 1; i >= 0; --i) { /* reverse loop, safely */ }
```

> **Best practice**: Use signed integers for arithmetic and quantities, even ones that "can never be negative". Use unsigned types for bit manipulation, for wrap-around arithmetic such as hashing, and where an API requires them. Keep `-Wall -Wextra` on so the compiler flags signed and unsigned comparisons.

#### Integer Literals

```cpp
42          // int
42u         // unsigned int
42L         // long
42LL        // long long
42ULL       // unsigned long long
0x2A        // hexadecimal
0b101010    // binary
052         // OCTAL: a leading zero means base 8. This is 42, not 52.
1'000'000   // digit separators for readability
```

A decimal literal with no suffix takes the first of `int`, `long`, `long long` that can hold it.

```cpp
auto big = 3'000'000'000;                  // too large for int, so long (or long long)
std::int64_t ms = 1000 * 60 * 60 * 24 * 30;    // UB: the multiplication happens in int and overflows
std::int64_t ok = 1000LL * 60 * 60 * 24 * 30;  // correct: computed in 64 bits
```

> **Pitfall**: The type of the variable on the left does not affect how the right side is computed. The expression is evaluated in the types of its operands, and only then converted.

#### Integer Promotion and Arithmetic Conversions

Two rules decide the type in which arithmetic happens.

**Integer promotion.** Ordinary lower-rank integer types promote to `int` when it represents all their values, otherwise to `unsigned int`. Some character types have additional rules.

```cpp
std::uint8_t a = 200, b = 100;
auto sum = a + b;                 // sum is int with value 300, not uint8_t
std::uint8_t wrapped = a + b;     // 300 converted back to 8 bits: 44
```

**Usual arithmetic conversions.** For ordinary arithmetic types in C++20, start with these rules.

1. For floating-point arithmetic use the higher floating rank present, converting any integer operand.
2. Otherwise promote both. With matching signedness use the higher rank.
3. With mixed signs, if unsigned rank is at least the signed rank, use that unsigned type. Otherwise use the signed type if it represents the entire unsigned range, or its unsigned counterpart if it cannot.

> **Interview**: "What does `-1 < 1u` evaluate to?" False. Rule 3 converts −1 to unsigned, giving the maximum unsigned value.

#### Division and Remainder

```cpp
7 / 2      //  3   integer division truncates toward zero
-7 / 2     // -3
7 % 2      //  1   remainder
-7 % 2     // -1   the remainder takes the sign of the left operand
7.0 / 2    //  3.5 one floating-point operand makes it floating-point division
```

For integral division by a nonzero divisor with representable quotient, `(a / b) * b + a % b == a` holds after the usual conversions.

> **Pitfall**: Integer division by zero is undefined behavior and typically crashes. So does `INT_MIN / -1`, because the result does not fit. Also note `n % 2 == 1` is false for negative odd `n`; test `n % 2 != 0` instead.

#### Choosing an Integer Type

| Situation | Use |
|---|---|
| General counting and arithmetic | `int` |
| Value may exceed about 2 billion | `std::int64_t` |
| Sizes and indexes handed to or from the standard library | `std::size_t`, or signed via `std::ssize` |
| Binary formats, protocols, hardware | Fixed-width types |
| Bit masks and flags | Unsigned fixed-width types |
| Raw bytes | `std::byte` or `unsigned char` |

#### Practice

- Print `sizeof` and the `numeric_limits` minimum and maximum for every integer type on your machine.
- Write `-5` in 8-bit two's complement by hand. Verify with `std::bitset<8>(-5)` from `<bitset>`.
- Predict, then check: `std::uint8_t x = 255; x = x + 1;` and `std::int16_t y = 32767; y = y + 1;`. Explain why the second is not undefined behavior even though `y` is signed (hint: promotion, then conversion).
- Write a function that multiplies two `int` values and reports overflow without triggering it.

<a id="c6"></a>

### Floating-Point Numbers

#### The Three Types

| Type | Size | Significant decimal digits | Approximate largest value |
|---|---|---|---|
| `float` | 32 bits | about 7 | 3.4 × 10³⁸ |
| `double` | 64 bits | about 15 to 17 | 1.8 × 10³⁰⁸ |
| `long double` | varies by platform | at least as many as `double` | platform dependent |

`long double` is the least portable type in the language: 80-bit extended precision on x86 Linux, identical to `double` with MSVC and on Apple Silicon, and 128-bit on 64-bit ARM Linux.

> **Best practice**: Use `double` by default. Use `float` when memory or bandwidth dominates (graphics, large arrays, machine learning). Avoid `long double` in portable code.

```cpp
double d = 3.14;      // a literal with a decimal point is a double
float f = 3.14f;      // the f suffix makes it a float
double tiny = 1e-9;   // scientific notation: 1 × 10⁻⁹
```

#### How Floating Point Is Stored

Nearly all hardware follows the **IEEE 754** standard. A number is stored as scientific notation in base 2:

```
value = (-1)^sign × 1.fraction × 2^(exponent - bias)

float  (32 bits):  [ sign: 1 ][ exponent:  8 ][ fraction: 23 ]   bias 127
double (64 bits):  [ sign: 1 ][ exponent: 11 ][ fraction: 52 ]   bias 1023
```

Two consequences follow directly.

**Most decimal fractions cannot be stored exactly.** Just as 1/3 has no finite decimal expansion, 0.1 has no finite binary expansion. The stored value is the nearest representable one.

```cpp
std::cout << (0.1 + 0.2 == 0.3);                          // 0 (false)
std::cout << std::setprecision(17) << 0.1 + 0.2;          // 0.30000000000000004
```

**Precision is relative.** The gaps between representable numbers grow as the numbers grow. A `float` has 24 bits of precision, so above 2²⁴ it can no longer represent every integer.

```cpp
float f = 16'777'217;       // 2^24 + 1
std::cout << std::fixed << f;   // 16777216.000000
```

A `double` represents every integer exactly up to 2⁵³ (about 9 × 10¹⁵).

#### Limits

```cpp
std::numeric_limits<double>::max();      // about 1.8e308: largest finite value
std::numeric_limits<double>::lowest();   // about -1.8e308: most negative value
std::numeric_limits<double>::min();      // about 2.2e-308: smallest POSITIVE normal value
std::numeric_limits<double>::epsilon();  // about 2.2e-16: gap between 1.0 and the next double
```

> **Pitfall**: For floating-point types, `min()` is the smallest positive number, not the most negative one. Use `lowest()` for the most negative. For integer types `min()` and `lowest()` are the same.

#### Special Values

| Value | How it arises | Behavior |
|---|---|---|
| `+inf`, `-inf` | Overflow, or dividing a nonzero value by 0.0 | Compares greater or less than every finite value |
| `NaN` (not a number) | `0.0 / 0.0`, `sqrt(-1.0)`, `inf - inf` | **Not equal to anything, including itself** |
| `-0.0` | Negative underflow | Compares equal to `+0.0` |

```cpp
double nan = std::numeric_limits<double>::quiet_NaN();
nan == nan;          // false
std::isnan(nan);     // true: the correct test (<cmath>)
std::isfinite(nan);  // false: neither NaN nor infinity passes
```

NaN spreads through calculations: any arithmetic involving NaN yields NaN. A NaN in your output means some earlier step went wrong.

#### Comparing Floating-Point Values

Use exact equality for an exact contract. When rounding error is expected, choose finite nonnegative tolerances from domain requirements. This example treats identical infinities as equal and NaNs as unequal. Include `<cmath>` and `<algorithm>`.

```cpp
bool nearly_equal(double a, double b, double rel_tol = 1e-9, double abs_tol = 1e-12) {
    if (a == b) return true;
    if (!std::isfinite(a) || !std::isfinite(b)) return false;
    double diff = std::abs(a - b);
    return diff <= abs_tol || diff <= rel_tol * std::max(std::abs(a), std::abs(b));
}
```

The absolute tolerance handles values near zero, where a relative tolerance alone would be too strict.

#### Rules of Thumb

- **Never store money in floating point.** Use integer cents, or a decimal library.
- Converting a floating-point value to an integer truncates toward zero. If the value does not fit in the integer type, the behavior is undefined. Use `std::round`, `std::floor`, or `std::ceil` when you mean them, and range-check first.
- Adding many small numbers to a large one loses the small ones. Sum from smallest to largest when accuracy matters.
- Floating-point addition is not associative: `(a + b) + c` can differ from `a + (b + c)`. For that reason compilers will not reorder it unless you pass flags such as `-ffast-math`, which trade strict IEEE behavior for speed.
- Do not use a floating-point variable as a loop counter. Accumulated error changes the number of iterations.

> **Interview**: "Why is `0.1 + 0.2 != 0.3`?" Because 0.1, 0.2, and 0.3 are not exactly representable in binary. Each is rounded to the nearest `double`, and the rounded sum differs from the rounded 0.3 in the last bit.

<a id="c7"></a>

### Characters, Booleans, and Text Encoding

#### `bool`

```cpp
bool ready = true;
bool empty = false;
```

Converting to `bool`: zero and null pointers become `false`; everything else becomes `true`. Converting from `bool`: `false` is 0 and `true` is 1.

```cpp
int n = 5;
if (n) { /* runs: any nonzero value is true */ }

std::cout << true;                    // 1
std::cout << std::boolalpha << true;  // true
```

#### `char`

A `char` is a one-byte integer that is usually interpreted as a character. Character literals use single quotes; string literals use double quotes.

```cpp
char c = 'A';
int code = c;                    // 65: the character's numeric code
char next = static_cast<char>(c + 1);   // 'B'
int digit = '7' - '0';           // 7: digit characters are consecutive
```

The mapping from numbers to characters for values 0 to 127 is **ASCII**. A few values are worth remembering:

| Character | Code | | Character | Code |
|---|---|---|---|---|
| `'\0'` (null) | 0 | | `'0'` to `'9'` | 48 to 57 |
| `'\n'` (newline) | 10 | | `'A'` to `'Z'` | 65 to 90 |
| `' '` (space) | 32 | | `'a'` to `'z'` | 97 to 122 |

Upper and lower case letters differ by exactly 32, which is a single bit.

Common escape sequences: `\n` newline, `\t` tab, `\\` backslash, `\'` single quote, `\"` double quote, `\0` null character.

#### Three Distinct `char` Types

`char`, `signed char`, and `unsigned char` are three different types. Whether plain `char` is signed is **implementation-defined**: it is signed on x86 and unsigned on most ARM Linux systems.

```cpp
char c = static_cast<char>(200);
int i = c;    // -56 where char is signed, 200 where it is unsigned
```

> **Best practice**: Use `char` for text only. For small numbers use `std::int8_t` or `std::uint8_t`. For raw bytes use `std::byte` or `unsigned char`.

> **Pitfall**: The classification functions in `<cctype>` (`std::isalpha`, `std::isdigit`, `std::toupper`, and so on) have undefined behavior when given a negative value. Cast first:
> ```cpp
> char up = static_cast<char>(std::toupper(static_cast<unsigned char>(c)));
> ```

#### Unicode and UTF-8

ASCII covers English. **Unicode** assigns a number (a *code point*) to every character in every writing system. **UTF-8** is the dominant way to encode those code points as bytes: ASCII characters take one byte, and all others take two to four.

What this means in C++:

- A `std::string` is a sequence of **bytes**, not characters. `std::string("héllo").size()` is 6 when the text is UTF-8, because `é` takes two bytes.
- Indexing a UTF-8 string by position can land in the middle of a character.
- The standard library has little Unicode support. Real text processing (case conversion across languages, sorting, splitting into visible characters) uses a library such as ICU.

| Type | Intended for | Notes |
|---|---|---|
| `char` | UTF-8 or legacy encodings | What nearly all code uses |
| `char8_t` *(C++20)* | UTF-8 | Distinct type; limited library support |
| `char16_t`, `char32_t` | UTF-16, UTF-32 | Rare outside interop |
| `wchar_t` | Platform wide characters | 16 bits on Windows, 32 bits on Linux. Not portable. |

> **Best practice**: Store text as UTF-8 in `std::string`. Convert at the boundary when an API demands something else, such as the Windows wide-character functions.

<a id="c8"></a>

### Type Conversions and Casts

#### Implicit Conversions

The compiler converts between related types automatically. Some conversions are safe; some lose information without a word.

```cpp
int i = 42;
double d = i;         // safe widening: 42.0
int j = 3.99;         // narrowing: 3, the fraction is discarded
unsigned u = -1;      // narrowing: 4294967295
char c = 1000;        // narrowing: value does not fit
```

Add `-Wconversion` to have GCC and Clang warn on implicit narrowing. Brace initialization rejects it outright.

#### The Named Casts

When you need a conversion, say so explicitly with a named cast. Each one does a specific job, and each is easy to search for.

| Cast | Purpose | Risk |
|---|---|---|
| `static_cast<T>(x)` | Conversions between related types: numeric types, `enum` to integer, `void*` to a typed pointer, up and down a class hierarchy (unchecked) | Low. Your default. |
| `dynamic_cast<T>(x)` | Checked downcast in a polymorphic class hierarchy | Safe, with a run-time cost |
| `const_cast<T>(x)` | Adds or removes `const` | High. Almost always a design smell. |
| `reinterpret_cast<T>(x)` | Reinterprets a pointer or integer as an unrelated type | Very high. Low-level code only. |

```cpp
int total = 7, count = 2;
double avg = static_cast<double>(total) / count;   // 3.5 instead of 3
```

#### C-Style Casts

```cpp
double avg = (double)total / count;   // C-style
double av2 = double(total) / count;   // function-style, same thing
```

A C-style cast tries `const_cast`, `static_cast`, and `reinterpret_cast` in turn and uses the first that compiles. It can silently do something far more dangerous than you intended, and it is hard to find with a text search.

> **Best practice**: Do not use C-style casts in C++. Use `static_cast` for ordinary conversions and treat any other cast as something that needs a comment explaining why.

#### `const_cast` and Undefined Behavior

Removing `const` is only legal when the underlying object was not originally `const`.

```cpp
const int limit = 10;
int* p = const_cast<int*>(&limit);
*p = 20;                             // UB: limit really is const
```

The main legitimate use is calling an old C API that takes a non-const pointer but does not modify the data.

#### Reinterpreting Bits Safely

To view the bytes of one type as another type, do not cast pointers. Use `std::bit_cast` *(C++20)*, or `std::memcpy` before C++20.

```cpp
float f = 1.0f;
auto bits = std::bit_cast<std::uint32_t>(f);   // 0x3F800000
```

Casting a `float*` to a `std::uint32_t*` and reading through it violates the **strict aliasing rule**: accessing an object through a pointer to an unrelated type is undefined behavior. The exceptions are `char`, `unsigned char`, and `std::byte`, which may examine the bytes of any object.

> **Interview**: "Explain the four C++ casts." Give the table above, then add that `static_cast` is checked at compile time, `dynamic_cast` at run time, and that C-style casts are avoided because they can perform any of the others without making the intent visible.

<a id="c9"></a>

### Constants and Compile-Time Evaluation

#### `const`

`const` means "this cannot be modified after initialization".

```cpp
const double tax_rate = 0.08;
tax_rate = 0.09;                 // error: assignment of read-only variable
```

A `const` variable must be initialized. Its value may be computed at run time:

```cpp
const int n = read_user_input();   // fixed after this line, but not known to the compiler
```

> **Best practice**: Make everything `const` that you do not intend to change. It documents intent, prevents accidents, and makes code easier to reason about.

#### `constexpr`

`constexpr` is stronger: the value must be computable **at compile time**.

```cpp
constexpr int max_users = 100;
constexpr int buffer_size = max_users * 4;      // computed by the compiler

int n = read_user_input();
constexpr int bad = n;                          // error: n is not a constant expression
```

Compile-time constants can be used where the language demands one, such as array sizes and template arguments.

A `constexpr` **function** can run at compile time when given constant arguments, and runs normally otherwise:

```cpp
constexpr int square(int x) { return x * x; }

constexpr int a = square(12);   // evaluated by the compiler: 144
int b = square(n);              // evaluated at run time
```

#### `consteval` and `constinit` *(C++20)*

| Keyword | Applies to | Meaning |
|---|---|---|
| `const` | Variables, member functions | Cannot be modified after initialization |
| `constexpr` | Variables, functions | Usable at compile time. Variables are also `const`. |
| `consteval` | Functions | **Must** run at compile time. Called an *immediate function*. |
| `constinit` | Static and thread-local variables | Must be initialized at compile time, but stays **mutable** afterward |

`constinit` exists to guarantee a global is initialized before any code runs, which sidesteps initialization-order bugs.

> **Best practice**: Use `constexpr` for named constants. It replaces `#define` constants entirely: it has a type, obeys scope, and is visible in the debugger.

#### `const` and Pointers

With a pointer there are two things that could be constant: the pointer, and the data it points to. Read the declaration from right to left.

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

`const int*` and `int const*` mean the same thing. What matters is which side of the `*` the `const` is on.

<a id="c10"></a>

### Type Deduction and Aliases

#### `auto`

`auto` asks the compiler to deduce a variable's type from its initializer. The variable is still statically typed.

```cpp
auto count = 10;               // int
auto ratio = 0.5;              // double
auto name = std::string{"x"};  // std::string
auto it = scores.begin();      // std::map<std::string, int>::iterator, without the typing
```

`auto` **drops references and top-level `const`**. Add them back explicitly when you want them:

```cpp
const std::string& ref = get_name();

auto a = ref;          // std::string: a COPY
const auto& b = ref;   // const std::string&: no copy
auto& c = ref;         // const std::string&: const is kept because it is not top-level
```

> **Pitfall**: `auto x = something_returning_a_reference();` makes a copy. In loops and with large objects that is a hidden performance cost. Write `const auto&` when you only need to read.

Two smaller traps:

```cpp
auto s = "hello";          // const char*, not std::string
auto list = {1, 2, 3};     // std::initializer_list<int>, not a vector
```

**When to use `auto`:** when the type is obvious from the right-hand side, when it is long and uninformative (iterators), or when it cannot be named (lambdas). Spell the type out when it tells the reader something they need to know, such as the difference between `int` and `std::int64_t` in arithmetic.

#### `decltype`

`decltype(expr)` gives the declared type of an expression without evaluating it. It appears mostly in generic code.

```cpp
int x = 0;
decltype(x) y = 5;       // int
```

#### Type Aliases

`using` gives an existing type a new name. It does not create a new type.

```cpp
using UserId = std::int64_t;
using ScoreTable = std::unordered_map<std::string, std::vector<int>>;

UserId id = 42;
```

The older spelling is `typedef std::int64_t UserId;`. Prefer `using`: it reads left to right and, unlike `typedef`, it can be a template.

#### Practice

- Print `0.1 + 0.2` with 17 digits of precision. Find a pair of numbers whose sum *is* exact, and explain why.
- Write `nearly_equal` and test it on values near zero, near one, and near 10¹².
- Write a loop that prints each character of a string with its numeric code.
- For each line, say whether it compiles and what the value is: `int a{2.5};`, `int b = 2.5;`, `auto c = 5 / 2;`, `auto d = 5 / 2.0;`, `unsigned e = -3;`.

<a id="c11"></a>

### Operators and Expressions

#### Arithmetic and Assignment

```cpp
int a = 17, b = 5;

a + b;   // 22
a - b;   // 12
a * b;   // 85
a / b;   // 3   (integer division)
a % b;   // 2   (remainder; integers only)

a += 3;  // same as a = a + 3. Also -=, *=, /=, %=
```

#### Increment and Decrement

```cpp
int i = 5;
int x = ++i;   // pre-increment:  i becomes 6, then x gets 6
int y = i++;   // post-increment: y gets 6, then i becomes 7
```

Post-increment has to return the old value, so for class types such as iterators it makes a copy. For built-in types the compiler removes the difference.

> **Best practice**: Write `++i` unless you need the old value.

#### Comparison and Logical Operators

```cpp
a == b;  a != b;  a < b;  a <= b;  a > b;  a >= b;   // each yields a bool

!ready             // NOT
ready && valid     // AND
ready || valid     // OR
```

`&&` and `||` **short-circuit**: the right side is evaluated only if the left side did not already decide the result. This is relied on constantly:

```cpp
if (ptr != nullptr && ptr->is_valid()) { /* safe: second test runs only if ptr is non-null */ }
if (i < v.size() && v[i] == target)   { /* safe: no out-of-range read */ }
```

> **Pitfall**: `=` assigns and `==` compares. `if (x = 5)` assigns 5 to `x` and is always true. Compilers warn about it with `-Wall`.

> **Pitfall**: Comparisons do not chain. `1 < x < 10` parses as `(1 < x) < 10`, which compares a `bool` to 10 and is always true. Write `1 < x && x < 10`.

#### Bitwise Operators

Bitwise operators work on the individual bits of integers. They are essential for flags, hardware registers, compression, hashing, and networking.

| Operator | Name | Example (8-bit) |
|---|---|---|
| `&` | AND | `1100 & 1010` is `1000` |
| `\|` | OR | `1100 \| 1010` is `1110` |
| `^` | XOR | `1100 ^ 1010` is `0110` |
| `~` | NOT | `~1100` is `0011` (in the low four bits) |
| `<<` | Left shift | `0001 << 2` is `0100` |
| `>>` | Right shift | `1000 >> 2` is `0010` |

Shifting left by *n* multiplies by 2ⁿ. Shifting right by *n* divides by 2ⁿ, rounding toward negative infinity.

**Standard idioms for bit *n*:**

```cpp
std::uint32_t flags = 0;
const std::uint32_t mask = 1u << 3;   // a 1 in bit position 3

flags |= mask;                     // set the bit
flags &= ~mask;                    // clear the bit
flags ^= mask;                     // toggle the bit
bool is_set = (flags & mask) != 0; // test the bit
```

**Useful tricks:**

```cpp
bool power_of_two = x != 0 && (x & (x - 1)) == 0;  // exactly one bit set
bool is_odd = (x & 1) != 0;
std::uint32_t low_byte = value & 0xFF;             // extract the lowest 8 bits
std::uint32_t second_byte = (value >> 8) & 0xFF;   // extract the next 8
```

The `<bit>` header *(C++20)* provides fast, readable versions of common operations:

```cpp
std::popcount(0b1011u);        // 3: number of set bits
std::has_single_bit(64u);      // true: is a power of two
std::countl_zero(1u);          // 31: leading zero bits
std::bit_width(5u);            // 3: bits needed to represent the value
```

> **Pitfall**: A negative shift count or one at least the width of the promoted left operand gives undefined behavior. With 32-bit `int` in C++20, `1 << 31` yields the minimum signed value. Use unsigned values for masks. Validate the shift count.

> **Pitfall**: `&` and `&&` are different. `&` is bitwise and always evaluates both sides. `&&` is logical and short-circuits.

#### The Conditional Operator

```cpp
int larger = (a > b) ? a : b;     // if a > b then a, otherwise b
```

Use it for simple value selection. Nested conditional operators are hard to read; use `if` instead.

#### Precedence

Precedence decides how an expression is grouped when there are no parentheses. The highlights, from tightest to loosest:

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

Two traps are worth knowing by heart:

```cpp
if (flags & mask == 0) { }     // parsed as flags & (mask == 0). Wrong.
if ((flags & mask) == 0) { }   // correct

std::cout << a & b;            // error: parsed as (std::cout << a) & b
std::cout << (a & b);          // correct
```

> **Best practice**: When mixing bitwise operators with comparisons, always add parentheses. Nobody is impressed by code that depends on memorized precedence.

#### Order of Evaluation

Precedence controls grouping. It does **not** control the order in which operands are evaluated. In most expressions that order is unspecified.

```cpp
int f();
int g();
int total = f() + g();       // f or g may be called first
print(next_id(), next_id()); // the two calls may happen in either order
```

Modifying a variable twice, or modifying and reading it, without a defined order between them is undefined behavior:

```cpp
i = i++ + ++i;       // UB
arr[i] = i++;        // undefined before C++17
```

C++17 fixed the order for a few operators (assignment evaluates right before left; `<<` and `>>` evaluate left before right), but the rule to live by is simpler.

> **Best practice**: Do not modify a variable more than once in a single expression, and do not rely on the evaluation order of function arguments. Split the expression into separate statements.

Built-in `&&` and `||` sequence the left operand first and may skip the right. The built-in comma operator sequences left before right. The conditional operator evaluates its condition then exactly one alternative.

#### `sizeof`

`sizeof` gives the size of a type or object in bytes, computed at compile time. The result is a `std::size_t`.

```cpp
sizeof(int);          // usually 4
sizeof(double);       // 8
int arr[10];
sizeof(arr);          // 40: the whole array
sizeof(arr) / sizeof(arr[0]);   // 10: element count. Prefer std::size(arr).
```

[Course map](#course-map) · [Next studio](#p3)

<a id="p3"></a>

## Part 03 · Parse input and handle failures

### Studio • Parse the whole record

A parser translates characters into a structured value. Separate the language you accept from the action you perform. A syntactically correct withdrawal can still be impossible. A failed read can also mean the input device stopped working.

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

`string` owns the line. `string_view` borrows it for the duration of the call. `optional<int>` holds either a value or no value. An engaged optional containing zero still passes the test. The asterisk reads the contained value after checking. The two answers from `from_chars` describe where parsing stopped and whether conversion succeeded. Checking both rejects a valid prefix with trailing garbage. The line reader tolerates one trailing carriage return even on a final unterminated line. Document that choice or tighten the grammar.

On a Unix-like shell try `printf '08\n-3\n4x\n0' | ./parse`. Standard output contains 8, −3, 0. Standard error identifies line 3. The exit status is 1. Redirect each stream separately with `>out.txt 2>errors.txt`. On Windows use a text file and run `cmd /c "parse.exe < input.txt"`. Do not assume an ordering between separately captured streams.

**Language exercise.** Draw four states on paper. Start accepts minus into Sign or a digit into Digits. Sign accepts only a digit into Digits. Digits loops on digits. Every other transition goes to Dead, which loops on everything. Only Digits accepts at end. This finite automaton recognizes the spelling. A separate range check handles numbers too large for the target. Adding nested parentheses would require tracking depth, which a fixed number of states cannot do for unlimited nesting.

**Exit task.** Combine the parser and the previous balance function. Route errors to standard error. Pass an empty file, a file without a final newline, blank lines, `+1`, `-0`, `1 2`, `-` and 100 consecutive nines. Separate spelling, numeric range and business-rule failures in your test table. For transfer, write a case-sensitive word frequency tool. Sort by descending count then ascending word. The input `red red blue blue green` must put blue first.

<a id="c22"></a>

### Strings

#### `std::string`

`std::string` owns a resizable sequence of characters. It manages its own memory, much like a `std::vector<char>` with text operations added.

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

#### Searching

```cpp
std::size_t pos = s.find("world");
if (pos != std::string::npos) {     // npos means "not found"
    // found at index pos
}

s.starts_with("Hello");     // C++20
s.ends_with("world");       // C++20
s.contains("lo, w");        // C++23
```

> **Pitfall**: `find` returns `std::string::npos`, the largest `std::size_t`, when nothing is found. Testing `if (s.find(x))` is wrong: it is false only when the match is at position 0. Always compare against `npos`.

#### Converting Between Strings and Numbers

```cpp
std::string a = std::to_string(42);     // "42"
int i = std::stoi("123");               // 123
double d = std::stod("3.14");           // 3.14
```

`std::stoi` and its relatives throw `std::invalid_argument` on bad input and `std::out_of_range` on overflow. They also accept trailing junk: `std::stoi("12abc")` returns 12.

For parsing that must be strict and fast, use `std::from_chars` *(C++17)*. It never throws, never allocates, and ignores locale settings:

```cpp
#include <charconv>

std::string_view text = "1234";
int value{};
auto [ptr, ec] = std::from_chars(text.data(), text.data() + text.size(), value);
bool ok = ec == std::errc{} && ptr == text.data() + text.size();   // parsed, with nothing left over
```

#### Concatenation

```cpp
std::string greeting = "Hello, " + name + "!";   // fine: at least one operand is a std::string

std::string bad = "Hello, " + "world";           // error: cannot add two character arrays
std::string odd = "Hello" + 1;                   // compiles! pointer arithmetic gives "ello"

using namespace std::string_literals;
auto s2 = "Hello, "s + "world";                  // the s suffix makes a std::string literal
```

In a loop, append with `+=`. Writing `s = s + piece` builds a whole new string every iteration.

#### How `std::string` Is Stored

A string object holds a pointer to its characters, a size, and a capacity. Most implementations also use the **small string optimization (SSO)**: short strings are stored inside the string object itself with no heap allocation.

| Standard library | `sizeof(std::string)` | Characters stored inline |
|---|---|---|
| libstdc++ (GCC) | 32 | up to 15 |
| MSVC | 32 | up to 15 |
| libc++ (Clang, Apple) | 24 | up to 22 |

Consequences: short strings are cheap to create and copy; long strings cost a heap allocation and a full copy of the characters whenever they are copied.

#### C Strings

Before `std::string` there was the C convention: a string is an array of `char` ending in a **null terminator**, the character `'\0'`.

```cpp
const char* name = "Ada";       // points at 4 bytes: 'A' 'd' 'a' '\0'
char buffer[16] = "hi";         // a modifiable array holding 'h' 'i' '\0' and zeros
std::strlen(name);              // 3: walks the bytes until it finds '\0'. O(n).
```

- A string literal has type `const char[N]`, lives in read-only memory for the whole program, and must not be modified.
- Comparing two `const char*` with `==` compares **addresses**, not text. C code uses `std::strcmp`.
- Functions such as `strcpy` and `sprintf` write without knowing the size of the destination. They are the historical source of countless buffer-overflow vulnerabilities.

To hand a `std::string` to a C API, use `s.c_str()`, which returns a null-terminated `const char*` that remains valid until the string is modified or destroyed.

#### `std::string_view` *(C++17)*

`std::string_view` is a non-owning view of characters: a pointer and a length. Creating or copying one never allocates.

```cpp
#include <string_view>

bool is_comment(std::string_view line) {     // pass by value
    return line.starts_with("//");
}

std::string s = "// note";
is_comment(s);            // no copy
is_comment("// literal"); // no std::string is constructed
is_comment(std::string_view{s}.substr(3));   // substr on a view is O(1): no copy
```

Passing a literal to a `const std::string&` parameter creates a temporary string. Short-string optimization may avoid an allocation. A view can avoid constructing that string.

> **Best practice**: Take `std::string_view` for read-only string parameters. Return and store `std::string`.

A view does not own its characters, which leads to two hazards:

```cpp
std::string_view dangling() {
    std::string s = "temporary";
    return s;                         // UB when used: s is destroyed, the view dangles
}

std::string_view v = std::string("gone");    // dangles immediately: the temporary dies at the semicolon
```

> **Pitfall**: A `string_view` is not necessarily null-terminated. Passing `view.data()` to a C function that expects a terminator reads past the end. Convert with `std::string{view}.c_str()` when you need a C string.

#### Raw String Literals

A raw string literal takes its characters literally, with no escape processing. Useful for regular expressions, file paths, and embedded JSON or SQL.

```cpp
std::string path = R"(C:\Users\ada\notes.txt)";
std::string json = R"({"name": "Ada", "age": 36})";
```

#### Choosing a String Type

| Need | Use |
|---|---|
| Own and modify text | `std::string` |
| Read-only function parameter | `std::string_view` |
| Class data member | `std::string` (a view member risks dangling) |
| Compile-time constant | `constexpr std::string_view` |
| Calling a C API | `s.c_str()` |

#### Practice

- Push 100 integers into a vector, printing `capacity()` whenever it changes. Work out your library's growth factor.
- Write `bool is_palindrome(std::string_view s)`. Then make it ignore case and punctuation.
- Write `std::vector<std::string> split(std::string_view text, char delimiter)`.
- Remove all negative numbers from a vector three ways: the erase loop, the erase-remove idiom, and `std::erase_if`.
- Write a function that returns a `string_view` of a local string. Run it under AddressSanitizer.

<a id="c38"></a>

### Vocabulary Types

These small library types show up in function signatures everywhere. Knowing them is part of reading modern C++.

#### `std::pair` and `std::tuple`

```cpp
std::pair<std::string, int> entry{"Ada", 36};
entry.first; entry.second;

std::tuple<int, double, std::string> record{1, 2.5, "x"};
std::get<0>(record);                       // 1
auto [id, score, label] = record;          // structured bindings
```

Prefer a small struct with named members for anything that appears in a public interface.

#### `std::optional` *(C++17)*

`std::optional<T>` holds either a `T` or nothing. It is the standard way to say "this may have no value" without resorting to magic numbers such as −1 or to null pointers.

```cpp
#include <optional>

std::optional<int> find_index(const std::vector<std::string>& names, std::string_view target) {
    for (std::size_t i = 0; i < names.size(); ++i) {
        if (names[i] == target) return static_cast<int>(i);
    }
    return std::nullopt;                   // "no value"
}

if (auto idx = find_index(names, "Ada")) {     // true when it holds a value
    std::cout << *idx << '\n';                 // * reaches the value
}

int i = find_index(names, "Bob").value_or(-1); // a fallback when empty
```

| Access | When empty |
|---|---|
| `*opt`, `opt->member` | Undefined behavior |
| `opt.value()` | Throws `std::bad_optional_access` |
| `opt.value_or(x)` | Returns `x` |

The value is stored inside the `optional` object itself; there is no heap allocation.

#### `std::variant` *(C++17)*

`std::variant<A, B, C>` holds exactly one value, of one of the listed types, and knows which.

```cpp
#include <variant>

using Value = std::variant<int, double, std::string>;

Value v = 42;
v = std::string{"hello"};

if (std::holds_alternative<std::string>(v)) {}
if (auto* s = std::get_if<std::string>(&v)) { std::cout << *s; }   // a pointer, or nullptr
```

`std::visit` calls the right function for whatever the variant currently holds:

```cpp
template <typename... Ts> struct overloaded : Ts... { using Ts::operator()...; };

std::visit(overloaded{
    [](int i)                { std::cout << "int " << i; },
    [](double d)             { std::cout << "double " << d; },
    [](const std::string& s) { std::cout << "string " << s; },
}, v);
```

If you add a type to the variant and forget a handler, the code fails to compile. A variant is a good fit for a closed set of alternatives, such as message types or syntax tree nodes, and avoids a class hierarchy and heap allocation.

#### `std::expected` *(C++23)*

`std::expected<T, E>` holds either a result or an error describing why there is none.

```cpp
#include <expected>

enum class ParseError { empty, not_a_number };

std::expected<int, ParseError> parse_int(std::string_view text) {
    if (text.empty()) return std::unexpected{ParseError::empty};
    int value{};
    auto [ptr, ec] = std::from_chars(text.data(), text.data() + text.size(), value);
    if (ec != std::errc{}) return std::unexpected{ParseError::not_a_number};
    return value;
}

if (auto r = parse_int("42")) { use(*r); }
else { report(r.error()); }
```

#### Time with `<chrono>`

`<chrono>` provides type-safe durations and clocks. The units are part of the type, so you cannot accidentally mix seconds with milliseconds.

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

| Clock | Use for |
|---|---|
| `steady_clock` | Measuring elapsed time. It never jumps backward. |
| `system_clock` | Calendar time. It can be adjusted while your program runs. |

#### Random Numbers

```cpp
#include <random>

std::mt19937 gen{std::random_device{}()};            // engine, seeded from the OS
std::uniform_int_distribution<int> die{1, 6};        // distribution: inclusive range
std::uniform_real_distribution<double> unit{0.0, 1.0};

int roll = die(gen);
```

Separate the *engine* (the source of random bits) from the *distribution* (the shape of the output). Do not use the old `rand() % n`: it is low quality and biased. For security-sensitive randomness, use a cryptographic library.

#### Practice

- Given a vector of integers, use algorithms only (no loops) to remove duplicates, drop negatives, and sort descending.
- Implement `lower_bound` by hand with a loop, and test it against the standard one on random data.
- Write a pipeline with views that prints the squares of the first ten odd numbers.
- Write a function returning `std::optional<double>` for the square root of a possibly negative number.
- Model a shape as `std::variant<Circle, Rectangle>` and compute its area with `std::visit`.

<a id="c39"></a>

### Input, Output, and Formatting

#### Streams

C++ I/O is built on **streams**: objects you write to with `<<` and read from with `>>`.

| Stream | Purpose |
|---|---|
| `std::cout` | Standard output. Buffered. |
| `std::cerr` | Error output. Unbuffered, so messages appear immediately. |
| `std::clog` | Log output. Buffered. |
| `std::cin` | Standard input |

```cpp
std::cout << "Total: " << total << '\n';
std::cerr << "error: cannot open " << path << '\n';
```

> **Best practice**: End lines with `'\n'`, not `std::endl`. `std::endl` writes a newline *and* forces a flush of the buffer, which is slow when done thousands of times.

#### Reading Input

```cpp
int n{};
std::cin >> n;                       // skips leading whitespace, reads one int

std::string word;
std::cin >> word;                    // reads up to the next whitespace

std::string line;
std::getline(std::cin, line);        // reads a whole line, including spaces
```

**Input can fail.** If the user types `abc` where an `int` is expected, the stream enters a failed state, the variable is set to 0, and every later read does nothing until you clear the error.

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

A stream converts to `true` while it is healthy. That gives the standard loops for reading everything:

```cpp
int value{};
while (std::cin >> value) { /* runs once per number until end of input or bad input */ }

std::string line;
while (std::getline(std::cin, line)) { /* runs once per line */ }
```

> **Pitfall**: `>>` leaves the newline in the input. A following `getline` reads that leftover and returns an empty string. Skip the whitespace first:
> ```cpp
> std::cin >> n;
> std::getline(std::cin >> std::ws, line);    // std::ws discards leading whitespace
> ```

#### Files

File streams are RAII types: the file closes when the stream object is destroyed.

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

For binary data, open with `std::ios::binary` and use `read` and `write`:

```cpp
std::ofstream bin{"data.bin", std::ios::binary};
std::uint32_t count = 3;
bin.write(reinterpret_cast<const char*>(&count), sizeof count);
```

For an object-representation round trip, follow the rules for trivially copyable types. For portable files, encode each field using an explicit width and byte order, without native padding.

#### String Streams

A `std::stringstream` is a stream backed by a string. It is handy for splitting text.

```cpp
#include <sstream>

std::istringstream iss{"10 20 30"};
int a, b, c;
iss >> a >> b >> c;

std::istringstream csv{"red,green,blue"};
std::string field;
while (std::getline(csv, field, ',')) { /* red, then green, then blue */ }
```

#### Formatting with Stream Manipulators

```cpp
#include <iomanip>

std::cout << std::fixed << std::setprecision(2) << 3.14159;   // 3.14
std::cout << std::setw(8) << 42;                              // right-aligned in 8 columns
std::cout << std::hex << 255;                                 // ff
std::cout << std::boolalpha << true;                          // true
```

> **Pitfall**: Most manipulators are **sticky**. After `std::hex`, every later integer on that stream prints in hex until you write `std::dec`. Only `std::setw` resets after one use.

#### `std::format` and `std::print`

`std::format` *(C++20)* builds a string from a format string with `{}` placeholders. It is type-safe, checked at compile time, has no sticky state, and is usually faster than streams.

```cpp
#include <format>

std::string s = std::format("{} scored {} points", name, score);
std::string t = std::format("{:.2f}", 3.14159);        // 3.14
std::string u = std::format("{:>8}|{:<8}|", "ab", "cd");   // "      ab|cd      |"
std::string w = std::format("{:#x} {:b} {:05}", 255, 5, 42);   // 0xff 101 00042
std::string x = std::format("{1} before {0}", "a", "b");   // b before a
```

| Spec | Meaning |
|---|---|
| `{:>8}` `{:<8}` `{:^8}` | Align right, left, or center in 8 columns |
| `{:08.3f}` | Floating point, 3 decimals, zero-padded to width 8 |
| `{:x}` `{:#x}` `{:b}` | Hex, hex with `0x`, binary |
| `{:+}` | Always show the sign |

C++23 adds `std::print` and `std::println` in `<print>`, which format and write in one step:

```cpp
std::println("{} scored {} points", name, score);
```

> **Best practice**: Use `std::format` (and `std::print` where your toolchain has it) for formatted output in new code. Many codebases use the `{fmt}` library, which has the same syntax and is where the standard feature came from.

#### Files and Directories

`<filesystem>` *(C++17)* handles paths and directory operations portably.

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

<a id="c40"></a>

### Error Handling

#### Three Kinds of Failure

Deciding how to handle an error starts with deciding what kind it is.

| Kind | Example | Tool |
|---|---|---|
| **Programming bug** | Index out of range, null where non-null was required | `assert`; fix the code |
| **Expected, recoverable failure** | File not found, malformed input, network timeout | Exceptions, `std::expected`, `std::optional`, error codes |
| **Unrecoverable condition** | Out of memory, corrupted internal state | Log and terminate |

#### Exceptions

An **exception** transfers control from the point where an error is detected to a handler somewhere up the call stack, skipping the functions in between.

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

> **Best practice**: Throw by value. Catch by `const` reference. Catching by value slices derived exception types and makes a copy.

#### Stack Unwinding

When an exception is thrown, the runtime walks back up the call stack looking for a matching `catch`. On the way, it **destroys every local object** in each function it leaves. This is **stack unwinding**.

```cpp
void process() {
    std::vector<int> data(1000);         // destroyed during unwinding
    std::lock_guard lock{mutex};         // released during unwinding
    std::ofstream out{"log.txt"};        // closed during unwinding
    might_throw();
}
```

Unwinding is why RAII and exceptions fit together: resources held by objects are released automatically. A raw `new` with a manual `delete` further down leaks when an exception passes through.

If no handler is found, `std::terminate` is called and the program aborts.

#### The Standard Exception Hierarchy

```
std::exception
├── std::logic_error            errors in program logic
│   ├── std::invalid_argument
│   ├── std::out_of_range       thrown by vector::at, string::at
│   └── std::length_error
├── std::runtime_error          errors detectable only at run time
│   ├── std::overflow_error
│   └── std::system_error       errors from the operating system
├── std::bad_alloc              new could not allocate memory
├── std::bad_cast               failed dynamic_cast on a reference
└── std::bad_optional_access, std::bad_variant_access
```

Define your own by deriving from `std::runtime_error`, so that generic handlers still catch them:

```cpp
class ParseError : public std::runtime_error {
public:
    ParseError(const std::string& msg, int line)
        : std::runtime_error{msg}, line_{line} {}
    int line() const { return line_; }
private:
    int line_;
};
```

To re-throw the exception you caught, write `throw;` with no operand. Writing `throw e;` throws a *copy* and slices derived types.

#### `noexcept`

`noexcept` declares that a function will not throw. If an exception does escape from it, `std::terminate` is called immediately.

```cpp
void swap(Buffer& a, Buffer& b) noexcept;
```

- A destructor usually has a nonthrowing exception specification when its bases and members have nonthrowing destruction.
- A nonthrowing move constructor can enable efficient relocation. Promise nonthrowing behavior only when justified.
- Use it on functions that truly cannot fail. It is part of the interface: removing it later can break callers.

> **Pitfall**: Never let an exception escape a destructor. If the destructor is running because of unwinding from another exception, a second one terminates the program. Catch inside the destructor.

#### Exception Safety Guarantees

Every function gives one of these levels of guarantee about the state of the program if it throws.

| Guarantee | Promise if an exception is thrown |
|---|---|
| **No-throw** | It never throws. |
| **Strong** | The state is exactly as it was before the call: commit or roll back. |
| **Basic** | No leaks and all invariants hold, but the state may have changed. |
| None | Anything may be broken. Unacceptable. |

The basic guarantee comes almost for free when every resource is held by an RAII object. The strong guarantee usually comes from doing all the work that might fail on a temporary, then committing with operations that cannot throw:

```cpp
void Config::reload(const std::string& path) {
    Config fresh = parse(path);          // may throw: *this is untouched if it does
    swap(*this, fresh);                  // noexcept commit
}
```

> **Interview**: "What are the exception safety guarantees?" Name the three, then explain that RAII provides the basic guarantee and that copy-and-swap is the standard way to get the strong one.

#### Exceptions in Constructors

A constructor has no return value, so throwing is how it reports failure. When a constructor throws:

- The object never comes into existence, and **its destructor does not run**.
- Members and base classes that were already fully constructed *are* destroyed.

So a constructor that acquires two raw resources leaks the first if acquiring the second throws. With RAII members there is nothing to leak.

#### How Exceptions Cost

Mainstream compilers implement "zero-cost" exceptions: on the normal path, a `try` block adds essentially no run-time work. Unwinding information is kept in tables consulted only when something is thrown.

*Throwing* is expensive, on the order of microseconds. So:

- Use exceptions for failures that are rare.
- Do not use them for ordinary control flow, such as signalling the end of a loop.

Some fields disable exceptions altogether (`-fno-exceptions`), among them many game engines, embedded systems, and some large legacy codebases, because of binary size, unpredictable timing, or old code that is not exception-safe. Follow your project's convention.

#### Alternatives to Exceptions

```cpp
std::optional<User> find_user(int id);                    // absence is normal and needs no explanation
std::expected<Config, std::string> load(const fs::path&); // failure carries a reason (C++23)
[[nodiscard]] std::error_code connect(Endpoint e);        // classic status code
```

| Mechanism | Good for | Drawback |
|---|---|---|
| Exceptions | Rare failures handled far from where they occur; constructors | Invisible in the signature; costly when thrown |
| `std::optional` | "Not found" style results | Cannot say why |
| `std::expected` | Failures that are common or must be handled by the direct caller | Every caller must check and pass errors along |
| Error codes | C interop, code built without exceptions | Easy to ignore; mark them `[[nodiscard]]` |

#### Assertions

An **assertion** states something that must be true if the code is correct. It catches bugs during development.

```cpp
#include <cassert>

double average(std::span<const double> xs) {
    assert(!xs.empty() && "average of an empty range");
    return std::accumulate(xs.begin(), xs.end(), 0.0) / static_cast<double>(xs.size());
}

static_assert(sizeof(int) == 4, "this code assumes a 32-bit int");   // checked at compile time
```

`assert` is removed entirely when `NDEBUG` is defined, as it is in release builds. Therefore:

- Use `assert` for conditions that indicate a **bug**, never for validating user input or files.
- Never put code with side effects inside `assert`; it disappears in release builds.

C++26 adds **contracts** (`pre`, `post`, and `contract_assert`) as a language feature for stating preconditions and postconditions.

#### Practice

- Write a program that reads numbers from a file given on the command line and prints their sum. Handle a missing file, an unreadable file, and non-numeric content.
- Write a custom exception type carrying an error code. Throw it three calls deep and catch it in `main`.
- Put print statements in the destructors of several local objects, throw past them, and watch the unwinding order.
- Rewrite a function that throws on failure to return `std::optional`, then `std::expected`. Compare the calling code.
- Print a table of names and prices with aligned columns using `std::format`.

[Course map](#course-map) · [Next studio](#p4)

<a id="p4"></a>

## Part 04 · Design types that preserve their invariants

### Studio • Make an invalid balance hard to create

Which object has enough information to decide whether a change fits? A free function accepting any two integers leaves callers responsible for the initial state. A class can provide a valid starting value and a single route for mutation. Keep parsing and printing outside it. A balance should work equally well in an interactive tool, a test and a batch job.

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

This test prints nothing on success. Check `echo $?` in Bash or `$LASTEXITCODE` in PowerShell immediately after running. Every failure code names a different broken promise. Unlike `assert`, these checks still run with `NDEBUG` defined.

**Interface review.** `count` returns a small value. Returning `int&` would allow a caller to store −200 without consulting `apply`. The scoped enumeration prevents accidental mixing with unrelated numeric statuses. `noexcept` is justified by a short proof about the operations in these bodies. Reconsider it before adding a callback that can throw. A successful copy is independent because the only per-instance member is a value.

**Design exercise.** A transfer needs two balances to change together. Validate a positive amount, distinct accounts, source funds and destination space before mutating either. Within a single thread, try both changes on copies and commit both with nonthrowing assignments only if both succeed. A self-transfer would otherwise overwrite one result. Later revisit the moment another thread could intervene.

**Exit task.** Test transfer conservation, unchanged balances on every failure, and a transfer exactly filling the destination. If you introduce a logging callback, explain what happens when it throws after the first assignment. For transfer of learning, design a rational number type. Reject denominator zero and keep the sign in the numerator. State a range where normalization cannot overflow.

<a id="c29"></a>

### Enumerations, Aggregates, and Unions

#### Scoped Enumerations

An enumeration is a type with a fixed set of named values.

```cpp
enum class Color : std::uint8_t { red, green, blue };   // the underlying type is optional; default is int

Color c = Color::green;

int n = c;                          // error: no implicit conversion to int
int m = static_cast<int>(c);        // 1
auto u = std::to_underlying(c);     // 1, as std::uint8_t (C++23)
```

Enumerators count up from 0 unless you assign values. An `enum class` keeps its names inside the enum's scope and does not convert to integers on its own.

Enums work well with `switch`:

```cpp
std::string_view to_string(Color c) {
    switch (c) {
        case Color::red:   return "red";
        case Color::green: return "green";
        case Color::blue:  return "blue";
    }
    return "unknown";   // unreachable for valid values; keeps compilers satisfied
}
```

With no `default` label, the compiler warns if a new enumerator is added and this switch is not updated.

#### Unscoped Enumerations

The older `enum` without `class` leaks its names into the surrounding scope and converts to `int` implicitly.

```cpp
enum Fruit { apple, orange };
enum Shade { crimson, navy };

int x = apple;             // implicit conversion
if (apple == crimson) {}   // compiles (deprecated since C++20) and is true: both are 0
```

> **Best practice**: Use `enum class` in new code.

#### Aggregates

An **aggregate** is a simple struct or array with no user-declared constructors, no private data members, and no virtual functions. It can be initialized by listing its members' values in order.

```cpp
struct Config {
    std::string host = "localhost";
    int port = 8080;
    bool verbose = false;
};

Config a{"example.com", 443, true};          // positional
Config b{.host = "example.com", .port = 443}; // designated initializers (C++20); verbose keeps its default
```

Designated initializers must appear in declaration order. They make call sites self-documenting and are an effective substitute for named arguments.

#### Structured Bindings *(C++17)*

Structured bindings unpack an aggregate, pair, tuple, or array into named variables.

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

#### Unions and `std::variant`

A `union` stores all of its members at the same address, so only one of them holds a value at a time. Its size is that of its largest member.

```cpp
union Number {
    int i;
    float f;
};

Number n;
n.i = 42;
float wrong = n.f;      // UB in C++: reading a member that was not the last one written
```

A raw union does not remember which member is active. You have to track that yourself, and getting it wrong is undefined behavior. `std::variant` is the safe replacement: it records the active type and checks every access.

```cpp
std::variant<int, float, std::string> v = 42;
v = std::string{"hello"};
std::get<std::string>(v);     // fine
std::get<int>(v);             // throws std::bad_variant_access
```

#### Practice

- Write a `Money` class that stores whole cents and supports `+`, `-`, `+=`, comparison, and `<<`.
- Declare a struct with members `char`, `int`, `char`, `double`, `short`. Predict `sizeof`, verify it, then reorder the members to shrink it.
- Write an `enum class LogLevel` and a function that converts it to a string. Add a new level and check that the compiler warns about the `switch`.
- Use structured bindings to iterate over a `std::map<std::string, std::vector<int>>` and print each key with the sum of its values.

<a id="c23"></a>

### Classes and Objects

#### From Data to Objects

A **class** bundles data together with the functions that operate on it. An **object** is one instance of a class.

```cpp
class BankAccount {
public:
    explicit BankAccount(std::string owner) : owner_{std::move(owner)} {}

    void deposit(double amount) {
        if (amount <= 0) throw std::invalid_argument{"deposit must be positive"};
        balance_ += amount;
    }

    double balance() const { return balance_; }

private:
    std::string owner_;
    double balance_ = 0.0;
};

BankAccount account{"Ada"};
account.deposit(100.0);
std::cout << account.balance();     // 100
account.balance_ = 1e9;             // error: balance_ is private
```

The variables inside a class are **data members**. The functions are **member functions** (also called methods).

#### Access Control and Encapsulation

| Specifier | Who can access |
|---|---|
| `public` | Anyone |
| `private` | Only the class's own member functions (and its friends) |
| `protected` | The class and classes derived from it |

**Encapsulation** means hiding the data and exposing only operations that keep it valid. The rule a class keeps true about its own data is called its **invariant**. For `BankAccount`, the invariant might be "the balance only changes through validated deposits and withdrawals". Because `balance_` is private, no outside code can break that.

#### `struct` and `class`

The two keywords differ in one way only: members of a `struct` are public by default, and members of a `class` are private by default.

Convention gives them different roles:

```cpp
struct Point {        // plain data, no invariant: every combination of x and y is valid
    double x = 0;
    double y = 0;
};

class Temperature {   // has an invariant (never below absolute zero), so hide the data
public:
    explicit Temperature(double kelvin);
private:
    double kelvin_;
};
```

> **Best practice**: Use `struct` for simple bundles of independent values. Use `class` when there is an invariant to protect.

#### Constructors

A **constructor** runs when an object is created. Its job is to put the object into a valid state. It has the same name as the class and no return type.

```cpp
class Rectangle {
public:
    Rectangle() = default;                               // default constructor: takes no arguments
    Rectangle(double w, double h) : width_{w}, height_{h} {}

private:
    double width_ = 1.0;     // default member initializers:
    double height_ = 1.0;    // used when a constructor does not set the member
};

Rectangle unit;            // 1 x 1
Rectangle wide{4.0, 2.0};  // 4 x 2
```

If you declare no constructors at all, the compiler generates a default constructor. Once you declare any constructor, it stops doing so; write `= default` to ask for it back.

#### The Member Initializer List

The part after the colon is the **member initializer list**. It *initializes* members directly. Assigning in the constructor body instead first default-constructs each member and then overwrites it.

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

Some members can *only* be set in the initializer list: `const` members, reference members, and members whose type has no default constructor.

> **Pitfall**: Members are initialized in the order they are **declared in the class**, not the order written in the initializer list.
> ```cpp
> class Buffer {
>     std::size_t size_;      // declared first, so initialized first
>     std::size_t capacity_;
> public:
>     Buffer(std::size_t n) : capacity_{n * 2}, size_{capacity_ / 2} {}  // UB: size_ reads capacity_ before it is set
> };
> ```
> Keep the list in declaration order. `-Wall` warns when it is not.

#### `explicit`

A constructor that can be called with one argument doubles as an implicit conversion, unless you mark it `explicit`.

```cpp
class Buffer {
public:
    explicit Buffer(std::size_t size);
};

void send(const Buffer& b);

send(1024);           // error with explicit. Without it, this would silently build a Buffer.
send(Buffer{1024});   // intent is clear
```

> **Best practice**: Mark single-argument constructors `explicit` unless an implicit conversion is deliberately part of the design, as with `std::string` from a string literal.

#### Delegating Constructors

One constructor can call another to avoid repeating logic.

```cpp
class Timer {
public:
    Timer() : Timer{60} {}                       // delegates to the constructor below
    explicit Timer(int seconds) : seconds_{seconds} {}
private:
    int seconds_;
};
```

#### Destructors

A **destructor** runs automatically when an object's lifetime ends. Its name is `~ClassName`, it takes no arguments, and a class has exactly one.

```cpp
class Trace {
public:
    explicit Trace(std::string name) : name_{std::move(name)} { std::cout << "enter " << name_ << '\n'; }
    ~Trace() { std::cout << "leave " << name_ << '\n'; }
private:
    std::string name_;
};

void work() {
    Trace a{"a"};
    Trace b{"b"};
}   // prints: leave b, then leave a. Destruction runs in reverse order of construction.
```

When destructors run:

| Object | Destroyed when |
|---|---|
| Local variable | Its scope ends, whether by reaching the brace, `return`, or an exception |
| Data member | Its containing object is destroyed |
| Element of a container | The element is erased or the container is destroyed |
| Heap object | `delete` is called, or its owning smart pointer is destroyed |
| Global or `static` | After `main` returns |

After the destructor body finishes, the members' own destructors run automatically, in reverse order of declaration.

#### `this`

Inside a member function, `this` is a pointer to the object the function was called on. Accessing a member `x_` is shorthand for `this->x_`.

```cpp
class Counter {
public:
    Counter& increment() {
        ++count_;
        return *this;        // returning the object allows chaining
    }
private:
    int count_ = 0;
};

Counter c;
c.increment().increment();
```

> **Under the hood**: A member function is an ordinary function with a hidden first parameter. `c.increment()` compiles to something like `Counter::increment(&c)`. Member functions take no space in each object; only data members do.

#### `const` Member Functions

A member function marked `const` promises not to modify the object. Inside it, `this` has type `const T*`.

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

Only `const` member functions can be called on a `const` object or through a `const` reference. Since read-only parameters are passed as `const T&`, a getter that lacks `const` is unusable in most code.

> **Best practice**: Mark every member function `const` unless it needs to modify the object. This is called **const correctness**, and it is expected in professional code.

A class can provide both versions of a function. The compiler picks by the constness of the object:

```cpp
class Text {
public:
    char& operator[](std::size_t i)             { return data_[i]; }   // for non-const objects
    const char& operator[](std::size_t i) const { return data_[i]; }   // for const objects
private:
    std::string data_;
};
```

#### `mutable`

A `mutable` member can be changed even inside a `const` member function. Use it for state that is not part of the object's observable value: caches and mutexes.

```cpp
class Document {
public:
    std::size_t word_count() const {
        if (!cached_count_) cached_count_ = compute_word_count();
        return *cached_count_;
    }
private:
    std::size_t compute_word_count() const;
    mutable std::optional<std::size_t> cached_count_;
};
```

#### Static Members

A `static` member belongs to the class itself, not to any single object.

```cpp
class Session {
public:
    Session() { ++active_; }
    ~Session() { --active_; }
    static int active() { return active_; }      // no `this`; cannot touch non-static members
private:
    inline static int active_ = 0;               // one variable shared by all Sessions (C++17)
};

Session a, b;
std::cout << Session::active();   // 2
```

Before C++17, a static data member had to be defined separately in one `.cpp` file (`int Session::active_ = 0;`). You will see this in older code.

#### Friends

A class can grant a specific function or class access to its private members by declaring it a `friend`.

```cpp
class Vec2 {
public:
    Vec2(double x, double y) : x_{x}, y_{y} {}
    friend std::ostream& operator<<(std::ostream& os, const Vec2& v) {
        return os << '(' << v.x_ << ", " << v.y_ << ')';
    }
private:
    double x_, y_;
};
```

Friendship weakens encapsulation, so use it sparingly. Its main legitimate use is for operators that must be non-member functions.

#### Defining Member Functions Outside the Class

In real projects the class definition goes in a header and the function bodies go in a source file. The `ClassName::` prefix says which class a definition belongs to.

```cpp
// file: stack.h
class Stack {
public:
    void push(int value);
    int pop();
    bool empty() const;
private:
    std::vector<int> items_;
};
```

```cpp
// file: stack.cpp
void Stack::push(int value) { items_.push_back(value); }

int Stack::pop() {
    int top = items_.back();
    items_.pop_back();
    return top;
}

bool Stack::empty() const { return items_.empty(); }
```

<a id="c27"></a>

### Operator Overloading

#### Operators Are Functions

You can define what operators mean for your own types. `a + b` becomes a call to a function named `operator+`.

```cpp
struct Vec2 {
    double x = 0;
    double y = 0;

    Vec2& operator+=(const Vec2& rhs) {     // member: modifies the left operand
        x += rhs.x;
        y += rhs.y;
        return *this;
    }
};

Vec2 operator+(Vec2 lhs, const Vec2& rhs) { // non-member: lhs is a copy we can modify and return
    lhs += rhs;
    return lhs;
}

Vec2 a{1, 2}, b{3, 4};
Vec2 c = a + b;       // {4, 6}
```

Implementing `+` in terms of `+=` keeps the logic in one place.

#### The Rules

- You cannot invent new operators or change precedence or the number of operands.
- At least one operand must be a user-defined type.
- `=`, `[]`, `()`, and `->` must be member functions.
- These cannot be overloaded: `::`, `.`, `.*`, `?:`, `sizeof`.

**Member or non-member?**

| Operator | Write as | Reason |
|---|---|---|
| `=` `[]` `()` `->` | Member | Required by the language |
| `+=` `-=` `*=` `++` `--` | Member | They modify the left operand |
| `+` `-` `*` `==` `<=>` | Non-member (often a `friend`) | Lets implicit conversions apply to *both* operands |
| `<<` `>>` for streams | Non-member | The left operand is the stream, which is not your class |

> **Best practice**: Overload an operator only when its meaning is obvious to a reader who has not seen your class. `+` on vectors or money is fine. `+` to add a user to a group is not; write a named function.

#### Comparison Operators

Since C++20, one line gives a type all six comparisons:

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

`<=>` is the **three-way comparison** operator, nicknamed the spaceship operator. The defaulted version compares members in declaration order, and defaulting it also provides `==`.

When you need custom logic, write `operator<=>` and `operator==` yourself:

```cpp
struct CaseInsensitive {
    std::string text;

    bool operator==(const CaseInsensitive& o) const { return compare(o) == 0; }
    std::strong_ordering operator<=>(const CaseInsensitive& o) const { return compare(o) <=> 0; }

    int compare(const CaseInsensitive& o) const;   // negative, zero, or positive
};
```

The return type of `<=>` describes the kind of ordering:

| Type | Meaning | Example |
|---|---|---|
| `std::strong_ordering` | Equal values are indistinguishable | Integers, strings |
| `std::weak_ordering` | Equivalent values may still differ | Case-insensitive strings |
| `std::partial_ordering` | Some values cannot be compared | Floating point, because of NaN |

**Before C++20** you wrote each operator by hand, usually defining `==` and `<` and deriving the rest. A common helper is `std::tie`, which builds a tuple of references that compares member by member:

```cpp
bool operator<(const Version& a, const Version& b) {
    return std::tie(a.major, a.minor, a.patch) < std::tie(b.major, b.minor, b.patch);
}
```

#### Stream Output

```cpp
std::ostream& operator<<(std::ostream& os, const Vec2& v) {
    return os << '(' << v.x << ", " << v.y << ')';
}

std::cout << a << '\n';     // (1, 2)
```

It returns the stream so that calls can be chained.

#### Other Common Overloads

```cpp
class Matrix {
public:
    double& operator()(std::size_t r, std::size_t c)       { return data_[r * cols_ + c]; }
    double  operator()(std::size_t r, std::size_t c) const { return data_[r * cols_ + c]; }
private:
    std::size_t cols_ = 0;
    std::vector<double> data_;
};

class Handle {
public:
    explicit operator bool() const { return fd_ >= 0; }   // usable in if (handle), not as a number
private:
    int fd_ = -1;
};

class Iter {
public:
    Iter& operator++()    { ++pos_; return *this; }               // prefix: ++it
    Iter  operator++(int) { Iter old = *this; ++pos_; return old; } // postfix: it++ (the int is a dummy)
private:
    int pos_ = 0;
};
```

A class that overloads `operator()` is called a **function object** or *functor*. Its instances can be called like functions, and they can carry state. Lambdas are a shorthand for creating them.

> **Pitfall**: Overloaded `&&` and `||` evaluate both operands. Since C++17, operator notation respects the corresponding sequencing rules. Explicit function-call notation follows function-call rules.

<a id="c14"></a>

### Scope, Lifetime, and Linkage

Three separate questions apply to every name: *where can it be used* (scope), *how long does the object exist* (lifetime), and *can other source files see it* (linkage).

#### Scope

A name is visible from its declaration to the end of the block that contains it.

```cpp
int total = 0;                // global (namespace) scope

void f() {
    int x = 1;                // block scope
    {
        int y = 2;            // inner block
        int x = 3;            // legal, but SHADOWS the outer x
    }
    // y is not visible here
}
```

> **Best practice**: Avoid shadowing. Compile with `-Wshadow` to be warned about it.

#### Storage Duration

| Storage duration | Declared as | Lifetime | Stored in |
|---|---|---|---|
| Automatic | Local variables | Until the enclosing block ends | Stack |
| Static | Globals, `static` locals, `static` class members | The whole program run | Data segment |
| Thread | `thread_local` | The lifetime of the thread | Per-thread storage |
| Dynamic | Created with `new` or by containers and smart pointers | Until explicitly released | Heap |

Automatic objects are destroyed in **reverse order of construction** when their scope ends. That guarantee is the foundation of resource management in C++.

#### Static Local Variables

A `static` local is initialized once, the first time execution reaches it, and keeps its value between calls.

```cpp
int next_id() {
    static int counter = 0;   // initialized on the first call only
    return ++counter;
}
```

Since C++11 this first-time initialization is guaranteed to be thread-safe.

#### Global Variables

Mutable globals make code hard to test and reason about, because any function anywhere may change them. They also create threading problems. Global **constants** are fine.

```cpp
constexpr int max_connections = 64;     // fine
int g_request_count = 0;                // avoid: hidden shared state
```

> **Pitfall**: Globals in *different* source files are initialized in an unspecified order. If one global's initializer uses another global from a different file, it may read it before it has been constructed. This is the **static initialization order fiasco**. The standard fix is to wrap the object in a function:
> ```cpp
> Logger& logger() {
>     static Logger instance;   // constructed on first use, thread-safe
>     return instance;
> }
> ```

#### Linkage

Linkage decides whether a name refers to the same entity across source files.

| Linkage | Meaning | How you get it |
|---|---|---|
| External | Visible to other source files | Default for functions and non-const globals |
| Internal | Private to this source file | `static` at namespace scope, an unnamed namespace, or a `const` global |
| None | Local to a block | Local variables |

```cpp
// helper.cpp
namespace {                      // unnamed namespace: everything inside is file-private
    int call_count = 0;
    void log_call() { ++call_count; }
}

static int legacy_helper();      // older way to do the same for a single name
```

> **Best practice**: Put helpers that are only used in one `.cpp` file inside an unnamed namespace. It prevents name collisions at link time and lets the compiler optimize more aggressively.

To share a constant across files, define it in a header as `inline constexpr` *(C++17)*:

```cpp
// config.h
inline constexpr int max_retries = 5;
```

#### Namespaces

A namespace groups names to prevent collisions between libraries.

```cpp
namespace geometry {
    double area(double w, double h) { return w * h; }

    namespace detail {           // convention: implementation details
        int helper();
    }
}

double a = geometry::area(2, 3);

namespace fs = std::filesystem;  // alias for a long name
```

Ways to avoid typing the prefix:

```cpp
using std::string;       // using-declaration: brings in ONE name
using namespace std;     // using-directive: brings in EVERYTHING
```

> **Best practice**: Never write `using namespace` in a header file; it forces the names on every file that includes it. In source files, prefer writing `std::` explicitly. It is five characters and removes all ambiguity.

> **Interview**: "Why is `using namespace std;` considered bad practice?" It dumps hundreds of names into scope. Your own `count`, `distance`, `size`, or `min` can silently collide with standard ones, and a compiler upgrade that adds new standard names can break code that used to build.

#### Practice

- Write `swap_values(int& a, int& b)`. Then write a by-value version and observe that it does nothing to the caller's variables.
- Write a recursive and an iterative Fibonacci. Time both for n = 40 and explain the difference.
- Write a function that returns a reference to a local variable, compile with warnings on, and read what the compiler says.
- Use a `static` local to count how many times a function has been called.

<a id="c15"></a>

### The Compilation Model

Real programs span hundreds or thousands of files. Understanding how those files become one executable explains a whole category of errors that otherwise look mysterious.

#### Translation Units

The compiler handles one source file at a time. First the preprocessor replaces each `#include` with the full text of the named file. The result, one `.cpp` file plus everything it includes, is called a **translation unit**.

Each translation unit is compiled in isolation into an **object file** (`.o` or `.obj`). The compiler has no knowledge of other translation units. It trusts declarations and leaves it to the linker to connect the pieces.

```bash
g++ -std=c++20 -c main.cpp  -o main.o      # compile only
g++ -std=c++20 -c shape.cpp -o shape.o
g++ main.o shape.o -o app                  # link
```

Because files compile independently, a build system only needs to recompile the files that changed, and can compile many in parallel.

#### Header and Source Files

A **header** (`.h` or `.hpp`) holds declarations that several source files need to share. A **source file** (`.cpp`) holds the definitions.

```cpp
// file: shape.h
#pragma once

double circle_area(double radius);      // declaration

class Rectangle {
public:
    Rectangle(double w, double h);
    double area() const;
private:
    double w_, h_;
};
```

```cpp
// file: shape.cpp
#include "shape.h"

double circle_area(double radius) { return 3.141592653589793 * radius * radius; }

Rectangle::Rectangle(double w, double h) : w_{w}, h_{h} {}
double Rectangle::area() const { return w_ * h_; }
```

```cpp
// file: main.cpp
#include <iostream>
#include "shape.h"

int main() {
    std::cout << circle_area(2.0) << '\n';
}
```

`#include <name>` searches the system and library directories. `#include "name"` searches the current project first.

**What belongs where:**

| In headers | In source files |
|---|---|
| Function declarations | Function definitions |
| Class definitions | Member function definitions |
| Templates (declaration *and* definition) | File-private helpers in an unnamed namespace |
| `inline` functions and variables | Definitions of non-inline globals |
| `constexpr` constants, type aliases, enums | |

#### Include Guards

If a header is included twice in one translation unit, its contents appear twice and the compiler reports redefinitions. Guards prevent that.

```cpp
#pragma once            // supported by every mainstream compiler; simple
```

```cpp
#ifndef PROJECT_SHAPE_H   // the portable traditional form
#define PROJECT_SHAPE_H
// ... contents ...
#endif
```

Use one or the other in **every** header.

#### The One Definition Rule

The **One Definition Rule (ODR)** has two parts:

1. Within one translation unit, anything can be defined only once.
2. An odr-used ordinary non-inline function or variable with external linkage generally requires one program-wide definition.

Certain types, templates and inline entities can have multiple definitions across translation units under the ODR. Matching tokens alone are insufficient. Name lookup must also agree subject to specified exceptions. Avoid differing macro configurations.

> **Pitfall**: Defining a regular function in a header breaks rule 2 as soon as two source files include it:
> ```cpp
> // util.h
> int twice(int x) { return 2 * x; }          // linker error: multiple definition of twice(int)
> inline int twice_ok(int x) { return 2 * x; } // fine
> ```

ODR violations where two definitions *differ* are worse: the linker silently picks one, with no diagnostic. This happens when the same header is compiled with different macro settings in different parts of a project.

#### Reading Linker Errors

| Message | Meaning | Usual cause |
|---|---|---|
| `undefined reference to 'f()'` (GCC, Clang) or `unresolved external symbol` (MSVC) | Declared and used, but no definition was linked | Forgot to write it, forgot to add the `.cpp` or library to the build, signature in the definition differs from the declaration, or a template defined in a `.cpp` |
| `multiple definition of 'f()'` or `already defined` | Two definitions were linked | Non-inline function or variable defined in a header |

Look for unresolved symbols and duplicate definitions in linker diagnostics. Debug information may provide source locations.

#### Forward Declarations

You can declare that a class exists without defining it:

```cpp
class Engine;                 // forward declaration

class Car {
    Engine* engine_;          // fine: a pointer's size does not depend on Engine
public:
    void attach(Engine& e);   // fine: references and pointers only need the name
};
```

A forward declaration is enough to declare pointers, references, and function signatures that use the type. You need the full definition to create an object, access a member, or take its `sizeof`.

Using forward declarations in headers instead of `#include` reduces compile times, because a change to `engine.h` no longer forces every file that includes `car.h` to recompile. On large projects this matters a great deal.

#### The Preprocessor

The preprocessor is a text-substitution step that runs before the compiler proper. It knows nothing about C++ types or scopes.

```cpp
#define BUFFER_SIZE 1024                 // object-like macro
#define SQUARE(x) ((x) * (x))            // function-like macro

int n = SQUARE(i++);                     // expands to ((i++) * (i++)): UB
```

Macros ignore namespaces and scope, evaluate their arguments as many times as they appear, and produce confusing error messages. Modern C++ has a better tool for almost every former use:

| Old macro use | Modern replacement |
|---|---|
| Constants | `constexpr` variables |
| Function-like macros | `inline` or `constexpr` functions, templates |
| Type-generic code | Templates |
| File and line for logging | `std::source_location` *(C++20)* |

Macros are still the right tool for a few things:

```cpp
#ifdef _WIN32                 // conditional compilation per platform
    // Windows-specific code
#elif defined(__linux__)
    // Linux-specific code
#endif

#ifndef NDEBUG                // code that exists only in debug builds
    validate_everything();
#endif
```

> **Best practice**: Reach for a macro only when no language feature can do the job. When you must write one, give it an ALL_CAPS name so readers know it does not follow normal rules.

#### Libraries

A **library** is compiled code packaged for reuse.

| | Static library | Shared (dynamic) library |
|---|---|---|
| File extension | `.a` (Unix), `.lib` (Windows) | `.so` (Linux), `.dylib` (macOS), `.dll` (Windows) |
| Linked | Copied into the executable at build time | Loaded when the program starts or on demand |
| Executable size | Larger | Smaller |
| Deployment | One self-contained file | The library must be present on the target machine |
| Updates | Rebuild the executable | Replace the library file |
| Shared between processes | No | Yes: one copy in memory |

A **header-only** library puts everything in headers. It is the easiest kind to use and the slowest to compile.

#### Name Mangling and `extern "C"`

C++ supports overloading, so `print(int)` and `print(double)` need different names in the object file. The compiler encodes the parameter types into the symbol name, a process called **name mangling**. For example, `print(int)` becomes `_Z5printi` with GCC and Clang. The tool `c++filt` decodes these names.

C does not mangle names. To call C functions from C++, or to expose a C++ function to C and other languages, turn mangling off:

```cpp
extern "C" {
    int legacy_compute(int x);     // has a plain C symbol name
}
```

This is why C library headers wrap their contents in `extern "C"` when compiled as C++.

> **Under the hood**: The set of low-level conventions that compiled code follows, including name mangling, how arguments are passed, and how objects are laid out, is called the **ABI** (application binary interface). Code built by compilers with incompatible ABIs cannot be linked together. Changing a class's data members in a shared library breaks the ABI for every program compiled against the old layout, even though no source code changed.

#### Modules

C++20 introduced **modules** as a replacement for the `#include` model.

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

Advantages over headers: faster builds (a module is compiled once, not re-parsed by every includer), no macro leakage, no include guards, and explicit control over what is exported. C++23 adds `import std;` to bring in the whole standard library.

Compiler and build-system support took years to mature, and nearly all existing code still uses headers. Learn headers thoroughly, since that is what you will work with; know what modules are and expect to meet them in newer projects.

#### Practice

- Split a program into `main.cpp`, `math_utils.h`, and `math_utils.cpp`. Compile each to an object file, then link.
- Remove the definition of one function and read the linker error. Then define a non-inline function in the header, include it from two source files, and read that error.
- Remove the include guard from a header that defines a class, include it twice, and read the compiler error.
- Run `nm` (or `dumpbin /symbols` on Windows) on an object file and find your function's mangled name. Decode it with `c++filt`.

[Course map](#course-map) · [Next studio](#p5)

<a id="p5"></a>

## Part 05 · Understand storage, lifetime and ownership

### Studio • Draw the lifetime before choosing the type

A report needs product names. Should it store a copy or a view? Ask who can change the storage, what can move it, and how long the report can escape. If the report may outlive the catalog, copy its names or provide a stable owning snapshot.

```mermaid
flowchart TD
    A["Catalog object"] -->|owns| B["Vector storage"]
    B -->|contains| C["String object"]
    C -->|owns| D["Character sequence"]
    E["Temporary string_view"] -.->|borrows| D
```

Replacing the catalog can break the entire path. Moving a short string can relocate its inline characters. A view does not follow an owner through arbitrary mutations. Even if the address survives, the observed text might change.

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

**Review without executing.** A colleague proposes `auto snapshot = key(rows.front());`. Deduce the type. Identify the end of the last relevant lifetime. Explain why increasing vector capacity is irrelevant. A second colleague changes the parameter to `const std::string&` and keeps `return row.substr(...);` with a view return type. Now `std::string::substr` produces a temporary owning string. The returned view dangles at the end of the return expression, even with a long-lived caller. Convert to a view *before* slicing.

**Advanced storage lab.** Storage is a region of bytes. A live object also needs a suitable type, alignment and lifetime. A memory resource can reclaim a group of allocations together. It still cannot run the destructors of arbitrary objects for you.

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

Locals die in reverse construction order. The vector must finish with the pool before the pool releases its storage. The null upstream resource turns exhaustion into allocation failure. A growing vector can leave earlier buffers occupied until the whole pool resets. Compare reserving once with repeated growth using a counting resource. Never call `release()` while a client still uses the storage.

**Exit task.** Draw a lifetime diagram for a vector of owned product names, a sorted vector of indices and a cached view. Mark the effect of append, erase, sort and clear on each. Explain the difference between a valid index that now denotes another product and a dangling pointer. Rewrite the report as an owning snapshot and test it after catalog destruction.

<a id="c16"></a>

### Memory: The Process Address Space

#### Virtual Memory

When your program runs, the operating system gives it a private **virtual address space**. Every process believes it has the whole range of addresses to itself. The OS and CPU translate virtual addresses to physical RAM behind the scenes, in fixed-size chunks called **pages** (usually 4 KiB).

What this gives you:

- **Isolation.** One process cannot read or corrupt another's memory.
- **Protection.** Pages are marked readable, writable, or executable. Touching a page in a way that is not permitted, or one that is not mapped at all, makes the CPU trap, and the OS kills the process. On Unix this is a **segmentation fault**; on Windows, an access violation.
- **Lazy allocation.** Memory you request is only backed by physical RAM when you first touch it.

#### Layout of a Process

```
  high addresses
  ┌───────────────────────────┐
  │ stack                     │  local variables, call frames; grows downward
  │   ↓                       │
  │                           │
  │   ↑                       │
  │ heap                      │  dynamic allocations; grows upward
  ├───────────────────────────┤
  │ bss                       │  globals and statics initialized to zero
  ├───────────────────────────┤
  │ data                      │  globals and statics with initial values
  ├───────────────────────────┤
  │ read-only data            │  string literals, constants
  ├───────────────────────────┤
  │ text                      │  your compiled machine code
  └───────────────────────────┘
  low addresses
```

```cpp
#include <memory>
int counter = 5;                 // data segment
int table[1000];                 // bss: zero-initialized, takes no space in the executable file
const char* msg = "hello";       // the characters live in read-only data

int main() {
    [[maybe_unused]] int local = 1;               // stack
    auto p = std::make_unique<int>(2);   // p is on the stack; the int it owns is on the heap
}
```

#### Stack and Heap

| | Stack | Heap |
|---|---|---|
| Allocation | Automatic, on function entry | Explicit request to an allocator |
| Deallocation | Automatic, on scope exit | Explicit, or through an owning object |
| Cost | Often a stack pointer adjustment | Allocator bookkeeping, sometimes system calls |
| Size | Platform and thread dependent, often limited | Limited by resources and configuration |
| Lifetime | Tied to scope | Whatever you need |
| Size known at compile time? | Must be | Need not be |
| Fragmentation | None | Possible |
| Cache behavior | Often good for small reused frames | Depends on access pattern, layout and reuse |

Prefer scope-bound owners. A returned value can outlive a call without manual allocation. A local vector owns a dynamically sized sequence whose elements can occupy separate storage.

> **Under the hood**: Allocators may reuse blocks or request more pages. The relationship between `new` and `malloc`, allocation overhead and latency depend on the implementation and workload.

> **Interview**: "What is the difference between the stack and the heap?" Give the table. Emphasize lifetime (scope-bound versus programmer-controlled), cost (pointer bump versus allocator work), and size limits.

<a id="c17"></a>

### Pointers

#### Addresses and Dereferencing

A **pointer** is a variable whose value is a memory address.

```cpp
int x = 42;
int* p = &x;      // & is "address of": p holds the address of x

std::cout << p;   // an address such as 0x7ffc1a2b3c44
std::cout << *p;  // 42: * is "dereference", the value at that address
*p = 7;           // writes through the pointer: x is now 7
```

```
        p                         x
  ┌──────────────┐          ┌──────────┐
  │ 0x7ffc...c44 │ ───────▶ │    7     │
  └──────────────┘          └──────────┘
```

The pointed-to type determines how access and pointer arithmetic work. Eight-byte data pointers are common on 64-bit targets. Check `sizeof(T*)` on your target.

The symbol `*` has two meanings. In a declaration (`int* p`) it means "p is a pointer". In an expression (`*p`) it means "the object p points to".

```cpp
int* a, b;     // a is int*, b is a plain int. Declare one variable per line.
```

#### Null Pointers

A pointer that points to nothing should hold `nullptr`.

```cpp
int* p = nullptr;

if (p != nullptr) { *p = 1; }   // check before dereferencing
if (p) { *p = 1; }              // equivalent shorthand

*p = 1;                         // UB: null dereference, usually a crash
```

Use `nullptr`, never `0` or the `NULL` macro. `nullptr` has its own type and cannot be mistaken for an integer.

#### Pointers to Structures

```cpp
struct Point { int x; int y; };

Point pt{1, 2};
Point* pp = &pt;

(*pp).x = 10;     // dereference, then access the member
pp->x = 10;       // the arrow operator: shorthand for the line above
```

#### Pointer Arithmetic

Adding an integer to a pointer moves it by that many **elements**, not bytes.

```cpp
int arr[4] = {10, 20, 30, 40};
int* p = arr;         // an array name converts to a pointer to its first element

*(p + 2);             // 30: moves 2 * sizeof(int) bytes
p[2];                 // 30: p[i] is defined as *(p + i)
++p;                  // now points at arr[1]

int* end = arr + 4;   // one past the last element: legal to form, illegal to dereference
std::ptrdiff_t n = end - arr;   // 4: subtracting pointers gives an element count
```

Pointer arithmetic is only defined within a single array, plus the one-past-the-end position. Anything else is undefined behavior.

#### Pointers and `const`

```cpp
const int* p;         // pointer to const: cannot modify the int through p
int* const q = &x;    // const pointer: cannot make q point elsewhere
```

A function that only reads through a pointer should take `const T*`.

#### `void*` and Pointers to Pointers

`void*` is a pointer with no type information. It can hold any object's address but must be cast back to a typed pointer before use. You will meet it in C APIs; avoid it in your own designs.

A pointer can point to another pointer (`int**`). This shows up in C-style interfaces (`char** argv`) and occasionally in data-structure code.

#### Function Pointers

A pointer can also hold the address of a function.

```cpp
int add(int a, int b) { return a + b; }

int (*op)(int, int) = add;    // op points to a function taking two ints, returning int
int r = op(2, 3);             // call through the pointer

using BinaryOp = int (*)(int, int);   // an alias makes the syntax bearable
```

Function pointers are how C libraries take callbacks. In C++ code, lambdas and `std::function` are usually better.

#### What Raw Pointers Are For in Modern C++

A raw pointer should mean one thing: **a non-owning, possibly null reference to an object someone else keeps alive.** It observes; it does not manage lifetime. Ownership belongs to containers and smart pointers.

<a id="c18"></a>

### References

#### An Alias for an Object

A **reference** is another name for an existing object.

```cpp
int x = 5;
int& r = x;     // r is an alias for x

r = 10;         // x is now 10
int y = r;      // reads x
&r == &x;       // true: same address
```

A reference must be initialized when declared, and it refers to the same object for its whole life. Assigning to a reference assigns to the object it refers to.

#### References Compared with Pointers

| | Reference | Pointer |
|---|---|---|
| Must be initialized | Yes | No (but always should be) |
| Can be null | No | Yes |
| Can be changed to refer to something else | No | Yes |
| Syntax to reach the object | Plain name | `*p` and `p->` |
| Arithmetic | No | Yes |
| Can be stored in a container | No | Yes |

> **Under the hood**: A reference is normally implemented as a pointer that the compiler dereferences for you. The differences are in the rules, not in the machine code.

> **Best practice**: Use a reference when there must always be an object. Use a pointer when "nothing" is a valid state or when it needs to be re-pointed.

#### `const` References and Temporaries

A `const` reference can bind to a temporary value, and doing so keeps the temporary alive for as long as the reference exists.

```cpp
const std::string& name = std::string("Ada");  // temporary's lifetime is extended to match name
void print(const std::string& s);
print("hello");                                // a temporary std::string is created for the call
```

This is why `const T&` parameters accept both variables and temporaries. A non-const reference will not bind to a temporary:

```cpp
void fill(std::string& s);
fill(std::string("x"));       // error: cannot bind non-const lvalue reference to a temporary
```

#### Dangling References and Pointers

A reference or pointer **dangles** when the object it refers to no longer exists. Using it is undefined behavior.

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
std::cout << first;                  // UB: first may refer to freed memory
```

The third case, holding a reference into a container and then modifying the container, is the most common in real code.

> **Pitfall**: Local binding to `const T&` or `T&&` can extend a temporary’s lifetime in specified expressions. A function returning a reference to its argument does not pass that extension on. A temporary bound to a reference parameter normally lasts through the calling full-expression.

<a id="c19"></a>

### Dynamic Memory

#### `new` and `delete`

`new` allocates heap memory and constructs an object in it. `delete` destroys the object and frees the memory.

```cpp
int* p = new int{42};        // allocate and construct one int
delete p;                    // destroy and free
p = nullptr;                 // optional, but prevents accidental reuse

int* arr = new int[100]{};   // allocate an array, zero-initialized
delete[] arr;                // arrays MUST be freed with delete[]
```

If allocation fails, `new` throws `std::bad_alloc`. Deleting a null pointer is safe and does nothing.

#### Why You Should Almost Never Write `new`

Manual memory management goes wrong in predictable ways.

| Bug | What happens | Example |
|---|---|---|
| **Memory leak** | Memory is never freed; usage grows until the process dies | Early `return` or exception between `new` and `delete` |
| **Use after free** | Reading or writing freed memory | Using `p` after `delete p` |
| **Double free** | Freeing the same memory twice; corrupts the allocator | Two owners both call `delete` |
| **Mismatched delete** | `delete` on memory from `new[]`, or the reverse | Undefined behavior |
| **Buffer overflow** | Writing past the end of an allocation | Off-by-one in a loop |

```cpp
void risky() {
    int* data = new int[1000];
    if (!load(data)) return;     // leak: delete[] is skipped
    process(data);               // leak if process throws
    delete[] data;
}
```

Modern C++ solves this by tying heap memory to objects whose destructors free it automatically:

```cpp
void safe() {
    std::vector<int> data(1000);         // heap memory owned by the vector
    if (!load(data)) return;             // vector destructor frees it
    process(data);                       // freed even if this throws
}                                        // freed here otherwise

auto widget = std::make_unique<Widget>();   // single heap object, freed automatically
```

> **Best practice**: In application code, do not write `new` or `delete`. Use `std::vector` and `std::string` for sequences, `std::make_unique` for single heap objects, and `std::make_shared` only when ownership is really shared.

You still need to understand `new` and `delete`: they are in every older codebase, they are what the library uses internally, and interviewers ask about them.

> **Interview**: "What is the difference between `new` and `malloc`?" `malloc` only allocates raw bytes and returns `void*`; it returns null on failure. `new` allocates *and calls the constructor*, returns a correctly typed pointer, and throws on failure. Likewise `delete` calls the destructor and `free` does not. Never mix the two families.

<a id="c20"></a>

### Undefined Behavior

#### What It Is

The C++ standard sorts program behavior into categories:

| Category | Meaning | Example |
|---|---|---|
| Well defined | The standard says exactly what happens | Unsigned overflow wraps |
| Implementation-defined | The compiler chooses and must document it | `sizeof(int)`, whether `char` is signed |
| Unspecified | One of several allowed outcomes; no documentation required | Evaluation order of function arguments |
| **Undefined behavior (UB)** | **The standard places no requirements at all** | Out-of-bounds access, signed overflow |

When a program executes undefined behavior, anything may happen. It may crash. It may give wrong answers. It may appear to work for years and then fail after a compiler upgrade. The whole program becomes invalid, including the parts that ran before the bad operation.

#### Why It Exists

UB lets the compiler generate fast code without run-time checks. The compiler is allowed to **assume UB never happens** and optimize on that basis.

```cpp
int get(int* p) {
    int value = *p;              // if p were null, this would be UB...
    if (p == nullptr) return 0;  // ...so the compiler may conclude p is not null and delete this check
    return value;
}
```

```cpp
bool will_overflow(int x) {
    return x + 1 < x;            // signed overflow is UB, so the compiler may fold this to false
}
```

This is why UB bugs often "work in debug, break in release": the optimizer acts on assumptions your code violates.

#### The Common Sources

| Category | Examples |
|---|---|
| Memory | Out-of-bounds read or write; use after free; double free; dereferencing a null or dangling pointer |
| Initialization | Reading an uninitialized variable |
| Arithmetic | Signed integer overflow; integer division by zero; shifting by too many bits |
| Lifetime | Returning a reference to a local; using an iterator after its container changed |
| Types | Violating strict aliasing; modifying an object that was declared `const` |
| Concurrency | Data races: two threads touching one variable, at least one writing, with no synchronization |
| Functions | Reaching the end of a non-void function without `return` |

#### Defending Against It

- **Warnings.** `-Wall -Wextra` catch many cases at compile time. Fix all of them.
- **Sanitizers.** Compile your tests with `-fsanitize=address,undefined`. AddressSanitizer catches memory errors; UndefinedBehaviorSanitizer catches overflow, bad shifts, and more. They report the exact line.
- **Checked access.** Use v.at(i) for bounds checking. Library diagnostic modes can help detect invalid access. Coverage varies.
- **Safer constructs.** Containers instead of raw arrays, smart pointers instead of `new`, range-based `for` instead of index loops, `std::span` instead of pointer-plus-length.
- **Static analysis.** Tools such as clang-tidy find suspicious patterns without running the code.

> **Interview**: "What is undefined behavior? Give examples." Behavior for which the standard imposes no requirements. Examples: out-of-bounds array access, dereferencing null, signed overflow, use after free, data races. A strong answer adds that compilers optimize on the assumption it never occurs, so its effects can be non-local and can change between builds.

#### Byte Order

A multi-byte value has to be laid out in memory in some order. **Little-endian** systems store the least significant byte at the lowest address; **big-endian** systems store the most significant byte first.

```
std::uint32_t value = 0x12345678;

address:         +0    +1    +2    +3
little-endian:   78    56    34    12      (x86, and ARM as normally configured)
big-endian:      12    34    56    78      (network protocols, some older architectures)
```

Byte order is invisible until bytes cross a boundary: writing binary files, sending data over a network, or reading a format defined on another architecture. Network protocols use big-endian, called *network byte order*.

```cpp
if (std::endian::native == std::endian::little) { /* ... */ }   // <bit>, C++20
auto swapped = std::byteswap(value);                            // C++23
```

#### Practice

- Print the address of a global, a local, a `static` local, and a heap allocation. Observe that they fall in different regions.
- Write a function that swaps two integers through pointers, and another through references.
- Walk an array with a pointer instead of an index.
- Inspect an off-by-one loop on paper. Repair it and run boundary tests with -fsanitize=address -g. Explain why a clean run does not prove correctness.
- Print the bytes of a `std::uint32_t` one at a time through an `unsigned char*` to discover your machine's byte order.

<a id="c24"></a>

### RAII and Resource Management

#### The Central Idiom of C++

A **resource** is anything that must be released after use: heap memory, a file handle, a network socket, a mutex lock, a database connection.

**RAII** stands for *Resource Acquisition Is Initialization*. The name is awkward; the idea is simple:

- Acquire the resource in a **constructor**.
- Release it in the **destructor**.
- Let scope decide when that happens.

Because destructors run automatically on every exit path, including early returns and exceptions, the resource cannot leak.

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

Compare with the manual version, where every exit path needs its own `fclose` and any exception leaks the handle.

#### RAII in the Standard Library

You will mostly *use* RAII types, not write them.

| Resource | RAII type |
|---|---|
| Heap array | `std::vector`, `std::string` |
| Single heap object | `std::unique_ptr`, `std::shared_ptr` |
| File | `std::ifstream`, `std::ofstream` |
| Mutex lock | `std::lock_guard`, `std::unique_lock`, `std::scoped_lock` |
| Thread | `std::jthread` |

```cpp
std::mutex m;

void update() {
    std::lock_guard lock{m};     // locks here
    modify_shared_state();
}                                // unlocks here, even if modify_shared_state throws
```

> **Interview**: "What is RAII?" Binding a resource's lifetime to an object's lifetime. The constructor acquires, the destructor releases, and because destructors run deterministically at scope exit, including during exception unwinding, cleanup is guaranteed. It is the reason C++ needs neither a garbage collector nor a `finally` block.

> **Interview**: "Does C++ have garbage collection?" No. Destruction is deterministic: you know exactly when an object dies. That allows RAII to manage every kind of resource, not just memory.

#### Practice

- Write a `Stopwatch` class whose constructor records the start time and whose destructor prints the elapsed time. Use it to time a block of code.
- Write a `Fraction` class that keeps itself in lowest terms. Decide what its invariant is and make sure no public function can break it.
- Add `const` to every member function that can take it. Then pass your object by `const&` to a function and confirm everything still compiles.
- Create three `Trace` objects in nested scopes and predict the order of the output.

<a id="c32"></a>

### Smart Pointers and Ownership

#### Ownership

The **owner** of a resource is the piece of code responsible for releasing it. Most memory bugs are ownership bugs: nobody frees the memory (a leak), two owners both free it (a double free), or someone uses it after the owner released it (use after free).

Modern C++ makes ownership visible in the type system.

| Type | Meaning |
|---|---|
| `T` (a value) | I contain this object directly. |
| `std::unique_ptr<T>` | I am the sole owner of this heap object. |
| `std::shared_ptr<T>` | I am one of several owners. The object dies with the last of us. |
| `std::weak_ptr<T>` | I can check whether a shared object still exists, without keeping it alive. |
| `T&`, `T*` | I am borrowing this. Someone else owns it and keeps it alive. |

All smart pointers live in the `<memory>` header.

#### `std::unique_ptr`

A `unique_ptr` owns one heap object and deletes it when the `unique_ptr` is destroyed.

```cpp
#include <memory>

auto w = std::make_unique<Widget>(arg1, arg2);   // allocate and construct
w->draw();                                       // use it like a pointer
(*w).draw();
if (w) { /* non-null */ }
Widget* raw = w.get();                           // borrow the raw pointer; ownership stays with w
```

It has **no overhead**: it is the same size as a raw pointer, and the generated code matches hand-written `new` and `delete`.

A `unique_ptr` cannot be copied, because then two objects would own the same memory. It can be **moved**, which transfers ownership.

```cpp
auto a = std::make_unique<Widget>();
auto b = a;                  // error: copy constructor is deleted
auto c = std::move(a);       // ownership moves to c; a is now null
```

Other operations:

```cpp
c.reset();                       // delete the object now; c becomes null
c.reset(new Widget);             // delete the old object and take a new one
Widget* released = c.release();  // give up ownership WITHOUT deleting; the caller must delete
```

#### Using `unique_ptr`

**Factories** return it to hand ownership to the caller:

```cpp
std::unique_ptr<Shape> make_shape(std::string_view kind) {
    if (kind == "circle") return std::make_unique<Circle>(1.0);
    if (kind == "square") return std::make_unique<Square>(1.0);
    return nullptr;
}
```

**Polymorphic collections** store it:

```cpp
std::vector<std::unique_ptr<Shape>> shapes;
shapes.push_back(std::make_unique<Circle>(2.0));
```

**Class members** of this type make the class move-only automatically, with no special member functions to write.

**Custom deleters** let it manage things other than `new`-allocated memory:

```cpp
struct FileCloser {
    void operator()(std::FILE* f) const { std::fclose(f); }
};
using FilePtr = std::unique_ptr<std::FILE, FileCloser>;

FilePtr file{std::fopen("data.txt", "r")};     // fclose runs automatically
```

> **Best practice**: `std::unique_ptr` is the default smart pointer. Reach for `shared_ptr` only when you can explain why there are several owners.

#### `std::shared_ptr`

A `shared_ptr` allows several owners. It keeps a **reference count**, and the object is deleted when the count reaches zero.

```cpp
auto a = std::make_shared<Widget>();    // count = 1
{
    auto b = a;                         // count = 2 (copying shares ownership)
    std::cout << a.use_count();         // 2
}                                       // b destroyed: count = 1
                                        // when a is destroyed: count = 0, Widget deleted
```

#### Inside `shared_ptr`

A `shared_ptr` holds two pointers: one to the object and one to a **control block** on the heap.

```
 shared_ptr a ──┬──▶ [ Widget object ]
                └──▶ [ control block: strong count = 2, weak count = 0, deleter ]
 shared_ptr b ──┘    (b points at the same two things)
```

| Cost | Detail |
|---|---|
| Size | Two pointers (16 bytes) |
| Allocation | A control block in addition to the object |
| Copying | An atomic increment, and an atomic decrement when the copy dies |

`std::make_shared` allocates the object and the control block together in one allocation, which is faster and keeps them adjacent in memory.

> **Pitfall**: Never build two `shared_ptr`s from the same raw pointer. Each creates its own control block, and the object gets deleted twice.
> ```cpp
> Widget* raw = new Widget;
> std::shared_ptr<Widget> p1{raw};
> std::shared_ptr<Widget> p2{raw};   // UB: double delete when both die
> ```
> Using `make_shared` and copying the resulting `shared_ptr` avoids the problem entirely.

> **Interview**: "Is `shared_ptr` thread-safe?" The reference count is: different threads may copy and destroy *their own* `shared_ptr` instances that point to the same object. The pointed-to object gets no protection, and neither does a single `shared_ptr` variable that several threads read and write. Those need a mutex, or `std::atomic<std::shared_ptr<T>>` *(C++20)*.

#### Reference Cycles and `std::weak_ptr`

If two objects hold `shared_ptr`s to each other, neither count can reach zero. Both leak.

```cpp
struct Node {
    std::shared_ptr<Node> next;
    std::shared_ptr<Node> prev;     // creates a cycle with next
};

auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;
b->prev = a;        // a and b now keep each other alive forever
```

A `weak_ptr` observes a shared object **without owning it**. It does not affect the strong count.

```cpp
struct Node {
    std::shared_ptr<Node> next;
    std::weak_ptr<Node> prev;       // back-pointer does not own: no cycle
};
```

To use a `weak_ptr` you must first try to promote it to a `shared_ptr`:

```cpp
std::weak_ptr<Widget> observer = some_shared;

if (auto locked = observer.lock()) {    // a shared_ptr if the object is alive, otherwise null
    locked->draw();                     // the object cannot die while locked exists
}
```

Typical uses: parent pointers in trees, observers and listeners, and caches that should not keep their entries alive.

#### `enable_shared_from_this`

An object sometimes needs to hand out a `shared_ptr` to itself, for instance to register for a callback. Writing `std::shared_ptr<T>(this)` would create a second control block. Instead:

```cpp
class Session : public std::enable_shared_from_this<Session> {
public:
    void start() {
        auto self = shared_from_this();     // shares ownership with the existing shared_ptrs
        register_callback([self] { self->on_data(); });
    }
    void on_data();
};
```

The object must already be owned by a `shared_ptr` when `shared_from_this` is called.

#### Passing Smart Pointers to Functions

Choose the parameter type by what the function does with the object's **lifetime**.

| The function... | Parameter | 
|---|---|
| Only uses the object | `Widget&` or `const Widget&` (or `Widget*` if it may be null) |
| Takes over ownership | `std::unique_ptr<Widget>` by value |
| Will keep a share of ownership | `std::shared_ptr<Widget>` by value |
| Might replace which object the caller's pointer owns | `std::unique_ptr<Widget>&` |

```cpp
void draw(const Widget& w);                    // most functions look like this
void adopt(std::unique_ptr<Widget> w);         // caller writes adopt(std::move(ptr))

auto p = std::make_unique<Widget>();
draw(*p);
adopt(std::move(p));                           // p is null afterward
```

> **Best practice**: A function that just uses an object should not mention smart pointers in its signature. Taking `const std::shared_ptr<Widget>&` when `const Widget&` would do needlessly restricts callers to one ownership scheme.

#### Raw Pointers Still Have a Role

Raw pointers and references are the right tool for **non-owning** access. What modern C++ forbids is *owning* through a raw pointer.

| Do | Do not |
|---|---|
| `void render(const Scene* scene);` | `Scene* scene = new Scene;` |
| `Node* parent_;` as a back-pointer to an owner | `delete ptr;` in application code |

#### The Pimpl Idiom

**Pimpl** ("pointer to implementation") hides a class's private members behind a pointer so that they are absent from the header.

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

Changes to `Impl` no longer force every user of `widget.h` to recompile, and the class's binary layout stays stable across library versions. The price is one heap allocation and one pointer hop per access.

#### Implementing `unique_ptr`

Writing a minimal `unique_ptr` is a popular interview exercise because it tests RAII, move semantics, and the special member functions at once.

```cpp
template <typename T>
class UniquePtr {
public:
    explicit UniquePtr(T* p = nullptr) noexcept : ptr_{p} {}
    ~UniquePtr() { delete ptr_; }

    UniquePtr(const UniquePtr&) = delete;
    UniquePtr& operator=(const UniquePtr&) = delete;

    UniquePtr(UniquePtr&& other) noexcept : ptr_{other.release()} {}
    UniquePtr& operator=(UniquePtr&& other) noexcept {
        if (this != &other) reset(other.release());
        return *this;
    }

    T& operator*() const { return *ptr_; }
    T* operator->() const noexcept { return ptr_; }
    T* get() const noexcept { return ptr_; }
    explicit operator bool() const noexcept { return ptr_ != nullptr; }

    T* release() noexcept { return std::exchange(ptr_, nullptr); }
    void reset(T* p = nullptr) noexcept { delete std::exchange(ptr_, p); }

private:
    T* ptr_;
};
```

`std::exchange(a, b)` sets `a` to `b` and returns the old value of `a`. It is the idiomatic tool for move operations.

#### Summary

| Question | Answer |
|---|---|
| Does the object fit on the stack and have scope-bound lifetime? | Use a plain value. No pointer needed. |
| Need heap allocation with one owner? | `std::unique_ptr` |
| Truly several owners with independent lifetimes? | `std::shared_ptr` |
| Need to observe a shared object without extending its life? | `std::weak_ptr` |
| Just need access to something another part of the code owns? | Reference or raw pointer |

#### Practice

- Convert a program that uses `new` and `delete` to `unique_ptr`. Confirm with AddressSanitizer that nothing leaks.
- Build a doubly linked list of `shared_ptr` nodes with a cycle. Show the leak by printing in the node destructor, then fix it with `weak_ptr`.
- Implement `UniquePtr` from memory, then extend it with a simple `make_unique` equivalent.
- Implement a simplified `SharedPtr` with a heap-allocated reference count. Handle copy, move, and destruction.

<a id="c25"></a>

### Copy Semantics

#### Objects Are Values

Copying a value type such as a vector of integers produces a logically independent value. Copying a handle may share a resource. Some types forbid copying altogether.

```cpp
std::vector<int> a{1, 2, 3};
std::vector<int> b = a;      // b is a separate vector with its own buffer
b.push_back(4);              // a is unchanged
```

#### The Two Copy Operations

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

If you write neither, the compiler generates both. The generated versions copy each data member in turn.

#### Shallow and Deep Copies

Memberwise copying is right for most classes. It is wrong for a class that manages a resource through a raw pointer, because it copies the *pointer*, not the thing pointed to. That is a **shallow copy**.

```cpp
class Buffer {
public:
    explicit Buffer(std::size_t n) : size_{n}, data_{new int[n]{}} {}
    ~Buffer() { delete[] data_; }
private:
    std::size_t size_;
    int* data_;
};

void demo() {
    Buffer a{10};
    Buffer b = a;     // compiler-generated copy: b.data_ == a.data_
}                     // b's destructor frees the array; then a's destructor frees it AGAIN
```

```
shallow copy                         deep copy
 a.data_ ──┐                          a.data_ ──▶ [ 0 0 0 0 ]
           ├──▶ [ 0 0 0 0 ]
 b.data_ ──┘                          b.data_ ──▶ [ 0 0 0 0 ]
```

A **deep copy** duplicates the resource so each object owns its own.

#### The Rule of Three

> If a class needs a custom destructor, copy constructor, or copy assignment operator, it almost certainly needs all three.

When a destructor releases an owned raw resource, review the memberwise copy. A custom destructor alone does not prove that copying must change.

```cpp
class Buffer {
public:
    explicit Buffer(std::size_t n) : size_{n}, data_{new int[n]{}} {}

    ~Buffer() { delete[] data_; }

    Buffer(const Buffer& other) : size_{other.size_}, data_{new int[other.size_]} {
        std::copy(other.data_, other.data_ + size_, data_);
    }

    Buffer& operator=(const Buffer& other) {
        if (this != &other) {                    // guard against self-assignment
            int* fresh = new int[other.size_];   // allocate first: if this throws, *this is untouched
            std::copy(other.data_, other.data_ + other.size_, fresh);
            delete[] data_;
            data_ = fresh;
            size_ = other.size_;
        }
        return *this;
    }

private:
    std::size_t size_;
    int* data_;
};
```

Points to notice in the assignment operator:

- It returns `*this` by reference so that `a = b = c` works.
- It handles `x = x` without destroying its own data.
- It allocates the new buffer *before* releasing the old one, so a failed allocation leaves the object intact.

#### Copy and Swap

A tidy way to write assignment is to reuse the copy constructor:

```cpp
class Buffer {
public:
    // ... constructors and destructor as before ...

    friend void swap(Buffer& a, Buffer& b) noexcept {
        std::swap(a.size_, b.size_);
        std::swap(a.data_, b.data_);
    }

    Buffer& operator=(Buffer other) {    // parameter taken BY VALUE: the copy happens here
        swap(*this, other);              // take the copy's contents
        return *this;
    }                                    // other's destructor frees our old data
private:
    std::size_t size_ = 0;
    int* data_ = nullptr;
};
```

If the copy throws, the assignment never starts, so the target is unchanged. Self-assignment works with no special case. The cost is that it always allocates, even when the existing buffer could have been reused.

#### Disabling Copies

Some objects should not be copied at all: a file handle, a mutex, a thread. Delete the copy operations.

```cpp
class Connection {
public:
    Connection(const Connection&) = delete;
    Connection& operator=(const Connection&) = delete;
};
```

<a id="c26"></a>

### Move Semantics

#### The Problem Moves Solve

Copying a large object is expensive. Often the source is about to be destroyed anyway, so duplicating its contents is wasted work.

```cpp
std::vector<std::string> load_lines();

std::vector<std::string> lines = load_lines();   // the function's result is a temporary
```

**Moving** transfers the internals from one object to another instead of duplicating them. For a vector that means copying three pointers and nulling out the source, regardless of how many elements it holds.

```
before the move                       after the move
 source ──▶ [ big heap buffer ]        source ──▶ (empty)
 target ──▶ (empty)                    target ──▶ [ big heap buffer ]
```

#### Lvalues and Rvalues

To know when moving is safe, the language distinguishes two kinds of expressions.

| | Lvalue | Rvalue |
|---|---|---|
| Informally | Has a name and a lasting identity | A temporary, or something about to expire |
| Can you take its address? | Yes | No |
| Examples | `x`, `v[0]`, `*p`, `obj.member` | `42`, `x + y`, `make_widget()`, `std::string("hi")` |

An rvalue is about to disappear and nothing else can refer to it, so taking its resources is safe.

The full taxonomy has three leaf categories. You should recognize the names:

- **lvalue**: a named object.
- **prvalue** ("pure rvalue"): a temporary result such as `x + 1` or a function returning by value.
- **xvalue** ("expiring value"): an object that has been marked as movable, such as the result of `std::move(x)`.

*Rvalue* means prvalue or xvalue.

#### Rvalue References

An **rvalue reference**, written `T&&`, binds only to rvalues. That lets a function overload on whether its argument is a temporary.

```cpp
void take(const std::string& s);   // accepts anything; must not modify
void take(std::string&& s);        // chosen for rvalues; may steal from s

std::string name = "Ada";
take(name);                  // lvalue: first overload
take(std::string("Bob"));    // rvalue: second overload
take(name + "!");            // rvalue: second overload
```

#### `std::move`

`std::move` does not move anything. It is a cast that turns an lvalue into an rvalue, which tells the compiler "I am done with this object; you may take its contents."

```cpp
std::string a = "a long string that lives on the heap";
std::string b = std::move(a);     // move constructor runs: b takes a's buffer

// a is now in a "valid but unspecified" state. You may assign to it or destroy it.
a = "reused";                     // fine
```

Standard library objects generally remain valid with unspecified values after a move unless a stronger contract applies. Respect operation preconditions. For example, check that a vector is nonempty before calling `front`. User-defined types need their own documented guarantees.

> **Pitfall**: `std::move` on a `const` object silently **copies**. A move needs to modify its source, and a `const` source cannot be modified, so overload resolution falls back to the copy constructor.

#### Move Constructor and Move Assignment

A class gains move support by adding two more special member functions.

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

The move operations take the pointer and reset the source, so the source's destructor has nothing to free.

#### Why `noexcept` Matters on Moves

During reallocation, vector implementations typically copy existing elements when a move might throw and copying is available. A move-only type may still have to move. If that move throws, the usual strong guarantee can be lost.

> **Best practice**: Prefer generated moves. Declare custom moves `noexcept` when no exception can escape. A false promise can terminate the program.

#### The Rule of Five

With moves added, a resource-managing class has five special member functions to consider:

1. Destructor
2. Copy constructor
3. Copy assignment
4. Move constructor
5. Move assignment

If you define any one of them, think about all five.

The compiler's rules for generating them automatically are worth knowing:

| If you declare... | Then the compiler... |
|---|---|
| Nothing | Generates all five |
| A destructor or either copy operation | Does **not** generate the move operations. "Moves" fall back to copies. |
| Either move operation | **Deletes** the copy operations. The class becomes move-only unless you add them. |

So adding a destructor to a class, even an empty one, turns off its implicit moves.

#### The Rule of Zero

> Classes that do not directly manage a resource should declare **none** of the five.

Give your class members that manage themselves, and the compiler-generated functions will be correct.

```cpp
class Buffer {
public:
    explicit Buffer(std::size_t n) : data_(n) {}
private:
    std::vector<int> data_;      // the vector handles copy, move, and destruction
};
```

This version is shorter than the hand-written one, has no bugs, and copies and moves optimally.

> **Best practice**: Aim for the Rule of Zero. Compose your classes from `std::vector`, `std::string`, `std::unique_ptr`, and other RAII types. Write the five special functions only in the rare low-level class whose entire job is to manage one resource.

> **Interview**: "Explain the Rule of Three, Five, and Zero." Three: destructor, copy constructor, copy assignment go together. Five: add move constructor and move assignment. Zero: prefer designs where you write none, by using RAII members. Expect a follow-up asking you to implement them for a simple string or buffer class.

#### Moves You Get for Free

Returning a local variable by value moves it automatically (or elides the operation entirely). You do not write `std::move`.

```cpp
std::vector<int> make() {
    std::vector<int> v(1000);
    return v;                // moved or elided automatically
}
```

> **Pitfall**: Writing `return std::move(v);` is a pessimization. It blocks the compiler from eliding the copy altogether and gains nothing.

#### Sink Parameters

When a function will store its argument, take the parameter by value and move it into place:

```cpp
class Person {
public:
    explicit Person(std::string name) : name_{std::move(name)} {}
private:
    std::string name_;
};

std::string n = "Ada";
Person a{n};                 // one copy (into the parameter), one move
Person b{std::move(n)};      // two moves, zero copies
Person c{"Grace"};           // one construction, one move
```

One function serves callers who want to keep their string and callers who want to give it away.

> **Pitfall**: A named rvalue reference is itself an lvalue. Inside `void f(std::string&& s)`, the expression `s` has a name, so passing it on copies unless you write `std::move(s)`.

#### Copy Elision

Often the compiler does not copy or move at all: it constructs the object directly in its final location.

```cpp
Widget make_widget() { return Widget{}; }    // unnamed temporary
Widget w = make_widget();                    // no copy, no move: guaranteed since C++17

Widget make_named() {
    Widget result;
    result.configure();
    return result;                           // named local: elision is allowed and usual, not guaranteed
}
```

| Case | Name | Status |
|---|---|---|
| Returning an unnamed temporary | RVO | **Guaranteed** since C++17 |
| Returning a named local | NRVO | Permitted. Compilers do it when every `return` names the same variable. |

When NRVO cannot apply, the return falls back to a move.

#### When a Move Is Just a Copy

Moving only helps types that own something separate from themselves. For a type whose data is all stored inline, a move is the same as a copy.

| Type | Cost of a move |
|---|---|
| `std::vector`, `std::string` (long), `std::unique_ptr`, `std::map` | A few pointer assignments |
| `int`, `double`, a struct of plain numbers | Same as a copy |
| `std::array<int, 1000>` | Copies all 1000 elements |
| `std::string` (short, stored inline) | Copies the small buffer |

> **Interview**: "What does `std::move` do?" It casts its argument to an rvalue reference. It generates no code by itself. The actual transfer is done by the move constructor or move assignment operator that the cast causes to be selected.

#### Practice

- Write the `Buffer` class with all five special member functions. Put a print statement in each. Then create, copy, move, assign, and return buffers, predicting which function runs each time.
- Compare relocation of a copyable Buffer with and without a nonthrowing move constructor. Distinguish transfers of existing elements from construction of the new one.
- Replace the raw buffer with a vector and omit the five user declarations. Explicitly writing `= delete` would forbid operations. Compare ordinary value behavior and document the moved-from contract.
- Predict the output: `std::string a = "x"; const std::string b = "y"; auto c = std::move(a); auto d = std::move(b);`. Which were moved and which copied?

<a id="c28"></a>

### Object Layout

#### Size and Alignment

Every type has a **size** (`sizeof`) and an **alignment** (`alignof`). Alignment is a power of two; an object must be placed at an address that is a multiple of its alignment. For fundamental types, alignment usually equals size.

| Type | Typical size | Typical alignment |
|---|---|---|
| `char`, `bool` | 1 | 1 |
| `short` | 2 | 2 |
| `int`, `float` | 4 | 4 |
| `double`, `long long`, pointers | 8 | 8 |

> **Under the hood**: CPUs read aligned data more efficiently. A misaligned value can straddle two cache lines, and some architectures fault on misaligned access outright. So compilers place every object at a suitably aligned address.

#### Padding

To keep each member aligned, the compiler inserts unused **padding** bytes into structs. The rules:

1. Each member is placed at the next offset that is a multiple of its alignment.
2. The struct's alignment is the largest alignment of any member.
3. The struct's size is rounded up to a multiple of its alignment, so that arrays of it stay aligned.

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

```
Loose:  a  .  .  .  .  .  .  .  b  b  b  b  b  b  b  b  c  c  c  c  .  .  .  .     24 bytes
Tight:  b  b  b  b  b  b  b  b  c  c  c  c  a  .  .  .                             16 bytes
```

Same members, a third less memory. Across a million objects that is 8 MB, and more objects fit in each cache line.

> **Best practice**: When the size of a struct matters, order its members from largest alignment to smallest.

> **Interview**: "What is `sizeof` of this struct, and why?" Walk through the offsets applying the three rules. Then offer the reordering that shrinks it.

#### What Else Affects Size

- An **empty class** has size 1, so that distinct objects have distinct addresses.
- Member functions and static members add nothing to the size of an object.
- A class with any **virtual function** carries a hidden pointer (8 bytes on 64-bit systems), placed at the start of the object.
- A derived object contains its base class's members first, then its own.

Compilers offer `#pragma pack` to remove padding for matching binary formats. Packed members may be misaligned, which is slow or unsafe on some hardware. Reading the bytes and copying fields out is the more portable approach.

#### Trivially Copyable Types

For distinct suitable complete objects of the same trivially copyable type, copying the representation with std::memcpy can reproduce the value. Check the type trait. Padding, pointers and byte order make native object bytes a poor interchange format. Encode fields explicitly.

```cpp
static_assert(std::is_trivially_copyable_v<Tight>);
static_assert(!std::is_trivially_copyable_v<std::string>);   // owns heap memory
```

[Course map](#course-map) · [Next studio](#p6)

<a id="p6"></a>

## Part 06 · Build reusable components and ordered reports

### Studio • Represent a collection and its policies

An ID names a product. A position names a place in a sequence. Mixing the two creates bugs when sorting. Store an owning key in an ordered map for the first implementation. The natural iteration order satisfies the output contract. A hash table would require a separate sorting step. Compare both using the same data later.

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

The special low-stock report orders by quantity then ID. It prints PIN, BOLT, NUT. Keep the normal report ordered by ID. The generic callable changes the filter without requiring a class hierarchy. The loop reads map entries by reference. The returned rows own their strings.

**Proof obligation.** A sorting predicate must implement a strict weak ordering. A row cannot precede itself. If A precedes B and B precedes C then A precedes C. Equivalence, defined as neither preceding the other, must also be transitive. Try `<=` on a single row and you already have a counterexample. Comparing counts first and breaking ties by ID is lexicographic ordering over two ordered fields.

**Exit task.** Replace integers with the previous Balance. Before adding a new key, validate a change on a temporary. Test that `MISSING -2` leaves the map empty. Reading with `operator[]` can insert a default object, so use `find` when presence matters. Next, implement the same report using a lambda with a runtime threshold and a named callable. Compare diagnostics when the predicate accepts a string instead of an integer. For transfer, rank tied runners deterministically without changing their original records.

<a id="c35"></a>

### Standard Library Containers

#### The Container Families

| Family | Containers | Underlying structure |
|---|---|---|
| Sequence | `vector`, `array`, `deque`, `list`, `forward_list` | Arrays and linked lists |
| Ordered associative | `map`, `set`, `multimap`, `multiset` | Balanced binary search tree (red-black tree) |
| Unordered associative | `unordered_map`, `unordered_set` and their `multi` forms | Hash table |
| Adapters | `stack`, `queue`, `priority_queue` | Wrappers over another container |

#### Complexity at a Glance

| Container | Index access | Insert or erase at end | Insert or erase in middle | Find by value or key |
|---|---|---|---|---|
| `vector` | O(1) | Amortized O(1) | O(n) | O(n) |
| `deque` | O(1) | O(1) at both ends | O(n) | O(n) |
| `list` | None | O(1) | O(1) given an iterator | O(n) |
| `map`, `set` | None | n/a | O(log n) | O(log n) |
| `unordered_map`, `unordered_set` | None | n/a | O(1) average, O(n) worst | O(1) average, O(n) worst |

#### Sequence Containers

**`std::vector`** is the default. Its elements are contiguous, which makes it the fastest container to traverse by a wide margin.

**`std::deque`** ("deck") is a double-ended queue stored as a sequence of fixed-size blocks. It offers O(1) insertion and removal at both ends and O(1) indexing, but its elements are not contiguous. Use it for queues.

**`std::list`** is a doubly linked list. Each element is a separate heap node holding two pointers plus the value. Insertion and removal anywhere are O(1) once you have an iterator, and iterators stay valid when other elements change. Traversal is slow because each step follows a pointer to an unrelated memory location.

> **Under the hood**: Linked lists look good in complexity tables and lose in practice. A `vector` insert in the middle is O(n), but it is a single memory move over cache-friendly contiguous data, and finding the insertion point in a list is O(n) pointer chasing anyway. Measure before choosing `list`; `vector` usually wins up to surprisingly large sizes.

#### `std::map` and `std::set`

A `map` stores key-value pairs sorted by key. A `set` stores unique keys only. Both are balanced trees: every operation is O(log n), and iteration visits elements in sorted order.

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

> **Pitfall**: `map[key]` **inserts** a default-constructed value when the key is absent. A lookup like `if (ages["Bob"] == 0)` silently adds Bob to the map. To look without inserting, use `find`, `contains`, or `at` (which throws if the key is missing). For the same reason, `operator[]` cannot be used on a `const` map.

Keys must be comparable with `<`, or you supply a comparator. Keys are `const` once inserted; to change one, erase and reinsert.

Ordered containers also support range queries:

```cpp
auto it = ages.lower_bound("C");     // first element whose key is not less than "C"
```

#### `std::unordered_map` and `std::unordered_set`

These are **hash tables**. They give average O(1) lookup, insertion, and removal, with no ordering.

```cpp
#include <unordered_map>

std::unordered_map<std::string, int> word_count;
for (const auto& word : words) ++word_count[word];     // here the auto-insert of operator[] is what we want
```

How they work:

```
key ──▶ hash function ──▶ large number ──▶ modulo bucket count ──▶ bucket index

buckets:  [0] ─▶ ("fig", 1)
          [1]
          [2] ─▶ ("pear", 3) ─▶ ("kiwi", 2)      two keys landed in one bucket: a collision
          [3] ─▶ ("plum", 5)
```

- Each key is hashed to pick a **bucket**. Keys in the same bucket form a short linked list.
- The **load factor** is elements divided by buckets. When it passes a limit (1.0 by default), the table **rehashes**: it allocates more buckets and redistributes every element.
- Rehashing invalidates iterators. Call `reserve(n)` up front when you know the size.
- If many keys collide, operations degrade toward O(n). A good hash function prevents that.

To use your own type as a key, provide equality and a hash:

```cpp
struct Point {
    int x, y;
    bool operator==(const Point&) const = default;
};

struct PointHash {
    std::size_t operator()(const Point& p) const noexcept {
        std::size_t h1 = std::hash<int>{}(p.x);
        std::size_t h2 = std::hash<int>{}(p.y);
        return h1 ^ (h2 + 0x9e3779b97f4a7c15ULL + (h1 << 6) + (h1 >> 2));   // mix the two hashes
    }
};

std::unordered_map<Point, std::string, PointHash> labels;
```

#### `map` or `unordered_map`?

| | `std::map` | `std::unordered_map` |
|---|---|---|
| Lookup | O(log n) | O(1) average |
| Iteration order | Sorted by key | Arbitrary |
| Range queries (`lower_bound`) | Yes | No |
| Key requirement | `<` | Hash function and `==` |
| Worst case | O(log n), always | O(n) with bad hashing |

> **Best practice**: Use `unordered_map` for plain key lookup. Use `map` when you need sorted order, range queries, or guaranteed worst-case behavior.

> **Interview**: "How is `std::map` implemented? `std::unordered_map`?" A red-black tree, giving O(log n) operations and sorted iteration. A hash table with separate chaining, giving average O(1) with O(n) worst case, plus rehashing when the load factor is exceeded. Be ready to discuss collisions and why a good hash matters.

#### Container Adapters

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

`pop()` returns nothing on all three; read the element with `top()` or `front()` first.

#### Iterator Invalidation

| Container | After insertion | After erasure |
|---|---|---|
| `vector`, `string` | All invalid if it reallocated; otherwise those at or after the insertion point | Those at or after the erased element |
| `deque` | All iterators invalid | All invalid, unless erasing at an end |
| `list`, `map`, `set` | None | Only iterators to the erased element |
| `unordered_map`, `unordered_set` | All iterators invalid if it rehashed (references to elements stay valid) | Only iterators to the erased element |

#### Choosing a Container

1. Start with `std::vector`.
2. Need lookup by key? `std::unordered_map`, or `std::map` if order matters.
3. Need uniqueness or membership tests? `std::unordered_set` or `std::set`.
4. Need to add and remove at both ends? `std::deque`.
5. Need the smallest or largest item repeatedly? `std::priority_queue`.
6. Size fixed at compile time? `std::array`.

For small or read-mostly data, a sorted `std::vector` searched with binary search often outperforms the tree and hash containers because of cache locality. C++23 packages that idea as `std::flat_map` and `std::flat_set`.

#### Practice

- Count word frequencies in a text with `unordered_map`, then print the ten most common words.
- Solve "two sum" (find two numbers adding to a target) in O(n) with a hash map.
- Use a `priority_queue` to find the k largest elements of a stream.
- Time inserting a million integers at the front of a `vector`, a `deque`, and a `list`. Then time summing each. Explain the results.

<a id="c36"></a>

### Iterators

#### The Idea

An **iterator** is an object that points at an element of a container and knows how to move to the next one. Iterators are what let one `std::sort` or `std::find` work with many different containers.

```cpp
std::vector<int> v{10, 20, 30};

auto it = v.begin();     // points at the first element
*it;                     // 10: dereference to reach the element
++it;                    // advance to the next element
it != v.end();           // end() is ONE PAST the last element; never dereference it
```

Every container exposes a **half-open range** `[begin, end)`: `begin` is included, `end` is not. An empty container has `begin() == end()`.

A range-based `for` loop is shorthand for an iterator loop:

```cpp
for (auto it = v.begin(); it != v.end(); ++it) { use(*it); }
for (auto& x : v) { use(x); }        // the same thing
```

#### Iterator Categories

Different data structures support different movements, so iterators come in tiers. Each tier adds abilities.

| Category | Can do | Provided by |
|---|---|---|
| Input / output | Single pass, read or write | Streams |
| Forward | Multi-pass, `++` | `forward_list`, `unordered_map`, `unordered_set` |
| Bidirectional | Also `--` | `list`, `map`, `set` |
| Random access | Also `it + n`, `it[n]`, `<` | `deque` |
| Contiguous *(C++20)* | Also guarantees elements are adjacent in memory | `vector`, `array`, `string` |

Algorithms state which category they need. `std::sort` needs random access, which is why it does not work on `std::list` (use the member function `list::sort`).

#### Useful Tools

```cpp
v.cbegin(), v.cend();                 // const iterators: read-only access
v.rbegin(), v.rend();                 // reverse iterators: walk backward

auto third = std::next(v.begin(), 2); // a new iterator, 2 steps ahead
auto dist = std::distance(v.begin(), third);   // 2
std::advance(third, -1);              // move an iterator in place
```

<a id="c34"></a>

### Lambdas and Callable Objects

#### Lambda Expressions

A **lambda** is an unnamed function written right where it is used.

```cpp
auto add = [](int a, int b) { return a + b; };
add(2, 3);     // 5

std::vector<int> v{5, 2, 8, 1};
std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });   // descending order
```

The parts of a lambda:

```
[captures](parameters) -> return_type { body }
```

The return type is normally deduced and left out. If there are no parameters, the parentheses may be omitted: `[] { return 42; }`.

#### Captures

The **capture list** says which variables from the surrounding scope the lambda can use, and whether it gets a copy or a reference.

```cpp
int threshold = 10;
int count = 0;

auto by_value = [threshold](int x) { return x > threshold; };   // a copy, taken when the lambda is created
auto by_ref   = [&count](int x) { if (x > 0) ++count; };        // refers to the original variable

threshold = 100;
by_value(50);       // true: the lambda still holds its copy of 10
```

| Capture | Meaning |
|---|---|
| `[]` | Captures nothing |
| `[x]` | Copies `x` |
| `[&x]` | References `x` |
| `[=]` | Copies every local variable the body uses |
| `[&]` | References every local variable the body uses |
| `[x, &y]` | Mixed |
| `[this]` | Captures the enclosing object's `this` pointer |
| `[*this]` | Copies the whole enclosing object *(C++17)* |
| `[p = std::move(ptr)]` | **Init capture**: creates a new member from any expression *(C++14)* |

Values captured by copy are `const` inside the lambda unless you add `mutable`:

```cpp
auto counter = [n = 0]() mutable { return ++n; };
counter();   // 1
counter();   // 2
```

Init capture is the way to move a move-only object into a lambda:

```cpp
auto data = std::make_unique<Buffer>(1024);
auto task = [data = std::move(data)] { process(*data); };
```

#### What a Lambda Really Is

The compiler turns each lambda into an unnamed class with an `operator()`. The captures become data members.

```cpp
auto is_big = [threshold](int x) { return x > threshold; };

// The compiler generates something equivalent to:
class Lambda_1 {
public:
    explicit Lambda_1(int t) : threshold_{t} {}
    bool operator()(int x) const { return x > threshold_; }
private:
    int threshold_;
};
```

That explains several facts at once:

- Every lambda has its own unique type, so you store one with `auto`.
- `sizeof` of a lambda is the size of its captures.
- Calling a lambda is a plain, inlinable member function call. Lambdas have no run-time overhead.
- A lambda that captures nothing converts to an ordinary function pointer.

#### Dangling Captures

A reference capture does not extend the lifetime of what it refers to.

```cpp
std::function<int()> make_counter() {
    int count = 0;
    return [&count] { return ++count; };     // UB when called: count is gone
}

std::function<int()> make_counter_fixed() {
    return [count = 0]() mutable { return ++count; };   // the lambda owns its own count
}
```

> **Best practice**: Capture by reference (`[&]`) only when the lambda is used immediately and does not outlive the current scope, such as when passing it to an algorithm. If the lambda is stored, returned, or handed to another thread, capture by value or move things in.

> **Pitfall**: `[=]` inside a member function does not copy the members. It captures `this`, so the lambda holds a pointer to the object and dangles if the object dies first. C++20 deprecates this implicit capture; write `[this]` or `[*this]` to say which you mean.

#### Generic Lambdas

With `auto` parameters, a lambda's call operator becomes a template:

```cpp
auto less_by_size = [](const auto& a, const auto& b) { return a.size() < b.size(); };

std::vector<std::string> words{"pear", "fig", "banana"};
std::sort(words.begin(), words.end(), less_by_size);    // fig pear banana
```

#### Storing and Passing Callables

A **callable** is anything that can be invoked with `()`: functions, function pointers, lambdas, and objects with `operator()`.

| Way to hold a callable | Cost | Use when |
|---|---|---|
| `auto f = [...] {...};` | None | Local use |
| Template parameter (`template <typename F> void run(F f)`) | None; inlined | Algorithms and performance-sensitive code |
| Function pointer (`int (*)(int)`) | Indirect call | Interfacing with C; no captures allowed |
| `std::function<int(int)>` | Indirect call, possible heap allocation | Storing callbacks whose type varies at run time |

```cpp
#include <functional>

template <typename F>
void repeat(int n, F action) {                 // zero overhead
    for (int i = 0; i < n; ++i) action(i);
}

class Button {
public:
    void on_click(std::function<void()> handler) { handler_ = std::move(handler); }
    void click() { if (handler_) handler_(); }
private:
    std::function<void()> handler_;            // can hold any callable with this signature
};
```

`std::function` uses **type erasure**: it hides the concrete type of the callable behind a uniform interface. That flexibility has a price in indirection and prevents inlining, so keep it out of hot loops.

> **Interview**: "What is the difference between a lambda and `std::function`?" A lambda is an object of a unique compiler-generated class; calling it is direct and inlinable. `std::function` is a general-purpose wrapper that can hold any callable with a matching signature, at the cost of an indirect call and possibly an allocation. A lambda can be stored *in* a `std::function`, but they are not the same thing.

#### Useful Patterns

**Custom comparators and predicates** are the everyday use:

```cpp
struct Person { std::string name; int age; };
std::vector<Person> people;

std::sort(people.begin(), people.end(),
          [](const Person& a, const Person& b) { return a.age < b.age; });

auto adult = std::find_if(people.begin(), people.end(),
                          [](const Person& p) { return p.age >= 18; });
```

**Immediately invoked lambdas** initialize a `const` variable that needs several statements to compute:

```cpp
const std::string mode = [&] {
    if (config.debug) return std::string{"debug"};
    if (config.profile) return std::string{"profile"};
    return std::string{"release"};
}();                                   // the trailing () calls it at once
```

#### Practice

- Sort a vector of strings by length, then alphabetically within the same length, using one lambda.
- Write `make_multiplier(int factor)` that returns a lambda. Why must the capture be by value?
- Write a counter lambda with `mutable` and an init capture. Copy the lambda and show the copies count independently.
- Print `sizeof` for lambdas with no captures, one `int` capture, and one `std::string` capture.

<a id="c37"></a>

### Algorithms and Ranges

#### Why Use Algorithms

The `<algorithm>` and `<numeric>` headers hold over a hundred tested, optimized functions. Compared with a hand-written loop, a call such as `std::find_if` states its purpose by name, cannot have an off-by-one error, and is often faster.

> **Best practice**: Before writing a loop, ask whether a standard algorithm already does the job.

Classic algorithms take a pair of iterators. The C++20 **ranges** versions take the container directly and are what you should write in new code:

```cpp
std::sort(v.begin(), v.end());       // classic
std::ranges::sort(v);                // ranges (C++20)
```

#### Searching and Counting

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

> **Pitfall**: Search algorithms return an iterator. Compare it against `end()` before dereferencing.

#### Sorting

```cpp
std::ranges::sort(v);                                // ascending
std::ranges::sort(v, std::greater{});                // descending
std::ranges::sort(people, {}, &Person::age);         // by a member, using a projection
std::ranges::stable_sort(people, {}, &Person::name); // keeps the order of equal elements
```

| Algorithm | Complexity | Notes |
|---|---|---|
| `sort` | O(n log n) | Not stable: equal elements may be reordered |
| `stable_sort` | O(n log n), uses extra memory | Equal elements keep their relative order |
| `partial_sort` | O(n log k) | Only the first k elements end up sorted |
| `nth_element` | O(n) average | Puts the element that belongs at position n there; smaller before it, larger after it |

A comparator must define a **strict weak ordering**. In practice: it must behave like `<`, and `comp(a, a)` must be false.

> **Pitfall**: Using `<=` in a comparator is undefined behavior and can crash `std::sort`. Always use strict `<` or `>`.
> ```cpp
> std::sort(v.begin(), v.end(), [](int a, int b) { return a <= b; });   // UB
> ```

#### Binary Search

These require the range to be **sorted** and run in O(log n).

```cpp
std::vector<int> s{1, 3, 3, 5, 8};

std::ranges::binary_search(s, 5);            // true: is it present?
auto lb = std::ranges::lower_bound(s, 3);    // first element >= 3   (index 1)
auto ub = std::ranges::upper_bound(s, 3);    // first element >  3   (index 3)
auto count = ub - lb;                        // 2: how many 3s
```

`lower_bound` is the workhorse: it finds a value, an insertion point, and the start of a run of equal elements.

#### Transforming and Copying

```cpp
std::vector<int> in{1, 2, 3};
std::vector<int> out;

std::ranges::transform(in, std::back_inserter(out), [](int x) { return x * x; });   // out: 1 4 9
std::ranges::copy_if(in, std::back_inserter(out), [](int x) { return x > 1; });     // appends 2 3

std::ranges::reverse(out);
std::ranges::fill(out, 0);
std::ranges::replace(in, 2, 20);
```

`std::back_inserter(c)` produces an output iterator that calls `c.push_back` for each value written. Writing through `out.begin()` into an empty vector would be a buffer overflow.

#### Removing and Deduplicating

```cpp
std::erase_if(v, [](int x) { return x % 2 == 0; });   // remove matching elements (C++20)

std::ranges::sort(v);                                 // unique only removes ADJACENT duplicates,
auto tail = std::ranges::unique(v);                   // so sort first
v.erase(tail.begin(), tail.end());
```

#### Numeric Algorithms

```cpp
#include <numeric>

std::vector<double> prices{1.5, 2.5, 3.0};

double total = std::accumulate(prices.begin(), prices.end(), 0.0);   // 7.0

std::vector<int> ids(5);
std::iota(ids.begin(), ids.end(), 1);        // 1 2 3 4 5

std::gcd(12, 18);                            // 6
std::lcm(4, 6);                              // 12
```

> **Pitfall**: `std::accumulate` computes in the type of its starting value. `std::accumulate(prices.begin(), prices.end(), 0)` starts with an `int`, so every addition truncates and the result is 6, not 7.0. Pass `0.0` for floating-point data.

#### Views and Pipelines *(C++20)*

A **view** is a lightweight, lazy range. It computes nothing until you iterate, and it does not own or copy the data. Views compose with `|`.

```cpp
#include <ranges>

std::vector<int> v{1, 2, 3, 4, 5, 6, 7, 8};

auto result = v
    | std::views::filter([](int x) { return x % 2 == 0; })   // 2 4 6 8
    | std::views::transform([](int x) { return x * x; })     // 4 16 36 64
    | std::views::take(3);                                   // 4 16 36

for (int x : result) std::cout << x << ' ';
```

| View | Effect |
|---|---|
| `views::filter(pred)` | Keeps elements that satisfy the predicate |
| `views::transform(fn)` | Applies a function to each element |
| `views::take(n)`, `views::drop(n)` | The first n elements; everything after the first n |
| `views::reverse` | Backward |
| `views::keys`, `views::values` | The keys or the values of a map |
| `views::iota(a, b)` | The numbers a, a+1, ..., b−1 |
| `views::enumerate`, `views::zip` *(C++23)* | Index-with-element pairs; several ranges side by side |

```cpp
for (int i : std::views::iota(0, 5)) {}                     // 0 1 2 3 4
for (const auto& name : ages | std::views::keys) {}         // the keys of a map
auto squares = v | std::views::transform(square) | std::ranges::to<std::vector>();   // materialize (C++23)
```

> **Pitfall**: Some views own data and others borrow. Check the actual owner, lifetime, cached iterators and invalidation rules before returning a pipeline.

<a id="c33"></a>

### Templates and Generic Programming

#### Why Templates

Without templates, a function that returns the larger of two values would need a separate version for every type. A **template** lets you write the code once, with the type as a parameter.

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

The entire standard library of containers and algorithms is built this way.

#### How Templates Are Compiled

A template is a recipe, not code. When you use `larger<int>`, the compiler **instantiates** the template: it stamps out a real function with `T` replaced by `int`, and then compiles that. Each distinct type gets its own copy.

Consequences:

- **No run-time cost.** `larger<int>` is exactly as fast as a hand-written `int` version.
- **Template definitions go in headers.** The compiler must see the full body wherever the template is used, in order to instantiate it. Putting the body in a `.cpp` file leads to "undefined reference" linker errors.
- **Longer compile times and larger binaries**, since every type used produces more code.
- **Errors appear at instantiation.** A template is only fully checked when used with a concrete type, which is why template error messages can be long.

> **Interview**: "Why must templates be defined in header files?" Because the compiler generates code for a template only when it sees a use with specific types, and it needs the full definition at that point. A separate `.cpp` would compile without knowing which instantiations other files need.

#### Class Templates

```cpp
template <typename T>
class Stack {
public:
    void push(T value) { items_.push_back(std::move(value)); }

    T pop() {
        T top = std::move(items_.back());
        items_.pop_back();
        return top;
    }

    bool empty() const { return items_.empty(); }

private:
    std::vector<T> items_;
};

Stack<int> numbers;
Stack<std::string> words;
```

`Stack<int>` and `Stack<std::string>` are separate, unrelated types.

**Class template argument deduction** *(C++17)* lets the compiler work out the arguments from a constructor call:

```cpp
std::vector v{1, 2, 3};          // std::vector<int>
std::pair p{1, 2.5};             // std::pair<int, double>
std::lock_guard lock{mutex};     // std::lock_guard<std::mutex>
```

#### Non-Type Parameters

A template parameter can be a compile-time value as well as a type.

```cpp
template <typename T, std::size_t N>
class FixedBuffer {
    T data_[N];
public:
    constexpr std::size_t capacity() const { return N; }
};

FixedBuffer<int, 64> buf;        // N is part of the type
```

This is how `std::array<int, 5>` knows its size with no run-time storage.

#### Specialization

A **specialization** supplies a different implementation for particular template arguments.

```cpp
template <typename T>
struct TypeName { static constexpr const char* value = "unknown"; };

template <>
struct TypeName<int> { static constexpr const char* value = "int"; };       // full specialization

template <typename T>
struct TypeName<T*> { static constexpr const char* value = "pointer"; };    // partial: any pointer type
```

Class templates can be specialized fully or partially. For function templates, prefer ordinary overloading to specialization.

#### Variadic Templates

A template can accept any number of arguments through a **parameter pack**.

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

A **fold expression** applies an operator across all the elements of a pack. Variadic templates are what power `std::make_unique`, `emplace_back`, `std::tuple`, and `std::format`.

#### Forwarding References and Perfect Forwarding

When `T` is a deduced template parameter, `T&&` is not an ordinary rvalue reference. It is a **forwarding reference** (also called a universal reference), and it binds to anything.

```cpp
template <typename T>
void wrapper(T&& arg);       // forwarding reference: T is deduced

void plain(std::string&& s); // rvalue reference: the type is fixed
```

| Argument passed to `wrapper` | `T` is deduced as | `arg` has type |
|---|---|---|
| An lvalue of type `X` | `X&` | `X&` |
| An rvalue of type `X` | `X` | `X&&` |

The first row relies on **reference collapsing**: a reference to a reference collapses to a single reference, and the result is an lvalue reference if either one was. So `X& &&` becomes `X&`.

Inside the function, `arg` has a name and is therefore an lvalue, whatever the caller passed. `std::forward<T>(arg)` restores the original category: it yields an rvalue only if the caller supplied one.

```cpp
template <typename T, typename... Args>
std::unique_ptr<T> make(Args&&... args) {
    return std::unique_ptr<T>{new T(std::forward<Args>(args)...)};
}
```

This is **perfect forwarding**: each argument reaches `T`'s constructor as an lvalue or rvalue exactly as the caller wrote it, with no extra copies.

> **Interview**: "What is the difference between `std::move` and `std::forward`?" `std::move` always casts to an rvalue; use it on an object you are finished with. `std::forward<T>` casts to an rvalue only when the original argument was an rvalue; use it only on forwarding references, to pass arguments along unchanged.

#### `auto` Parameters

A function with `auto` parameters is a template under a shorter syntax *(C++20)*:

```cpp
auto larger(const auto& a, const auto& b) { return (a < b) ? b : a; }
```

#### Compile-Time Branching with `if constexpr`

`if constexpr` *(C++17)* picks a branch at compile time. The branch not taken is discarded and need not even compile for the given type.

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

#### Type Traits

The `<type_traits>` header answers questions about types at compile time.

```cpp
std::is_integral_v<int>;                    // true
std::is_pointer_v<int*>;                    // true
std::is_same_v<int, std::int32_t>;          // true on typical platforms
std::is_trivially_copyable_v<std::string>;  // false

using A = std::remove_const_t<const int>;   // int
using B = std::decay_t<const int&>;         // int

static_assert(sizeof(void*) == 8, "64-bit platforms only");   // compile-time check with a message
```

#### Concepts *(C++20)*

A **concept** is a named requirement on template arguments. Concepts make templates state what they need, and they turn pages of template errors into one clear message.

```cpp
#include <concepts>

template <std::integral T>                  // T must be an integer type
T gcd(T a, T b) {
    while (b != 0) { T t = b; b = a % b; a = t; }
    return a;
}

gcd(12, 18);        // fine
gcd(1.5, 2.5);      // error: constraint not satisfied: double is not integral
```

Four equivalent ways to write a constraint:

```cpp
template <std::integral T> T f1(T x);
template <typename T> requires std::integral<T> T f2(T x);
template <typename T> T f3(T x) requires std::integral<T>;
auto f4(std::integral auto x);
```

**Defining your own concept** with a `requires` expression, which lists operations that must compile:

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

Frequently used standard concepts:

| Concept | Requires |
|---|---|
| `std::integral`, `std::floating_point` | An integer or floating-point type |
| `std::same_as<T, U>`, `std::convertible_to<From, To>` | Type relationships |
| `std::copyable`, `std::movable`, `std::default_initializable` | The corresponding operations |
| `std::equality_comparable`, `std::totally_ordered` | `==`, or all the comparison operators |
| `std::invocable<F, Args...>` | `F` can be called with `Args` |
| `std::ranges::range` | Has `begin()` and `end()` |

Concepts can also choose between overloads: the compiler picks the most constrained one that matches.

#### SFINAE

Before concepts, constraints were written with a technique called **SFINAE**: *Substitution Failure Is Not An Error*. When the compiler substitutes template arguments into a function signature and the result is invalid, it quietly drops that overload from consideration instead of reporting an error.

```cpp
template <typename T, typename = std::enable_if_t<std::is_integral_v<T>>>
T halve(T x) { return x / 2; }
```

`std::enable_if_t<condition>` is a valid type only when the condition is true. For a non-integral `T` the signature becomes invalid and the overload disappears.

You will see SFINAE all over C++11, 14, and 17 code. In new code, use concepts or `if constexpr`.

> **Interview**: "What is SFINAE?" The rule that an invalid template argument substitution in a function's signature removes that candidate from overload resolution instead of causing a compile error. It was the pre-C++20 mechanism for constraining templates, usually through `std::enable_if`. Concepts replace most uses.

#### Dependent Names

Inside a template, a name that depends on a template parameter is ambiguous to the compiler: it could be a type or a value. You must say `typename` when it is a type.

```cpp
template <typename Container>
void print_first(const Container& c) {
    typename Container::value_type first = *c.begin();   // typename is required here
    std::cout << first << '\n';
}
```

Using `auto` usually sidesteps the issue.

#### CRTP

The **curiously recurring template pattern** has a class derive from a template instantiated with itself. It gives compile-time polymorphism: the base can call into the derived class with no virtual dispatch.

```cpp
template <typename Derived>
class Shape {
public:
    double area() const { return static_cast<const Derived&>(*this).area_impl(); }
};

class Circle : public Shape<Circle> {
public:
    explicit Circle(double r) : r_{r} {}
    double area_impl() const { return 3.141592653589793 * r_ * r_; }
private:
    double r_;
};

template <typename T>
void print_area(const Shape<T>& s) { std::cout << s.area() << '\n'; }   // direct call, can be inlined
```

You will meet CRTP in performance-oriented libraries. Recognize it; you will rarely need to write it.

#### Template Guidelines

- Use a template when the same logic truly applies to many types. Do not make things generic "just in case".
- Constrain template parameters with concepts so that misuse fails with a readable message.
- Keep template bodies small. Move code that does not depend on the template parameter into a non-template function to limit binary growth.
- Prefer the standard library's templates to writing your own.

#### Practice

- Write a function template `clamp_to(value, lo, hi)` and constrain it with `std::totally_ordered`.
- Turn the `Stack` class template into a fixed-capacity version with a non-type parameter for the capacity.
- Write a variadic `max_of(a, b, c, ...)` using a fold expression or recursion.
- Write a concept `Numeric` satisfied by integer and floating-point types but not by `bool`, and use it to constrain an `average` function.
- Deliberately misuse a constrained and an unconstrained template and compare the error messages.

<a id="c30"></a>

### Inheritance and Polymorphism

#### Deriving a Class

**Inheritance** creates a new class from an existing one. The derived class contains everything the base class has and can add to or customize it.

```cpp
class Employee {
public:
    Employee(std::string name, double salary) : name_{std::move(name)}, salary_{salary} {}
    const std::string& name() const { return name_; }
    double salary() const { return salary_; }
private:
    std::string name_;
    double salary_;
};

class Manager : public Employee {
public:
    Manager(std::string name, double salary, int reports)
        : Employee{std::move(name), salary}, reports_{reports} {}   // construct the base part first
    int reports() const { return reports_; }
private:
    int reports_;
};

Manager m{"Grace", 150'000, 8};
m.name();       // inherited
m.reports();    // added
```

Public inheritance models an **is-a** relationship: a `Manager` is an `Employee` and can be used wherever an `Employee` is expected.

A derived class cannot access the base's `private` members. `protected` members are accessible to derived classes but not to outside code.

#### Construction and Destruction Order

Creating a derived object runs, in order:

1. The base class constructor
2. The derived class's member initializers, in declaration order
3. The derived class's constructor body

Destruction runs in exactly the reverse order. An object is built from the base outward and torn down from the outside in.

#### Virtual Functions

By default, which function gets called is decided at compile time from the *declared* type of the variable. A **virtual function** defers the decision to run time, based on the *actual* type of the object.

```cpp
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;                   // pure virtual: no implementation here
    virtual std::string name() const { return "shape"; }
};

class Circle : public Shape {
public:
    explicit Circle(double r) : r_{r} {}
    double area() const override { return 3.141592653589793 * r_ * r_; }
    std::string name() const override { return "circle"; }
private:
    double r_;
};

class Square : public Shape {
public:
    explicit Square(double s) : s_{s} {}
    double area() const override { return s_ * s_; }
    std::string name() const override { return "square"; }
private:
    double s_;
};

void describe(const Shape& s) {                         // works for any Shape, including future ones
    std::cout << s.name() << " with area " << s.area() << '\n';
}

describe(Circle{1.0});     // circle with area 3.14159
describe(Square{2.0});     // square with area 4
```

This is **run-time polymorphism**: one interface, many implementations, selected while the program runs. `describe` was written once and works with shapes that do not exist yet.

Polymorphism only works through a **reference or pointer** to the base class.

#### `override` and `final`

```cpp
class Base {
public:
    virtual void draw() const;
    virtual void resize(int w, int h);
};

class Derived : public Base {
public:
    void draw() const override;              // verified by the compiler
    void resize(int w, int h) final;         // overrides, and forbids further overriding
    void draw() override;                    // error: no base function matches (missing const)
};

class Leaf final : public Derived {};        // no class may derive from Leaf
```

Without `override`, a small signature mismatch silently creates a new, unrelated function instead of overriding.

> **Best practice**: Write `virtual` in the base class and `override` in every derived class. Never write both on the same function.

#### Abstract Classes and Interfaces

A **pure virtual function** (`= 0`) has no implementation in the base and must be overridden. A class with at least one is **abstract**: you cannot create an object of it.

A class made up entirely of pure virtual functions plays the role of an **interface**:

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

Code that depends on `Logger&` can be handed any implementation. That is the basis of testable, loosely coupled design.

#### Virtual Destructors

```cpp
class Base {
public:
    ~Base() { std::cout << "~Base\n"; }        // NOT virtual
};

class Derived : public Base {
public:
    ~Derived() { std::cout << "~Derived\n"; }
private:
    std::vector<int> data_ = std::vector<int>(1000);
};

Base* p = new Derived;
delete p;               // UB. In practice only ~Base runs, and data_ is leaked.
```

Deleting a derived object through a base pointer is undefined behavior unless the base destructor is virtual. With a virtual destructor, the correct chain runs: `~Derived`, then `~Base`.

> **Best practice**: For a base interface intended for ordinary deletion through a base pointer, provide a public virtual destructor. To prevent deletion through that interface, consider a protected nonvirtual destructor.

> **Interview**: "Why do base classes need a virtual destructor?" So that `delete` through a base pointer dispatches to the most-derived destructor. Without it the behavior is undefined; typically the derived part is never destroyed and its resources leak.

#### How Virtual Dispatch Works

For each class with virtual functions, the compiler builds one table of function pointers, the **vtable**. Each object of such a class holds a hidden pointer to its class's table, the **vptr**.

```
 Circle object                     vtable for Circle
┌─────────────┐                  ┌──────────────────────┐
│ vptr        │ ───────────────▶ │ &Circle::~Circle     │
├─────────────┤                  │ &Circle::area        │
│ r_          │                  │ &Circle::name        │
└─────────────┘                  └──────────────────────┘

 Square object                     vtable for Square
┌─────────────┐                  ┌──────────────────────┐
│ vptr        │ ───────────────▶ │ &Square::~Square     │
├─────────────┤                  │ &Square::area        │
│ s_          │                  │ &Square::name        │
└─────────────┘                  └──────────────────────┘
```

A call such as `shape.area()` compiles to three steps:

1. Load the vptr from the object.
2. Load the function address from a fixed slot in the vtable.
3. Call through that address.

The costs:

| Cost | Detail |
|---|---|
| Memory | One pointer per object (8 bytes), one vtable per class |
| Time | Two extra memory loads and an indirect call |
| Optimization | The compiler usually cannot inline the call, which is the larger cost in tight loops |

When the compiler can prove the actual type, for example because the class is `final` or the object was created in the same function, it replaces the virtual call with a direct one. This is called **devirtualization**.

> **Interview**: "How are virtual functions implemented?" Describe the vtable and vptr as above. Mention that the vptr is set by each constructor, that `sizeof` grows by one pointer, and that the main performance cost is lost inlining.

#### Virtual Calls in Constructors and Destructors

```cpp
class Base {
public:
    Base() { init(); }                 // calls Base::init, NOT Derived::init
    virtual void init() { std::cout << "Base::init\n"; }
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void init() override { std::cout << "Derived::init\n"; }
};

Derived d;      // prints Base::init
```

While the `Base` constructor runs, the `Derived` part does not exist yet, so the object behaves as a `Base`. The same holds in destructors, in reverse. Calling a *pure* virtual function this way is undefined behavior.

> **Best practice**: Do not call virtual functions from constructors or destructors.

#### Object Slicing

Copying a derived object into a base-typed variable copies only the base part. The derived part is **sliced** off.

```cpp
void show_by_value(Employee e);      // takes a copy
void show_by_ref(const Employee& e);

Manager m{"Grace", 150'000, 8};
show_by_value(m);     // sliced: the function receives a plain Employee
show_by_ref(m);       // fine: still a Manager underneath

std::vector<Employee> staff;
staff.push_back(m);   // sliced: the vector holds plain Employee objects
```

To store mixed derived types in a container, hold pointers:

```cpp
std::vector<std::unique_ptr<Shape>> shapes;
shapes.push_back(std::make_unique<Circle>(1.0));
shapes.push_back(std::make_unique<Square>(2.0));

for (const auto& s : shapes) std::cout << s->area() << '\n';
```

> **Best practice**: Pass and store polymorphic objects by reference or pointer, never by value.

#### Overloading, Overriding, and Hiding

| Term | Meaning | Resolved |
|---|---|---|
| **Overloading** | Same name, different parameters, same scope | Compile time |
| **Overriding** | A derived class replaces a base `virtual` function with the same signature | Run time |
| **Hiding** | A derived class declares a name that also exists in the base; *all* base functions of that name become invisible | Compile time |

```cpp
class Base {
public:
    void log(int x);
    void log(std::string_view s);
};

class Derived : public Base {
public:
    using Base::log;         // without this line, the two base overloads are hidden
    void log(double x);
};
```

#### `dynamic_cast` and RTTI

`dynamic_cast` converts a base pointer or reference to a derived type, checking at run time that the object really is of that type.

```cpp
void inspect(Shape* s) {
    if (auto* c = dynamic_cast<Circle*>(s)) {
        // s points to a Circle (or something derived from Circle); c is usable
    }
}
```

On failure the pointer form returns `nullptr` and the reference form throws `std::bad_cast`. It works only on polymorphic types and relies on **run-time type information (RTTI)** stored alongside the vtable.

Frequent use of `dynamic_cast` suggests the design is fighting itself. A chain of "if it's a circle... else if it's a square..." is usually better expressed as a virtual function.

#### Multiple Inheritance

A class may have more than one base class. Inheriting from several pure interfaces is common and harmless. Inheriting data from several bases can produce the **diamond problem**:

```cpp
struct Device           { int id; };
struct Printer : Device {};
struct Scanner : Device {};
struct Copier  : Printer, Scanner {};

Copier c;
c.id = 1;               // error: ambiguous. Copier contains TWO Device subobjects.
```

```
without virtual inheritance        with virtual inheritance
   Device      Device                      Device
     │           │                        ╱      ╲
  Printer     Scanner                 Printer   Scanner
      ╲       ╱                           ╲      ╱
       Copier                              Copier
```

**Virtual inheritance** makes the two paths share a single base subobject:

```cpp
struct Printer : virtual Device {};
struct Scanner : virtual Device {};
struct Copier  : Printer, Scanner {};    // one Device
```

It costs extra indirection and complicates construction. Most codebases avoid the situation by limiting multiple inheritance to interfaces.

#### Static and Dynamic Polymorphism

Virtual functions are one way to write code that works with many types. Templates are another.

| | Dynamic (virtual functions) | Static (templates, overloading) |
|---|---|---|
| Decided | At run time | At compile time |
| Cost per call | Indirect call, rarely inlined | None: fully inlined |
| Mixed types in one container | Yes | No (without extra machinery) |
| New types without recompiling callers | Yes | No |
| Code size | One function | One copy per type used |
| Requires a common base class | Yes | No |

Use virtual functions when the type is not known until run time, as with plugins, user-selected behavior, or heterogeneous collections. Use templates when the type is known at compile time and speed matters.

<a id="c31"></a>

### Object-Oriented Design in Practice

#### The Four Pillars

Interviewers ask for these by name.

| Principle | Meaning | In C++ |
|---|---|---|
| **Encapsulation** | Bundle data with the code that maintains it, and hide the internals | `private` members, public member functions |
| **Abstraction** | Expose what something does, not how | Abstract base classes, clean public interfaces |
| **Inheritance** | Build a type as a specialization of another | `class Derived : public Base` |
| **Polymorphism** | One interface, many implementations | Virtual functions (run time); templates and overloading (compile time) |

#### Prefer Composition

**Composition** means a class *has* another object as a member. **Inheritance** means a class *is* a kind of another.

```cpp
class Car {
    Engine engine_;                   // a car HAS an engine
    std::array<Wheel, 4> wheels_;
};
```

Inheritance is the tightest coupling in the language: the derived class depends on the base's interface *and* its implementation details, and a change to the base affects every derived class.

> **Best practice**: Use public inheritance only for a true is-a relationship in which the derived class can stand in for the base everywhere. For reusing code, use composition.

The standard test is the **Liskov substitution principle**: if code works correctly with a `Base`, it must work correctly when handed any `Derived`. A classic failure is deriving `Square` from `Rectangle`. Code that sets width and height independently on a `Rectangle` breaks when given a `Square`, so a square is not substitutable for a rectangle even though the geometry suggests it should be.

#### SOLID in Brief

| Principle | One-line meaning |
|---|---|
| **S**ingle responsibility | A class should have one reason to change. |
| **O**pen/closed | Add behavior by adding code (a new derived class), not by editing working code. |
| **L**iskov substitution | Derived classes must be usable through the base interface without surprises. |
| **I**nterface segregation | Prefer several small interfaces to one large one. |
| **D**ependency inversion | Depend on abstractions, not on concrete classes. |

Dependency inversion in practice: instead of creating its collaborators, a class receives them through its constructor.

```cpp
class OrderService {
public:
    explicit OrderService(Logger& logger) : logger_{logger} {}
    void place(const Order& order) { logger_.write("order placed"); }
private:
    Logger& logger_;      // any Logger: console, file, or a test double
};
```

This is called **dependency injection**, and it is what makes a class testable in isolation.

#### Guidelines for Class Hierarchies

- Keep hierarchies shallow. Deep ones are hard to follow.
- Make base classes abstract and keep data out of interfaces.
- Specify the deletion policy for every polymorphic base.
- Make a polymorphic base class non-copyable to rule out slicing; provide a virtual `clone()` function if copies are needed.
- Do not change default argument values when overriding: defaults are chosen at compile time from the static type, while the function body is chosen at run time, and the mismatch is confusing.

#### Practice

- Build a `Shape` hierarchy with `Circle`, `Rectangle`, and `Triangle`. Store them in a `std::vector<std::unique_ptr<Shape>>` and print the total area.
- Review deletion through a base pointer with a nonvirtual base destructor on paper. Explain the undefined behavior. Restore virtual destruction and test the defined destruction order.
- Print `sizeof` for a class with and without a virtual function.
- Call a virtual function from a base constructor and explain the output.
- Write a `Logger` interface with a console and a file implementation, and inject it into another class through its constructor.

<a id="c44"></a>

### Idioms and Design Patterns

An **idiom** is a technique specific to a language. A **design pattern** is a reusable solution to a common design problem. These are the ones you are most likely to use or be asked about.

#### Core C++ Idioms

| Idiom | In one sentence |
|---|---|
| **RAII** | Tie every resource to an object whose destructor releases it. |
| **Rule of Zero** | Build classes from self-managing members so you write no special member functions. |
| **Copy-and-swap** | Implement assignment by copying into a temporary, then swapping. |
| **Pimpl** | Hide implementation details behind a pointer to keep them out of the header. |
| **CRTP** | Pass the derived class to its base as a template argument for compile-time polymorphism. |
| **Type erasure** | Hide many concrete types behind one uniform interface, as `std::function` does. |
| **Erase-remove** | Remove elements from a container with `std::remove` followed by `erase`. |

#### Factory

A **factory** creates objects without the caller naming the concrete class. It returns ownership through a `unique_ptr`.

```cpp
std::unique_ptr<Logger> make_logger(const Config& config) {
    if (config.log_to_file) return std::make_unique<FileLogger>(config.log_path);
    return std::make_unique<ConsoleLogger>();
}
```

#### Strategy

**Strategy** makes a piece of behavior replaceable. Classic object-oriented code uses an interface with several implementations. In modern C++ a callable is often enough:

```cpp
class Sorter {
public:
    using Compare = std::function<bool(int, int)>;
    explicit Sorter(Compare cmp) : cmp_{std::move(cmp)} {}
    void sort(std::vector<int>& v) const { std::sort(v.begin(), v.end(), cmp_); }
private:
    Compare cmp_;
};

Sorter descending{[](int a, int b) { return a > b; }};
```

When the strategy is fixed at compile time, a template parameter does the same with no indirection. That is how `std::sort` takes its comparator.

#### Observer

**Observer** lets objects subscribe to events from another object.

```cpp
class Button {
public:
    void subscribe(std::function<void()> callback) { callbacks_.push_back(std::move(callback)); }
    void click() const { for (const auto& cb : callbacks_) cb(); }
private:
    std::vector<std::function<void()>> callbacks_;
};
```

The hard part is lifetime: a subscriber may be destroyed while still registered. Solutions include returning a subscription object that unregisters in its destructor (RAII again), or holding subscribers as `weak_ptr`.

#### Singleton

A **singleton** is a class with exactly one instance, reachable globally.

```cpp
class Registry {
public:
    static Registry& instance() {
        static Registry r;         // created on first use; initialization is thread-safe
        return r;
    }
    Registry(const Registry&) = delete;
    Registry& operator=(const Registry&) = delete;
private:
    Registry() = default;
};
```

This form is called the *Meyers singleton*. Know how to write it, because interviewers ask. Use it rarely: a singleton is a global variable with extra steps. It hides dependencies and makes code hard to test. Passing the object to whoever needs it (dependency injection) is usually the better design.

#### Visitor with `std::variant`

When the set of types is fixed and the set of operations grows, a `variant` with `std::visit` replaces the classic visitor pattern and its class hierarchy:

```cpp
struct Circle { double r; };
struct Rect   { double w, h; };
using Shape = std::variant<Circle, Rect>;

double area(const Shape& s) {
    return std::visit(overloaded{
        [](const Circle& c) { return 3.141592653589793 * c.r * c.r; },
        [](const Rect& r)   { return r.w * r.h; },
    }, s);
}
```

| | Virtual functions | `std::variant` and `visit` |
|---|---|---|
| Adding a new type | Easy: add a class | Must update every visitor |
| Adding a new operation | Must edit every class | Easy: write a function |
| Storage | Usually on the heap, via pointers | Inline, by value |
| Set of types | Open | Closed |

[Course map](#course-map) · [Next studio](#p7)

<a id="p7"></a>

## Part 07 · Analyze algorithms and data structures

### Studio • Predict the cost before choosing the structure

Suppose a clerk receives a million sorted product IDs and ten requests. Another clerk receives a million *unsorted* IDs and one request. Sorting costs work up front. Who can use binary search immediately? Who might finish faster by scanning once? State the workload before picking an algorithm.

### Counting work

Choose an input size and an operation. For a scan of n keys, count comparisons. For text, include the characters compared. For external files, count blocks transferred. A model that treats a megabyte string comparison as one operation may answer the wrong question.

For nonnegative costs, `T(n) ∈ O(f(n))` means there are fixed positive constants c and n₀ such that `T(n) ≤ c f(n)` for every n at least n₀. For `3n + 7` choose c = 4 and n₀ = 7. Ω gives a lower bound, Θ gives both. These symbols describe bounds. Specify separately whether you mean worst case, expected cost under a distribution, or amortized cost across operations.

| Work for n items | n = 1,024 | If n doubles |
|---|---:|---|
| log₂ n | 10 | Add one |
| n | 1,024 | Multiply by two |
| n log₂ n | 10,240 | Slightly more than double |
| n² | 1,048,576 | Multiply by four |
| 2ⁿ | Over 300 decimal digits | Square the previous value |

**Amortization.** Model a vector that doubles when full. To reach 9 elements it relocates 1 + 2 + 4 + 8 = 15 existing elements. The geometric sum before n insertions finishes below 2n, plus n writes of new elements. With constant-cost moves this yields constant amortized append even though one append can cost linear time. Doubling is an example policy. Repeatedly requesting exactly one extra slot can destroy this argument.

**Expected cost.** In a chained hash table with m buckets and n keys, uniform independent bucket choices put n/m keys per bucket on average. Sum n indicator variables, each with expectation 1/m. That average tells you little about one pathological bucket. Compare a constant hash function against a normal hash in a toy benchmark on 1,000 locally generated keys. Count equality calls. The answer must stay the same.

### Binary search from a proof

Given a sorted range, locate the first element at least as large as the target. Maintain a half-open interval [lo, hi). Every position below lo is too small. Every position at or above hi is large enough. If the middle is small, discard it and everything before it. Otherwise keep the middle as a possible answer by setting hi to it.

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

Trace `[2, 4, 4, 9, 11]` for target 4. The successive triples (lo, hi, mid) are (0,5,2), (0,2,1), (0,1,0). The answer is index 1. Each step shrinks the interval, including length one. At termination both boundaries agree. The answer may equal the size, so check before dereferencing. The test compares two implementations across many small cases. This is differential testing, and it complements the proof.

**Mutation lab.** Replace `lo = mid + 1` with `lo = mid` on paper. For one element smaller than the target, the loop never progresses. Change `<` to `<=` instead. The search now returns the first *greater* element. Write the shortest distinguishing test.

### Constructing structures from invariants

| Structure | Invariant | Operation to implement | Test that reveals a mistake |
|---|---|---|---|
| Singly linked list | Each node owns its successor, last points nowhere | Reverse by detaching the next link before redirecting it | Reverse twice, verify original order and node identities |
| Circular queue | Head denotes first item, count distinguishes full from empty | Insert at (head + count) modulo positive capacity | Fill, pop twice, wrap, drain |
| Binary search tree | Left keys smaller, right keys larger under a unique-key policy | Delete a two-child node using its in-order successor | Delete root, compare in-order traversal with a set |
| Binary min-heap | Parent no greater than either child | Append then sift up using (i−1)/2 while i > 0 | Drain and compare with sorted input |
| Disjoint sets | Parent links form a forest, roots point to themselves | Union smaller tree under larger, compress visited paths | Repeated union must preserve component count |

For a tree with height h, lookup follows one root-to-leaf path and costs O(h). Inserting ascending keys into an ordinary unbalanced tree creates a chain. A balanced tree keeps height logarithmic by restoring shape after updates. For a heap, siblings need no order. That explains why the smallest item is cheap to access while searching for an arbitrary ID can be linear.

**Worked ring.** With capacity 3, enqueue A, B, C. Head is 0 and count is 3. Remove A and B, leaving head 2 and count 1. Insert D at (2+1) mod 3 = 0, then E at 1. Physical order is D E C. Logical order is C D E. If your implementation keeps only equal read and write positions, show why full and empty are ambiguous.

### Sorting as decomposition

Merge sort splits into halves until each range contains at most one item. Repeatedly take the smaller front item from two sorted halves. On ties take the left to preserve the order of equivalent records. Every emitted item is no greater than any remaining item, so induction proves sortedness. Both halves lose exactly one element in total per step, so no records disappear. Merging [2a,5] with [2b,3] yields [2a,2b,3,5]. There are about log₂ n levels and at most n emissions per level. A reusable scratch vector costs O(n) extra storage.

A comparison sort of n distinct keys must distinguish n! orders. A binary decision tree of height h has at most 2ʰ leaves, so h ≥ log₂(n!). At least half the factors are at least n/2, giving a lower bound proportional to n log n for large n. Counting sort escapes the comparison model by indexing a frequency array. For quantities 0 through 10,000, ask when clearing 10,001 counters dominates sorting 20 rows.

### Graphs and shortest paths

Model storage rooms as vertices and one-way doors as edges. An adjacency list uses O(V+E) storage. A matrix uses O(V²) cells but checks one edge directly. For equal edge costs, breadth-first search processes vertices in nondecreasing distance. Mark each vertex on discovery so two parents cannot queue it twice.

```mermaid
flowchart LR
    A["0 Receiving"] --> B["1 Racks"]
    A --> C["2 Packing"]
    B --> D["3 Dispatch"]
    C --> D
    D --> A
```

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

The queue changes from [0] to [1,2], then [2,3], [3], []. Vertex 4 is unreachable. The start has distance zero and remains visited because an optional holding zero is engaged. Each reachable vertex enters once and each outgoing edge is examined once. Including initialization, time is O(V+E). Record a parent on discovery and follow parents backward to recover a route. Validate the starting index and all edges if the entire graph must be well formed. The example only touches reachable edges.

**Choosing a traversal.** Depth-first search follows a branch to exhaustion before backtracking. Keep unseen, active and finished states. In a directed dependency graph an edge to an active ancestor reveals a cycle. In a DAG, reverse finishing order gives a topological order. Alternatively count incoming edges, repeatedly remove a zero-incoming vertex and decrement its successors. If vertices remain but none are eligible, some remaining dependency chain repeats a vertex.

**Weighted routes.** Give 0→1 cost 9, 0→2 cost 2 and 2→1 cost 1. Fewest hops now loses. Dijkstra's algorithm starts with distance 0 at the source and a min-heap of candidate distances. Pop the least candidate, skip stale entries and relax each outgoing edge by offering the sum if smaller. Guard the addition against overflow. With nonnegative costs, a later route through a farther frontier cannot improve a settled vertex. A negative edge breaks this proof. In the example the heap holds (2,2) and (9,1), then (3,1) and (9,1). The old 9 becomes stale.

### Dynamic programming and counterexamples

Pack exactly six items using boxes of capacities 1, 3 and 4 with no unused space. Taking the largest first gives 4+1+1. Two boxes of 3 win. A single counterexample disproves a universal greedy rule.

Let best[x] be the fewest boxes that exactly hold x. Removing the last box of size s leaves x−s. If that remainder had a better packing, replacing it would improve the whole packing. This optimal substructure gives `best[x] = min(1 + best[x−s])` over feasible sizes, with best[0] = 0. Evaluate smaller x first.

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

For k sizes and target T this takes O(kT) time and O(T) storage. T may be huge compared with the number of digits in its spelling. The table is pseudo-polynomial. Without size 1, represent impossible states explicitly. Keep the chosen last size to reconstruct the solution. Require strictly positive sizes so reconstruction terminates.

**Exit task.** Implement an ID prefix index by sorting a snapshot and using lower bound followed by a scan while keys start with the prefix. Compare against a full scan on duplicate queries, empty prefixes and absent keys. Report build time separately from query time. Extend the rooms program to return the shortest route, then implement exact box packing with unreachable targets. Explain the loop invariant, progress measure and storage cost for each.

[Course map](#course-map) · [Next studio](#p8)

<a id="p8"></a>

## Part 08 · Connect processes, streams and persistent data

### Studio • What happens between a keystroke and a saved file?

A process has a virtual address space and operating system resources. Threads in that process share many resources, including mappings and open files, while each thread has its own execution state. Two processes may print the same numeric address for unrelated objects. The operating system maps virtual pages to physical frames, sometimes sharing frames for code or mapped files.

**Worked translation.** With 4,096-byte pages, divide virtual address 0x12345 by 0x1000. Page 0x12 has offset 0x345. If mapped to frame 0xAB, the physical address in this model is 0xAB345. A translation lookaside buffer caches translations. A missing translation there can require a page table walk. A page fault requires operating system intervention, which might supply a zero-filled page or read storage. A CPU data cache miss is a different event. Neither a page fault nor a cache miss implies the program is incorrect.

**Experiment.** Allocate a large vector within your machine's limits, initialize it, then sum every element in sequential order and in a shuffled index order. Keep the sum observable and use a wide accumulator. Count the extra index reads in the second experiment. Repeat with progressively larger working sets. You changed locality, prefetch opportunities and indexing work together. Design a third version using an ordered index array to isolate some of those effects.

### Streams, handles and failure boundaries

A C++ stream formats values and may buffer bytes. An underlying operating system handle identifies an open resource. A system call transfers control to the kernel. A successful buffered insertion does not establish that bytes reached durable storage. Check opening, writing, flushing and explicit close when failure matters. Destructors can release resources but are a poor place to report a failed final write.

**Run • replay.cpp** in a disposable directory. It creates or replaces `demo-events.txt` there.

```cpp
#include <fstream>
#include <iostream>
#include <string>

int main() {
    {
        std::ofstream out{"demo-events.txt"};
        if (!out) return 1;
        out << "BOLT 8\nBOLT -3\n";
        out.close();
        if (!out) return 2;
    }
    std::ifstream in{"demo-events.txt"};
    if (!in) return 3;
    std::string line;
    while (std::getline(in, line)) std::cout << line << '\n';
    std::cout.flush();
    return in.eof() && !in.bad() && std::cout ? 0 : 4;
}
```

Use redirection to feed that file to the Part 9 program. The resulting stock is 5. Rerun from empty. It is still 5. Append a second receipt of 8 to the input. Now it is 13. Without a unique delivery ID there is no way to distinguish a retry from a legitimate identical delivery.

### Relational thinking and transactions

A table is a set of facts with named attributes. Pick a key that identifies one fact. Product name depends on product ID. Quantity change depends on event ID. Storing the current product name in every event makes renaming ambiguous. Keep a historical name in an event only if it means the name at delivery time.

Try this independent exercise in a fresh SQLite database if available, or work through the rows on paper. This simplified ledger assumes the application has already validated each change.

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

Enable foreign key enforcement for the SQLite connection before this exercise with `PRAGMA foreign_keys = ON;`. The left join keeps NUT even when no event matches. SUM of no matching values is null and COALESCE substitutes zero. The result is BOLT 5 and NUT 0. A catalog containing known products is a different contract from a report containing only successfully touched products. Use an inner join for the latter.

A row check cannot enforce a running total across rows. Two changes −1 then +2 sum to 1 but violate a nonnegative prefix. Sequence order matters. An index costs extra writes and storage. It can accelerate a query for one product in sequence order. Compare the query plan before and after adding it.

**Transaction protocol.** For a single-writer design start a write transaction, look up the delivery ID, compare any existing payload, validate the balance, record the event and update the balance, then commit. A repeated ID with identical payload returns its recorded result. The same ID with different bytes is a conflict. Roll back on failure. Under competing writers, use isolation or a conditional update that makes the check and mutation indivisible, handle conflicts and retry the entire transaction when appropriate. Acknowledge only after a successful commit. Define explicitly whether rejected requests are recorded too.

| Failure point | Recovery question | Required test |
|---|---|---|
| Before commit | Were any partial changes visible? | Abort after the first write, reopen, verify neither change |
| After commit before reply | Can a retry duplicate the receipt? | Resend the same delivery ID |
| During snapshot replacement | Can the last complete state be recovered? | Keep a known good copy and verify counts after restart |
| During import of a truncated line | Is partial input distinguishable from a final record? | Specify a frame length or commit marker for durable logs |

Atomic replacement and durable persistence are distinct. A temporary file in the same directory, checked writes and an appropriate platform replacement operation can help readers see complete versions. Crash durability also depends on file and directory synchronization, filesystem and device behavior. Standard C++ streams alone do not specify those guarantees. Prefer a tested transactional store for the durable extension.

### Networking as another stream

A TCP connection supplies ordered bytes. A single read may contain part of a message or several messages. For a line protocol, append bytes to a bounded pending buffer, extract complete lines in a loop and retain the suffix. Decide how to handle oversized records and a final incomplete message. A blocking read waits for progress. A nonblocking one may report that no data is available yet. Readiness means you can attempt progress, not that an entire request has arrived.

**Trace.** Receive `"BO"`, `"LT 8\nN"` and `"UT 2\n"`. After the first chunk there is no record. After the second, emit BOLT and retain N. After the third, emit NUT and retain nothing. Compare with a single combined chunk. Splitting the same bytes anywhere should yield the same results. A bounded output queue applies backpressure when a slow reader cannot consume reports. Choose whether to pause input, reject work or disconnect under a documented resource limit.

**Exit task.** Implement a chunk decoder with a 64-byte maximum record, excluding newline. For every split of a two-record input compare with one-shot decoding. Add a byte-at-a-time case and an overlong line followed by a valid line. Specify whether the invalid line is discarded through the next delimiter. Explain why a timeout cannot tell a caller whether a remote write committed.

[Course map](#course-map) · [Next studio](#p9)

<a id="p9"></a>

## Part 09 · Build, test and maintain Stockroom

### Studio • Ship a small reference application

Attempt the multi-product importer before reading this implementation. The reference targets Stages 1–9. It deliberately retains no state between runs. It accepts trusted local files that fit in memory and processes input one line at a time. An arbitrarily long line can still grow a string. For bounded input use the decoder exercise in Part 8. The CLI treats one final carriage return as a line ending even without a following LF.

**Design review.** The only public entry point takes streams so the tests can run a complete session without touching disk. The domain logic is private to one translation unit. Stock quantities live in one map. Each update checks both bounds before arithmetic. A missing product appears only after acceptance. Input problems produce stable line diagnostics, while the caller receives a distinct I/O status. Build these five files in the same empty directory.

#### stock.hpp

```cpp
#ifndef STOCK_HPP
#define STOCK_HPP
#include <iosfwd>

namespace stock {
int run(std::istream& input, std::ostream& report, std::ostream& errors);
}
#endif
```

#### stock.cpp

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

#### main.cpp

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

#### tests.cpp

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

#### CMakeLists.txt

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

### Build from a clean directory

With GCC you can first check the dependency graph directly.

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -g stock.cpp tests.cpp -o stock_tests
./stock_tests
g++ -std=c++20 -Wall -Wextra -Wpedantic -g stock.cpp main.cpp -o stock
printf 'BOLT 8\nBOLT -3\n' | ./stock
```

With CMake and a single-configuration generator use the following sequence. For Visual Studio omit CMAKE_BUILD_TYPE, build with `--config Debug` and pass `-C Debug` to CTest. Specify the same configuration for installation.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build --prefix stage
```

The static library contains no `main`. Each executable supplies exactly one entry point. The public compile feature reaches both clients. Remove the library from the test link and predict the missing symbol. Restore it. Change the test data only and observe which files rebuild. Repeat in a separate Release tree. Confirm the tests still run.

### Review the implementation as a maintainer

**Ticket 17.** A supplier has 12-letter IDs. A change from `pos > 12` to `pos >= 12` passes all six checks. Add a regression test before touching production code. Use `ABCDEFGHIJKL 1` and `ABCDEFGHIJKLM 1` on consecutive lines. Require exactly the first ID in the report, error line 2 and status 1. Break the comparison deliberately, see the test fail, then restore it.

**Ticket 18.** A teammate wants to combine lookup and insertion using `items[std::string{id}]`. Construct the shortest input that changes observable behavior. Measure only after you have shown equivalence. A failed withdrawal on an unknown ID must never add an empty product.

**Ticket 19.** Add line-specific reason codes without changing the old CLI by default. Return a scoped status from the internal operation. Keep the mapping to text at the boundary. A new verbose mode needs tests for all categories, including ambiguous cases. Decide whether an invalid ID takes precedence over an invalid number.

**Architecture exercise.** The reference keeps the proof of valid quantities in one function. Replace the mapped integer with Part 4's Balance. Use the same tests to establish compatibility. Extract an event type only when a second client needs one. If parsing returns views, keep the source line alive through application or let the event own its key.

### A repeatable team workflow

1. Start with `git status` and a passing baseline. Create `git switch -c fix/id-boundary`. Keep build directories out of version control.
2. Add the failing test, record the command and failure, then patch the smallest relevant condition. Use `git diff --check` and `git diff`. Stage the intended files, inspect `git diff --cached` and commit with a message explaining the violated contract.
3. In a practice repository create two branches editing the same diagnostic. Merge them, read both versions, retain the intended behavior, remove conflict markers, test and finish the merge. Use `git merge --abort` to abandon a practice merge. Prefer a revert commit for a shared mistake. Reserve rebasing for history your team permits you to rewrite.
4. Review a change by walking one normal input and one failure from entry to output. Classify each comment as blocking correctness, question or optional simplification. Supply a reproducer for a blocker.
5. In CI run the clean configure, build and test commands on a fresh checkout. Use independent jobs for GCC Debug with ASan/UBSan, Clang Release, and MSVC Debug where available. Give each its own build folder and log. Add a separate thread diagnostic job once threads appear. Verify that a deliberate broken boundary actually fails CI.
6. Pin third-party dependencies using one project manifest and a recorded baseline or lockfile. Document the license, build options, version and upgrade test. Use a package-provided imported target so include paths and link requirements travel together. Keep the baseline exercise dependency-free.

**Pull request model.** “Accept exactly twelve letters in an ID. The old check rejected the allowed upper boundary. Added consecutive 12- and 13-letter cases to check both acceptance and error numbering. The file format and ordering stay unchanged. Tested debug and optimized builds.” Only report checks you actually performed.

**Exit task.** Hand someone a clean checkout with a one-page README containing prerequisites, commands, sample input, expected streams, exit statuses, limitations and recovery steps. Ask them to add a test without telling them which file to edit. Treat every point of confusion as documentation feedback.


**A real build failure from this chapter.** An earlier draft named the record helper `apply`. With GCC 14 the call `apply(items, line)` produced an error involving `tuple_size` inside a standard header. Why a tuple? Both arguments have types associated with namespace `std`. Argument-dependent lookup can add `std::apply` to the candidates if visible. Its forwarding parameters can bind directly, while the intended function requires a conversion to a view. Locate the first frame in your own file, list the candidate functions and conversions, then choose the specific name `apply_record`. A qualified call to a suitably named namespace also controls lookup. Which headers expose an unrelated declaration can differ across builds.

<a id="c43"></a>

### Tooling and Professional Workflow

Knowing the language is half the job. The other half is the tools that every professional team uses daily.

#### Compiler Flags

| Purpose | GCC and Clang | MSVC |
|---|---|---|
| Language standard | `-std=c++20` | `/std:c++20` |
| Warnings | `-Wall -Wextra -Wpedantic` | `/W4` |
| More warnings | `-Wshadow -Wconversion -Wnon-virtual-dtor` | `/permissive-` |
| Warnings as errors | `-Werror` | `/WX` |
| Debug information | `-g` | `/Zi` |
| Optimized build | `-O2 -DNDEBUG` | `/O2 /DNDEBUG` |

Building the same code with more than one compiler catches portability problems and gives you two independent sets of warnings.

#### Build Systems and CMake

Manual commands become awkward as dependencies grow. A **build system** tracks which files depend on which and rebuilds only what changed. **CMake** is the de facto standard for C++: you describe targets, and it generates build files for Make, Ninja, Visual Studio, or Xcode.

```cmake
cmake_minimum_required(VERSION 3.20)
project(inventory LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(inventory_core src/item.cpp src/store.cpp)
target_include_directories(inventory_core PUBLIC include)
if(MSVC)
    target_compile_options(inventory_core PRIVATE /W4)
else()
    target_compile_options(inventory_core PRIVATE -Wall -Wextra -Wpedantic)
endif()

add_executable(inventory src/main.cpp)
target_link_libraries(inventory PRIVATE inventory_core)
```

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug    # configure
cmake --build build                             # compile and link
```

| Command | Meaning |
|---|---|
| `add_executable`, `add_library` | Define a target built from source files |
| `target_include_directories` | Where the target's headers live |
| `target_link_libraries` | What the target depends on |
| `PUBLIC`, `PRIVATE`, `INTERFACE` | Whether a setting also applies to targets that link to this one |

Typical build types are `Debug` (no optimization, full debug info), `Release` (optimized), and `RelWithDebInfo` (optimized with debug info, for profiling).

A common project layout:

```
project/
├── CMakeLists.txt
├── include/project/    public headers
├── src/                source files and private headers
├── tests/              unit tests
└── build/              generated; never committed to version control
```

For third-party libraries, the main package managers are **vcpkg** and **Conan**. CMake's `FetchContent` can also download dependencies at configure time.

#### Debuggers

A debugger lets you pause a running program, step through it line by line, and inspect its state. It is far more effective than sprinkling print statements. Build with `-g` and without optimization.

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

IDEs put a graphical front end on the same operations. When a program crashes, the first thing to look at is the **backtrace**: the chain of function calls that led to the crash.

#### Sanitizers

Sanitizers instrument your program to detect bugs as it runs. They are the most effective bug-finding tools available for C++, and they cost one compiler flag.

| Sanitizer | Flag | Finds | Slowdown |
|---|---|---|---|
| AddressSanitizer | `-fsanitize=address` | Out-of-bounds access, use after free, double free, leaks | about 2× |
| UndefinedBehaviorSanitizer | `-fsanitize=undefined` | Signed overflow, bad shifts, null dereference, misaligned access | small |
| ThreadSanitizer | `-fsanitize=thread` | Data races | 5 to 15× |
| MemorySanitizer (Clang) | `-fsanitize=memory` | Reads of uninitialized memory | about 3× |

```bash
g++ -std=c++20 -g -fsanitize=address,undefined main.cpp -o app && ./app
```

AddressSanitizer and UndefinedBehaviorSanitizer can be combined. ThreadSanitizer must be used on its own. Valgrind is an older tool that finds similar memory errors without recompiling, at a much greater slowdown.

> **Best practice**: Run your tests under AddressSanitizer and UndefinedBehaviorSanitizer on every change. Teams that do this catch most memory bugs before code review.

#### Static Analysis and Formatting

- **clang-tidy** analyzes code without running it. It flags bug-prone patterns, suggests modern replacements, and can enforce the C++ Core Guidelines.
- **clang-format** reformats code to a style defined in a `.clang-format` file. Teams run it automatically so that reviews never discuss whitespace.

#### Unit Testing

A **unit test** checks one small piece of code in isolation. The most used frameworks are **GoogleTest** and **Catch2**.

```cpp
#include <gtest/gtest.h>

TEST(StackTest, PopReturnsLastPushedValue) {
    Stack<int> s;
    s.push(1);
    s.push(2);
    EXPECT_EQ(s.pop(), 2);
    EXPECT_FALSE(s.empty());
}

TEST(StackTest, NewStackIsEmpty) {
    Stack<int> s;
    EXPECT_TRUE(s.empty());
}
```

What good tests look like:

- Each test checks one behavior and has a name that says which.
- They cover edge cases: empty input, one element, the maximum, invalid input.
- They are fast and deterministic, so they can run on every build.
- They test through the public interface, not private details.

Code written with dependency injection is easy to test, because a test can substitute a fake logger, clock, or database.

#### Version Control, Review, and CI

This course uses **Git**. Expect to work on a branch, open a pull request, have teammates review it, and merge only after **continuous integration** has built the code and run the tests, usually across several compilers and with sanitizers.

Habits that make you easy to work with:

- Make small, focused changes with clear commit messages.
- Keep warnings at zero.
- Add tests with each change.
- In review, say why, not just what. On the receiving end, treat comments as being about the code.

#### Reading Legacy Code

Much professional C++ work is maintaining code written before modern practices. You will meet:

| Old style | Modern equivalent |
|---|---|
| `new` / `delete` | `std::make_unique`, containers |
| `NULL`, `0` | `nullptr` |
| `typedef` | `using` |
| C-style casts | `static_cast` and the other named casts |
| `#define` constants and macros | `constexpr`, inline functions, templates |
| Output parameters | Return values, structured bindings |
| Hand-written iterator loops | Range-based `for`, algorithms |
| `std::auto_ptr` (removed in C++17) | `std::unique_ptr` |
| `std::bind` | Lambdas |
| `enable_if` | Concepts |

Modernize gradually, with tests in place, and keep the style consistent within each file. A rewrite for its own sake is rarely welcome.

#### References You Will Use Constantly

- **cppreference.com**: the standard reference for the language and library.
- **C++ Core Guidelines**: best-practice rules maintained by Bjarne Stroustrup and Herb Sutter.
- **Compiler Explorer** (godbolt.org): see the assembly any compiler generates.
- **C++ Insights** (cppinsights.io): see what the compiler does with lambdas, range-based `for`, and templates.

#### Practice

- Create a CMake project with a library, an executable, and a test target. Build it in Debug and in Release.
- Step through a recursive function in a debugger. Inspect the call stack at the deepest point.
- Add GoogleTest or Catch2 to the project and write tests for one of your earlier classes, including edge cases.
- Run clang-tidy over your code and work through what it reports.
- Put the project under Git and write a short CI script that builds it and runs the tests with sanitizers.

[Course map](#course-map) · [Next studio](#p10)

<a id="p10"></a>

## Part 10 · Coordinate concurrent work

### Studio • Two mechanics, one remaining bearing

A lock around `count()` and a separate lock around `withdraw()` can still permit two callers to *decide* the last bearing is theirs. A successful reservation needs one public operation with a single decision point. Call that point the linearization point. Every completed operation should look as if it took effect at one instant between call and return.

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

Build with `-pthread` on GCC/Linux. Either mechanic can win. The decrement is the successful decision point. Reading zero under the same lock is the failed decision point. Each worker writes a different integer. Joining both threads before reading those integers establishes visibility. The nested scope is doing real work. Moving the final expression inside that scope could read the array while threads are writing it.

### Happens-before by construction

Sequenced-before orders actions in one thread. A release operation can synchronize with an acquire operation that observes its published value. Combine these edges transitively to obtain happens-before. For a one-time publication, a producer writes a payload, then stores true with release to an initially false atomic flag. A consumer that loads true with acquire may read that payload if nobody mutates it again. Relaxed access to the flag alone does not establish that relationship. A reusable slot needs a protocol for the next writer too.

```mermaid
flowchart TD
    A["Write payload"] --> B["Release store true"]
    B -->|observed by| C["Acquire load true"]
    C --> D["Read immutable payload"]
```

**Separate three properties.** Safety says no two customers receive the same item. Liveness says a waiting customer eventually receives an answer under stated scheduling assumptions. Throughput measures completions per unit time. One large lock may give a simple safety proof. A callback holding the lock can still block every customer.

### A queue that knows when to finish

A producer closes the queue after submitting all work. Consumers drain existing items and then receive an empty optional. The mutex protects both the queue and the closed flag. The condition variable wakes sleepers. The predicate represents the durable state.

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

The program preloads two integers so a failed allocation during setup cannot strand a waiting consumer. A real concurrent producer needs a shutdown path even on exceptions. The stop request from a `jthread` destructor by itself cannot wake this ordinary condition-variable wait. Arrange for closure before joining. Never destroy synchronization objects while users can still access them.

**Deadlock lab on paper.** Transfer A→B locks A first. Transfer B→A locks B first. Each now waits for a lock held by the other. Draw the cycle. Reject aliasing accounts, then acquire both distinct mutexes together with `std::scoped_lock`. Ensure no callback reenters while a lock is held. A consistent global lock order is another strategy if every path obeys it.

**Exit task.** Bound the queue at 16 items. Producers must wait for space or closure. Wake a producer after every pop and all blocked callers on close. Test close-before-start, full queue followed by close, multiple close calls and two consumers. Use a test deadline to expose a hang. For Stockroom, parallelize parsing only. Attach sequence numbers and apply in input order. With `A -1` then `A 1`, reversing events changes both accepted count and final value.

<a id="c41"></a>

### Concurrency

#### Threads and Processes

A **process** is a running program with its own address space. A **thread** is an independent path of execution inside a process. All threads in a process share the same heap and global data; each has its own stack and registers.

| | Process | Thread |
|---|---|---|
| Memory | Private | Shared with the other threads of the process |
| Creation cost | High | Lower |
| Communication | Pipes, sockets, shared memory | Reading and writing the same variables |
| A crash affects | That process only | The whole process |

**Concurrency** is structuring a program as several tasks that make progress in overlapping time periods. **Parallelism** is executing tasks at literally the same instant on several CPU cores. Threads provide both.

Shared memory makes threads fast to communicate and easy to get wrong.

#### Starting Threads

```cpp
#include <iostream>
#include <thread>

void work(int id) { std::cout << "worker " << id << '\n'; }

int main() {
    std::thread t{work, 1};        // starts running immediately
    t.join();                      // wait for it to finish
}
```

A `std::thread` must be either **joined** (waited for) or **detached** (left to run on its own) before it is destroyed. Otherwise its destructor calls `std::terminate`.

`std::jthread` *(C++20)* fixes that by joining automatically in its destructor. It also supports cooperative cancellation.

```cpp
void worker(std::stop_token stop) {
    while (!stop.stop_requested()) { do_some_work(); }
}

{
    std::jthread t{worker};
}   // the destructor requests a stop, then joins
```

> **Best practice**: Prefer `std::jthread`. Avoid `detach()`: a detached thread that touches objects after `main` has returned causes undefined behavior.

Arguments are **copied** into the new thread. To pass a reference, wrap it in `std::ref`, and make sure the object outlives the thread.

```cpp
void accumulate(const std::vector<int>& data, long long& result);

long long total = 0;
std::jthread t{accumulate, std::cref(data), std::ref(total)};
```

`std::thread::hardware_concurrency()` reports how many threads the hardware can run at once.

#### Data Races

A **data race** involves potentially concurrent conflicting actions on the same memory location, at least one non-atomic, with neither happening before the other. Conflicts include writes and certain lifetime changes. A data race gives undefined behavior.

```cpp
int counter = 0;

void increment() {
    for (int i = 0; i < 1'000'000; ++i) ++counter;      // data race
}

std::jthread a{increment}, b{increment};
// after both finish, counter is some unpredictable value, usually below 2,000,000
```

`++counter` is three steps at the machine level: read, add one, write back. Two threads interleave them and overwrite each other's updates.

```
Thread A: read 5            write 6
Thread B:        read 5              write 6        one increment is lost
```

> **Interview**: "What is the difference between a data race and a race condition?" A data race is the specific low-level situation defined above, and it is undefined behavior. A **race condition** is any bug in which correctness depends on timing. You can have a race condition with no data race, for example checking a balance and then withdrawing as two separately locked steps.

#### Mutexes

A **mutex** (mutual exclusion) lets only one thread at a time into a **critical section** of code.

```cpp
#include <mutex>

std::mutex m;
int counter = 0;

void increment() {
    for (int i = 0; i < 1'000'000; ++i) {
        std::lock_guard lock{m};       // locks; unlocks when lock goes out of scope
        ++counter;
    }
}
```

Never call `m.lock()` and `m.unlock()` yourself. An early return or exception between them leaves the mutex locked forever. Use the RAII lock types:

| Lock type | Use |
|---|---|
| `std::lock_guard` | The simple case: lock for one scope |
| `std::unique_lock` | Can be unlocked early, moved, and used with condition variables |
| `std::scoped_lock` *(C++17)* | Locks several mutexes at once without deadlocking |
| `std::shared_lock` with `std::shared_mutex` | Many concurrent readers, or one writer |

> **Best practice**: Keep a mutex next to the data it protects, as private members of one class, and expose only member functions that take the lock. Hold locks for as short a time as possible, and never while doing I/O or calling code you do not control.

#### Deadlock

A **deadlock** is when threads wait on each other forever.

```cpp
std::mutex a, b;

void thread1() { std::lock_guard l1{a}; std::lock_guard l2{b}; }
void thread2() { std::lock_guard l1{b}; std::lock_guard l2{a}; }   // opposite order
```

If thread 1 holds `a` while thread 2 holds `b`, each waits for the other and neither can proceed.

How to prevent it:

- Always acquire multiple mutexes in the **same order** everywhere.
- Or acquire them together: `std::scoped_lock lock{a, b};` uses a deadlock-avoidance algorithm.
- Avoid holding one lock while acquiring another when you can.
- Do not call unknown code, such as callbacks, while holding a lock.

> **Interview**: "What conditions are needed for a deadlock?" Four, all at once: mutual exclusion, hold-and-wait, no preemption, and circular wait. Breaking any one prevents deadlock; consistent lock ordering breaks circular wait.

#### Condition Variables

A **condition variable** lets a thread sleep until another thread signals that something has changed. Without one, a waiting thread would have to spin in a loop, burning CPU.

The standard example is a thread-safe queue, which is also a frequent interview task:

```cpp
#include <condition_variable>
#include <mutex>
#include <queue>

template <typename T>
class ConcurrentQueue {
public:
    void push(T value) {
        {
            std::lock_guard lock{mutex_};
            queue_.push(std::move(value));
        }
        ready_.notify_one();                 // wake one waiting consumer
    }

    T pop() {
        std::unique_lock lock{mutex_};
        ready_.wait(lock, [this] { return !queue_.empty(); });   // sleeps until the predicate is true
        T value = std::move(queue_.front());
        queue_.pop();
        return value;
    }

private:
    std::mutex mutex_;
    std::condition_variable ready_;
    std::queue<T> queue_;
};
```

`wait` atomically releases the lock and sleeps. When woken, it re-acquires the lock and re-checks the predicate.

> **Pitfall**: Always wait with a predicate. A waiting thread can wake up without any notification (a **spurious wakeup**), and a notification sent before the thread started waiting is otherwise lost. The predicate form handles both.

#### Atomics

`std::atomic<T>` makes individual operations on a value indivisible, without requiring an explicit user mutex. The implementation may use locks.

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

Atomics suit counters, flags, and statistics. For simple types they are typically lock-free and compile to single CPU instructions.

Each *single* operation is atomic. A sequence of them is not:

```cpp
if (counter.load() < limit) ++counter;       // another thread can act between the check and the increment
```

**Compare-and-swap** is the building block for doing such updates safely. It writes a new value only if the current value is still what you expected:

```cpp
int expected = counter.load();
while (expected < limit && !counter.compare_exchange_weak(expected, expected + 1)) {
    // on failure, expected is refreshed with the current value; the loop retries
}
```

Atomic operations accept a memory-ordering argument (`std::memory_order_relaxed` and others) that can relax their guarantees for speed. The default, sequentially consistent, is the safe one. Leave it alone unless you have measured a need and understand the weaker orderings thoroughly.

> **Interview**: "Does `volatile` make a variable thread-safe?" No. In C++, `volatile` only tells the compiler not to optimize away reads and writes, which is for memory-mapped hardware. It provides neither atomicity nor ordering. Use `std::atomic` or a mutex.

#### Tasks and Futures

Often you want the *result* of some work, not a thread to manage. `std::async` runs a function, possibly on another thread, and returns a `std::future` that will hold the result.

```cpp
#include <future>

std::future<int> f = std::async(std::launch::async, [] { return expensive_compute(); });

do_other_work();
int result = f.get();        // blocks until ready; rethrows any exception from the task
```

- `get()` can be called once.
- Pass `std::launch::async` explicitly. Without it, the implementation may defer the work and run it lazily inside `get()`.
- An exception thrown inside the task is stored and rethrown by `get()`. This is the simplest way to carry errors across threads.

A `std::promise` is the writing end of a future, for when you need to set the result by hand.

#### Other Tools

| Tool | Purpose |
|---|---|
| `thread_local` | A separate copy of a variable for each thread |
| `std::call_once`, `static` locals | Thread-safe one-time initialization |
| `std::counting_semaphore`, `std::latch`, `std::barrier` *(C++20)* | Limiting concurrency; waiting for a group of threads |
| Parallel algorithms: `std::sort(std::execution::par, ...)` *(C++17)* | Standard algorithms using several cores |
| Coroutines: `co_await`, `co_yield`, `co_return` *(C++20)* | Functions that can suspend and resume; the basis of asynchronous I/O libraries and generators |

Creating a thread costs tens of microseconds, so programs that run many small tasks use a **thread pool**: a fixed set of worker threads taking tasks from a shared queue. The standard library has historically not provided one (the `std::execution` framework in C++26 begins to change that), so projects use a library or write their own on top of a concurrent queue like the one above.

#### False Sharing

CPU caches work in **cache lines** of 64 bytes. When one core writes to a line, every other core's copy of that line is invalidated. If two threads repeatedly write to *different* variables that sit in the *same* cache line, they keep invalidating each other's caches and run many times slower. This is **false sharing**.

```cpp
struct Counters {
    alignas(64) std::atomic<long> a;     // each counter gets its own cache line
    alignas(64) std::atomic<long> b;
};
```

#### Guidelines

1. **Share as little as possible.** Give each thread its own data and pass results back at the end. Data that is not shared needs no lock.
2. **Share immutable data freely.** Concurrent reads of data nobody writes are safe.
3. **Protect what you must share** with a mutex, and document which mutex guards which data.
4. **Prefer high-level tools**: tasks, parallel algorithms, and concurrent queues over raw threads and locks.
5. **Test with ThreadSanitizer** (`-fsanitize=thread`). It detects data races at run time, including ones that have not yet caused a visible failure.

> **Pitfall**: A lambda given to a thread must not capture local variables by reference unless the thread is certain to finish before those variables go out of scope.

> **Interview**: "Is this code thread-safe?" Look for shared mutable state reached without synchronization, for check-then-act sequences, for locks taken in inconsistent orders, and for references to locals escaping into threads.

#### Practice

- Identify the unsynchronized accesses in the counter. Even a correct-looking total proves nothing. Test synchronized versions with a mutex and an atomic counter.
- Implement `ConcurrentQueue` and use it for a producer-consumer program with two producers and three consumers. Design a clean shutdown.
- Draw a lock-order cycle and remove it using `std::scoped_lock` on distinct mutexes. Test with a deadline.
- Sum a vector in independent chunks using `std::launch::async`. Handle `hardware_concurrency()` returning zero. Bound workers by useful work. Compare with a sequential sum.
- Build each of these with `-fsanitize=thread` and read the reports.

[Course map](#course-map) · [Next studio](#p11)

<a id="p11"></a>

## Part 11 · Measure and improve performance

### Studio • Measure the entire promise

A performance claim needs a workload, a comparison and a correctness check. “Hashing is faster” omits the cost of sorting the report, the distribution of product IDs, the mix of reads and writes and how much memory you may use.

**Run • measure.cpp** with `-O2 -DNDEBUG`. The same generated events drive both implementations. Each result contains the complete sorted report. The timer includes table construction, counting, extraction, ordering and table destruction. It excludes generating inputs, comparing outputs and destroying the returned report.

```cpp
#include <algorithm>
#include <chrono>
#include <iostream>
#include <map>
#include <random>
#include <unordered_map>
#include <type_traits>
#include <utility>
#include <vector>

using Report = std::vector<std::pair<int, int>>;
using Tree = std::map<int, int>;
using Hash = std::unordered_map<int, int>;

template<class Table>
Report count_all(const std::vector<int>& events) {
    Table table;
    for (int key : events) ++table[key];
    Report rows(table.begin(), table.end());
    if constexpr (std::is_same_v<Table, Hash>) std::sort(rows.begin(), rows.end());
    return rows;
}

template<class Table>
auto timed(const std::vector<int>& events) {
    using Clock = std::chrono::steady_clock;
    auto start = Clock::now();
    auto rows = count_all<Table>(events);
    auto elapsed = Clock::now() - start;
    auto us = std::chrono::duration<double, std::micro>(elapsed).count();
    return std::pair{us, std::move(rows)};
}

int main() {
    std::mt19937 engine{42};
    std::uniform_int_distribution<int> key{0, 999};
    std::vector<int> events(100'000);
    for (auto& id : events) id = key(engine);
    const auto expected = count_all<Tree>(events);
    std::cout << "trial,tree_us,hash_us\n";
    for (int i = 0; i < 12; ++i) {
        auto a = i % 2 ? timed<Tree>(events) : timed<Hash>(events);
        auto b = i % 2 ? timed<Hash>(events) : timed<Tree>(events);
        if (a.second != expected || b.second != expected) return 1;
        std::cout << i << ',' << (i % 2 ? a.first : b.first)
                  << ',' << (i % 2 ? b.first : a.first) << '\n';
    }
}
```

**Interpretation.** Integer IDs and receipts of one are a simplified workload. Replacing real strings, parsing and rejected updates changes what is measured. Reuse the input file for cross-platform comparisons because a distribution need not map engine values identically across libraries. Vary distinct keys from ten to nearly one per event. Add a single dominant key. Record CPU, compiler, flags, library, sample sizes and background load. Run independent processes and retain raw data.

**Statistics by hand.** For hypothetical latencies of 2, 2, 3, 3, 50 ms the mean is 12 ms and median 3 ms. Neither describes the 50 ms stall. Report a distribution, investigate outliers and gather enough observations before discussing rare percentiles. Twelve trials are a classroom comparison. Do not infer a reliable 99th percentile from them. For paired trials, compare the ratio within each pair and inspect whether running first changes the result.

**Amdahl's law.** Suppose profiling shows counting consumes 40% of runtime. Making it four times faster leaves 0.60 + 0.40/4 = 0.70 of the original time. The total speedup is about 1.43×. Even free counting cannot beat 1/0.60 ≈ 1.67× if the rest stays fixed. A throughput improvement can still worsen memory use or tail latency.

**Performance investigation.** Build the real application with `-O2 -g`. On a Linux host with permitted profiling, run `perf record -g -- ./stock < events.txt > report.txt` and `perf report`. Inspect high-cost call paths, distinguish inclusive from self time and repeat on a larger file if the process ends too quickly. Without a profiler, time input, processing and output separately, recording the cost of the timing itself. A CPU profile can miss time spent waiting for I/O.

**Exit task.** Write a one-page decision memo. State a throughput goal, memory budget and dataset before measuring. Compare complete stdout, stderr and exit status against the baseline, including invalid lines. Change one factor, discuss a confounder and explain whether the measured difference is worth the implementation cost. A well-supported decision to keep the original is a successful result.

<a id="c42"></a>

### Performance and the Machine

#### Measure First

Intuition about performance is unreliable, even for experts. The working method is always the same:

1. Build with optimizations on (`-O2`). Timing a debug build tells you nothing.
2. **Profile** to find where the time actually goes. Tools: `perf` on Linux, Instruments on macOS, the Visual Studio profiler, VTune, Tracy.
3. Fix the biggest hotspot.
4. Measure again to confirm the fix helped.

For small pieces of code, use a benchmarking library such as Google Benchmark. It handles warm-up, repetition, and the compiler's habit of optimizing away work whose result is unused.

> **Best practice**: Write clear, simple code first. Optimize only what a profiler has shown to matter. But do not be needlessly wasteful either: passing large objects by reference and choosing a sensible container cost nothing in clarity.

#### Optimization Levels

| Flag | Meaning |
|---|---|
| `-O0` | No optimization. Fast to compile, easy to debug. The default. |
| `-Og` | Light optimization that keeps debugging pleasant |
| `-O2` | The standard choice for release builds |
| `-O3` | More aggressive, particularly loop vectorization. Not always faster. |
| `-Os` | Optimize for size |
| `-march=native` | Use every instruction your CPU supports. The binary may not run on other machines. |
| `-flto` | Link-time optimization: inlining and analysis across source files |
| `-DNDEBUG` | Disables `assert` |

An optimizing compiler inlines functions, removes dead code, keeps variables in registers, unrolls and vectorizes loops, and evaluates constants ahead of time. Trust it with the small things, and put your own effort into algorithms and data layout.

#### Algorithmic Complexity

Big-O notation describes how running time grows with input size *n*.

| Complexity | Name | Example | n = 1,000,000 |
|---|---|---|---|
| O(1) | Constant | Vector index, hash lookup | 1 step |
| O(log n) | Logarithmic | Binary search, `map` lookup | about 20 steps |
| O(n) | Linear | One pass over the data | 1 million steps |
| O(n log n) | Linearithmic | Sorting | about 20 million |
| O(n²) | Quadratic | Nested loops over the data | 1 trillion: too slow |

Picking the right algorithm and data structure outweighs any micro-optimization. Replacing a linear search inside a loop with a hash lookup turns O(n²) into O(n).

Complexity is not the whole story, though. It hides constant factors, and on modern hardware the constant is dominated by memory access patterns.

#### Cache Locality

RAM is about a hundred times slower than the L1 cache. The CPU fetches memory in 64-byte **cache lines** and predicts and prefetches sequential access. So:

- Walking a contiguous array is fast: each cache line brings several elements, and the prefetcher stays ahead of you.
- Following pointers to scattered heap nodes is slow: nearly every step is a cache miss.

This is the main reason `std::vector` beats `std::list` and often beats `std::map`, even where their big-O is the same or worse.

**Traverse in memory order.** A two-dimensional array is stored row by row:

```cpp
for (int r = 0; r < rows; ++r)          // fast: consecutive addresses
    for (int c = 0; c < cols; ++c)
        sum += grid[r * cols + c];

for (int c = 0; c < cols; ++c)          // slow on large grids: jumps a whole row each step
    for (int r = 0; r < rows; ++r)
        sum += grid[r * cols + c];
```

On a large grid the second version can be several times slower while doing identical arithmetic.

**Keep hot data dense.** If a loop reads only one field from each object, the other fields waste cache space:

```cpp
struct Particle { double x, y, z; double mass; std::string name; /* ... */ };
std::vector<Particle> particles;        // array of structs: a loop over x drags everything else along

struct Particles {                      // struct of arrays: a loop over x touches only x
    std::vector<double> x, y, z, mass;
};
```

#### Allocation

Heap allocation costs vary and allocators can contend across threads. In a hot path that adds up.

- Call `reserve` on vectors and strings when you know the size.
- Reuse a buffer across loop iterations instead of creating one each time; `clear()` keeps the capacity.
- Prefer values and `std::array` to heap allocation for small fixed-size data.
- Remember that node-based containers (`list`, `map`, `set`, `unordered_map`) allocate per element.

#### Avoiding Copies

```cpp
void process(std::vector<Record> records);          // copies from an lvalue, can move from an rvalue
void process(const std::vector<Record>& records);   // no copy

for (auto r : records) {}                           // copies each Record
for (const auto& r : records) {}                    // no copy

std::string name = get_name();
people.push_back(name);                             // copy
people.push_back(std::move(name));                  // move, when name is no longer needed
```

Use `std::string_view` and `std::span` for read-only parameters, and return by value so copy elision can work.

#### Branch Prediction

Modern CPUs start executing instructions before they know which way a branch will go, by guessing. A correct guess is nearly free. A wrong guess throws away about 10 to 20 cycles of work.

Branches with a regular pattern are predicted almost perfectly. Branches on random data are not. A well-known demonstration: summing the elements above a threshold runs several times faster on sorted data than on shuffled data, because the branch becomes predictable.

When a profiler shows a hot unpredictable branch, options include sorting or partitioning the data first, or rewriting the logic without a branch.

#### Costs Worth Remembering

| Operation | Rough cost |
|---|---|
| Arithmetic, a correctly predicted branch | under 1 ns |
| L1 cache hit | about 1 ns |
| Function call (not inlined) | 1 to 5 ns |
| Virtual call | a few ns, plus the loss of inlining |
| Branch misprediction | about 5 ns |
| Uncontended mutex lock and unlock | about 20 ns |
| Cache miss to RAM | about 100 ns |
| Heap allocation | 20 to 200 ns |
| Throwing an exception | 1 µs or more |
| System call | 100 ns to several µs |
| Thread context switch | several µs |

Treat these as orders of magnitude; real numbers vary by machine.

#### Common Avoidable Costs

- `std::endl` in a loop, flushing on every line
- Two lookups where one would do: `if (m.contains(k)) use(m[k]);` instead of a single `find`
- `std::function` or virtual calls inside the innermost loop
- Copying `shared_ptr`s around (atomic operations) where a reference would do
- Building strings with repeated `a = a + b`
- Passing `std::string` by value to a function that only reads it
- `std::pow(x, 2)` where `x * x` is meant
- Growing a vector one `push_back` at a time when the final size is known

> **Interview**: "Why is iterating a `std::vector` faster than a `std::list`?" Contiguous storage. Vector elements share cache lines and are prefetched; list nodes are scattered, so each step risks a cache miss and cannot be predicted. Also mention the per-node allocation and pointer overhead of the list.

#### Practice

- Time row-order against column-order traversal of a 10,000 × 10,000 grid.
- Time summing a `vector<int>` against a `list<int>` of ten million elements.
- Reproduce the sorted-versus-unsorted branch prediction experiment.
- Profile one of your earlier programs and find its hottest function. Was it the one you expected?

[Course map](#course-map) · [Next studio](#p12)

<a id="p12"></a>

## Part 12 · Deliver a professional capstone

### Studio • The first week on a team

Pick an unfamiliar small C++ project with build instructions and tests. If working offline, exchange Stockroom implementations or revisit a frozen version after completing an unrelated project. Use a temporary local checkout and keep the work local unless the maintainers invite contributions.

**Day one.** Read the README, license, contributor guide and CI configuration. Record the revision and toolchain. Build without edits and save baseline failures. Find the executable target and trace one input from entry point to observable result. Sketch ownership and dependencies. Identify the component that owns the rule you intend to change.

**Day two.** Reproduce a defect on a tiny input. If no issue is available, use the boundary mutation in Part 9 on your own copy. Before editing, write a one-paragraph explanation of expected behavior, observed behavior and how you distinguished the bug from a specification ambiguity.

**Day three.** Add a characterization test for behavior that must stay the same and a failing regression test for what must change. Find the earliest point where actual state disagrees with the model. For a historical regression with a reliable reproducer, try `git bisect start`, mark the current revision bad and a known passing revision good, then test the midpoint and label it. Finish with `git bisect reset`. Skip revisions that cannot be built. A flaky test or multiple changes of direction makes the conclusion uncertain.

**Day four.** Keep the patch narrow. Check callers, public headers, serialized data and error text. A default argument can be compiled into existing callers. Adding a field to an exported type can change its layout. A change can be source compatible while requiring binary clients to rebuild. Test a small downstream client against the intended deployment arrangement.

**Day five.** Present the change to a reviewer. Supply a reproducible build, failing input, test evidence, trade-offs and rollback plan. Ask the reviewer to change one requirement. Revise the patch and identify what became simpler or harder. Record one thing you misunderstood on day one.

### Capstone • A workshop with unreliable deliveries

Build a second-generation Stockroom in a fresh directory. Reuse verified components when justified. A shipment has a unique ID, a product and a signed quantity. A clerk can submit a batch, inspect a product, export a sorted report and look up the outcome of an earlier submission. A client can lose the reply and retry. A supervisor can close the service while work remains.

**Write the specification first.** Decide whether a batch is all-or-nothing or record-by-record. Define accepted encodings, maximum lengths, integer bounds, duplicate identity, ordering, exit statuses and confirmation of durability. Choose whether a rejected request can be retried after stock changes. Make your choice visible to a client. Write example transcripts before implementation.

| Milestone | Deliverable | Independent acceptance test |
|---|---|---|
| Domain | Library with typed outcomes and no terminal dependency | Compare 10,000 generated operations against a simple wider-integer model |
| Persistence | Versioned schema or log, documented recovery | Restart with an interrupted write and recover a consistent committed prefix |
| Idempotency | Durable mapping of IDs to payloads and outcomes | Replay an accepted ID 100 times, then change its payload |
| Concurrency | Bounded work queue and observable shutdown | Race two withdrawals for one item, close while blocked, account for every response |
| Operations | Diagnostics, counters and a reproducible release | Build in a fresh directory, import a damaged file and locate its rejected records |
| Evolution | Add one field while supporting the old format | Load a previous release fixture, migrate and verify identical balances |

**Model-based test.** Generate a reproducible sequence using a fixed seed. Keep a simple reference map of wide counters, event IDs and outcomes. At each step compare the public result and complete logical state. On the first mismatch save the input prefix and seed. Remove chunks that preserve the failure, then simplify IDs and quantities until the smallest useful counterexample remains. Turn that example into a permanent test.

**Design defense.** Explain which object owns each resource, when a transaction becomes visible, why a retry cannot duplicate stock, what ordering concurrent operations promise and how storage grows over a year. Estimate capacity using events per day × average encoded bytes × days, then include indexes, backups and overhead separately. Identify one assumption that would invalidate your design.

### Independent specialization projects

Choose one that forces you to abandon at least one Stockroom assumption.

| Track | Build | Constraint and proof |
|---|---|---|
| Embedded | Fixed-capacity telemetry recorder | No allocation after startup, explicit overflow policy, wraparound tests |
| Graphics and games | Fixed-step 2D simulation with recorded inputs | Replay the same tick sequence at two display rates and compare states |
| Infrastructure | Local job scheduler with dependencies | Detect cycles, bound parallelism and cancel downstream work after failure |
| Scientific computing | Dense matrix operations with a reference kernel | Check dimensions, numerical tolerances and cache effects against the simple version |
| Desktop | A searchable catalog with background loading | Cancel stale queries, preserve user selection and keep UI work on the UI thread |
| Language tools | Expression interpreter | Parse precedence and parentheses, report source positions and limit nesting |

### Assessment that a reviewer can reproduce

| Area | Points | Evidence |
|---|---:|---|
| Correctness | 25 | Normal, boundary, invalid and recovery cases |
| Lifetime and synchronization | 15 | Ownership diagram, synchronization argument and diagnostic runs |
| Design | 15 | Small interfaces, explicit contracts and justified trade-offs |
| Tests | 15 | Regressions that fail on broken revisions and independent model comparisons |
| Failure handling | 10 | Reproducible I/O failures and interrupted-operation recovery |
| Maintainability | 10 | Focused commits, readable naming and a successful change by someone else |
| Reproducibility | 5 | Fresh build and test commands with declared dependencies |
| Communication | 5 | A concise demo, limitations, decision record and migration notes |

Suggested pass mark is 85/100. Do not pass a project that loses acknowledged data, has a known lifetime violation or data race, or cannot be built from the supplied instructions. Fix the defect and repeat the relevant tests. This is a practice rubric. Employment expectations vary by role.

**Portfolio packet.** Include a two-minute demo, architecture diagram, before-and-after bug report, one rejected design with evidence, benchmark methodology and a candid limitations section. Keep the source and build instructions accessible. Be able to change one feature during a discussion.

<a id="c45"></a>

### C++ Standards at a Glance

| Standard | Features you should know |
|---|---|
| **C++11** | `auto`, range-based `for`, lambdas, move semantics and rvalue references, smart pointers, `nullptr`, `constexpr`, `enum class`, `override` and `final`, uniform initialization, variadic templates, `std::thread`, `std::array`, `unordered_map`, `static_assert`, `noexcept` |
| **C++14** | Generic lambdas, `std::make_unique`, lambda init captures, return type deduction, digit separators, binary literals, relaxed `constexpr` |
| **C++17** | Structured bindings, `if` with initializer, `std::optional`, `std::variant`, `std::string_view`, `std::filesystem`, class template argument deduction, `if constexpr`, fold expressions, `inline` variables, guaranteed copy elision, `[[nodiscard]]`, parallel algorithms, `std::scoped_lock` |
| **C++20** | Concepts, ranges, `<=>`, modules, coroutines, `std::format`, `std::span`, `std::jthread`, designated initializers, `consteval` and `constinit`, `<bit>`, `std::ssize`, `contains`, `starts_with`, required two's complement |
| **C++23** | `std::expected`, `std::print`, `import std`, deducing `this`, `std::flat_map`, `std::mdspan`, more range views (`zip`, `enumerate`) and `ranges::to`, `std::byteswap`, `std::to_underlying`, `string::contains`, `std::generator` |


> **Interview**: "What are your favorite features of modern C++?" Pick two or three you have actually used and explain the problem each one solves. Move semantics, smart pointers, lambdas, and concepts are all good choices.

<a id="c46"></a>

### Interview Preparation

#### How C++ Interviews Work

Most combine several of these:

- **Language knowledge**: questions like the ones flagged throughout this guide.
- **Coding**: data structures and algorithms, solved in C++.
- **Implementation exercises**: write a small class that manages a resource.
- **Code review**: find the bugs in a snippet. They are usually lifetime, ownership, or undefined-behavior problems.
- **Design**: sketch the classes and ownership for a small system.

#### Questions You Should Be Able to Answer

**Language fundamentals**

- What is the difference between a declaration and a definition?
- What is undefined behavior? Give five examples.
- What happens on signed integer overflow? On unsigned?
- How do `const`, `constexpr`, and `consteval` differ?
- What do the four named casts do?
- What is the difference between a pointer and a reference?
- What does `static` mean in each of its contexts (local, global, class member)?
- What is the One Definition Rule? What does `inline` mean today?

**Memory and lifetime**

- Compare stack and heap allocation.
- What is RAII, and why does it matter for exception safety?
- What is a memory leak? A dangling pointer? A double free?
- How do `new` and `malloc` differ?
- When are vector iterators invalidated?
- What is the small string optimization?

**Classes and object-oriented programming**

- What are the special member functions, and when does the compiler generate each?
- Explain the Rule of Three, Five, and Zero.
- What is the difference between a shallow and a deep copy?
- How do virtual functions work underneath? What do they cost?
- Why does a base class need a virtual destructor?
- What is object slicing?
- What happens if you call a virtual function in a constructor?
- What is the diamond problem, and how does virtual inheritance address it?
- How do overloading, overriding, and hiding differ?

**Modern C++**

- What are lvalues and rvalues? What does `std::move` do?
- What is perfect forwarding? How do `std::move` and `std::forward` differ?
- When would you choose `unique_ptr`, `shared_ptr`, or `weak_ptr`?
- Is `shared_ptr` thread-safe?
- What is a lambda underneath? What are the dangers of capturing by reference?
- What are templates, and why are they defined in headers?
- What is SFINAE? What do concepts improve?
- What is copy elision? When is it guaranteed?

**Standard library**

- How are `vector`, `map`, and `unordered_map` implemented? What are their complexities?
- When would you choose `map` over `unordered_map`?
- Why is `vector` usually faster than `list`?
- What is the difference between `reserve` and `resize`? Between `push_back` and `emplace_back`?
- What does `map::operator[]` do when the key is missing?

**Concurrency**

- What is a data race? How does it differ from a race condition?
- What is a deadlock, and how do you avoid one?
- When would you use a mutex and when an atomic?
- Why must a condition variable be waited on with a predicate?

#### Classes to Implement from Memory

These exercises come up again and again because each one tests ownership, the special member functions, and exception safety together.

| Exercise | What it tests |
|---|---|
| A `String` class | Rule of Five, deep copy, self-assignment, null termination |
| `UniquePtr<T>` | Move-only types, `release`, `reset`, RAII |
| `SharedPtr<T>` | Reference counting, a control block, copy and move |
| `Vector<T>` | Size and capacity, growth, placement of elements, the strong guarantee for `push_back` |
| Thread-safe queue | Mutex, condition variable, predicate wait |
| LRU cache | Combining `std::list` and `std::unordered_map` for O(1) operations |
| Singleton | Static local, deleted copy operations |

#### Data Structures and Algorithms in C++

For coding rounds, be fluent with these library tools:

| Need | Tool |
|---|---|
| Dynamic array | `std::vector` |
| Hash map or set | `std::unordered_map`, `std::unordered_set` |
| Ordered map, or finding neighbors of a key | `std::map`, `std::set` with `lower_bound` |
| Stack, queue, double-ended queue | `std::stack`, `std::queue`, `std::deque` |
| Heap | `std::priority_queue` |
| Sorting with custom order | `std::sort` with a lambda |
| Binary search | `std::lower_bound`, `std::upper_bound` |
| Pairs and grids | `std::pair`, structured bindings, `std::vector<std::vector<T>>` |

Habits that prevent wrong answers:

- Use `std::int64_t` whenever sums or products might exceed two billion.
- Watch `size() - 1` on an empty container.
- Pass containers by reference.
- State the time and space complexity of your solution without being asked.

#### In the Interview

- Think aloud. The interviewer is assessing how you reason, not only the result.
- Clarify the requirements and edge cases before writing code.
- Start with a correct solution, then improve it.
- Write idiomatic code: `const` where it applies, RAII, standard algorithms, no raw `new`.
- Test your code by hand with a small example and an edge case.
- When you do not know something, say so and reason toward an answer from what you do know.

[Course map](#course-map) · [Review and answers](#answers)

<a id="answers"></a>

## Worked answers and review clinic

Try the original task with the answer covered. For each answer, write one change in requirements that would make it wrong. The practice lists are open exercises. The solutions here focus on transferable reasoning and selected implementations.

### 01–03 • Reading, state and arithmetic

**First trace.** With eight on hand, requests 0 and 9 print Rejected and exit 1. Requests 1 and 8 print 7 and 0 remaining and exit 0. Only 8 distinguishes the two upper-bound comparisons. Formatted integer extraction accepts a leading numeric sequence and can leave trailing text in the stream. Whole-line validation needs an end check.

**Sequence audit.** Use a boolean for success that is independent of the new balance. For the revised zero-is-an-audit rule, a zero input succeeds without changing the quantity. Initialize the peak to the initial stock and update it only after successful changes. Maintain the identity accepted + rejected = processed. The storage cost stays constant for counters wide enough to count all records.

**Numerical lab.** Why does an eight-bit unsigned value of 255 plus 1 yield 256 in an expression but zero when stored back? On the assumed machine the operation occurs in `int`. Conversion to the narrow unsigned type reduces modulo 256. Similarly, `std::int16_t` at 32,767 plus one computes 32,768 in `int`, then the C++20 conversion gives −32,768. Trying the same reasoning at `INT_MAX + 1` fails because the addition itself overflows.

**Prime test.** If n = ab with 1 < a ≤ b, then a² ≤ n. Searching up to the square root suffices. Use `d <= n / d` for positive d to avoid the overflow in `d*d`. A primality test in this exercise is for small ordinary integers.

**Run • small_numbers.cpp**

```cpp
#include <algorithm>
#include <cmath>
#include <limits>

bool prime(int n) {
    if (n < 2) return false;
    for (int d = 2; d <= n / d; ++d)
        if (n % d == 0) return false;
    return true;
}

bool close_enough(double a, double b) {
    if (a == b) return true;
    if (!std::isfinite(a) || !std::isfinite(b)) return false;
    return std::abs(a - b) <=
        std::max(1e-12, 1e-9 * std::max(std::abs(a), std::abs(b)));
}

int main() {
    if (prime(-7) || prime(1) || !prime(2) || prime(49) || !prime(97)) return 1;
    const double inf = std::numeric_limits<double>::infinity();
    const double nan = std::numeric_limits<double>::quiet_NaN();
    if (!close_enough(inf, inf) || close_enough(inf, 1) ||
        close_enough(nan, nan) || close_enough(inf, -inf)) return 2;
    if (!close_enough(0.1 + 0.2, 0.3) || close_enough(1, 2)) return 3;
}
```

**Parsing cases.** Empty file has no records. Blank line is a malformed record. `+1` violates the grammar. `-0` parses as zero and fails the business rule. `1 2` has an unconsumed suffix. A lone sign has no digits. A hundred nines exceed the integer range. The last record without a newline is processed when extraction gets characters. A clean end of input terminates the loop. Clearing EOF repeatedly would prevent progress.

### 04–06 • Contracts and ownership

**Transfer solution.** Append this function after the Balance definition in Part 4. Validate before negating the amount. The generated assignment on this class copies only one integer. If the class later acquires a throwing assignment, revisit the commit strategy.

```cpp
bool transfer(Balance& source, Balance& target, int amount) noexcept {
    if (&source == &target || amount <= 0) return false;
    auto from = source;
    auto to = target;
    if (from.apply(-amount) != Result::accepted ||
        to.apply(amount) != Result::accepted) return false;
    source = from;
    target = to;
    return true;
}
```

Test 8→3 with amount 5, expecting 3 and 8. Test 8→9,999 with 2, expecting neither to change. Test amount 8 to a destination holding 9,992. A failed second check changes only a temporary. Thread safety still requires protecting the complete operation.

**Borrowing solution.** Part 5's `auto` deduction creates a view. Clearing destroys the strings even when capacity stays put. Constructing an owning string before the mutation preserves the copied bytes. Sorting a vector generally leaves its positions in place but changes which product occupies each position. Store an ID for durable identity, then look it up again. A copied `shared_ptr` extends lifetime but does not make the pointee immutable or thread-safe.

**Copy review.** A class owning a raw pointer and deleting it in a destructor risks shallow copies, double deletion and leaks on assignment. Prefer a direct value or a standard owner. If unique ownership is intentional, copying may be forbidden. Deep copying is a contract choice. When a custom destructor suppresses implicit moves, an rvalue may still bind to a copy constructor. A successful call with `std::move` alone does not prove a move occurred.

**Report solution.** Building k matching rows from n products takes a scan plus O(k log k) comparisons and O(k) output objects. Include copied key bytes in a realistic model. A count-only strict comparator permits arbitrary tie order with `sort`. A stable sort by count preserves ID order when starting from the ordered map. The explicit tie-break is robust to changing the source to a hash table.

### 07 • Representation and algorithm answers

**Prefix search.** Sorted keys beginning with a common prefix form a contiguous interval in lexicographic order. Any intervening nonmatching key would have to differ before the prefix ends and therefore compare before or after the whole interval. Start at lower bound, then stop at the first nonmatch. With bounded key lengths the lookup costs O(log n + k) for k matches. A sorted vector pays for updates by moving later elements.

**Run • prefix.cpp**

```cpp
#include <algorithm>
#include <string>
#include <string_view>
#include <vector>

using Keys = std::vector<std::string>;
Keys matches(const Keys& sorted, std::string_view prefix) {
    auto first = std::lower_bound(sorted.begin(), sorted.end(), prefix);
    auto last = first;
    while (last != sorted.end() && last->starts_with(prefix)) ++last;
    return Keys(first, last);
}

int main() {
    const Keys ids{"B", "BOLT", "BOX", "NUT"};
    if (matches(ids, "BO") != Keys{"BOLT", "BOX"}) return 1;
    if (matches(ids, "") != ids || !matches(ids, "Z").empty()) return 2;
}
```

**Graph route.** Set parent[v] = u only on first discovery. If the destination has no distance, report no route. Otherwise push it into a result vector, follow parents until the start and reverse the vector. Each parent has distance exactly one less, so the walk terminates. With the original neighbor order, route 0→1→3 wins the tie. For start equal to destination return a one-vertex route.

**Box reconstruction.** The last size chosen at target 6 is 3, leaving 3, then zero. With sizes 4 and 6, target 7 is impossible because each sum is even. Evenness alone is insufficient for target 2. The following solution deliberately uses a bounded exercise domain.

**Run • packing.cpp**

```cpp
#include <cstddef>
#include <optional>
#include <stdexcept>
#include <vector>

using Sizes = std::vector<std::size_t>;
std::optional<Sizes> pack(std::size_t target, const Sizes& sizes) {
    if (target > 100'000) throw std::length_error{"target"};
    for (auto s : sizes) if (!s) throw std::invalid_argument{"zero box"};
    Sizes cost(target + 1, target + 1), last(target + 1);
    cost[0] = 0;
    for (std::size_t x = 1; x <= target; ++x) {
        for (auto s : sizes) {
            if (s <= x && cost[x - s] + 1 < cost[x]) {
                cost[x] = cost[x - s] + 1;
                last[x] = s;
            }
        }
    }
    if (cost[target] > target) return std::nullopt;
    Sizes result;
    while (target) {
        auto s = last[target];
        result.push_back(s);
        target -= s;
    }
    return result;
}

int main() {
    if (pack(6, {1, 3, 4}) != Sizes{3, 3}) return 1;
    if (pack(7, {4, 6}) || pack(0, {}) != Sizes{}) return 2;
}
```

### 08–09 • Failure cases and maintenance

**Framing solution.** Use two states, collecting and discarding. At byte 65 discard the partial record exactly once and ignore all bytes until a newline. Never interpret a suffix of a rejected line as a new request. Here the protocol requires a final newline and counts all non-newline bytes toward its limit. This differs deliberately from local text import.

**Run • chunks.cpp**

```cpp
#include <cstddef>
#include <string>
#include <string_view>
#include <vector>

struct Decoder {
    std::string pending;
    bool discarding{};
    std::size_t errors{};
    std::vector<std::string> records;

    void feed(std::string_view bytes) {
        for (char c : bytes) {
            if (c == '\n') {
                if (!discarding) records.push_back(pending);
                pending.clear();
                discarding = false;
            } else if (!discarding) {
                if (pending.size() == 64) {
                    ++errors;
                    pending.clear();
                    discarding = true;
                } else pending.push_back(c);
            }
        }
    }

    void finish() {
        if (!pending.empty()) ++errors;
        pending.clear();
        discarding = false;
    }
};

int main() {
    const std::string text = std::string(65, 'X') + "\nA 1\nB 2\n";
    const std::vector<std::string> expected{"A 1", "B 2"};
    for (std::size_t i = 0; i <= text.size(); ++i) {
        Decoder d;
        std::string_view all{text};
        d.feed(all.substr(0, i));
        d.feed(all.substr(i));
        d.finish();
        if (d.errors != 1 || d.records != expected) return 1;
    }
    Decoder d;
    for (char c : text) d.feed(std::string_view{&c, 1});
    d.feed("partial");
    d.finish();
    return d.records == expected && d.errors == 2 ? 0 : 2;
}
```

Only the pending record is bounded here. A long-running service must consume records instead of retaining the entire output vector. A timeout after a commit can look exactly like a timeout before processing. Durable request IDs let a caller distinguish outcomes through a retry or lookup.

**Ticket 17 solution.** Add `if (!check("ABCDEFGHIJKL 1\nABCDEFGHIJKLM 1\n", 1, "ABCDEFGHIJKL 1\n", "invalid line 2\n")) return 7;` to the test entry point. Ticket 18 needs only `A -1`. Creating a key on lookup would print A 0 instead of an empty report. For Ticket 19, one defensible order is separator, ID, number spelling, representability, zero and balance bounds. Record the choice in examples.

### 10–12 • Reasoning under uncertainty

**Queue answer.** Use a second condition variable for space. A producer waits under the same mutex for closed or size below capacity. After waking it rejects if closed. Pop removes one item under the mutex and signals space. Closure sets the shared flag under lock and notifies both sets of waiters. Consumers give already-enqueued items priority over the empty-closed result. Never block in a worker join while holding the queue mutex. Check successful pushes = completed pops + items still queued at a consistent observation point.

**Performance answer.** If the tree wins on small inputs and the hash table wins on large ones, report where the observed crossover occurs and how sensitive it is to key distribution. Include sorting and input parsing for a product decision. If there is no meaningful difference, prefer the simpler representation satisfying the output contract. Explain which future workload would justify reopening the choice.

**Capstone answer.** A defensible minimal architecture has one writer, a bounded input queue and a transaction per request. One writer gives a natural order and simplifies retries. It can become a throughput bottleneck. Define what happens if closure races with a new request. Stop admissions, finish already accepted work, commit, return outcomes and join workers. A successful enqueue alone cannot justify a durable acknowledgment.

### Review drill • Find the first false assumption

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

### Reference desk

| Term | Working meaning | Revisit |
|---|---|---|
| ABI | Binary conventions connecting compiled components | [Compilation](#c15) |
| Amortized | Average cost over a sequence with a bound on total work | [Algorithms](#p7) |
| Borrow | Access whose validity depends on another owner | [Ownership](#p5) |
| Contract | Preconditions, postconditions and effects callers may rely on | [Types](#p4) |
| Data race | Conflicting unordered accesses including a non-atomic one | [Concurrency](#c41) |
| Idempotency | Repeating a request preserves the intended effect | [Persistence](#p8) |
| Invariant | Property preserved at defined program points | [Loops](#p2) |
| Iterator | Position with a set of supported traversal operations | [Iterators](#c36) |
| Linearization point | Instant at which a concurrent operation logically takes effect | [Coordination](#p10) |
| Oracle | Independent way to decide the expected result | [Capstone](#p12) |
| RAII | Tie release of a resource to destruction of its owner | [Resources](#c24) |
| Regression | Previously correct behavior broken by a change | [Workflow](#p9) |
| Translation unit | Source after preprocessing, compiled as a unit | [Compilation](#c15) |
| UB | Behavior for which the language imposes no requirements | [Undefined behavior](#c20) |

**Optional reading.** Use [cppreference](https://en.cppreference.com/w/cpp/) to check headers, version tags, invalidation and complexity. Use the [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) to discuss policy. Use [Compiler Explorer](https://godbolt.org/) for small experiments without private source. Consult the [C++ working draft](https://eel.is/c++draft/) for precise wording, checking that the revision matches the question. A newer draft can differ from the C++20 course baseline.

**Edition and verification.** This course reorganizes and revises the supplied *C++ from Zero to Hero* material and adds new studios, cases and solutions. The 18 standalone Run files and the Stockroom command-line program and tests were built and exercised with GCC 14.2 on Linux. An independent model agreed with the CLI on the output, diagnostics and status of a deterministic 10,000-line mixed input. The SQLite example produced the stated rows. The Stockroom tests also ran optimized and under AddressSanitizer plus UndefinedBehaviorSanitizer with leak detection disabled because of a host limitation. CMake, other toolchains, platform-specific commands, ThreadSanitizer and individual reference fragments were not exhaustively tested. Performance and design exercises require your own measurements and review.

[Return to the course map](#course-map)

