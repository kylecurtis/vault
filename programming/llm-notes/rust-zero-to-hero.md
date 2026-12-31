# Rust: Zero to Hero

> [!info]
> Generated with Claude Fable 5.2 (Extra)
>
> **One document. From your first `cargo new` to production-grade Rust.**

<br/>

## How to Use This Guide

This guide is opinionated. It covers what you need to **write real Rust and pass Rust interviews**, in the order that makes it stick, and it deliberately skips the niche corners of the language (listed in [Appendix E](#appendix-e-what-this-guide-skips-on-purpose)).

Three rules for getting value out of it:

1. **Type the code.** Every example is short on purpose. Run it, break it, read the compiler error.
2. **Do not skip Part I and Part III.** How memory works and how ownership works explain almost every "why" in the rest of the language.
3. **Answer the interview questions out loud before opening them.** They are collapsed for that reason.

### Legend

| Marker | Meaning |
|:--|:--|
| 🧠 **Under the hood** | What the machine or compiler is actually doing |
| ✅ **Best practice** | What experienced Rust developers do by default |
| ⚠️ **Pitfall** | A mistake that is easy to make and costly to debug |
| 🎯 **Interview** | Questions that come up in Rust interviews (answers collapsed) |
| `// ❌` | This line does **not** compile (the error code follows) |
| `// 💥` | This line compiles but **panics** at runtime |

Every Rust example in this guide was compiled and run (rustc 1.97, edition 2024). Each `// ❌` line was confirmed to fail with the error code shown, and each `// 💥` line to panic.

### Roadmap

```text
 Ch 1–3    FOUNDATIONS                            how the machine runs your code
 Ch 4–8    └─▶ CORE LANGUAGE                      writing small programs
 Ch 9–12      └─▶ OWNERSHIP                       thinking like the compiler
 Ch 13–18        └─▶ MODELING                     designing types and APIs
 Ch 19–20           └─▶ MEMORY                    knowing what things cost
 Ch 21–22              └─▶ CONCURRENCY            using every core safely
 Ch 23–29                 └─▶ PROFESSIONAL        shipping and maintaining a codebase
 Ch 30–31                    └─▶ HIRED            proving all of it
```

### Contents

🔥 marks the chapters interviewers lean on hardest.

| Part | Chapters |
|:--|:--|
| **I · Foundations** | [1 · Why Rust](#1-why-rust) · [2 · Toolchain and Cargo](#2-toolchain-and-cargo) · [3 · How Computers Run Your Code](#3-how-computers-run-your-code) |
| **II · Core Language** | [4 · Variables and Mutability](#4-variables-and-mutability) · [5 · Integers](#5-integers) · [6 · Floats, Booleans, and Characters](#6-floats-booleans-and-characters) · [7 · Tuples, Arrays, and Slices](#7-tuples-arrays-and-slices) · [8 · Functions and Control Flow](#8-functions-and-control-flow) |
| **III · The Ownership Model** | [9 · Ownership](#9-ownership) 🔥 · [10 · Borrowing and References](#10-borrowing-and-references) 🔥 · [11 · Strings](#11-strings) 🔥 · [12 · Lifetimes](#12-lifetimes) 🔥 |
| **IV · Modeling Data and Behavior** | [13 · Structs](#13-structs) · [14 · Enums and Pattern Matching](#14-enums-and-pattern-matching) 🔥 · [15 · Error Handling](#15-error-handling) 🔥 · [16 · Collections](#16-collections) · [17 · Generics and Traits](#17-generics-and-traits) 🔥 · [18 · Closures and Iterators](#18-closures-and-iterators) 🔥 |
| **V · Memory in Depth** | [19 · Smart Pointers and Interior Mutability](#19-smart-pointers-and-interior-mutability) 🔥 · [20 · Memory Layout](#20-memory-layout) |
| **VI · Concurrency** | [21 · Threads and Shared State](#21-threads-and-shared-state) 🔥 · [22 · Async Rust](#22-async-rust) 🔥 |
| **VII · Professional Rust** | [23 · Modules, Crates, and Workspaces](#23-modules-crates-and-workspaces) · [24 · Testing and Tooling](#24-testing-and-tooling) · [25 · Macros](#25-macros) · [26 · Unsafe Rust and FFI](#26-unsafe-rust-and-ffi) · [27 · Idioms and API Design](#27-idioms-and-api-design) · [28 · Performance](#28-performance) · [29 · The Ecosystem](#29-the-ecosystem) |
| **VIII · Getting Hired** | [30 · Interview Question Bank](#30-interview-question-bank) · [31 · Projects, Study Plan, and Resources](#31-projects-study-plan-and-resources) |
| **Appendices** | [A · Compiler Error Decoder](#appendix-a-compiler-error-decoder) · [B · Conversion Cheat Sheet](#appendix-b-conversion-cheat-sheet) · [C · Cargo Commands](#appendix-c-cargo-commands) · [D · Glossary](#appendix-d-glossary) · [E · What This Guide Skips](#appendix-e-what-this-guide-skips-on-purpose) |

---

# Part I: Foundations

## 1. Why Rust

> **In one sentence:** Rust gives you the speed and control of C++ while the compiler proves that whole categories of bugs cannot happen.

| Promise | What it means | How Rust delivers it |
|:--|:--|:--|
| **Performance** | C/C++ speed, no garbage-collector pauses, tiny runtime | Compiles ahead of time to native code through LLVM |
| **Reliability** | No null dereferences, no use-after-free, no data races in safe code | Ownership, the borrow checker, and a strict type system |
| **Productivity** | One tool builds, tests, documents, formats, and manages dependencies | Cargo, plus famously helpful compiler errors |

**Where Rust sits among languages:**

| | C / C++ | Java / Go / Python | Rust |
|:--|:--|:--|:--|
| Memory management | Manual | Garbage collector | Ownership (checked at compile time) |
| Memory safety | Your responsibility | Guaranteed, at a runtime cost | Guaranteed, at **no** runtime cost |
| Data-race safety | Your responsibility | Your responsibility | Guaranteed in safe code |
| Runtime overhead | None | GC + runtime | None |

Two phrases you will hear constantly:

- **Zero-cost abstractions**: iterators, generics, and closures compile down to the same machine code you would have written by hand. You do not pay at runtime for writing readable code.
- **"Fighting the borrow checker"**: the compiler rejects programs it cannot prove safe. Early on this feels like friction. It is the compiler moving your 3 a.m. production crash to your desk at 3 p.m.

**The trade-off:** a steeper learning curve and slower compiles in exchange for far fewer runtime surprises. That is why Rust is used where failure is expensive: operating systems, browsers, databases, cloud infrastructure, networking, embedded devices, command-line tools, and WebAssembly.

---

## 2. Toolchain and Cargo

> **In one sentence:** `rustup` installs Rust, and `cargo` does everything else.

### Install

```bash
# Linux / macOS (Windows: download rustup-init.exe from https://rustup.rs)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

| Tool | Role |
|:--|:--|
| `rustup` | Installs and updates toolchains (`rustup update`) |
| `rustc` | The compiler. You rarely call it directly |
| `cargo` | Build system, package manager, test runner |
| `rustfmt` | Formatter, run as `cargo fmt` |
| `clippy` | Linter with 700+ checks, run as `cargo clippy` |
| `rust-analyzer` | Language server for your editor (VS Code, RustRover, Neovim, Zed) |

### First program

```bash
cargo new hello     # creates hello/Cargo.toml and hello/src/main.rs
cd hello
cargo run           # compile and run
```

```rust
fn main() {
    println!("Hello, world!");
}
```

### The commands you will run every day

| Command | What it does |
|:--|:--|
| `cargo check` | Type-checks without producing a binary. **Fastest feedback loop** |
| `cargo run` | Builds and runs (debug profile) |
| `cargo test` | Builds and runs all tests |
| `cargo build --release` | Optimized build into `target/release/` |
| `cargo fmt` | Formats the whole project |
| `cargo clippy` | Lints for bugs and non-idiomatic code |
| `cargo add serde` | Adds a dependency to `Cargo.toml` |
| `cargo doc --open` | Builds and opens docs for your crate and its dependencies |

### Debug vs release

| | `cargo build` (debug) | `cargo build --release` |
|:--|:--|:--|
| Optimization | None (`opt-level = 0`) | Full (`opt-level = 3`) |
| Integer overflow | **Panics** | **Wraps** silently |
| `debug_assert!` | Checked | Compiled out |
| Compile speed | Fast | Slower |
| Runtime speed | Often 10–100× slower | Production speed |

> ⚠️ **Pitfall:** never measure performance in a debug build. The numbers are meaningless.

### Channels and editions

- **Channels**: `stable` (new release every six weeks), `beta`, and `nightly` (experimental features). Use **stable** unless a job tells you otherwise.
- **Editions** (2015, 2018, 2021, **2024**): opt-in language revisions, chosen per crate in `Cargo.toml`. They let Rust make small breaking changes without breaking old code, and crates on different editions link together freely. New projects use **2024**.

```toml
[package]
name = "hello"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = { version = "1", features = ["derive"] }
```

> 🧠 **Under the hood:** how source becomes a program
>
> ```text
>  main.rs ─▶ parse ─▶ type check ─▶ borrow check ─▶ LLVM optimizes ─▶ machine code ─▶ linker ─▶ executable
> ```
>
> Rust is compiled **ahead of time** into a native binary and statically links its standard library by default. You ship one file. There is no virtual machine or interpreter to install on the target machine.

---

## 3. How Computers Run Your Code

> **In one sentence:** Rust's rules only look arbitrary until you see the memory they protect.

### 3.1 Bits, bytes, and hex

A **bit** is a 0 or a 1. A **byte** is 8 bits. With *n* bits you can represent 2ⁿ distinct patterns:

| Bits | Distinct values | Roughly |
|--:|--:|:--|
| 8 | 256 | one byte |
| 16 | 65,536 | 65 thousand |
| 32 | 4,294,967,296 | 4.3 billion |
| 64 | 18,446,744,073,709,551,616 | 1.8 × 10¹⁹ |

**Hexadecimal** is shorthand for binary: one hex digit is exactly 4 bits, so one byte is two hex digits.

```text
 decimal 255  =  binary 1111_1111  =  hex 0xFF
 decimal  10  =  binary 0000_1010  =  hex 0x0A
```

### 3.2 How signed numbers are stored: two's complement

Unsigned integers are plain binary. Signed integers use **two's complement**, where the top bit carries a *negative* weight:

```text
 i8 bit weights:   -128   64   32   16    8    4    2    1

 0111_1111  =  127      ← i8::MAX
 0000_0001  =    1
 0000_0000  =    0
 1111_1111  =   -1      ← all ones is always -1
 1000_0000  = -128      ← i8::MIN
```

This one fact explains three things you will meet in [Chapter 5](#5-integers):

- Signed types hold **one more negative value than positive** (−128 to 127).
- Adding 1 to `i8::MAX` flips the top bit and **wraps** to `i8::MIN`.
- Casting `-1_i8` to `u8` gives 255: same bits, different interpretation.

### 3.3 What a running program's memory looks like

Each process gets its own private **virtual address space**: conceptually one huge array of bytes, where every byte has a numeric address.

```text
  high addresses
 ┌────────────────────────┐
 │         STACK          │  function calls: local variables, arguments
 │           │            │  grows downward, fixed maximum size
 │           ▼            │
 │                        │
 │           ▲            │
 │           │            │  grows on demand
 │          HEAP          │  contents of Box, Vec, String, HashMap ...
 ├────────────────────────┤
 │      STATIC DATA       │  `static` items and string literals
 ├────────────────────────┤
 │      CODE (text)       │  your compiled machine instructions
 └────────────────────────┘
  low addresses
```

### 3.4 Stack vs heap

| | Stack | Heap |
|:--|:--|:--|
| **How you allocate** | Move the stack pointer: about one CPU instruction | Ask the allocator, which searches for a free block |
| **Size must be known at compile time?** | Yes | No, can be decided and changed at runtime |
| **Freed** | Automatically when the function returns | When explicitly freed. In Rust: when the **owner** goes out of scope |
| **Capacity** | Small. Typically 8 MiB for the main thread on Linux and macOS, 1 MiB on Windows, 2 MiB for threads Rust spawns | Limited by available memory |
| **Speed** | Fastest; always hot in the CPU cache | Slower; reached through a pointer |
| **Failure** | Stack overflow | Out of memory |

```rust
fn main() {
    let x = 42;               // stack: 4 bytes
    let arr = [0u8; 16];      // stack: 16 bytes
    let b = Box::new(5);      // stack: 8-byte pointer  ──▶ heap: 4 bytes
    let v = vec![1, 2, 3];    // stack: pointer, length, capacity (24 bytes) ──▶ heap: 12 bytes
}   // everything above is freed here, automatically, in reverse order
```

### 3.5 Pointers, and the bugs Rust exists to prevent

A **pointer** is a value that holds the address of another value. On a 64-bit machine a pointer is 8 bytes. A Rust **reference** (`&T`) is a pointer that the compiler has proven valid.

| Classic bug | What goes wrong | Rust's answer |
|:--|:--|:--|
| Null dereference | Following a pointer to nothing | No null. Absence is `Option<T>` |
| Use-after-free | Using memory after it was released | Ownership and lifetimes |
| Double free | Releasing the same memory twice | Exactly one owner per value |
| Buffer overflow | Reading or writing past the end of an array | Bounds-checked indexing |
| Uninitialized read | Using a variable before giving it a value | Compiler requires initialization |
| Data race | Two threads touch the same memory, at least one writes, no synchronization | Borrow rules plus `Send` / `Sync` |

Roughly 70% of serious security vulnerabilities in large C and C++ codebases are memory-safety bugs from this table. In safe Rust they are compile errors.

### 3.6 Alignment and endianness

- **Alignment**: the CPU wants a `u32` at an address divisible by 4 and a `u64` at one divisible by 8. Compilers insert invisible **padding** bytes inside structs to make this true (details in [Chapter 20](#20-memory-layout)).
- **Endianness**: the order in which the bytes of a multi-byte number are stored. x86-64 and ARM64 are **little-endian** (lowest byte first). Network protocols are **big-endian**. Convert explicitly whenever bytes leave your program:

```rust
let n: u32 = 0x1234_5678;
assert_eq!(n.to_le_bytes(), [0x78, 0x56, 0x34, 0x12]);   // little-endian: low byte first
assert_eq!(n.to_be_bytes(), [0x12, 0x34, 0x56, 0x78]);   // big-endian ("network order")
assert_eq!(u32::from_be_bytes([0x12, 0x34, 0x56, 0x78]), n);
```

### 3.7 Why layout matters: the CPU cache

Main memory is slow compared with the CPU. Processors keep recently used memory in small, fast caches and load it in 64-byte **cache lines**.

| Access | Approximate cost |
|:--|--:|
| L1 cache hit | ~1 ns |
| L2 cache hit | ~4 ns |
| Main memory (cache miss) | ~100 ns |

Walking a contiguous array pulls neighbours into the cache for free. Chasing pointers between scattered heap allocations misses the cache on every hop. This is why **`Vec` is the default collection in Rust** and linked lists are almost never the right answer.

> 🎯 **Interview**

<details>
<summary><b>What is the difference between the stack and the heap?</b></summary>

The stack holds fixed-size data tied to function calls. Allocation is a pointer bump and memory is released automatically on return. The heap holds data whose size or lifetime is not known at compile time. Allocation goes through an allocator, is slower, and the memory lives until it is freed. In Rust the heap allocation is freed when its owning value (a `Box`, `Vec`, `String`, …) goes out of scope.

</details>

<details>
<summary><b>Where does a <code>Vec&lt;i32&gt;</code> live?</b></summary>

Both places. The `Vec` value itself (pointer, length, capacity: 24 bytes on 64-bit) lives wherever you put it, usually the stack. The elements live in one contiguous heap buffer that the pointer refers to.

</details>

---

# Part II: Core Language

## 4. Variables and Mutability

> **In one sentence:** everything is immutable unless you say `mut`.

```rust
let x = 5;              // immutable; type inferred as i32
let mut y = 10;         // mutable
y += 1;
let z: u64 = 100;       // explicit type annotation
```

```rust
let x = 5;
x = 6;      // ❌ E0384: cannot assign twice to immutable variable `x`
```

Immutability by default makes code easier to reason about, makes sharing across threads safe, and turns `mut` into a signal: *this value changes, pay attention*.

### Shadowing

Declaring a new variable with the same name **shadows** the old one. Unlike `mut`, shadowing can change the type.

```rust
let input = "42";                           // &str
let input: i32 = input.parse().unwrap();    // new variable, new type, same name
let input = input * 2;
assert_eq!(input, 84);
```

| | `let mut x` | Shadowing with `let x` |
|:--|:--|:--|
| Same memory slot | Yes | No, a new variable |
| Can change type | No | Yes |
| Typical use | Counters, accumulators, buffers | Transforming a value step by step (parse, trim, unwrap) |

### `let` vs `const` vs `static`

| | `let` | `const` | `static` |
|:--|:--|:--|:--|
| Value computed | At runtime | At compile time | At compile time |
| Type annotation | Optional | Required | Required |
| In memory | A stack slot | Inlined wherever it is used; has no address | One fixed address for the whole program |
| Mutable | With `mut` | Never | `static mut` exists but is `unsafe`. Avoid it |
| Allowed at module level | No | Yes | Yes |
| Naming | `snake_case` | `SCREAMING_SNAKE_CASE` | `SCREAMING_SNAKE_CASE` |

```rust
const MAX_RETRIES: u32 = 3;
static APP_NAME: &str = "inventory";
```

> ✅ **Best practice:** use `const` for constants. Reach for `static` only when you need global *state*, and then make it safe: an atomic (`AtomicU64`), a `Mutex`, or `LazyLock` for values built at first use ([Chapter 19](#19-smart-pointers-and-interior-mutability)).

### Details worth knowing

```rust
let (a, b) = (1, "two");        // `let` takes a pattern, so you can destructure

let label;                      // declare now, initialize later:
if a > 0 { label = "positive"; } else { label = "non-positive"; }
                                // the compiler proves every path assigns before use

let _unused = 5;                // leading underscore silences the unused-variable warning
```

> ⚠️ **Pitfall:** `let _ = value;` drops the value **immediately**, while `let _guard = value;` keeps it alive until the end of the scope. With a lock guard the difference is whether you hold the lock at all.

---

## 5. Integers

> **In one sentence:** Rust integers have an exact size written in their name, never convert implicitly, and never overflow silently in debug builds.

### 5.1 The types and their limits

| Type | Bits | Minimum | Maximum |
|:--|--:|--:|--:|
| `i8` | 8 | −128 | 127 |
| `i16` | 16 | −32,768 | 32,767 |
| `i32` | 32 | −2,147,483,648 | 2,147,483,647 |
| `i64` | 64 | −9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |
| `i128` | 128 | ≈ −1.7 × 10³⁸ | ≈ 1.7 × 10³⁸ |
| `isize` | pointer width | same as `i32` or `i64` | same as `i32` or `i64` |
| `u8` | 8 | 0 | 255 |
| `u16` | 16 | 0 | 65,535 |
| `u32` | 32 | 0 | 4,294,967,295 |
| `u64` | 64 | 0 | 18,446,744,073,709,551,615 |
| `u128` | 128 | 0 | ≈ 3.4 × 10³⁸ |
| `usize` | pointer width | 0 | same as `u32` or `u64` |

**The formula** (worth memorizing; it follows from [two's complement](#32-how-signed-numbers-are-stored-twos-complement)):

| | Minimum | Maximum |
|:--|:--|:--|
| Signed, *n* bits | −2ⁿ⁻¹ | 2ⁿ⁻¹ − 1 |
| Unsigned, *n* bits | 0 | 2ⁿ − 1 |

You never need to hard-code a limit. Every type carries its own:

```rust
assert_eq!(i32::MAX, 2_147_483_647);
assert_eq!(i32::MIN, -2_147_483_648);
assert_eq!(u8::MAX, 255);
assert_eq!(u64::BITS, 64);
```

### 5.2 Fixed width, and what depends on the platform

Every Rust integer except `isize` and `usize` is **fixed-width**: an `i32` is exactly 32 bits on every operating system and CPU. That is a deliberate break from C:

| | Rust | C / C++ equivalent |
|:--|:--|:--|
| `i32` | Always 32 bits | `int`: usually 32, only guaranteed ≥ 16 |
| `i64` | Always 64 bits | `long`: 64 bits on 64-bit Linux and macOS, **32 bits on 64-bit Windows** |
| `usize` | Pointer width of the **target** | `size_t` |

`usize` and `isize` are as wide as a pointer on the platform you compile **for**:

| Target | `usize` | Maximum |
|:--|:--|--:|
| 64-bit (x86-64, ARM64) | 64 bits | 18,446,744,073,709,551,615 |
| 32-bit (older ARM, `wasm32`) | 32 bits | 4,294,967,295 |
| 16-bit (some microcontrollers) | 16 bits | 65,535 |

The **target** decides, not the machine you happen to be sitting at: a 32-bit build running on a 64-bit OS still has a 32-bit `usize`.

> ✅ **Best practice:** `usize` is for things that describe **memory**: indices, lengths, sizes, offsets. Collections require it (`v[i]` needs `i: usize`). Never use `usize` for data written to a file, a database, or the network, because its size would change between platforms. Use `u32` or `u64` there.

For C interop, `std::ffi` provides `c_int`, `c_long`, and friends, which match whatever the platform's C compiler uses.

### 5.3 Literals

| Form | Example | Notes |
|:--|:--|:--|
| Decimal | `98_222` | `_` is a visual separator, usable anywhere |
| Hex | `0xff` | |
| Octal | `0o77` | |
| Binary | `0b1111_0000` | |
| Byte | `b'A'` | A `u8` with value 65 |
| With type suffix | `57u8`, `1_000i64` | Fixes the type of the literal |

An integer literal with no other clues defaults to **`i32`**.

### 5.4 Overflow

What happens when a result does not fit?

| Build | Behavior of `+`, `-`, `*` on overflow |
|:--|:--|
| Debug | **Panic**: `attempt to add with overflow` |
| Release | **Wrap** around (two's complement) |

Neither is undefined behavior, unlike signed overflow in C. But relying on the build mode is a bug waiting to happen. When overflow is possible, **say what you want**:

| Method family | On overflow | Returns | Use when |
|:--|:--|:--|:--|
| `checked_add` | Reports it | `Option<T>` | Overflow is an error you must handle |
| `wrapping_add` | Wraps | `T` | Hashing, checksums, ring counters |
| `saturating_add` | Clamps to `MIN` / `MAX` | `T` | Volume, progress, scores |
| `overflowing_add` | Wraps and tells you | `(T, bool)` | Multi-word arithmetic |

```rust
let a: u8 = 250;

assert_eq!(a.checked_add(10), None);            // would be 260: does not fit
assert_eq!(a.checked_add(5), Some(255));
assert_eq!(a.wrapping_add(10), 4);              // 260 - 256
assert_eq!(a.saturating_add(10), 255);          // clamped at u8::MAX
assert_eq!(a.overflowing_add(10), (4, true));
```

The same families exist for `sub`, `mul`, `div`, `pow`, `neg`, `abs`, and shifts.

A literal that cannot fit is caught at compile time:

```rust
let x: u8 = 256;    // ❌ error: literal out of range for `u8`
```

> ⚠️ **Pitfall: unsigned subtraction.** This is the overflow bug you will actually write.
>
> ```rust
> let items: Vec<i32> = Vec::new();
> let last_index = items.len() - 1;   // 💥 0 - 1 on a usize: panics in debug, becomes 18 quintillion in release
> ```
>
> Use `items.len().checked_sub(1)`, `saturating_sub(1)`, or better, ask for what you want: `items.last()`.

### 5.5 Converting between integer types

Rust has **no implicit numeric conversions**. Not even `i32` to `i64`.

```rust
let small: i32 = 7;
let big: i64 = small;    // ❌ E0308: mismatched types
```

You choose one of three tools:

| Tool | Can it fail? | What it does | Use when |
|:--|:--|:--|:--|
| `T::from(x)` / `x.into()` | No | Lossless widening only; anything lossy is a compile error | The target type always fits the value |
| `T::try_from(x)` / `x.try_into()` | Yes, returns `Result` | Checks the value at runtime | The value might not fit |
| `x as T` | Never fails | **Silently** truncates, wraps, or reinterprets | You want exactly that, and you have checked |

```rust
let n: i32 = 300;

let wide = i64::from(n);                    // lossless: always fine
assert!(u8::try_from(n).is_err());          // 300 does not fit in a u8
assert_eq!(u8::try_from(200_i32), Ok(200));

assert_eq!(n as u8, 44);                    // truncated: keeps only the low 8 bits (300 - 256)
assert_eq!(-1_i32 as u32, 4_294_967_295);   // same bits, reinterpreted as unsigned
assert_eq!(3.99_f64 as i32, 3);             // float to int: truncates toward zero...
assert_eq!(1e20_f64 as i32, i32::MAX);      // ...saturates at the limits...
assert_eq!(f64::NAN as i32, 0);             // ...and NaN becomes 0
```

> ✅ **Best practice:** reach for `from` first, `try_from` second, and `as` last. Every `as` between integer types is a place where data can vanish without a warning. `usize` to and from `u64` has no `From` in either direction (portability), so use `try_from` there.

### 5.6 Arithmetic details that bite

```rust
assert_eq!(7 / 2, 3);                      // integer division truncates toward zero
assert_eq!(-7 / 2, -3);
assert_eq!(-7 % 2, -1);                    // remainder takes the sign of the left operand
assert_eq!((-7_i32).rem_euclid(2), 1);     // true modulo: never negative
assert_eq!(2_i32.pow(10), 1024);
```

- Integer division by zero **always panics**, in debug and release. Use `checked_div` if the divisor is untrusted.
- `i32::MIN / -1` and `i32::MIN.abs()` overflow, because +2,147,483,648 does not exist in an `i32`.
- The midpoint `(low + high) / 2` can overflow. Write `low + (high - low) / 2`.

### 5.7 Bit operations

```rust
let flags: u8 = 0b0000_0101;

assert_eq!(flags & 0b0000_0100, 4);     // AND: test a bit
assert_eq!(flags | 0b0000_0010, 7);     // OR: set a bit
assert_eq!(flags ^ 0b0000_0001, 4);     // XOR: toggle a bit
assert_eq!(!flags, 0b1111_1010);        // NOT is `!` in Rust (there is no `~`)
assert_eq!(1_u32 << 4, 16);             // shift left by n = multiply by 2ⁿ
assert_eq!(-16_i32 >> 2, -4);           // >> on signed types preserves the sign
assert_eq!(flags.count_ones(), 2);
```

Also handy: `leading_zeros`, `trailing_zeros`, `rotate_left`, `is_power_of_two`, `swap_bytes`.

### 5.8 Which integer should I use?

| Situation | Type |
|:--|:--|
| No particular reason | `i32` (the default, and fast everywhere) |
| Index, length, size, count of things in memory | `usize` |
| Raw bytes, binary data, ASCII | `u8` |
| IDs, timestamps, file sizes, large counters | `u64` or `i64` |
| A file format or protocol specifies a width | Exactly that width |
| Millions of small values in an array | The smallest type that fits (cache efficiency) |
| Can the value be negative? If not... | ...prefer unsigned, but watch subtraction |

> 🎯 **Interview**

<details>
<summary><b>What happens on integer overflow in Rust?</b></summary>

In debug builds arithmetic overflow panics. In release builds it wraps using two's complement, unless `overflow-checks = true` is set in the profile. It is never undefined behavior. For explicit control use the `checked_*`, `wrapping_*`, `saturating_*`, and `overflowing_*` methods.

</details>

<details>
<summary><b>What is the difference between <code>as</code>, <code>From</code>, and <code>TryFrom</code> for numbers?</b></summary>

`From`/`Into` only exist for conversions that can never lose information (`u8` → `u32`), so they are checked at compile time. `TryFrom`/`TryInto` check the value at runtime and return a `Result`. `as` always succeeds and silently truncates or reinterprets bits, so it is the one to be suspicious of in code review.

</details>

<details>
<summary><b>How big is <code>usize</code>, and why are indices <code>usize</code>?</b></summary>

It is the width of a pointer on the compilation target: 8 bytes on 64-bit, 4 bytes on 32-bit. An index is an offset into memory, so the type that can address all of memory is the natural choice. It is unsigned because a negative index is meaningless.

</details>

---

## 6. Floats, Booleans, and Characters

### 6.1 Floating point: `f32` and `f64`

Both follow the **IEEE 754** standard. `f64` is the default and is what you should use unless memory or a GPU/graphics API says otherwise.

| | `f32` | `f64` |
|:--|:--|:--|
| Size | 4 bytes | 8 bytes |
| Layout (sign / exponent / fraction bits) | 1 / 8 / 23 | 1 / 11 / 52 |
| Precision | ~7 decimal digits | ~15–16 decimal digits |
| Largest value (`MAX`) | ≈ 3.4 × 10³⁸ | ≈ 1.8 × 10³⁰⁸ |
| Smallest positive normal (`MIN_POSITIVE`) | ≈ 1.2 × 10⁻³⁸ | ≈ 2.2 × 10⁻³⁰⁸ |
| Integers exactly representable up to | 2²⁴ (16,777,216) | 2⁵³ (≈ 9 × 10¹⁵) |

> ⚠️ **Pitfall:** `f64::MIN` is the most **negative** number (≈ −1.8 × 10³⁰⁸), not the smallest positive one. That is `f64::MIN_POSITIVE`.

**Floats are approximations.** Most decimal fractions have no exact binary representation:

```rust
assert!(0.1 + 0.2 != 0.3);                         // it is 0.30000000000000004
assert!((0.1_f64 + 0.2 - 0.3).abs() < 1e-10);      // compare with a tolerance instead

assert_eq!(1.0_f64 / 0.0, f64::INFINITY);          // float division by zero does NOT panic
assert!((0.0_f64 / 0.0).is_nan());                 // 0/0 is NaN: "not a number"
assert!(f64::NAN != f64::NAN);                     // NaN is not equal to anything, itself included
```

**The NaN consequence.** Because `NaN != NaN`, floats cannot promise a total ordering or a consistent equality. So `f32`/`f64` implement `PartialEq` and `PartialOrd` but **not** `Eq`, `Ord`, or `Hash`. In practice:

| You want to | Problem | Solution |
|:--|:--|:--|
| Sort a `Vec<f64>` | `.sort()` needs `Ord` | `v.sort_by(f64::total_cmp)` |
| Find the max | `.max()` on the iterator needs `Ord` | `.copied().fold(f64::NEG_INFINITY, f64::max)` |
| Use a float as a `HashMap` key | Needs `Eq + Hash` | Don't. Use integers (e.g., scaled units) |

```rust
let mut v: Vec<f64> = vec![2.5, -1.0, 9.75];
v.sort_by(|a, b| a.total_cmp(b));       // v.sort() would not compile
assert_eq!(v, [-1.0, 2.5, 9.75]);

let max = v.iter().copied().fold(f64::NEG_INFINITY, f64::max);
assert_eq!(max, 9.75);
```

> ✅ **Best practice:** never store money in a float. Use an integer count of the smallest unit (`i64` cents) or a decimal crate such as `rust_decimal`.

### 6.2 `bool`

One byte, either `true` or `false`. Rust has **no truthiness**: `if count { ... }` is a type error when `count` is a number. Write `if count != 0`.

```rust
let logged_in = true;
let is_admin = false;
assert!(logged_in && !is_admin);     // && and || short-circuit
assert_eq!(true as i32, 1);          // bool → integer is allowed; integer → bool is not
```

### 6.3 `char`

A `char` is one **Unicode scalar value**, always **4 bytes**, written with single quotes. It is not a byte, and it is not always what a human calls a "character" (see [Chapter 11](#11-strings)).

```rust
let c = 'é';
assert_eq!(std::mem::size_of::<char>(), 4);     // 4 bytes in memory as a char...
assert_eq!(c.len_utf8(), 2);                    // ...but 2 bytes when encoded inside a string
assert_eq!('A' as u32, 65);
assert_eq!(char::from_u32(0x1F980), Some('🦀'));
assert_eq!('7'.to_digit(10), Some(7));
assert!('a'.is_ascii_lowercase());
```

### 6.4 The unit type `()` and the never type `!`

- **`()`**, pronounced "unit", is the type with exactly one value, also written `()`. It takes zero bytes. A function with no return type returns `()`.
- **`!`**, the "never" type, is the type of expressions that never produce a value: `panic!()`, `return`, `break`, `continue`, an infinite `loop`, `std::process::exit()`. Because it can never exist, it coerces to any type, which is why this type-checks:

```rust
fn parse_or_exit(s: &str) -> i32 {
    match s.parse::<i32>() {
        Ok(n) => n,                        // this arm is an i32
        Err(_) => std::process::exit(1),   // this arm is `!`, which fits anywhere
    }
}
```

You will mostly meet `!` as a return type (`fn fail() -> !`). Since Rust 1.100 it is a fully stable type that can be named anywhere, for example `Result<T, !>` for an operation that cannot fail.

---

## 7. Tuples, Arrays, and Slices

### 7.1 Tuples

A fixed-size group of values that may have **different** types.

```rust
let point: (i32, f64, &str) = (3, 4.5, "origin");
let (x, y, label) = point;          // destructure
assert_eq!(point.0, 3);             // or access by position
```

> ✅ **Best practice:** tuples are fine for two or three closely related values, such as returning `(quotient, remainder)`. Once the fields need names to be understood, define a struct.

### 7.2 Arrays: `[T; N]`

A fixed number of values of the **same** type, stored inline with no heap allocation. The length is part of the type: `[i32; 3]` and `[i32; 4]` are different types.

```rust
let a = [10, 20, 30, 40, 50];       // type: [i32; 5]
let zeros = [0u8; 1024];            // 1024 bytes, all zero
assert_eq!(a.len(), 5);
assert_eq!(a[0], 10);
assert_eq!(a.get(9), None);         // .get() returns an Option instead of panicking
```

**Indexing is always bounds-checked.** An out-of-range index is a clean panic, never a read of someone else's memory:

```rust
let a = [1, 2, 3];
let i: usize = "7".parse().unwrap();    // an index known only at runtime
let x = a[i];                           // 💥 index out of bounds: the len is 3 but the index is 7
```

> ⚠️ **Pitfall:** arrays live on the stack when they are local variables. `let buf = [0u8; 10_000_000];` asks for 10 MB of stack and will overflow it. For large or runtime-sized buffers use `vec![0u8; n]`.

### 7.3 Slices: `&[T]`

A slice is a **borrowed view** into a contiguous run of elements owned by something else: an array, a `Vec`, or another slice. It copies nothing.

```rust
let a = [10, 20, 30, 40, 50];
let mid: &[i32] = &a[1..4];             // elements at index 1, 2, 3
assert_eq!(mid, [20, 30, 40]);
assert_eq!(&a[..2], [10, 20]);          // from the start
assert_eq!(&a[3..], [40, 50]);          // to the end
assert_eq!(&a[1..=2], [20, 30]);        // ..= includes the end index
```

> 🧠 **Under the hood:** a slice reference is a **fat pointer**: two machine words, an address and a length (16 bytes on 64-bit).
>
> ```text
>  a:     ┌────┬────┬────┬────┬────┐
>         │ 10 │ 20 │ 30 │ 40 │ 50 │
>         └────┴────┴────┴────┴────┘
>                ▲
>  mid:   ┌──────┴───┬─────────┐
>         │ pointer  │ len = 3 │
>         └──────────┴─────────┘
> ```

Slices are why one function can serve every kind of sequence:

```rust
fn sum(values: &[i32]) -> i32 {
    values.iter().sum()
}

fn main() {
    let array = [1, 2, 3];
    let vector = vec![4, 5, 6];
    assert_eq!(sum(&array), 6);           // an array
    assert_eq!(sum(&vector), 15);         // a Vec
    assert_eq!(sum(&vector[1..]), 11);    // part of a Vec
}
```

> ✅ **Best practice:** function parameters should be `&[T]`, not `&Vec<T>`, and `&str`, not `&String`. The slice form accepts strictly more callers and costs nothing.

**Slice methods you will use constantly:** `len`, `is_empty`, `first`, `last`, `get`, `iter`, `contains`, `starts_with`, `split_at`, `chunks`, `windows`, `sort`, `binary_search`, `reverse`, `to_vec`.

---

## 8. Functions and Control Flow

### 8.1 Functions

```rust
fn area(width: u32, height: u32) -> u32 {
    width * height      // no semicolon: the final expression is the return value
}
```

- Parameter types and the return type are **always** written out. Inference stops at function boundaries on purpose, so signatures are reliable documentation.
- `return value;` exists for early exits. The idiomatic final value has no `return` and no semicolon.

### 8.2 Expressions vs statements

This distinction drives much of Rust's syntax.

- An **expression** evaluates to a value: `5`, `x + 1`, a function call, a `{ block }`, `if`, `match`.
- A **statement** performs an action and has no value: `let x = 5;`, or any expression followed by `;`.

```rust
let y = {
    let x = 3;
    x + 1               // the block's value is 4
};
let size = if y > 3 { "big" } else { "small" };    // `if` is an expression; no ternary operator needed
assert_eq!(size, "big");
```

> ⚠️ **Pitfall:** the stray semicolon. It turns your return value into a statement, and the function returns `()` instead.
>
> ```rust
> fn double(x: i32) -> i32 {
>     x * 2;      // ❌ E0308: mismatched types: expected `i32`, found `()`
> }
> ```

### 8.3 Loops

```rust
// `loop`: runs until `break`, and `break` can carry a value out
let mut n = 0;
let first_power_over_100 = loop {
    n += 1;
    if 2_i32.pow(n) > 100 { break 2_i32.pow(n); }
};
assert_eq!(first_power_over_100, 128);

// `while`: runs while a condition holds
let mut countdown = 3;
while countdown > 0 { countdown -= 1; }

// `for`: iterates over anything iterable. This is the loop you will write 95% of the time
for i in 0..3 { print!("{i} "); }                    // 0 1 2      (end excluded)
for i in (1..=3).rev() { print!("{i} "); }           // 3 2 1      (end included, reversed)
for (i, ch) in "abc".chars().enumerate() { print!("{i}:{ch} "); }
```

Nested loops can be exited by name with a **label**:

```rust
'outer: for x in 0..10 {
    for y in 0..10 {
        if x * y == 42 { break 'outer; }
    }
}
```

> ✅ **Best practice:** prefer `for item in &collection` over `for i in 0..collection.len()`. It cannot go out of bounds, cannot be off by one, and is often faster because no bounds checks are needed.

### 8.4 `match` at a glance

`match` compares a value against patterns and **must cover every case**. It gets its own chapter ([14](#14-enums-and-pattern-matching)); here is the shape:

```rust
let n = 7;
let kind = match n {
    0 => "zero",
    1 | 2 | 3 => "small",       // several values
    4..=9 => "medium",          // an inclusive range
    _ => "large",               // everything else
};
assert_eq!(kind, "medium");
```

### 8.5 Coming from another language

| You might look for | Rust does this instead |
|:--|:--|
| `x++`, `x--` | `x += 1`, `x -= 1` |
| Ternary `a ? b : c` | `if a { b } else { c }` |
| `null` / `nil` / `None` pointer | `Option<T>` |
| Exceptions, `try` / `catch` | `Result<T, E>` and the `?` operator |
| Function overloading | Traits and generics |
| Default / named arguments | Builder pattern or a config struct with `Default` |
| Classes and inheritance | Structs + traits, composition |
| Implicit `int` → `long` | Explicit `from` / `try_from` / `as` |
| C-style `for (i = 0; i < n; i++)` | `for i in 0..n` |

---

# Part III: The Ownership Model

This is the part that makes Rust *Rust*. Everything after it builds on these four chapters, and every Rust interview tests them.

## 9. Ownership

> **In one sentence:** every value has exactly one owner, and the value is freed the instant its owner goes out of scope.

### 9.1 The three rules

1. Each value has a single **owner** (a variable, a struct field, a collection slot…).
2. There is only **one owner at a time**.
3. When the owner goes out of scope, the value is **dropped** and its resources are released.

No garbage collector runs. No `free` is called by you. The compiler inserts the cleanup at exactly the right place.

### 9.2 Moves

Assigning or passing a value **moves** ownership. The old name becomes unusable.

```rust
let s1 = String::from("hello");
let s2 = s1;                // ownership moves from s1 to s2
println!("{s1}");           // ❌ E0382: borrow of moved value: `s1`
```

> 🧠 **Under the hood:** a `String` is three words on the stack (pointer, length, capacity) that manage a heap buffer.
>
> ```text
>  Before the move                       After `let s2 = s1;`
>
>  s1 ┌─────┬─────┬─────┐                s1   (compiler forbids any further use)
>     │ ptr │ len │ cap │
>     └──┬──┴─────┴─────┘                s2 ┌─────┬─────┬─────┐
>        ▼                                  │ ptr │ len │ cap │
>      ┌───┬───┬───┬───┬───┐                └──┬──┴─────┴─────┘
>      │ h │ e │ l │ l │ o │  heap             ▼
>      └───┴───┴───┴───┴───┘                 ┌───┬───┬───┬───┬───┐
>                                            │ h │ e │ l │ l │ o │  same heap buffer
>                                            └───┴───┴───┴───┴───┘
> ```
>
> A move copies those 24 stack bytes and **nothing on the heap**. It is cheap. If both `s1` and `s2` stayed valid, both would free the same buffer at the end of the scope: a double free. Invalidating `s1` is pure compile-time bookkeeping with zero runtime cost.

### 9.3 `Copy` vs `Clone`

Some types are so simple that duplicating their bits is always safe. These are **`Copy`** types: assignment copies them and the original stays valid.

| `Copy` (assignment copies) | Not `Copy` (assignment moves) |
|:--|:--|
| All integers and floats, `bool`, `char` | `String`, `Vec<T>`, `Box<T>`, `HashMap<K, V>` |
| Shared references `&T` | Exclusive references `&mut T` |
| Tuples and arrays made only of `Copy` types | Anything that owns a heap allocation or implements `Drop` |

```rust
let a = 5;
let b = a;                      // i32 is Copy: both remain usable
assert_eq!(a + b, 10);

let s1 = String::from("hi");
let s2 = s1.clone();            // explicit deep copy: allocates a second buffer
assert_eq!(s1, s2);             // both valid
```

| | `Copy` | `Clone` |
|:--|:--|:--|
| How it happens | Implicitly, on assignment or when passed to a function | Explicitly, by calling `.clone()` |
| Cost | Always a cheap bitwise copy | Anything: may allocate and copy megabytes |
| Custom logic allowed | No | Yes |
| Requirement | Every field is `Copy`, and the type has no `Drop` | None |

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
struct Point { x: f64, y: f64 }

let p = Point { x: 1.0, y: 2.0 };
let q = p;                       // copied, because Point is Copy
assert_eq!(p, q);
```

> ✅ **Best practice:** derive `Copy` for small plain-data types (coordinates, IDs, simple enums). Do not derive it for large structs, or for types that might own heap data later: removing `Copy` breaks every user of the type.

### 9.4 Ownership and functions

Passing an argument follows the same rule as assignment: it moves or it copies.

```rust
fn consume(s: String) -> usize {
    s.len()
}   // `s` is dropped here and its heap buffer is freed

fn main() {
    let name = String::from("Ferris");
    let n = consume(name);      // `name` moves into the function
    // `name` can no longer be used here
    assert_eq!(n, 6);
}
```

Handing values back through return values gets tedious fast. The real answer is **borrowing**, in the next chapter.

### 9.5 `Drop` and RAII

**RAII** (Resource Acquisition Is Initialization) means a resource is tied to a value: when the value is dropped, the resource is released. Memory is freed, files and sockets are closed, locks are unlocked. There is no `finally`, no `defer`, and nothing to forget.

```rust
struct Noisy(&'static str);

impl Drop for Noisy {
    fn drop(&mut self) {
        println!("dropping {}", self.0);
    }
}

fn main() {
    let _a = Noisy("a");
    let _b = Noisy("b");
    {
        let _c = Noisy("c");
    }                           // prints: dropping c
    println!("end of main");
}                               // prints: dropping b, then dropping a
```

**Drop order:**

| What | Order |
|:--|:--|
| Local variables | **Reverse** order of declaration |
| Struct fields | Declaration order, top to bottom |
| Temporaries | At the end of the statement that created them |
| On demand | `drop(value)`: an ordinary function that takes ownership and lets the value go |

### 9.6 Getting a value out of a place you only borrow

You cannot move a value out of a `Vec` slot or from behind a reference, because that would leave a hole:

```rust
let names = vec![String::from("a"), String::from("b")];
let first = names[0];       // ❌ E0507: cannot move out of index of `Vec<String>`
```

| You want | Use |
|:--|:--|
| Just to look | `&names[0]` |
| A copy | `names[0].clone()` |
| To take it and shift the rest | `names.remove(0)`, or `swap_remove(0)` when order does not matter |
| To take it and leave a default behind | `std::mem::take(&mut names[0])` |
| To take the value out of an `Option` | `option.take()`, which leaves `None` |

```rust
let mut names = vec![String::from("a"), String::from("b")];
let first = std::mem::take(&mut names[0]);      // moves the String out, leaves "" in its place
assert_eq!(first, "a");
assert_eq!(names[0], "");

let mut slot = Some(3);
let value = slot.take();
assert_eq!((value, slot), (Some(3), None));
```

### 9.7 Summary: what does `let b = a;` do?

| Type of `a` | What happens | Is `a` usable afterwards? |
|:--|:--|:--|
| `i32`, `f64`, `bool`, `char` | Bitwise copy | Yes |
| `&T` | The pointer is copied | Yes |
| `String`, `Vec<T>`, `Box<T>` | Move: stack part copied, heap untouched | **No** |
| `Rc<T>`, `Arc<T>` | Move. Call `.clone()` to share instead | **No** |

> 🎯 **Interview**

<details>
<summary><b>Explain ownership in Rust.</b></summary>

Every value has exactly one owner. Assigning or passing the value moves ownership (unless the type is `Copy`). When the owner goes out of scope the value is dropped and its resources are released. This gives deterministic memory management with no garbage collector and no manual `free`, and it makes use-after-free and double-free impossible in safe code.

</details>

<details>
<summary><b>What is the difference between <code>Copy</code> and <code>Clone</code>?</b></summary>

`Copy` is an implicit, bitwise duplication that happens automatically on assignment and is only allowed for types with no heap resources and no `Drop`. `Clone` is an explicit `.clone()` call that can run arbitrary code and may be expensive. Every `Copy` type is also `Clone`.

</details>

<details>
<summary><b>Is a move expensive?</b></summary>

No. A move is a shallow copy of the value's inline bytes (for a `Vec`, 24 bytes) and is frequently optimized away entirely. Heap data is not touched. The "invalidation" of the source is compile-time only.

</details>

<details>
<summary><b>Can safe Rust leak memory?</b></summary>

Yes. Leaks are considered safe because they cannot corrupt memory. Sources include `Rc` reference cycles, `std::mem::forget`, `Box::leak`, and collections that grow forever. Rust guarantees no use-after-free and no double free; it does not guarantee that destructors run.

</details>

---

## 10. Borrowing and References

> **In one sentence:** a reference lets you use a value without owning it, under one rule: **many readers or one writer, never both.**

### 10.1 Two kinds of reference

| | `&T` shared reference | `&mut T` exclusive reference |
|:--|:--|:--|
| Read through it | Yes | Yes |
| Write through it | No | Yes |
| How many at once | Any number | Exactly one, with no `&T` alive beside it |
| `Copy` | Yes | No |

```rust
fn total(values: &[i32]) -> i32 {           // shared borrow: read-only
    values.iter().sum()
}

fn add_bonus(values: &mut Vec<i32>) {       // exclusive borrow: may modify
    values.push(100);
}

fn main() {
    let mut scores = vec![10, 20];
    add_bonus(&mut scores);                 // lend it out read-write
    let sum = total(&scores);               // lend it out read-only
    assert_eq!(sum, 130);
    assert_eq!(scores.len(), 3);            // we still own it
}
```

### 10.2 The rules

> At any moment, a value may have **either** any number of `&T` **or** exactly one `&mut T`.
> A reference must never outlive the value it points to.

The slogan is **aliasing XOR mutability**: data may be shared, or it may be mutated, but not both at once.

### 10.3 The bug this prevents

```rust
let mut v = vec![1, 2, 3];
let first = &v[0];          // shared borrow of `v`
v.push(4);                  // ❌ E0502: cannot borrow `v` as mutable because it is also borrowed as immutable
println!("{first}");
```

`push` may need a bigger buffer. It would allocate a new one, copy the elements, and **free the old one**, leaving `first` pointing at freed memory. In C++ this compiles and is undefined behavior ("iterator invalidation"). In Rust it does not compile.

The same rule is what makes data races impossible: two threads touching one value are just two references.

### 10.4 A borrow ends at its last use

Borrows are not tied to curly braces. A reference stops counting the moment it is last used (this is called *non-lexical lifetimes*, NLL).

```rust
let mut s = String::from("hi");
let r1 = &s;
let r2 = &s;
println!("{r1} {r2}");      // last use of r1 and r2: their borrows end here
let r3 = &mut s;            // so an exclusive borrow is allowed now
r3.push('!');
```

### 10.5 No dangling references

```rust
fn dangle() -> &String {            // ❌ E0106: missing lifetime specifier
    let s = String::from("hi");
    &s                              // `s` is dropped when the function returns
}
```

The fix is to return the owned value: `fn no_dangle() -> String`. Ownership moves out to the caller and nothing is freed.

### 10.6 Using a reference

```rust
let mut count = 10;
let r = &mut count;
*r += 1;                        // `*` follows the reference to the value behind it
assert_eq!(count, 11);

let name = String::from("Ferris");
let r = &name;
assert_eq!(r.len(), 6);         // method calls dereference automatically
```

> 🧠 **Under the hood:** at runtime a reference is just a pointer: 8 bytes, never null, always aligned, always pointing at a live value. Every rule in this chapter is checked at compile time and costs nothing at runtime.

### 10.7 Choosing a parameter type

| The function needs to… | Parameter | Call site |
|:--|:--|:--|
| Only read the value | `&T` | `f(&x)` |
| Modify the caller's value | `&mut T` | `f(&mut x)` |
| Keep, store, or consume the value | `T` | `f(x)` |
| Read a small `Copy` value (`i32`, `char`…) | `T` | `f(x)` |

Default to `&T`. Take ownership only when the function really needs to keep the value.

### 10.8 Working *with* the borrow checker

| Error | What it means | Usual fix |
|:--|:--|:--|
| **E0382** use of moved value | You used a value after giving it away | Pass `&x` instead; clone if you truly need two owners |
| **E0499** second mutable borrow | Two `&mut` alive at once | End the first borrow sooner; borrow separate fields; `split_at_mut` |
| **E0502** mutable while immutable | A reader is alive while you write | Finish reading first; copy out the small value you need |
| **E0505** move out while borrowed | You moved something a reference still points to | Stop using the reference first, or clone |
| **E0515** return reference to local | The data dies when the function returns | Return the owned value |
| **E0597** does not live long enough | The owner is dropped before the reference | Declare the owner in the outer scope |

Three techniques solve most real cases:

```rust
// 1. Copy out what you need, so the borrow ends immediately
let mut scores = vec![3, 1, 2];
let max = *scores.iter().max().unwrap();    // an i32 copy, not a reference into `scores`
scores.push(max + 1);

// 2. Borrow different fields separately: the compiler tracks them individually
struct Player { name: String, score: u32 }
let mut p = Player { name: String::from("Ada"), score: 0 };
let name = &p.name;         // shared borrow of one field
p.score += 10;              // mutation of another field: allowed
println!("{name}: {}", p.score);

// 3. Hold an index or key instead of a reference across a mutation
let mut queue = vec!["a", "b", "c"];
let idx = queue.iter().position(|&x| x == "b").unwrap();
queue.push("d");
assert_eq!(queue[idx], "b");
```

> ✅ **Best practice:** when you are learning and stuck, `.clone()` and keep moving. It is correct, just not always optimal. Come back once the program works. What you should not do is make `clone()` a reflex in hot loops.

> 🎯 **Interview**

<details>
<summary><b>What are the borrowing rules, and why do they exist?</b></summary>

At any time a value can have any number of shared references or exactly one exclusive reference, and no reference may outlive its referent. The rules make it impossible to mutate data while someone else can observe it, which eliminates dangling pointers, iterator invalidation, and data races at compile time.

</details>

<details>
<summary><b>Why can't I push to a <code>Vec</code> while holding a reference to one of its elements?</b></summary>

Pushing may reallocate the buffer, which would free the memory the reference points to. The compiler sees a shared borrow still alive while `push` needs an exclusive borrow, and rejects it (E0502).

</details>

<details>
<summary><b>Is <code>&amp;mut T</code> best described as "mutable"?</b></summary>

"Exclusive" is more accurate. `&mut T` guarantees no other reference to the value exists for as long as it lives. Mutation is permitted *because* of that exclusivity. Conversely, some types can be mutated through `&T` (interior mutability: `Cell`, `RefCell`, `Mutex`, atomics).

</details>

---

## 11. Strings

> **In one sentence:** `String` owns text, `&str` borrows it, and both are always valid UTF-8.

### 11.1 `String` vs `&str`

| | `String` | `&str` |
|:--|:--|:--|
| Ownership | **Owns** its buffer | **Borrows** someone else's bytes |
| Growable | Yes | No |
| Lives | Buffer on the heap | Wherever the data is: inside a `String`, or baked into the binary |
| Size of the value | 24 bytes (pointer, length, capacity) | 16 bytes (pointer, length) |
| Analogy | `Vec<u8>` that is guaranteed UTF-8 | `&[u8]` that is guaranteed UTF-8 |
| Use for | Struct fields, return values, text you build | Function parameters, views, literals |

```rust
let literal: &str = "hello";                    // stored in the binary; type is &'static str
let owned: String = String::from("hello");      // heap-allocated copy
let also_owned = "hello".to_string();           // same thing
let view: &str = &owned;                        // borrowing a String as &str is free
let part: &str = &owned[0..2];                  // "he": a view of part of it
```

> 🧠 **Under the hood**
>
> ```text
>  owned   ┌─────┬───────┬───────┐
>          │ ptr │ len 5 │ cap 5 │      String: owns the buffer
>          └──┬──┴───────┴───────┘
>             ▼
>  heap     ┌───┬───┬───┬───┬───┐
>           │ h │ e │ l │ l │ o │
>           └───┴───┴───┴───┴───┘
>             ▲
>  part    ┌──┴──┬───────┐
>          │ ptr │ len 2 │              &str: borrows "he"
>          └─────┴───────┘
> ```

> ✅ **Best practice:** **take `&str`, return `String`.** A `&str` parameter accepts literals, `String`s (via `&s`), and slices. A function that creates new text returns an owned `String`. Struct fields are `String` unless you have a specific reason to borrow.

### 11.2 UTF-8: bytes are not characters

Rust strings are UTF-8, where one character takes **1 to 4 bytes**.

```rust
let s = "héllo";
assert_eq!(s.len(), 6);                     // len() counts BYTES: é takes two
assert_eq!(s.chars().count(), 5);           // counting chars walks the whole string
assert_eq!(s.chars().nth(1), Some('é'));    // O(n): must scan from the start
assert_eq!(s.as_bytes()[0], b'h');          // raw bytes can be indexed in O(1)
```

That is why integer indexing is not allowed:

```rust
let s = "héllo";
let c = s[1];       // ❌ E0277: the type `str` cannot be indexed by `{integer}`
```

Indexing is expected to be O(1), and the *n*-th character of a UTF-8 string cannot be found without scanning. Rust makes you say what you mean:

| You want | Write | Cost |
|:--|:--|:--|
| The *n*-th character | `s.chars().nth(n)` | O(n) |
| The *n*-th byte | `s.as_bytes()[n]` | O(1) |
| A substring by byte range | `&s[a..b]` or the non-panicking `s.get(a..b)` | O(1) |
| Each char with its byte offset | `s.char_indices()` | O(n) total |

> ⚠️ **Pitfall:** range slicing uses **byte** offsets and panics if an offset lands inside a character.
>
> ```rust
> let s = "héllo";
> let bad = &s[0..2];     // 💥 byte index 2 is not a char boundary; it is inside 'é'
> ```

**Three ways to count "characters":**

```rust
let s = "e\u{301}";                     // 'e' + a combining accent: displays as a single é
assert_eq!(s.len(), 3);                 // 3 bytes
assert_eq!(s.chars().count(), 2);       // 2 chars (Unicode scalar values)
                                        // 1 grapheme cluster: what a human calls one character
```

Grapheme clusters need the `unicode-segmentation` crate. If you are truncating or reversing user-visible text, that is the level you want.

### 11.3 Building and transforming strings

```rust
let mut s = String::with_capacity(16);      // pre-allocate when you know the rough size
s.push('H');                                // append one char
s.push_str("ello");                         // append a &str

let name = "Ferris";
let greeting = format!("{s}, {name}!");     // the everyday tool; borrows its arguments
assert_eq!(greeting, "Hello, Ferris!");

assert_eq!(["a", "b", "c"].join("-"), "a-b-c");
```

```rust
let line = "  name = Ferris  ";
let (key, value) = line.trim().split_once(" = ").unwrap();
assert_eq!((key, value), ("name", "Ferris"));

assert!(value.starts_with("Fer"));
assert_eq!(value.to_uppercase(), "FERRIS");
assert_eq!(value.replace("r", "R"), "FeRRis");
assert_eq!("a,b,c".split(',').collect::<Vec<_>>(), ["a", "b", "c"]);
assert_eq!("42".parse::<i32>(), Ok(42));
assert_eq!("stressed".chars().rev().collect::<String>(), "desserts");
```

> ⚠️ **Pitfall:** `s1 + &s2` **moves** `s1`. Prefer `format!("{s1}{s2}")`, which borrows both and reads better.

### 11.4 Formatting

| Syntax | Meaning | Example output |
|:--|:--|:--|
| `{}` | `Display`: for end users | `42` |
| `{:?}` | `Debug`: for developers | `Some("hi")` |
| `{:#?}` | Pretty-printed `Debug` | multi-line, indented |
| `{name}` | Captures a variable in scope | |
| `{:>8}` `{:<8}` `{:^8}` | Right, left, center in width 8 | `      ab` |
| `{:.2}` | Two decimal places | `3.14` |
| `{:08.3}` | Zero-padded to width 8, three decimals | `0003.142` |
| `{:#x}` `{:#b}` | Hex, binary | `0xff`, `0b101` |

```rust
let pi = 3.14159;
assert_eq!(format!("{pi:.2}"), "3.14");
assert_eq!(format!("{:>6}|", "ab"), "    ab|");
assert_eq!(format!("{:08.3}", pi), "0003.142");
assert_eq!(format!("{:#x} {:#b}", 255, 5), "0xff 0b101");
assert_eq!(format!("{:?}", Some("hi")), "Some(\"hi\")");
```

### 11.5 The other string types

You will not need these on day one, but you will see them in real code.

| Owned / borrowed | What it is for |
|:--|:--|
| `String` / `&str` | UTF-8 text. The default |
| `PathBuf` / `&Path` | File system paths |
| `OsString` / `&OsStr` | Strings from the OS (file names, env vars) that may not be valid UTF-8 |
| `CString` / `&CStr` | NUL-terminated strings for C interop |
| `Vec<u8>` / `&[u8]` | Arbitrary bytes that are not necessarily text |
| `Cow<'_, str>` | "Maybe borrowed, maybe owned" ([Chapter 19](#19-smart-pointers-and-interior-mutability)) |

> 🎯 **Interview**

<details>
<summary><b>What is the difference between <code>String</code> and <code>&amp;str</code>?</b></summary>

`String` is an owned, growable, heap-allocated UTF-8 buffer (pointer, length, capacity). `&str` is a borrowed, immutable view into UTF-8 bytes stored somewhere else (pointer, length). `&String` coerces to `&str` automatically, so functions should accept `&str`.

</details>

<details>
<summary><b>Why can't you index a string with <code>s[0]</code>?</b></summary>

Strings are UTF-8, so characters are 1–4 bytes wide. Returning the *n*-th character requires a linear scan, and returning the *n*-th byte could hand back half a character. Rust refuses to guess and offers `.chars()`, `.bytes()`, and byte-range slicing instead.

</details>

<details>
<summary><b>What is the type of a string literal, and where is it stored?</b></summary>

`&'static str`. The bytes are embedded in the read-only data section of the executable, so the reference is valid for the entire run of the program.

</details>

---

## 12. Lifetimes

> **In one sentence:** a lifetime is the compiler's name for "the span of code in which this reference is valid", and annotations describe how the lifetimes of inputs and outputs relate.

### 12.1 The problem lifetimes solve

```rust
fn longest(a: &str, b: &str) -> &str {      // ❌ E0106: missing lifetime specifier
    if a.len() >= b.len() { a } else { b }
}
```

The compiler checks each function using only its **signature**. This signature does not say whether the result borrows from `a` or from `b`, so callers cannot know how long the result stays valid. You tell it:

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}
```

Read `'a` as: *"there is some span of code during which both `a` and `b` are valid; the result is valid for that span and no longer."* In practice that is the shorter of the two.

Now the compiler can protect callers:

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let outer = String::from("a long string");
    let result;
    {
        let inner = String::from("short");
        result = longest(&outer, &inner);   // ❌ E0597: `inner` does not live long enough
    }
    println!("{result}");
}
```

> **The key idea:** lifetime annotations **describe**; they do not **prescribe**. They never make a value live longer. They state a relationship, and the compiler rejects any code that violates it.

### 12.2 Why you rarely write them: elision

The compiler fills lifetimes in with three rules. Only when they leave the output undetermined must you annotate.

1. Every reference parameter gets its own lifetime.
2. If there is **exactly one** input lifetime, every output reference gets it.
3. If one parameter is `&self` or `&mut self`, every output reference gets **its** lifetime.

| You write | The compiler sees | Rule |
|:--|:--|:--|
| `fn first(s: &str) -> &str` | `fn first<'a>(s: &'a str) -> &'a str` | 2 |
| `fn name(&self) -> &str` | `fn name<'a>(&'a self) -> &'a str` | 3 |
| `fn pick(a: &str, b: &str) -> &str` | Ambiguous: **you must annotate** | none applies |

### 12.3 Structs that hold references

A struct that stores a reference needs a lifetime parameter. It says: *an instance cannot outlive the data it borrows.*

```rust
struct Parser<'a> {
    input: &'a str,
}

impl<'a> Parser<'a> {
    fn first_word(&self) -> &'a str {
        self.input.split_whitespace().next().unwrap_or("")
    }
}

fn main() {
    let text = String::from("hello world");
    let parser = Parser { input: &text };
    assert_eq!(parser.first_word(), "hello");
}
```

> ✅ **Best practice:** default to **owned** fields (`String`, `Vec<T>`). Borrowed fields are an optimization for short-lived views such as parsers and iterators, and the `<'a>` spreads into every type that contains the struct.

### 12.4 `'static`

`'static` has two related meanings, and mixing them up is the most common lifetime mistake.

| Form | Meaning | Examples |
|:--|:--|:--|
| `&'static T` | A reference valid for the rest of the program | String literals, `static` items |
| `T: 'static` | `T` holds **no borrowed data that could expire**. It *can* live as long as needed; it does not have to | `String`, `Vec<u8>`, `i32`, `Arc<Mutex<T>>`: every fully owned type |

You meet the second form in `std::thread::spawn` and `tokio::spawn`. They require `'static` because the new thread or task may outlive the function that started it, so it cannot borrow that function's locals. The fix is to **move owned data in**, not to make anything live forever.

```rust
fn run_in_background<T: Send + 'static>(value: T) { /* could move `value` to another thread */ }

fn main() {
    let owned = String::from("hi");
    run_in_background(owned);           // fine: a String owns its data

    let local = String::from("hi");
    run_in_background(&local);          // ❌ E0597: `local` does not live long enough
}
```

### 12.5 Other syntax you will see

```rust
// The result borrows only from `text`, so `pattern` needs no shared lifetime.
fn after<'a>(text: &'a str, pattern: &str) -> &'a str {
    text.split_once(pattern).map_or("", |(_, rest)| rest)
}

fn main() {
    assert_eq!(after("key=value", "="), "value");
}
```

| Syntax | Meaning |
|:--|:--|
| `'_` | "Infer this lifetime": `impl Parser<'_>`, `-> Iter<'_, T>` |
| `'a: 'b` | `'a` outlives `'b` |
| `T: 'a` | `T` contains no references shorter than `'a` |

### 12.6 Misconceptions

| Myth | Reality |
|:--|:--|
| Annotations make values live longer | They only describe. Code that does not fit is rejected |
| `T: 'static` means "lives for the whole program" | It means "contains no short-lived borrows" |
| Lifetimes exist at runtime | They are erased after checking. Zero cost |
| Every reference needs an annotation | Elision handles the vast majority |
| Heavy lifetime annotations are a sign of skill | Usually a sign that owned data would be simpler |

> 🎯 **Interview**

<details>
<summary><b>What are lifetimes and why does Rust need them?</b></summary>

A lifetime is the region of code in which a reference is valid. The borrow checker uses lifetimes to prove no reference outlives its referent. Annotations are needed when a function or struct signature is ambiguous about which input a returned or stored reference borrows from, because the compiler checks each function against its signature alone.

</details>

<details>
<summary><b>State the lifetime elision rules.</b></summary>

(1) Each elided input lifetime becomes a distinct parameter. (2) If there is exactly one input lifetime, it is assigned to all elided outputs. (3) If there is a `&self` or `&mut self` parameter, its lifetime is assigned to all elided outputs. If the output is still undetermined, it is an error.

</details>

<details>
<summary><b>Does <code>T: 'static</code> mean the value lives forever?</b></summary>

No. It means the type contains no non-`'static` references, so it is *allowed* to live arbitrarily long. A `String` satisfies `T: 'static` and can be dropped a millisecond later. `&'static T` is the form that means "a reference valid for the whole program".

</details>

---

# Part IV: Modeling Data and Behavior

## 13. Structs

> **In one sentence:** a struct groups related data, and an `impl` block gives it behavior.

### 13.1 Three kinds of struct

```rust
struct User {                   // named fields: the common case
    name: String,
    age: u32,
    active: bool,
}

struct Rgb(u8, u8, u8);         // tuple struct: fields accessed as .0, .1, .2
struct Marker;                  // unit struct: no data, zero bytes

fn main() {
    let name = String::from("Ada");
    let mut user = User { name, age: 36, active: true };    // `name` is shorthand for `name: name`
    user.age += 1;

    let older = User { age: 50, ..user };       // struct update: take the remaining fields from `user`
    assert_eq!(older.name, "Ada");

    let red = Rgb(255, 0, 0);
    assert_eq!(red.0, 255);
}
```

> ⚠️ **Pitfall:** `..user` **moves** every non-`Copy` field it takes. After the line above, `user.name` is gone, although `user.age` (a `Copy` field) is still readable.

### 13.2 Methods and associated functions

```rust
#[derive(Debug, Clone, PartialEq)]
struct Rect {
    width: f64,
    height: f64,
}

impl Rect {
    // Associated function: no `self`. Called as `Rect::new(..)`. This is the conventional constructor.
    fn new(width: f64, height: f64) -> Self {
        Self { width, height }
    }

    fn area(&self) -> f64 {                     // borrows: read-only
        self.width * self.height
    }

    fn scale(&mut self, factor: f64) {          // borrows exclusively: modifies in place
        self.width *= factor;
        self.height *= factor;
    }

    fn into_square(self) -> Rect {              // takes ownership: consumes the original
        let side = self.width.max(self.height);
        Rect::new(side, side)
    }
}

fn main() {
    let mut r = Rect::new(2.0, 3.0);
    r.scale(2.0);
    assert_eq!(r.area(), 24.0);

    let sq = r.into_square();                   // `r` is moved and cannot be used again
    assert_eq!(sq, Rect::new(6.0, 6.0));
    println!("{sq:?}");                         // Rect { width: 6.0, height: 6.0 }
}
```

| Receiver | Meaning | Use for |
|:--|:--|:--|
| `&self` | Borrow read-only | Getters and computations. **The default** |
| `&mut self` | Borrow exclusively | Mutating in place |
| `self` | Take ownership | Conversions (`into_*`), builders, "finish" or "close" operations |
| *(none)* | Associated function | Constructors: `new`, `from_*`, `with_*` |

Rust has no built-in constructors. `new` is only a naming convention. `Self` (capital S) is an alias for the type being implemented; `self` is the instance.

### 13.3 Derives: behavior for free

| Derive | Gives you | Derive it when |
|:--|:--|:--|
| `Debug` | `{:?}` printing | **Always** |
| `Clone` | `.clone()` | Almost always |
| `Copy` | Implicit copies | Small plain data only |
| `PartialEq`, `Eq` | `==` and `!=` | The type is comparable (`Eq` only if it contains no floats) |
| `Hash` | Use as a `HashMap` key | Together with `Eq` |
| `PartialOrd`, `Ord` | `<`, `>`, sorting (fields compared top to bottom) | A natural ordering exists |
| `Default` | `T::default()` | A sensible "empty" value exists |

```rust
#[derive(Debug, Clone, Default, PartialEq)]
struct Config {
    host: String,
    port: u16,
    verbose: bool,
}

let cfg = Config { port: 8080, ..Default::default() };      // set a few fields, default the rest
assert_eq!(cfg.host, "");
assert!(!cfg.verbose);
```

### 13.4 The newtype pattern

Wrap a primitive in a one-field tuple struct to give it a distinct type. The wrapper has the same memory layout as the inner value, so it is free at runtime.

```rust
struct UserId(u64);
struct OrderId(u64);

fn cancel(order: OrderId) { /* ... */ }

fn main() {
    let user = UserId(7);
    cancel(user);       // ❌ E0308: mismatched types: expected `OrderId`, found `UserId`
}
```

Newtypes turn "passed the wrong ID" from a production incident into a compile error. They are also how you attach invariants (`struct Email(String)` that can only be built by a validating constructor) and how you implement foreign traits on foreign types ([Chapter 17](#17-generics-and-traits)).

> ✅ **Best practice:** Rust has no inheritance. Share behavior with **traits** and share data with **composition** (a struct holding another struct). Keep fields private and construct through functions so invalid values cannot be built.

---

## 14. Enums and Pattern Matching

> **In one sentence:** an enum says "this value is exactly one of these shapes", and `match` makes you handle every shape.

### 14.1 Enums carry data

```rust
enum Shape {
    Circle { radius: f64 },
    Rect { width: f64, height: f64 },
    Triangle(f64, f64, f64),
    Point,
}

fn area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rect { width, height } => width * height,
        Shape::Triangle(a, b, c) => {
            let s = (a + b + c) / 2.0;                      // Heron's formula
            (s * (s - a) * (s - b) * (s - c)).sqrt()
        }
        Shape::Point => 0.0,
    }
}

fn main() {
    assert_eq!(area(&Shape::Rect { width: 2.0, height: 3.0 }), 6.0);
    assert_eq!(area(&Shape::Triangle(3.0, 4.0, 5.0)), 6.0);
}
```

A struct is an **and** type (a name *and* an age). An enum is an **or** type (a circle *or* a rectangle). Other languages call this a *sum type* or *tagged union*.

`match` is **exhaustive**. Leave out a variant and you get error E0004. This is a refactoring superpower: add a variant, and the compiler lists every place in the codebase that must now handle it.

### 14.2 `Option<T>`: there is no null

The standard library defines `enum Option<T> { None, Some(T) }`. A value that might be absent has a *different type* from one that is always present, so you cannot forget to check.

```rust
fn find_user(id: u32) -> Option<&'static str> {
    if id == 1 { Some("Ada") } else { None }
}

fn main() {
    match find_user(1) {
        Some(name) => println!("found {name}"),
        None => println!("no such user"),
    }

    let name = find_user(2).unwrap_or("guest");
    assert_eq!(name, "guest");
}
```

The `Option` toolbox replaces most hand-written `match`es:

```rust
let maybe: Option<i32> = Some(4);

assert_eq!(maybe.map(|x| x * 2), Some(8));                      // transform the value inside
assert_eq!(maybe.filter(|x| *x > 10), None);                    // keep it only if a test passes
assert_eq!(maybe.and_then(|x| x.checked_sub(5)), Some(-1));     // chain another Option-returning step
assert_eq!(maybe.ok_or("missing"), Ok(4));                      // Option → Result
assert!(maybe.is_some_and(|x| x % 2 == 0));
assert_eq!(None::<i32>.unwrap_or(0), 0);                        // fall back to a default
assert_eq!(None::<String>.unwrap_or_default(), "");
```

### 14.3 Pattern matching beyond `match`

```rust
let config: Option<u16> = Some(8080);

// if let: handle one pattern and ignore the rest
if let Some(port) = config {
    println!("port {port}");
}

// let-else: bind or bail out. Keeps the happy path unindented
let Some(port) = config else {
    panic!("no port configured");
};
assert_eq!(port, 8080);

// while let: loop for as long as the pattern matches
let mut stack = vec![1, 2, 3];
while let Some(top) = stack.pop() {
    print!("{top} ");                           // 3 2 1
}

// matches!: a pattern test that evaluates to a bool
assert!(matches!(config, Some(p) if p > 1024));

// let chains (edition 2024): combine patterns and conditions with &&
if let Some(p) = config && p > 1024 {
    println!("unprivileged port {p}");
}
```

### 14.4 Pattern syntax in one example

```rust
#[derive(Debug)]
enum Event {
    Key { code: u32, shift: bool },
    Click(i32, i32),
    Resize(u32, u32),
    Quit,
}

fn describe(e: &Event) -> String {
    match e {
        Event::Quit => "quit".to_string(),                                  // unit variant
        Event::Click(0, 0) => "click at origin".to_string(),                // literal values
        Event::Click(x, _) if *x < 0 => "click off-screen".to_string(),     // `_` ignores; `if` is a guard
        Event::Click(x, y) => format!("click at {x},{y}"),                  // bind fields to names
        Event::Key { code: 48..=57, .. } => "digit key".to_string(),        // range; `..` skips other fields
        Event::Key { code, shift: true } => format!("shift+{code}"),
        Event::Key { code, .. } => format!("key {code}"),
        Event::Resize(w @ 0..=320, _) => format!("tiny width {w}"),         // `@` binds AND tests
        other => format!("{other:?}"),                                      // catch-all that binds
    }
}

fn main() {
    assert_eq!(describe(&Event::Click(0, 0)), "click at origin");
    assert_eq!(describe(&Event::Key { code: 50, shift: false }), "digit key");
    assert_eq!(describe(&Event::Resize(200, 100)), "tiny width 200");
}
```

Arms are tried **top to bottom** and the first match wins, so put specific patterns before general ones. Patterns also work in `let`, function parameters, `for` loops, and closures: `for (i, item) in list.iter().enumerate()`.

> ⚠️ **Pitfall:** a `_ =>` catch-all on **your own** enum switches off the exhaustiveness check. When someone adds a variant, the compiler stays silent and the new case falls into the catch-all. List the variants when you can.

### 14.5 How enums are stored

> 🧠 **Under the hood:** an enum is as large as its **largest variant** plus a small **tag** that records which variant is active, rounded up for alignment.
>
> **Niche optimization:** if a type has bit patterns that can never occur, the compiler reuses one as the tag. A reference is never null, so `Option<&T>` uses null for `None` and costs nothing extra.

```rust
use std::mem::size_of;

assert_eq!(size_of::<Option<&u8>>(), size_of::<&u8>());         // 8 bytes: None is the null pointer
assert_eq!(size_of::<Option<Box<i32>>>(), 8);
assert_eq!(size_of::<Option<u32>>(), 8);                        // 4 for the value, 4 for tag + padding
assert_eq!(size_of::<Option<std::num::NonZeroU32>>(), 4);       // zero is free to mean None
```

Simple enums can be given integer values and cast with `as`:

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
#[repr(u8)]
enum Level { Low = 1, Mid = 5, High = 10 }

assert_eq!(Level::Mid as u8, 5);
```

### 14.6 Make illegal states unrepresentable

The most valuable design habit in Rust: shape your types so that wrong data **cannot be constructed**.

```rust
// Before: four combinations are possible and some are nonsense.
struct ConnectionBad {
    connected: bool,
    session_id: Option<u64>,        // connected == false with a session id?
}

// After: each state carries exactly the data that makes sense for it.
enum Connection {
    Disconnected,
    Connecting { attempt: u32 },
    Connected { session_id: u64 },
}
```

> 🎯 **Interview**

<details>
<summary><b>How does Rust avoid null pointer errors?</b></summary>

There is no null. Optional values are `Option<T>`, a separate type from `T`, so the compiler forces you to handle `None` before you can reach the value. Thanks to niche optimization, `Option<&T>` and `Option<Box<T>>` are still just one pointer wide.

</details>

<details>
<summary><b>When would you use <code>if let</code> or <code>let else</code> instead of <code>match</code>?</b></summary>

`match` when you handle several variants. `if let` when only one pattern matters and the rest need nothing. `let … else` when you want to bind on success and exit early (`return`, `continue`, `break`, panic) on failure, keeping the main path unindented.

</details>

<details>
<summary><b>What does "make illegal states unrepresentable" mean?</b></summary>

Design types so invalid combinations cannot be built: replace boolean flags and loosely related `Option` fields with an enum whose variants each hold exactly the data valid for that state. Validation moves from runtime checks scattered across the code into the type system.

</details>

---

## 15. Error Handling

> **In one sentence:** bugs panic; everything else is a `Result` that the type system forces the caller to look at.

### 15.1 Two kinds of failure

| | Recoverable | Unrecoverable |
|:--|:--|:--|
| Mechanism | `Result<T, E>` | `panic!` |
| Means | An expected failure: missing file, bad input, timeout | A bug: a broken invariant, an impossible state |
| The caller | Must handle it or pass it on | Cannot sensibly handle it |
| Shows in the signature | Yes | No |

Rust has no exceptions. A function that can fail says so in its return type.

### 15.2 `Result` and the `?` operator

```rust
use std::num::ParseIntError;

fn parse_port(text: &str) -> Result<u16, ParseIntError> {
    let port = text.trim().parse::<u16>()?;     // Err: return it now.  Ok: unwrap the value
    Ok(port)
}

fn main() {
    assert_eq!(parse_port(" 8080 "), Ok(8080));
    assert!(parse_port("eighty").is_err());

    match parse_port("70000") {
        Ok(p) => println!("port {p}"),
        Err(e) => println!("bad port: {e}"),    // bad port: number too large to fit in target type
    }
}
```

`?` is shorthand for this:

```rust
fn parse_port(text: &str) -> Result<u16, std::num::ParseIntError> {
    let port = match text.trim().parse::<u16>() {
        Ok(value) => value,
        Err(e) => return Err(From::from(e)),    // note: `?` also converts the error with `From`
    };
    Ok(port)
}
```

That `From::from` matters. It is how one function can use `?` on several different error types, as long as each converts into the function's own error type. `?` also works on `Option`, returning `None` early.

### 15.3 Choosing how to handle an error

| Tool | On failure | Use when |
|:--|:--|:--|
| `?` | Returns the error to the caller | **The default** inside any function that returns `Result` |
| `match` / `if let Err(e)` | You decide | You can actually recover: retry, fall back, report |
| `unwrap_or`, `unwrap_or_default`, `unwrap_or_else` | Substitutes a value | A sensible default exists |
| `expect("reason")` | Panics with your message | Failure would be a bug; the message documents why it cannot happen |
| `unwrap()` | Panics | Tests, examples, throwaway prototypes |

> ✅ **Best practice:** in production code every `unwrap()` should be rare and defensible. Reviewers and interviewers both look for this.

### 15.4 Defining your own error type

With only the standard library, an error type is an enum that implements `Display` and `Error`, plus `From` impls so `?` can convert:

```rust
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug)]
enum ParseError {
    Empty,
    BadNumber(ParseIntError),
}

impl fmt::Display for ParseError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ParseError::Empty => write!(f, "input was empty"),
            ParseError::BadNumber(e) => write!(f, "not a number: {e}"),
        }
    }
}

impl std::error::Error for ParseError {}

impl From<ParseIntError> for ParseError {
    fn from(e: ParseIntError) -> Self {
        ParseError::BadNumber(e)
    }
}

fn parse(text: &str) -> Result<i32, ParseError> {
    if text.is_empty() {
        return Err(ParseError::Empty);
    }
    Ok(text.parse::<i32>()?)        // ParseIntError → ParseError through `From`
}

fn main() {
    assert!(matches!(parse(""), Err(ParseError::Empty)));
    assert!(matches!(parse("x"), Err(ParseError::BadNumber(_))));
    assert_eq!(parse("12").unwrap(), 12);
}
```

That is a lot of boilerplate, so real projects use two crates.

**`thiserror`** generates exactly that code. Use it for **libraries**, where callers need to match on what went wrong:

```rust
use thiserror::Error;

#[derive(Debug, Error)]
enum ConfigError {
    #[error("could not read config file")]
    Io(#[from] std::io::Error),                     // #[from] writes the From impl for you

    #[error("invalid port: {0}")]
    InvalidPort(#[from] std::num::ParseIntError),

    #[error("missing required key `{0}`")]
    MissingKey(String),
}

fn load_port(path: &str) -> Result<u16, ConfigError> {
    let text = std::fs::read_to_string(path)?;                      // io::Error → ConfigError::Io
    let value = text
        .lines()
        .find_map(|line| line.strip_prefix("port="))
        .ok_or_else(|| ConfigError::MissingKey("port".into()))?;
    Ok(value.trim().parse()?)                                       // ParseIntError → InvalidPort
}

fn main() {
    match load_port("/no/such/file") {
        Err(ConfigError::Io(e)) => println!("io problem: {e}"),     // the caller can branch on the cause
        other => println!("{other:?}"),
    }
}
```

**`anyhow`** provides one catch-all error type with attached context. Use it for **applications**, where errors are mostly logged or shown to a user:

```rust
use anyhow::{bail, Context, Result};

fn load_port(path: &str) -> Result<u16> {                           // anyhow::Result<T>
    let text = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read {path}"))?;        // add context as the error travels up
    let port: u16 = text.trim().parse().context("port is not a number")?;
    if port < 1024 {
        bail!("port {port} is privileged");                         // return an ad-hoc error
    }
    Ok(port)
}

fn main() {
    if let Err(e) = load_port("/no/such/file") {
        println!("{e:#}");      // failed to read /no/such/file: No such file or directory (os error 2)
    }
}
```

| | `thiserror` | `anyhow` | `Box<dyn Error>` |
|:--|:--|:--|:--|
| Error type | Your own enum | One opaque `anyhow::Error` | An opaque trait object |
| Caller can match on the cause | Yes | Only by downcasting | Only by downcasting |
| Context messages, backtraces | Manual | Built in | No |
| Best for | Libraries, and module boundaries callers branch on | Applications and CLIs | Small scripts and examples with no dependencies |

### 15.5 Panics

When code panics, Rust **unwinds** the stack by default: it walks back up through each function, running destructors so files close and locks release, and then ends the thread.

- A panic on the main thread ends the process with exit code 101.
- A panic on another thread ends only that thread. Its `join()` returns `Err`.
- Setting `panic = "abort"` in the release profile skips unwinding and aborts immediately, giving smaller binaries.
- `RUST_BACKTRACE=1` prints the call stack.

| Panic when | Return `Result` when |
|:--|:--|
| An invariant is broken and continuing would corrupt data | Failure is a normal possibility for correct programs |
| The caller violated a documented contract | The input comes from outside: users, files, the network |
| In tests, examples, and prototypes | In library code, almost always |

Related macros: `unreachable!()` for branches that cannot happen, `todo!()` for unwritten code, `assert!` / `assert_eq!` for invariants, and `debug_assert!` for checks you only want in debug builds.

### 15.6 Two patterns worth memorizing

```rust
// 1. Collect an iterator of Results into a Result of a collection. Stops at the first error.
let good: Result<Vec<i32>, _> = ["1", "2", "3"].iter().map(|s| s.parse::<i32>()).collect();
assert_eq!(good, Ok(vec![1, 2, 3]));

let bad: Result<Vec<i32>, _> = ["1", "x", "3"].iter().map(|s| s.parse::<i32>()).collect();
assert!(bad.is_err());
```

```rust
// 2. `main` may return a Result, so `?` works at the top level.
//    On Err, the error is printed and the process exits with code 1.
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let n: i32 = "42".parse()?;
    println!("{n}");
    Ok(())
}
```

> 🎯 **Interview**

<details>
<summary><b>What exactly does the <code>?</code> operator do?</b></summary>

Applied to a `Result`, it evaluates to the `Ok` value, or returns early from the enclosing function with the `Err`, first converting the error with `From::from` into the function's error type. On `Option` it returns `None` early. It can only be used in functions whose return type supports it.

</details>

<details>
<summary><b>When should code panic rather than return an error?</b></summary>

Panic for bugs: broken invariants, impossible states, contract violations. Return `Result` for anything that can legitimately happen in a correct program, such as I/O failure or invalid input. Libraries should almost never panic on behalf of their callers.

</details>

<details>
<summary><b><code>thiserror</code> or <code>anyhow</code>?</b></summary>

`thiserror` derives a concrete, matchable error enum: use it in libraries so callers can react to specific failures. `anyhow` gives a single dynamic error type with easy context chaining: use it in application code where errors are reported rather than inspected. Many projects use both.

</details>

---

## 16. Collections

> **In one sentence:** use `Vec` for sequences and `HashMap` for lookups until you have a measured reason not to.

### 16.1 `Vec<T>`

```rust
let mut v: Vec<i32> = Vec::new();
v.push(10);
v.push(20);
v.extend([30, 40]);
assert_eq!(v, vec![10, 20, 30, 40]);    // vec![...] is the literal form

assert_eq!(v[0], 10);                   // panics if out of bounds
assert_eq!(v.get(99), None);            // returns an Option instead
assert_eq!(v.pop(), Some(40));          // remove from the end
assert_eq!(v.first(), Some(&10));
assert_eq!(v.len(), 3);

v.retain(|x| *x != 20);                 // keep only the elements that pass the test
assert_eq!(v, [10, 30]);

for x in &mut v { *x *= 2; }            // mutate in place
assert_eq!(v, [20, 60]);
```

> 🧠 **Under the hood:** a `Vec` is a pointer, a length, and a capacity.
>
> ```text
>  v    ┌─────┬───────┬───────┐
>       │ ptr │ len 3 │ cap 4 │
>       └──┬──┴───────┴───────┘
>          ▼
>        ┌────┬────┬────┬────┐
>        │ 10 │ 20 │ 30 │    │     one spare slot: the next push is free
>        └────┴────┴────┴────┘
> ```
>
> When `len == cap`, `push` allocates a buffer about **twice** as large, moves the elements across, and frees the old buffer. Because the size doubles, reallocation gets rarer as the vector grows, and `push` is **amortized O(1)**.

```rust
let mut v = Vec::with_capacity(100);            // one allocation up front
let capacity_before = v.capacity();
for i in 0..100 { v.push(i); }
assert_eq!(v.capacity(), capacity_before);      // never had to reallocate
```

| Operation | Cost |
|:--|:--|
| `push`, `pop` | O(1) amortized |
| `v[i]`, `get(i)` | O(1) |
| `insert(i, x)`, `remove(i)` | O(n): everything after `i` shifts |
| `swap_remove(i)` | O(1): the last element fills the hole, so order changes |
| `contains(&x)` | O(n) |
| `sort()` | O(n log n), stable |
| `sort_unstable()` | O(n log n), faster and allocation-free, equal elements may reorder |
| `binary_search(&x)` on sorted data | O(log n) |

```rust
let mut people = vec![("Bob", 25), ("Ada", 36), ("Cy", 25)];

people.sort_by_key(|&(_, age)| age);                            // stable: Bob stays ahead of Cy
assert_eq!(people[0].0, "Bob");

people.sort_by(|a, b| b.1.cmp(&a.1).then(a.0.cmp(b.0)));        // age descending, then name
assert_eq!(people[0].0, "Ada");
```

### 16.2 `HashMap<K, V>`

```rust
use std::collections::HashMap;

let mut stock: HashMap<String, u32> = HashMap::new();
stock.insert("apple".to_string(), 3);
stock.insert("pear".to_string(), 0);

assert_eq!(stock.get("apple"), Some(&3));       // get returns Option<&V>
assert_eq!(stock.get("kiwi"), None);
assert!(stock.contains_key("pear"));

if let Some(count) = stock.get_mut("apple") {   // modify a value in place
    *count += 10;
}
stock.remove("pear");

for (name, count) in &stock {                   // iteration order is arbitrary
    println!("{name}: {count}");
}
```

**The entry API** handles "insert if missing, otherwise update" in a single lookup. Counting and grouping with it are classic interview warm-ups:

```rust
use std::collections::HashMap;

let text = "the quick brown fox jumps over the lazy dog the end";

let mut counts: HashMap<&str, u32> = HashMap::new();
for word in text.split_whitespace() {
    *counts.entry(word).or_insert(0) += 1;                  // insert 0 if absent, then increment
}
assert_eq!(counts["the"], 3);

let mut by_length: HashMap<usize, Vec<&str>> = HashMap::new();
for word in text.split_whitespace() {
    by_length.entry(word.len()).or_default().push(word);    // group words by length
}
assert_eq!(by_length[&5], ["quick", "brown", "jumps"]);
```

> 🧠 **Under the hood:** the key is hashed to pick a bucket. Rust's default hasher (SipHash) is seeded randomly per map, which protects servers from attackers who craft colliding keys (*HashDoS*), at some cost in speed. That random seed is why **iteration order changes from run to run**.
>
> Keys must implement `Eq + Hash`, and equal keys must hash equally. Derive both together and that holds automatically.

> ⚠️ **Pitfall:** `map[&key]` panics when the key is missing. Use `map.get(&key)`.

### 16.3 The rest of the family

| Collection | What it is | Use when |
|:--|:--|:--|
| `Vec<T>` | Growable contiguous array | The default for any sequence |
| `VecDeque<T>` | Ring buffer, O(1) push/pop at both ends | Queues, sliding windows |
| `HashMap<K, V>` | Hash table, O(1) average lookup | The default for key → value |
| `HashSet<T>` | Unique values | Membership tests, deduplication |
| `BTreeMap<K, V>` / `BTreeSet<T>` | Sorted tree, O(log n), range queries | You need keys in order, or deterministic iteration |
| `BinaryHeap<T>` | Max-heap priority queue | "Give me the largest next": schedulers, top-k, Dijkstra |
| `LinkedList<T>` | Doubly linked list | Almost never. It is cache-hostile |

```rust
use std::cmp::Reverse;
use std::collections::{BTreeMap, BinaryHeap, HashSet, VecDeque};

let mut queue = VecDeque::from([1, 2]);
queue.push_back(3);
assert_eq!(queue.pop_front(), Some(1));                         // first in, first out

let seen: HashSet<i32> = [1, 2, 2, 3, 3, 3].into_iter().collect();
assert_eq!(seen.len(), 3);                                      // duplicates collapse

let mut by_age = BTreeMap::new();
by_age.insert(36, "Ada");
by_age.insert(25, "Bob");
assert_eq!(by_age.first_key_value(), Some((&25, &"Bob")));      // always sorted by key

let mut heap = BinaryHeap::from([5, 1, 8]);
assert_eq!(heap.pop(), Some(8));                                // largest first
let mut min_heap = BinaryHeap::from([Reverse(5), Reverse(1)]);
assert_eq!(min_heap.pop(), Some(Reverse(1)));                   // wrap in Reverse for smallest first
```

| | Lookup | Insert | Remove | Order |
|:--|:--|:--|:--|:--|
| `Vec` | O(1) by index | O(1)\* at end, O(n) elsewhere | O(1) at end, O(n) elsewhere | Insertion |
| `VecDeque` | O(1) by index | O(1)\* at either end | O(1) at either end | Insertion |
| `HashMap` | O(1) average | O(1)\* average | O(1) average | None |
| `BTreeMap` | O(log n) | O(log n) | O(log n) | Sorted by key |
| `BinaryHeap` | O(1) peek at max | O(log n) | O(log n) pop max | None |

\* amortized

> 🎯 **Interview**

<details>
<summary><b>How does a <code>Vec</code> grow, and why is <code>push</code> O(1)?</b></summary>

When full, it allocates a larger buffer (roughly double), moves the elements, and frees the old one. A single push can cost O(n), but because capacity grows geometrically the total cost of n pushes is O(n), so each push is O(1) amortized. `Vec::with_capacity` avoids the reallocations when the size is known.

</details>

<details>
<summary><b><code>HashMap</code> or <code>BTreeMap</code>?</b></summary>

`HashMap` gives O(1) average operations but no ordering, and needs `Hash + Eq` keys. `BTreeMap` gives O(log n) operations, keeps keys sorted, supports range queries and deterministic iteration, and needs `Ord` keys. Default to `HashMap`; choose `BTreeMap` when order matters.

</details>

<details>
<summary><b>What is the difference between <code>remove</code> and <code>swap_remove</code> on a <code>Vec</code>?</b></summary>

`remove(i)` preserves order by shifting every later element left: O(n). `swap_remove(i)` moves the last element into position `i`: O(1), but the order changes.

</details>

---

## 17. Generics and Traits

> **In one sentence:** generics let one piece of code work for many types, and traits say what those types must be able to do.

### 17.1 Generics

```rust
fn largest<T: PartialOrd>(items: &[T]) -> &T {
    let mut max = &items[0];
    for item in items {
        if item > max { max = item; }
    }
    max
}

struct Pair<T> {
    left: T,
    right: T,
}

impl<T> Pair<T> {
    fn swap(self) -> Pair<T> {
        Pair { left: self.right, right: self.left }
    }
}

fn main() {
    assert_eq!(*largest(&[3, 7, 2]), 7);
    assert_eq!(*largest(&["pear", "apple"]), "pear");

    let p = Pair { left: 1, right: 2 }.swap();
    assert_eq!((p.left, p.right), (2, 1));
}
```

> 🧠 **Under the hood: monomorphization.** The compiler generates a separate, fully specialized copy of a generic function for each concrete type it is used with (`largest::<i32>`, `largest::<&str>`). Calls are direct and can be inlined, so generics have **zero runtime cost**. You pay in compile time and binary size.

### 17.2 Traits

A trait is a set of methods a type promises to provide.

```rust
trait Describe {
    fn name(&self) -> String;                   // required: every implementor writes this

    fn describe(&self) -> String {              // provided: a default that may be overridden
        format!("<{}>", self.name())
    }
}

struct Dog;
struct Robot { id: u32 }

impl Describe for Dog {
    fn name(&self) -> String { "dog".to_string() }
}

impl Describe for Robot {
    fn name(&self) -> String { format!("robot-{}", self.id) }
    fn describe(&self) -> String { "BEEP".to_string() }
}

fn main() {
    assert_eq!(Dog.describe(), "<dog>");
    assert_eq!(Robot { id: 7 }.describe(), "BEEP");
}
```

Traits resemble interfaces, with two important differences: you can implement **your** trait for types you did not write (even `i32`), and calls are resolved at compile time unless you ask otherwise.

### 17.3 Trait bounds

Three spellings of "any type that implements this":

```rust
use std::fmt::{Debug, Display};

fn show_a(item: &impl Display) -> String { item.to_string() }       // 1. impl Trait: short

fn show_b<T: Display>(item: &T) -> String { item.to_string() }      // 2. named generic: same thing

fn show_c<T, U>(a: &T, b: &U) -> String                             // 3. where clause: for many bounds
where
    T: Display + Clone,
    U: Debug,
{
    format!("{a} {b:?}")
}
```

`impl Trait` can also be a **return type**, meaning "some single concrete type that implements this, which I am not naming". It is essential for closures and iterator chains, whose types cannot be written out:

```rust
fn evens(limit: u32) -> impl Iterator<Item = u32> {
    (0..limit).filter(|n| n % 2 == 0)
}
```

### 17.4 Static vs dynamic dispatch

One of the most-asked Rust interview topics.

```rust
trait Shape {
    fn area(&self) -> f64;
}

struct Circle(f64);
struct Square(f64);

impl Shape for Circle { fn area(&self) -> f64 { 3.14159 * self.0 * self.0 } }
impl Shape for Square { fn area(&self) -> f64 { self.0 * self.0 } }

// Static dispatch: the compiler emits one copy of this function per concrete type.
fn print_static(shape: &impl Shape) {
    println!("{}", shape.area());
}

// Dynamic dispatch: one copy. The right `area` is looked up at runtime.
fn print_dynamic(shape: &dyn Shape) {
    println!("{}", shape.area());
}

fn main() {
    print_static(&Circle(1.0));
    print_dynamic(&Square(2.0));

    // Only `dyn` lets values of different types share one collection.
    let shapes: Vec<Box<dyn Shape>> = vec![Box::new(Circle(1.0)), Box::new(Square(2.0))];
    let total: f64 = shapes.iter().map(|s| s.area()).sum();
    assert!(total > 7.0);
}
```

> 🧠 **Under the hood:** `&dyn Shape` and `Box<dyn Shape>` are **fat pointers**: one pointer to the data and one to a **vtable**, a compiler-generated table of function pointers for that concrete type's implementation of the trait.
>
> ```text
>   &dyn Shape                              vtable for <Square as Shape>
>  ┌──────────────┐                        ┌───────────────────────────┐
>  │ data ptr ────┼──▶ Square(2.0)         │ drop, size, align         │
>  │ vtable ptr ──┼──────────────────────▶ │ area ──▶ Square::area     │
>  └──────────────┘                        └───────────────────────────┘
> ```

| | Static: `impl Trait`, `T: Trait` | Dynamic: `dyn Trait` |
|:--|:--|:--|
| Method resolved | At compile time | At runtime, through the vtable |
| Call cost | Direct; can be inlined | One indirect call; cannot be inlined |
| Binary size | One copy per type used | One copy total |
| Different types in one collection | No | **Yes** |
| Pointer size | 8 bytes | 16 bytes |
| Choose it | By default | For heterogeneous collections, plugins, or to cut compile time and code size |

**Dyn compatibility** (older name: *object safety*). A trait can only be used as `dyn Trait` if its methods can be called through a vtable. In practice: no generic methods and no methods returning `Self`. `Clone` is the famous example that is *not* dyn compatible, because `clone` returns `Self`.

### 17.5 Associated types vs generic parameters

```rust
trait Container {
    type Item;                                      // associated type: fixed once per implementor
    fn first_item(&self) -> Option<&Self::Item>;
}

impl Container for Vec<String> {
    type Item = String;
    fn first_item(&self) -> Option<&String> { self.first() }
}
```

| | Associated type | Generic parameter |
|:--|:--|:--|
| Syntax | `trait Iterator { type Item; }` | `trait From<T>` |
| Implementations per type | **One** | **Many** |
| Use when | There is one natural answer: an iterator yields one item type | A type can relate to many others: `String: From<&str>` and `From<char>` |

### 17.6 The orphan rule

You may write `impl Trait for Type` only if **the trait or the type is defined in your crate**. Otherwise two unrelated crates could implement the same trait for the same type and conflict. The workaround is a newtype:

```rust
use std::fmt;

struct Csv(Vec<String>);                    // a local wrapper around a foreign type

impl fmt::Display for Csv {                 // so implementing a foreign trait is now allowed
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.0.join(","))
    }
}

fn main() {
    let row = Csv(vec!["a".into(), "b".into()]);
    assert_eq!(row.to_string(), "a,b");     // to_string() comes free with Display
}
```

### 17.7 The standard traits you must know

| Trait | What it enables | Notes |
|:--|:--|:--|
| `Debug` | `{:?}` | Derive on everything |
| `Display` | `{}` and `.to_string()` | Written by hand; for user-facing text |
| `Clone`, `Copy` | Explicit and implicit duplication | [Chapter 9](#9-ownership) |
| `PartialEq`, `Eq` | `==` | `Eq` adds the promise that `a == a` always holds. Floats are only `PartialEq` |
| `PartialOrd`, `Ord` | `<`, `>`, sorting | `Ord` is a total order: needed by `sort()` and `BTreeMap` keys |
| `Hash` | Hashing | `HashMap` keys need `Eq + Hash` |
| `Default` | `T::default()` | |
| `From<T>`, `Into<T>` | Infallible conversion | Implement `From`; `Into` comes free. Powers `?` |
| `TryFrom<T>`, `TryInto<T>` | Fallible conversion | Returns `Result` |
| `AsRef<T>` | Cheap borrow as another type | `fn open(p: impl AsRef<Path>)` accepts `&str`, `String`, `PathBuf` |
| `Deref` | `*x` and automatic dereferencing | For smart pointers only |
| `Drop` | Cleanup code | [Chapter 9](#9-ownership) |
| `Iterator`, `IntoIterator` | `for` loops and adapter chains | [Chapter 18](#18-closures-and-iterators) |
| `FromStr` | `"text".parse::<T>()` | |
| `Send`, `Sync` | Thread-safety markers | [Chapter 21](#21-threads-and-shared-state) |
| `Sized` | Size known at compile time | Implicit on every generic; `?Sized` opts out |

Conversions and operators are ordinary trait implementations:

```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy, PartialEq)]
struct Meters(f64);

impl From<f64> for Meters {
    fn from(value: f64) -> Self { Meters(value) }
}

impl Add for Meters {                           // `+` calls Add::add
    type Output = Meters;
    fn add(self, other: Meters) -> Meters { Meters(self.0 + other.0) }
}

fn main() {
    let a: Meters = 1.5.into();                 // Into is provided automatically by the From impl
    let b = Meters::from(2.0);
    assert_eq!(a + b, Meters(3.5));
}
```

### 17.8 Also worth recognizing

| Feature | Looks like | Meaning |
|:--|:--|:--|
| Supertrait | `trait Loud: Describe` | Implementing `Loud` requires implementing `Describe` |
| Blanket impl | `impl<T: Display> ToString for T` | Implement a trait for *every* type meeting a bound |
| Const generics | `fn sum<const N: usize>(a: [i32; N])` | Generic over a value, typically an array length |
| Unsized types | `str`, `[T]`, `dyn Trait` | No compile-time size, so they only exist behind a pointer: `&str`, `Box<[T]>`, `&dyn Trait` |
| Combined bounds | `Box<dyn Error + Send + Sync>` | A trait object that is also thread-safe |

> 🎯 **Interview**

<details>
<summary><b>Compare static and dynamic dispatch.</b></summary>

Static dispatch (generics, `impl Trait`) is resolved at compile time through monomorphization: the fastest calls, inlinable, but one copy of the code per type. Dynamic dispatch (`dyn Trait`) uses a fat pointer with a vtable: a small runtime cost and no inlining, but one copy of the code and the ability to mix different concrete types behind one interface.

</details>

<details>
<summary><b>What is a trait object and how is it represented?</b></summary>

A value of type `dyn Trait` behind a pointer such as `&dyn Trait` or `Box<dyn Trait>`. The pointer is two words: the address of the data and the address of a vtable containing the type's size, alignment, destructor, and trait method pointers.

</details>

<details>
<summary><b>What is the orphan rule?</b></summary>

A trait can be implemented for a type only if the trait or the type is local to the current crate. It guarantees coherence: there is never more than one implementation of a trait for a type. The standard workaround is the newtype pattern.

</details>

<details>
<summary><b>When do you choose an associated type over a generic parameter on a trait?</b></summary>

Associated type when each implementing type has exactly one sensible choice (`Iterator::Item`). Generic parameter when the same type should implement the trait several times with different types (`From<T>`, `Add<Rhs>`).

</details>

---

## 18. Closures and Iterators

> **In one sentence:** closures are functions that capture their surroundings, and iterators are lazy pipelines that compile down to plain loops.

### 18.1 Closures

```rust
let add_one = |x: i32| x + 1;       // parameter and return types are usually inferred
assert_eq!(add_one(2), 3);

let factor = 10;
let scale = |x| x * factor;         // captures `factor` from the enclosing scope
assert_eq!(scale(4), 40);
```

A closure captures each variable in the **least demanding** way its body allows, and that decides which trait it implements:

| The body… | Captures by | The closure implements |
|:--|:--|:--|
| Only reads the variable | `&T` | `Fn`, `FnMut`, `FnOnce` |
| Mutates the variable | `&mut T` | `FnMut`, `FnOnce` |
| Moves the variable out (consumes it) | Value | `FnOnce` only |

```rust
let name = String::from("Ada");
let greet = || println!("hi {name}");       // Fn: only reads `name`
greet();
greet();

let mut count = 0;
let mut increment = || count += 1;          // FnMut: mutates `count`
increment();
increment();
assert_eq!(count, 2);

let consume = || drop(name);                // FnOnce: moves `name` out when called
consume();                                  // a second call would not compile
```

| Trait | Callable | Think of it as |
|:--|:--|:--|
| `FnOnce` | At least once | "May use up what it captured" |
| `FnMut` | Many times | "May change what it captured" |
| `Fn` | Many times, even from several threads at once | "Only looks" |

Every `Fn` is also `FnMut`, and every `FnMut` is also `FnOnce`.

> ✅ **Best practice:** when you *accept* a closure, ask for the **weakest** trait that works: `FnOnce` if you call it once, `FnMut` if you call it repeatedly, `Fn` only if you must call it concurrently. That accepts the widest range of closures.

**`move`** forces the closure to take ownership of everything it captures. You need it whenever the closure outlives the current scope: threads, async tasks, and returned closures.

```rust
use std::thread;

let data = vec![1, 2, 3];
let handle = thread::spawn(move || data.len());     // `data` now lives inside the closure
assert_eq!(handle.join().unwrap(), 3);
```

**Accepting, returning, and storing closures:**

```rust
fn apply_twice(f: impl Fn(i32) -> i32, x: i32) -> i32 {     // accept: generic, statically dispatched
    f(f(x))
}

fn make_adder(n: i32) -> impl Fn(i32) -> i32 {              // return: `move` keeps `n` inside the closure
    move |x| x + n
}

fn main() {
    let add5 = make_adder(5);
    assert_eq!(apply_twice(&add5, 1), 11);

    // To store different closures together, box them as trait objects.
    let ops: Vec<Box<dyn Fn(i32) -> i32>> = vec![Box::new(add5), Box::new(|x| x * 2)];
    let results: Vec<i32> = ops.iter().map(|f| f(10)).collect();
    assert_eq!(results, [15, 20]);
}
```

> 🧠 **Under the hood:** each closure is an anonymous struct whose fields are its captured variables, with a compiler-generated call method. There is no heap allocation and calls are usually inlined.

### 18.2 The `Iterator` trait

The whole system rests on one required method:

```rust
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;       // Some(item), then eventually None
    // ...plus dozens of provided methods built on top of `next`
}
```

A `for` loop is sugar for calling `next()` until it returns `None`.

### 18.3 Laziness

**Adapters** (like `map` and `filter`) build a pipeline and do no work. Nothing happens until a **consumer** (like `collect` or `sum`) pulls values through.

```rust
let v = vec![1, 2, 3, 4, 5, 6];

let result: Vec<i32> = v
    .iter()                         // yields &i32
    .filter(|x| **x % 2 == 0)       // lazy: keep evens (filter lends each item, hence the extra *)
    .map(|x| x * x)                 // lazy: square
    .collect();                     // consumer: runs the pipeline

assert_eq!(result, [4, 16, 36]);
```

### 18.4 Three ways to iterate a collection

| Method | `for` shorthand | Yields | The collection afterwards |
|:--|:--|:--|:--|
| `v.iter()` | `for x in &v` | `&T` | Untouched |
| `v.iter_mut()` | `for x in &mut v` | `&mut T` | Modified in place |
| `v.into_iter()` | `for x in v` | `T` | **Consumed** (moved) |

### 18.5 The methods you will use constantly

| Adapters (lazy, return an iterator) | |
|:--|:--|
| `map(f)` | Transform each item |
| `filter(p)` | Keep items where `p` is true |
| `filter_map(f)` | Transform and drop the `None`s in one step |
| `flat_map(f)`, `flatten()` | Flatten nested iterators |
| `enumerate()` | Yield `(index, item)` |
| `zip(other)` | Pair up two iterators |
| `chain(other)` | One iterator after another |
| `take(n)`, `skip(n)`, `step_by(n)` | Slice the stream |
| `take_while(p)`, `skip_while(p)` | Slice by condition |
| `rev()` | Reverse |
| `copied()`, `cloned()` | Turn `&T` items into `T` |
| `peekable()` | Look at the next item without consuming it |

| Consumers (run the pipeline) | |
|:--|:--|
| `collect()` | Gather into a collection |
| `sum()`, `product()`, `count()` | Reduce to a number |
| `min()`, `max()`, `min_by_key(f)`, `max_by_key(f)` | Extremes |
| `fold(init, f)` | General accumulation |
| `any(p)`, `all(p)` | Tests that stop early |
| `find(p)`, `position(p)` | First match, or its index |
| `for_each(f)` | Run a side effect per item |
| `partition(p)` | Split into two collections |

```rust
let words = ["apple", "bob", "cherry"];

let lengths: Vec<usize> = words.iter().map(|w| w.len()).collect();
assert_eq!(lengths, [5, 3, 6]);

let total: usize = words.iter().map(|w| w.len()).sum();
assert_eq!(total, 14);

let longest = words.iter().max_by_key(|w| w.len());
assert_eq!(longest, Some(&"cherry"));

let numbered: Vec<String> = words.iter().enumerate().map(|(i, w)| format!("{i}:{w}")).collect();
assert_eq!(numbered[1], "1:bob");

let parsed: Vec<i32> = ["1", "x", "3"].iter().filter_map(|s| s.parse().ok()).collect();
assert_eq!(parsed, [1, 3]);                                 // the failure is silently skipped

assert!(words.iter().any(|w| w.starts_with('c')));
assert_eq!((1..=5).fold(0, |acc, x| acc + x), 15);
```

**`collect` builds whatever you ask for.** It needs to know the target type, either from an annotation or from the "turbofish" `::<>`:

```rust
use std::collections::{HashMap, HashSet};

let map: HashMap<&str, i32> = [("a", 1), ("b", 2)].into_iter().collect();   // pairs → HashMap
let set: HashSet<char> = "hello".chars().collect();                         // unique chars
let text: String = ['o', 'k'].iter().collect();                             // chars → String
let v = (1..=3).collect::<Vec<_>>();                                        // turbofish

assert_eq!((map["b"], set.len(), text.as_str(), v.len()), (2, 4, "ok", 3));
```

### 18.6 Writing your own iterator

Implement `next`, and every adapter and consumer works on your type for free.

```rust
struct Countdown(u32);

impl Iterator for Countdown {
    type Item = u32;

    fn next(&mut self) -> Option<u32> {
        if self.0 == 0 {
            None
        } else {
            self.0 -= 1;
            Some(self.0 + 1)
        }
    }
}

fn main() {
    assert_eq!(Countdown(3).collect::<Vec<_>>(), [3, 2, 1]);
    assert_eq!(Countdown(4).filter(|n| n % 2 == 0).sum::<u32>(), 6);
}
```

> 🧠 **Under the hood:** iterator chains are a **zero-cost abstraction**. After inlining, the optimizer produces the same machine code as a hand-written loop, and often better code than indexing because the bounds checks disappear.

> ⚠️ **Pitfalls**
>
> - **Building a pipeline and never running it.** `v.iter().map(|x| println!("{x}"));` prints nothing. The compiler warns about the unused iterator. Use a `for` loop or `for_each`.
> - **Collecting only to iterate again.** `.collect::<Vec<_>>()` in the middle of a chain allocates for no reason. Keep the chain going.
> - **Forgetting that `iter()` yields references.** If the closures fill up with `*` and `&`, add `.copied()` right after `.iter()`.

> 🎯 **Interview**

<details>
<summary><b>Explain <code>Fn</code>, <code>FnMut</code>, and <code>FnOnce</code>.</b></summary>

They describe how a closure uses its captured state. `FnOnce` may consume captures, so it can be called only once. `FnMut` may mutate captures and can be called repeatedly. `Fn` only reads captures and can be called repeatedly and concurrently. They form a hierarchy: `Fn` ⊂ `FnMut` ⊂ `FnOnce`. The compiler picks the most capable trait the closure body permits.

</details>

<details>
<summary><b>What does the <code>move</code> keyword do on a closure?</b></summary>

It makes the closure capture its environment by value (taking ownership) instead of by reference. It is needed when the closure may outlive the scope that created it, as with `thread::spawn`. It does not by itself decide whether the closure is `Fn`, `FnMut`, or `FnOnce`; the body does.

</details>

<details>
<summary><b>What is the difference between <code>iter()</code>, <code>iter_mut()</code>, and <code>into_iter()</code>?</b></summary>

`iter()` borrows and yields `&T`. `iter_mut()` borrows exclusively and yields `&mut T`. `into_iter()` takes ownership of the collection and yields `T`, consuming it.

</details>

<details>
<summary><b>Are iterators slower than loops?</b></summary>

No. Adapters are lazy and generic, so the whole chain is monomorphized and inlined into a single loop. Performance matches or beats a manual indexed loop.

</details>

---

# Part V: Memory in Depth

## 19. Smart Pointers and Interior Mutability

> **In one sentence:** when "one owner, checked at compile time" is not enough, the standard library offers a small menu of pointer types, each buying one extra capability at a known cost.

### 19.1 `Box<T>`: one owner, on the heap

A `Box` is a pointer to a heap allocation that it alone owns. It is one pointer wide and has no overhead beyond the allocation. It has three main jobs:

1. **Recursive types**, which would otherwise be infinitely large:

```rust
enum Expr {
    Num(i64),
    Add(Box<Expr>, Box<Expr>),      // without Box: E0072, recursive type has infinite size
    Neg(Box<Expr>),
}

fn eval(e: &Expr) -> i64 {
    match e {
        Expr::Num(n) => *n,
        Expr::Add(a, b) => eval(a) + eval(b),
        Expr::Neg(inner) => -eval(inner),
    }
}

fn main() {
    let e = Expr::Add(Box::new(Expr::Num(2)), Box::new(Expr::Neg(Box::new(Expr::Num(5)))));
    assert_eq!(eval(&e), -3);
}
```

2. **Trait objects**: `Box<dyn Trait>` ([Chapter 17](#17-generics-and-traits)).
3. **Large values** you want to move cheaply or keep off the stack.

### 19.2 Deref coercion

Smart pointers implement `Deref`, so the compiler automatically converts `&Box<T>` to `&T`, `&String` to `&str`, and `&Vec<T>` to `&[T]` wherever needed. That is why smart pointers feel like the values they wrap.

```rust
fn shout(s: &str) -> String { s.to_uppercase() }

let boxed: Box<String> = Box::new(String::from("hi"));
assert_eq!(shout(&boxed), "HI");        // &Box<String> → &String → &str, automatically
assert_eq!(boxed.len(), 2);             // method calls see through the pointer too
```

### 19.3 `Rc<T>` and `Arc<T>`: shared ownership

Sometimes a value really has several owners and no single one outlives the rest. `Rc` (reference counted) keeps a count of owners and frees the value when the count reaches zero.

```rust
use std::rc::Rc;

let config = Rc::new(String::from("shared settings"));
let a = Rc::clone(&config);             // cheap: increments a counter; the String is not copied
let b = Rc::clone(&config);
assert_eq!(Rc::strong_count(&config), 3);

drop(a);
assert_eq!(Rc::strong_count(&config), 2);
assert_eq!(b.len(), 15);                // use it like a reference
```

```text
 config ──┐
 a      ──┼──▶ ┌───────────┬─────────┬───────────────────┐
 b      ──┘    │ strong: 3 │ weak: 0 │ "shared settings" │     one heap allocation
               └───────────┴─────────┴───────────────────┘
```

| | `Rc<T>` | `Arc<T>` |
|:--|:--|:--|
| Counter | Plain integer | Atomic integer |
| Usable across threads | **No.** The compiler rejects it | **Yes** |
| Cost of clone and drop | Minimal | Slightly higher (atomic operation) |
| Use for | Single-threaded sharing | Sharing across threads and async tasks |

Both give **read-only** access. To mutate shared data, combine them with interior mutability (below).

> ✅ **Best practice:** write `Rc::clone(&x)` rather than `x.clone()`. It tells the reader this is a cheap counter bump, not a deep copy.

### 19.4 `Weak<T>` and reference cycles

If two `Rc`s point at each other, neither count ever reaches zero and the memory leaks. A **`Weak`** pointer observes a value without owning it: it does not keep the value alive, and `upgrade()` returns `None` once the value is gone.

**Rule of thumb:** ownership flows *down* (a parent owns its children with `Rc`), and back-pointers go *up* with `Weak`.

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

struct Node {
    name: String,
    parent: RefCell<Weak<Node>>,            // weak: a child does not keep its parent alive
    children: RefCell<Vec<Rc<Node>>>,       // strong: a parent owns its children
}

fn main() {
    let parent = Rc::new(Node {
        name: "root".into(),
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(Vec::new()),
    });
    let child = Rc::new(Node {
        name: "leaf".into(),
        parent: RefCell::new(Rc::downgrade(&parent)),
        children: RefCell::new(Vec::new()),
    });
    parent.children.borrow_mut().push(Rc::clone(&child));

    let found = child.parent.borrow().upgrade();        // Option<Rc<Node>>: None if the parent is gone
    assert_eq!(found.unwrap().name, "root");
    assert_eq!(Rc::strong_count(&parent), 1);           // the weak pointer is not counted
}
```

### 19.5 Interior mutability

Normally you need `&mut T` to change a value. **Interior mutability** types let you mutate through a shared `&T`, because they enforce "one writer or many readers" by some other means.

| Type | How it stays safe | Thread-safe | If the rules are broken |
|:--|:--|:--|:--|
| `Cell<T>` | Never hands out references; values are copied in and out | No | Cannot happen |
| `RefCell<T>` | Counts borrows at **runtime** | No | **Panics** |
| `Mutex<T>` | A lock: one thread at a time | Yes | Other threads wait |
| `RwLock<T>` | A lock: many readers or one writer | Yes | Other threads wait |
| `AtomicU64`, `AtomicBool`, … | CPU atomic instructions | Yes | Cannot happen |
| `OnceLock<T>`, `LazyLock<T>` | Written exactly once | Yes | Cannot happen |

```rust
use std::cell::{Cell, RefCell};

struct Counter {
    hits: Cell<u32>,                    // Cell: for small Copy values
    log: RefCell<Vec<String>>,          // RefCell: for everything else
}

impl Counter {
    fn record(&self, msg: &str) {       // note: &self, not &mut self
        self.hits.set(self.hits.get() + 1);
        self.log.borrow_mut().push(msg.to_string());
    }
}

fn main() {
    let c = Counter { hits: Cell::new(0), log: RefCell::new(Vec::new()) };
    c.record("first");
    c.record("second");
    assert_eq!(c.hits.get(), 2);
    assert_eq!(c.log.borrow().len(), 2);
}
```

> ⚠️ **Pitfall:** `RefCell` does not relax the borrow rules. It moves the check from compile time to **runtime**. What would have been a compile error becomes a panic in production.
>
> ```rust
> use std::cell::RefCell;
>
> let cell = RefCell::new(vec![1, 2, 3]);
> let reader = cell.borrow();             // a shared borrow is active...
> let writer = cell.borrow_mut();         // 💥 already borrowed: BorrowMutError
> ```
>
> Keep `borrow()` and `borrow_mut()` scopes as short as possible.

### 19.6 Which pointer do I need?

| You need | Use |
|:--|:--|
| One owner, data on the heap | `Box<T>` |
| Several owners, one thread, read-only | `Rc<T>` |
| Several owners, one thread, mutable | `Rc<RefCell<T>>` |
| Several owners, many threads, read-only | `Arc<T>` |
| Several owners, many threads, mutable | `Arc<Mutex<T>>`, or `Arc<RwLock<T>>` when reads dominate |
| A counter or flag shared across threads | `Arc<AtomicU64>`, `AtomicBool` |
| A global built once on first use | `static NAME: LazyLock<T>` |
| Maybe borrowed, maybe owned | `Cow<'a, T>` |

**Globals with `LazyLock`.** This replaced the `lazy_static!` macro and the `once_cell` crate that you will still see in older code.

```rust
use std::collections::HashMap;
use std::sync::LazyLock;

static COUNTRIES: LazyLock<HashMap<&str, &str>> = LazyLock::new(|| {
    HashMap::from([("DE", "Germany"), ("JP", "Japan")])     // runs once, on first access, thread-safely
});

fn main() {
    assert_eq!(COUNTRIES.get("JP"), Some(&"Japan"));
}
```

**`Cow` (clone on write)** avoids allocating when the common case needs no change:

```rust
use std::borrow::Cow;

fn sanitize(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', "_"))         // had to change it: allocate
    } else {
        Cow::Borrowed(input)                        // nothing to do: hand back the original
    }
}

fn main() {
    assert!(matches!(sanitize("clean"), Cow::Borrowed(_)));
    assert!(matches!(sanitize("has space"), Cow::Owned(_)));
    assert_eq!(sanitize("has space"), "has_space");     // either way it behaves like a &str
}
```

> ✅ **Best practice:** if `Rc<RefCell<T>>` is spreading through your code, you are probably translating an object graph from another language. Prefer a clear ownership tree. For true graphs, store nodes in a `Vec` and refer to them by **index** instead of by pointer.

> 🎯 **Interview**

<details>
<summary><b>Compare <code>Box</code>, <code>Rc</code>, and <code>Arc</code>.</b></summary>

`Box<T>`: single owner, heap allocation, no runtime bookkeeping. `Rc<T>`: multiple owners on one thread using a non-atomic reference count. `Arc<T>`: multiple owners across threads using an atomic count, slightly more expensive. `Rc` and `Arc` give shared, read-only access unless combined with `RefCell` or `Mutex`.

</details>

<details>
<summary><b>What is interior mutability, and when is it appropriate?</b></summary>

The ability to mutate data through a shared reference, with the aliasing rules enforced by the type itself: by copying (`Cell`), runtime borrow counting (`RefCell`), locking (`Mutex`, `RwLock`), or atomic CPU operations. It is appropriate when mutation is logically hidden from callers (caches, counters) or when data must be shared and mutated, which the compile-time rules cannot express.

</details>

<details>
<summary><b><code>Rc&lt;RefCell&lt;T&gt;&gt;</code> vs <code>Arc&lt;Mutex&lt;T&gt;&gt;</code>?</b></summary>

Same idea, different worlds. `Rc<RefCell<T>>` is shared mutable state on a **single thread**: cheap, and a rule violation panics. `Arc<Mutex<T>>` is shared mutable state **across threads**: atomic counting and a real lock, and contention makes threads wait. The compiler will not let you send the first one to another thread.

</details>

<details>
<summary><b>How do reference cycles happen, and how do you prevent them?</b></summary>

Two or more `Rc`/`Arc` values that own each other keep their strong counts above zero forever, so nothing is freed. Break the cycle by making one direction a `Weak` pointer, typically the child-to-parent link.

</details>

---

## 20. Memory Layout

> **In one sentence:** knowing how big your types are and where they live lets you reason about performance instead of guessing.

### 20.1 Sizes worth knowing

On a 64-bit target:

```rust
use std::mem::size_of;

// Scalars
assert_eq!(size_of::<u8>(), 1);
assert_eq!(size_of::<i32>(), 4);
assert_eq!(size_of::<f64>(), 8);
assert_eq!(size_of::<char>(), 4);
assert_eq!(size_of::<bool>(), 1);
assert_eq!(size_of::<()>(), 0);

// Thin pointers: one word
assert_eq!(size_of::<&i32>(), 8);
assert_eq!(size_of::<Box<i32>>(), 8);
assert_eq!(size_of::<std::rc::Rc<i32>>(), 8);

// Fat pointers: two words
assert_eq!(size_of::<&[i32]>(), 16);                // pointer + length
assert_eq!(size_of::<&str>(), 16);                  // pointer + length
assert_eq!(size_of::<&dyn std::fmt::Debug>(), 16);  // pointer + vtable

// Owning containers: pointer + length + capacity
assert_eq!(size_of::<String>(), 24);
assert_eq!(size_of::<Vec<u64>>(), 24);

// Arrays are stored inline
assert_eq!(size_of::<[u32; 10]>(), 40);
```

### 20.2 Alignment and padding

Every type has an **alignment**: its address must be a multiple of that number. To satisfy it, the compiler inserts padding between fields, and at the end so that arrays of the struct line up.

```rust
use std::mem::size_of;

#[repr(C)]                      // C layout: fields stay in the order written
struct InOrder {
    a: u8,                      // 1 byte, then 3 bytes of padding so `b` is 4-aligned
    b: u32,                     // 4 bytes
    c: u8,                      // 1 byte, then 3 bytes of padding so the size is a multiple of 4
}

struct Compact {                // Rust layout: the compiler may reorder fields
    a: u8,
    b: u32,
    c: u8,
}

assert_eq!(size_of::<InOrder>(), 12);
assert_eq!(size_of::<Compact>(), 8);
```

```text
 #[repr(C)]     │ a │ ░ ░ ░ │ b  b  b  b │ c │ ░ ░ ░ │      12 bytes   (░ = padding)
 Rust default   │ b  b  b  b │ a │ c │ ░ ░ │                 8 bytes
```

| Attribute | Effect | Use for |
|:--|:--|:--|
| *(none)* | Compiler may reorder and optimize | Everything by default |
| `#[repr(C)]` | Declared order, C-compatible | FFI, binary formats |
| `#[repr(transparent)]` | Same layout as its single field | Newtypes that cross an FFI boundary |
| `#[repr(u8)]` (on enums) | Fixes the tag's integer type | Wire formats, FFI |
| `#[repr(align(64))]` | Raises alignment | Keeping hot data on separate cache lines |

### 20.3 Zero-sized types

`()`, unit structs, and `PhantomData<T>` occupy **zero bytes** and vanish at compile time. That is how marker types and type-level state ([Chapter 27](#27-idioms-and-api-design)) can be free. It is also why `HashSet<T>` can be implemented as `HashMap<T, ()>` at no extra cost.

### 20.4 Where does my data live?

| Data | Location |
|:--|:--|
| Local variables, arguments, arrays `[T; N]` | Stack |
| Contents of `Box`, `Vec`, `String`, `HashMap`, `Rc`, `Arc` | Heap |
| String literals, `static` items | Read-only or static section of the executable |
| `const` values | Inlined into the code wherever used |
| A struct's fields | **Inline**, wherever the struct itself is |

That last row has a big consequence. Unlike Java or Python, a Rust collection stores **values, not pointers to objects**:

```text
 Vec<Point>         ┌───────┬───────┬───────┐          1 allocation, contiguous, cache-friendly
                    │ x  y  │ x  y  │ x  y  │
                    └───────┴───────┴───────┘

 Vec<Box<Point>>    ┌─────┬─────┬─────┐                n + 1 allocations, one pointer hop per element
                    │ ptr │ ptr │ ptr │
                    └──┬──┴──┬──┴──┬──┘
                       ▼     ▼     ▼
                     x  y   x  y   x  y
```

### 20.5 Practical consequences

- **A move copies `size_of::<T>()` bytes.** Moving a `Vec` copies 24 bytes. Moving a `[u8; 4096]` copies 4 KB. Pass large inline values by reference, or box them.
- **One huge enum variant bloats every value** of that enum. Box the large variant (Clippy's `large_enum_variant` lint flags this).
- **Prefer `Vec<T>` to `Vec<Box<T>>`** unless you need trait objects or stable addresses.
- **Large arrays belong on the heap**: `vec![0u8; n]`, not `[0u8; N]` as a local.

> 🎯 **Interview**

<details>
<summary><b>What is a fat pointer?</b></summary>

A pointer that carries extra metadata, making it two words wide. Slice references (`&[T]`, `&str`) carry a length. Trait object pointers (`&dyn Trait`, `Box<dyn Trait>`) carry a vtable pointer.

</details>

<details>
<summary><b>Why might two structs with the same fields have different sizes?</b></summary>

Padding. Fields must sit at addresses that are multiples of their alignment. With `#[repr(C)]` the fields keep their declared order, which can force padding between them. Rust's default layout is free to reorder fields to minimize it.

</details>

---

# Part VI: Concurrency

## 21. Threads and Shared State

> **In one sentence:** ownership extends across threads, so data races are compile errors. Rust calls this *fearless concurrency*.

### 21.1 Spawning threads

```rust
use std::thread;

let handle = thread::spawn(|| {
    (1..=10).sum::<u32>()               // runs on a new OS thread
});

let result = handle.join().unwrap();    // wait for it. Err if the thread panicked
assert_eq!(result, 55);
```

A spawned thread may outlive the function that created it, so its closure cannot borrow local variables. Use `move` to give it ownership:

```rust
use std::thread;

let names = vec!["a", "b"];
let handle = thread::spawn(move || names.len());    // without `move`: error E0373
assert_eq!(handle.join().unwrap(), 2);
```

**Scoped threads** are guaranteed to finish before the scope ends, so they *can* borrow:

```rust
use std::thread;

let data = vec![1, 2, 3, 4];
let (left, right) = data.split_at(2);

let (a, b) = thread::scope(|s| {
    let h1 = s.spawn(|| left.iter().sum::<i32>());      // borrows `data`: no move, no Arc
    let h2 = s.spawn(|| right.iter().sum::<i32>());
    (h1.join().unwrap(), h2.join().unwrap())
});                                                     // all scoped threads have finished here

assert_eq!((a, b), (3, 7));
```

### 21.2 `Send` and `Sync`

Two marker traits carry all of Rust's thread safety.

| Trait | Meaning | Notably **not** implemented by |
|:--|:--|:--|
| `Send` | A value of this type may be **moved** to another thread | `Rc<T>`, raw pointers |
| `Sync` | A `&T` may be **shared** between threads | `Cell<T>`, `RefCell<T>`, `Rc<T>` |

Formally, `T` is `Sync` exactly when `&T` is `Send`. Both are **auto traits**: the compiler implements them for your type whenever every field has them. You almost never write them yourself.

```rust
use std::rc::Rc;
use std::thread;

let shared = Rc::new(5);
thread::spawn(move || println!("{shared}"));    // ❌ E0277: `Rc<i32>` cannot be sent between threads safely
```

`Rc`'s counter is not atomic, so two threads updating it could corrupt it. The compiler knows, and refuses.

### 21.3 Shared state: `Arc<Mutex<T>>`

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0_u32));
let mut handles = Vec::new();

for _ in 0..8 {
    let counter = Arc::clone(&counter);                 // each thread gets its own handle
    handles.push(thread::spawn(move || {
        for _ in 0..1000 {
            let mut guard = counter.lock().unwrap();    // waits until the lock is free
            *guard += 1;
        }                                               // guard dropped: lock released
    }));
}

for h in handles { h.join().unwrap(); }
assert_eq!(*counter.lock().unwrap(), 8000);
```

- **`Arc`** provides shared *ownership* across threads. **`Mutex`** provides exclusive *access*.
- The data lives **inside** the mutex. You cannot touch it without locking, and you cannot forget to unlock, because the guard unlocks when dropped.
- `lock()` returns a `Result` because of **poisoning**: if a thread panics while holding the lock, the data may be half-updated, so later `lock()` calls return `Err`. Calling `.unwrap()` to propagate the panic is the usual choice.
- **`RwLock<T>`** allows many readers (`read()`) or one writer (`write()`). It pays off when reads heavily outnumber writes; otherwise `Mutex` is simpler and often faster.

For a plain counter or flag, an **atomic** avoids the lock entirely:

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};
use std::thread;

let hits = Arc::new(AtomicU64::new(0));
let handles: Vec<_> = (0..4)
    .map(|_| {
        let hits = Arc::clone(&hits);
        thread::spawn(move || {
            for _ in 0..1000 { hits.fetch_add(1, Ordering::Relaxed); }
        })
    })
    .collect();

for h in handles { h.join().unwrap(); }
assert_eq!(hits.load(Ordering::Relaxed), 4000);
```

| `Ordering` | Use for |
|:--|:--|
| `Relaxed` | Independent counters and statistics |
| `SeqCst` | The strongest guarantee. The safe choice when unsure |
| `Acquire` / `Release` | Building your own synchronization primitives |

### 21.4 Message passing: channels

Instead of sharing memory, threads can pass **ownership** of values through a channel.

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();             // mpsc: multiple producers, single consumer

for id in 0..3 {
    let tx = tx.clone();                    // one sender per worker
    thread::spawn(move || {
        tx.send(id * 10).unwrap();          // the value moves into the channel
    });
}
drop(tx);                                   // drop the original sender so the channel can close

let mut results: Vec<i32> = rx.iter().collect();    // ends once every sender is gone
results.sort();
assert_eq!(results, [0, 10, 20]);
```

`mpsc::channel()` is unbounded. `mpsc::sync_channel(n)` holds at most `n` messages, so a fast sender blocks until the receiver catches up (**backpressure**).

| | Shared state | Message passing |
|:--|:--|:--|
| Model | Many threads reach into one value | Each value has one owner and travels between threads |
| Good for | Caches, counters, shared configuration | Pipelines, work queues, actor-style designs |
| Main risk | Deadlocks, lock contention | Unbounded queues, harder-to-follow flow |

### 21.5 What Rust does not prevent

| Problem | Prevented by the compiler? |
|:--|:--|
| **Data race**: unsynchronized concurrent access where at least one is a write | ✅ Yes |
| **Deadlock**: threads waiting on each other's locks forever | ❌ No |
| **Race condition**: a result that depends on timing (check, then act) | ❌ No |

To avoid deadlocks: always acquire multiple locks in the **same order**, hold locks for as short a time as possible, and never call unknown code (callbacks) while holding one.

### 21.6 Data parallelism with Rayon

For CPU-heavy work over a collection, the `rayon` crate turns an iterator into a parallel one by changing a single method name:

```rust
use rayon::prelude::*;

let numbers: Vec<u64> = (1..=1_000_000).collect();
let sum_of_squares: u64 = numbers.par_iter().map(|n| n * n).sum();     // uses every CPU core
assert_eq!(sum_of_squares, 333_333_833_333_500_000);
```

> 🎯 **Interview**

<details>
<summary><b>Explain <code>Send</code> and <code>Sync</code>.</b></summary>

`Send` means ownership of a value can be transferred to another thread. `Sync` means a shared reference can be used from several threads at once; `T: Sync` is equivalent to `&T: Send`. They are auto traits derived from a type's fields. `Rc` is neither, `RefCell` is `Send` but not `Sync`, and `Arc<Mutex<T>>` is both when `T: Send`.

</details>

<details>
<summary><b>How does Rust prevent data races? Can safe Rust still deadlock?</b></summary>

A data race needs two threads accessing the same memory with at least one writing and no synchronization. The borrow rules forbid shared mutation, and `Send`/`Sync` stop non-thread-safe types from crossing threads, so the only way to share mutable state is through a synchronizing type like `Mutex` or an atomic. Deadlocks and logical race conditions are **not** prevented; they are still your responsibility.

</details>

<details>
<summary><b>What is mutex poisoning?</b></summary>

If a thread panics while holding a `std::sync::Mutex`, the mutex is marked poisoned and subsequent `lock()` calls return `Err`, signalling that the protected data may be in an inconsistent state. You can still recover the guard from the error if you know the data is fine.

</details>

<details>
<summary><b>What is the difference between a data race and a race condition?</b></summary>

A data race is a specific memory-level bug: concurrent, unsynchronized access with a write. It is undefined behavior and impossible in safe Rust. A race condition is any bug where correctness depends on the timing of events, such as two threads both checking "is the seat free?" before either books it. Race conditions are logic errors and can occur in any language.

</details>

---

## 22. Async Rust

> **In one sentence:** async lets one thread juggle thousands of waiting tasks by pausing each at `.await` instead of blocking.

### 22.1 Why async exists

A thread that is waiting on the network does nothing, yet still reserves megabytes of stack and costs the OS a context switch. An **async task** is a small state machine, often a few hundred bytes, and one thread can drive thousands of them.

| | OS threads | Async tasks |
|:--|:--|:--|
| Best for | CPU-bound work; a modest number of jobs | I/O-bound work; thousands of connections |
| Cost each | Megabytes of reserved stack | Bytes to kilobytes |
| Switching | **Preemptive**: the OS can interrupt anywhere | **Cooperative**: only at `.await` |
| Code style | Ordinary blocking calls | `async` / `.await` plus a runtime |

> **Concurrency vs parallelism.** *Concurrency* is making progress on many things by interleaving them. *Parallelism* is executing several things at the same instant on different cores. Async gives you concurrency; a multi-threaded runtime adds parallelism.

### 22.2 The basics

```rust
use std::time::Duration;
use tokio::time::sleep;

async fn fetch(id: u32) -> String {             // really returns `impl Future<Output = String>`
    sleep(Duration::from_millis(50)).await;     // yields to the runtime; the thread is not blocked
    format!("result {id}")
}

#[tokio::main]                                  // starts the runtime and runs `main` on it
async fn main() {
    let one = fetch(1).await;                   // run to completion, then continue
    assert_eq!(one, "result 1");

    // Run two futures concurrently: about 50 ms in total, not 100
    let (a, b) = tokio::join!(fetch(2), fetch(3));
    assert_eq!((a.as_str(), b.as_str()), ("result 2", "result 3"));
}
```

Three facts to internalize:

1. **Calling an `async fn` runs nothing.** It returns a *future*: a value describing work that has not happened yet.
2. **Futures are lazy.** They make progress only when `.await`ed or handed to the runtime with `spawn`.
3. **Rust ships no runtime.** The standard library defines the `Future` trait; a library supplies the executor, timers, and async I/O. In practice that library is **Tokio**.

### 22.3 Under the hood

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
// Poll::Ready(value)   finished
// Poll::Pending        not yet: the runtime will be notified through `cx` when to poll again
```

The compiler rewrites every `async fn` into a **state machine**: an enum with one variant per `.await`, holding whichever local variables must survive across it. The runtime calls `poll`. If the future is waiting, it returns `Pending` and the runtime runs something else. When the timer fires or the socket becomes readable, a *waker* tells the runtime to poll that task again.

```text
 ┌─────────┐   poll    ┌───────────────────┐   woken, poll   ┌──────────┐
 │  Start  │ ────────▶ │ Waiting on sleep  │ ──────────────▶ │   Done   │
 └─────────┘           │ returns Pending   │                 │  Ready   │
                       └───────────────────┘                 └──────────┘
        no thread is blocked while the task sits in the middle state
```

### 22.4 Running things concurrently

| Tool | What it does | Notes |
|:--|:--|:--|
| `a.await; b.await;` | Sequential | `b` starts after `a` finishes |
| `tokio::join!(a, b)` | Concurrent on the current task; waits for **all** | May borrow local variables |
| `tokio::try_join!(a, b)` | Like `join!`, stops at the first `Err` | |
| `tokio::spawn(fut)` | A new independent task, possibly on another thread | Needs `Send + 'static`; returns a `JoinHandle` |
| `tokio::select! { … }` | Waits for the **first**; drops the others | Timeouts, shutdown signals |
| `tokio::time::timeout(d, fut)` | Gives up after a duration | |

```rust
use std::sync::Arc;
use std::time::Duration;
use tokio::sync::Mutex;
use tokio::time::{sleep, timeout};

#[tokio::main]
async fn main() {
    // spawn: independent tasks. They need owned data, so share it with Arc.
    let total = Arc::new(Mutex::new(0_u32));
    let mut handles = Vec::new();
    for i in 1..=3 {
        let total = Arc::clone(&total);
        handles.push(tokio::spawn(async move {
            sleep(Duration::from_millis(10)).await;
            *total.lock().await += i;
        }));
    }
    for h in handles { h.await.unwrap(); }              // a JoinHandle is itself a future
    assert_eq!(*total.lock().await, 6);

    // timeout: stop waiting for a future that takes too long
    let slow = sleep(Duration::from_secs(60));
    assert!(timeout(Duration::from_millis(20), slow).await.is_err());

    // select!: race two futures. The loser is dropped, which cancels it.
    tokio::select! {
        _ = sleep(Duration::from_millis(5)) => println!("fast branch won"),
        _ = sleep(Duration::from_secs(60)) => println!("never printed"),
    }
}
```

### 22.5 The rules that keep async code healthy

**Rule 1: never block the executor.** A worker thread stuck in a blocking call cannot run any other task. One blocking call can stall thousands of connections.

| Blocking | Async replacement |
|:--|:--|
| `std::thread::sleep` | `tokio::time::sleep(..).await` |
| `std::fs`, `std::net` | `tokio::fs`, `tokio::net` |
| Heavy CPU work | `tokio::task::spawn_blocking(..)` or Rayon |
| `std::sync::mpsc` | `tokio::sync::mpsc` |

**Rule 2: do not hold a `std::sync::Mutex` guard across an `.await`.**

| | `std::sync::Mutex` | `tokio::sync::Mutex` |
|:--|:--|:--|
| Locking | `lock().unwrap()` blocks the thread | `lock().await` yields to the runtime |
| Guard held across `.await` | **No**: the future stops being `Send` and can deadlock | Yes |
| Speed | Faster | Slower |
| Use when | The critical section is short and has no `.await`. **The common case** | You must keep the lock while awaiting |

```rust
use std::sync::{Arc, Mutex};

async fn save(_value: u32) { /* pretend this talks to a database */ }

async fn bump_and_save(counter: Arc<Mutex<u32>>) {
    let snapshot = {
        let mut guard = counter.lock().unwrap();
        *guard += 1;
        *guard
    };                              // guard dropped here, BEFORE the await
    save(snapshot).await;
}

#[tokio::main]
async fn main() {
    let counter = Arc::new(Mutex::new(0));
    tokio::spawn(bump_and_save(Arc::clone(&counter))).await.unwrap();
    assert_eq!(*counter.lock().unwrap(), 1);
}
```

**Rule 3: remember that dropping a future cancels it.** The task simply stops at its current `.await` and its locals are dropped. `select!` and `timeout` do this to the losing branch. Code that must not be left half-finished needs to be written with that in mind (*cancellation safety*).

**Rule 4: bound your queues.** Prefer `tokio::sync::mpsc::channel(100)` to an unbounded channel so that a slow consumer slows producers down instead of exhausting memory.

> ⚠️ **Pitfall:** forgetting `.await`. `fetch(1);` on its own does nothing at all. The compiler warns about the unused future; do not ignore it.

### 22.6 `Pin` in one paragraph

An async state machine may hold a reference to one of its own local variables. If that value were moved in memory, the internal reference would dangle. `Pin<&mut T>` is a pointer that promises the value **will not be moved again**, which is why `poll` takes `Pin<&mut Self>`. Most types contain no self-references; they are `Unpin` and pinning does not affect them. Day to day, `.await` handles all of this. You will meet `Pin` directly when storing futures (`Box::pin(fut)`) or polling one repeatedly inside a `select!` loop (`tokio::pin!(fut)`).

### 22.7 Async in traits

`async fn` works directly in traits:

```rust
trait Storage {
    async fn load(&self, key: &str) -> Option<String>;
}

struct Memory;

impl Storage for Memory {
    async fn load(&self, key: &str) -> Option<String> {
        (key == "greeting").then(|| "hello".to_string())
    }
}

#[tokio::main]
async fn main() {
    assert_eq!(Memory.load("greeting").await, Some("hello".to_string()));
}
```

The catch: a trait with `async fn` is not dyn compatible, so `Box<dyn Storage>` will not compile. When you need dynamic dispatch, use the `async-trait` crate or return `Pin<Box<dyn Future<Output = T> + Send>>` by hand. You will also see async closures (`async |x| { … }`) and **streams**, the async counterpart of iterators, provided by the `futures` and `tokio-stream` crates.

> 🎯 **Interview**

<details>
<summary><b>What is a <code>Future</code>?</b></summary>

A value representing a computation that may not have finished. It exposes one method, `poll`, which returns `Ready(value)` or `Pending`. Futures are lazy: they do nothing until polled by an executor, which happens when they are awaited or spawned.

</details>

<details>
<summary><b>How does the compiler implement <code>async fn</code>?</b></summary>

It transforms the function into an anonymous state machine implementing `Future`. Each `.await` is a suspension point and a state; variables that live across an await become fields. There is no separate stack per task (these are *stackless coroutines*), which is why tasks are so small.

</details>

<details>
<summary><b>What happens if you call blocking code inside an async function?</b></summary>

It blocks the runtime's worker thread. No other task scheduled on that thread can make progress until it returns, which causes latency spikes or a complete stall. Move blocking work to `spawn_blocking`, or use the async equivalent.

</details>

<details>
<summary><b><code>join!</code> vs <code>spawn</code> vs <code>select!</code>?</b></summary>

`join!` polls several futures concurrently within the current task and completes when all do; the futures may borrow local data. `spawn` creates an independent task the runtime can move across threads; it requires `Send + 'static` and returns a handle. `select!` completes when the first branch does and cancels the rest by dropping them.

</details>

<details>
<summary><b>What problem does <code>Pin</code> solve?</b></summary>

Futures generated from `async` blocks can be self-referential: they store references to their own fields across await points. Moving such a value would invalidate those references. `Pin` guarantees a value stays at a fixed address once polling begins, making it sound to poll self-referential futures.

</details>

<details>
<summary><b>When would you choose threads over async?</b></summary>

For CPU-bound work, for a small number of long-running jobs, or when the simplicity of blocking code matters more than scale. Choose async when the program mostly waits on I/O and must handle many connections at once, such as a web server or a proxy.

</details>

---

# Part VII: Professional Rust

## 23. Modules, Crates, and Workspaces

> **In one sentence:** modules organize code inside a crate, crates are what the compiler builds, and Cargo ties crates together.

### 23.1 Vocabulary

| Term | What it is |
|:--|:--|
| **Package** | A directory with a `Cargo.toml`. What `cargo new` creates |
| **Crate** | One compilation unit: a library or an executable. A package has at most one library crate and any number of binaries |
| **Module** | A namespace inside a crate. Controls what is visible to whom |
| **Workspace** | Several packages developed together, sharing one `Cargo.lock` and one `target/` directory |

### 23.2 Project layout

```text
my_app/
├── Cargo.toml            manifest: name, version, edition, dependencies
├── Cargo.lock            exact resolved dependency versions (commit this)
├── src/
│   ├── main.rs           root of the binary crate
│   ├── lib.rs            root of the library crate
│   ├── config.rs         module `config`
│   ├── db.rs             module `db`
│   └── db/
│       └── models.rs     module `db::models`
├── tests/                integration tests (each file is a separate crate)
├── examples/             runnable examples: `cargo run --example name`
└── benches/              benchmarks
```

> ⚠️ **Pitfall:** a file is not part of your crate until a `mod` line declares it. `mod config;` in `lib.rs` tells the compiler to load `src/config.rs`. Creating the file alone does nothing.

### 23.3 Modules and visibility

Everything is **private by default**: visible only inside its own module and that module's children.

```rust
mod shapes {
    pub struct Circle {
        pub radius: f64,            // each field has its own visibility
        id: u32,                    // private
    }

    impl Circle {
        pub fn new(radius: f64) -> Self {
            Circle { radius, id: next_id() }
        }
    }

    fn next_id() -> u32 { 1 }       // private helper

    pub mod math {
        pub fn area(c: &super::Circle) -> f64 {     // `super` is the parent module
            std::f64::consts::PI * c.radius * c.radius
        }
    }
}

use shapes::Circle;                 // `use` brings a path into scope
use shapes::math::area;

fn main() {
    let c = Circle::new(1.0);
    assert!(area(&c) > 3.14);
    // `c.id` and `shapes::next_id()` are private: using them here would not compile
}
```

| Visibility | Visible to |
|:--|:--|
| *(nothing)* | The current module and its children |
| `pub(super)` | The parent module |
| `pub(crate)` | Anywhere in this crate, but not to other crates |
| `pub` | Everyone who can reach the enclosing module |

| Path prefix | Starts from |
|:--|:--|
| `crate::` | The root of the current crate |
| `super::` | The parent module |
| `self::` | The current module |
| `serde::` | An external crate |

**Re-exports** decouple your public API from your file structure: `pub use db::models::User;` in `lib.rs` lets users write `my_app::User`.

> ✅ **Best practice:** keep `main.rs` thin. Parse arguments, call into `lib.rs`, report errors. Code in the library is testable and reusable; code in `main` is neither.

### 23.4 `Cargo.toml` and dependencies

```toml
[package]
name = "my_app"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = { version = "1", features = ["derive"] }    # turn on an optional feature
tokio = { version = "1", features = ["full"] }
anyhow = "1"

[dev-dependencies]              # only for tests, examples, and benchmarks
proptest = "1"

[features]                      # your own compile-time switches
default = []
metrics = []
```

| Version requirement | Accepts | Why |
|:--|:--|:--|
| `"1.4"` | `>= 1.4.0, < 2.0.0` | Semantic versioning: only a major bump may break you |
| `"0.3"` | `>= 0.3.0, < 0.4.0` | Before 1.0, a **minor** bump may break you |
| `"=1.4.2"` | Exactly `1.4.2` | Pinning; rarely needed |

- **`Cargo.lock`** records the exact versions that were resolved, so every build is reproducible. Commit it. `cargo update` refreshes it within the allowed ranges.
- **Features** switch code on at compile time with `#[cfg(feature = "metrics")]`. Features should be *additive*: enabling one must never break another.
- **Conditional compilation** uses the same mechanism: `#[cfg(test)]`, `#[cfg(target_os = "linux")]`, `#[cfg(debug_assertions)]`.

### 23.5 Workspaces

Larger projects split into several crates that build together:

```toml
# Cargo.toml at the repository root
[workspace]
members = ["crates/core", "crates/api", "crates/cli"]
resolver = "3"

[workspace.dependencies]            # declare each version once...
serde = { version = "1", features = ["derive"] }
```

```toml
# crates/api/Cargo.toml
[dependencies]
serde = { workspace = true }        # ...and inherit it in every member
core = { path = "../core" }
```

Splitting a codebase into crates enforces boundaries, lets Cargo compile them in parallel, and limits how much is rebuilt after a change.

> 🎯 **Interview**

<details>
<summary><b>What is the difference between a package, a crate, and a module?</b></summary>

A package is a Cargo project described by one `Cargo.toml`. It contains one or more crates. A crate is a single compilation unit, either a library or a binary. A module is a namespace within a crate used for organization and privacy.

</details>

<details>
<summary><b>What is <code>Cargo.lock</code> for?</b></summary>

`Cargo.toml` states acceptable version *ranges*. `Cargo.lock` records the *exact* versions chosen, so builds are reproducible across machines and over time. It is committed to version control and updated deliberately with `cargo update`.

</details>

---

## 24. Testing and Tooling

> **In one sentence:** testing, formatting, linting, and documentation are built into Cargo, and professional Rust code uses all of them.

### 24.1 Unit tests

Unit tests live in the same file as the code, inside a module compiled only for `cargo test`.

```rust
pub fn median(values: &mut [f64]) -> Option<f64> {
    if values.is_empty() {
        return None;
    }
    values.sort_by(|a, b| a.total_cmp(b));
    let mid = values.len() / 2;
    Some(if values.len() % 2 == 0 {
        (values[mid - 1] + values[mid]) / 2.0
    } else {
        values[mid]
    })
}

#[cfg(test)]                    // only compiled when testing
mod tests {
    use super::*;               // bring in the parent module's items, including private ones

    #[test]
    fn odd_length() {
        assert_eq!(median(&mut [3.0, 1.0, 2.0]), Some(2.0));
    }

    #[test]
    fn even_length() {
        assert_eq!(median(&mut [4.0, 1.0, 3.0, 2.0]), Some(2.5));
    }

    #[test]
    fn empty_is_none() {
        assert_eq!(median(&mut []), None);
    }

    #[test]
    #[should_panic(expected = "out of bounds")]
    fn indexing_past_the_end_panics() {
        let v = vec![1];
        let i = v.len() + 1;
        let _ = v[i];
    }

    #[test]
    fn tests_can_use_question_mark() -> Result<(), std::num::ParseIntError> {
        let n: i32 = "42".parse()?;
        assert_eq!(n, 42);
        Ok(())
    }
}
```

### 24.2 The three kinds of test

| Kind | Lives in | Can see | Purpose |
|:--|:--|:--|:--|
| **Unit** | `#[cfg(test)] mod tests` in the source file | Private items | Small pieces of logic |
| **Integration** | `tests/*.rs` | Public API only | Use the crate the way a user would |
| **Doc** | Code blocks inside `///` comments | Public API only | Guarantee documentation examples still work |

```rust
/// Returns the larger of two numbers.
///
/// # Examples
///
/// ```
/// assert_eq!(my_crate::larger(2, 7), 7);
/// ```
pub fn larger(a: i32, b: i32) -> i32 {
    if a > b { a } else { b }
}
```

`cargo test` compiles and runs that example. Documentation that goes stale fails the build.

### 24.3 Running tests

| Command | Effect |
|:--|:--|
| `cargo test` | Run everything: unit, integration, and doc tests |
| `cargo test median` | Only tests whose name contains `median` |
| `cargo test -- --nocapture` | Show `println!` output from passing tests |
| `cargo test -- --test-threads=1` | Run tests one at a time |
| `cargo test -- --ignored` | Run tests marked `#[ignore]` |

> ⚠️ **Pitfall:** tests run **in parallel**. Two tests that touch the same file, port, environment variable, or global will interfere at random. Give each test its own resources (the `tempfile` crate helps).

> ✅ **Best practice:** test behavior, not implementation. Always cover the edges: empty input, a single element, boundary values, non-ASCII text, and every error path.

### 24.4 Beyond the basics

| Need | Tool |
|:--|:--|
| Property-based tests: random inputs, automatically shrunk failures | `proptest` |
| Statistically sound benchmarks | `criterion` |
| Snapshot tests | `insta` |
| Test doubles | A hand-written fake behind a trait, or `mockall` |
| A faster test runner | `cargo nextest` |
| Fuzzing | `cargo fuzz` |
| Finding undefined behavior in `unsafe` code | `cargo miri test` (needs the nightly toolchain) |
| Coverage | `cargo llvm-cov` |

### 24.5 The quality gate

Run these locally and in CI. A project that passes all five looks professional before anyone reads a line of logic.

```bash
cargo fmt --all -- --check                      # formatting matches rustfmt
cargo clippy --all-targets -- -D warnings       # lints; any warning fails the build
cargo test --all-features                       # all tests
cargo doc --no-deps                             # documentation builds
cargo audit                                     # known vulnerabilities in dependencies
```

### 24.6 Documentation and debugging

- `///` documents the item that follows. `//!` documents the enclosing module or crate.
- Conventional sections: `# Examples`, `# Errors` (when it returns `Err`), `# Panics`, `# Safety` (for `unsafe fn`).
- `dbg!` prints an expression with its file and line, and returns the value, so you can drop it into the middle of an expression:

```rust
let x = 5;
let y = dbg!(x * 2) + 1;        // prints: [src/main.rs:3:13] x * 2 = 10
assert_eq!(y, 11);
```

- `RUST_BACKTRACE=1 cargo run` shows the call stack of a panic.
- For anything longer-lived than a debugging session, use structured logging with the `tracing` crate instead of `println!`.

---

## 25. Macros

> **In one sentence:** macros are code that writes code at compile time. You will use them in every file and write them rarely.

A macro call ends in `!` (`println!`, `vec!`) or appears as an attribute (`#[derive(Debug)]`, `#[tokio::main]`). Macros exist for what functions cannot do: accept a variable number of arguments, generate trait implementations, or check a format string at compile time.

### 25.1 Standard macros to know

| Macro | Purpose |
|:--|:--|
| `println!`, `eprintln!`, `print!` | Print to stdout or stderr |
| `format!`, `write!`, `writeln!` | Build a `String`, or write into a buffer |
| `vec!` | Vector literal |
| `assert!`, `assert_eq!`, `assert_ne!`, `debug_assert!` | Check invariants |
| `panic!`, `unreachable!`, `todo!`, `unimplemented!` | Stop, with a stated reason |
| `dbg!` | Quick debugging |
| `matches!` | Pattern test that returns `bool` |
| `include_str!`, `include_bytes!` | Embed a file in the binary at compile time |
| `env!`, `cfg!` | Read build-time environment and configuration |

### 25.2 Declarative macros: `macro_rules!`

They work like `match` on syntax: a pattern on the left, the code to generate on the right.

```rust
macro_rules! hashmap {
    ( $( $key:expr => $value:expr ),* $(,)? ) => {{
        let mut map = std::collections::HashMap::new();
        $( map.insert($key, $value); )*
        map
    }};
}

fn main() {
    let ages = hashmap! { "Ada" => 36, "Bob" => 25 };
    assert_eq!(ages["Ada"], 36);
}
```

| Piece | Meaning |
|:--|:--|
| `$key:expr` | Capture an expression and call it `$key` |
| `$( … ),*` | Repeat zero or more times, separated by commas |
| `$(,)?` | Allow an optional trailing comma |
| `$( map.insert($key, $value); )*` | Emit this line once per captured pair |

Other fragment types include `ident` (a name), `ty` (a type), `pat` (a pattern), `literal`, `block`, and `tt` (any token tree).

### 25.3 Procedural macros

| Kind | Looks like | Examples |
|:--|:--|:--|
| Derive | `#[derive(Serialize)]` | serde, thiserror, clap |
| Attribute | `#[tokio::main]`, `#[test]` | tokio, web framework handlers |
| Function-like | `sqlx::query!("SELECT …")` | sqlx |

A procedural macro is a Rust function that runs **inside the compiler**: it receives your code as tokens and returns new tokens. They live in a dedicated crate and are usually written with the `syn` and `quote` crates.

> ✅ **Best practice:** reach for a function first, then generics, then a trait, and a macro last. Macros are harder to read, harder to debug, and slow down compilation. When one confuses you, `cargo expand` prints the code it generates.

---

## 26. Unsafe Rust and FFI

> **In one sentence:** `unsafe` does not switch the rules off. It marks the few places where **you** guarantee them instead of the compiler.

### 26.1 What `unsafe` unlocks

Exactly five things:

1. Dereferencing raw pointers (`*const T`, `*mut T`)
2. Calling `unsafe` functions, including foreign (C) functions
3. Reading or writing a `static mut`
4. Implementing `unsafe` traits such as `Send` and `Sync`
5. Accessing fields of a `union`

The borrow checker and the type checker stay fully active inside an `unsafe` block.

### 26.2 Undefined behavior

If you break a guarantee the compiler relies on, the result is **undefined behavior (UB)**: the optimizer's assumptions become false and anything may happen, often far from the faulty line. The main causes:

| Undefined behavior | Example |
|:--|:--|
| Dereferencing a null, dangling, or misaligned pointer | Using memory after it was freed |
| A data race | Two threads writing a plain variable |
| Breaking the aliasing rules | Two live `&mut` to the same value |
| Producing an invalid value | A `bool` that is neither 0 nor 1; a null reference |
| Reading uninitialized memory | |
| Accessing memory out of bounds | `get_unchecked` with a bad index |

### 26.3 The pattern: a safe API over an unsafe core

```rust
/// Splits a slice into two non-overlapping mutable halves.
fn split_at_mut(values: &mut [i32], mid: usize) -> (&mut [i32], &mut [i32]) {
    let len = values.len();
    let ptr = values.as_mut_ptr();
    assert!(mid <= len);                    // this check is what makes the unsafe block sound

    // SAFETY: `mid <= len`, so both ranges lie inside the original slice,
    // and they do not overlap, so the two `&mut` slices never alias.
    unsafe {
        (
            std::slice::from_raw_parts_mut(ptr, mid),
            std::slice::from_raw_parts_mut(ptr.add(mid), len - mid),
        )
    }
}

fn main() {
    let mut v = [1, 2, 3, 4, 5];
    let (a, b) = split_at_mut(&mut v, 2);
    a[0] = 10;
    b[0] = 30;
    assert_eq!(v, [10, 2, 30, 4, 5]);
}
```

The borrow checker cannot see that the two halves are disjoint, but we can prove it. The function is **sound**: no safe caller can trigger UB through it, whatever arguments they pass. That is the standard every `unsafe` block must meet, and it is how `Vec`, `String`, and `Mutex` are built.

> ✅ **Best practice**
>
> - Keep `unsafe` blocks tiny and wrap them in a safe function.
> - Write a `// SAFETY:` comment explaining why the invariants hold. Give every `unsafe fn` a `# Safety` doc section.
> - Run the tests under Miri, which detects many kinds of UB.
> - Most application code needs **zero** `unsafe`. Legitimate reasons are FFI, hardware and OS interfaces, and low-level data structures where measurement proves the need.

### 26.4 FFI: talking to C

```rust
use std::ffi::{c_char, c_int, CString};

// Declare functions from the C standard library. In edition 2024 the block is itself
// `unsafe`: you are vouching that these signatures match the real ones.
unsafe extern "C" {
    fn abs(input: c_int) -> c_int;
    fn strlen(s: *const c_char) -> usize;
}

// Export a Rust function with the C calling convention and an unmangled name.
#[unsafe(no_mangle)]
pub extern "C" fn add(a: c_int, b: c_int) -> c_int {
    a + b
}

fn main() {
    let text = CString::new("hello").unwrap();      // NUL-terminated, as C expects
    // SAFETY: `abs` has no preconditions. `text` is a valid NUL-terminated string
    // that stays alive for the duration of the call.
    let (magnitude, len) = unsafe { (abs(-7), strlen(text.as_ptr())) };
    assert_eq!((magnitude, len), (7, 5));
}
```

| Tool | Bridges |
|:--|:--|
| `bindgen` | C headers → Rust declarations |
| `cbindgen` | Rust → C headers |
| `cxx` | Rust ↔ C++ |
| `PyO3` | Rust ↔ Python |
| `wasm-bindgen` | Rust ↔ JavaScript through WebAssembly |

Types crossing the boundary need a stable layout: `#[repr(C)]` on structs, and the `c_*` types from `std::ffi` for integers.

> 🎯 **Interview**

<details>
<summary><b>What does <code>unsafe</code> allow, and what does it not change?</b></summary>

It allows five operations: dereferencing raw pointers, calling unsafe functions, accessing mutable statics, implementing unsafe traits, and reading union fields. It does not disable borrow checking or type checking. It shifts responsibility for upholding memory-safety invariants from the compiler to the programmer.

</details>

<details>
<summary><b>What does it mean for unsafe code to be "sound"?</b></summary>

A safe API is sound if no possible use of it from safe code can cause undefined behavior. The unsafe internals must validate or structurally guarantee every precondition they depend on, rather than trusting callers.

</details>

---

## 27. Idioms and API Design

> **In one sentence:** idiomatic Rust encodes intent in types and names, so that misuse fails to compile.

### 27.1 Naming conventions

| Pattern | Meaning | Examples |
|:--|:--|:--|
| `as_*` | Free, borrowed view | `as_str`, `as_bytes`, `as_slice` |
| `to_*` | Conversion that does work or allocates | `to_string`, `to_vec`, `to_uppercase` |
| `into_*` | Consumes `self` | `into_bytes`, `into_iter` |
| `from_*`, `From` | Constructs from another type | `String::from`, `from_utf8` |
| `try_*` | Fallible variant returning `Result` | `try_from`, `try_into` |
| `is_*`, `has_*` | Returns `bool` | `is_empty`, `is_some` |
| `with_*` | Constructor variant or builder setter | `with_capacity` |
| Getters | **No** `get_` prefix | `name()`, not `get_name()` |

Casing: `UpperCamelCase` for types and traits, `snake_case` for functions, variables, and modules, `SCREAMING_SNAKE_CASE` for constants.

### 27.2 Be flexible in what you accept, specific in what you return

| Instead of | Accept | Because |
|:--|:--|:--|
| `&String` | `&str` | Also takes literals and slices |
| `&Vec<T>` | `&[T]` | Also takes arrays and sub-slices |
| `&Box<T>` | `&T` | The box is irrelevant to the callee |
| `&Option<T>` | `Option<&T>` | More flexible for the caller |
| A path as `&str` | `impl AsRef<Path>` | Takes `&str`, `String`, `PathBuf`, `&Path` |
| `String` to store | `impl Into<String>` | Caller passes `&str` or `String` with no wasted allocation |

Return owned, concrete types (`String`, `Vec<T>`), or `impl Iterator<Item = T>` for lazy sequences.

### 27.3 The builder pattern

Rust has no default or named arguments. Builders fill the gap.

```rust
#[derive(Debug)]
struct Request {
    url: String,
    timeout_secs: u64,
    retries: u32,
}

struct RequestBuilder {
    url: String,
    timeout_secs: u64,
    retries: u32,
}

impl Request {
    fn builder(url: impl Into<String>) -> RequestBuilder {
        RequestBuilder { url: url.into(), timeout_secs: 30, retries: 0 }    // defaults live in one place
    }
}

impl RequestBuilder {
    fn timeout_secs(mut self, secs: u64) -> Self { self.timeout_secs = secs; self }
    fn retries(mut self, n: u32) -> Self { self.retries = n; self }
    fn build(self) -> Request {
        Request { url: self.url, timeout_secs: self.timeout_secs, retries: self.retries }
    }
}

fn main() {
    let req = Request::builder("https://example.com").retries(3).build();
    assert_eq!((req.timeout_secs, req.retries), (30, 3));
}
```

### 27.4 The typestate pattern

Put the *state* of an object into its type, so calling a method in the wrong state is a compile error.

```rust
use std::marker::PhantomData;

struct Draft;
struct Published;

struct Post<State> {
    body: String,
    _state: PhantomData<State>,         // zero-sized: the state exists only at compile time
}

impl Post<Draft> {
    fn new(body: &str) -> Self {
        Post { body: body.to_string(), _state: PhantomData }
    }
    fn publish(self) -> Post<Published> {       // consumes the draft, returns a different type
        Post { body: self.body, _state: PhantomData }
    }
}

impl Post<Published> {
    fn share_link(&self) -> String {            // exists only for published posts
        format!("https://blog.example/{}", self.body.len())
    }
}

fn main() {
    let post = Post::<Draft>::new("hello").publish();
    assert_eq!(post.share_link(), "https://blog.example/5");
    // Post::<Draft>::new("x").share_link();    // would not compile: drafts have no share_link
}
```

### 27.5 Parse, don't validate

Check data **once**, at the edge of your program, and convert it into a type that can only hold valid values. The rest of the code never needs to check again.

```rust
struct Email(String);

impl Email {
    fn parse(raw: &str) -> Result<Email, String> {
        if raw.contains('@') {
            Ok(Email(raw.to_string()))
        } else {
            Err(format!("`{raw}` is not an email address"))
        }
    }
}

fn send_welcome(to: &Email) { /* no re-checking: an Email is valid by construction */ }
```

### 27.6 Do and avoid

| Do | Avoid |
|:--|:--|
| `for item in &items` | Index loops: `for i in 0..items.len()` |
| `?`, `if let`, `let … else` | `is_some()` followed by `unwrap()`; deeply nested `match` |
| Enums for states and choices | Boolean flags, magic strings, `Option` soup |
| `impl From<X> for Y` | One-off `convert_x_to_y` functions |
| Derive `Debug` on every type | Types you cannot print while debugging |
| `expect("why this cannot fail")` | Bare `unwrap()` outside tests |
| Borrow: `&T`, `&str`, `&[T]` | `.clone()` in hot paths just to quiet the borrow checker |
| An ownership tree plus IDs or indices | Webs of `Rc<RefCell<T>>` |
| Composition and traits | Faking inheritance with `Deref` |
| Fixing Clippy warnings | Silencing them with `#[allow(…)]` |

---

## 28. Performance

> **In one sentence:** Rust is fast by default; make it faster only where a measurement tells you to.

### 28.1 The method

1. Build with `--release`. Always.
2. **Measure.** Benchmark with `criterion`, or profile with `perf`, `cargo flamegraph`, or `samply` to find the real hot spot.
3. Change one thing. Measure again.

### 28.2 Where the time usually goes

| Area | Wasteful | Better |
|:--|:--|:--|
| **Allocation** | Growing a `Vec` or `String` element by element | `with_capacity(n)`; reuse buffers with `.clear()` |
| | `collect()` in the middle of a chain | Keep the chain lazy |
| | `format!` or `to_string()` inside a hot loop | `write!` into an existing buffer |
| **Copying** | `.clone()` of large data | Borrow; share with `Arc::clone`; `Cow` |
| | `fn f(s: String)` that only reads | `fn f(s: &str)` |
| **Data layout** | `LinkedList`, `Vec<Box<T>>` | `Vec<T>` |
| | Large enum variants | Box the large variant |
| **Hashing** | Default hasher on trusted keys | `rustc-hash` or `ahash` |
| **Dispatch** | `dyn Trait` in the innermost loop | Generics |
| **Bounds checks** | Indexing in a hot loop | Iterators, `chunks_exact`, slices |
| **I/O** | Unbuffered reads and writes; `println!` per line | `BufReader`, `BufWriter`; lock stdout once |
| **Parallelism** | One core doing CPU-bound work | Rayon's `par_iter()` |

```rust
use std::io::{BufWriter, Write};

let stdout = std::io::stdout();
let mut out = BufWriter::new(stdout.lock());    // one lock, one buffer
for i in 0..1000 {
    writeln!(out, "{i}").unwrap();              // no system call per line
}
out.flush().unwrap();
```

### 28.3 Release profile settings

```toml
[profile.release]
opt-level = 3           # the default for release builds
lto = "fat"             # optimize across crate boundaries: slower build, faster binary
codegen-units = 1       # better optimization, slower build
panic = "abort"         # smaller binary, no unwinding
strip = true            # remove symbols from the binary
# debug = true          # use this instead of `strip` while profiling
```

### 28.4 Compile times

- Use `cargo check` while editing; build only when you need to run.
- Disable dependency features you do not use.
- Split a large crate into a workspace so less is rebuilt per change.
- Cache builds in CI with `sccache`.

> ⚠️ **Pitfall:** premature optimization. A `clone()` that runs once at startup costs nothing that matters. Write clear code, then let a profiler tell you which 3% deserves attention.

---

## 29. The Ecosystem

> **In one sentence:** Rust's standard library is deliberately small, so knowing the handful of de facto standard crates is part of knowing the language.

### 29.1 The crates you are expected to recognize

| Job | Crates |
|:--|:--|
| Serialization | `serde`, `serde_json` |
| Async runtime | `tokio` |
| HTTP server | `axum` (built on `hyper` and `tower`) |
| HTTP client | `reqwest` |
| gRPC | `tonic` |
| Command-line parsing | `clap` |
| Error handling | `thiserror`, `anyhow` |
| Logging and tracing | `tracing` |
| Databases | `sqlx` (async, compile-time-checked SQL), `diesel` (ORM) |
| Data parallelism | `rayon` |
| Iterator extras | `itertools` |
| Regular expressions | `regex` |
| Dates and times | `chrono`, `time`, `jiff` |
| Randomness, IDs | `rand`, `uuid` |
| Concurrency primitives | `crossbeam`, `parking_lot`, `dashmap` |
| Testing | `proptest`, `criterion`, `insta`, `tempfile` |
| Interop | `pyo3` (Python), `wasm-bindgen` (WebAssembly), `bindgen` (C) |
| Embedded | `embedded-hal`, `embassy` |

### 29.2 Serde in thirty seconds

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize, PartialEq)]
struct User {
    name: String,
    age: u32,
    #[serde(default)]                   // absent in the input? use the default (an empty Vec)
    tags: Vec<String>,
}

fn main() -> Result<(), serde_json::Error> {
    let user: User = serde_json::from_str(r#"{ "name": "Ada", "age": 36 }"#)?;
    assert_eq!(user, User { name: "Ada".into(), age: 36, tags: vec![] });

    let json = serde_json::to_string(&user)?;
    assert_eq!(json, r#"{"name":"Ada","age":36,"tags":[]}"#);
    Ok(())
}
```

### 29.3 What a web service looks like

A minimal JSON endpoint with `axum`, `tokio`, and `serde`. Most Rust backend code is a larger version of this shape.

```rust
use axum::{extract::Path, routing::get, Json, Router};
use serde::Serialize;

#[derive(Serialize)]
struct User {
    id: u32,
    name: String,
}

async fn get_user(Path(id): Path<u32>) -> Json<User> {      // the URL segment is parsed into a u32
    Json(User { id, name: "Ada".to_string() })
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let app = Router::new().route("/users/{id}", get(get_user));
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await?;
    axum::serve(listener, app).await?;
    Ok(())
}
```

### 29.4 Choosing a dependency

Every dependency is code you ship and must trust. Before adding one, check:

- [ ] Is it widely used and recently released? (crates.io download counts and release dates)
- [ ] Is it documented? (docs.rs)
- [ ] Is it maintained? (recent commits, issues being answered)
- [ ] Is the license compatible with your project?
- [ ] How many transitive dependencies does it pull in? (`cargo tree`)
- [ ] Does `cargo audit` report known vulnerabilities?

---

# Part VIII: Getting Hired

## 30. Interview Question Bank

A typical Rust interview loop has four ingredients:

| Stage | What they probe | Where to prepare |
|:--|:--|:--|
| **Concepts** | Ownership, borrowing, lifetimes, traits, error handling, smart pointers | The 🎯 boxes in Chapters 9–19 |
| **"Will it compile?"** | Whether you can think like the borrow checker | 30.1 below |
| **Live coding** | A small program or data structure, written idiomatically | 30.3 below |
| **Concurrency and design** | Threads vs async, shared state, how you structured a past project | Chapters 21–22 and your own projects |

### 30.1 Will it compile?

Decide before you open each answer. Then paste the code into the [Rust Playground](https://play.rust-lang.org/) and check.

**Puzzle 1**

```rust
fn main() {
    let names = vec![String::from("a"), String::from("b")];
    for n in names {
        println!("{n}");
    }
    println!("{}", names.len());
}
```

<details>
<summary><b>Answer</b></summary>

**No: E0382, borrow of moved value.** `for n in names` calls `names.into_iter()`, which takes ownership of the vector. Iterate by reference instead: `for n in &names`.

</details>

**Puzzle 2**

```rust
fn main() {
    let mut s = String::from("a");
    let r1 = &mut s;
    r1.push('b');
    let r2 = &mut s;
    r2.push('c');
    println!("{s}");
}
```

<details>
<summary><b>Answer</b></summary>

**Yes. It prints `abc`.** Two `&mut` borrows exist in the source, but never at the same time: `r1` is not used after `r1.push('b')`, so its borrow has ended before `r2` is created (non-lexical lifetimes).

</details>

**Puzzle 3**

```rust
fn first_word(text: &str) -> &str {
    let lower = text.to_lowercase();
    lower.split(' ').next().unwrap_or("")
}
```

<details>
<summary><b>Answer</b></summary>

**No: E0515, cannot return a value referencing a local variable.** `lower` is a new `String` owned by the function and dropped when it returns, so a slice of it would dangle. Either return an owned `String`, or slice the original `text`, which outlives the call.

</details>

**Puzzle 4**

```rust
fn main() {
    let mut count = 0;
    let mut bump = || count += 1;
    bump();
    println!("{count}");
    bump();
}
```

<details>
<summary><b>Answer</b></summary>

**No: E0502.** The closure holds a mutable borrow of `count` for as long as the closure is alive, and it is used again on the last line. `println!` needs a shared borrow in between. Move the `println!` after the final `bump()` and it compiles.

</details>

**Puzzle 5**

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let data = Arc::new(Mutex::new(vec![1, 2, 3]));
    let handle = thread::spawn(|| {
        data.lock().unwrap().push(4);
    });
    handle.join().unwrap();
}
```

<details>
<summary><b>Answer</b></summary>

**No: E0373, the closure may outlive the current function but borrows `data`.** `thread::spawn` requires a `'static` closure. Add `move` so the closure owns the `Arc`. If `main` also needs `data` afterwards, call `Arc::clone(&data)` first and move the clone.

</details>

**Puzzle 6**

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    for x in &v {
        if *x == 2 {
            v.push(4);
        }
    }
}
```

<details>
<summary><b>Answer</b></summary>

**No: E0502.** The loop holds a shared borrow of `v` for its whole duration, and `push` needs an exclusive one. This is iterator invalidation, caught at compile time. Decide what to add first, then add it after the loop, or use `retain` / an index-based loop.

</details>

**Puzzle 7: what does it print?**

```rust
struct Loud(&'static str);

impl Drop for Loud {
    fn drop(&mut self) { print!("{} ", self.0); }
}

fn main() {
    let _a = Loud("a");
    let _ = Loud("b");
    let _c = Loud("c");
    print!("end ");
}
```

<details>
<summary><b>Answer</b></summary>

**`b end c a`**. `let _ = …` does not bind the value, so `Loud("b")` is dropped immediately. `_a` and `_c` are real bindings and are dropped at the end of `main` in reverse order of declaration.

</details>

**Puzzle 8: what does it print?**

```rust
fn main() {
    let x: u8 = 255;
    let y = x.wrapping_add(1);
    let z = x as i8;
    println!("{y} {z}");
}
```

<details>
<summary><b>Answer</b></summary>

**`0 -1`**. `wrapping_add` wraps 256 around to 0. `as i8` keeps the same eight bits (`1111_1111`), which in two's complement is −1.

</details>

### 30.2 Rapid-fire review

Cover the right column and answer each in one or two sentences.

| Question | Short answer |
|:--|:--|
| Does Rust have a garbage collector? | No. Values are dropped deterministically when their owner goes out of scope (RAII) |
| Why is `String` not `Copy`? | It owns a heap buffer. A bitwise copy would create two owners and a double free |
| `const` vs `static`? | `const` is inlined at each use and has no address. `static` is one location in memory for the whole program |
| What is shadowing? | Declaring a new variable with an existing name. It may have a different type |
| `&T` vs `Box<T>`? | `&T` borrows a value owned elsewhere. `Box<T>` owns a heap allocation |
| What is a zero-cost abstraction? | A high-level construct that compiles to code as efficient as the hand-written low-level version |
| What is monomorphization? | Generating a specialized copy of generic code for each concrete type used |
| `impl Trait` vs `dyn Trait`? | Static dispatch with one hidden concrete type, versus runtime dispatch through a vtable |
| What does `T: 'static` mean? | `T` contains no references that could expire. It does not mean "lives forever" |
| What is `Sized`? | A marker for types whose size is known at compile time. `str`, `[T]`, and `dyn Trait` are not `Sized` |
| What is a zero-sized type? | A type occupying no memory, such as `()` or a unit struct. It exists only for the type system |
| What is `PhantomData<T>` for? | Telling the compiler a type logically uses `T` without storing one. Used for typestate and unsafe wrappers |
| What is the turbofish? | The `::<T>` syntax for supplying generic arguments explicitly, as in `collect::<Vec<_>>()` |
| What do `Option::take` and `mem::replace` do? | Move a value out from behind a `&mut`, leaving `None` or a replacement in its place |
| Give an example of an RAII guard. | `MutexGuard`: holding it means holding the lock, and dropping it unlocks |
| Unwinding vs aborting on panic? | Unwinding runs destructors up the stack and ends the thread. Aborting kills the process immediately |
| What are editions? | Opt-in language revisions per crate that permit small breaking changes while all editions remain interoperable |
| How do async tasks share state? | `Arc<Mutex<T>>` (or `RwLock`), or channels that pass ownership between tasks |
| Why can't `Rc` cross threads? | Its reference count is not atomic, so `Rc` is not `Send` |
| What is the newtype pattern for? | Type safety (`UserId` vs `OrderId`), enforcing invariants, and working around the orphan rule |

### 30.3 Live coding

Tasks that appear again and again, with the chapter that gives you the tools:

| Task | Key tools |
|:--|:--|
| Word-frequency counter | `HashMap` entry API ([Ch 16](#16-collections)) |
| Reverse a string, check a palindrome or anagram | `chars()`, `rev()`, sorting, byte vs char awareness ([Ch 11](#11-strings)) |
| Two-sum, deduplicate, group by key | `HashMap`, `HashSet` ([Ch 16](#16-collections)) |
| Parse a small text format into typed data | Enums, `match`, `Result`, `?` ([Ch 14](#14-enums-and-pattern-matching), [15](#15-error-handling)) |
| Implement an iterator (Fibonacci, chunks, a tree walk) | `impl Iterator` ([Ch 18](#18-closures-and-iterators)) |
| Stack, queue, or singly linked list | `Option<Box<Node>>`, `take()` (below) |
| Thread-safe counter, bank account, or cache | `Arc<Mutex<T>>`, atomics ([Ch 21](#21-threads-and-shared-state)) |
| Worker pool or pipeline | Channels, `thread::scope` ([Ch 21](#21-threads-and-shared-state)) |
| "Make this code compile" | Borrow-checker fixes ([Ch 10](#10-borrowing-and-references)) |

**The linked list** is the classic Rust interview exercise because it forces you to handle ownership of heap nodes by hand. Learn this one thoroughly:

```rust
struct Node<T> {
    value: T,
    next: Option<Box<Node<T>>>,             // each node owns the next one
}

pub struct Stack<T> {
    head: Option<Box<Node<T>>>,
    len: usize,
}

impl<T> Stack<T> {
    pub fn new() -> Self {
        Stack { head: None, len: 0 }
    }

    pub fn push(&mut self, value: T) {
        let old_head = self.head.take();                // move the head out, leaving None
        self.head = Some(Box::new(Node { value, next: old_head }));
        self.len += 1;
    }

    pub fn pop(&mut self) -> Option<T> {
        self.head.take().map(|node| {
            self.head = node.next;
            self.len -= 1;
            node.value
        })
    }

    pub fn peek(&self) -> Option<&T> {
        self.head.as_ref().map(|node| &node.value)      // borrow, do not move
    }

    pub fn reverse(&mut self) {
        let mut previous = None;
        let mut current = self.head.take();
        while let Some(mut node) = current {
            current = node.next.take();                 // detach the rest of the list
            node.next = previous;                       // point this node backwards
            previous = Some(node);
        }
        self.head = previous;
    }
}

fn main() {
    let mut stack = Stack::new();
    stack.push(1);
    stack.push(2);
    stack.push(3);
    assert_eq!(stack.peek(), Some(&3));

    stack.reverse();
    assert_eq!(stack.pop(), Some(1));
    assert_eq!(stack.pop(), Some(2));
    assert_eq!(stack.len, 1);
}
```

The three moves that make it work: **`Option<Box<Node>>`** for "a node or nothing", **`take()`** to move a value out from behind `&mut self`, and **`as_ref()`** to look inside an `Option` without consuming it.

### 30.4 How to answer well

- **Narrate ownership.** Say out loud who owns each value and why a parameter is `&T`, `&mut T`, or `T`. That is what the interviewer is listening for.
- **Name the cost.** When you write `.clone()`, `Box`, `Arc`, or `dyn`, say what it costs and why it is acceptable here.
- **Handle errors properly.** Return `Result`, use `?`, and explain any `unwrap()` you leave in.
- **Mention the edges.** Empty input, overflow, non-ASCII text, a poisoned lock.
- **Use the compiler.** Reading an error message carefully and fixing it calmly is a skill they want to see.
- **Be honest.** "I'd check the docs for the exact method name" is a fine answer. Guessing confidently is not.

---

## 31. Projects, Study Plan, and Resources

### 31.1 Build these, in this order

Reading makes Rust familiar. Only building makes it stick.

| # | Project | What it proves | Typical crates |
|:-:|:--|:--|:--|
| 1 | **A CLI tool**: a `grep` clone, a duplicate-file finder, or a to-do manager | Ownership, strings, error handling, iterators, tests | `clap`, `anyhow` |
| 2 | **A parser or interpreter**: JSON, a calculator, or a tiny language | Enums, pattern matching, recursion, `Box`, lifetimes | none |
| 3 | **A concurrent tool**: a parallel log analyzer or a link checker | Threads, channels, `Arc<Mutex<T>>`, Rayon | `rayon`, `crossbeam` |
| 4 | **An async service**: a chat server, a URL shortener API, or a mini key-value store | Tokio, HTTP, serialization, a database, structured logging | `tokio`, `axum`, `serde`, `sqlx`, `tracing` |
| 5 | **A contribution** to an open-source Rust project | Reading real code, code review, CI | — |

**What makes a portfolio project credible:**

- [ ] A README that says what it does, why, and how to run it
- [ ] Unit and integration tests
- [ ] `cargo fmt` and `cargo clippy` clean
- [ ] No `unwrap()` outside tests without a stated reason
- [ ] CI running format, lint, and tests on every push
- [ ] At least one design decision you can defend in depth: why this data structure, why threads rather than async, how errors flow

### 31.2 An eight-week plan

Assumes roughly 10–15 hours a week. Compress or stretch as needed.

| Week | Read | Build |
|:-:|:--|:--|
| 1 | Chapters 1–8 | Install the toolchain. Start Rustlings. Write tiny programs: temperature converter, FizzBuzz, a guessing game |
| 2 | Chapters 9–12 | Finish Rustlings. Deliberately trigger and fix E0382, E0499, E0502, E0597 |
| 3 | Chapters 13–16 | Project 1 (CLI tool) |
| 4 | Chapters 17–18 | Project 2 (parser). Refactor Project 1 with traits and iterator chains |
| 5 | Chapters 19–21 | Project 3 (concurrent tool) |
| 6 | Chapters 22–24 | Project 4 (async service) with tests and CI |
| 7 | Chapters 25–29 | Polish: documentation, Clippy, a benchmark, profile one hot path |
| 8 | Chapter 30, appendices | Mock interviews. Answer every 🎯 aloud. Re-solve the puzzles and the linked list from memory |

### 31.3 Resources

| Resource | Use it for |
|:--|:--|
| [The Rust Programming Language](https://doc.rust-lang.org/book/) ("the Book") | The official, complete introduction |
| [Rustlings](https://github.com/rust-lang/rustlings) | Small exercises that build compiler-error fluency |
| [Rust by Example](https://doc.rust-lang.org/rust-by-example/) | Runnable examples for every feature |
| [Standard library documentation](https://doc.rust-lang.org/std/) | The reference you will have open all day |
| [The Cargo Book](https://doc.rust-lang.org/cargo/) | Everything about manifests, features, and workspaces |
| [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) | How idiomatic libraries are designed |
| [Tokio tutorial](https://tokio.rs/tokio/tutorial) | Async Rust in practice |
| [Rust Atomics and Locks](https://marabos.nl/atomics/) | Concurrency in depth |
| [The Rust Performance Book](https://nnethercote.github.io/perf-book/) | Practical optimization techniques |
| [Learn Rust With Entirely Too Many Linked Lists](https://rust-unofficial.github.io/too-many-lists/) | Ownership through the hardest simple data structure |
| [The Rustonomicon](https://doc.rust-lang.org/nomicon/) | Unsafe Rust, when you need it |
| [Rust Playground](https://play.rust-lang.org/) | Run snippets in the browser |

Two books worth owning once you are past the basics: *Programming Rust* (Blandy, Orendorff, Tindall) and *Rust for Rustaceans* (Gjengset).

### 31.4 You are job-ready when you can…

- [ ] Explain ownership, borrowing, and lifetimes while drawing the stack and heap
- [ ] Read E0382, E0499, E0502, and E0597 and fix them without searching
- [ ] Model a domain with structs and enums so that invalid states cannot be built
- [ ] Design error types and propagate errors with `?`
- [ ] Choose between `Box`, `Rc`, `Arc`, `RefCell`, and `Mutex`, and justify the choice
- [ ] Explain static versus dynamic dispatch and what each costs
- [ ] Write iterator chains fluently and implement `Iterator` for your own type
- [ ] Write correct multi-threaded code and explain `Send` and `Sync`
- [ ] Build an async service with Tokio without blocking the runtime
- [ ] Structure a crate with modules, tests, documentation, and CI
- [ ] Talk for twenty minutes about a project you built

---

# Appendices

## Appendix A: Compiler Error Decoder

Run `rustc --explain E0502` for the full explanation of any code.

| Code | The compiler says | What it means | Usual fix |
|:--|:--|:--|:--|
| E0382 | borrow of moved value | Used after ownership moved away | Borrow with `&`, or clone |
| E0499 | cannot borrow as mutable more than once | Two `&mut` alive together | Shorten the first borrow; split the data |
| E0502 | cannot borrow as mutable because it is also borrowed as immutable | Writing while a reader is alive | Finish reading first; copy the value out |
| E0505 | cannot move out because it is borrowed | Moved while a reference exists | Stop using the reference first |
| E0506 | cannot assign because it is borrowed | Overwriting while a reference exists | Same as above |
| E0507 | cannot move out of a borrow or index | Taking ownership through a reference | `.clone()`, `mem::take`, `Option::take` |
| E0515 | cannot return reference to local variable | The data dies with the function | Return the owned value |
| E0597 | does not live long enough | The owner is dropped before the reference | Move the owner to an outer scope |
| E0716 | temporary value dropped while borrowed | Reference to a temporary | Bind the temporary with `let` first |
| E0106 | missing lifetime specifier | The signature is ambiguous about borrows | Add `<'a>`, or return an owned type |
| E0373 | closure may outlive the current function | A thread or task closure borrows a local | Add `move` |
| E0384 | cannot assign twice to immutable variable | Missing `mut` | `let mut` |
| E0596 | cannot borrow as mutable | Binding or reference is not mutable | `let mut`, or take `&mut` |
| E0308 | mismatched types | Expected one type, found another | Convert, or look for a stray `;` |
| E0277 | trait bound not satisfied | The type lacks a required trait | Derive or implement it; add a bound |
| E0599 | no method found | Method missing, or its trait is not in scope | `use` the trait; check the type |
| E0425, E0433 | cannot find value / failed to resolve | Name not in scope | Add a `use`; check the spelling |
| E0004 | non-exhaustive patterns | A `match` misses a case | Handle the missing variant |
| E0072 | recursive type has infinite size | A type contains itself directly | Wrap the recursive field in `Box` |
| E0038 | trait is not dyn compatible | The trait cannot be a trait object | Remove generic methods or `Self` returns |

## Appendix B: Conversion Cheat Sheet

| From | To | How |
|:--|:--|:--|
| `&str` | `String` | `s.to_string()`, `String::from(s)` |
| `String` | `&str` | `&s`, `s.as_str()` |
| `&str` | a number | `s.parse::<i32>()` → `Result` |
| a number | `String` | `n.to_string()` |
| `String` | `Vec<u8>` | `s.into_bytes()` |
| `&str` | `&[u8]` | `s.as_bytes()` |
| `Vec<u8>` | `String` | `String::from_utf8(v)` → `Result` |
| `&[u8]` | `&str` | `std::str::from_utf8(b)` → `Result` |
| `char` | `String` | `c.to_string()` |
| `char` | `u32` | `c as u32` |
| `u8` | `char` | `char::from(b)` |
| `Vec<T>` | `&[T]` | `&v` |
| `&[T]` | `Vec<T>` | `s.to_vec()` |
| `[T; N]` | `Vec<T>` | `Vec::from(a)` |
| `Vec<T>` | `[T; N]` | `<[T; N]>::try_from(v)` → `Result` |
| `Option<T>` | `Result<T, E>` | `opt.ok_or(err)` |
| `Result<T, E>` | `Option<T>` | `res.ok()` |
| `&Option<T>` | `Option<&T>` | `opt.as_ref()` |
| `Option<String>` | `Option<&str>` | `opt.as_deref()` |
| `Option<&T>` | `Option<T>` | `opt.copied()` or `opt.cloned()` |
| `i32` | `i64` | `i64::from(x)` |
| `i64` | `i32` | `i32::try_from(x)` → `Result` |
| integer | float | `f64::from(x)` when lossless, otherwise `x as f64` |
| float | integer | `x as i32` (truncates and saturates) |
| `&str` | `PathBuf` | `PathBuf::from(s)` |
| an iterator | a collection | `.collect::<Vec<_>>()` |

## Appendix C: Cargo Commands

| Command | Purpose |
|:--|:--|
| `cargo new name` | Create a new project |
| `cargo check` | Type-check quickly, no binary |
| `cargo build` / `cargo build --release` | Compile (debug / optimized) |
| `cargo run -- arg1 arg2` | Build and run, passing arguments to your program |
| `cargo test` / `cargo test name` | Run all tests / matching tests |
| `cargo bench` | Run benchmarks |
| `cargo fmt` | Format the code |
| `cargo clippy` | Lint the code |
| `cargo doc --open` | Build and open documentation |
| `cargo add name` / `cargo remove name` | Add or remove a dependency |
| `cargo update` | Update `Cargo.lock` within allowed ranges |
| `cargo tree` | Show the dependency tree |
| `cargo clean` | Delete the `target/` directory |
| `cargo install tool` | Install a binary crate |
| `rustup update` | Update the Rust toolchain |
| `rustc --explain E0502` | Explain a compiler error code |

## Appendix D: Glossary

| Term | Meaning |
|:--|:--|
| **Borrow** | Temporary access to a value through a reference, without owning it |
| **Borrow checker** | The compiler pass that enforces the ownership and borrowing rules |
| **Crate** | A compilation unit: one library or one executable |
| **Deref coercion** | Automatic conversion of `&Box<T>` to `&T`, `&String` to `&str`, and so on |
| **Drop** | The moment a value is destroyed and its resources released |
| **Dynamic dispatch** | Choosing a method at runtime through a vtable (`dyn Trait`) |
| **Edition** | An opt-in revision of the language (2015, 2018, 2021, 2024) |
| **Fat pointer** | A two-word pointer: address plus a length or vtable |
| **Future** | A value representing an asynchronous computation that may not be complete |
| **Interior mutability** | Mutating through a shared reference using `Cell`, `RefCell`, `Mutex`, or atomics |
| **Lifetime** | The region of code in which a reference is valid |
| **Monomorphization** | Compiling generic code into specialized copies for each concrete type |
| **Move** | Transferring ownership; the source can no longer be used |
| **Niche** | An unused bit pattern the compiler repurposes, as with `None` in `Option<&T>` |
| **NLL** | Non-lexical lifetimes: a borrow ends at its last use, not at the end of the block |
| **Orphan rule** | A trait impl must be in the crate that defines the trait or the type |
| **Panic** | An unrecoverable error that unwinds or aborts the current thread |
| **RAII** | Tying a resource's release to a value going out of scope |
| **Runtime (async)** | The library that polls futures and provides timers and async I/O, such as Tokio |
| **Slice** | A borrowed view of a contiguous sequence: `&[T]` or `&str` |
| **Soundness** | The property that safe code cannot cause undefined behavior |
| **Static dispatch** | Choosing a method at compile time through generics |
| **Trait** | A set of methods a type can implement; Rust's interface mechanism |
| **Trait object** | A value used through `dyn Trait`, with its concrete type erased |
| **Turbofish** | The `::<T>` syntax for explicit generic arguments |
| **Undefined behavior** | Code whose effect the language does not define. Impossible in safe Rust |
| **Vtable** | A table of function pointers used for dynamic dispatch |
| **Zero-sized type** | A type that occupies no memory at runtime |

## Appendix E: What This Guide Skips on Purpose

These are real parts of Rust, but they rarely decide whether you get hired or can contribute to a typical codebase. Learn each one when a job puts it in front of you.

| Topic | Pick it up when… |
|:--|:--|
| Writing procedural macros (`syn`, `quote`) | You maintain a library that needs a custom derive |
| Generic associated types, higher-ranked trait bounds (`for<'a>`), variance | You write advanced generic libraries |
| Hand-written futures, `Pin` projection, building an executor | You work on async infrastructure |
| `no_std`, custom allocators, embedded HALs | You move into embedded or kernel work |
| SIMD and inline assembly | A profiler points at a numeric hot loop |
| `MaybeUninit`, pointer provenance, unions | You write serious `unsafe` code. Read the Rustonomicon first |
| Nightly-only features | A project explicitly depends on them |
| Type-level programming tricks | Almost never in application code |

---

<div align="center">

**Now close this document and open your editor. `cargo new` something.** 🦀

</div>