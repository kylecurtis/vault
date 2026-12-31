# CHIP-8 in C++: From Zero to Emulator Engineer

> [!info]
> Generated with Claude Fable 5.2 (Extra)
> 
> This is a complete course in one file. It starts with what a bit is and ends with a tested, sanitised and fuzzed CHIP-8 and SUPER-CHIP interpreter written in modern C++, with a windowed frontend, sound, a disassembler, a test suite, and the vocabulary to discuss all of it like a professional.

<br/>

Every C++ listing and build file comes from a working project. That project compiles without warnings under GCC and Clang with strict flags, passes its unit tests under AddressSanitizer and UndefinedBehaviorSanitizer, survives tens of thousands of randomly generated ROMs, and passes the community test ROMs described later in the document.

Type the code as you read. The understanding comes from typing, compiling and debugging. Reading alone will not get you there.

## What You Will Build

| Piece | What it is | Why it matters |
| --- | --- | --- |
| Core library | The CHIP-8 machine itself, with no dependencies beyond the C++ standard library | Portable, testable, reusable in any frontend |
| Disassembler | Turns two bytes into readable text such as `DRW  V1, V2, 5` | Your main debugging instrument |
| Headless runner | Runs a ROM in the terminal and prints the screen as text | Proves the core works before any graphics code exists |
| ROM writer | Converts annotated hex text into a binary ROM | Lets you write programs for your own machine |
| Unit tests | Dozens of small programs with known results | Catches the subtle bugs that games hide |
| SDL3 frontend | Window, keyboard, sound and frame timing | Turns the core into something you can play |
| Quirk profiles | Switchable behaviour for COSMAC VIP, SUPER-CHIP and XO-CHIP programs | The difference between "runs some games" and "runs the library" |
| SUPER-CHIP extension | High resolution, scrolling, large sprites, large font | Your first taste of extending a machine without breaking it |

The path runs from foundations, to the machine's specification, to the core, to tools and tests, to the frontend, and then into advanced territory: compatibility, debugging method, engineering practice, extensions, performance, and where to go afterwards.

### Conventions

| Notation | Meaning |
| --- | --- |
| `0x2A` | A hexadecimal number. Addresses and opcodes are always written this way |
| `0b1010` | A binary number |
| `V0` to `VF` | The sixteen data registers |
| `X`, `Y` | A register number taken from an instruction, so `VX` means "the register this instruction names" |
| `N`, `NN`, `NNN` | A 4-bit, 8-bit or 12-bit number taken from an instruction |
| `8XY4` | An instruction pattern: fixed hex digits plus the placeholders above |
| ROM | A file containing a CHIP-8 program |

## What CHIP-8 Is

### A Virtual Machine From the 1970s

In 1977 RCA sold a hobby computer called the COSMAC VIP. It had an RCA 1802 processor, 2 KB of memory (expandable to 4 KB), a sixteen-key hexadecimal keypad, a one-tone speaker, a cassette interface, and a video chip that could show a 64×32 grid of black and white blocks on a television.

Writing games for it in 1802 machine code was slow and painful. Joseph Weisbecker, the engineer behind the machine, wrote a 512-byte program that made the job easier. That program read a much simpler, invented instruction set from memory and carried out each instruction by running the right 1802 routine. He called the invented language CHIP-8.

The important point is that CHIP-8 was never a physical chip. It is a specification for an imaginary computer: sixteen registers, a timer or two, a tiny screen, and about three dozen instructions. Any real computer can pretend to be that imaginary one by running a suitable program. Because of that, CHIP-8 games spread to other hobby machines of the era, each with its own interpreter.

The idea came back twice. Around 1990, interpreters appeared for HP-48 graphing calculators: CHIP-48, and then SUPER-CHIP, which added a 128×64 mode and scrolling. In 2014 John Earnest released Octo, a modern assembler and development environment, along with an extension called XO-CHIP that adds colour, more memory and better sound. People still write new CHIP-8 games every year.

Those three eras matter to you as an engineer, because each one behaved slightly differently, and programs written in one era can break under the rules of another. Handling that is a large part of doing this well.

### Emulator, Interpreter, Virtual Machine

These three words get mixed up. Here is how to keep them apart.

| Term | Meaning | Example |
| --- | --- | --- |
| Virtual machine | A computer defined by a specification instead of by hardware | CHIP-8, the Java VM, WebAssembly |
| Interpreter | A program that reads instructions for some machine one at a time and carries them out | What you are about to write |
| Emulator | A program that reproduces the behaviour of a physical machine | A Game Boy emulator |

Strictly, a CHIP-8 "emulator" is an interpreter for a virtual machine. Everyone calls it an emulator anyway, and so will this document, because the techniques are the same ones used to emulate real hardware.

There are two ways to reproduce an old system. High-level emulation reimplements the behaviour ("the draw instruction XORs a sprite onto the screen"). Low-level emulation reproduces the hardware underneath, here the 1802 processor running Weisbecker's original interpreter byte for byte. Almost every CHIP-8 emulator is high-level. Low-level emulation is slower and far more work, but it gets timing and odd corner cases right for free.

### Why It Is the Standard First Emulator

CHIP-8 is small enough to finish and complete enough to teach the real thing.

- **It has the whole shape of a computer.** Memory, registers, a program counter, a stack, timers, video, input and sound are all present, each in its simplest possible form.
- **The instruction set is tiny.** There are 35 instructions, every one exactly two bytes long.
- **Nothing is hidden.** There are no interrupts, no memory banking, no pixel-level video timing.
- **The hard lessons still appear.** Byte order, integer overflow, flag handling, timing, and undocumented behaviour all show up, in forms small enough to hold in your head.

Everything you learn here carries over directly to the Intel 8080, the Game Boy, the NES and beyond. Those machines have more instructions and more hardware, but the same structure.

## How Computers Work

This section builds the mental model that the rest of the document relies on. If you already know binary, bitwise operations and what a program counter is, skim it and move on.

### Bits, Bytes and Nibbles

A **bit** is one binary digit: 0 or 1. Computers use bits because a wire carrying "voltage" or "no voltage" is cheap and reliable.

One bit cannot say much, so bits are grouped.

| Group | Size | Distinct values | Range as an unsigned number |
| --- | --- | --- | --- |
| Bit | 1 bit | 2 | 0 to 1 |
| Nibble | 4 bits | 16 | 0 to 15 |
| Byte | 8 bits | 256 | 0 to 255 |
| 16-bit word | 16 bits | 65,536 | 0 to 65,535 |

The number of values doubles with every bit added, so *n* bits give 2ⁿ values. CHIP-8 uses exactly these sizes: registers are bytes, instructions are 16-bit words, and instructions are built from four nibbles.

Bits within a byte are numbered from the right, starting at 0. Bit 0 is the **least significant bit** (LSB) and is worth 1. Bit 7 is the **most significant bit** (MSB) and is worth 128.

```text
bit number    7    6    5    4    3    2    1    0
worth       128   64   32   16    8    4    2    1
example       1    1    0    1    0    1    0    1    = 128 + 64 + 16 + 4 + 1 = 213
```

### Binary and Hexadecimal

Binary is what the machine stores. It is also long and hard to read. **Hexadecimal** (base 16) fixes that. One hexadecimal digit stands for exactly four bits, so a byte is always two hex digits and a 16-bit word is always four.

| Decimal | Binary | Hex | | Decimal | Binary | Hex |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | `0000` | `0` | | 8 | `1000` | `8` |
| 1 | `0001` | `1` | | 9 | `1001` | `9` |
| 2 | `0010` | `2` | | 10 | `1010` | `A` |
| 3 | `0011` | `3` | | 11 | `1011` | `B` |
| 4 | `0100` | `4` | | 12 | `1100` | `C` |
| 5 | `0101` | `5` | | 13 | `1101` | `D` |
| 6 | `0110` | `6` | | 14 | `1110` | `E` |
| 7 | `0111` | `7` | | 15 | `1111` | `F` |

To convert binary to hex, split the bits into groups of four from the right and translate each group. `1101 0101` becomes `D` and `5`, so the byte is `0xD5`. To go back, expand each hex digit into its four bits.

C++ lets you write the same number in any of the three bases.

```cpp
constexpr int decimal = 213;
constexpr int hexadecimal = 0xD5;
constexpr int binary = 0b1101'0101;

static_assert(decimal == hexadecimal && hexadecimal == binary);
```

The prefix `0x` marks hexadecimal and `0b` marks binary. The apostrophe is a digit separator that the compiler ignores, there purely to help your eyes. `static_assert` checks a condition while compiling, so this snippet proves that all three spellings are the same number.

You will read and write hex constantly from here on. It becomes natural within a day.

### Fixed-Width Integers and Wraparound

A byte holds 0 to 255. If a byte holds 250 and you add 10, the true answer, 260, does not fit. The hardware keeps the low eight bits and discards the rest, which leaves 4. Going the other way, 3 minus 5 wraps around to 254.

```cpp
std::uint8_t counter = 250;
counter += 10;

std::uint8_t lives = 3;
lives -= 5;
```

After this code runs, `counter` is 4 and `lives` is 254. This is **modular arithmetic**: every result is taken modulo 256, the way a clock takes hours modulo 12. It is well defined for unsigned types in C++, and CHIP-8 programs rely on it. A game that adds 1 to a position forever expects it to wrap.

The bit that fell off the top during an addition is called the **carry**. When a subtraction would go below zero, the machine "borrows" from an imaginary higher digit, and that event is called a **borrow**. Processors record both so that programs can react to them. CHIP-8 does this too, as you will see.

### Bitwise Operations

Bitwise operators treat a number as a row of separate bits and work on each column independently.

| A | B | A AND B | A OR B | A XOR B |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

| Operator | C++ | Use |
| --- | --- | --- |
| AND | `a & b` | Keep only chosen bits, or test whether a bit is set |
| OR | `a \| b` | Set bits, or combine separate pieces into one value |
| XOR | `a ^ b` | Flip bits. XOR with the same value twice restores the original |
| NOT | `~a` | Flip every bit |
| Shift left | `a << n` | Move bits toward the MSB by *n* places, filling with zeros |
| Shift right | `a >> n` | Move bits toward the LSB by *n* places, filling with zeros |

```cpp
constexpr std::uint8_t a = 0b1100'1010;
constexpr std::uint8_t b = 0b1010'0110;

static_assert((a & b) == 0b1000'0010);
static_assert((a | b) == 0b1110'1110);
static_assert((a ^ b) == 0b0110'1100);
static_assert((a >> 2) == 0b0011'0010);
static_assert((a << 2) == 0b11'0010'1000);
```

Read each assertion column by column against the truth table. The last two lines show the shifts. Shifting right by two drops the lowest two bits. Shifting left by two pushes two bits past the top of the byte, and the result has ten bits. That last line hides an important C++ rule that gets its own section later: arithmetic on small types is carried out in a wider type.

Shifting left by one multiplies by two. Shifting right by one divides by two and throws away the remainder.

### Masks and Fields

A **mask** is a constant used with AND to keep some bits and clear the rest. A **field** is a group of adjacent bits inside a larger value that has its own meaning. Extracting a field takes two steps: mask off everything else, then shift the field down to the bottom.

Every CHIP-8 instruction is a 16-bit word made of four nibbles, and those nibbles are fields.

```cpp
constexpr std::uint16_t opcode = 0xD125;

static_assert(((opcode & 0xF000) >> 12) == 0xD);
static_assert(((opcode & 0x0F00) >> 8) == 0x1);
static_assert(((opcode & 0x00F0) >> 4) == 0x2);
static_assert((opcode & 0x000F) == 0x5);
static_assert((opcode & 0x00FF) == 0x25);
static_assert((opcode & 0x0FFF) == 0x125);
```

`0xF000` in binary is `1111 0000 0000 0000`, so it keeps the top nibble. Shifting right by 12 moves that nibble to the bottom, giving `0xD`. The same pattern extracts the second and third nibbles. The last three masks keep the lowest 4, 8 and 12 bits, which need no shift because they already sit at the bottom.

This pattern is the heart of instruction decoding. For the opcode `0xD125`, the fields say: instruction family D (draw), register 1, register 2, height 5.

### Byte Order

Memory is a row of bytes, but an instruction is 16 bits. A 16-bit value therefore occupies two neighbouring bytes, and someone has to decide which half goes first.

| Order | Rule | Used by |
| --- | --- | --- |
| Big-endian | Most significant byte at the lower address | CHIP-8 instructions, network protocols |
| Little-endian | Least significant byte at the lower address | x86, ARM in normal use, most file formats |

CHIP-8 stores instructions **big-endian**. If the bytes `0xA2` and `0xF0` sit at addresses `0x200` and `0x201`, the instruction is `0xA2F0`.

```cpp
constexpr std::uint8_t high = 0xA2;
constexpr std::uint8_t low = 0xF0;
constexpr auto opcode = static_cast<std::uint16_t>(high << 8 | low);

static_assert(opcode == 0xA2F0);
```

Shifting the first byte left by eight moves it into the upper half of a 16-bit value. OR then drops the second byte into the lower half. Because you assemble the value from individual bytes yourself, this code gives the same answer on every processor, whatever byte order the host uses. That is the correct way to handle byte order: never reinterpret raw memory as a wider type, always build values from bytes.

### Memory and Addresses

**Memory** is a long row of numbered boxes, each holding one byte. The number of a box is its **address**. Reading means "give me the byte in box 512". Writing means "put this byte in box 512".

Memory has no idea what its contents mean. The byte `0x60` might be half of an instruction, part of a picture, or a player's score. Meaning comes only from how the program uses it. That idea is called the **stored-program concept**: instructions and data live in the same memory, and a program can even overwrite its own instructions.

CHIP-8 has 4096 bytes of memory, addresses `0x000` to `0xFFF`. An address therefore needs exactly 12 bits, which is three hex digits, which is why so many CHIP-8 instructions carry a three-digit `NNN`.

In C++ the natural model is an array of 4096 bytes, with the address as the index.

### The Processor and Its Cycle

A processor is a simple machine that repeats three steps forever.

```text
        +-----------------------------------------------+
        |                                               |
        v                                               |
   +---------+        +----------+        +-----------+ |
   |  FETCH  | -----> |  DECODE  | -----> |  EXECUTE  |-+
   +---------+        +----------+        +-----------+
   read the next      work out which      change registers,
   instruction        instruction it      memory, the screen,
   from memory        is and what its     or where the next
   and advance        operands are        fetch will happen
```

A few small storage slots inside the processor make this work. They are called **registers**.

| Register | Job |
| --- | --- |
| Program counter (PC) | Holds the address of the next instruction to fetch |
| Data registers | Hold the numbers the program is working on |
| Index register | Holds a memory address for the program to read from or write to |
| Stack pointer (SP) | Tracks the top of the call stack |

Fetch reads the instruction at the address in PC and then advances PC past it. Since CHIP-8 instructions are two bytes, PC goes up by 2. Most instructions leave it there, so execution flows to the next instruction in memory. A **jump** writes a new address into PC, and the next fetch happens somewhere else. A **conditional skip** adds another 2 to PC when some test passes, stepping over one instruction. Those two mechanisms are all a machine needs to build loops and decisions.

### The Stack and Subroutines

A **subroutine** is a piece of code you can run from many places, returning each time to wherever you came from. A plain jump cannot do this, because it forgets where it started.

The solution is a **stack**: a pile of values where you can only add to the top (**push**) or remove from the top (**pop**). A **call** instruction pushes the current PC, which already points at the following instruction, and then jumps. A **return** instruction pops that saved address back into PC.

```text
PC      Instruction    What happens                          Stack afterwards
0x200   CALL 0x300     push 0x202, jump to 0x300             [0x202]
0x300   CALL 0x400     push 0x302, jump to 0x400             [0x202, 0x302]
0x400   RET            pop 0x302 into PC                     [0x202]
0x302   RET            pop 0x202 into PC                     []
0x202   ...            execution continues after the first call
```

Because the most recent call is always on top, subroutines can call other subroutines to any depth the stack has room for. Calling more deeply than that is a **stack overflow**. Returning when nothing was called is a **stack underflow**. Both are program bugs, and a robust emulator must detect them instead of corrupting itself.

### Flags

After some operations a program needs to know more than the result. Did the addition overflow? Did the subtraction go negative? Processors record such facts in single bits called **flags**.

CHIP-8 has no dedicated flag register. Instead it borrows the last data register, `VF`, and writes 1 or 0 into it after certain instructions.

| Operation | VF becomes 1 when | VF becomes 0 when |
| --- | --- | --- |
| Addition | The true sum exceeded 255 (carry) | It fit in a byte |
| Subtraction | No borrow was needed (first operand ≥ second) | A borrow was needed |
| Shift | The bit shifted out was 1 | The bit shifted out was 0 |
| Drawing | A lit pixel was turned off (collision) | No lit pixel was turned off |

Note the subtraction row. The flag is the opposite of "borrow happened", which surprises most people the first time.

Flags are how small machines do big arithmetic. To add two 16-bit numbers on an 8-bit machine, add the low bytes, then add the high bytes plus the carry from the first addition.

### Time: Clocks, Timers and Hertz

**Hertz** (Hz) means "times per second". A 60 Hz timer ticks 60 times each second, once every 16.67 milliseconds.

CHIP-8 has two notions of time, and keeping them separate is one of the most important design decisions in the whole project.

| Clock | Rate | Drives |
| --- | --- | --- |
| Instruction rate | Not specified. Roughly 500 to 1000 instructions per second on original hardware | How fast the program's logic runs |
| Timer rate | Exactly 60 Hz | The delay timer, the sound timer, and screen refresh |

A **timer** here is a byte that counts down by one at 60 Hz until it reaches zero and then stays there. Programs use the delay timer to pace themselves: set it to 60, do other work, and one second has passed when it reads zero.

The host computer runs billions of operations per second. If you execute CHIP-8 instructions as fast as you can, games finish before you see them. An emulator must therefore measure real time and deliberately hold itself to the right speed.

### Pixels, Framebuffers and Sprites

A screen is a grid of **pixels**. A **framebuffer** is the block of memory that holds the current state of every pixel. Something else, whether a video chip or your frontend, reads the framebuffer about 60 times a second and shows it.

CHIP-8's screen is 64 pixels wide and 32 tall, and each pixel is on or off. Position (0, 0) is the top-left corner. X grows to the right and Y grows downward.

A **sprite** is a small picture. In CHIP-8 a sprite is 8 pixels wide and 1 to 15 rows tall. Each row is one byte, and each bit of that byte is one pixel, with the most significant bit on the left.

```text
byte     binary       pixels
0xF0     11110000     ####....
0x90     10010000     #..#....
0x90     10010000     #..#....
0x90     10010000     #..#....
0xF0     11110000     ####....
```

CHIP-8 draws by **XOR**. Each sprite bit that is 1 flips the pixel underneath it. Each bit that is 0 leaves the pixel alone.

```cpp
std::uint8_t screen = 0b0011'1100;
const std::uint8_t sprite = 0b0000'1111;

const bool collision = (screen & sprite) != 0;
screen ^= sprite;
const std::uint8_t after_first_draw = screen;
screen ^= sprite;
const std::uint8_t after_second_draw = screen;
```

Before drawing, AND tells you whether the sprite overlaps anything already lit. Here it does, so `collision` is true. The first XOR produces `0011'0011`: the two pixels where both were lit went dark, and the two new pixels lit up. The second XOR with the same sprite restores the original row exactly.

That one mechanism gives a tiny machine three features for the price of one:

- **Drawing.** XOR a sprite onto empty space and it appears.
- **Erasing.** XOR the same sprite in the same place and it disappears, leaving the background as it was. Games move an object by drawing it once to erase and again at the new position.
- **Collision detection.** If any lit pixel was turned off, two things overlapped. The machine reports that in `VF`, and that is how a game knows the ball hit the paddle.

The price is flicker, because a moving object spends part of its time erased. That flicker is part of CHIP-8's character.

### Binary-Coded Decimal

To show a score of 234, a game needs the separate digits 2, 3 and 4, because it draws one digit sprite at a time. Splitting a number into decimal digits is called conversion to **binary-coded decimal** (BCD). CHIP-8 has one instruction that does it, and the arithmetic is nothing more than division and remainder.

```cpp
constexpr int value = 234;

static_assert(value / 100 == 2);
static_assert(value / 10 % 10 == 3);
static_assert(value % 10 == 4);
```

Integer division discards the remainder, so 234 / 100 is 2. Dividing by 10 gives 23, and the remainder of that after dividing by 10 is 3. The remainder of 234 after dividing by 10 is 4.

### Randomness

Computers are deterministic, so they cannot produce truly random numbers by calculation. A **pseudo-random number generator** (PRNG) is a formula that produces a long sequence of numbers that looks random. It starts from a number called the **seed**. The same seed always produces the same sequence.

That property is valuable. Seed from something unpredictable and every play session differs. Seed with a fixed number and every run is identical, which is exactly what you want for tests and for reproducing bugs.

### Sound Waves

A speaker makes sound by moving back and forth. Digital audio describes that movement as a list of numbers called **samples**, played at a fixed **sample rate** such as 48,000 per second.

The simplest tone is a **square wave**: the samples sit at a positive value for a while, then at a negative value for the same while, and repeat. How many times that pattern repeats per second is the **frequency**, heard as pitch. CHIP-8's sound is a single fixed tone that is either on or off, so a square wave is all you need.

## The C++ You Need

This is not a C++ course. It covers the specific parts of the language and library that this project leans on, with the reasons each one earns its place. The project uses C++23.

### Toolchain

| Tool | Version | Purpose |
| --- | --- | --- |
| C++ compiler | GCC 13 or newer, Clang 19 or newer, or an up-to-date Visual Studio 2022 | Turns source code into machine code |
| CMake | 3.24 or newer | Describes the build once and generates the right build files for your platform |
| Git | Any recent version | CMake uses it to download SDL3 and Catch2 for you |
| clang-format, clang-tidy | Optional | Automatic formatting and static analysis |

The version floor exists because the project uses `std::expected`, a C++23 library type. Older Clang releases cannot use the `std::expected` that ships with GNU's standard library, which is the usual pairing on Linux. Clang 19 and newer can.

### From Source to Program

It helps to know what the tools are doing when a build fails.

| Stage | Input | Output | Typical failure |
| --- | --- | --- | --- |
| Preprocess | A `.cpp` file | One large text with every `#include` pasted in | "File not found" |
| Compile | That text, called a translation unit | An object file of machine code with unresolved names | Syntax and type errors |
| Link | All object files plus libraries | An executable | "Undefined reference" |

A **header** (`.hpp`) declares what exists: types, function signatures, constants. A **source file** (`.cpp`) defines how functions work. Other files include the header to use those things without seeing their implementation. Each `.cpp` is compiled on its own, and the linker joins the results.

A **library** is a bundle of compiled code meant to be linked into other programs. In this project the emulator core is a library, and the windowed program, the terminal program and the tests are three separate executables that all link against it.

### Fixed-Width Types

The size of `int` depends on the platform. Emulation needs exact sizes, so use the types from `<cstdint>`.

| Type | Bits | Range | Used here for |
| --- | --- | --- | --- |
| `std::uint8_t` | 8 | 0 to 255 | Memory bytes, registers, timers, pixels |
| `std::uint16_t` | 16 | 0 to 65,535 | Opcodes, the program counter, the index register, stack entries |
| `std::uint32_t` | 32 | 0 to about 4.29 billion | Colours, the random seed |
| `std::uint64_t` | 64 | 0 to about 1.8 × 10¹⁹ | A whole 64-pixel display row, once the display is bit-packed |
| `std::size_t` | Platform word | Large enough for any object size | Array indices, sizes, loop counters |

Use **unsigned** types for anything that represents raw machine state. Their overflow behaviour is defined as wraparound, which is exactly how the hardware behaves. Overflow of a signed integer is undefined behaviour in C++, which means the compiler may do anything at all.

### Integer Promotion

This single rule causes more emulator bugs than any other, so learn it now.

> Before doing arithmetic, C++ converts any operand smaller than `int` into an `int`.

Two `std::uint8_t` values are never added as bytes. They are both widened to `int`, added as `int`, and the result is an `int`.

```cpp
const std::uint8_t a = 200;
const std::uint8_t b = 100;

const auto sum = a + b;
const auto difference = b - a;
const auto inverted = ~a;
const auto stored = static_cast<std::uint8_t>(a + b);
```

| Name | Type | Value | Why |
| --- | --- | --- | --- |
| `sum` | `int` | 300 | The addition happened in `int`, so nothing wrapped |
| `difference` | `int` | −100 | A negative number, even though both inputs were unsigned bytes |
| `inverted` | `int` | −201 | All 32 bits were flipped, not just 8 |
| `stored` | `std::uint8_t` | 44 | The cast keeps the low 8 bits: 300 − 256 |

This rule cuts both ways.

- **It helps.** Because `a + b` is computed without wrapping, you can test `a + b > 0xFF` to detect a carry. If the addition really happened in 8 bits, that test could never be true.
- **It hurts.** The result does not fit back into a byte, so storing it is a **narrowing conversion** that silently discards bits. C++ allows that without complaint unless you turn on warnings.

The discipline used throughout this project is: compute in `int`, look at the full result if you need the carry, then narrow on purpose with `static_cast` when storing. Each cast marks a spot where the code deliberately throws away high bits, which is exactly what the original hardware did.

Two related traps come from the `char` family.

```cpp
const char raw = static_cast<char>(0xF0);
const int widened = raw;
const int intended = static_cast<unsigned char>(raw);
```

On x86 processors `widened` is −16, because plain `char` is signed there and the top bit is treated as a minus sign. On ARM Linux `widened` is 240, because plain `char` is unsigned there. The language leaves the choice to the platform. `intended` is 240 everywhere. The lesson: never store machine bytes in `char`. Use `std::uint8_t`.

The second trap is printing. `std::uint8_t` is an alias for `unsigned char`, and output streams print it as a character, so `std::cout << std::uint8_t{65}` prints `A`, not `65`. `std::format` does the right thing and treats it as a number, which is one reason this project formats text with `std::format`.

### Arrays That Know Their Size

`std::array` is a fixed-size array that behaves like a normal value.

```cpp
std::array<std::uint8_t, 4096> memory{};
memory[0x200] = 0x12;

const std::uint8_t first = memory[0x200];
const std::size_t size = memory.size();
```

The `{}` initialises every element to zero. Unlike a C-style array, a `std::array` knows its own size, can be copied or compared with `=` and `==`, can be returned from a function, and works with every standard algorithm.

Indexing with `[]` does not check bounds. Reading `memory[5000]` is undefined behaviour. This project never trusts an index that came from a ROM. Every such index is reduced into range first.

### Named Constants

`constexpr` declares a value the compiler knows while compiling. Use it for every number that has a meaning.

- `0x200` scattered through the code tells the reader nothing. `program_start` does.
- A named constant has a type and obeys scope, unlike a `#define` macro.
- `inline constexpr` in a header gives every source file the same single definition.

`constexpr` also applies to functions. A `constexpr` function can run during compilation when its inputs are known, which later lets the compiler build a font table before the program even starts.

### Scoped Enumerations

An `enum class` is a type with a fixed list of named values.

- The names live inside the type, so `FaultKind::stack_overflow` cannot collide with anything else.
- There is no silent conversion to or from integers, so you cannot pass a fault where a count was expected.
- A `switch` over one lets the compiler warn you when you forget a case.

Use them wherever a value is "one of these few things", such as kinds of error.

### Views Over Memory

`std::span<T>` is a pointer plus a length. It refers to a run of elements owned by something else.

```cpp
int checksum(std::span<const std::uint8_t> bytes)
{
    int total = 0;
    for (const std::uint8_t byte : bytes) {
        total += byte;
    }
    return total;
}
```

```cpp
const std::array<std::uint8_t, 3> fixed{1, 2, 3};
const std::vector<std::uint8_t> dynamic{4, 5, 6};

const int a = checksum(fixed);
const int b = checksum(dynamic);
const int c = checksum(std::span{dynamic}.first(2));
```

One function accepts an array, a vector, or part of either, with no copying and no templates. `a` is 6, `b` is 15, and `c` is 9 because `first(2)` narrows the view to the first two elements. The core's `load` function takes a `std::span<const std::uint8_t>`, so it does not care whether the ROM came from a file, a test, or a network socket.

A span does not keep its data alive. Never store one past the life of the container it points into.

### Errors as Values

Some failures are expected in normal operation: the file is missing, the ROM is too big, the program contains an instruction that does not exist. `std::expected<T, E>` holds either a result of type `T` or an error of type `E`, and makes the caller look before using it.

```cpp
enum class ParseError { empty, not_a_number };

std::expected<int, ParseError> parse_number(std::string_view text)
{
    if (text.empty()) {
        return std::unexpected{ParseError::empty};
    }

    int value = 0;
    const char* const end = text.data() + text.size();
    const auto [parsed, error] = std::from_chars(text.data(), end, value);
    if (error != std::errc{} || parsed != end) {
        return std::unexpected{ParseError::not_a_number};
    }
    return value;
}
```

```cpp
if (const auto number = parse_number("42")) {
    std::cout << "parsed " << *number << '\n';
} else if (number.error() == ParseError::empty) {
    std::cout << "nothing to parse\n";
}
```

Returning `std::unexpected{...}` builds the error state. Returning a plain value builds the success state. An `expected` converts to `true` when it holds a value, `*number` reads that value, and `.error()` reads the error. For functions that produce nothing on success, use `std::expected<void, E>` and `return {};`.

C++ also has exceptions. This project uses both, each where it fits.

| Mechanism | Use it when | In this project |
| --- | --- | --- |
| `std::expected` | Failure is a normal outcome the caller should handle right there | Loading a ROM, executing an instruction, parsing the command line |
| Exceptions | Failure is rare, cannot be handled locally, or happens in a constructor, which has no return value | Failing to create a window |

### Ownership and RAII

Resources such as files, windows and audio devices must be released when you are done with them. Doing that by hand fails the moment a function gains an early `return`. C++ solves this with **RAII**: tie the resource to an object, acquire it in the constructor, release it in the destructor. The language guarantees that destructors run when the object goes out of scope, on every path, including when an exception is thrown.

`std::unique_ptr` is the standard tool. It owns one resource and can be told how to release it.

```cpp
struct FileCloser {
    void operator()(std::FILE* file) const { std::fclose(file); }
};

using FilePtr = std::unique_ptr<std::FILE, FileCloser>;

bool starts_with_cls(const char* path)
{
    const FilePtr file{std::fopen(path, "rb")};
    if (!file) {
        return false;
    }
    return std::fgetc(file.get()) == 0x00 && std::fgetc(file.get()) == 0xE0;
}
```

`FileCloser` is a small type whose call operator closes a file. `FilePtr` is a `unique_ptr` that uses it. The function reports whether a file begins with the bytes `00 E0`, the clear-screen instruction. Whichever `return` it leaves through, the file closes automatically, with no cleanup code in sight. The SDL frontend applies the same pattern to windows, renderers, textures and audio streams.

A class whose members all clean up after themselves needs no destructor of its own. That is called the **rule of zero**, and most classes in this project follow it.

### Time

`<chrono>` gives time values real types, so the compiler stops you from mixing up seconds and milliseconds.

```cpp
using namespace std::chrono_literals;
using Clock = std::chrono::steady_clock;

constexpr std::chrono::nanoseconds frame_period = 1'000'000'000ns / 60;
const Clock::time_point start = Clock::now();
const Clock::duration elapsed = Clock::now() - start;
const bool frame_due = elapsed >= frame_period;
```

`frame_period` is one sixtieth of a second expressed in whole nanoseconds, which comes to 16,666,666. `Clock::now()` returns a point in time, and subtracting two points gives a duration. Durations with different units compare correctly without any manual conversion.

Always measure elapsed time with `steady_clock`. It only ever moves forward. `system_clock` follows the calendar and can jump when the user or the network adjusts the date.

### Undefined Behaviour and How to Catch It

**Undefined behaviour** (UB) is anything the C++ standard places no requirements on. The program may crash, give wrong answers, or appear to work until the day it does not.

| Cause | Example in an emulator |
| --- | --- |
| Out-of-bounds access | A ROM sets the index register to `0xFFF` and reads three bytes |
| Signed overflow | Doing wrapping arithmetic in `int` |
| Uninitialised read | Forgetting to clear registers on reset |
| Over-wide shift | Shifting a 32-bit value by 32 or more |
| Bad stack index | Returning from a subroutine when the stack is empty |

An emulator executes whatever a file tells it to. That makes the ROM **untrusted input**, and the core must behave sensibly for every possible sequence of bytes. Four layers of defence make that achievable.

| Layer | What it catches |
| --- | --- |
| Compiler warnings (`-Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion -Wshadow`) | Silent narrowing, sign mix-ups, shadowed names, many plain mistakes |
| Sanitizers (`-fsanitize=address,undefined`) | Out-of-bounds access, use after free, signed overflow and more, at the moment they happen |
| Unit tests | Wrong results |
| Fuzzing | Crashes on inputs no human would think to try |

All four are set up later in this document.

### Language Features at a Glance

The listings use a handful of modern features without stopping to introduce each one. This table is your reference.

| Feature | Example | Meaning |
| --- | --- | --- |
| `auto` | `const auto rom = read_file(path);` | The compiler works out the type from the right-hand side |
| Reference | `std::uint8_t& pixel = display[n];` | Another name for an existing object, not a copy |
| `const` | `const std::size_t x = op.x();` | The value will not change after this line |
| Default member initialiser | `std::uint16_t pc = program_start;` | The value a member gets unless a constructor says otherwise |
| Designated initialiser | `Quirks{.display_wait = false}` | Set members by name when building a simple struct |
| Range-based `for` | `for (float& sample : samples)` | Visit every element of a container |
| `if` with initialiser | `if (auto r = step(); !r)` | Declare a variable that lives only for the `if` |
| Structured binding | `const auto [parsed, error] = ...;` | Unpack a multi-part result into named variables |
| Lambda | `[](std::uint8_t lit) { return lit ? a : b; }` | A small unnamed function written inline |
| `[[nodiscard]]` | `[[nodiscard]] bool ok() const;` | The compiler warns if a caller ignores the result |
| Defaulted comparison | `friend bool operator==(const State&, const State&) = default;` | The compiler writes member-by-member equality |
| Constrained template | `template <std::integral T>` | A function that works for any integer type, and only for integer types |
| Anonymous namespace | `namespace { ... }` | Names visible only inside this one source file |

## The CHIP-8 Machine

This section is the specification. Everything you implement later is a translation of these tables into C++. Come back here whenever the code raises a question.

```text
+------------------------------------------------------------------+
|                          CHIP-8 machine                          |
|                                                                  |
|   Memory, 4096 bytes              Registers                      |
|   0x000 +----------------+        V0 .. VF   sixteen 8-bit       |
|         | font, reserved |        I          16-bit address      |
|   0x200 +----------------+        PC         16-bit address      |
|         |                |        SP         stack depth         |
|         |    program     |        DT         delay timer, 60 Hz  |
|         |    and data    |        ST         sound timer, 60 Hz  |
|         |                |                                       |
|   0xFFF +----------------+        Stack      16 return addresses |
|                                                                  |
|   Display  64 x 32 pixels, on or off      Keypad  16 keys, 0..F  |
+------------------------------------------------------------------+
```

### Memory Map

| Range | Size | On the COSMAC VIP | In a modern interpreter |
| --- | --- | --- | --- |
| `0x000`–`0x1FF` | 512 bytes | The CHIP-8 interpreter itself | Font data, the rest unused |
| `0x200`–`0xE9F` | 3232 bytes | Program and data | Program and data |
| `0xEA0`–`0xEFF` | 96 bytes | Call stack and interpreter variables | Free for the program |
| `0xF00`–`0xFFF` | 256 bytes | Display memory (64 × 32 bits) | Free for the program |

Programs load at `0x200` because the original interpreter occupied everything below it. That address is now a fixed convention. Every CHIP-8 ROM assumes it, and jump targets inside the ROM are absolute addresses that only work when the first byte lands there.

A modern interpreter keeps its stack and display outside the 4096 bytes, so a ROM can be as large as `0x1000 − 0x200` = 3584 bytes.

### Registers

| Name | Width | Purpose |
| --- | --- | --- |
| `V0`–`VE` | 8 bits each | General-purpose data |
| `VF` | 8 bits | Flag register. Several instructions overwrite it, so programs avoid storing anything important there |
| `I` | 16 bits | Index register. Holds a memory address for sprite data and for bulk register loads and stores |
| `PC` | 16 bits | Program counter. Address of the next instruction |
| `SP` | 8 bits | Stack pointer. Number of return addresses currently on the stack |
| `DT` | 8 bits | Delay timer |
| `ST` | 8 bits | Sound timer |

Only 12 bits of `I` and `PC` are needed to address 4096 bytes. Storing them in 16 bits is simpler and leaves room for extensions with more memory.

### Stack

The stack holds return addresses and nothing else. Only two instructions touch it: call pushes, return pops. Programs cannot read or modify it directly.

The original interpreter had room for 12 nested calls. Sixteen is the common modern choice, and this project uses it.

### Timers

| Timer | Written by | Read by | Effect |
| --- | --- | --- | --- |
| Delay (`DT`) | `FX15` | `FX07` | None on its own. Programs poll it to measure time |
| Sound (`ST`) | `FX18` | Nothing | The tone plays while the value is above zero |

Both count down by one, sixty times per second, and stop at zero. They keep counting no matter what the program is doing, including while it waits for a key.

### Display

- 64 columns by 32 rows, each pixel on or off.
- (0, 0) is the top-left corner.
- The only ways to change it are "clear everything" and "XOR a sprite".
- A sprite's starting position wraps around: X is taken modulo 64 and Y modulo 32.
- A sprite that starts on screen and runs past an edge is cut off at that edge. Some later interpreters wrap it to the opposite side instead.

### Keypad

The original machine had sixteen keys labelled with hexadecimal digits. The universal convention maps them onto the left side of a QWERTY keyboard by position.

```text
   CHIP-8 keypad              Keyboard

   1   2   3   C              1   2   3   4
   4   5   6   D              Q   W   E   R
   7   8   9   E              A   S   D   F
   A   0   B   F              Z   X   C   V
```

Many games use 2, 4, 6 and 8 as directions and 5 as the action key, though each game chooses its own controls.

### Font

The interpreter supplies sprites for the sixteen hex digits so that programs can display numbers without carrying their own artwork. Each glyph is 4 pixels wide and 5 rows tall, stored as 5 bytes with the pixels in the upper nibble.

```text
 "0"      bytes        "7"      bytes        "A"      bytes

 ####     0xF0         ####     0xF0         ####     0xF0
 #..#     0x90         ...#     0x10         #..#     0x90
 #..#     0x90         ..#.     0x20         ####     0xF0
 #..#     0x90         .#..     0x40         #..#     0x90
 ####     0xF0         .#..     0x40         #..#     0x90
```

Sixteen glyphs of five bytes make 80 bytes. The address where they live is not specified. Programs never assume one, because they ask for a glyph's address with the `FX29` instruction. This project uses `0x050`, a popular convention.

### Instruction Format

Every instruction is two bytes, stored big-endian, and is read as four nibbles.

```text
  bit  15        12 11         8 7          4 3          0
      +------------+------------+------------+------------+
      |   group    |     X      |     Y      |     N      |
      +------------+------------+------------+------------+
                   |<--------------- NNN --------------->|
                                |<--------- NN --------->|
```

| Field | Bits | Meaning |
| --- | --- | --- |
| group | 15–12 | Selects the instruction family |
| `X` | 11–8 | A register number, 0 to F |
| `Y` | 7–4 | A second register number |
| `N` | 3–0 | A 4-bit number, or a selector within a family |
| `NN` | 7–0 | An 8-bit constant |
| `NNN` | 11–0 | A 12-bit address |

The fields overlap. Which of them an instruction uses depends on its family: `1NNN` uses the address, `6XNN` uses a register and a constant, `8XY4` uses two registers and a selector.

### Instruction Set

There are 35 instructions. Entries marked † behave differently on later interpreters. Those differences are called quirks, and they are covered in depth once the emulator is running.

CHIP-8 never had an official assembly language. The mnemonics below are the widely used ones, and the disassembler you will write prints exactly these.

| Opcode | Mnemonic | Effect | VF afterwards |
| --- | --- | --- | --- |
| `0NNN` | `SYS NNN` | Run 1802 machine code at `NNN`. Meaningless off the original hardware, so modern interpreters reject or ignore it | |
| `00E0` | `CLS` | Clear the display | |
| `00EE` | `RET` | Return from a subroutine | |
| `1NNN` | `JP NNN` | Jump to `NNN` | |
| `2NNN` | `CALL NNN` | Call the subroutine at `NNN` | |
| `3XNN` | `SE VX, NN` | Skip the next instruction if `VX` equals `NN` | |
| `4XNN` | `SNE VX, NN` | Skip the next instruction if `VX` does not equal `NN` | |
| `5XY0` | `SE VX, VY` | Skip the next instruction if `VX` equals `VY` | |
| `6XNN` | `LD VX, NN` | Set `VX` to `NN` | |
| `7XNN` | `ADD VX, NN` | Add `NN` to `VX`, wrapping, with no flag | |
| `8XY0` | `LD VX, VY` | Set `VX` to `VY` | |
| `8XY1` | `OR VX, VY` | Set `VX` to `VX` OR `VY` | Reset to 0 † |
| `8XY2` | `AND VX, VY` | Set `VX` to `VX` AND `VY` | Reset to 0 † |
| `8XY3` | `XOR VX, VY` | Set `VX` to `VX` XOR `VY` | Reset to 0 † |
| `8XY4` | `ADD VX, VY` | Add `VY` to `VX`, wrapping | 1 on carry, else 0 |
| `8XY5` | `SUB VX, VY` | Subtract `VY` from `VX`, wrapping | 1 if no borrow, else 0 |
| `8XY6` | `SHR VX, VY` | Set `VX` to `VY` shifted right by one † | The bit shifted out |
| `8XY7` | `SUBN VX, VY` | Set `VX` to `VY` minus `VX`, wrapping | 1 if no borrow, else 0 |
| `8XYE` | `SHL VX, VY` | Set `VX` to `VY` shifted left by one † | The bit shifted out |
| `9XY0` | `SNE VX, VY` | Skip the next instruction if `VX` does not equal `VY` | |
| `ANNN` | `LD I, NNN` | Set `I` to `NNN` | |
| `BNNN` | `JP V0, NNN` | Jump to `NNN` plus `V0` † | |
| `CXNN` | `RND VX, NN` | Set `VX` to a random byte AND `NN` | |
| `DXYN` | `DRW VX, VY, N` | XOR an 8 × `N` sprite, read from memory at `I`, onto the display at (`VX`, `VY`) † | 1 if any lit pixel was turned off, else 0 |
| `EX9E` | `SKP VX` | Skip the next instruction if the key numbered `VX` is down | |
| `EXA1` | `SKNP VX` | Skip the next instruction if the key numbered `VX` is up | |
| `FX07` | `LD VX, DT` | Set `VX` to the delay timer | |
| `FX0A` | `LD VX, K` | Wait for a key press and store the key number in `VX` | |
| `FX15` | `LD DT, VX` | Set the delay timer to `VX` | |
| `FX18` | `LD ST, VX` | Set the sound timer to `VX` | |
| `FX1E` | `ADD I, VX` | Add `VX` to `I` | |
| `FX29` | `LD F, VX` | Set `I` to the address of the font glyph for the digit in `VX` | |
| `FX33` | `LD B, VX` | Write the hundreds, tens and ones digits of `VX` to memory at `I`, `I+1`, `I+2` | |
| `FX55` | `LD [I], VX` | Write `V0` through `VX` to memory starting at `I`, then advance `I` past them † | |
| `FX65` | `LD VX, [I]` | Read `V0` through `VX` from memory starting at `I`, then advance `I` past them † | |

A few things to notice before writing any code.

- **Skips are the only conditionals.** There is no "jump if". A program writes a skip followed by a jump, and the skip decides whether the jump runs.
- **Only the `8XY_` arithmetic sets flags.** `7XNN` adds without touching `VF`.
- **`I` is the only way to reach memory.** Sprites, register dumps and BCD digits all go through it.
- **Nothing reads the screen.** Collision in `VF` is the only feedback from the display.

## Project Setup

### Layout

```text
chip8/
├── CMakeLists.txt
├── CMakePresets.json
├── .clang-format
├── .clang-tidy
├── src/
│   ├── opcode.hpp            instruction field decoding
│   ├── chip8.hpp             the machine: constants, state, class
│   ├── chip8.cpp
│   ├── disassembler.hpp      opcode to text
│   ├── disassembler.cpp
│   ├── platform.hpp          SDL3 window, input, sound
│   ├── platform.cpp
│   ├── main.cpp              the windowed program
│   ├── packed_display.hpp    optional: one bit per pixel
│   └── rewind.hpp            optional: snapshot history
├── tools/
│   ├── headless.cpp          terminal runner, tracer, lister
│   ├── hex2rom.cpp           hex text to binary ROM
│   └── fuzz.cpp              fuzzing harness
├── tests/
│   ├── chip8_tests.cpp
│   ├── packed_display_tests.cpp
│   └── rewind_tests.cpp
└── roms/
    ├── keys.hex
    └── ball.hex
```

```text
 +----------------+    +------------------+    +----------------+
 |     chip8      |    |  chip8_headless  |    |  chip8_tests   |
 |  main.cpp      |    |  headless.cpp    |    |  Catch2        |
 |  platform.cpp  |    +--------+---------+    +--------+-------+
 |  SDL3          |             |                       |
 +--------+-------+             |                       |
          |                     |                       |
          +---------------------+-----------------------+
                                |
                     +----------v-----------+
                     |      chip8_core      |
                     |  chip8, opcode,      |
                     |  disassembler        |
                     |  standard library    |
                     |  only                |
                     +----------------------+
```

Three programs share one core. The dependency arrows point only downward: the core never knows who is using it.

### Design Rules

These rules shape every decision in the code. They are worth more than any single listing.

| Rule | What it means in practice | What you get |
| --- | --- | --- |
| The core knows nothing about the outside world | No SDL, no files, no clocks, no printing inside `chip8.cpp` | The same core runs in a window, a terminal, a test, a browser or a microcontroller |
| Machine state is a plain value | One struct of arrays and integers, no pointers | Copying it is a save state. Comparing two is a test |
| Every ROM is untrusted | No sequence of bytes may cause undefined behaviour | A core that cannot crash, and that a fuzzer can prove it |
| Behaviour is deterministic | Same seed and same inputs give the same state, always | Reproducible bugs, replays, rewind |
| Expected failures are return values | Bad ROMs and bad instructions come back as `std::expected` errors | Callers decide what to do. The core never prints or exits |
| Time is injected, not measured | The caller says "run one frame". The core does not look at a clock | Tests run thousands of frames in a millisecond |

### The Build Script

Create `CMakeLists.txt` in the project root.

```cmake
cmake_minimum_required(VERSION 3.24)
project(chip8 VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(CHIP8_BUILD_FRONTEND "Build the SDL3 frontend" ON)
option(CHIP8_BUILD_TESTS "Build the unit tests" ON)
option(CHIP8_SANITIZE "Build with AddressSanitizer and UndefinedBehaviorSanitizer" OFF)

add_library(chip8_options INTERFACE)
if(MSVC)
    target_compile_options(chip8_options INTERFACE /W4 /permissive-)
else()
    target_compile_options(chip8_options INTERFACE
        -Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion -Wshadow)
    if(CHIP8_SANITIZE)
        target_compile_options(chip8_options INTERFACE
            -fsanitize=address,undefined -fno-omit-frame-pointer)
        target_link_options(chip8_options INTERFACE -fsanitize=address,undefined)
    endif()
endif()

add_library(chip8_core STATIC src/chip8.cpp src/disassembler.cpp)
target_include_directories(chip8_core PUBLIC src)
target_link_libraries(chip8_core PRIVATE chip8_options)

add_executable(chip8_headless tools/headless.cpp)
target_link_libraries(chip8_headless PRIVATE chip8_core chip8_options)

add_executable(hex2rom tools/hex2rom.cpp)
target_link_libraries(hex2rom PRIVATE chip8_options)

include(FetchContent)

if(CHIP8_BUILD_FRONTEND)
    set(SDL_SHARED OFF)
    set(SDL_STATIC ON)
    FetchContent_Declare(SDL3
        GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
        GIT_TAG release-3.4.22
        GIT_SHALLOW TRUE
        FIND_PACKAGE_ARGS CONFIG)
    FetchContent_MakeAvailable(SDL3)

    add_executable(chip8 src/main.cpp src/platform.cpp)
    target_link_libraries(chip8 PRIVATE chip8_core chip8_options SDL3::SDL3)
endif()

if(CHIP8_BUILD_TESTS)
    FetchContent_Declare(Catch2
        GIT_REPOSITORY https://github.com/catchorg/Catch2.git
        GIT_TAG v3.16.1
        GIT_SHALLOW TRUE
        FIND_PACKAGE_ARGS 3)
    FetchContent_MakeAvailable(Catch2)

    enable_testing()
    add_executable(chip8_tests tests/chip8_tests.cpp)
    target_link_libraries(chip8_tests PRIVATE chip8_core chip8_options Catch2::Catch2WithMain)
    add_test(NAME chip8_tests COMMAND chip8_tests)
endif()
```

| Lines | What they do |
| --- | --- |
| `cmake_minimum_required`, `project` | Declare the oldest CMake that can build this and name the project |
| `CMAKE_CXX_STANDARD` block | Ask for C++23, refuse to fall back to an older standard, and disable compiler-specific language extensions |
| `CMAKE_EXPORT_COMPILE_COMMANDS` | Write `compile_commands.json`, which editors and clang-tidy read to understand the project |
| `option(...)` | Switches you can flip from the command line with `-DNAME=ON` or `OFF` |
| `chip8_options` | An `INTERFACE` library has no code. It is a bag of compiler flags that any target can opt into by linking it |
| `chip8_core` | The emulator as a static library. `PUBLIC` on the include directory means anything linking the core can also include its headers |
| `chip8_headless`, `hex2rom` | Two small command-line tools |
| `FetchContent_Declare` | Describes where to get a dependency. `FIND_PACKAGE_ARGS` tells CMake to use a copy already installed on the system if there is one, and download the source only when there is not |
| `GIT_TAG` | Pins an exact release of each dependency, so that everyone builds against the same code. Move to newer releases deliberately, not by accident |
| `SDL_STATIC`, `SDL_SHARED` | When SDL is built from source, build it as a static library so the finished program is a single file |
| `chip8` | The windowed emulator |
| `chip8_tests`, `add_test` | The test program, registered with CTest so that `ctest` runs it |

The warning flags are attached to your own targets only. Code in SDL and Catch2 is compiled with their own settings, so their warnings do not drown yours.

> **Building SDL from source on Linux** needs the development packages for your desktop's display and audio systems. SDL's CMake output names anything missing, and SDL's documentation lists the packages per distribution at <https://wiki.libsdl.org/SDL3/README-linux>. If your distribution or package manager offers SDL3 directly, installing that is the easier route, and the build script will find it.

### Presets

Presets save you from retyping options. Create `CMakePresets.json` next to the build script.

```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "dev",
      "binaryDir": "${sourceDir}/build/dev",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CHIP8_SANITIZE": "ON"
      }
    },
    {
      "name": "release",
      "binaryDir": "${sourceDir}/build/release",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release"
      }
    }
  ],
  "buildPresets": [
    { "name": "dev", "configurePreset": "dev" },
    { "name": "release", "configurePreset": "release" }
  ],
  "testPresets": [
    {
      "name": "dev",
      "configurePreset": "dev",
      "output": { "outputOnFailure": true }
    }
  ]
}
```

The `dev` preset is a debug build with both sanitizers switched on. Use it while developing. The `release` preset is optimised and is the one to play games with.

### Formatting

Let a tool decide where braces and line breaks go, so that you never think about it again. Create `.clang-format` in the project root.

```yaml
BasedOnStyle: LLVM
IndentWidth: 4
ColumnLimit: 90
AccessModifierOffset: -4
AllowShortFunctionsOnASingleLine: Inline
AllowShortCaseLabelsOnASingleLine: false
AllowShortIfStatementsOnASingleLine: Never
AllowShortLoopsOnASingleLine: false
AlwaysBreakTemplateDeclarations: Yes
BreakBeforeBraces: Custom
BraceWrapping:
  AfterFunction: true
PointerAlignment: Left
NamespaceIndentation: None
IncludeBlocks: Preserve
```

Run `clang-format -i src/*.cpp src/*.hpp tools/*.cpp tests/*.cpp` to reformat everything in place, or configure your editor to do it on save. Every listing in this document is formatted with this file.

## Building the Core

The core is three files: `opcode.hpp`, `chip8.hpp` and `chip8.cpp`. Each listing below is a complete piece. Put the pieces into the named file in the order they appear and you will have the whole file. A checklist at the end of this section shows the final order.

### Decoding Fields

Create `src/opcode.hpp`.

```cpp
#pragma once

#include <cstdint>

namespace chip8 {

struct Opcode {
    std::uint16_t raw;

    [[nodiscard]] constexpr std::uint8_t group() const { return nibble(12); }
    [[nodiscard]] constexpr std::uint8_t x() const { return nibble(8); }
    [[nodiscard]] constexpr std::uint8_t y() const { return nibble(4); }
    [[nodiscard]] constexpr std::uint8_t n() const { return nibble(0); }
    [[nodiscard]] constexpr std::uint8_t nn() const
    {
        return static_cast<std::uint8_t>(raw);
    }
    [[nodiscard]] constexpr std::uint16_t nnn() const { return raw & 0x0FFF; }

private:
    [[nodiscard]] constexpr std::uint8_t nibble(int shift) const
    {
        return static_cast<std::uint8_t>((raw >> shift) & 0xF);
    }
};

} // namespace chip8
```

`Opcode` wraps the raw 16-bit instruction and gives each field a name. Compare the bodies with the mask-and-shift examples from the foundations: `nibble(12)` shifts the top nibble down and masks it, `nibble(8)` does the same for `X`, and so on.

- `nn()` casts the 16-bit value to 8 bits, which keeps the low byte.
- `nnn()` masks to the low 12 bits.
- `constexpr` lets the compiler evaluate these during compilation when it can, and guarantees they cost nothing at run time.
- `[[nodiscard]]` makes the compiler complain if you call one and ignore the answer, which is always a mistake for a function like this.
- The `static_cast` in `nibble` is the deliberate narrowing described earlier. The shift and mask happen in `int`, and the cast states that the result fits in a byte.

Decoding in one place has a practical benefit: the interpreter and the disassembler share it, so they can never disagree about what a field means.

### Constants

Start `src/chip8.hpp` with the includes and the numbers that define the machine.

```cpp
#pragma once

#include "opcode.hpp"

#include <array>
#include <cstddef>
#include <cstdint>
#include <expected>
#include <optional>
#include <random>
#include <span>
#include <string_view>

namespace chip8 {

inline constexpr std::size_t memory_size = 4096;
inline constexpr std::size_t register_count = 16;
inline constexpr std::size_t stack_depth = 16;
inline constexpr std::size_t key_count = 16;
inline constexpr std::size_t display_width = 64;
inline constexpr std::size_t display_height = 32;
inline constexpr std::size_t display_size = display_width * display_height;
inline constexpr std::uint16_t font_start = 0x050;
inline constexpr std::uint16_t program_start = 0x200;
inline constexpr std::size_t max_rom_size = memory_size - program_start;
```

`#pragma once` stops the header from being pasted twice into the same source file. Everything lives in the `chip8` namespace so that short names like `State` cannot clash with other code.

| Constant | Value | Meaning |
| --- | --- | --- |
| `memory_size` | 4096 | Bytes of addressable memory |
| `register_count` | 16 | `V0` to `VF` |
| `stack_depth` | 16 | Maximum nested calls |
| `key_count` | 16 | Keys on the keypad |
| `display_width`, `display_height` | 64, 32 | Screen size in pixels |
| `display_size` | 2048 | Total pixels |
| `font_start` | `0x050` | Where the font is placed in memory |
| `program_start` | `0x200` | Where ROMs are loaded and execution begins |
| `max_rom_size` | 3584 | Largest ROM that fits |

Sizes and counts are `std::size_t` because they are used as array sizes and indices. The two addresses are `std::uint16_t` because that is the type of the registers they are assigned to.

### Quirks

Add the compatibility switches next.

```cpp
struct Quirks {
    bool shift_uses_vy = true;
    bool memory_increments_i = true;
    bool jump_uses_vx = false;
    bool logic_resets_vf = true;
    bool sprites_clip = true;
    bool display_wait = true;

    [[nodiscard]] static constexpr Quirks cosmac_vip() { return {}; }

    [[nodiscard]] static constexpr Quirks super_chip()
    {
        return {.shift_uses_vy = false,
                .memory_increments_i = false,
                .jump_uses_vx = true,
                .logic_resets_vf = false,
                .sprites_clip = true,
                .display_wait = false};
    }

    [[nodiscard]] static constexpr Quirks xo_chip()
    {
        return {.shift_uses_vy = true,
                .memory_increments_i = true,
                .jump_uses_vx = false,
                .logic_resets_vf = false,
                .sprites_clip = false,
                .display_wait = false};
    }
};
```

Each `bool` selects between two historical behaviours of one instruction. The default member values describe the original COSMAC VIP, so `cosmac_vip()` returns a default-constructed object. The other two functions use designated initialisers to spell out every field by name.

| Field | When `true` | Instructions affected |
| --- | --- | --- |
| `shift_uses_vy` | Shifts read `VY` and store the result in `VX` | `8XY6`, `8XYE` |
| `memory_increments_i` | Bulk load and store leave `I` pointing past the last byte used | `FX55`, `FX65` |
| `jump_uses_vx` | The offset jump adds `VX` instead of `V0` | `BNNN` |
| `logic_resets_vf` | OR, AND and XOR set `VF` to zero | `8XY1`, `8XY2`, `8XY3` |
| `sprites_clip` | Sprites are cut off at the screen edge instead of wrapping around | `DXYN` |
| `display_wait` | At most one sprite is drawn per 60 Hz frame | `DXYN` |

For now, treat these as six switches the code consults. The history behind each one, and how to choose a profile for a given game, comes after the emulator is running.

### State

Now the machine's entire memory, in one struct.

```cpp
using Framebuffer = std::array<std::uint8_t, display_size>;

struct State {
    std::array<std::uint8_t, memory_size> memory{};
    Framebuffer display{};
    std::array<std::uint16_t, stack_depth> stack{};
    std::array<std::uint8_t, register_count> v{};
    std::array<bool, key_count> keys{};
    std::uint16_t i = 0;
    std::uint16_t pc = program_start;
    std::uint8_t sp = 0;
    std::uint8_t delay_timer = 0;
    std::uint8_t sound_timer = 0;

    friend bool operator==(const State&, const State&) = default;
};
```

This is the specification table turned into a type. Every member has a default initialiser, so `State{}` is a fully reset machine: everything zero, and the program counter at `0x200`.

- `Framebuffer` uses one byte per pixel, holding 0 or 1. That wastes seven bits per pixel and is by far the easiest representation to write, read and debug. A packed alternative comes later, as an optimisation exercise.
- `keys` holds `true` for each key currently held down.
- `sp` counts the entries in use, so it is also the index of the next free slot.
- The defaulted `operator==` compares two states member by member. Tests and the rewind feature rely on it.

`State` contains no pointers and no hidden resources. Copying it copies the machine.

### Errors

```cpp
enum class LoadError { empty, too_large };

enum class FaultKind { unknown_opcode, stack_overflow, stack_underflow };

struct Fault {
    FaultKind kind;
    std::uint16_t pc;
    std::uint16_t opcode;
};

[[nodiscard]] constexpr std::string_view to_string(LoadError error)
{
    switch (error) {
    case LoadError::empty:
        return "ROM is empty";
    case LoadError::too_large:
        return "ROM does not fit in memory";
    }
    return "unknown load error";
}

[[nodiscard]] constexpr std::string_view to_string(FaultKind kind)
{
    switch (kind) {
    case FaultKind::unknown_opcode:
        return "unknown opcode";
    case FaultKind::stack_overflow:
        return "stack overflow";
    case FaultKind::stack_underflow:
        return "stack underflow";
    }
    return "unknown fault";
}
```

`LoadError` covers the two ways a ROM can be rejected. `FaultKind` covers the three ways a running program can do something impossible. `Fault` adds context, the address and the opcode, so that an error message can say exactly where things went wrong.

The `to_string` overloads turn each value into readable text. They return `std::string_view`, a non-owning reference to characters, which is safe here because string literals live for the whole run of the program. The `return` after each `switch` handles the case where someone casts an out-of-range integer to the enumeration.

### The Machine Class

Finish the header with the class and the closing brace of the namespace.

```cpp
class Chip8 {
public:
    explicit Chip8(Quirks quirks = Quirks::cosmac_vip(), std::uint32_t seed = 0);

    void reset();
    [[nodiscard]] std::expected<void, LoadError> load(std::span<const std::uint8_t> rom);

    [[nodiscard]] std::expected<void, Fault> step();
    [[nodiscard]] std::expected<void, Fault> run_frame(int instructions);
    void tick_timers();
    void set_key(std::size_t key, bool pressed);

    [[nodiscard]] const State& state() const { return state_; }
    [[nodiscard]] bool sound_active() const { return state_.sound_timer > 0; }

private:
    [[nodiscard]] std::uint8_t read(std::size_t address) const;
    void write(std::size_t address, std::uint8_t value);
    [[nodiscard]] Opcode fetch();
    void skip();

    [[nodiscard]] std::expected<void, FaultKind> execute(Opcode op);
    [[nodiscard]] std::expected<void, FaultKind> execute_system(Opcode op);
    [[nodiscard]] std::expected<void, FaultKind> execute_arithmetic(Opcode op);
    [[nodiscard]] std::expected<void, FaultKind> execute_keys(Opcode op);
    [[nodiscard]] std::expected<void, FaultKind> execute_misc(Opcode op);
    void draw(Opcode op);
    void wait_for_key(std::size_t x);

    State state_{};
    Quirks quirks_;
    std::mt19937 rng_;
    std::optional<std::uint8_t> awaited_key_;
    bool vblank_wait_ = false;
};

} // namespace chip8
```

The public section is the whole contract between the core and the rest of the world.

| Member | Purpose |
| --- | --- |
| `Chip8(quirks, seed)` | Build a machine with a behaviour profile and a seed for its random numbers |
| `reset()` | Return to the power-on state |
| `load(rom)` | Reset, then copy a program into memory at `0x200` |
| `step()` | Execute exactly one instruction |
| `run_frame(n)` | Execute up to `n` instructions, then tick both timers once |
| `tick_timers()` | Count both timers down by one |
| `set_key(key, pressed)` | Tell the machine a key went down or up |
| `state()` | Read-only view of everything inside |
| `sound_active()` | Whether the tone should be audible right now |

`explicit` on the constructor prevents accidental conversions, such as a `Quirks` silently turning into a whole machine. Private members end in an underscore, a common convention that makes it obvious which names are fields.

Besides `state_`, the class keeps four things that are not part of the visible machine: the active quirks, the random number generator, and two small pieces of bookkeeping (`awaited_key_` and `vblank_wait_`) explained where they are used.

`std::mt19937` is the standard library's Mersenne Twister generator. The standard specifies its exact output sequence, so a given seed produces the same numbers on every compiler and platform.

### Font and Narrowing Helpers

Start `src/chip8.cpp`.

```cpp
#include "chip8.hpp"

#include <algorithm>
#include <concepts>

namespace chip8 {

namespace {

constexpr std::size_t glyph_height = 5;

// clang-format off
constexpr std::array<std::uint8_t, 16 * glyph_height> font{
    0xF0, 0x90, 0x90, 0x90, 0xF0,
    0x20, 0x60, 0x20, 0x20, 0x70,
    0xF0, 0x10, 0xF0, 0x80, 0xF0,
    0xF0, 0x10, 0xF0, 0x10, 0xF0,
    0x90, 0x90, 0xF0, 0x10, 0x10,
    0xF0, 0x80, 0xF0, 0x10, 0xF0,
    0xF0, 0x80, 0xF0, 0x90, 0xF0,
    0xF0, 0x10, 0x20, 0x40, 0x40,
    0xF0, 0x90, 0xF0, 0x90, 0xF0,
    0xF0, 0x90, 0xF0, 0x10, 0xF0,
    0xF0, 0x90, 0xF0, 0x90, 0x90,
    0xE0, 0x90, 0xE0, 0x90, 0xE0,
    0xF0, 0x80, 0x80, 0x80, 0xF0,
    0xE0, 0x90, 0x90, 0x90, 0xE0,
    0xF0, 0x80, 0xF0, 0x80, 0xF0,
    0xF0, 0x80, 0xF0, 0x80, 0x80,
};
// clang-format on

template <std::integral T>
constexpr std::uint8_t low_byte(T value)
{
    return static_cast<std::uint8_t>(value & 0xFF);
}

template <std::integral T>
constexpr std::uint16_t low_word(T value)
{
    return static_cast<std::uint16_t>(value & 0xFFFF);
}

} // namespace
```

The font is the 80-byte table from the specification, one glyph per row. The two `clang-format` comments are instructions to the formatter to leave the table's layout alone.

`low_byte` and `low_word` are the project's two narrowing functions. Each masks off the bits to keep and then casts. `template <std::integral T>` makes them accept any integer type and nothing else. Every place where the interpreter stores an arithmetic result into a register or an address goes through one of these, so every deliberate truncation in the file is easy to find.

Everything inside the unnamed `namespace { }` is private to this source file.

### Construct, Reset, Load

```cpp
Chip8::Chip8(Quirks quirks, std::uint32_t seed) : quirks_{quirks}, rng_{seed}
{
    reset();
}

void Chip8::reset()
{
    state_ = State{};
    std::ranges::copy(font, state_.memory.begin() + font_start);
    awaited_key_.reset();
    vblank_wait_ = false;
}

std::expected<void, LoadError> Chip8::load(std::span<const std::uint8_t> rom)
{
    if (rom.empty()) {
        return std::unexpected{LoadError::empty};
    }
    if (rom.size() > max_rom_size) {
        return std::unexpected{LoadError::too_large};
    }
    reset();
    std::ranges::copy(rom, state_.memory.begin() + program_start);
    return {};
}
```

The constructor's initialiser list stores the quirks and seeds the generator, then calls `reset` so that a newly built machine is immediately usable.

`reset` assigns a fresh `State`, copies the font into low memory, and clears the two bookkeeping members. `std::ranges::copy` copies a whole container to a destination, here the position `font_start` bytes into memory.

`load` checks the size first and refuses anything empty or too large. Because the size is validated before the copy, the copy cannot run past the end of memory. Loading resets the machine, so a ROM always starts from a clean state. To restart a game, load it again.

### Memory Access

```cpp
std::uint8_t Chip8::read(std::size_t address) const
{
    return state_.memory[address % memory_size];
}

void Chip8::write(std::size_t address, std::uint8_t value)
{
    state_.memory[address % memory_size] = value;
}
```

These two functions are the only way the interpreter touches memory, and they are the reason the core cannot be crashed by a ROM. `address % memory_size` forces any address into the range 0 to 4095. An access past the end wraps to the beginning.

Since 4096 is a power of two, the compiler turns the remainder into a single AND with `0xFFF`. There is no division at run time.

Wrapping is a design choice. The alternative is to report a fault on any out-of-range access. Wrapping is simpler, never stops a program that would have limped along on real hardware, and makes the functions **total**: defined for every possible input.

### Fetch

```cpp
Opcode Chip8::fetch()
{
    const std::uint8_t high = read(state_.pc);
    const std::uint8_t low = read(state_.pc + 1u);
    state_.pc = low_word(state_.pc + 2);
    return Opcode{low_word(high << 8 | low)};
}

void Chip8::skip()
{
    state_.pc = low_word(state_.pc + 2);
}
```

`fetch` reads two bytes, advances the program counter by two, and joins the bytes big-endian. The `u` suffix on `1u` makes the constant unsigned, so the sum stays unsigned and matches the parameter type of `read` without a sign conversion.

The order matters: PC moves **before** the instruction executes. Three later pieces depend on that.

- A call saves PC as the return address, and it already points at the instruction after the call.
- A skip adds 2 more, stepping over exactly one instruction. That is all `skip` does.
- An instruction that needs to repeat itself subtracts 2.

### Step

```cpp
std::expected<void, Fault> Chip8::step()
{
    const std::uint16_t address = state_.pc;
    const Opcode op = fetch();
    return execute(op).transform_error(
        [&](FaultKind kind) { return Fault{kind, address, op.raw}; });
}
```

`step` is one turn of the fetch, decode, execute cycle. It remembers where the instruction came from, fetches it, and hands it to `execute`.

`execute` returns `std::expected<void, FaultKind>`: success, or just the kind of failure. `transform_error` leaves a success untouched and converts an error by calling the lambda, which wraps the kind together with the address and opcode into a full `Fault`. The lambda's `[&]` lets it use the local variables `address` and `op`.

### Frames and Timers

```cpp
std::expected<void, Fault> Chip8::run_frame(int instructions)
{
    vblank_wait_ = false;
    for (int count = 0; count < instructions && !vblank_wait_; ++count) {
        if (auto result = step(); !result) {
            return result;
        }
    }
    tick_timers();
    return {};
}

void Chip8::tick_timers()
{
    if (state_.delay_timer > 0) {
        --state_.delay_timer;
    }
    if (state_.sound_timer > 0) {
        --state_.sound_timer;
    }
}
```

`run_frame` is what a frontend calls sixty times per second. It runs a batch of instructions and then ticks the timers once, which keeps the timers at exactly 60 Hz no matter how many instructions are in the batch.

The loop stops early in two situations. If an instruction faults, the fault is returned immediately. If `vblank_wait_` becomes true, the rest of the batch is skipped. The draw instruction sets that flag when the display-wait quirk is active, which limits the machine to one sprite per frame, as on original hardware.

`tick_timers` is public as well, so that a tool which drives the machine one `step` at a time can still advance time.

### Key Input

```cpp
void Chip8::set_key(std::size_t key, bool pressed)
{
    state_.keys[key % key_count] = pressed;
}
```

The frontend calls this when a key changes. The remainder keeps the index in range for any argument, in keeping with the rule that nothing from outside can index out of bounds.

### The Dispatcher

```cpp
std::expected<void, FaultKind> Chip8::execute(Opcode op)
{
    auto& v = state_.v;
    const std::size_t x = op.x();
    const std::size_t y = op.y();

    switch (op.group()) {
    case 0x0:
        return execute_system(op);
    case 0x1:
        state_.pc = op.nnn();
        break;
    case 0x2:
        if (state_.sp == stack_depth) {
            return std::unexpected{FaultKind::stack_overflow};
        }
        state_.stack[state_.sp++] = state_.pc;
        state_.pc = op.nnn();
        break;
    case 0x3:
        if (v[x] == op.nn()) {
            skip();
        }
        break;
    case 0x4:
        if (v[x] != op.nn()) {
            skip();
        }
        break;
    case 0x5:
        if (op.n() != 0) {
            return std::unexpected{FaultKind::unknown_opcode};
        }
        if (v[x] == v[y]) {
            skip();
        }
        break;
    case 0x6:
        v[x] = op.nn();
        break;
    case 0x7:
        v[x] = low_byte(v[x] + op.nn());
        break;
    case 0x8:
        return execute_arithmetic(op);
    case 0x9:
        if (op.n() != 0) {
            return std::unexpected{FaultKind::unknown_opcode};
        }
        if (v[x] != v[y]) {
            skip();
        }
        break;
    case 0xA:
        state_.i = op.nnn();
        break;
    case 0xB:
        state_.pc = low_word(op.nnn() + v[quirks_.jump_uses_vx ? x : 0]);
        break;
    case 0xC:
        v[x] = low_byte(rng_()) & op.nn();
        break;
    case 0xD:
        draw(op);
        break;
    case 0xE:
        return execute_keys(op);
    case 0xF:
        return execute_misc(op);
    }
    return {};
}
```

This is the decoder. It switches on the instruction's top nibble and either handles the instruction on the spot or passes it to a helper for the families that need more room. Reaching the bottom means success, and `return {};` builds the success value.

| Case | Instruction | Notes |
| --- | --- | --- |
| `0x1` | `JP NNN` | Overwrite PC. The next fetch happens at the new address |
| `0x2` | `CALL NNN` | Refuse if the stack is full. Otherwise store PC in the next free slot, bump `sp`, and jump |
| `0x3`, `0x4` | `SE`, `SNE` with a constant | Compare and maybe skip |
| `0x5`, `0x9` | `SE`, `SNE` with a register | The last nibble must be 0. Any other value is not a real instruction |
| `0x6` | `LD VX, NN` | Plain assignment |
| `0x7` | `ADD VX, NN` | The sum is computed in `int`, and `low_byte` wraps it. No flag |
| `0xA` | `LD I, NNN` | Plain assignment |
| `0xB` | `JP V0, NNN` | Adds `V0`, or `VX` under the jump quirk |
| `0xC` | `RND VX, NN` | Take the low byte of the next random number and AND it with the mask |

In the call, `state_.stack[state_.sp++] = state_.pc` does two things in one expression: it writes to slot `sp`, then increases `sp`. The check above it guarantees that the slot exists.

Programs use the random mask to control the range. `C03F` produces a number from 0 to 63, which is a random X coordinate.

### System Instructions

```cpp
std::expected<void, FaultKind> Chip8::execute_system(Opcode op)
{
    switch (op.raw) {
    case 0x00E0:
        state_.display.fill(0);
        break;
    case 0x00EE:
        if (state_.sp == 0) {
            return std::unexpected{FaultKind::stack_underflow};
        }
        state_.pc = state_.stack[--state_.sp];
        break;
    default:
        return std::unexpected{FaultKind::unknown_opcode};
    }
    return {};
}
```

This family is matched on the whole opcode, because both real instructions are fixed bit patterns.

- `00E0` fills the framebuffer with zeros.
- `00EE` refuses to pop an empty stack. Otherwise `--state_.sp` steps back to the most recent entry and reads it into PC.
- Anything else in the family is the old `0NNN` machine-code call, which cannot work outside a COSMAC VIP. It is reported as an unknown opcode.

Call and return are mirror images: one writes then increments, the other decrements then reads.

### Arithmetic and Logic

```cpp
std::expected<void, FaultKind> Chip8::execute_arithmetic(Opcode op)
{
    auto& v = state_.v;
    const std::uint8_t vx = v[op.x()];
    const std::uint8_t vy = v[op.y()];
    std::uint8_t& target = v[op.x()];
    std::uint8_t& flag = v[0xF];

    switch (op.n()) {
    case 0x0:
        target = vy;
        break;
    case 0x1:
        target = vx | vy;
        if (quirks_.logic_resets_vf) {
            flag = 0;
        }
        break;
    case 0x2:
        target = vx & vy;
        if (quirks_.logic_resets_vf) {
            flag = 0;
        }
        break;
    case 0x3:
        target = vx ^ vy;
        if (quirks_.logic_resets_vf) {
            flag = 0;
        }
        break;
    case 0x4:
        target = low_byte(vx + vy);
        flag = vx + vy > 0xFF;
        break;
    case 0x5:
        target = low_byte(vx - vy);
        flag = vx >= vy;
        break;
    case 0x6: {
        const std::uint8_t source = quirks_.shift_uses_vy ? vy : vx;
        target = low_byte(source >> 1);
        flag = source & 0x01;
        break;
    }
    case 0x7:
        target = low_byte(vy - vx);
        flag = vy >= vx;
        break;
    case 0xE: {
        const std::uint8_t source = quirks_.shift_uses_vy ? vy : vx;
        target = low_byte(source << 1);
        flag = low_byte(source >> 7);
        break;
    }
    default:
        return std::unexpected{FaultKind::unknown_opcode};
    }
    return {};
}
```

The first five lines set up everything the cases need, and they encode the two most common CHIP-8 bugs out of existence.

- **Operands are copied first.** `vx` and `vy` are values taken before anything is written. If the instruction names `VF` as an operand, its old value is safely captured.
- **The flag is written last.** `target` and `flag` are references into the register array. Every case writes `target` and then `flag`. If `X` is `F`, both references name the same register and the flag wins, which is what real interpreters do.

With that in place each case is a single line of arithmetic.

| Case | Instruction | Result | Flag |
| --- | --- | --- | --- |
| `0x0` | `LD VX, VY` | `VY` | Unchanged |
| `0x1` | `OR` | Bitwise OR | Zero if the quirk is on |
| `0x2` | `AND` | Bitwise AND | Zero if the quirk is on |
| `0x3` | `XOR` | Bitwise XOR | Zero if the quirk is on |
| `0x4` | `ADD` | Low byte of the sum | 1 if the sum exceeded 255 |
| `0x5` | `SUB` | Low byte of `VX − VY` | 1 if `VX ≥ VY` |
| `0x6` | `SHR` | Source shifted right by one | The lowest bit of the source |
| `0x7` | `SUBN` | Low byte of `VY − VX` | 1 if `VY ≥ VX` |
| `0xE` | `SHL` | Low byte of source shifted left by one | The highest bit of the source |

Integer promotion does real work here. `vx + vy` is an `int` that can reach 510, so comparing it with `0xFF` detects the carry. `vx - vy` can be a negative `int`, and `low_byte` reduces it to the wrapped byte the hardware would produce. A comparison result is a `bool`, which converts to exactly 1 or 0 when stored in the flag.

The subtraction flag is 1 when no borrow occurred. Equal operands produce zero with no borrow, so the comparison is `>=`, not `>`.

For shifts, `source` is `VY` on the original machine and `VX` on later ones. The flag is whichever bit falls off the end: bit 0 for a right shift, bit 7 for a left shift.

### Drawing Sprites

```cpp
void Chip8::draw(Opcode op)
{
    const std::size_t origin_x = state_.v[op.x()] % display_width;
    const std::size_t origin_y = state_.v[op.y()] % display_height;
    std::uint8_t collision = 0;

    for (std::size_t row = 0; row < op.n(); ++row) {
        std::size_t py = origin_y + row;
        if (py >= display_height) {
            if (quirks_.sprites_clip) {
                break;
            }
            py %= display_height;
        }

        const std::uint8_t bits = read(state_.i + row);
        for (std::size_t column = 0; column < 8; ++column) {
            if ((bits & (0x80 >> column)) == 0) {
                continue;
            }
            std::size_t px = origin_x + column;
            if (px >= display_width) {
                if (quirks_.sprites_clip) {
                    break;
                }
                px %= display_width;
            }

            std::uint8_t& pixel = state_.display[py * display_width + px];
            collision |= pixel;
            pixel ^= 1;
        }
    }

    state_.v[0xF] = collision;
    vblank_wait_ = quirks_.display_wait;
}
```

This is the most intricate instruction, so take it in stages, top to bottom.

- **Find the origin.** The coordinates come from two registers and are reduced modulo the screen size. A sprite drawn at X = 70 starts at column 6.
- **Walk the rows.** `op.n()` is the sprite's height. Row `row` of the sprite goes on screen row `origin_y + row`. If that is past the bottom, either stop (clipping) or wrap to the top.
- **Read the row's byte.** The sprite data sits in memory starting at `I`. `I` itself is not modified.
- **Walk the bits.** `0x80 >> column` is a mask with a single 1 that starts at the leftmost bit and moves right. If the sprite's bit is 0, nothing happens for that pixel.
- **Place the pixel.** The same clip-or-wrap choice applies to the right-hand edge. The pixel's index in the flat framebuffer is `py * display_width + px`.
- **Collide and flip.** `collision |= pixel` records a 1 if the pixel was already lit. `pixel ^= 1` flips it.
- **Report.** `VF` is written once at the end, after both coordinate registers have been read. That ordering makes the instruction correct even when `VF` is used as a coordinate.

```text
Drawing the glyph "0" with V0 = 62 and V1 = 30, clipping on.

 sprite        columns 62, 63 are on screen; 64 and 65 are not

 ####          row 30:   ##        (two pixels drawn, two clipped)
 #..#          row 31:   #.        (one pixel drawn, one clipped)
 #..#          row 32:   off the bottom, loop stops
 #..#
 ####
```

The last line sets `vblank_wait_` when the display-wait quirk is on, which ends the current frame's batch of instructions.

### Keypad Instructions

```cpp
std::expected<void, FaultKind> Chip8::execute_keys(Opcode op)
{
    const bool pressed = state_.keys[state_.v[op.x()] % key_count];

    switch (op.nn()) {
    case 0x9E:
        if (pressed) {
            skip();
        }
        break;
    case 0xA1:
        if (!pressed) {
            skip();
        }
        break;
    default:
        return std::unexpected{FaultKind::unknown_opcode};
    }
    return {};
}
```

Both instructions ask about one specific key, the one whose number is in `VX`. The remainder guards against a register holding a value above 15. `EX9E` skips when that key is down, and `EXA1` skips when it is up. Games poll these every frame for movement controls.

### Timers, Memory and the Rest

```cpp
std::expected<void, FaultKind> Chip8::execute_misc(Opcode op)
{
    auto& v = state_.v;
    const std::size_t x = op.x();

    switch (op.nn()) {
    case 0x07:
        v[x] = state_.delay_timer;
        break;
    case 0x0A:
        wait_for_key(x);
        break;
    case 0x15:
        state_.delay_timer = v[x];
        break;
    case 0x18:
        state_.sound_timer = v[x];
        break;
    case 0x1E:
        state_.i = low_word(state_.i + v[x]);
        break;
    case 0x29:
        state_.i = low_word(font_start + (v[x] & 0xF) * glyph_height);
        break;
    case 0x33:
        write(state_.i, low_byte(v[x] / 100));
        write(state_.i + 1u, low_byte(v[x] / 10 % 10));
        write(state_.i + 2u, low_byte(v[x] % 10));
        break;
    case 0x55:
        for (std::size_t r = 0; r <= x; ++r) {
            write(state_.i + r, v[r]);
        }
        if (quirks_.memory_increments_i) {
            state_.i = low_word(state_.i + x + 1);
        }
        break;
    case 0x65:
        for (std::size_t r = 0; r <= x; ++r) {
            v[r] = read(state_.i + r);
        }
        if (quirks_.memory_increments_i) {
            state_.i = low_word(state_.i + x + 1);
        }
        break;
    default:
        return std::unexpected{FaultKind::unknown_opcode};
    }
    return {};
}
```

The `F` family is selected by its low byte.

| Case | Instruction | What the code does |
| --- | --- | --- |
| `0x07` | `LD VX, DT` | Copy the delay timer into a register |
| `0x0A` | `LD VX, K` | Delegate to `wait_for_key` |
| `0x15` | `LD DT, VX` | Set the delay timer |
| `0x18` | `LD ST, VX` | Set the sound timer |
| `0x1E` | `ADD I, VX` | Add to the index register. `VF` is not touched |
| `0x29` | `LD F, VX` | Each glyph is `glyph_height` bytes, so digit *d* lives at `font_start + d * 5`. Only the low nibble of the register is used |
| `0x33` | `LD B, VX` | Write three decimal digits using the division and remainder shown in the foundations |
| `0x55` | `LD [I], VX` | Copy `V0` through `VX` into memory |
| `0x65` | `LD VX, [I]` | Copy memory into `V0` through `VX` |

The two bulk instructions include register `X` itself, so the loop condition is `r <= x`. Using `<` is a classic bug that leaves the last register untouched. Under the original behaviour, `I` then advances by the number of registers transferred, `x + 1`.

All memory access goes through `read` and `write`, so an `I` near the top of memory wraps instead of overflowing.

### Waiting for a Key

```cpp
void Chip8::wait_for_key(std::size_t x)
{
    if (awaited_key_ && !state_.keys[*awaited_key_]) {
        state_.v[x] = *awaited_key_;
        awaited_key_.reset();
        return;
    }
    if (!awaited_key_) {
        const auto pressed = std::ranges::find(state_.keys, true);
        if (pressed != state_.keys.end()) {
            awaited_key_ = low_byte(pressed - state_.keys.begin());
        }
    }
    state_.pc = low_word(state_.pc - 2);
}

} // namespace chip8
```

`FX0A` is the only instruction that blocks. The interpreter must not actually stop, because timers have to keep counting and the window has to stay responsive. The solution is to make the instruction **repeat itself**: `state_.pc - 2` moves PC back onto the same instruction, so the next `step` executes it again.

The original machine registered a key on release, not on press, and well-behaved programs depend on it. The function therefore works in two phases, remembered between calls in `awaited_key_`.

| Phase | Condition | Action |
| --- | --- | --- |
| Waiting for a press | No key remembered | Look for any key that is down. If found, remember it. Repeat the instruction |
| Waiting for release | A key is remembered and still down | Repeat the instruction |
| Done | A key is remembered and now up | Store its number in `VX`, forget it, and let PC move on |

`std::optional<std::uint8_t>` is either empty or holds a key number. `std::ranges::find` returns the position of the first `true` in the key array, and subtracting the array's start turns that position into an index.

The final line of the listing closes the `chip8` namespace and ends the file.

### File Checklist

```text
src/chip8.hpp                         src/chip8.cpp

  #pragma once, includes                includes
  namespace chip8 {                     namespace chip8 {
    constants                             namespace {
    Quirks                                  font
    Framebuffer, State                      low_byte, low_word
    LoadError, FaultKind, Fault           }
    to_string (two overloads)             Chip8::Chip8, reset, load
    class Chip8                           read, write
  }                                       fetch, skip
                                          step
                                          run_frame, tick_timers
                                          set_key
                                          execute
                                          execute_system
                                          execute_arithmetic
                                          draw
                                          execute_keys
                                          execute_misc
                                          wait_for_key
                                        }
```

The core is complete. It is about 600 lines across three files, has no dependencies, and cannot yet show you anything. The next steps fix that without writing a single line of graphics code.

## A Disassembler

A **disassembler** translates machine instructions back into text a person can read. Build it before you run anything. When the emulator misbehaves, and it will, being able to see which instruction is executing is the difference between a five-minute fix and a lost evening.

Create `src/disassembler.hpp`.

```cpp
#pragma once

#include <cstdint>
#include <string>

namespace chip8 {

[[nodiscard]] std::string disassemble(std::uint16_t opcode);

} // namespace chip8
```

Create `src/disassembler.cpp`.

```cpp
#include "disassembler.hpp"

#include "opcode.hpp"

#include <array>
#include <format>
#include <string_view>

namespace chip8 {

namespace {

constexpr std::array<std::string_view, 16> arithmetic_names{
    "LD", "OR", "AND", "XOR", "ADD", "SUB", "SHR", "SUBN",
    "",   "",   "",    "",    "",    "",    "SHL", "",
};

} // namespace

std::string disassemble(std::uint16_t opcode)
{
    const Opcode op{opcode};
    const unsigned x = op.x();
    const unsigned y = op.y();
    const unsigned n = op.n();
    const unsigned nn = op.nn();
    const unsigned nnn = op.nnn();

    switch (op.group()) {
    case 0x0:
        if (opcode == 0x00E0) {
            return "CLS";
        }
        if (opcode == 0x00EE) {
            return "RET";
        }
        return std::format("SYS  {:03X}", nnn);
    case 0x1:
        return std::format("JP   {:03X}", nnn);
    case 0x2:
        return std::format("CALL {:03X}", nnn);
    case 0x3:
        return std::format("SE   V{:X}, {:02X}", x, nn);
    case 0x4:
        return std::format("SNE  V{:X}, {:02X}", x, nn);
    case 0x5:
        if (n == 0) {
            return std::format("SE   V{:X}, V{:X}", x, y);
        }
        break;
    case 0x6:
        return std::format("LD   V{:X}, {:02X}", x, nn);
    case 0x7:
        return std::format("ADD  V{:X}, {:02X}", x, nn);
    case 0x8:
        if (!arithmetic_names[n].empty()) {
            return std::format("{:<5}V{:X}, V{:X}", arithmetic_names[n], x, y);
        }
        break;
    case 0x9:
        if (n == 0) {
            return std::format("SNE  V{:X}, V{:X}", x, y);
        }
        break;
    case 0xA:
        return std::format("LD   I, {:03X}", nnn);
    case 0xB:
        return std::format("JP   V0, {:03X}", nnn);
    case 0xC:
        return std::format("RND  V{:X}, {:02X}", x, nn);
    case 0xD:
        return std::format("DRW  V{:X}, V{:X}, {:X}", x, y, n);
    case 0xE:
        if (nn == 0x9E) {
            return std::format("SKP  V{:X}", x);
        }
        if (nn == 0xA1) {
            return std::format("SKNP V{:X}", x);
        }
        break;
    case 0xF:
        switch (nn) {
        case 0x07:
            return std::format("LD   V{:X}, DT", x);
        case 0x0A:
            return std::format("LD   V{:X}, K", x);
        case 0x15:
            return std::format("LD   DT, V{:X}", x);
        case 0x18:
            return std::format("LD   ST, V{:X}", x);
        case 0x1E:
            return std::format("ADD  I, V{:X}", x);
        case 0x29:
            return std::format("LD   F, V{:X}", x);
        case 0x33:
            return std::format("LD   B, V{:X}", x);
        case 0x55:
            return std::format("LD   [I], V{:X}", x);
        case 0x65:
            return std::format("LD   V{:X}, [I]", x);
        default:
            break;
        }
        break;
    }
    return std::format("DW   {:04X}", opcode);
}

} // namespace chip8
```

The structure mirrors the interpreter: decode with `Opcode`, switch on the family, and produce a result. Here the result is a string instead of a change to the machine.

`std::format` builds text from a pattern. Inside the braces, `X` means uppercase hexadecimal, a leading `0` with a width pads with zeros, and `<5` left-aligns in five columns.

| Pattern | Input | Output |
| --- | --- | --- |
| `{:X}` | 10 | `A` |
| `{:02X}` | 10 | `0A` |
| `{:03X}` | 0x2F0 | `2F0` |
| `{:04X}` | 0xE0 | `00E0` |
| `{:<5}` | `"OR"` | `OR` followed by three spaces |

The nine arithmetic instructions differ only in their name, so a lookup table indexed by the last nibble replaces nine nearly identical cases. Empty entries mark the nibbles that are not instructions.

Any bit pattern that is not a valid instruction falls through to the last line and is printed as `DW`, short for "define word". That is an assembler convention for raw data. Programs contain sprite bytes mixed in with their code, and a disassembler should show those instead of failing.

## Running Without a Window

### The Headless Runner

This tool loads a ROM, runs it for a number of frames, and prints the screen as text. It has two extra modes: one lists the program, the other prints every instruction as it executes.

Create `tools/headless.cpp`, starting with its helpers.

```cpp
#include "chip8.hpp"
#include "disassembler.hpp"

#include <charconv>
#include <cstdlib>
#include <format>
#include <fstream>
#include <iostream>
#include <iterator>
#include <string>
#include <string_view>
#include <vector>

namespace {

std::expected<std::vector<std::uint8_t>, std::string> read_file(const std::string& path)
{
    std::ifstream file{path, std::ios::binary};
    if (!file) {
        return std::unexpected{std::format("cannot open '{}'", path)};
    }
    return std::vector<std::uint8_t>(std::istreambuf_iterator<char>{file}, {});
}

void print_display(const chip8::Framebuffer& display)
{
    std::string text;
    for (std::size_t y = 0; y < chip8::display_height; ++y) {
        for (std::size_t x = 0; x < chip8::display_width; ++x) {
            text += display[y * chip8::display_width + x] ? '#' : '.';
        }
        text += '\n';
    }
    std::cout << text;
}

std::uint16_t opcode_at(const chip8::State& state, std::size_t address)
{
    const std::uint8_t high = state.memory[address % chip8::memory_size];
    const std::uint8_t low = state.memory[(address + 1) % chip8::memory_size];
    return static_cast<std::uint16_t>(high << 8 | low);
}

void list_program(const chip8::State& state, std::size_t size)
{
    for (std::size_t address = chip8::program_start;
         address < chip8::program_start + size; address += 2) {
        const std::uint16_t opcode = opcode_at(state, address);
        std::cout << std::format("{:03X}  {:04X}  {}\n", address, opcode,
                                 chip8::disassemble(opcode));
    }
}

void report(const chip8::Fault& fault)
{
    std::cerr << std::format("fault: {} (opcode {:04X} at {:03X})\n",
                             to_string(fault.kind), fault.opcode, fault.pc);
}

} // namespace
```

| Function | Purpose |
| --- | --- |
| `read_file` | Load a whole file into a vector of bytes, or return a message saying why not |
| `print_display` | Print the framebuffer as 32 lines of 64 characters, `#` for lit and `.` for dark |
| `opcode_at` | Read the big-endian instruction at an address from a `State` |
| `list_program` | Disassemble every two bytes of the loaded ROM in order |
| `report` | Print a fault with its opcode and address |

`std::ios::binary` matters. Without it, Windows opens files in text mode, which alters certain byte values on the way in and corrupts the ROM. Always open ROMs in binary mode.

`std::istreambuf_iterator` walks the file one byte at a time, and the vector's constructor copies everything between the start iterator and the default-constructed end iterator. It is a compact way to read a small file.

Notice that these helpers use only `machine.state()`. The core's read-only view is enough to build tools on top of it.

Now the program itself.

```cpp
int main(int argc, char* argv[])
{
    if (argc < 2) {
        std::cerr << "usage: chip8_headless <rom> [frames] [--trace] [--list]\n";
        return EXIT_FAILURE;
    }

    int frames = 60;
    bool trace = false;
    bool list = false;
    for (int n = 2; n < argc; ++n) {
        const std::string_view argument = argv[n];
        if (argument == "--trace") {
            trace = true;
        } else if (argument == "--list") {
            list = true;
        } else {
            std::from_chars(argument.data(), argument.data() + argument.size(), frames);
        }
    }

    const auto rom = read_file(argv[1]);
    if (!rom) {
        std::cerr << "error: " << rom.error() << '\n';
        return EXIT_FAILURE;
    }

    chip8::Chip8 machine;
    if (const auto loaded = machine.load(*rom); !loaded) {
        std::cerr << "error: " << to_string(loaded.error()) << '\n';
        return EXIT_FAILURE;
    }

    if (list) {
        list_program(machine.state(), rom->size());
        return EXIT_SUCCESS;
    }

    constexpr int instructions_per_frame = 11;
    for (int frame = 0; frame < frames; ++frame) {
        for (int count = 0; count < instructions_per_frame; ++count) {
            if (trace) {
                const chip8::State& state = machine.state();
                const std::uint16_t opcode = opcode_at(state, state.pc);
                std::cout << std::format("{:03X}  {:04X}  {}\n", state.pc, opcode,
                                         chip8::disassemble(opcode));
            }
            if (const auto result = machine.step(); !result) {
                report(result.error());
                return EXIT_FAILURE;
            }
        }
        machine.tick_timers();
    }

    print_display(machine.state().display);
    return EXIT_SUCCESS;
}
```

The argument loop accepts the two switches and treats anything else as a frame count. `std::from_chars` converts text to a number without locales or exceptions. If the text is not a number, `frames` keeps its default.

The run loop steps the machine by hand, eleven instructions per frame, so that it can print each instruction before executing it. It calls `tick_timers` itself after each batch. This tool does not apply display-wait pacing, which is fine for inspection.

On a fault the program prints what happened and exits with a failure code. Otherwise it prints the final screen.

### A Tool for Writing ROMs

A ROM is a binary file, and text editors cannot write those. This small tool converts readable hex, with comments, into bytes.

Create `tools/hex2rom.cpp`.

```cpp
#include <cctype>
#include <charconv>
#include <cstdint>
#include <cstdlib>
#include <fstream>
#include <iostream>
#include <string>

int main(int argc, char* argv[])
{
    if (argc != 3) {
        std::cerr << "usage: hex2rom <input.hex> <output.ch8>\n";
        return EXIT_FAILURE;
    }

    std::ifstream input{argv[1]};
    std::ofstream output{argv[2], std::ios::binary};
    if (!input || !output) {
        std::cerr << "error: cannot open files\n";
        return EXIT_FAILURE;
    }

    std::string digits;
    for (std::string line; std::getline(input, line);) {
        for (const char c : line.substr(0, line.find(';'))) {
            if (std::isxdigit(static_cast<unsigned char>(c))) {
                digits += c;
            }
        }
    }
    if (digits.size() % 2 != 0) {
        std::cerr << "error: odd number of hex digits\n";
        return EXIT_FAILURE;
    }

    for (std::size_t n = 0; n < digits.size(); n += 2) {
        std::uint8_t byte{};
        std::from_chars(digits.data() + n, digits.data() + n + 2, byte, 16);
        output.put(static_cast<char>(byte));
    }
    return EXIT_SUCCESS;
}
```

For each line, everything from the first `;` onward is discarded as a comment. From what remains, only hexadecimal digits are kept, so spaces and tabs are free-form. Every pair of digits becomes one byte.

`std::isxdigit` must be given an `unsigned char` value. Passing a plain `char` that happens to be negative is undefined behaviour, hence the cast. The output file is opened in binary mode for the same reason the reader was.

### First Build

Only the core and the tools exist so far, so switch the other targets off.

```sh
cmake -S . -B build -DCHIP8_BUILD_FRONTEND=OFF -DCHIP8_BUILD_TESTS=OFF
cmake --build build
```

The first command reads `CMakeLists.txt` and generates build files in a `build` directory. The second compiles. With a Visual Studio generator the programs land in `build\Debug\` instead of `build/`.

If the compiler reports warnings, fix them now. The project is meant to build with none.

### Your First ROM

This program shows a hex digit in the middle of the screen. Press a key and it beeps and shows that key's digit.

Create `roms/keys.hex`.

```text
00E0    ; 200  CLS
6000    ; 202  LD   V0, 00
611E    ; 204  LD   V1, 1E
620D    ; 206  LD   V2, 0D
F029    ; 208  LD   F, V0
D125    ; 20A  DRW  V1, V2, 5
F30A    ; 20C  LD   V3, K
D125    ; 20E  DRW  V1, V2, 5
8030    ; 210  LD   V0, V3
6404    ; 212  LD   V4, 04
F418    ; 214  LD   ST, V4
1208    ; 216  JP   208
```

The left column is the program. The comments give each instruction's address and mnemonic.

| Address | What happens |
| --- | --- |
| `200` | Clear the screen |
| `202`–`206` | `V0` is the digit to show. `V1` and `V2` are the X and Y position, 30 and 13 |
| `208` | Point `I` at the font glyph for the digit in `V0` |
| `20A` | Draw the 5-row glyph |
| `20C` | Wait for a key and put its number in `V3` |
| `20E` | Draw the same glyph in the same place, which erases it |
| `210` | The key number becomes the new digit |
| `212`–`214` | Start a 4-tick beep, about a fifteenth of a second |
| `216` | Jump back to `208` and draw the new digit |

Assemble it and look at what the machine sees.

```sh
./build/hex2rom roms/keys.hex roms/keys.ch8
./build/chip8_headless roms/keys.ch8 --list
```

```text
200  00E0  CLS
202  6000  LD   V0, 00
204  611E  LD   V1, 1E
206  620D  LD   V2, 0D
208  F029  LD   F, V0
20A  D125  DRW  V1, V2, 5
20C  F30A  LD   V3, K
20E  D125  DRW  V1, V2, 5
210  8030  LD   V0, V3
212  6404  LD   V4, 04
214  F418  LD   ST, V4
216  1208  JP   208
```

Your disassembler has reproduced the comments you wrote by hand. Now run it for two frames.

```sh
./build/chip8_headless roms/keys.ch8 2
```

The output is 32 lines. The middle of it looks like this.

```text
................................................................
..............................####..............................
..............................#..#..............................
..............................#..#..............................
..............................#..#..............................
..............................####..............................
................................................................
```

That zero was fetched, decoded and drawn by a computer you wrote. Finally, watch it think.

```sh
./build/chip8_headless roms/keys.ch8 1 --trace
```

```text
200  00E0  CLS
202  6000  LD   V0, 00
204  611E  LD   V1, 1E
206  620D  LD   V2, 0D
208  F029  LD   F, V0
20A  D125  DRW  V1, V2, 5
20C  F30A  LD   V3, K
20C  F30A  LD   V3, K
20C  F30A  LD   V3, K
20C  F30A  LD   V3, K
20C  F30A  LD   V3, K
```

The address stops advancing at `20C`. That is the wait-for-key instruction repeating itself, exactly as designed. There is no keyboard in this tool, so it waits forever.

### A Second ROM: Animation and Timing

This one moves a ball across the screen, and it demonstrates the idiom every CHIP-8 game uses to control its speed.

Create `roms/ball.hex`.

```text
6000    ; 200  LD   V0, 00
620E    ; 202  LD   V2, 0E
A218    ; 204  LD   I, 218
D024    ; 206  DRW  V0, V2, 4
6103    ; 208  LD   V1, 03
F115    ; 20A  LD   DT, V1
F107    ; 20C  LD   V1, DT
3100    ; 20E  SE   V1, 00
120C    ; 210  JP   20C
D024    ; 212  DRW  V0, V2, 4
7001    ; 214  ADD  V0, 01
1206    ; 216  JP   206
60F0    ; 218  sprite rows 1-2
F060    ; 21A  sprite rows 3-4
```

| Address | What happens |
| --- | --- |
| `200`–`204` | X starts at 0, Y is 14, and `I` points at the sprite stored at the end of the program |
| `206` | Draw the ball |
| `208`–`20A` | Set the delay timer to 3 |
| `20C`–`210` | Read the timer. If it is zero, skip the jump and continue. Otherwise jump back and read it again |
| `212` | Draw again to erase |
| `214` | Move one pixel right |
| `216` | Loop |
| `218`–`21B` | Four bytes of sprite data: `60 F0 F0 60` |

Three lessons are packed into these 28 bytes.

- **The delay loop.** Instructions `20C` to `210` spin until three timer ticks have passed. The ball therefore moves one pixel every 3/60 of a second, whether the interpreter runs 500 or 5000 instructions per second. This is why the timers must be driven by real time and not by instruction count.
- **Data lives with code.** The sprite sits directly after the last instruction. Nothing marks it as data. The program simply never jumps there.
- **Wrapping does the work.** `V0` counts up past 255 and wraps to 0, and the draw instruction reduces the coordinate modulo 64, so the ball re-enters from the left with no extra code.

Assemble and list it.

```sh
./build/hex2rom roms/ball.hex roms/ball.ch8
./build/chip8_headless roms/ball.ch8 --list
```

```text
200  6000  LD   V0, 00
202  620E  LD   V2, 0E
204  A218  LD   I, 218
206  D024  DRW  V0, V2, 4
208  6103  LD   V1, 03
20A  F115  LD   DT, V1
20C  F107  LD   V1, DT
20E  3100  SE   V1, 00
210  120C  JP   20C
212  D024  DRW  V0, V2, 4
214  7001  ADD  V0, 01
216  1206  JP   206
218  60F0  LD   V0, F0
21A  F060  DW   F060
```

Look at the last two lines. The lister has no way to know that `60F0` is a picture of a ball. It happens to be a valid instruction, so it is printed as one. `F060` is not valid, so it appears as data. Keep this in mind whenever you read a listing: a simple disassembler shows what the bytes would mean **if** they were executed.

Run it for 30 frames and the ball has moved about nine pixels.

```sh
./build/chip8_headless roms/ball.ch8 30
```

```text
................................................................
..........##....................................................
.........####...................................................
.........####...................................................
..........##....................................................
................................................................
```

### The Same Program in a Higher-Level Language

Nobody writes large CHIP-8 programs in raw hex today. The usual tool is Octo, which offers readable syntax, labels and a built-in emulator. For comparison, here is the key-display program in Octo's language.

```text
: main
    clear
    v0 := 0
    v1 := 30
    v2 := 13
    loop
        i := hex v0
        sprite v1 v2 5
        v3 := key
        sprite v1 v2 5
        v0 := v3
        v4 := 4
        buzzer := v4
    again
```

Each line corresponds to one instruction in the hex file. Writing a few programs by hand, as you just did, is still the fastest way to understand the machine from the inside.

## Testing the Core

### Why Test This Way

Games make poor test cases. When a game misbehaves, the symptom appears thousands of instructions after the cause, and nothing tells you which of 35 instructions is wrong.

A **unit test** runs one small piece with known inputs and checks the outputs. For an emulator, the ideal unit test is a program of two or three instructions.

- It is fast. The whole suite in this section runs in a few milliseconds.
- It is precise. A failure names the instruction and the exact value that was wrong.
- It is permanent. Once a bug is fixed and tested, it cannot quietly return.

These tests are **black-box** tests: they use only the public interface of the core. They load a real program, step it, and inspect `state()`. They never poke private members. That keeps the tests honest, because they exercise the same paths a game does, and it leaves you free to rewrite the inside of the core later without touching a single test.

The tests use Catch2, which the build script downloads automatically.

| Catch2 feature | Meaning |
| --- | --- |
| `TEST_CASE("name")` | One independent test |
| `SECTION("name")` | A branch inside a test. The test case is re-run from the top once per section |
| `CHECK(expr)` | Record a failure if false, then keep going |
| `REQUIRE(expr)` | Record a failure if false and abandon this test, because nothing after it makes sense |
| `CHECK_FALSE`, `REQUIRE_FALSE` | The same, expecting false |

### Scaffolding

Create `tests/chip8_tests.cpp`.

```cpp
#include "chip8.hpp"
#include "disassembler.hpp"

#include <catch2/catch_test_macros.hpp>

#include <algorithm>
#include <cstdint>
#include <initializer_list>
#include <vector>

using chip8::Chip8;
using chip8::FaultKind;
using chip8::LoadError;
using chip8::Quirks;

namespace {

using Program = std::initializer_list<std::uint16_t>;

std::vector<std::uint8_t> assemble(Program program)
{
    std::vector<std::uint8_t> rom;
    for (const std::uint16_t opcode : program) {
        rom.push_back(static_cast<std::uint8_t>(opcode >> 8));
        rom.push_back(static_cast<std::uint8_t>(opcode & 0xFF));
    }
    return rom;
}

Chip8 boot(Program program, Quirks quirks = Quirks::cosmac_vip())
{
    Chip8 machine{quirks};
    REQUIRE(machine.load(assemble(program)).has_value());
    return machine;
}

void step(Chip8& machine, int count)
{
    for (int n = 0; n < count; ++n) {
        REQUIRE(machine.step().has_value());
    }
}

Chip8 run(Program program, Quirks quirks = Quirks::cosmac_vip())
{
    Chip8 machine = boot(program, quirks);
    step(machine, static_cast<int>(program.size()));
    return machine;
}

bool pixel(const Chip8& machine, std::size_t x, std::size_t y)
{
    return machine.state().display[y * chip8::display_width + x] != 0;
}

std::size_t lit_pixels(const Chip8& machine)
{
    const auto& display = machine.state().display;
    return static_cast<std::size_t>(std::ranges::count(display, 1));
}

} // namespace
```

| Helper | Purpose |
| --- | --- |
| `Program` | A list of opcodes written the way they appear in the specification |
| `assemble` | Split each 16-bit opcode into two bytes, high byte first |
| `boot` | Build a machine, load a program, and insist that loading worked |
| `step` | Execute a number of instructions and insist that none faulted |
| `run` | `boot`, then execute one instruction per opcode. Right for programs that run straight through |
| `pixel` | Whether the pixel at a coordinate is lit |
| `lit_pixels` | How many pixels are lit in total |

With these, a test reads almost like the specification: `run({0x60FF, 0x6102, 0x8014})` means "load 255 into `V0`, load 2 into `V1`, add them".

### A Fresh Machine

```cpp
TEST_CASE("a fresh machine starts at 0x200 with the font installed")
{
    const Chip8 machine;
    const auto& state = machine.state();

    CHECK(state.pc == 0x200);
    CHECK(state.sp == 0);
    CHECK(state.i == 0);
    CHECK(state.memory[chip8::font_start] == 0xF0);
    CHECK(state.memory[chip8::font_start + 79] == 0x80);
    CHECK(lit_pixels(machine) == 0);
}
```

```cpp
TEST_CASE("load validates the ROM size")
{
    Chip8 machine;

    CHECK(machine.load({}).error() == LoadError::empty);
    CHECK(machine.load(std::vector<std::uint8_t>(chip8::max_rom_size + 1)).error() ==
          LoadError::too_large);
    CHECK(machine.load(std::vector<std::uint8_t>(chip8::max_rom_size, 0xAA)).has_value());
    CHECK(machine.state().memory[0x200] == 0xAA);
    CHECK(machine.state().memory[0xFFF] == 0xAA);
}
```

The first test pins down the power-on state, including the first and last bytes of the font. The second checks both rejection paths and then the boundary: a ROM of exactly the maximum size must load, and its last byte must land on the last byte of memory. Boundary values are where off-by-one errors live, so always test the largest and smallest legal inputs.

### Control Flow

```cpp
TEST_CASE("2NNN and 00EE call and return")
{
    Chip8 machine = boot({0x2206, 0x0000, 0x0000, 0x00EE});

    step(machine, 1);
    CHECK(machine.state().pc == 0x206);
    CHECK(machine.state().sp == 1);
    CHECK(machine.state().stack[0] == 0x202);

    step(machine, 1);
    CHECK(machine.state().pc == 0x202);
    CHECK(machine.state().sp == 0);
}
```

The program calls address `0x206`, where a return instruction waits. After the call, PC is at the target, one stack slot is in use, and that slot holds the address of the instruction after the call. After the return, everything is back.

```cpp
TEST_CASE("stack misuse and unknown opcodes raise faults")
{
    SECTION("return with an empty stack")
    {
        Chip8 machine = boot({0x00EE});
        const auto result = machine.step();
        REQUIRE_FALSE(result.has_value());
        CHECK(result.error().kind == FaultKind::stack_underflow);
    }

    SECTION("unbounded recursion")
    {
        Chip8 machine = boot({0x2200});
        step(machine, static_cast<int>(chip8::stack_depth));
        const auto result = machine.step();
        REQUIRE_FALSE(result.has_value());
        CHECK(result.error().kind == FaultKind::stack_overflow);
    }

    SECTION("unknown opcode reports where it happened")
    {
        Chip8 machine = boot({0x6001, 0xF0FF});
        step(machine, 1);
        const auto result = machine.step();
        REQUIRE_FALSE(result.has_value());
        CHECK(result.error().kind == FaultKind::unknown_opcode);
        CHECK(result.error().pc == 0x202);
        CHECK(result.error().opcode == 0xF0FF);
    }
}
```

Each section provokes one fault. The recursion case is a program whose only instruction calls itself: sixteen calls succeed and the seventeenth must fail. The last section checks that a fault carries the right address and opcode.

Testing the failure paths is as important as testing the successes. They are the paths that protect you from bad ROMs.

### Arithmetic and Flags

```cpp
TEST_CASE("8XY4 adds and reports carry in VF")
{
    SECTION("no carry")
    {
        const Chip8 machine = run({0x6010, 0x6120, 0x8014});
        CHECK(machine.state().v[0] == 0x30);
        CHECK(machine.state().v[0xF] == 0);
    }

    SECTION("carry wraps the result")
    {
        const Chip8 machine = run({0x60FF, 0x6102, 0x8014});
        CHECK(machine.state().v[0] == 0x01);
        CHECK(machine.state().v[0xF] == 1);
    }

    SECTION("VF as the destination keeps the flag, not the sum")
    {
        const Chip8 machine = run({0x6FFF, 0x6102, 0x8F14});
        CHECK(machine.state().v[0xF] == 1);
    }

    SECTION("VF as an operand is read before the flag is written")
    {
        const Chip8 machine = run({0x6FFF, 0x6002, 0x80F4});
        CHECK(machine.state().v[0] == 0x01);
        CHECK(machine.state().v[0xF] == 1);
    }
}
```

The last two sections are the ones that catch real bugs. In the third, `VF` is the destination, and the flag must survive instead of the sum. In the fourth, `VF` is an operand, and its old value, 255, must be used in the sum before the flag overwrites it.

```cpp
TEST_CASE("shifts follow the selected quirk")
{
    SECTION("COSMAC VIP shifts VY into VX")
    {
        const Chip8 right = run({0x6000, 0x6105, 0x8016}, Quirks::cosmac_vip());
        CHECK(right.state().v[0] == 0x02);
        CHECK(right.state().v[1] == 0x05);
        CHECK(right.state().v[0xF] == 1);

        const Chip8 left = run({0x6000, 0x6181, 0x801E}, Quirks::cosmac_vip());
        CHECK(left.state().v[0] == 0x02);
        CHECK(left.state().v[0xF] == 1);
    }

    SECTION("SUPER-CHIP shifts VX in place")
    {
        const Chip8 right = run({0x6004, 0x61FF, 0x8016}, Quirks::super_chip());
        CHECK(right.state().v[0] == 0x02);
        CHECK(right.state().v[0xF] == 0);

        const Chip8 left = run({0x6040, 0x61FF, 0x801E}, Quirks::super_chip());
        CHECK(left.state().v[0] == 0x80);
        CHECK(left.state().v[0xF] == 0);
    }
}
```

Each quirk gets a test under both settings. Under the original rules `V1` supplies the value and remains unchanged. Under the later rules `V1` is ignored entirely, which the test proves by loading it with `0xFF` and showing that it has no effect.

### Drawing

```cpp
TEST_CASE("DXYN draws with XOR and reports collisions")
{
    Chip8 machine = boot({0x6002, 0x6103, 0xF229, 0xD015, 0xD015});
    step(machine, 4);

    CHECK(lit_pixels(machine) == 14);
    CHECK(pixel(machine, 2, 3));
    CHECK(pixel(machine, 5, 3));
    CHECK_FALSE(pixel(machine, 3, 4));
    CHECK(machine.state().v[0xF] == 0);

    step(machine, 1);
    CHECK(lit_pixels(machine) == 0);
    CHECK(machine.state().v[0xF] == 1);
}
```

`V2` is never set, so it is still zero and `F229` selects the glyph for "0". That glyph has 14 lit pixels. The test checks two corners and the hollow centre. Drawing the same sprite again must erase every pixel and report a collision.

```cpp
TEST_CASE("DXYN clips or wraps at the edges depending on the quirk")
{
    SECTION("clipping drops what falls off the screen")
    {
        const Chip8 machine = run({0x603E, 0x611E, 0xF229, 0xD015}, Quirks::cosmac_vip());
        CHECK(lit_pixels(machine) == 3);
        CHECK(pixel(machine, 62, 30));
        CHECK(pixel(machine, 63, 30));
        CHECK(pixel(machine, 62, 31));
        CHECK_FALSE(pixel(machine, 0, 0));
    }

    SECTION("wrapping continues on the opposite edge")
    {
        const Chip8 machine = run({0x603E, 0x611E, 0xF229, 0xD015}, Quirks::xo_chip());
        CHECK(lit_pixels(machine) == 14);
        CHECK(pixel(machine, 1, 30));
        CHECK(pixel(machine, 62, 0));
        CHECK(pixel(machine, 1, 2));
    }
}
```

The same glyph is drawn at (62, 30), where only a 2 × 2 corner of the screen remains. With clipping, exactly three pixels appear. With wrapping, all 14 appear, spread across four corners of the screen.

### Keys

```cpp
TEST_CASE("EX9E and EXA1 test the key named by VX")
{
    Chip8 machine = boot({0x6007, 0xE09E, 0xE0A1, 0x0000, 0xE09E, 0x0000, 0xE0A1});

    step(machine, 2);
    CHECK(machine.state().pc == 0x204);
    step(machine, 1);
    CHECK(machine.state().pc == 0x208);

    machine.set_key(0x7, true);
    step(machine, 1);
    CHECK(machine.state().pc == 0x20C);
    step(machine, 1);
    CHECK(machine.state().pc == 0x20E);
}
```

```cpp
TEST_CASE("FX0A waits for a key to be pressed and then released")
{
    Chip8 machine = boot({0xF50A, 0x6001});

    step(machine, 3);
    CHECK(machine.state().pc == 0x200);

    machine.set_key(0xB, true);
    step(machine, 3);
    CHECK(machine.state().pc == 0x200);
    CHECK(machine.state().v[5] == 0);

    machine.set_key(0xB, false);
    step(machine, 1);
    CHECK(machine.state().pc == 0x202);
    CHECK(machine.state().v[5] == 0xB);
}
```

The second test walks through all three phases of the wait. With no key, PC stays put. With the key held, PC still stays put and the register is still empty. Only on release does the register receive the key and PC move on.

### Timers and Memory

```cpp
TEST_CASE("timers count down once per tick and stop at zero")
{
    Chip8 machine = run({0x6002, 0xF015, 0xF018, 0xF107});
    CHECK(machine.state().v[1] == 2);
    CHECK(machine.sound_active());

    machine.tick_timers();
    machine.tick_timers();
    CHECK(machine.state().delay_timer == 0);
    CHECK_FALSE(machine.sound_active());

    machine.tick_timers();
    CHECK(machine.state().delay_timer == 0);
    CHECK(machine.state().sound_timer == 0);
}
```

```cpp
TEST_CASE("FX55 and FX65 copy registers and follow the memory quirk")
{
    SECTION("COSMAC VIP advances I")
    {
        const Chip8 machine = run({0x6011, 0x6122, 0x6233, 0xA300, 0xF255, 0x6000, 0x6100,
                                   0x6200, 0xA300, 0xF165});
        CHECK(machine.state().memory[0x300] == 0x11);
        CHECK(machine.state().memory[0x302] == 0x33);
        CHECK(machine.state().v[0] == 0x11);
        CHECK(machine.state().v[1] == 0x22);
        CHECK(machine.state().v[2] == 0x00);
        CHECK(machine.state().i == 0x302);
    }

    SECTION("SUPER-CHIP leaves I alone")
    {
        const Chip8 machine = run({0x6011, 0xA300, 0xF255}, Quirks::super_chip());
        CHECK(machine.state().i == 0x300);
    }
}
```

```cpp
TEST_CASE("memory access wraps instead of leaving the address space")
{
    const Chip8 machine = run({0x60AB, 0x61CD, 0xAFFF, 0xF155});
    CHECK(machine.state().memory[0xFFF] == 0xAB);
    CHECK(machine.state().memory[0x000] == 0xCD);
}
```

The last test is a safety test. It sets `I` to the final byte of memory and stores two registers. The second one must wrap around to address zero. Under AddressSanitizer, an implementation that wrote past the array would abort right here.

### Frames

```cpp
TEST_CASE("run_frame executes a batch and ticks the timers once")
{
    Chip8 machine = boot({0x6005, 0xF015, 0x1204});
    REQUIRE(machine.run_frame(10).has_value());
    CHECK(machine.state().delay_timer == 4);
    CHECK(machine.state().pc == 0x204);
}

TEST_CASE("display wait allows one sprite per frame")
{
    const Program program = {0xF029, 0xD005, 0x6108, 0xD105, 0x1208};

    Chip8 vip = boot(program, Quirks::cosmac_vip());
    REQUIRE(vip.run_frame(100).has_value());
    CHECK(vip.state().pc == 0x204);

    Chip8 schip = boot(program, Quirks::super_chip());
    REQUIRE(schip.run_frame(100).has_value());
    CHECK(lit_pixels(schip) == 28);
}
```

The first test runs a ten-instruction frame of a program that sets the delay timer to 5 and then spins. One frame later the timer reads 4: one tick per frame, regardless of instruction count.

The second draws two sprites back to back. With display wait, the frame ends after the first sprite even though a hundred instructions were allowed. Without it, both sprites appear in the same frame.

### The Disassembler

```cpp
TEST_CASE("the disassembler names every instruction family")
{
    using chip8::disassemble;

    CHECK(disassemble(0x00E0) == "CLS");
    CHECK(disassemble(0x00EE) == "RET");
    CHECK(disassemble(0x1234) == "JP   234");
    CHECK(disassemble(0x6A0F) == "LD   VA, 0F");
    CHECK(disassemble(0x8AB4) == "ADD  VA, VB");
    CHECK(disassemble(0x8ABE) == "SHL  VA, VB");
    CHECK(disassemble(0xD125) == "DRW  V1, V2, 5");
    CHECK(disassemble(0xE1A1) == "SKNP V1");
    CHECK(disassemble(0xF333) == "LD   B, V3");
    CHECK(disassemble(0xF265) == "LD   V2, [I]");
    CHECK(disassemble(0x8AB9) == "DW   8AB9");
    CHECK(disassemble(0x5AB1) == "DW   5AB1");
}
```

### Whole Programs

```cpp
TEST_CASE("the keys ROM shows the digit that was pressed")
{
    Chip8 machine = boot({0x00E0, 0x6000, 0x611E, 0x620D, 0xF029, 0xD125, 0xF30A, 0xD125,
                          0x8030, 0x6404, 0xF418, 0x1208});

    for (int frame = 0; frame < 3; ++frame) {
        REQUIRE(machine.run_frame(11).has_value());
    }
    CHECK(lit_pixels(machine) == 14);

    machine.set_key(0x1, true);
    REQUIRE(machine.run_frame(11).has_value());
    machine.set_key(0x1, false);
    for (int frame = 0; frame < 3; ++frame) {
        REQUIRE(machine.run_frame(11).has_value());
    }

    CHECK(machine.state().v[0] == 0x1);
    CHECK(lit_pixels(machine) == 8);
    CHECK(machine.sound_active());
}
```

This is the keys ROM from earlier, driven by simulated key presses. It checks the whole chain: font lookup, drawing, waiting, erasing, redrawing and the sound timer. The glyph for "1" has 8 lit pixels.

A test like this is an **integration test**. It will not tell you which instruction is broken, but it proves the instructions work together.

### More Cases to Write

The listings above are the tests that teach something new. A complete suite also covers the cases below. Each one is a three-line test in the same style.

| Area | Cases |
| --- | --- |
| Loading | A second `load` resets registers, `I` and PC |
| Jumps | `1NNN` sets PC. `BNNN` adds `V0`, and adds `VX` under the jump quirk |
| Skips | `3XNN`, `4XNN`, `5XY0`, `9XY0`, each with a taken and a not-taken case |
| Malformed opcodes | `5XY1`, `9XY2`, `8XY8`, `E000`, `F000` and a `0NNN` all fault as unknown |
| Loads | `6XNN`, `8XY0`, `ANNN` |
| Plain add | `7XNN` wraps and leaves `VF` alone |
| Logic | `8XY1`, `8XY2`, `8XY3` results, and `VF` reset under each profile |
| Subtraction | `8XY5` and `8XY7`: no borrow, borrow, equal operands, `VF` as operand, `VF` as destination |
| Index | `FX1E` adds without touching `VF` |
| Random | `CXNN` respects the mask, and two machines with the same seed agree |
| Drawing | Start coordinates wrap. `I` is unchanged. `VF` can be used as a coordinate. `00E0` clears |
| Font | `FX29` uses only the low nibble of `VX` |
| BCD | `FX33` writes three digits and leaves `I` alone |

### Running the Tests

Turn the test target on and build.

```sh
cmake -S . -B build -DCHIP8_BUILD_FRONTEND=OFF -DCHIP8_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

You can also run the test program directly. It accepts a name pattern, which is handy when working on one instruction.

```sh
./build/chip8_tests
./build/chip8_tests "DXYN*"
```

Before trusting a test suite, watch it fail. Change `vx >= vy` to `vx > vy` in the subtraction case, rebuild, and confirm that a test catches it. Then change it back. A suite that has never failed has never been tested.

### Community Test ROMs

Your own tests check your understanding of the specification. If that understanding is wrong, the tests will happily agree with the bug. An independent check is essential, and the CHIP-8 community has a superb one: Timendus' test suite, at <https://github.com/Timendus/chip8-test-suite>. Download the `.ch8` files from its `bin` directory.

The reference implementation in this document passes every test below.

| ROM | Exercises | What a pass looks like |
| --- | --- | --- |
| `1-chip8-logo.ch8` | Clear, load, set index, draw, jump | A clean CHIP-8 logo with the suite's name |
| `2-ibm-logo.ch8` | The same, plus `7XNN` and sprites at arbitrary positions | The striped IBM logo |
| `3-corax+.ch8` | Almost every instruction | A grid of opcode labels, each followed by a tick |
| `4-flags.ch8` | Results and `VF` for all arithmetic, including `VF` as an operand | Rows of ticks. A cross pinpoints result, flag, or operand order |
| `5-quirks.ch8` | The six quirks | After choosing a platform, each quirk is listed as on or off with a tick if it matches that platform |
| `6-keypad.ch8` | `EX9E`, `EXA1`, and `FX0A` | The keypad is drawn on screen and each key is highlighted while held. The third test reports "all good" after one press and release |
| `7-beep.ch8` | The sound timer | A repeating morse-code SOS |
| `8-scrolling.ch8` | SUPER-CHIP and XO-CHIP scrolling | Arrows that line up inside their boxes |

The first four need no input, so the headless runner can show their final screens right now.

```sh
./build/chip8_headless 3-corax+.ch8 120
./build/chip8_headless 4-flags.ch8 200
```

Work through them in order. Each one assumes the previous ones pass. The quirks and keypad tests need a keyboard, so they wait for the frontend.

## The Platform Layer

The core is a machine in a sealed box. The **frontend**, also called the platform layer, connects that box to a real screen, keyboard, speaker and clock.

### What the Frontend Does

```text
                 +-----------------------------------------+
                 |               every loop                |
                 |                                         |
  keyboard ----> |  1. read input events  -> set_key()     |
                 |  2. measure elapsed time                |
  clock -------> |  3. for each 1/60 s that has passed:    |
                 |         run_frame(instructions)         |
                 |  4. queue sound if sound_active()       | ----> speaker
                 |  5. draw state().display                | ----> window
                 |                                         |
                 +-----------------------------------------+
```

Everything on the right-hand side of each arrow is a call into the core you already wrote. The frontend contains no emulation logic at all, which is why swapping it for a different one later is easy.

### SDL in Brief

SDL (Simple DirectMedia Layer) is a C library that provides windows, input and audio on every major operating system through one interface. This project uses SDL 3.

| SDL object | What it is |
| --- | --- |
| Window | An operating-system window |
| Renderer | A 2D drawing context attached to a window, normally backed by the graphics card |
| Texture | An image stored where the renderer can draw it quickly |
| Event | A record of something that happened: a key went down, the window was closed |
| Audio stream | A queue of sound samples. You push samples in, and SDL converts and plays them |

The display path is: convert the 64 × 32 framebuffer into coloured pixels, upload them into a 64 × 32 texture, and ask the renderer to stretch that texture over the window.

### Owning SDL Resources

SDL is a C library, so it hands out raw pointers and expects you to call the matching destroy function. Wrap them immediately so that cleanup is automatic.

Create `src/platform.hpp`.

```cpp
#pragma once

#include "chip8.hpp"

#include <SDL3/SDL.h>

#include <memory>
#include <string>

struct SdlDeleter {
    void operator()(SDL_Window* window) const { SDL_DestroyWindow(window); }
    void operator()(SDL_Renderer* renderer) const { SDL_DestroyRenderer(renderer); }
    void operator()(SDL_Texture* texture) const { SDL_DestroyTexture(texture); }
    void operator()(SDL_AudioStream* stream) const { SDL_DestroyAudioStream(stream); }
};

template <typename T>
using SdlPtr = std::unique_ptr<T, SdlDeleter>;

class SdlSession {
public:
    SdlSession();
    ~SdlSession();
    SdlSession(const SdlSession&) = delete;
    SdlSession& operator=(const SdlSession&) = delete;
    SdlSession(SdlSession&&) = delete;
    SdlSession& operator=(SdlSession&&) = delete;
};

class Platform {
public:
    Platform(const std::string& title, int scale);

    [[nodiscard]] bool process_events(chip8::Chip8& machine);
    void present(const chip8::Framebuffer& display);
    void update_audio(bool beeping);

private:
    SdlSession session_;
    SdlPtr<SDL_Window> window_;
    SdlPtr<SDL_Renderer> renderer_;
    SdlPtr<SDL_Texture> texture_;
    SdlPtr<SDL_AudioStream> audio_;
    float phase_ = 0.0f;
    bool vsync_ = false;
};
```

`SdlDeleter` has one overloaded call operator per resource type, so a single deleter type serves all four. `SdlPtr<T>` is a `unique_ptr` that uses it. An `SdlPtr<SDL_Window>` destroys its window when it goes out of scope, and it is impossible to forget.

`SdlSession` represents "SDL is initialised". Its constructor starts SDL and its destructor shuts SDL down. The four deleted functions forbid copying and moving, because there is only one SDL to shut down.

The **order of the members** in `Platform` is doing real work. C++ destroys members in the reverse of their declaration order. Here that means: audio stream, texture, renderer, window, and finally the session. Each resource is destroyed before the thing it depends on. `Platform` therefore needs no destructor of its own.

### Constants, Key Map and Error Helper

Start `src/platform.cpp`.

```cpp
#include "platform.hpp"

#include <algorithm>
#include <array>
#include <cmath>
#include <format>
#include <iostream>
#include <span>
#include <stdexcept>
#include <string_view>

namespace {

constexpr std::uint32_t background_colour = 0xFF10141C;
constexpr std::uint32_t foreground_colour = 0xFFE8E4D0;

constexpr int sample_rate = 48000;
constexpr float tone_hz = 440.0f;
constexpr float volume = 0.15f;
constexpr std::size_t queue_target = sample_rate / 20;

// clang-format off
constexpr std::array<SDL_Scancode, chip8::key_count> keymap{
    SDL_SCANCODE_X, SDL_SCANCODE_1, SDL_SCANCODE_2, SDL_SCANCODE_3,
    SDL_SCANCODE_Q, SDL_SCANCODE_W, SDL_SCANCODE_E, SDL_SCANCODE_A,
    SDL_SCANCODE_S, SDL_SCANCODE_D, SDL_SCANCODE_Z, SDL_SCANCODE_C,
    SDL_SCANCODE_4, SDL_SCANCODE_R, SDL_SCANCODE_F, SDL_SCANCODE_V,
};
// clang-format on

[[noreturn]] void fail(std::string_view action)
{
    throw std::runtime_error{std::format("{} failed: {}", action, SDL_GetError())};
}

} // namespace
```

| Constant | Meaning |
| --- | --- |
| `background_colour`, `foreground_colour` | Colours as `0xAARRGGBB`: alpha, red, green, blue, one byte each |
| `sample_rate` | Audio samples per second |
| `tone_hz` | Pitch of the beep. 440 Hz is the A above middle C |
| `volume` | Amplitude of the square wave, where 1.0 is the maximum. Square waves are harsh, so keep it low |
| `queue_target` | How many samples to keep queued: a twentieth of a second, 2400 samples |

`keymap` is indexed by CHIP-8 key number, and each entry is the keyboard key for it. Entry 0 is X, entry 1 is 1, and so on up to entry F, which is V. Laid out on the keyboard, that produces the standard grid.

```text
   Keyboard                   CHIP-8 key

   1   2   3   4              1   2   3   C
   Q   W   E   R              4   5   6   D
   A   S   D   F              7   8   9   E
   Z   X   C   V              A   0   B   F
```

The table uses **scancodes**, which identify a physical key position, and not keycodes, which identify the letter printed on it. A player with a French or German keyboard layout gets the same physical grid.

`fail` builds an exception containing SDL's own description of the last error. `[[noreturn]]` tells the compiler the function never comes back, so it does not warn about code paths after a call to it.

### Starting Up

```cpp
SdlSession::SdlSession()
{
    if (!SDL_Init(SDL_INIT_VIDEO)) {
        fail("SDL_Init");
    }
}

SdlSession::~SdlSession()
{
    SDL_Quit();
}
```

```cpp
Platform::Platform(const std::string& title, int scale)
{
    const int width = static_cast<int>(chip8::display_width);
    const int height = static_cast<int>(chip8::display_height);

    window_.reset(SDL_CreateWindow(title.c_str(), width * scale, height * scale,
                                   SDL_WINDOW_RESIZABLE));
    if (!window_) {
        fail("SDL_CreateWindow");
    }

    renderer_.reset(SDL_CreateRenderer(window_.get(), nullptr));
    if (!renderer_) {
        fail("SDL_CreateRenderer");
    }
    vsync_ = SDL_SetRenderVSync(renderer_.get(), 1);
    SDL_SetRenderLogicalPresentation(renderer_.get(), width, height,
                                     SDL_LOGICAL_PRESENTATION_INTEGER_SCALE);

    texture_.reset(SDL_CreateTexture(renderer_.get(), SDL_PIXELFORMAT_ARGB8888,
                                     SDL_TEXTUREACCESS_STREAMING, width, height));
    if (!texture_) {
        fail("SDL_CreateTexture");
    }
    SDL_SetTextureScaleMode(texture_.get(), SDL_SCALEMODE_NEAREST);

    if (SDL_InitSubSystem(SDL_INIT_AUDIO)) {
        const SDL_AudioSpec spec{SDL_AUDIO_F32, 1, sample_rate};
        audio_.reset(SDL_OpenAudioDeviceStream(SDL_AUDIO_DEVICE_DEFAULT_PLAYBACK, &spec,
                                               nullptr, nullptr));
    }
    if (audio_) {
        SDL_ResumeAudioStreamDevice(audio_.get());
    } else {
        std::cerr << "audio disabled: " << SDL_GetError() << '\n';
    }
}
```

SDL 3 functions report success as `true`, and creation functions return a null pointer on failure. Each step is checked, and a failure throws. If the constructor throws halfway, the members built so far are destroyed automatically, in order. That is RAII paying for itself.

| Call | Purpose |
| --- | --- |
| `SDL_CreateWindow` | A resizable window, `scale` screen pixels per CHIP-8 pixel |
| `SDL_CreateRenderer` | A renderer for it, letting SDL pick the best graphics backend |
| `SDL_SetRenderVSync` | Synchronise presentation with the monitor's refresh. The result records whether that worked |
| `SDL_SetRenderLogicalPresentation` | Treat the window as 64 × 32 no matter its real size. SDL scales by whole-number factors and centres the picture, so pixels stay square and sharp |
| `SDL_CreateTexture` | A 64 × 32 image that will be updated every frame, hence "streaming" |
| `SDL_SetTextureScaleMode` | Nearest-neighbour scaling. The default would blur each pixel into its neighbours |
| `SDL_OpenAudioDeviceStream` | Open the default speaker and get a stream that accepts 48 kHz mono `float` samples |
| `SDL_ResumeAudioStreamDevice` | Audio devices start paused. This starts playback |

Video is required, so its failures throw. Sound is optional. A machine with no audio device should still run games, so an audio failure prints a note and leaves `audio_` empty.

### Input

```cpp
bool Platform::process_events(chip8::Chip8& machine)
{
    SDL_Event event;
    while (SDL_PollEvent(&event)) {
        if (event.type == SDL_EVENT_QUIT) {
            return false;
        }
        if (event.type != SDL_EVENT_KEY_DOWN && event.type != SDL_EVENT_KEY_UP) {
            continue;
        }
        if (event.key.scancode == SDL_SCANCODE_ESCAPE) {
            return false;
        }
        for (std::size_t key = 0; key < keymap.size(); ++key) {
            if (keymap[key] == event.key.scancode) {
                machine.set_key(key, event.key.down);
            }
        }
    }
    return true;
}
```

The operating system queues events as they happen. `SDL_PollEvent` hands them over one at a time and returns `false` when the queue is empty, so the `while` loop drains everything that arrived since the last frame.

Closing the window or pressing Escape returns `false`, which the main loop treats as "quit". For any other key press or release, the function searches the key map. On a match it tells the machine, using `event.key.down` to distinguish press from release.

### Video

```cpp
void Platform::present(const chip8::Framebuffer& display)
{
    std::array<std::uint32_t, chip8::display_size> pixels{};
    std::ranges::transform(display, pixels.begin(), [](std::uint8_t lit) {
        return lit ? foreground_colour : background_colour;
    });

    const int pitch = static_cast<int>(chip8::display_width * sizeof(std::uint32_t));
    SDL_UpdateTexture(texture_.get(), nullptr, pixels.data(), pitch);
    SDL_RenderClear(renderer_.get());
    SDL_RenderTexture(renderer_.get(), texture_.get(), nullptr, nullptr);
    SDL_RenderPresent(renderer_.get());

    if (!vsync_) {
        SDL_Delay(1);
    }
}
```

`std::ranges::transform` maps every framebuffer byte through the lambda and writes the results into `pixels`. Each 0 or 1 becomes a 32-bit colour.

`SDL_UpdateTexture` copies those colours to the texture. The **pitch** is the number of bytes in one row of the source, here 64 pixels of 4 bytes. The texture format `ARGB8888` is defined in terms of a whole 32-bit integer, so `0xFFE8E4D0` means the same colour on every processor regardless of byte order.

Then: clear, draw the texture over the whole logical area, and present. `SDL_RenderPresent` swaps the finished picture onto the screen. With vertical sync on, it also waits for the monitor's next refresh, which paces the main loop for free. If sync is unavailable, the one-millisecond delay keeps the program from consuming an entire processor core.

Uploading 2048 pixels sixty times a second is trivial work for any computer, so the function does it unconditionally.

### Audio

```cpp
void Platform::update_audio(bool beeping)
{
    if (!audio_) {
        return;
    }

    const auto queued_bytes =
        static_cast<std::size_t>(SDL_GetAudioStreamQueued(audio_.get()));
    const std::size_t queued = queued_bytes / sizeof(float);
    if (queued >= queue_target) {
        return;
    }

    std::array<float, queue_target> buffer{};
    const auto samples = std::span{buffer}.first(queue_target - queued);
    for (float& sample : samples) {
        const float level = phase_ < 0.5f ? volume : -volume;
        sample = beeping ? level : 0.0f;
        phase_ = std::fmod(phase_ + tone_hz / sample_rate, 1.0f);
    }
    SDL_PutAudioStreamData(audio_.get(), samples.data(),
                           static_cast<int>(samples.size_bytes()));
}
```

The strategy is to keep a small, steady amount of sound queued. Each call asks SDL how many bytes are still waiting, converts that to samples, and generates only the shortfall.

For each sample, `phase_` is a number from 0 to 1 marking the position within one cycle of the wave. The first half of the cycle is positive, the second half negative: a square wave. Adding `tone_hz / sample_rate` advances the phase by one sample's worth, and `std::fmod` wraps it back below 1. When the machine is silent, the samples are zeros, but the phase and the queue keep moving.

Three details separate this from a naive version.

- **Silence is queued too.** The stream never runs dry, so playback never stutters when a beep begins.
- **The phase is a member.** The wave continues exactly where the previous call left it, which avoids a click at each seam.
- **The queue is short.** Fifty milliseconds is long enough to survive a slow frame and short enough that a beep sounds immediate.

### Options

Create `src/main.cpp`, starting with the includes.

```cpp
#include "chip8.hpp"
#include "platform.hpp"

#include <SDL3/SDL_main.h>

#include <algorithm>
#include <charconv>
#include <chrono>
#include <cstdlib>
#include <exception>
#include <format>
#include <fstream>
#include <iostream>
#include <iterator>
#include <optional>
#include <random>
#include <span>
#include <string>
#include <string_view>
#include <vector>

namespace {
```

`SDL_main.h` must be included in the one file that defines `main`. On some platforms SDL needs to supply the real entry point and call yours.

```cpp
struct Options {
    std::string rom_path;
    chip8::Quirks quirks = chip8::Quirks::cosmac_vip();
    int instructions_per_frame = 11;
    int scale = 12;
};

constexpr std::string_view usage =
    "usage: chip8 <rom> [--profile vip|schip|xo] [--ipf N] [--scale N]";

std::optional<int> parse_positive(std::string_view text)
{
    int value = 0;
    const char* const end = text.data() + text.size();
    const auto [parsed, error] = std::from_chars(text.data(), end, value);
    if (error != std::errc{} || parsed != end || value <= 0) {
        return std::nullopt;
    }
    return value;
}

std::optional<chip8::Quirks> parse_profile(std::string_view name)
{
    if (name == "vip") {
        return chip8::Quirks::cosmac_vip();
    }
    if (name == "schip") {
        return chip8::Quirks::super_chip();
    }
    if (name == "xo") {
        return chip8::Quirks::xo_chip();
    }
    return std::nullopt;
}

template <typename T>
bool assign(T& target, const std::optional<T>& value)
{
    if (value) {
        target = *value;
    }
    return value.has_value();
}

std::expected<Options, std::string> parse_arguments(std::span<char*> arguments)
{
    Options options;
    for (std::size_t n = 1; n < arguments.size(); ++n) {
        const std::string_view argument = arguments[n];
        if (!argument.starts_with("--")) {
            options.rom_path = argument;
            continue;
        }

        const std::string_view value = n + 1 < arguments.size() ? arguments[++n] : "";
        bool accepted = false;
        if (argument == "--profile") {
            accepted = assign(options.quirks, parse_profile(value));
        } else if (argument == "--ipf") {
            accepted = assign(options.instructions_per_frame, parse_positive(value));
        } else if (argument == "--scale") {
            accepted = assign(options.scale, parse_positive(value));
        }
        if (!accepted) {
            return std::unexpected{std::format("bad option: {} {}", argument, value)};
        }
    }

    if (options.rom_path.empty()) {
        return std::unexpected{std::string{usage}};
    }
    return options;
}
```

| Option | Default | Meaning |
| --- | --- | --- |
| `<rom>` | Required | Path to the program |
| `--profile vip`, `schip`, `xo` | `vip` | Which quirk profile to use |
| `--ipf N` | 11 | Instructions per frame, so 660 per second |
| `--scale N` | 12 | Window size, in screen pixels per CHIP-8 pixel |

The two `parse_` functions return `std::optional`: a value, or nothing if the text was not acceptable. `parse_positive` also rejects trailing junk by checking that parsing consumed the entire string.

`assign` stores a value if there is one and reports whether there was. That lets `parse_arguments` handle every option with the same shape, and a single check at the end rejects unknown options, bad values and missing values together.

### Reading the ROM

```cpp
std::expected<std::vector<std::uint8_t>, std::string> read_file(const std::string& path)
{
    std::ifstream file{path, std::ios::binary};
    if (!file) {
        return std::unexpected{std::format("cannot open '{}'", path)};
    }
    return std::vector<std::uint8_t>(std::istreambuf_iterator<char>{file}, {});
}
```

This is the same function as in the headless tool. In a larger project you would move it into a small shared file. Two short copies are acceptable here and keep each program self-contained.

### The Main Loop

```cpp
std::expected<void, chip8::Fault> run(chip8::Chip8& machine, Platform& platform,
                                      const Options& options)
{
    using Clock = std::chrono::steady_clock;
    constexpr std::chrono::nanoseconds frame_period{1'000'000'000 / 60};
    constexpr auto max_lag = 5 * frame_period;

    auto previous = Clock::now();
    std::chrono::nanoseconds lag{0};

    while (platform.process_events(machine)) {
        const auto now = Clock::now();
        lag = std::min(lag + (now - previous), max_lag);
        previous = now;

        while (lag >= frame_period) {
            if (const auto result = machine.run_frame(options.instructions_per_frame);
                !result) {
                return result;
            }
            lag -= frame_period;
        }

        platform.update_audio(machine.sound_active());
        platform.present(machine.state().display);
    }
    return {};
}
```

This loop is the heart of every emulator frontend, and the technique is called a **fixed timestep with an accumulator**.

`lag` is the amount of real time that has passed but has not yet been emulated. Each time around, the loop adds the time since the previous iteration. Then, as long as at least one frame's worth has built up, it emulates one frame and subtracts one frame period.

| Situation | What happens |
| --- | --- |
| 60 Hz monitor | About one emulated frame per loop |
| 144 Hz monitor | Most loops emulate nothing and simply redraw. Roughly every second or third loop emulates one frame |
| A slow moment, such as a 40 ms hitch | The next loop emulates two frames back to back and catches up |
| A long freeze, such as dragging the window | `max_lag` caps the debt at five frames, so the emulator resumes at normal speed instead of fast-forwarding |

The result is that the machine runs at exactly 60 frames per second on average, on any display, without ever tying game speed to rendering speed. Without the cap, a long pause can create more catch-up work than can be done in a frame, which creates still more lag: a failure known as the spiral of death.

Input is read first so that key state is as fresh as possible when the frame runs. A fault ends the loop and is passed up to `main`.

### Entry Point

```cpp
} // namespace

int main(int argc, char* argv[])
{
    const auto options = parse_arguments({argv, static_cast<std::size_t>(argc)});
    if (!options) {
        std::cerr << options.error() << '\n';
        return EXIT_FAILURE;
    }

    const auto rom = read_file(options->rom_path);
    if (!rom) {
        std::cerr << "error: " << rom.error() << '\n';
        return EXIT_FAILURE;
    }

    chip8::Chip8 machine{options->quirks, std::random_device{}()};
    if (const auto loaded = machine.load(*rom); !loaded) {
        std::cerr << "error: " << to_string(loaded.error()) << '\n';
        return EXIT_FAILURE;
    }

    try {
        Platform platform{"CHIP-8", options->scale};
        if (const auto result = run(machine, platform, *options); !result) {
            const chip8::Fault& fault = result.error();
            std::cerr << std::format("fault: {} (opcode {:04X} at {:03X})\n",
                                     to_string(fault.kind), fault.opcode, fault.pc);
            return EXIT_FAILURE;
        }
    } catch (const std::exception& error) {
        std::cerr << "error: " << error.what() << '\n';
        return EXIT_FAILURE;
    }
    return EXIT_SUCCESS;
}
```

The first line closes the unnamed namespace that has held this file's helpers.

`main` is a straight line of steps, each of which can fail: parse the options, read the file, load the ROM, create the window, run. Every failure prints a message and returns a non-zero exit code. `std::random_device` supplies an unpredictable seed, so games differ from run to run.

The `try` block is the one place exceptions are caught. Only the platform layer throws, and only during start-up.

### Build and Run

Everything now exists, so use the presets.

```sh
cmake --preset release
cmake --build --preset release
./build/release/chip8 roms/keys.ch8
```

The first configure downloads and builds SDL if it is not installed, which takes a few minutes. Press keys from the 4 × 4 grid and watch the digit change. Then try `roms/ball.ch8`, and then the test ROMs that needed a keyboard.

```sh
./build/release/chip8 5-quirks.ch8
./build/release/chip8 6-keypad.ch8
./build/release/chip8 7-beep.ch8
```

You now have a complete CHIP-8 emulator. The rest of this document is about making it correct for more programs, easier to trust, and capable of more.

## Quirks and Compatibility

### Why Quirks Exist

CHIP-8 was never standardised. Each interpreter was written by a different person for a different machine, usually from memory or from a magazine article, and each one behaved slightly differently in the corners.

Programmers then wrote games against whichever interpreter they had. If that interpreter had an accident in it, games came to depend on the accident. There is therefore no single correct behaviour. There is only "correct for programs written for platform X".

A **quirk** is one of these points of disagreement. A professional CHIP-8 emulator treats quirks as configuration: a set of switches, grouped into profiles named after the platform they reproduce. That is exactly what the `Quirks` struct is.

### The Six Quirks

#### Shift source

| | Behaviour |
| --- | --- |
| Original | `8XY6` and `8XYE` shift the value in `VY` and store the result in `VX` |
| CHIP-48 and SUPER-CHIP | They shift `VX` in place and ignore `Y` |
| Switch | `shift_uses_vy` |

The calculator interpreters changed this, and the large body of games from that era assume the in-place form. A game run under the wrong setting computes wrong values wherever it shifts, which usually shows up as corrupted graphics or broken scoring.

#### Index after bulk transfer

| | Behaviour |
| --- | --- |
| Original | `FX55` and `FX65` leave `I` advanced by `X + 1` |
| SUPER-CHIP | `I` is left unchanged |
| Switch | `memory_increments_i` |

The original interpreter used `I` itself as its loop counter, so it ended up past the data. Old programs rely on that to walk through tables. Newer programs rely on `I` staying put so they can reuse it. A wrong setting typically corrupts whatever is drawn or loaded next.

#### Jump with offset

| | Behaviour |
| --- | --- |
| Original | `BNNN` jumps to `NNN + V0` |
| CHIP-48 and SUPER-CHIP | It behaves as `BXNN`: jump to `XNN + VX`, where `X` is the top digit of the address |
| Switch | `jump_uses_vx` |

This began as a bug in the calculator interpreters and stayed. The instruction is rarely used, so few programs care.

#### Flag reset on logic operations

| | Behaviour |
| --- | --- |
| Original | `8XY1`, `8XY2` and `8XY3` leave `VF` at zero |
| Later interpreters | `VF` is untouched |
| Switch | `logic_resets_vf` |

On the COSMAC VIP this was a side effect of how the interpreter executed these instructions on the 1802. A few early programs depend on it without their authors having known.

#### Sprite clipping

| | Behaviour |
| --- | --- |
| Original and SUPER-CHIP | A sprite that crosses the right or bottom edge is cut off |
| XO-CHIP | It wraps around to the opposite edge |
| Switch | `sprites_clip` |

The starting coordinate wraps on every platform. This quirk concerns only the part of a sprite that hangs over an edge.

#### Display wait

| | Behaviour |
| --- | --- |
| Original | `DXYN` waits for the next vertical blank interrupt before drawing, so at most 60 sprites are drawn per second |
| Later interpreters | Drawing is immediate |
| Switch | `display_wait` |

The original video hardware raised an interrupt once per frame, and the interpreter waited for it to avoid drawing while the picture was being sent to the television. Early games were tuned around that delay and run too fast and flicker badly without it. Modern games draw many sprites per frame and crawl with it.

The core implements the wait by ending the current frame's instruction batch right after a draw, which produces the same visible limit of one sprite per frame.

### Profiles

| Switch | `cosmac_vip()` | `super_chip()` | `xo_chip()` |
| --- | --- | --- | --- |
| `shift_uses_vy` | true | false | true |
| `memory_increments_i` | true | false | true |
| `jump_uses_vx` | false | true | false |
| `logic_resets_vf` | true | false | false |
| `sprites_clip` | true | true | false |
| `display_wait` | true | false | false |

XO-CHIP deliberately went back to the original shift, index and jump behaviour while keeping the modern approach to flags and timing.

To choose a profile for a ROM you know nothing about:

- Start with `vip` for anything described as an original or classic CHIP-8 program.
- Switch to `schip` for programs from the calculator era, and for anything that looks almost right but has garbled graphics under `vip`.
- Use `xo` for programs written with Octo.

The CHIP-8 community also maintains a database that maps known ROMs to their platform and required quirks, at <https://github.com/chip-8/chip-8-database>. A polished emulator looks a ROM up by its hash and configures itself.

### Speed

The instruction rate is the seventh compatibility setting, and no specification fixes it. Original hardware took a different amount of time for every instruction.

| Programs | Instructions per frame | Per second |
| --- | --- | --- |
| Original-era games | 7 to 15 | 420 to 900 |
| SUPER-CHIP games | Around 30 | Around 1800 |
| XO-CHIP games | 100 to 1000 or more | Chosen by each game's author |

These are starting points. The right value is the one at which a game feels right, which is why `--ipf` is a command-line option. The default of 11 suits most early games.

### Verifying With the Quirks Test

Run `5-quirks.ch8`, press 1 to select CHIP-8, and wait a few seconds.

```sh
./build/release/chip8 5-quirks.ch8 --profile vip
```

Every line should end with a tick. The test names quirks from the point of view of later platforms, so its "shifting" and "jumping" lines read "off" for the original behaviour.

| Test line | CHIP-8 | SUPER-CHIP (modern) | XO-CHIP |
| --- | --- | --- | --- |
| VF reset | on | off | off |
| Memory | on | off | on |
| Display wait | on | none | none |
| Clipping | on | both | none |
| Shifting | off | on | off |
| Jumping | off | on | off |

"Both" and "none" refer to the two screen resolutions of the later platforms, which the test checks separately.

The SUPER-CHIP and XO-CHIP modes of this test switch into high resolution. Until you build the extension described later, selecting them stops the emulator with a clean message like this one:

```text
fault: unknown opcode (opcode 00FF at 3E4)
```

That message is your error handling working as designed. The program asked for an instruction this machine does not have, and the emulator said so precisely instead of crashing or carrying on with garbage.

### Other Known Differences

Not every difference deserves a switch. These are worth knowing about, and worth implementing only when a program you care about needs them.

| Behaviour | Detail |
| --- | --- |
| `FX1E` overflow | One Amiga interpreter set `VF` when `I` passed `0xFFF`. A single known game, Spacefight 2091!, relies on it |
| `FX0A` timing | Original hardware registered the key on release, as implemented here. Many simple emulators return on press, which makes menus skip |
| Shortest beep | On the COSMAC VIP a sound timer value of 1 produced no audible sound. The smallest useful value was 2 |
| `0NNN` | Real machine-code calls. Supporting them means emulating the 1802 processor |
| Stack depth | 12 originally, usually 16 now, unlimited in some interpreters |
| Load address | One machine of the era, the ETI 660, loaded programs at `0x600` |
| `DXY0` | Draws nothing on the original, because the height is zero. SUPER-CHIP reuses it for a 16 × 16 sprite |
| Power-on contents | Real memory held whatever was there before. Emulators start from zeros |
| Font shapes | Each interpreter drew its digits slightly differently. Programs do not care |

## Debugging an Emulator

### A Method

Emulator bugs are hard because the failure and its cause are far apart. A reliable routine matters more than cleverness. Work through these in order.

- **Make it repeatable.** Fix the random seed. If the bug needs input, write down the frames and keys, or better, script them in a test. A bug you can trigger on demand is half solved.
- **Make it small.** Find the shortest run that shows the problem. A test ROM that fails is better than a game that looks wrong after two minutes.
- **Find the first wrong step.** Somewhere there is a single instruction after which the state is wrong for the first time. Everything before it is innocent. Tracing exists to find that instruction.
- **Compare with a known-good machine.** Run the same ROM in a trusted emulator such as Octo, step both, and look for the first difference in registers. This is the fastest technique there is.
- **Fix it, then pin it.** Write a unit test that fails without your fix. The bug can now never return unnoticed.

### Reading a Trace

The headless runner's `--trace` mode prints every instruction as it executes.

```sh
./build/chip8_headless roms/ball.ch8 2 --trace
```

```text
200  6000  LD   V0, 00
202  620E  LD   V2, 0E
204  A218  LD   I, 218
206  D024  DRW  V0, V2, 4
208  6103  LD   V1, 03
20A  F115  LD   DT, V1
20C  F107  LD   V1, DT
20E  3100  SE   V1, 00
210  120C  JP   20C
20C  F107  LD   V1, DT
20E  3100  SE   V1, 00
210  120C  JP   20C
```

Read a trace by asking what the address column should do next and checking that it does.

- After `JP 20C` the next address must be `20C`.
- After a skip, the next address is either 2 or 4 further on, and you should be able to say which from the register values.
- After `CALL`, the next address is the target. After `RET`, it is the instruction following the matching call.

When hunting arithmetic bugs, extend the trace line to print the registers as well. Everything needed is in `machine.state()`.

Traces are large. Redirect them to a file and search, or compare two traces from two builds with a diff tool to find the first line where they part ways.

### Static Listings and Their Limits

`--list` disassembles a file from top to bottom without running it. That is called a **linear sweep**, and it is only an approximation, for three reasons you have already seen or will soon meet.

- **Data looks like code.** The ball's sprite bytes were printed as a load instruction.
- **Code can be misaligned.** Nothing forces instructions onto even addresses. If a program has an odd number of data bytes in the middle, everything after is offset by one, and a sweep that keeps stepping by two prints nonsense.
- **Code can change.** A program may overwrite its own instructions while running. The file on disk then no longer matches what executes.

The better approach is **recursive traversal**: start at `0x200`, follow every jump, call and skip to discover which addresses are reachable as code, and treat the rest as data. A trace sidesteps the whole problem, since it shows what actually ran.

### Symptoms and Causes

| Symptom | Likely cause |
| --- | --- |
| Blank screen | ROM loaded at address 0 instead of `0x200`. PC not initialised. The frontend never presents |
| Garbage where the logo should be | Opcode bytes combined in the wrong order. Sprite rows read from the wrong address |
| Sprites mirrored left to right | The bit mask starts at bit 0 instead of bit 7 |
| Wrong digits or garbage in scores | Font not loaded, wrong address from `FX29`, or BCD digits in the wrong order |
| Unknown opcode fault within the first few instructions | PC advanced twice per instruction or not at all. A skip that adds the wrong amount. A jump using the wrong mask |
| Stack fault in a program that works elsewhere | Push and pop out of step with each other. Return address off by two |
| Collisions missed, logic subtly off | `VF` written before the result. Operands read after `VF` was written. Subtraction flag inverted. `>` where `>=` belongs |
| Flags test fails only in the carry rows | Carry tested after the sum was already truncated to 8 bits |
| Last register not saved or restored | `<` instead of `<=` in the `FX55` or `FX65` loop |
| Everything runs absurdly fast | No frame pacing. The loop runs as fast as the host allows |
| Game speed changes the pace of timers | Timers decremented per instruction instead of per frame |
| Program freezes, or timers stop, while waiting for a key | `FX0A` written as a blocking loop |
| Menus skip ahead, one key press counts several times | `FX0A` returns on press without waiting for release |
| Objects appear on the wrong side of the screen, or vanish at edges | Clipping quirk set wrongly for this program |
| Graphics garbled in some games only | Shift or index quirk set wrongly. Try another profile |
| Old game too fast and flickering | Display wait is off |
| Modern game crawling | Display wait is on, or instructions per frame too low |
| Works on Linux, corrupt on Windows | ROM opened in text mode |
| Huge or negative values in arithmetic | Bytes stored in `char`, or a result stored without narrowing |
| Sanitizer report or crash on some ROMs | A memory, key or stack index used without being forced into range |
| Clicks in the sound | Wave phase restarted on every buffer, or the audio queue running empty |

### Building an Interactive Debugger

A debugger is a frontend feature, not a core feature. The public interface you already have is sufficient.

| Feature | How to build it |
| --- | --- |
| Pause and resume | A flag in the main loop that skips `run_frame` |
| Single step | While paused, call `step()` once per key press |
| Breakpoints | Keep a set of addresses. Drive the machine with `step()` and stop when `state().pc` is in the set |
| Step over a call | Note `state().sp`, then step until `sp` is back to that value |
| Watchpoints | Copy the watched bytes before a step, compare after, stop on a difference |
| Step backwards | Keep recent copies of the whole machine and restore the previous one |
| Register, stack and memory views | Read `state()` and draw it |
| Live disassembly | Call `disassemble` on the instructions around PC |

Because the machine is a plain value, "step backwards" is a copy and an assignment. That single design decision makes the most impressive debugger feature almost free.

## Engineering Practices

A working emulator and a trustworthy one are different things. This section covers the habits that close the gap. Each takes minutes to set up and keeps paying back for the life of the project.

### Warnings

The build script already enables a strict set of warnings. Two rules keep them useful.

- **Zero is the only acceptable count.** A build that always prints twelve warnings trains you to ignore the thirteenth, which is the one that matters.
- **Make warnings fatal in automation, not in the build script.** Hard-coding "warnings are errors" breaks the build for anyone using a newer compiler that has learned a new warning. Pass `-DCMAKE_COMPILE_WARNING_AS_ERROR=ON` on the command line where you want strictness, such as in continuous integration.

### Sanitizers

A sanitizer is a compiler feature that adds checking code to your program. When the program does something illegal, it stops on the spot and prints what happened and where.

| Sanitizer | Catches |
| --- | --- |
| AddressSanitizer | Reads and writes outside arrays, use of freed memory, memory leaks |
| UndefinedBehaviorSanitizer | Signed overflow, invalid shifts, misaligned access, out-of-range values and many other forms of undefined behaviour |

The `dev` preset turns both on.

```sh
cmake --preset dev
cmake --build --preset dev
ctest --preset dev
```

Run the tests this way routinely. A test that passes under the sanitizers has shown both that the answer is right and that nothing illegal happened on the way to it. Sanitized code runs about half as fast, so keep it out of release builds.

### Static Analysis

Static analysis inspects source code without running it. `clang-tidy` knows hundreds of bug patterns and style rules. Create `.clang-tidy` in the project root.

```yaml
Checks: >
  -*,
  bugprone-*,
  clang-analyzer-*,
  cppcoreguidelines-*,
  misc-*,
  modernize-*,
  performance-*,
  portability-*,
  readability-*,
  -bugprone-easily-swappable-parameters,
  -bugprone-switch-missing-default-case,
  -cppcoreguidelines-avoid-magic-numbers,
  -cppcoreguidelines-pro-bounds-constant-array-index,
  -cppcoreguidelines-pro-bounds-pointer-arithmetic,
  -misc-include-cleaner,
  -misc-non-private-member-variables-in-classes,
  -modernize-use-trailing-return-type,
  -performance-enum-size,
  -readability-convert-member-functions-to-static,
  -readability-identifier-length,
  -readability-implicit-bool-conversion,
  -readability-magic-numbers,
  -readability-qualified-auto,
  -readability-uppercase-literal-suffix
HeaderFilterRegex: '/(src|tools|tests)/[^/]+$'
```

The first half switches on whole families of checks. The second half, each line starting with a minus, switches off individual checks that fight this particular kind of program.

| Disabled checks | Why |
| --- | --- |
| The two `magic-numbers` checks | An interpreter is made of opcode constants. Naming every `0x1E` would hide the specification, not clarify it |
| The two `pro-bounds` checks | Indexing arrays with computed values is the job. The code makes every index safe by reducing it into range |
| `easily-swappable-parameters`, `identifier-length` | `x`, `y` and `n` are the domain's own names |
| `implicit-bool-conversion` | Storing a comparison result into `VF` as 0 or 1 is intended |
| `switch-missing-default-case` | The dispatcher's switch handles all sixteen possible values |
| `non-private-member-variables-in-classes` | `Opcode` and `State` are deliberately plain data |
| The remaining style checks | Preferences that add noise without finding bugs here |

`HeaderFilterRegex` limits reports to your own headers, so that SDL's and Catch2's are left alone.

Run it against the compile database that CMake writes.

```sh
clang-tidy -p build/dev src/*.cpp tools/headless.cpp tools/hex2rom.cpp
```

The code in this document produces no reports with this configuration. Treat any new report the way you treat a warning: understand it, then either fix the code or record in the configuration why the check does not apply.

### Fuzzing

Tests check the inputs you thought of. **Fuzzing** checks the ones you did not. A fuzzer feeds a function enormous numbers of generated inputs, watches which code paths each one reaches, and mutates the interesting inputs to reach more. Combined with sanitizers, it is the most effective known way to find crashes.

An emulator core is an ideal target. Its input is a blob of bytes, and the property to check is simple: **no ROM, however malformed, may cause a crash or a sanitizer report.**

Create `tools/fuzz.cpp`.

```cpp
#include "chip8.hpp"

#include <cstddef>
#include <cstdint>

extern "C" int LLVMFuzzerTestOneInput(const std::uint8_t* data, std::size_t size)
{
    for (const chip8::Quirks quirks :
         {chip8::Quirks::cosmac_vip(), chip8::Quirks::xo_chip()}) {
        chip8::Chip8 machine{quirks, 1};
        if (!machine.load({data, size})) {
            return 0;
        }
        for (int frame = 0; frame < 30; ++frame) {
            machine.set_key(static_cast<std::size_t>(frame % 16), frame % 3 == 0);
            if (!machine.run_frame(100)) {
                break;
            }
        }
    }
    return 0;
}
```

`LLVMFuzzerTestOneInput` is the entry point that libFuzzer, the fuzzing engine built into Clang, calls once per generated input. The harness treats the bytes as a ROM and runs it for thirty frames under two different quirk profiles, pressing and releasing keys on a fixed schedule so that the input-dependent instructions are exercised too.

Faults are fine. A fault is the core correctly refusing a bad program, so the harness simply stops that run. Only a crash, a hang or a sanitizer report counts as a failure.

Append the target to `CMakeLists.txt`.

```cmake
option(CHIP8_BUILD_FUZZER "Build the libFuzzer harness (Clang only)" OFF)
if(CHIP8_BUILD_FUZZER)
    add_executable(chip8_fuzz tools/fuzz.cpp src/chip8.cpp)
    target_include_directories(chip8_fuzz PRIVATE src)
    target_compile_options(chip8_fuzz PRIVATE -g -O1 -fsanitize=fuzzer,address,undefined)
    target_link_options(chip8_fuzz PRIVATE -fsanitize=fuzzer,address,undefined)
endif()
```

The fuzzer compiles the core directly instead of linking the library, so that the core itself is built with the fuzzing instrumentation. Build with Clang and let it run for a minute.

```sh
cmake -S . -B build/fuzz -DCMAKE_CXX_COMPILER=clang++ -DCHIP8_BUILD_FUZZER=ON \
      -DCHIP8_BUILD_FRONTEND=OFF -DCHIP8_BUILD_TESTS=OFF
cmake --build build/fuzz --target chip8_fuzz
./build/fuzz/chip8_fuzz -max_len=3584 -max_total_time=60
```

If it finds a failing input, it saves the bytes to a file. Run the fuzzer again with that file as its argument to reproduce the failure, fix the bug, and add the input to your unit tests.

Every safety decision made in the core was aimed at this moment: wrapped memory access, range-reduced key and register indices, checked stack operations, and faults instead of assumptions.

### Determinism

Add this test to `tests/chip8_tests.cpp`.

```cpp
TEST_CASE("the same seed and inputs always produce the same state")
{
    const std::vector<std::uint8_t> rom{0xC0, 0xFF, 0xC1, 0xFF, 0xF0, 0x29, 0xD0,
                                        0x15, 0xF1, 0x1E, 0x70, 0x01, 0x12, 0x00};

    Chip8 first{Quirks::cosmac_vip(), 99};
    Chip8 second{Quirks::cosmac_vip(), 99};
    REQUIRE(first.load(rom).has_value());
    REQUIRE(second.load(rom).has_value());

    for (int frame = 0; frame < 300; ++frame) {
        first.set_key(0x5, frame % 7 == 0);
        second.set_key(0x5, frame % 7 == 0);
        REQUIRE(first.run_frame(11).has_value());
        REQUIRE(second.run_frame(11).has_value());
    }
    CHECK(first.state() == second.state());
}
```

The program is a small loop that draws a glyph at a random position, adjusts `I` and counts up. Two machines get the same seed and the same key presses for 300 frames. Their entire states must then be equal, which the defaulted `operator==` on `State` checks in one expression.

Determinism is a property worth defending, because several valuable features are built directly on it.

| Feature | How determinism provides it |
| --- | --- |
| Reproducible bug reports | A seed and a list of key presses replays any session exactly |
| Replays | Store the inputs, not the video |
| Golden tests | Run a ROM for a fixed number of frames and compare the screen with a saved copy |
| Rewind | Old states can be restored and re-run with identical results |

Anything that reads the real world inside the core would break it: the clock, a hardware random source, uninitialised memory, a global variable. That is the practical reason the core takes its seed and its time from the caller.

### Continuous Integration

Continuous integration (CI) builds and tests the project automatically on every change, on a clean machine. It catches the "works on my computer" class of problem. For a project hosted on GitHub, create `.github/workflows/ci.yml`.

```yaml
name: ci

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - name: Configure
        run: >
          cmake -S . -B build
          -DCMAKE_BUILD_TYPE=Debug
          -DCHIP8_SANITIZE=ON
          -DCHIP8_BUILD_FRONTEND=OFF
          -DCMAKE_COMPILE_WARNING_AS_ERROR=ON
      - name: Build
        run: cmake --build build
      - name: Test
        run: ctest --test-dir build --output-on-failure
```

This job compiles the core, the tools and the tests with sanitizers on and warnings fatal, then runs the tests. The frontend is switched off because a CI machine has no screen or speaker, and nothing being tested needs them. That is the separation between core and platform paying off once more.

When this works, extend it with a matrix of compilers and operating systems. Each additional compiler finds different mistakes.

## Extending to SUPER-CHIP

SUPER-CHIP was written for HP-48 graphing calculators around 1991. It keeps every CHIP-8 instruction and adds a high-resolution mode, scrolling, bigger sprites and a bigger font. Adding it is a good exercise in extending a working system without breaking what it already does. Every existing test must still pass when you finish.

### What SUPER-CHIP Adds

| Opcode | Mnemonic | Effect |
| --- | --- | --- |
| `00CN` | `SCD N` | Scroll the display down by `N` pixels |
| `00FB` | `SCR` | Scroll the display right by 4 pixels |
| `00FC` | `SCL` | Scroll the display left by 4 pixels |
| `00FD` | `EXIT` | Stop the program |
| `00FE` | `LOW` | Switch to 64 × 32 |
| `00FF` | `HIGH` | Switch to 128 × 64 |
| `DXY0` | `DRW VX, VY, 0` | Draw a 16 × 16 sprite from 32 bytes at `I` |
| `FX30` | `LD HF, VX` | Point `I` at a large 8 × 10 digit glyph |
| `FX75` | `LD R, VX` | Save `V0` through `VX` to persistent storage |
| `FX85` | `LD VX, R` | Load `V0` through `VX` from persistent storage |

The persistent storage was a set of user flags on the calculator that survived between runs. Games use it for high scores.

### Design Decisions

Extensions force choices. Make them consciously and write them down.

| Question | Choice here | Alternative |
| --- | --- | --- |
| How is low resolution stored? | As a real 64 × 32 image in the first part of a larger buffer. The frontend doubles it for display | Always store 128 × 64 and draw each low-resolution pixel as a 2 × 2 block, which is how the calculator did it |
| What happens to the picture on a mode switch? | It is cleared | The original left it on screen |
| How big is `DXY0` in low resolution? | 16 × 16, as in high resolution | The original drew 8 × 16 |
| How far does a scroll move in low resolution? | By low-resolution pixels | The original moved by high-resolution pixels, giving "half-pixel" scrolls |
| How many persistent registers? | 16, as XO-CHIP later defined | The calculator had 8 |

The left-hand column is what the community calls **modern** SUPER-CHIP, and it is what almost all current programs and test ROMs expect. The right-hand column is **legacy** behaviour, the exact habits of the original calculator interpreter. Supporting legacy mode faithfully means more quirk switches. Start with modern.

### Constants and State

In `chip8.hpp`, replace the `display_size` line with these.

```cpp
inline constexpr std::size_t hires_width = 128;
inline constexpr std::size_t hires_height = 64;
inline constexpr std::size_t display_size = hires_width * hires_height;
inline constexpr std::size_t flag_count = 16;
inline constexpr std::uint16_t big_font_start = 0x0A0;
```

The framebuffer is now sized for the larger mode. `display_width` and `display_height` keep their old values and now mean "the low-resolution size". The large font goes directly after the small one in memory: the small font ends at `0x09F`.

Add three members to `State`, after `keys`.

```cpp
std::array<std::uint8_t, flag_count> flags{};
bool hires = false;
bool halted = false;
```

Add two public accessors to `Chip8`.

```cpp
[[nodiscard]] std::size_t width() const
{
    return state_.hires ? hires_width : display_width;
}
[[nodiscard]] std::size_t height() const
{
    return state_.hires ? hires_height : display_height;
}
```

Add four private declarations.

```cpp
void set_resolution(bool hires);
void scroll_down(std::size_t lines);
void scroll_right();
void scroll_left();
```

`width()` and `height()` report the size of the current mode. Every piece of code that used the fixed constants for drawing will use these instead. In low resolution the image occupies the first 64 × 32 entries of the buffer, laid out with 64 entries per row.

### A Large Font Without Typing 160 Bytes

SUPER-CHIP's large digits were hand-drawn. Programs do not depend on their exact shape, only on their size of 8 × 10. So build them from the font you already have by doubling every pixel in both directions.

In `chip8.cpp`, add this to the unnamed namespace after the small font.

```cpp
constexpr std::size_t big_glyph_height = 10;

constexpr std::array<std::uint8_t, 16 * big_glyph_height> make_big_font()
{
    std::array<std::uint8_t, 16 * big_glyph_height> big{};
    for (std::size_t n = 0; n < font.size(); ++n) {
        std::uint8_t doubled = 0;
        for (int bit = 0; bit < 4; ++bit) {
            if (font[n] & (0x80 >> bit)) {
                doubled |= static_cast<std::uint8_t>(0xC0 >> (bit * 2));
            }
        }
        big[n * 2] = doubled;
        big[n * 2 + 1] = doubled;
    }
    return big;
}

constexpr auto big_font = make_big_font();
```

For each of the 80 small-font bytes, the inner loop looks at its four meaningful bits and, for each one that is set, sets two adjacent bits in the output: `0xC0` is binary `1100 0000`, shifted into position. That doubles the row horizontally. Writing the result into two consecutive output bytes doubles it vertically.

`make_big_font` is `constexpr` and its result initialises a `constexpr` variable, so the compiler runs the function during compilation. The finished 160-byte table is baked into the program, and no code runs at start-up to build it.

### Reset and Halting

Replace `reset`.

```cpp
void Chip8::reset()
{
    const auto flags = state_.flags;
    state_ = State{};
    state_.flags = flags;
    std::ranges::copy(font, state_.memory.begin() + font_start);
    std::ranges::copy(big_font, state_.memory.begin() + big_font_start);
    awaited_key_.reset();
    vblank_wait_ = false;
}
```

Two changes. The large font is installed after the small one. And the persistent flags are carried across the reset, because surviving a restart is their entire purpose. A complete emulator would also write them to a file when the program exits and read them back on start.

Replace `step`.

```cpp
std::expected<void, Fault> Chip8::step()
{
    if (state_.halted) {
        return {};
    }
    const std::uint16_t address = state_.pc;
    const Opcode op = fetch();
    return execute(op).transform_error(
        [&](FaultKind kind) { return Fault{kind, address, op.raw}; });
}
```

Once a program executes `00FD`, the machine is halted and `step` does nothing. The frontend can read `state().halted` and close the window or show a message.

### System Instructions and Scrolling

Replace `execute_system`.

```cpp
std::expected<void, FaultKind> Chip8::execute_system(Opcode op)
{
    if ((op.raw & 0xFFF0) == 0x00C0) {
        scroll_down(op.n());
        return {};
    }

    switch (op.raw) {
    case 0x00E0:
        state_.display.fill(0);
        break;
    case 0x00EE:
        if (state_.sp == 0) {
            return std::unexpected{FaultKind::stack_underflow};
        }
        state_.pc = state_.stack[--state_.sp];
        break;
    case 0x00FB:
        scroll_right();
        break;
    case 0x00FC:
        scroll_left();
        break;
    case 0x00FD:
        state_.halted = true;
        break;
    case 0x00FE:
        set_resolution(false);
        break;
    case 0x00FF:
        set_resolution(true);
        break;
    default:
        return std::unexpected{FaultKind::unknown_opcode};
    }
    return {};
}
```

`00CN` carries its scroll distance in the last nibble, so it cannot be a `case` label. The mask test in front of the `switch` matches all sixteen variants.

Add the four helpers.

```cpp
void Chip8::set_resolution(bool hires)
{
    state_.hires = hires;
    state_.display.fill(0);
}

void Chip8::scroll_down(std::size_t lines)
{
    const std::size_t w = width();
    const std::size_t h = height();
    const std::span screen{state_.display.data(), w * h};

    std::ranges::copy_backward(screen.first((h - lines) * w), screen.end());
    std::ranges::fill(screen.first(lines * w), std::uint8_t{0});
}

void Chip8::scroll_right()
{
    const std::size_t w = width();
    for (std::size_t y = 0; y < height(); ++y) {
        const std::span row{state_.display.data() + y * w, w};
        std::ranges::copy_backward(row.first(w - 4), row.end());
        std::ranges::fill(row.first(4), std::uint8_t{0});
    }
}

void Chip8::scroll_left()
{
    const std::size_t w = width();
    for (std::size_t y = 0; y < height(); ++y) {
        const std::span row{state_.display.data() + y * w, w};
        std::ranges::copy(row.subspan(4), row.begin());
        std::ranges::fill(row.last(4), std::uint8_t{0});
    }
}
```

Scrolling is copying. To scroll down, every row moves to a higher index, and the vacated rows at the top are cleared.

`std::span` makes this tidy. `screen` views just the part of the buffer the current mode uses. `screen.first(...)` is the block of rows that will survive, and it is copied so that it ends at the end of the screen.

The direction of the copy matters. Source and destination overlap, and the data is moving toward higher indices. Copying front to back would overwrite rows before they had been read. `copy_backward` starts from the last element, so each element is read before anything is written over it. Scrolling left moves data toward lower indices, where an ordinary forward `copy` is the safe direction.

| Scroll | Data moves toward | Safe copy | Cleared afterwards |
| --- | --- | --- | --- |
| Down | Higher indices | `copy_backward` | Top rows |
| Right | Higher indices | `copy_backward` | Left 4 columns of each row |
| Left | Lower indices | `copy` | Right 4 columns of each row |

### Drawing in Two Resolutions

Replace `draw`.

```cpp
void Chip8::draw(Opcode op)
{
    const std::size_t w = width();
    const std::size_t h = height();
    const bool large = op.n() == 0;
    const std::size_t rows = large ? 16 : op.n();
    const std::size_t columns = large ? 16 : 8;

    const std::size_t origin_x = state_.v[op.x()] % w;
    const std::size_t origin_y = state_.v[op.y()] % h;
    std::uint8_t collision = 0;

    for (std::size_t row = 0; row < rows; ++row) {
        std::size_t py = origin_y + row;
        if (py >= h) {
            if (quirks_.sprites_clip) {
                break;
            }
            py %= h;
        }

        const std::size_t address = state_.i + row * (large ? 2 : 1);
        const std::uint8_t high = read(address);
        const std::uint8_t low = large ? read(address + 1) : 0;
        const unsigned bits = static_cast<unsigned>(high << 8 | low);
        for (std::size_t column = 0; column < columns; ++column) {
            if ((bits & (0x8000u >> column)) == 0) {
                continue;
            }
            std::size_t px = origin_x + column;
            if (px >= w) {
                if (quirks_.sprites_clip) {
                    break;
                }
                px %= w;
            }

            std::uint8_t& pixel = state_.display[py * w + px];
            collision |= pixel;
            pixel ^= 1;
        }
    }

    state_.v[0xF] = collision;
    vblank_wait_ = quirks_.display_wait;
}
```

The structure is unchanged. Three things were generalised.

- **Screen size** comes from `width()` and `height()` instead of constants.
- **Sprite size** is 16 × 16 when the height nibble is zero, and 8 × `N` otherwise.
- **Row data** is assembled into one 16-bit value either way. A wide sprite supplies two bytes per row. A narrow sprite supplies one, placed in the high half, with zeros below. The bit mask then starts at `0x8000` for both.

Treating the narrow case as a special form of the wide case leaves a single inner loop to maintain and test.

### Font and Flag Instructions

Add three cases to the `switch` in `execute_misc`.

```cpp
case 0x30:
    state_.i = low_word(big_font_start + (v[x] & 0xF) * big_glyph_height);
    break;
case 0x75:
    std::ranges::copy_n(v.begin(), op.x() + 1, state_.flags.begin());
    break;
case 0x85:
    std::ranges::copy_n(state_.flags.begin(), op.x() + 1, v.begin());
    break;
```

`FX30` mirrors `FX29` with the large font's address and height. `FX75` and `FX85` copy `X + 1` registers to or from the flags, the same inclusive count as the memory instructions.

### Presenting Two Resolutions

The frontend needs to know the mode, so `present` now takes the whole `State`. Change its declaration in `platform.hpp` to `void present(const chip8::State& state);` and replace the function.

```cpp
void Platform::present(const chip8::State& state)
{
    const std::size_t shift = state.hires ? 0 : 1;
    const std::size_t stride = state.hires ? chip8::hires_width : chip8::display_width;

    std::array<std::uint32_t, chip8::display_size> pixels{};
    for (std::size_t y = 0; y < chip8::hires_height; ++y) {
        for (std::size_t x = 0; x < chip8::hires_width; ++x) {
            const bool lit = state.display[(y >> shift) * stride + (x >> shift)] != 0;
            pixels[y * chip8::hires_width + x] =
                lit ? foreground_colour : background_colour;
        }
    }

    const int pitch = static_cast<int>(chip8::hires_width * sizeof(std::uint32_t));
    SDL_UpdateTexture(texture_.get(), nullptr, pixels.data(), pitch);
    SDL_RenderClear(renderer_.get());
    SDL_RenderTexture(renderer_.get(), texture_.get(), nullptr, nullptr);
    SDL_RenderPresent(renderer_.get());

    if (!vsync_) {
        SDL_Delay(1);
    }
}
```

The texture is always 128 × 64. In high resolution, `shift` is 0 and each texture pixel reads the framebuffer entry with the same coordinates. In low resolution, `shift` is 1, so the coordinates are halved, and each framebuffer entry covers a 2 × 2 block of the texture.

Four small edits finish the job.

- In the `Platform` constructor, use `chip8::hires_width` and `chip8::hires_height` for `width` and `height`, so that the texture and logical size become 128 × 64.
- In the same place, halve the window size by passing `width * scale / 2` and `height * scale / 2`, so that `--scale` keeps its meaning.
- In `main.cpp`, call `platform.present(machine.state())`.
- In `main.cpp`, extend the loop condition to `platform.process_events(machine) && !machine.state().halted`, so that `00FD` closes the program.

The headless runner's `print_display` still prints the 64 × 32 region. Give it the same treatment with `width()` and `height()` if you want to inspect high-resolution output in the terminal.

### Testing the Extension

Create `tests/schip_tests.cpp` and add it to the test target with `target_sources(chip8_tests PRIVATE tests/schip_tests.cpp)`.

```cpp
#include "chip8.hpp"

#include <catch2/catch_test_macros.hpp>

#include <algorithm>
#include <cstdint>
#include <vector>

using chip8::Chip8;
using chip8::Quirks;

namespace {

Chip8 boot(const std::vector<std::uint8_t>& rom)
{
    Chip8 machine{Quirks::super_chip()};
    REQUIRE(machine.load(rom).has_value());
    return machine;
}

void step(Chip8& machine, int count)
{
    for (int n = 0; n < count; ++n) {
        REQUIRE(machine.step().has_value());
    }
}

bool pixel(const Chip8& machine, std::size_t x, std::size_t y)
{
    return machine.state().display[y * machine.width() + x] != 0;
}

std::size_t lit_pixels(const Chip8& machine)
{
    return static_cast<std::size_t>(std::ranges::count(machine.state().display, 1));
}

} // namespace
```

These programs include sprite data, so the helpers take raw bytes instead of opcodes. `pixel` uses `machine.width()` because the row length now depends on the mode.

```cpp
TEST_CASE("DXY0 draws a 16x16 sprite")
{
    std::vector<std::uint8_t> rom{0x00, 0xFF, 0x60, 0x08, 0x61,
                                  0x04, 0xA2, 0x0A, 0xD0, 0x10};
    rom.insert(rom.end(), 32, 0xFF);
    rom[10] = 0x80;
    rom[11] = 0x01;

    Chip8 machine = boot(rom);
    step(machine, 5);

    CHECK(lit_pixels(machine) == 15 * 16 + 2);
    CHECK(pixel(machine, 8, 4));
    CHECK_FALSE(pixel(machine, 9, 4));
    CHECK(pixel(machine, 23, 4));
    CHECK(pixel(machine, 23, 19));
    CHECK_FALSE(pixel(machine, 24, 19));
    CHECK(machine.state().v[0xF] == 0);
}
```

The sprite is sixteen rows of sixteen lit pixels, except that the first row has only its two end pixels lit. That single odd row proves the two bytes of a row are read in the right order and that both ends land in the right columns.

```cpp
TEST_CASE("scrolling moves the picture and blanks the exposed edge")
{
    const std::vector<std::uint8_t> prelude{0x60, 0x0A, 0x61, 0x05,
                                            0xF2, 0x29, 0xD0, 0x15};

    SECTION("00CN scrolls down")
    {
        auto rom = prelude;
        rom.insert(rom.end(), {0x00, 0xC3});
        Chip8 machine = boot(rom);
        step(machine, 5);
        CHECK(lit_pixels(machine) == 14);
        CHECK(pixel(machine, 10, 8));
        CHECK_FALSE(pixel(machine, 10, 5));
    }

    SECTION("00FB scrolls right by four")
    {
        auto rom = prelude;
        rom.insert(rom.end(), {0x00, 0xFB});
        Chip8 machine = boot(rom);
        step(machine, 5);
        CHECK(lit_pixels(machine) == 14);
        CHECK(pixel(machine, 14, 5));
        CHECK_FALSE(pixel(machine, 10, 5));
    }

    SECTION("00FC scrolls left by four")
    {
        auto rom = prelude;
        rom.insert(rom.end(), {0x00, 0xFC});
        Chip8 machine = boot(rom);
        step(machine, 5);
        CHECK(lit_pixels(machine) == 14);
        CHECK(pixel(machine, 6, 5));
    }

    SECTION("pixels pushed past the edge are lost")
    {
        Chip8 machine =
            boot({0x60, 0x3C, 0xF1, 0x29, 0xD0, 0x05, 0x00, 0xFB, 0x00, 0xFC});
        step(machine, 5);
        CHECK(lit_pixels(machine) == 0);
    }
}
```

Each section draws a glyph, scrolls once, and checks that a known pixel moved by the right distance in the right direction and that nothing was lost or duplicated. The last section pushes a glyph off the right edge and scrolls back: it must be gone, not wrapped.

```cpp
TEST_CASE("FX75 and FX85 persist registers across a reset")
{
    Chip8 machine = boot({0x60, 0x11, 0x61, 0x22, 0x62, 0x33, 0xF2, 0x75});
    step(machine, 4);

    REQUIRE(machine.load(std::vector<std::uint8_t>{0xF2, 0x85}).has_value());
    CHECK(machine.state().v[1] == 0);
    step(machine, 1);
    CHECK(machine.state().v[0] == 0x11);
    CHECK(machine.state().v[1] == 0x22);
    CHECK(machine.state().v[2] == 0x33);
}
```

Further cases worth writing: both mode switches clear the screen and change `width()`, a sprite in high resolution can reach column 127 and row 63, `FX30` draws a digit with exactly four times the lit pixels of the small one, and `00FD` halts.

Now run the whole suite. Every original CHIP-8 test must pass unchanged, which is the proof that the extension broke nothing. Then run `5-quirks.ch8` with `--profile schip`, choosing SUPER-CHIP and then the modern variant, and `8-scrolling.ch8` in each of its SUPER-CHIP modes. The reference implementation passes all of them.

### Legacy Behaviour

If you want to reproduce the calculator exactly, these are the behaviours to put behind further switches.

| Area | Legacy SUPER-CHIP behaviour |
| --- | --- |
| Display wait | Active in low resolution, absent in high resolution |
| Scrolling in low resolution | Moves by high-resolution pixels, so `00C1` moves half a low-resolution pixel |
| `DXY0` in low resolution | Draws 8 × 16 |
| Collision in high resolution | `VF` receives the number of sprite rows that collided or ran off the bottom, not just 0 or 1 |
| Mode switch | Leaves the old picture on screen |
| `FX55`, `FX65` | The earliest calculator interpreter advanced `I` by `X`, one less than the original |

The half-pixel scroll is the reason the calculator's "store everything at 128 × 64" design matters for legacy accuracy. It cannot be represented in a true 64 × 32 buffer.

## XO-CHIP at a Glance

XO-CHIP is the modern extension defined alongside the Octo assembler. It builds on SUPER-CHIP and is what most new CHIP-8 games target. This section is a map for implementing it yourself, which is the natural next project.

### What XO-CHIP Adds

| Opcode | Octo syntax | Effect |
| --- | --- | --- |
| `00DN` | `scroll-up n` | Scroll up by `N` pixels |
| `5XY2` | `save vx - vy` | Write registers `VX` through `VY` to memory at `I`, without changing `I` |
| `5XY3` | `load vx - vy` | Read registers `VX` through `VY` from memory at `I`, without changing `I` |
| `F000 NNNN` | `i := long NNNN` | Load a full 16-bit address into `I`. This instruction is four bytes long |
| `FN01` | `plane n` | Select which of two drawing planes later draw, clear and scroll instructions affect |
| `F002` | `audio` | Load a 16-byte sound pattern from memory at `I` |
| `FX3A` | `pitch := vx` | Set the playback rate of the sound pattern |

It also raises memory to 64 KB, wraps sprites at the screen edges, and widens the persistent flags to sixteen.

### Implementation Guidance

| Feature | What changes in your design |
| --- | --- |
| 64 KB memory | `memory_size` becomes 65,536. Because every access already goes through `read` and `write`, nothing else moves. `I` is already 16 bits wide |
| Four-byte instruction | Every skip must check whether the instruction being skipped is `F000`. If so, it skips four bytes instead of two |
| Two planes | Each pixel becomes two bits, giving four colours. The simplest representation keeps one byte per pixel and uses bits 0 and 1. Drawing, clearing and scrolling all apply only to the planes in the current mask |
| Sprites with both planes selected | The sprite data holds the rows for plane 1 followed by the rows for plane 2, so it is twice as long |
| Sound pattern | The 16 bytes are 128 one-bit samples played in a loop while the sound timer is non-zero. The rate is 4000 × 2^((pitch − 64) / 48) samples per second |
| Speed | Games expect anywhere from tens to thousands of instructions per frame |

Work in this order: memory size and `F000` with the skip rule, then `5XY2` and `5XY3`, then scroll-up, then planes, then sound. The first three are an afternoon. Planes touch every display routine and deserve careful tests. The quirks and scrolling test ROMs both have XO-CHIP modes to check your work.

## Performance and Architecture

### How Fast Is It Already?

A release build of the core in this document executes roughly a hundred million CHIP-8 instructions per second on one core of an ordinary modern processor. A classic game needs about 660. The interpreter is more than a hundred thousand times faster than it has to be.

So nothing in this section is needed to play CHIP-8. It is here because these are the techniques that matter when you emulate machines that are a million times more demanding, and CHIP-8 is small enough to practise them on safely.

The first rule of optimisation still applies: measure before and after, and keep the simple version as a reference to test against.

### A Bit-Packed Display

One byte per pixel is easy and wasteful. A row of the CHIP-8 screen is 64 pixels, and a 64-bit integer has 64 bits. The entire display fits in 32 integers, and a whole sprite row can be drawn with one XOR.

Create `src/packed_display.hpp`.

```cpp
#pragma once

#include <array>
#include <bit>
#include <cstddef>
#include <cstdint>
#include <span>

namespace chip8 {

using PackedDisplay = std::array<std::uint64_t, 32>;

[[nodiscard]] constexpr bool packed_pixel(const PackedDisplay& display, std::size_t x,
                                          std::size_t y)
{
    return (display[y] >> (63 - x) & 1) != 0;
}

constexpr bool draw_packed(PackedDisplay& display, std::span<const std::uint8_t> sprite,
                           std::size_t x, std::size_t y, bool clip)
{
    x %= 64;
    y %= 32;
    std::uint64_t collisions = 0;

    for (std::size_t row = 0; row < sprite.size(); ++row) {
        std::size_t py = y + row;
        if (py >= 32) {
            if (clip) {
                break;
            }
            py %= 32;
        }

        const std::uint64_t aligned = std::uint64_t{sprite[row]} << 56;
        const std::uint64_t mask =
            clip ? aligned >> x : std::rotr(aligned, static_cast<int>(x));
        collisions |= display[py] & mask;
        display[py] ^= mask;
    }
    return collisions != 0;
}

} // namespace chip8
```

Bit 63 of each row is the leftmost pixel, which keeps the picture in reading order.

```text
sprite byte            10110000
aligned  (<< 56)       10110000 00000000 00000000 ... 00000000      bit 63 on the left
mask     (>> x, x=3)   00010110 00000000 00000000 ... 00000000      moved to column 3
row & mask             which lit pixels the sprite overlaps         collision
row ^= mask            draw
```

`aligned` places the eight sprite bits at the far left of a 64-bit value. Shifting right by `x` moves them to their column. If the sprite hangs over the right edge, the shift pushes the excess bits off the end, which is clipping with no extra code. For the wrapping behaviour, `std::rotr` rotates instead: bits that fall off the right re-enter on the left.

Collision detection becomes one AND per row, and drawing one XOR per row. The inner loop over eight bits has disappeared entirely.

| | Byte per pixel | Bit-packed |
| --- | --- | --- |
| Memory | 2048 bytes | 256 bytes |
| Operations per sprite row | Up to 8 tests, 8 XORs | 1 shift, 1 AND, 1 XOR |
| Clear screen | Fill 2048 bytes | Fill 32 integers |
| Reading one pixel | One array index | Shift and mask |
| Ease of debugging | Obvious | Needs a helper |

This trick generalises. Emulators for larger machines often represent a scanline or a tile row as a machine word for the same reason.

### Differential Testing

How do you know the fast version is right? You already own a slow version that is known to be correct. Run both on the same inputs and require identical results. This is **differential testing**, and it is the standard way to validate an optimised implementation.

Create `tests/packed_display_tests.cpp`.

```cpp
#include "chip8.hpp"
#include "packed_display.hpp"

#include <catch2/catch_test_macros.hpp>

#include <cstdint>
#include <random>
#include <vector>

using chip8::Chip8;
using chip8::Quirks;

namespace {

struct DrawCase {
    std::uint8_t x;
    std::uint8_t y;
    std::vector<std::uint8_t> sprite;
};

std::vector<DrawCase> random_cases(std::size_t count, std::uint32_t seed)
{
    std::mt19937 rng{seed};
    std::vector<DrawCase> cases(count);
    for (DrawCase& entry : cases) {
        entry.x = static_cast<std::uint8_t>(rng());
        entry.y = static_cast<std::uint8_t>(rng());
        entry.sprite.resize(1 + rng() % 15);
        for (std::uint8_t& byte : entry.sprite) {
            byte = static_cast<std::uint8_t>(rng());
        }
    }
    return cases;
}

std::vector<std::uint8_t> build_rom(const std::vector<DrawCase>& cases)
{
    std::vector<std::uint8_t> code;
    std::vector<std::uint8_t> data;
    const std::size_t data_start = chip8::program_start + cases.size() * 8;

    for (const DrawCase& entry : cases) {
        const std::size_t address = data_start + data.size();
        code.insert(code.end(), {0x60, entry.x, 0x61, entry.y});
        code.push_back(static_cast<std::uint8_t>(0xA0 | address >> 8));
        code.push_back(static_cast<std::uint8_t>(address & 0xFF));
        code.push_back(0xD0);
        code.push_back(static_cast<std::uint8_t>(0x10 | entry.sprite.size()));
        data.insert(data.end(), entry.sprite.begin(), entry.sprite.end());
    }
    code.insert(code.end(), data.begin(), data.end());
    return code;
}

} // namespace

TEST_CASE("the packed display matches the reference renderer")
{
    for (const bool clip : {true, false}) {
        Quirks quirks = Quirks::cosmac_vip();
        quirks.sprites_clip = clip;

        const auto cases = random_cases(120, clip ? 1 : 2);
        Chip8 reference{quirks};
        REQUIRE(reference.load(build_rom(cases)).has_value());
        chip8::PackedDisplay packed{};

        for (const DrawCase& entry : cases) {
            for (int n = 0; n < 4; ++n) {
                REQUIRE(reference.step().has_value());
            }
            const bool collided =
                chip8::draw_packed(packed, entry.sprite, entry.x, entry.y, clip);

            REQUIRE(reference.state().v[0xF] == (collided ? 1 : 0));
            for (std::size_t y = 0; y < chip8::display_height; ++y) {
                for (std::size_t x = 0; x < chip8::display_width; ++x) {
                    const bool expected =
                        reference.state().display[y * chip8::display_width + x] != 0;
                    REQUIRE(chip8::packed_pixel(packed, x, y) == expected);
                }
            }
        }
    }
}
```

`random_cases` generates 120 sprites with random positions, heights and contents. `build_rom` turns them into a real CHIP-8 program: for each sprite, four instructions that load the coordinates, point `I` at the sprite's bytes, and draw. The sprite data follows the code.

The test then runs that program on the reference machine four instructions at a time, applies the same sprite to the packed display, and compares the collision flag and every one of the 2048 pixels. It does this for both the clipping and the wrapping behaviour, with fixed seeds so that any failure is repeatable.

Because sprites pile up on screen, later draws collide with earlier ones, so collisions, erasures and edge cases are all exercised without anyone enumerating them by hand.

Add the file to the test target by appending this to `CMakeLists.txt`.

```cmake
if(CHIP8_BUILD_TESTS)
    target_sources(chip8_tests PRIVATE tests/packed_display_tests.cpp)
endif()
```

To adopt the packed display in the core, change `State::display` to `PackedDisplay`, call `draw_packed` from `draw`, and have the frontend read pixels with `packed_pixel`. With the differential test in place, you can make that change with confidence.

### Dispatch Strategies

**Dispatch** is how an interpreter gets from an opcode to the code that implements it. It is the hottest path in any interpreter.

| Strategy | How it works | Trade-off |
| --- | --- | --- |
| `switch` | The compiler builds a jump table from the case values | Simple and fast. Used in this project |
| Function pointer table | An array of functions indexed by the opcode's top bits | Easy to extend and to fill in at run time, but every instruction costs an indirect call |
| Computed goto | Each handler ends by jumping straight to the next handler through a table of code addresses | Better branch prediction, but a compiler extension, not standard C++ |
| Tail-call threading | Each handler is a function that ends by calling the next one, with the compiler required to turn the call into a jump | The same benefit in a more structured form. Also needs compiler-specific attributes |

A function pointer table looks like this.

```cpp
struct Machine {
    std::uint16_t pc = 0x200;
    std::array<std::uint8_t, 16> v{};
};

using Handler = void (*)(Machine&, std::uint16_t);

void jump(Machine& machine, std::uint16_t opcode)
{
    machine.pc = opcode & 0x0FFF;
}

void load(Machine& machine, std::uint16_t opcode)
{
    machine.v[(opcode >> 8) & 0xF] = static_cast<std::uint8_t>(opcode);
}

void unknown(Machine&, std::uint16_t) {}

constexpr std::array<Handler, 16> handlers{
    unknown, jump,    unknown, unknown, unknown, unknown, load,    unknown,
    unknown, unknown, unknown, unknown, unknown, unknown, unknown, unknown,
};

void dispatch(Machine& machine, std::uint16_t opcode)
{
    handlers[opcode >> 12](machine, opcode);
}
```

`Handler` is the type "pointer to a function taking a machine and an opcode". `handlers` holds sixteen of them, one per top nibble, and `dispatch` indexes the table and calls the result. This small example wires up only two families and sends the rest to `unknown`.

For CHIP-8, a `switch` compiles to essentially the same jump table with less ceremony. Tables come into their own for processors with 256 or more opcodes, where they are often generated by a script from a description of the instruction set.

### Caching and Recompilation

An interpreter decodes each instruction every time it executes. A loop that runs a million times is decoded a million times. Two techniques avoid the repetition.

**Decode caching** decodes each address once and stores the result, for example as a handler pointer plus operands already extracted. Execution then reads from the cache.

**Dynamic recompilation**, also called a just-in-time compiler or JIT, goes further. It translates a run of guest instructions, up to the next jump, into a block of real host machine code, stores it, and thereafter executes that block directly. This is how emulators for more recent consoles reach playable speeds.

Both face the same enemy: **self-modifying code**. CHIP-8 programs can and do write into their own instructions, since code and data share memory and `FX55` or `FX33` can target any address. A cached or compiled version of an instruction is then stale. Every such system needs an invalidation scheme, typically marking cached entries as invalid whenever a write lands on their addresses. Your `write` function is the single place where that hook would go, which is another reason to route all memory access through one function.

### Accuracy Versus Speed

The interpreter here executes a fixed number of instructions per frame, as though every instruction took the same time. On real hardware they did not. Drawing a tall sprite took far longer than loading a register.

| Level | Approach | Gets right |
| --- | --- | --- |
| Instruction counting | A fixed number per frame | Almost every game |
| Cycle costs | Give each instruction a cost matching the original machine and spend a budget per frame | Game speed that varies the way it did originally |
| Low-level emulation | Emulate the 1802 processor and the video chip, and run the original interpreter program on top | Everything, including machine-code calls and video timing artefacts |

Each level costs more work and more processing. The engineering skill is in choosing the cheapest level that satisfies the programs you care about, and structuring the code so that you can move up a level later.

## Save States and Rewind

A **save state** is a snapshot of the whole machine that can be restored later. Because `Chip8` holds only plain values, the compiler-generated copy is a complete and correct snapshot.

```cpp
const chip8::Chip8 snapshot = machine;
assert(machine.run_frame(11).has_value());
machine = snapshot;
```

The first line saves. The machine then runs a frame, and the last line puts everything back as it was. Registers, memory, display, timers, stack, pending key wait and random generator all come along.

**Rewind** is a history of snapshots. Create `src/rewind.hpp`.

```cpp
#pragma once

#include "chip8.hpp"

#include <cstddef>
#include <deque>

namespace chip8 {

class Rewind {
public:
    explicit Rewind(std::size_t capacity) : capacity_{capacity} {}

    void record(const Chip8& machine)
    {
        if (history_.size() == capacity_) {
            history_.pop_front();
        }
        history_.push_back(machine);
    }

    [[nodiscard]] bool step_back(Chip8& machine)
    {
        if (history_.empty()) {
            return false;
        }
        machine = history_.back();
        history_.pop_back();
        return true;
    }

private:
    std::size_t capacity_;
    std::deque<Chip8> history_;
};

} // namespace chip8
```

`record` appends a copy of the machine and, once the history is full, drops the oldest. `step_back` restores the newest copy and removes it. `std::deque` allows cheap insertion and removal at both ends, which is exactly this usage pattern.

A machine is about 11 KB on a 64-bit system, most of it memory, display and the random generator's internal table. Recording every frame costs under 700 KB per second, so ten seconds of rewind is a few megabytes. In a frontend, call `record` before each `run_frame`, and while a rewind key is held, call `step_back` instead of running.

Create `tests/rewind_tests.cpp`.

```cpp
#include "chip8.hpp"
#include "rewind.hpp"

#include <catch2/catch_test_macros.hpp>

#include <cstdint>
#include <vector>

using chip8::Chip8;
using chip8::Quirks;

TEST_CASE("rewinding restores earlier frames exactly")
{
    const std::vector<std::uint8_t> rom{0xC0, 0xFF, 0xF0, 0x29, 0xD0, 0x05, 0x12, 0x00};
    Chip8 machine{Quirks::cosmac_vip(), 7};
    REQUIRE(machine.load(rom).has_value());

    chip8::Rewind rewind{120};
    std::vector<chip8::State> seen;
    for (int frame = 0; frame < 60; ++frame) {
        rewind.record(machine);
        seen.push_back(machine.state());
        REQUIRE(machine.run_frame(11).has_value());
    }

    for (int frame = 59; frame >= 30; --frame) {
        REQUIRE(rewind.step_back(machine));
        CHECK(machine.state() == seen[static_cast<std::size_t>(frame)]);
    }

    const chip8::State resumed_from = machine.state();
    REQUIRE(machine.run_frame(11).has_value());
    CHECK(machine.state() == seen[31]);
    CHECK_FALSE(machine.state() == resumed_from);
}
```

The test records sixty frames while also keeping its own list of the states it saw. Stepping back thirty times must reproduce those states in reverse. Then comes the important part: running forward one frame from the rewound point must produce exactly the state that originally followed it. That holds only because the random generator is part of the snapshot. If it were not, the replayed frame would draw different random numbers and history would diverge.

Add the file to the test target.

```cmake
if(CHIP8_BUILD_TESTS)
    target_sources(chip8_tests PRIVATE tests/rewind_tests.cpp)
endif()
```

### Saving to Disk

Writing a snapshot to a file needs more care than copying it in memory. Do not dump the raw bytes of the struct.

| Problem with raw bytes | Consequence |
| --- | --- |
| Compilers insert padding between members | Files differ between compilers and settings |
| Byte order and type sizes vary by platform | A file from one machine loads as garbage on another |
| The struct changes when you add a feature | Old save files silently load into the wrong members |

A robust format writes a short identifying signature, then a version number, then each member in a defined order, with multi-byte values in a defined byte order. The loader checks the signature and version before trusting anything, and validates values such as the stack pointer against their legal range, because a save file is untrusted input just as a ROM is.

## Display and Audio Polish

### Flicker

CHIP-8 games move objects by erasing and redrawing them. Between the erase and the redraw there is a moment when the object is missing, and if a frame is presented in that moment the object blinks. Original televisions and their slow phosphors hid much of this. A modern display shows every frame crisply.

The standard remedy imitates the phosphor. Keep a brightness value for every pixel instead of a simple on or off. Each frame, a lit pixel is set to full brightness and an unlit pixel fades:

```text
brightness = lit ? 1.0 : brightness * decay        decay around 0.6 to 0.8
colour     = blend(background, foreground, brightness)
```

A pixel that blinks off for one frame only dims slightly, and the eye sees a steady image. This lives entirely in the frontend. The core's display stays a truthful record of the machine.

### Softer Beeps

An abrupt start or stop of a square wave produces an audible click. Ramp the volume up over the first few milliseconds of a beep and down over the last few. Because the audio function already generates samples one at a time, this is a matter of moving the current volume a small step toward its target on each sample.

### Presentation

- Let the user choose colours. Green or amber on black evokes old monitors.
- Keep integer scaling, so that every CHIP-8 pixel is the same size.
- Show the ROM name and the active profile in the window title.
- Pause emulation when the window loses focus.

## Porting

Everything outside `platform.cpp` and `main.cpp` is standard C++ with no dependencies. Porting means writing a new platform layer that does five things: deliver key changes, call `run_frame` sixty times a second, show the framebuffer, make a tone, and load a file.

| Target | Notes |
| --- | --- |
| Web browser | Compile with Emscripten. A browser page must not run an endless loop, so the body of the main loop becomes a function the browser calls once per frame. SDL 3 supports this structure directly through its callback-style entry points |
| Terminal | Draw with block characters, as the headless runner does, and read keys without waiting for Enter |
| Microcontroller | The core needs about 11 KB of memory for its state. Pair it with a small display and a keypad matrix. Replace `std::mt19937` with a smaller generator if memory is tight |
| Another GUI toolkit | Anything that can draw a texture and report key events will do |

If a port requires a change inside the core, treat that as a design problem in the core's interface and fix the interface.

## Where to Go Next

You have now built a complete virtual machine with its tools. Here is the well-trodden path onward.

| Step | New ideas it teaches |
| --- | --- |
| Finish XO-CHIP | Bit planes, variable-length instructions, sampled audio |
| Write a game in Octo | Seeing the machine from the programmer's side makes you a better emulator author |
| Space Invaders arcade machine (Intel 8080) | A real processor with about 250 opcodes, interrupts, and hardware ports |
| Game Boy | Memory-mapped hardware, cartridge banking, a pixel pipeline, and timing between processor and video |
| NES | Tight processor-to-video synchronisation and a zoo of cartridge hardware |

What carries over unchanged: the fetch, decode, execute loop, fields and masks, flag discipline, a core with no dependencies, state as a plain value, test ROMs, tracing against a reference, and sanitizers. What is new each time is mostly volume and timing.

### Further Reading

| Resource | What it is |
| --- | --- |
| <https://github.com/Timendus/chip8-test-suite> | The test ROMs used in this document, with detailed explanations of each test |
| <https://github.com/mattmikolay/chip-8/wiki/CHIP%E2%80%908-Technical-Reference> | A reference written to match the original COSMAC VIP behaviour |
| <https://github.com/mattmikolay/chip-8/wiki/CHIP%E2%80%908-Extensions-Reference> | A catalogue of CHIP-8 variants and their extra instructions |
| <https://tobiasvl.github.io/blog/write-a-chip-8-emulator/> | A language-neutral guide with a careful treatment of ambiguous instructions |
| <http://devernay.free.fr/hacks/chip8/C8TECH10.HTM> | Cowgod's Technical Reference. Widely cited, but it describes the calculator-era behaviour of several instructions, so keep the quirks in mind while reading it |
| <https://chip8.gulrak.net/> | A table of every opcode across many CHIP-8 variants |
| <https://github.com/JohnEarnest/Octo> | The Octo assembler, its manual, and the XO-CHIP specification |
| <https://johnearnest.github.io/chip8Archive/> | A curated archive of public-domain CHIP-8, SUPER-CHIP and XO-CHIP programs |
| <https://chip-8.github.io/database/> | The community database of known ROMs and the settings they need |
| <https://chip-8.github.io/links/> | A maintained list of CHIP-8 documentation, tools and emulators |
| <https://wiki.libsdl.org/SDL3> | SDL 3 documentation |

## Glossary

| Term | Meaning |
| --- | --- |
| Accumulator (timing) | A running total of real time not yet emulated |
| Address | The number identifying one byte of memory |
| BCD | Binary-coded decimal: a number stored as separate decimal digits |
| Big-endian | Storing the most significant byte of a value first |
| Bit | A single binary digit |
| Black-box test | A test that uses only a component's public interface |
| Borrow | The event of a subtraction needing to go below zero |
| Byte | Eight bits |
| Carry | The bit that does not fit when an addition overflows |
| Clipping | Cutting off the part of a sprite that falls outside the screen |
| Core | The part of an emulator that models the machine and nothing else |
| Decode | Working out which instruction a bit pattern represents and what its operands are |
| Determinism | Producing the same results from the same inputs, every time |
| Differential testing | Checking one implementation by comparing it with another |
| Disassembler | A program that turns machine instructions into readable text |
| Dispatch | Getting from a decoded opcode to the code that implements it |
| Fault | An error raised by the emulated program doing something impossible |
| Fetch | Reading the next instruction from memory |
| Field | A group of bits within a value that has its own meaning |
| Fixed timestep | Advancing emulation in equal slices of time regardless of how fast the host redraws |
| Flag | A single bit recording a fact about the last operation |
| Framebuffer | The memory holding the current state of every pixel |
| Frontend | The part of an emulator that talks to the real screen, keyboard and speaker |
| Fuzzing | Testing with huge numbers of automatically generated inputs |
| Headless | Running without a window |
| Hertz | Times per second |
| High-level emulation | Reimplementing behaviour instead of the hardware that produced it |
| Integer promotion | The C++ rule that small integer types are widened to `int` before arithmetic |
| Interpreter | A program that carries out another machine's instructions one at a time |
| JIT | Just-in-time compiler: translates guest code to host machine code while running |
| Little-endian | Storing the least significant byte of a value first |
| Low-level emulation | Reproducing the original hardware closely enough to run its original software |
| LSB, MSB | Least and most significant bit |
| Mask | A constant used with AND to keep selected bits |
| Mnemonic | A short human-readable name for an instruction |
| Narrowing | Converting a value to a type with fewer bits, discarding the rest |
| Nibble | Four bits, one hexadecimal digit |
| Opcode | The bit pattern of an instruction |
| Pitch (graphics) | The number of bytes in one row of an image |
| Program counter | The register holding the address of the next instruction |
| PRNG | Pseudo-random number generator |
| Quirk | A behaviour that differs between CHIP-8 interpreters |
| RAII | Tying a resource's lifetime to an object so that cleanup is automatic |
| Register | A small, fast storage slot inside a processor |
| ROM | A file containing a program for the emulated machine |
| Sanitizer | Compiler-added checks that detect illegal operations at run time |
| Save state | A snapshot of the entire machine |
| Scancode | An identifier for a physical key position |
| Seed | The starting value of a pseudo-random sequence |
| Self-modifying code | A program that overwrites its own instructions |
| Sprite | A small bitmap drawn onto the screen |
| Stack | Last-in, first-out storage, used here for return addresses |
| Total function | A function with defined behaviour for every possible input |
| Undefined behaviour | An operation the C++ standard places no requirements on |
| Vertical blank | The pause between one video frame and the next |
| Vertical sync | Presenting frames in step with the monitor's refresh |
| Virtual machine | A computer defined by a specification instead of by hardware |
| Wraparound | Arithmetic that continues from zero after passing the maximum value |
| XOR | Exclusive or: 1 when the two input bits differ |