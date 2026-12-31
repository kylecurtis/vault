# Game Boy Emulation in Modern C++: From Zero to Hero

> [!info]
> Generated with Claude Fable 5.2 (Extra)
>
> This guide takes you from "I have never written an emulator" to "I can design, build, test and extend a Game Boy emulator, and I understand why every line exists". It is written to be the only document you need open.

<br/>

You will build a complete emulator of the original Game Boy (the 1989 model, known as the DMG) in C++23, and then extend it to the Game Boy Color:

- a cycle-counted CPU that implements every instruction of the Sharp SM83,
- cartridge support with the four common memory bank controllers and battery saves,
- the timer, joypad and serial port,
- a pixel processing unit that renders backgrounds, the window and sprites,
- a four-channel audio unit with proper mixing and resampling,
- a desktop frontend with video, sound and input,
- a headless test runner, unit tests and a trace logger,
- a Game Boy Color upgrade: colour palettes, tile attributes, banked memory, double speed and the video RAM transfer engine.

Along the way the guide teaches the computer science underneath: binary arithmetic, how a processor executes code, memory-mapped hardware, interrupts, clocks, digital audio and raster graphics. The last chapters push past "it runs games" into the territory of professional emulator engineering: hardware accuracy, the pixel FIFO, the Game Boy Color, save states, performance and tooling.

## How to Use This Guide

Read it in order the first time. Each chapter builds one component, explains the hardware first, then shows the code, then explains the code. Type the code rather than pasting it; emulation is learned through the fingers.

A few conventions hold throughout:

| Convention | Meaning |
|---|---|
| `0x1F` | A hexadecimal number. Hardware documentation often writes the same value as `$1F`. |
| `0b0001'1111` | A binary number. The apostrophe is a C++ digit separator. |
| bit 0 | The least significant (rightmost) bit. Bit 7 is the most significant bit of a byte. |
| `LCDC.7` | Bit 7 of the register named LCDC. |
| KiB, MiB | 1024 bytes and 1024 × 1024 bytes. |
| T-cycle, M-cycle | One tick of the 4.194304 MHz clock, and four of those ticks. Both are explained in the foundations chapter. |

Code listings are kept free of commentary. The explanation always follows the listing, so read both.

Every listing that belongs to the emulator was compiled as C++23 with warnings enabled, and the complete program was exercised by automated tests before it was pasted here. Listings appear in the same order as they sit in each source file, so assembling a file means copying its listings top to bottom.

## What an Emulator Is

A Game Boy game is a file of bytes. Some of those bytes are instructions for a processor that your computer does not have, and the instructions talk to hardware that your computer does not have either: a particular LCD controller, a particular sound chip, a particular arrangement of buttons.

An emulator is a program that pretends to be all of that hardware. It reads the game's instructions one by one and performs the effect each instruction would have had on the real machine. When the game writes a byte to the address that controls the screen, the emulator updates its own model of the screen. Sixty times a second it copies that model to a window on your monitor.

There are a few ways to build such a thing, and the vocabulary is worth knowing early.

| Term | Meaning |
|---|---|
| Interpreter | Decodes and executes one guest instruction at a time. Simple, portable, fast enough for the Game Boy by a factor of hundreds. This is what we build. |
| Dynamic recompiler (JIT) | Translates blocks of guest code into host machine code. Necessary for fast guest CPUs, unnecessary and harmful to accuracy here. |
| Low-level emulation (LLE) | Models the hardware itself, so software behaves correctly as a consequence. |
| High-level emulation (HLE) | Replaces a piece of the system with a shortcut that produces the same result, such as skipping the boot ROM by setting the registers it would have left behind. |
| Accuracy | How closely the emulator's observable behaviour matches hardware, especially timing. |

Accuracy is a spectrum, and choosing a point on it is the main architectural decision of any emulator. A design that advances time one whole instruction at a time runs most games. A design that advances time in machine cycles, so that every memory access happens at the right moment, passes far more hardware tests and costs almost nothing extra in complexity. This guide uses the second design from the start, because retrofitting timing into a finished emulator is painful and getting it right at the beginning is cheap.

## Why the Game Boy

The Game Boy is the best first target in emulation, and it remains interesting long after the first week.

- It is small. One 8-bit CPU with about 500 instructions, 64 KiB of address space, four shades of grey.
- It is thoroughly documented. The community reference known as Pan Docs describes nearly every register and quirk.
- It is testable. Hundreds of free test ROMs check individual behaviours and report pass or fail.
- It is deep. The gap between "plays Tetris" and "passes every timing test" is years of interesting problems.

The skills transfer directly. The NES, Game Boy Advance, Master System and every other classic machine use the same building blocks: a CPU core, a bus, a video chip that races the CPU, a sound chip, interrupts and timers.

## A Word on ROMs

The emulator you write is your own work and is legal to write, share and publish. Game ROMs are copyrighted software. Develop against test ROMs and homebrew, which are freely distributed for exactly this purpose, and use dumps of cartridges you own for anything else. Nintendo's boot ROM is also copyrighted; the emulator in this guide does not need it.

## The Road Ahead

The journey has five stages.

**Foundations.** How numbers are stored, how a CPU works, what a bus is, what an interrupt is, and the parts of C++ that matter for this job.

**The machine.** A tour of the Game Boy's hardware, then one chapter per component: cartridge, bus, CPU, timer, joypad, serial, PPU and APU.

**The program.** Gluing the components into a machine, then wrapping the machine in a window with sound and input.

**Proof.** Test ROMs, unit tests, trace comparison, sanitizers and a debugging playbook.

**Mastery.** Accuracy research, the pixel FIFO, a full Game Boy Color implementation, save states, rewind, performance and where to go next.

By the end you should be able to read a hardware document, turn it into a design, defend the trade-offs in that design, and prove with tests that the result is correct. That combination is what distinguishes an emulator engineer from someone who followed a tutorial.


## Foundations: Numbers, Bits and Machines

Emulation is applied computer architecture. Before touching the Game Boy, make sure the ideas in this chapter feel solid, because every later chapter leans on them. If you already write low-level code, skim the headings and slow down wherever something is unfamiliar.

### Bits and Bytes

A **bit** is a value that is either 0 or 1. Digital circuits use bits because a wire that is either "low voltage" or "high voltage" is easy to build reliably and hard to misread.

A **byte** is eight bits. Eight bits can form 2⁸ = 256 different patterns, so a byte can represent 256 different things: the numbers 0 to 255, or the numbers -128 to 127, or one of 256 instructions, or eight separate on/off switches. The bits do not know which. Meaning comes from how the hardware or the program uses them.

The Game Boy is called an 8-bit machine because its CPU processes data one byte at a time. Its addresses are 16 bits wide, which gives 2¹⁶ = 65,536 distinct memory locations.

### Binary

Binary is ordinary positional notation with base 2. Each position is worth twice the position to its right.

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Worth | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| Example | 1 | 0 | 0 | 1 | 0 | 1 | 1 | 0 |

The example row reads 128 + 16 + 4 + 2 = 150. Bit 0 is called the least significant bit and bit 7 the most significant bit.

### Hexadecimal

Binary is tedious to read, and decimal hides the bit pattern. Hexadecimal, base 16, solves both problems because one hex digit corresponds to exactly four bits. Four bits are called a **nibble**, so a byte is two hex digits.

| Dec | Bin | Hex | | Dec | Bin | Hex |
|---|---|---|---|---|---|---|
| 0 | 0000 | 0 | | 8 | 1000 | 8 |
| 1 | 0001 | 1 | | 9 | 1001 | 9 |
| 2 | 0010 | 2 | | 10 | 1010 | A |
| 3 | 0011 | 3 | | 11 | 1011 | B |
| 4 | 0100 | 4 | | 12 | 1100 | C |
| 5 | 0101 | 5 | | 13 | 1101 | D |
| 6 | 0110 | 6 | | 14 | 1110 | E |
| 7 | 0111 | 7 | | 15 | 1111 | F |

The byte `1001 0110` is `0x96`: the high nibble `1001` is 9 and the low nibble `0110` is 6. With a little practice you will see `0xF0` and think "top four bits set" without converting anything.

Everything in emulation is written in hex: addresses such as `0xFF40`, opcodes such as `0xCB`, masks such as `0x1F`.

### Unsigned Arithmetic Wraps

A byte behaves like a car odometer with a fixed number of digits. Adding 1 to `0xFF` rolls over to `0x00`, and the 1 that fell off the top is called the **carry**. Subtracting 1 from `0x00` rolls under to `0xFF`, and the 1 that had to be taken from a column that does not exist is called the **borrow**.

Mathematically, 8-bit arithmetic is arithmetic modulo 256 and 16-bit arithmetic is arithmetic modulo 65,536. The CPU records the carry in a flag so that programs can chain byte operations into wider ones.

### Signed Numbers and Two's Complement

To represent negative numbers, hardware reinterprets the upper half of the range. In **two's complement**, a byte with bit 7 set stands for its unsigned value minus 256.

| Bits | Hex | Unsigned | Signed |
|---|---|---|---|
| 0000 0000 | 0x00 | 0 | 0 |
| 0000 0001 | 0x01 | 1 | 1 |
| 0111 1111 | 0x7F | 127 | 127 |
| 1000 0000 | 0x80 | 128 | -128 |
| 1111 1110 | 0xFE | 254 | -2 |
| 1111 1111 | 0xFF | 255 | -1 |

Two facts make this representation the universal choice.

First, the same adder circuit works for both interpretations. `0x05 + 0xFE` is `0x03` with a carry out. Read as unsigned that is 5 + 254 = 259, which wraps to 3. Read as signed it is 5 + (-2) = 3. The bits are identical.

Second, negation is cheap: invert every bit and add one. `0x02` inverted is `0xFD`, plus one is `0xFE`, which is -2.

The Game Boy uses signed bytes in a few specific places, most importantly relative jumps. The instruction `JR e` adds a signed byte to the 16-bit program counter. Widening a signed byte to 16 bits must preserve its value, which means copying bit 7 into all the new upper bits. This is **sign extension**: `0xFE` becomes `0xFFFE`, and `0x05` becomes `0x0005`.

### Bitwise Operations

Bitwise operators treat a number as a row of independent bits.

| A | B | A AND B | A OR B | A XOR B |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

NOT flips a single bit. Shifts slide the whole row left or right: a left shift by one multiplies by two, a right shift by one divides by two and discards the remainder. A **rotate** is a shift where the bit that falls off one end re-enters at the other.

Hardware registers pack several small fields into one byte, so you will use the same handful of idioms constantly.

| Goal | C++ expression |
|---|---|
| Test bit `n` | `(value >> n) & 1` |
| Set bit `n` | `value \| (1 << n)` |
| Clear bit `n` | `value & ~(1 << n)` |
| Toggle bit `n` | `value ^ (1 << n)` |
| Keep the low nibble | `value & 0x0F` |
| Extract bits 5 to 3 | `(value >> 3) & 0x07` |
| Join two bytes into 16 bits | `(high << 8) \| low` |
| Split 16 bits into bytes | `value >> 8` and `value & 0xFF` |

A constant used with AND to keep or test certain bits is called a **mask**. `0x07` is a mask for the low three bits; `0x80` is a mask for bit 7.

### Carry, Borrow and Half Carry

Take the addition `0x3A + 0xC6` and do it the way you add decimal numbers on paper, one hex digit at a time.

```text
    carry:  1 1
            3 A
          + C 6
          -----
          1 0 0
```

The low digits give A + 6 = 16, which is `0x10`: write 0, carry 1 into the next digit. The high digits give 3 + C + 1 = 16 again: write 0, carry 1 out of the byte. The 8-bit result is `0x00`.

Two carries happened, and the Game Boy records both.

- The carry out of bit 7 is the **carry flag**. It means the unsigned result did not fit in a byte.
- The carry out of bit 3, from the low nibble into the high nibble, is the **half-carry flag**.

For subtraction the same two positions record borrows instead. The half carry looks odd until you meet binary-coded decimal, which is the only reason it exists.

### Binary-Coded Decimal

Games display scores, and converting a binary number to decimal digits requires division, which the Game Boy CPU cannot do in a single instruction. The workaround is **binary-coded decimal** (BCD): store one decimal digit in each nibble, so that `0x42` means forty-two.

Ordinary binary addition almost works on BCD. `0x38 + 0x45` produces `0x7D`, but the BCD answer for 38 + 45 should be `0x83`. The low digit overflowed past 9 into the hex-only range, so the fix is to add 6 to it, which skips the six unused patterns A to F and produces the carry into the next digit. The CPU has an instruction, `DAA`, that applies exactly this correction after an addition or subtraction, and it uses the half-carry flag to know whether the low digit overflowed.

### Endianness

A 16-bit value occupies two bytes of memory, and something has to decide which byte goes first. The Game Boy is **little-endian**: the low byte is stored at the lower address.

The value `0x1234` stored at address `0xC000` looks like this:

| Address | Content |
|---|---|
| 0xC000 | 0x34 |
| 0xC001 | 0x12 |

The same rule applies to instruction operands. The instruction "load `0x1234` into register pair BC" is encoded as the three bytes `01 34 12`. Whenever you read a 16-bit value from memory or from the instruction stream, the first byte you read is the low half.

### How a CPU Works

A CPU is a machine that repeats one simple loop forever.

```text
        +---------------------------------------------+
        |                                             |
        v                                             |
   +---------+      +----------+      +-----------+   |
   |  FETCH  | ---> |  DECODE  | ---> |  EXECUTE  | --+
   +---------+      +----------+      +-----------+
   read the byte    work out what     do it: move data,
   at PC, PC += 1   the byte means    do arithmetic, jump
```

Its working state lives in a small set of **registers**, storage cells inside the chip that are much faster to reach than memory.

- The **program counter** (PC) holds the address of the next instruction byte.
- The **stack pointer** (SP) holds the address of the top of the stack.
- **General registers** hold the data being worked on. The Game Boy has seven 8-bit ones: A, B, C, D, E, H and L.
- The **flags register** records facts about the last result: was it zero, did it carry.

An instruction is one byte called the **opcode**, sometimes followed by one or two operand bytes. Here is a tiny real program, shown as addresses, raw bytes and the human-readable assembly form.

```text
0x0150:  3E 05       LD A, 0x05        put 5 in A
0x0152:  06 03       LD B, 0x03        put 3 in B
0x0154:  80          ADD A, B          A = A + B = 8
0x0155:  EA 00 C0    LD (0xC000), A    store A at address 0xC000
0x0158:  18 FE       JR -2             jump back two bytes: loop forever
```

Walk through it the way the CPU does. PC starts at `0x0150`. The CPU fetches `0x3E`, recognises "load the next byte into A", fetches `0x05`, and stores it. PC is now `0x0152`. The pattern repeats. At `0x0155` the opcode `0xEA` needs a 16-bit address, which arrives low byte first: `00` then `C0`. At `0x0158` the opcode `0x18` reads a signed offset, `0xFE`, which is -2. By then PC has advanced to `0x015A`, and adding -2 lands back on `0x0158`, so the program spins in place.

The CPU has no idea what a variable, a function or a loop is. Those are patterns that compilers and programmers build out of loads, arithmetic and jumps.

#### The Stack

The stack is a region of ordinary memory used as a pile. SP points at the most recently pushed byte. On the Game Boy the stack grows downward: **pushing** a 16-bit value subtracts two from SP and writes the value there; **popping** reads it back and adds two.

The stack exists mainly for subroutines. `CALL address` pushes the address of the following instruction and then jumps. `RET` pops that address back into PC. Because each call pushes and each return pops, subroutines can nest to any depth.

#### Flags and Decisions

Conditional instructions consult the flags. `JR NZ, offset` means "jump if the zero flag is clear". A loop that counts down is therefore `DEC B` followed by `JR NZ` back to the top: the decrement sets the zero flag when B reaches zero, and the jump falls through.

### Memory, Buses and Memory-Mapped I/O

The CPU connects to everything else through a **bus**, which is a bundle of shared wires.

- The **address bus** has 16 wires. The CPU puts the address it wants on them.
- The **data bus** has 8 wires. The byte being read or written travels on them.
- **Control lines** say whether the access is a read or a write.

Every chip on the bus watches the address lines. Circuitry called the **address decoder** ensures that exactly one chip responds to any given address: the cartridge ROM answers for low addresses, work RAM for a block further up, and so on. The resulting table of "which addresses belong to which device" is the **memory map**.

Two kinds of memory appear in that map. **ROM** (read-only memory) holds the game and cannot be changed. **RAM** (random-access memory) can be read and written and forgets everything when power is lost.

The crucial trick is that not every address is memory. Some addresses are wired to hardware control registers. Writing a byte to `0xFF47` does not store anything in RAM; it changes the colour palette of the screen. Reading `0xFF00` does not fetch stored data; it samples the buttons. This is **memory-mapped I/O**, and it is why the CPU needs no special instructions to talk to the screen or the sound chip. To the CPU, it is all just reads and writes.

For an emulator this has a direct consequence. The heart of the design is a pair of functions, `read(address)` and `write(address, value)`, that look at the address and route the access to the right component. That router is the emulated bus.

### Clocks and Cycles

Digital hardware advances in steps driven by a **clock**, a signal that flips between 0 and 1 at a fixed rate. The Game Boy's master clock runs at 4,194,304 Hz, which is exactly 2²² ticks per second.

| Unit | Length | Rate | Used for |
|---|---|---|---|
| T-cycle | 1 clock tick | 4,194,304 Hz | The finest grain of time. The video chip draws one pixel per T-cycle. |
| M-cycle | 4 T-cycles | 1,048,576 Hz | One CPU memory access. Every instruction lasts a whole number of M-cycles. |

A "machine cycle" exists because the CPU needs four clock ticks to complete one bus access: put the address out, wait for the chip to respond, capture the data. An instruction with no operands takes one M-cycle, the fetch itself. An instruction that also reads two operand bytes and writes one byte to memory takes four.

Every other component counts the same clock. The video chip spends 456 T-cycles on each scanline and produces 154 scanlines per frame, so a frame lasts 456 × 154 = 70,224 T-cycles and the screen refreshes 4,194,304 / 70,224 ≈ 59.73 times per second.

Timing matters to an emulator because games depend on it. They wait for the screen to finish drawing before touching video memory. They change scroll registers halfway down the screen to create a status bar. They use the timer to set the tempo of music. If your emulated components drift relative to each other, those tricks break.

### Interrupts

Imagine waiting for a delivery. You could open the door every thirty seconds to check, or you could do something useful and let the doorbell tell you. The first approach is **polling**; the doorbell is an **interrupt**.

Hardware interrupts work like this:

1. A device needs attention and sets its bit in a request register.
2. Between instructions, the CPU checks whether any requested interrupt is also enabled.
3. If so, the CPU pushes PC onto the stack and jumps to a fixed address assigned to that interrupt, called its **vector**.
4. The code there, the **interrupt handler**, deals with the event and ends with a special return instruction.
5. The return pops PC, and the interrupted code continues as if nothing happened.

A master switch lets the program disable all interrupts during delicate sequences. The Game Boy has five interrupt sources: the start of vertical blanking, a configurable video status event, timer overflow, serial transfer completion and button presses.

### Hardware Building Blocks

A few circuit elements appear again and again in the Game Boy, and each has a direct counterpart in code.

| Element | What it does | In an emulator |
|---|---|---|
| Register | Stores a value until it is overwritten | A member variable |
| Counter | A register that adds or subtracts one on each clock pulse | A variable incremented in a `tick` function |
| Selector (multiplexer) | Passes one of several inputs through, chosen by a control value | An array lookup or a `switch` |
| Shift register | Moves its bits one position per clock pulse, taking in a new bit at one end | A shift followed by an OR |
| Comparator | Outputs 1 when two values are equal | An `==` |
| Latch | Captures a value at a chosen moment and holds it while the source keeps changing | Copying one variable to another at the right time |

When a hardware description seems mysterious, try rephrasing it in these terms. "The timer increments at 4096 Hz" hides the mechanism. "A selector picks bit 9 of a free-running counter, and the timer counts falling edges of that bit" tells you exactly what to write, and it predicts what happens in the unusual cases too.

### Levels and Edges

A signal has a **level**, its value right now, and it has **edges**, the moments it changes. A change from 0 to 1 is a rising edge; from 1 to 0 a falling edge.

Much hardware reacts to edges, not levels. The Game Boy's timer increments on the falling edge of one bit of a counter. Its video status interrupt fires on the rising edge of an internal line. Its joypad interrupt fires when a button line falls.

Emulating edge-triggered behaviour always takes the same shape: remember the previous level, compute the new one, and act only when the pair matches the edge you care about.

```cpp
const bool before = signal();
change_something();
if (before && !signal()) on_falling_edge();
```

Several of the Game Boy's famous quirks come from this. If a program changes a register in a way that makes the watched bit drop, the hardware sees a falling edge and reacts, even though "time" did not cause it. An emulator that models the edge gets these quirks for free; one that models "increment every N cycles" cannot.


## The C++ Toolbox

C++ is a large language. An emulator needs a small, disciplined subset of it, and this chapter covers that subset. It is not a full C++ course, but it explains every feature the emulator uses and, more importantly, the traps that are specific to this kind of code.

### Why C++

Emulators are tight loops over bytes that must run millions of iterations per second with predictable timing. C++ gives direct control over memory layout and integer widths, compiles to fast native code, has no garbage collector to pause the audio, and has mature debuggers, profilers and sanitizers. Modern C++ adds tools that remove most of the danger older C++ was known for: fixed-size containers that know their length, smart pointers that free memory automatically, and types that make errors explicit.

### Setting Up a Toolchain

You need a C++23 compiler, CMake 3.24 or newer, and a build tool such as Ninja.

| Platform | Recommended setup |
|---|---|
| Windows | Visual Studio 2022 (17.6 or newer) with the "Desktop development with C++" workload. It bundles the MSVC compiler, CMake and Ninja. |
| macOS | Xcode 15 or newer command line tools (`xcode-select --install`), then `brew install cmake ninja`. |
| Linux | GCC 13 or newer. On Debian and Ubuntu: `sudo apt install build-essential cmake ninja-build git`. Clang also works: version 19 or newer with the GNU standard library, or any recent version with libc++. |

Check the installation from a terminal:

```sh
c++ --version
cmake --version
```

Any editor works. Visual Studio Code with the CMake Tools and clangd extensions, CLion and Visual Studio all understand CMake projects and give you completion, navigation and a graphical debugger. Learn to use the debugger on day one: setting a breakpoint and inspecting registers is the single most valuable skill in emulator development.

### A First Program

```cpp
#include <cstdint>
#include <format>
#include <iostream>

int main() {
    const std::uint8_t opcode = 0x3E;
    std::cout << std::format("opcode {:#04x} is {:08b} in binary\n", opcode, opcode);
}
```

Save it as `hello.cpp`, compile with `c++ -std=c++23 -Wall -Wextra hello.cpp -o hello` and run it. It prints `opcode 0x3e is 00111110 in binary`.

`#include` pulls in library declarations. `main` is where execution starts. `std::format` builds a string from a pattern: `{:#04x}` means hexadecimal with a `0x` prefix padded to four characters, and `{:08b}` means binary padded to eight digits. You will format hex constantly while debugging, so these two patterns are worth memorising.

### Fixed-Width Integers

The built-in type `int` is "at least 16 bits", which is useless when you are modelling a register that is exactly 8 bits. The header `<cstdint>` provides exact widths: `std::uint8_t`, `std::uint16_t`, `std::int8_t` and so on. The emulator gives them short aliases, `u8`, `u16` and `i8`, because they appear on nearly every line.

Using the right width is not about saving memory. It is what makes wrap-around behave like hardware: a `u8` holding `0xFF` becomes `0x00` when incremented, exactly as the register does.

### Integer Promotion: The Trap That Catches Everyone

C++ never does arithmetic on types smaller than `int`. Before any `+`, `-`, `<<`, `~` or comparison, small operands are silently converted to `int`. This is **integer promotion**, and it is the source of the most common emulator bugs.

```cpp
u8 a = 0xFF;
u8 b = 0x01;

auto sum = a + b;
u8 wrapped = static_cast<u8>(a + b);
bool carry = a + b > 0xFF;
bool surprising = ~a == 0x00;
```

| Expression | Type | Value | Why |
|---|---|---|---|
| `sum` | `int` | 256 | Both operands were promoted, so nothing wrapped. |
| `wrapped` | `u8` | 0 | The cast truncates to the low eight bits. |
| `carry` | `bool` | true | The promoted result still contains the ninth bit. |
| `surprising` | `bool` | false | `~a` is the 32-bit value `0xFFFFFF00`, not `0x00`. |

A good compiler warns about the last line, which is one reason to keep warnings switched on.

Promotion is a gift and a curse. It is a gift because the carry is sitting right there in bit 8 of the `int` result, which is how the emulator computes carry flags. It is a curse because any time you expect 8-bit wrap-around you must truncate explicitly, either by assigning to a `u8` or with `static_cast<u8>(...)`.

The same rule makes sign extension easy. Adding a signed offset to a 16-bit address is written as:

```cpp
u16 pc = 0x015A;
u8 raw = 0xFE;
pc = static_cast<u16>(pc + static_cast<i8>(raw));
```

The cast to `i8` reinterprets the byte as -2. Promotion then widens both operands to `int` with their values intact, the addition yields `0x0158`, and the outer cast narrows the result back to 16 bits.

### Casts

Use `static_cast<T>(value)` whenever you convert between numeric types on purpose. It documents intent and is easy to search for. Avoid the C-style `(T)value`, which will happily perform conversions you did not mean.

`reinterpret_cast` treats memory as a different type. The emulator uses it only at the boundary with file I/O, where the standard library wants `char*` and the emulator has `u8*`.

### const and constexpr

`const` means "this will not change after initialisation". Use it by default for local variables; it prevents accidental modification and tells the reader that the name refers to one value for its entire lifetime.

`constexpr` means "this can be computed at compile time". Lookup tables and hardware constants are declared `constexpr` so they cost nothing at run time and can be used wherever the language demands a constant, such as an array size.

```cpp
constexpr int kScreenWidth = 160;
constexpr std::array<int, 4> kTimerBits{9, 3, 5, 7};
```

### Structs and Classes

A `struct` groups related data. A `class` is the same thing with members private by default. The convention in this guide: use `struct` for plain bundles of data with no rules to protect, and `class` when the type has internal state that must be kept consistent through a controlled set of functions.

```cpp
class Counter {
public:
    void tick() { ++value_; }
    u8 value() const { return value_; }

private:
    u8 value_ = 0;
};
```

Functions declared inside the type are **member functions**. The `const` after `value()` promises that calling it does not modify the object, which lets it be called through a `const` reference. The `= 0` is a default member initialiser, so a `Counter` is never in an uninitialised state. Private members end with an underscore so that they are easy to tell apart from local variables.

### References and Ownership

A **reference** is another name for an existing object. Passing `Bus& bus` to a function lets it use the caller's bus without copying it. A `const Bus&` allows looking but not modifying.

References raise the question that sits behind most C++ bugs: who owns the object, and does it outlive everyone who refers to it? The emulator answers with a strict hierarchy.

```text
GameBoy
 ├── Cartridge          owned by value
 ├── Bus                owned by value, holds Cartridge&
 │    ├── Interrupts
 │    ├── Timer         holds Interrupts&
 │    ├── Joypad        holds Interrupts&
 │    ├── Serial        holds Interrupts&
 │    ├── Ppu           holds Interrupts&
 │    └── Apu
 └── Cpu                holds Bus&
```

Every component is a direct member of its owner, so everything is created together and destroyed together, and no reference can dangle. The price is that these objects must never be copied or moved, since a copy would contain references into the original. The code deletes the copy operations to make that mistake a compile error.

### Containers: array, vector and span

| Type | Size | Storage | Used for |
|---|---|---|---|
| `std::array<u8, N>` | Fixed at compile time | Inside the object | Work RAM, video RAM, the frame buffer |
| `std::vector<u8>` | Chosen at run time | On the heap | ROM images, whose size comes from the file |
| `std::span<u8>` | Whatever it views | None; it borrows | Passing a buffer to a function without copying |

Prefer these over raw C arrays and pointers. They know their own size, they work with standard algorithms, and debug builds of the standard library can check indices. Writing `std::array<u8, 0x2000> ram{};` with the empty braces zero-fills the array.

A `span` is a pointer and a length bundled together. It does not own anything, so the thing it views must outlive it.

### Scoped Enumerations

An `enum class` defines a type with a fixed set of named values that do not silently convert to integers.

```cpp
enum class Mode : u8 { HBlank = 0, VBlank = 1, OamScan = 2, Drawing = 3 };
```

The `: u8` fixes the storage size. Converting to the underlying number requires an explicit `static_cast<u8>(mode)`, which is exactly the friction you want: it stops you from accidentally comparing a mode against an unrelated number.

### Errors as Values: optional and expected

Loading a ROM can fail: the file may be missing, truncated or of an unsupported type. C++23 offers `std::expected<T, E>`, which holds either a result of type `T` or an error of type `E`.

```cpp
std::expected<int, std::string> parse_scale(std::string_view text) {
    if (text == "1") return 1;
    if (text == "2") return 2;
    return std::unexpected("scale must be 1 or 2");
}
```

The caller checks `if (!result)` and reads either `*result` or `result.error()`. The failure path is visible in the function's type, which is easier to reason about than exceptions in code that should never stall.

`std::optional<T>` is the simpler relative: it holds either a `T` or nothing, for cases where "no value" needs no explanation.

### RAII and Smart Pointers

**RAII** stands for "resource acquisition is initialisation", an unhelpful name for a simple rule: tie every resource to an object, acquire it in the constructor, release it in the destructor. Because C++ destroys objects automatically when they go out of scope, the resource can never leak, even on early returns.

`std::vector` is RAII for heap memory. `std::ifstream` is RAII for a file handle. `std::unique_ptr<T>` is RAII for a single heap object: it deletes the object when the pointer is destroyed and cannot be copied, only moved, so ownership is always unambiguous. The frontend chapter uses `unique_ptr` with a custom deleter to manage windows and audio devices from a C library.

### Polymorphism

Sometimes several types share an interface but differ in behaviour. Cartridges are the example here: every cartridge can read and write, but each bank controller does it differently.

```cpp
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;
};

class Square final : public Shape {
public:
    explicit Square(double side) : side_(side) {}
    double area() const override { return side_ * side_; }

private:
    double side_;
};
```

`virtual ... = 0` declares a function that derived classes must implement. `override` asks the compiler to verify that a function really does override something. `final` says no further derivation is allowed. The virtual destructor ensures that deleting through a base pointer runs the derived destructor. Code holding a `std::unique_ptr<Shape>` can call `area()` without knowing which concrete shape it has.

Virtual calls cost a few nanoseconds each. That is irrelevant for cartridge accesses and would matter only in the very hottest inner loops.

### Order of Evaluation

C++ does not specify the order in which function arguments are evaluated. This looks harmless and is a real emulator bug:

```cpp
u16 address = word(fetch8(), fetch8());
```

Each `fetch8()` reads the next instruction byte and advances the program counter. The compiler may call them in either order, so the two bytes may be swapped on one compiler and not on another. Whenever expressions have side effects, give each its own statement:

```cpp
const u8 low = fetch8();
const u8 high = fetch8();
u16 address = word(low, high);
```

### Undefined Behaviour and How to Catch It

Some operations have no defined meaning in C++. The compiler assumes they never happen, and if they do, anything can follow: a crash, a wrong answer, or code that works until you change optimisation level. The ones that matter here:

| Mistake | Example | Defence |
|---|---|---|
| Out-of-bounds access | `ram[address]` with an unmasked address | Subtract the region base, mask to size, use sanitizers |
| Oversized shift | `value << 32` on a 32-bit `int`, or a negative shift count | Keep shift counts in range |
| Signed overflow | `INT_MAX + 1` | Do wrap-around arithmetic in unsigned types |
| Uninitialised read | A member with no initialiser | Give every member a default initialiser |
| Dangling reference | A `span` or reference outliving its target | The ownership hierarchy above |
| Union type punning | Overlaying two `u8` on a `u16` to model register pairs | Use explicit combine and split functions |

The last row deserves a comment because many older emulators do it. Reading a union member other than the one last written is undefined in C++, and the layout trick also bakes in the host's endianness. Building the 16-bit value from two bytes on demand is just as fast after optimisation and is correct everywhere.

Two compiler features catch most of these automatically. Build your debug configuration with `-fsanitize=address,undefined` on GCC or Clang and the program will stop with a precise report the moment it reads out of bounds or performs an invalid shift. And always compile with warnings on.

### Conventions Used in the Code

| Element | Style | Example |
|---|---|---|
| Types | PascalCase | `Cartridge`, `SquareChannel` |
| Functions and variables | snake_case | `read_vram`, `window_line` |
| Private members | trailing underscore | `counter_` |
| Constants | `k` prefix | `kWidth`, `kFlagZ` |
| Namespace | everything in `gb` | `gb::Cpu` |

Headers use `#pragma once`. Each component is one header and at most one source file. The core library never prints, never opens windows and knows nothing about the operating system beyond reading a file; that separation is what makes it testable.

## Project Setup

### Directory Layout

```text
gbemu/
├── CMakeLists.txt
├── src/
│   ├── core/
│   │   ├── types.hpp
│   │   ├── interrupts.hpp
│   │   ├── cartridge.hpp   cartridge.cpp
│   │   ├── timer.hpp       timer.cpp
│   │   ├── joypad.hpp
│   │   ├── serial.hpp
│   │   ├── ppu.hpp         ppu.cpp
│   │   ├── apu.hpp         apu.cpp
│   │   ├── bus.hpp         bus.cpp
│   │   ├── cpu.hpp         cpu.cpp
│   │   └── gameboy.hpp     gameboy.cpp
│   └── app/
│       └── main.cpp
├── tools/
│   └── gbtest.cpp
└── tests/
    ├── support.hpp
    ├── test_cpu.cpp
    └── test_timer.cpp
```

`src/core` is the emulator proper, built as a static library with no dependencies beyond the standard library. `src/app` is the desktop program. `tools/gbtest.cpp` is a command-line runner for test ROMs. `tests` holds unit tests.

### The Build Script

CMake describes what to build; it then generates files for a build tool such as Ninja, which does the compiling.

```cmake
cmake_minimum_required(VERSION 3.24)
project(gbemu VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(GBEMU_BUILD_FRONTEND "Build the SDL3 frontend" ON)
option(GBEMU_BUILD_TESTS "Build the unit tests" ON)
set(GBEMU_TEST_ROMS "" CACHE PATH "Directory that holds test ROMs")

add_library(gbcore STATIC
    src/core/apu.cpp
    src/core/bus.cpp
    src/core/cartridge.cpp
    src/core/cpu.cpp
    src/core/gameboy.cpp
    src/core/ppu.cpp
    src/core/timer.cpp
)
target_include_directories(gbcore PUBLIC src)
if(MSVC)
    target_compile_options(gbcore PRIVATE /W4 /permissive-)
else()
    target_compile_options(gbcore PRIVATE -Wall -Wextra -Wpedantic -Wshadow)
endif()

add_executable(gbtest tools/gbtest.cpp)
target_link_libraries(gbtest PRIVATE gbcore)

include(FetchContent)

if(GBEMU_BUILD_FRONTEND)
    FetchContent_Declare(SDL3
        GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
        GIT_TAG release-3.4.22
        GIT_SHALLOW TRUE
        FIND_PACKAGE_ARGS CONFIG
    )
    FetchContent_MakeAvailable(SDL3)

    add_executable(gbemu src/app/main.cpp)
    target_link_libraries(gbemu PRIVATE gbcore SDL3::SDL3)
endif()

if(GBEMU_BUILD_TESTS)
    FetchContent_Declare(Catch2
        GIT_REPOSITORY https://github.com/catchorg/Catch2.git
        GIT_TAG v3.16.1
        GIT_SHALLOW TRUE
        FIND_PACKAGE_ARGS 3
    )
    FetchContent_MakeAvailable(Catch2)

    enable_testing()
    add_executable(unit_tests tests/test_cpu.cpp tests/test_timer.cpp)
    target_link_libraries(unit_tests PRIVATE gbcore Catch2::Catch2WithMain)

    list(APPEND CMAKE_MODULE_PATH ${catch2_SOURCE_DIR}/extras)
    include(Catch)
    catch_discover_tests(unit_tests)

    if(GBEMU_TEST_ROMS)
        add_test(NAME blargg_cpu_instrs
                 COMMAND gbtest ${GBEMU_TEST_ROMS}/blargg/cpu_instrs/cpu_instrs.gb)
        add_test(NAME blargg_instr_timing
                 COMMAND gbtest ${GBEMU_TEST_ROMS}/blargg/instr_timing/instr_timing.gb)
    endif()
endif()
```

The first block selects C++23, forbids compiler-specific language extensions, and writes a `compile_commands.json` file that editors use for code intelligence.

`add_library(gbcore STATIC ...)` defines the core library. `target_include_directories(gbcore PUBLIC src)` lets every source file write `#include "core/bus.hpp"`, and `PUBLIC` passes that include path on to anything that links against the library. The warning flags apply to the core only, so third-party code is not held to them.

`FetchContent` downloads a dependency's source and builds it as part of the project. The `FIND_PACKAGE_ARGS` line makes CMake look for an installed copy first and download only if none is found. SDL3 provides the window, input and audio. Catch2 is the unit-test framework.

`catch_discover_tests` registers every test case with CTest, CMake's test runner. The final block registers test ROMs as tests too, when you point `GBEMU_TEST_ROMS` at a folder containing them.

CMake requires every listed file to exist. While working through the guide, list only the files you have written so far and switch the two options off until you reach the chapters that need them:

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug \
      -DGBEMU_BUILD_FRONTEND=OFF -DGBEMU_BUILD_TESTS=OFF
cmake --build build
```

The first command configures a build directory; the second compiles. Later, `ctest --test-dir build` runs the tests. Use `Debug` while developing and `Release` when you want speed.

Two platform notes save time. On Linux, building SDL3 from source needs the development packages for your desktop's windowing and audio systems; SDL's own Linux build notes list them, and installing a packaged SDL3 avoids the issue entirely. On Windows, a shared SDL build produces `SDL3.dll`, which must sit beside `gbemu.exe`; adding `-DSDL_SHARED=OFF -DSDL_STATIC=ON` to the configure command links SDL into the executable instead.

Put the project under version control from the first file, and commit every time a milestone passes its tests. Emulator development involves many experiments that turn out to be wrong, and being able to return to the last known-good state is worth more than any debugger.

### Common Types

Create `src/core/types.hpp`. Every other file includes it.

```cpp
#pragma once

#include <cstddef>
#include <cstdint>

namespace gb {

using u8 = std::uint8_t;
using u16 = std::uint16_t;
using u32 = std::uint32_t;
using u64 = std::uint64_t;
using i8 = std::int8_t;

constexpr u8 lo(u16 value) { return static_cast<u8>(value & 0xFF); }
constexpr u8 hi(u16 value) { return static_cast<u8>(value >> 8); }
constexpr u16 word(u8 low, u8 high) { return static_cast<u16>(low | (high << 8)); }

}
```

The aliases give the fixed-width integers short names. The three helpers split a 16-bit value into its low and high bytes and join two bytes back together, with the low byte first to match the order in which the hardware stores them. Being `constexpr`, they vanish into single instructions after optimisation.


## The Game Boy at a Glance

Before writing any component, get the whole machine in your head. This chapter is the map; the following chapters are the territory.

### Specifications

| Part | Detail |
|---|---|
| CPU | Sharp LR35902 system-on-chip containing an SM83 core: 8-bit data, 16-bit addresses, 4.194304 MHz clock |
| Work RAM | 8 KiB |
| Video RAM | 8 KiB |
| Display | 160 × 144 pixels, four shades, about 59.73 frames per second |
| Graphics | One scrolling background, one window overlay, 40 sprites (at most 10 per scanline) |
| Sound | Four channels (two square, one programmable wave, one noise), stereo |
| Input | Eight buttons: four directions, A, B, Select, Start |
| Cartridge | 32 KiB to 8 MiB of ROM, optional RAM with battery backup, optional real-time clock |
| Link | Serial port for two-player cable |
| Boot ROM | 256 bytes inside the CPU chip; scrolls the logo, validates the cartridge, then hides itself |

The SM83 is often described as a Z80. It is better thought of as a cousin of both the Intel 8080 and the Zilog Z80: it has the 8080's register set, some of the Z80's extras (the `CB`-prefixed bit instructions, relative jumps), a few instructions of its own, and it lacks the Z80's index registers and alternate register set. Do not use a Z80 reference to implement it.

### Block Diagram

```text
  +-----------+                                   +---------------------+
  |    CPU    |                                   |      Cartridge      |
  |   SM83    |                                   |  ROM / RAM / mapper |
  +-----+-----+                                   +----------+----------+
        |                                                    |
        |   address bus (16 bits), data bus (8 bits)         |
  ======+=======+===========+===========+===========+========+=========
                |           |           |           |
          +-----+----+ +----+-----+ +---+----+ +----+---------------+
          | Work RAM | |   PPU    | |  APU   | | Timer, serial port,|
          | High RAM | | VRAM OAM | |        | | joypad, interrupts |
          +----------+ +----+-----+ +---+----+ +--------------------+
                            |           |
                           LCD      headphones
```

The CPU is the only component that initiates bus accesses, with one exception you will meet later: a small copy engine called OAM DMA. Everything else responds to reads and writes and, in parallel, does its own work driven by the shared clock.

### The Memory Map

The 16-bit address space is divided as follows.

| Range | Size | What lives there |
|---|---|---|
| `0x0000`–`0x3FFF` | 16 KiB | Cartridge ROM, bank 0 |
| `0x4000`–`0x7FFF` | 16 KiB | Cartridge ROM, switchable bank |
| `0x8000`–`0x9FFF` | 8 KiB | Video RAM (tile graphics and tile maps) |
| `0xA000`–`0xBFFF` | 8 KiB | Cartridge RAM, if the cartridge has any |
| `0xC000`–`0xDFFF` | 8 KiB | Work RAM |
| `0xE000`–`0xFDFF` | 7.5 KiB | Echo RAM: a mirror of `0xC000`–`0xDDFF` |
| `0xFE00`–`0xFE9F` | 160 bytes | Object attribute memory (OAM): the sprite table |
| `0xFEA0`–`0xFEFF` | 96 bytes | Unusable |
| `0xFF00`–`0xFF7F` | 128 bytes | I/O registers |
| `0xFF80`–`0xFFFE` | 127 bytes | High RAM |
| `0xFFFF` | 1 byte | Interrupt enable register |

Three details are worth understanding now.

**Echo RAM** exists because the address decoder for work RAM ignores one address bit, so the same memory answers at two ranges. Games do not use it on purpose, but it must work.

**High RAM** is a small block next to the I/O registers. Its special property is that it stays accessible during OAM DMA, when the rest of the bus is busy, so games copy a tiny routine there to wait out the transfer. It is also reachable with the short-form `LDH` instructions, which makes it the fastest memory on the system.

**Cartridge space** is only 32 KiB of ROM and 8 KiB of RAM, yet games are far bigger. The cartridge contains a mapper chip that swaps different 16 KiB chunks of ROM into the upper window on request. The cartridge chapter explains this in detail.

### The I/O Registers

The hardware is controlled through registers in the `0xFF00` page. Each is covered in the chapter for its component; this is the overview.

| Address | Name | Component | Purpose |
|---|---|---|---|
| `0xFF00` | P1 | Joypad | Button matrix select and read |
| `0xFF01`–`0xFF02` | SB, SC | Serial | Data byte and transfer control |
| `0xFF04`–`0xFF07` | DIV, TIMA, TMA, TAC | Timer | Divider, counter, reload value, control |
| `0xFF0F` | IF | Interrupts | Pending interrupt requests |
| `0xFF10`–`0xFF26` | NR10–NR52 | APU | Sound channel and mixer control |
| `0xFF30`–`0xFF3F` | Wave RAM | APU | 32 four-bit samples for the wave channel |
| `0xFF40`–`0xFF45` | LCDC, STAT, SCY, SCX, LY, LYC | PPU | Display control, status, scroll, current line, line compare |
| `0xFF46` | DMA | PPU | Start a sprite table copy |
| `0xFF47`–`0xFF49` | BGP, OBP0, OBP1 | PPU | Palettes |
| `0xFF4A`–`0xFF4B` | WY, WX | PPU | Window position |
| `0xFF50` | BANK | Boot ROM | Writing 1 unmaps the boot ROM |
| `0xFFFF` | IE | Interrupts | Interrupt enable mask |

Unmapped addresses in this page read as `0xFF`. Many registers also have unused bits that read as 1; the emulator must reproduce that, because test ROMs check it.

### Numbers Worth Memorising

| Quantity | Value |
|---|---|
| Master clock | 4,194,304 Hz |
| M-cycle | 4 T-cycles, 1,048,576 per second |
| Dots per scanline | 456 (one dot is one T-cycle) |
| Scanlines per frame | 154 (144 visible, 10 of vertical blanking) |
| T-cycles per frame | 70,224 |
| M-cycles per frame | 17,556 |
| Frame rate | 59.7275 Hz |

## Emulator Architecture

### Core and Frontend

Split the program into two halves with a hard wall between them.

The **core** is the Game Boy: CPU, memory, video, sound. It takes a ROM and button states as input and produces a frame buffer and audio samples as output. It does not know what a window or a speaker is.

The **frontend** is everything specific to the host: opening a window, drawing the frame buffer into it, sending samples to the sound card, reading the keyboard, keeping real-time pace.

This wall pays for itself many times over. The core can be driven by a test runner with no window at all. It can be compiled to WebAssembly, wrapped as a libretro core, or fuzzed. And because the core is deterministic, a bug that happens once can be made to happen again.

### Who Owns the Clock

All components share one clock, and the emulator runs them one after another on a single thread. The central design question is how finely to interleave them. There are three established answers.

**Instruction stepping.** Execute one whole CPU instruction, note that it took, say, 12 T-cycles, then advance every other component by 12 T-cycles. This is the classic beginner design. Its flaw is that a multi-cycle instruction's memory accesses all happen "at once", before the other hardware has moved. A write that should land in the third M-cycle lands at the start instead, so anything that depends on sub-instruction timing is wrong.

**Cycle ticking.** Make the CPU advance the rest of the system by one M-cycle every time it touches the bus. An instruction with four M-cycles ticks the system four times, with each read or write falling in its true slot. The CPU code stays almost as simple as in the first design, since timing becomes a side effect of memory access.

**Event scheduling.** Keep a priority queue of future events ("timer overflows at cycle N", "scanline ends at cycle M") and run the CPU in bursts until the next one. This is the fastest design and the standard choice for more demanding systems, but it is harder to write and to debug.

This guide uses cycle ticking. It is the sweet spot for the Game Boy: accurate enough for the timing test suites, simple enough to hold in your head, and fast enough to run at many times real speed on any modern machine.

```text
  Cpu::step()
     |
     +-- read(PC)   --> Bus::tick() --> timer, serial, DMA, PPU x4 dots, APU
     |                  then the byte is read
     +-- read(PC+1) --> Bus::tick() --> ...
     |                  then the byte is read
     +-- write(HL)  --> Bus::tick() --> ...
                        then the byte is written
```

The rule is: advance the machine by one M-cycle, then perform the access. On real hardware the data transfer happens near the end of the cycle, so this ordering matches what the other chips observe.

### Component Responsibilities

| Component | Owns | Talks to |
|---|---|---|
| `Cartridge` | ROM, external RAM, mapper state | Nothing |
| `Interrupts` | The IF and IE registers | Nothing |
| `Timer` | DIV, TIMA, TMA, TAC | `Interrupts` |
| `Joypad` | Button state, P1 | `Interrupts` |
| `Serial` | SB, SC, captured output | `Interrupts` |
| `Ppu` | VRAM, OAM, LCD registers, frame buffer | `Interrupts` |
| `Apu` | Sound registers, channel state, sample buffer | Nothing |
| `Bus` | Work RAM, high RAM, all of the above except the cartridge | `Cartridge` |
| `Cpu` | Registers, interrupt master enable | `Bus` |
| `GameBoy` | `Cartridge`, `Bus`, `Cpu` | The frontend |

Dependencies point in one direction: the CPU knows the bus, the bus knows the devices, the devices know only the interrupt controller. Nothing points back up, so there are no cycles to untangle and each component can be tested alone.

### The Interrupt Controller

Five hardware events can interrupt the CPU. Each has a bit in two registers and a fixed vector address.

| Bit | Source | Vector | Raised when |
|---|---|---|---|
| 0 | VBlank | `0x0040` | The PPU finishes the last visible scanline |
| 1 | STAT | `0x0048` | A selected PPU status condition becomes true |
| 2 | Timer | `0x0050` | TIMA overflows |
| 3 | Serial | `0x0058` | A serial byte transfer completes |
| 4 | Joypad | `0x0060` | A selected button line goes low |

**IF**, at `0xFF0F`, holds the requests: a device sets its bit when its event occurs. **IE**, at `0xFFFF`, holds the enables: the program sets the bits for interrupts it wants. An interrupt is pending when its bit is set in both. When several are pending, the lowest bit number wins, so VBlank has the highest priority.

A third piece of state, the **interrupt master enable** (IME), lives inside the CPU and is covered there.

```cpp
#pragma once

#include "core/types.hpp"

namespace gb {

enum class Interrupt : u8 {
    VBlank = 0x01,
    Stat = 0x02,
    Timer = 0x04,
    Serial = 0x08,
    Joypad = 0x10,
};

struct Interrupts {
    u8 flags = 0;
    u8 enable = 0;

    void request(Interrupt source) { flags |= static_cast<u8>(source); }
    u8 pending() const { return flags & enable & 0x1F; }
};

}
```

`Interrupt` gives each source a name whose value is its bit mask. `request` is what devices call. `pending` returns the set of interrupts that are both requested and enabled; the mask `0x1F` discards the three unused upper bits. This small struct is shared by reference with every device that can raise an interrupt, which keeps those devices from needing to know about the CPU.


## Cartridges and Bank Switching

The cartridge is the right place to start building, because nothing else can run without a ROM to read and because it depends on no other component.

### What Is in a ROM File

A `.gb` file is a byte-for-byte copy of the cartridge's ROM chip. The first bytes of the file are what the CPU sees at address `0x0000`. Bytes `0x0100` to `0x014F` form a header that describes the cartridge.

| Offset | Size | Field |
|---|---|---|
| `0x0100` | 4 | Entry point. Execution starts here after the boot ROM; usually `NOP` then `JP 0x0150`. |
| `0x0104` | 48 | Nintendo logo bitmap. The boot ROM refuses to start the game if it does not match. |
| `0x0134` | 16 | Title in upper-case ASCII, padded with zeros. Newer cartridges reuse the last bytes. |
| `0x0143` | 1 | Game Boy Color flag. Bit 7 set means the game has colour support. |
| `0x0147` | 1 | Cartridge type: which mapper chip and what extra hardware. |
| `0x0148` | 1 | ROM size code. The size is 32 KiB shifted left by this value. |
| `0x0149` | 1 | RAM size code. |
| `0x014D` | 1 | Header checksum over bytes `0x0134`–`0x014C`. The boot ROM verifies it. |
| `0x014E` | 2 | Global checksum. Nothing on the console checks it. |

The cartridge type byte encodes both the mapper and the extras. The values this emulator supports:

| Code | Hardware |
|---|---|
| `0x00` | ROM only |
| `0x01`, `0x02`, `0x03` | MBC1; with RAM; with RAM and battery |
| `0x05`, `0x06` | MBC2; with battery |
| `0x08`, `0x09` | ROM and RAM; with battery |
| `0x0F`, `0x10` | MBC3 with clock and battery; plus RAM |
| `0x11`, `0x12`, `0x13` | MBC3; with RAM; with RAM and battery |
| `0x19`–`0x1E` | MBC5 in its variants (RAM, battery, rumble) |

RAM size codes are not a simple formula:

| Code | RAM |
|---|---|
| `0x00` | None |
| `0x02` | 8 KiB (one bank) |
| `0x03` | 32 KiB (four banks) |
| `0x04` | 128 KiB (sixteen banks) |
| `0x05` | 64 KiB (eight banks) |

A "battery" means the cartridge keeps its RAM powered when the console is off. That is how games save. The emulator's equivalent is writing the RAM to a file.

### Why Bank Switching Exists

The CPU can address 32 KiB of cartridge ROM. Tetris fits. Almost nothing else does. The solution is a chip inside the cartridge called a **memory bank controller** (MBC), or mapper.

The ROM is divided into 16 KiB **banks**. The lower half of the cartridge address range always shows bank 0. The upper half shows whichever bank the mapper currently selects.

```text
   CPU address space                       ROM chip (example: 256 KiB)
  +------------------+                    +----------+
  | 0x0000 - 0x3FFF  | -----------------> | bank 0   |
  +------------------+                    +----------+
  | 0x4000 - 0x7FFF  | ---+               | bank 1   |
  +------------------+    |               +----------+
                          |               | bank 2   |
       mapper register    |               +----------+
       "ROM bank = 5"     +-------------> | bank 5   |
                                          +----------+
                                          |   ...    |
                                          +----------+
                                          | bank 15  |
                                          +----------+
```

How does the game tell the mapper which bank to select? It writes to ROM. Writing to read-only memory normally does nothing, so mapper designers reused those writes as commands: the mapper watches the address and data lines, and a write to a certain address range sets a certain register. Each mapper family has its own layout of ranges, which is the only real difference between them.

External RAM is banked the same way, 8 KiB at a time, and mappers also include a RAM enable register. Games keep RAM disabled except when saving, to protect save data from stray writes while the console powers down.

### The Cartridge Interface

```cpp
#pragma once

#include <expected>
#include <filesystem>
#include <memory>
#include <string>
#include <vector>

#include "core/types.hpp"

namespace gb {

enum class MapperKind { None, Mbc1, Mbc2, Mbc3, Mbc5 };

struct CartridgeHeader {
    std::string title;
    u8 type_code = 0;
    MapperKind mapper = MapperKind::None;
    bool has_battery = false;
    bool supports_color = false;
    std::size_t rom_size = 0;
    std::size_t ram_size = 0;
    bool checksum_valid = false;
};
class Mapper {
public:
    virtual ~Mapper() = default;

    virtual u8 read_rom(u16 addr) const = 0;
    virtual void write_rom(u16 addr, u8 value) = 0;
    virtual u8 read_ram(u16 addr) const = 0;
    virtual void write_ram(u16 addr, u8 value) = 0;
};
class Cartridge {
public:
    static std::expected<Cartridge, std::string> load(const std::filesystem::path& path);
    static std::expected<Cartridge, std::string> from_bytes(std::vector<u8> rom);

    u8 read_rom(u16 addr) const { return mapper_->read_rom(addr); }
    void write_rom(u16 addr, u8 value) { mapper_->write_rom(addr, value); }
    u8 read_ram(u16 addr) const { return mapper_->read_ram(addr); }
    void write_ram(u16 addr, u8 value) { mapper_->write_ram(addr, value); }

    const CartridgeHeader& header() const { return header_; }
    bool load_ram(const std::filesystem::path& path);
    bool save_ram(const std::filesystem::path& path) const;

private:
    Cartridge() = default;

    CartridgeHeader header_;
    std::vector<u8> rom_;
    std::vector<u8> ram_;
    std::unique_ptr<Mapper> mapper_;
};

}
```

`CartridgeHeader` holds the decoded header fields.

`Mapper` is an abstract interface with the four operations the bus needs. `write_rom` is the command channel just described: it never changes ROM contents, it updates mapper registers.

`Cartridge` owns the ROM bytes, the RAM bytes and one mapper, held through a `unique_ptr` so that the concrete mapper type is chosen at load time. Its constructor is private. The only way to obtain a cartridge is through `load` or `from_bytes`, which return `std::expected`, so a cartridge object that exists is always valid. `from_bytes` exists separately from `load` so that tests can build cartridges from arrays in memory.

Because it holds a `unique_ptr`, `Cartridge` can be moved but not copied, which is the right semantics: there is one ROM image and it changes hands when the machine is assembled.

### Shared Mapper Helpers

The implementation file begins with its includes and an anonymous namespace. Everything inside an anonymous namespace is private to this source file.

```cpp
#include "core/cartridge.hpp"

#include <array>
#include <chrono>
#include <format>
#include <fstream>
#include <iterator>
#include <span>

namespace gb {
namespace {
```

```cpp
class BankedMapper : public Mapper {
public:
    BankedMapper(std::span<const u8> rom, std::span<u8> ram) : rom_(rom), ram_(ram) {}

protected:
    u8 rom_at(std::size_t bank, u16 addr) const {
        return rom_[(bank * 0x4000 + (addr & 0x3FFF)) % rom_.size()];
    }

    std::size_t ram_index(std::size_t bank, u16 addr) const {
        return (bank * 0x2000 + (addr & 0x1FFF)) % ram_.size();
    }

    std::span<const u8> rom_;
    std::span<u8> ram_;
};
```

`BankedMapper` holds two spans: a read-only view of the ROM and a writable view of the RAM. The vectors themselves stay in `Cartridge`; the mapper only borrows them. This is safe even when the `Cartridge` is moved, because moving a `std::vector` hands its heap buffer to the new owner without relocating the bytes.

`rom_at` translates a bank number and a CPU address into an offset into the ROM. `addr & 0x3FFF` keeps the position within the 16 KiB window, and the modulo wraps bank numbers that exceed the ROM size. ROM sizes are powers of two, so this is equivalent to ignoring the unused upper bits of the bank register, which is what the real chip does. `ram_index` does the same for 8 KiB RAM banks.

The simplest cartridge has no mapper at all.

```cpp
class NoMbc final : public BankedMapper {
public:
    using BankedMapper::BankedMapper;

    u8 read_rom(u16 addr) const override { return rom_at(addr >> 14, addr); }
    void write_rom(u16, u8) override {}

    u8 read_ram(u16 addr) const override {
        return ram_.empty() ? 0xFF : ram_[ram_index(0, addr)];
    }

    void write_ram(u16 addr, u8 value) override {
        if (!ram_.empty()) ram_[ram_index(0, addr)] = value;
    }
};
```

`using BankedMapper::BankedMapper;` inherits the base class constructor. For a 32 KiB ROM the "bank" is just the top bit of the address: `addr >> 14` is 0 for the lower half and 1 for the upper half. Writes to ROM are ignored. If the cartridge has no RAM, reads return `0xFF`, which is what a disconnected data bus produces on this hardware.

### MBC1

MBC1 is the first and most widespread mapper, supporting up to 2 MiB of ROM and 32 KiB of RAM. It has four registers, selected by the address range of the write.

| Write to | Register | Bits | Effect |
|---|---|---|---|
| `0x0000`–`0x1FFF` | RAM enable | 4 | `0x0A` in the low nibble enables RAM; anything else disables it |
| `0x2000`–`0x3FFF` | ROM bank | 5 | Low five bits of the ROM bank number; a value of 0 is treated as 1 |
| `0x4000`–`0x5FFF` | Upper bits | 2 | Either bits 5–6 of the ROM bank or the RAM bank number |
| `0x6000`–`0x7FFF` | Mode | 1 | 0: upper bits apply only to the switchable ROM window. 1: they also apply to the fixed ROM window and to RAM |

```cpp
class Mbc1 final : public BankedMapper {
public:
    using BankedMapper::BankedMapper;

    u8 read_rom(u16 addr) const override {
        if (addr < 0x4000) return rom_at(advanced_mode_ ? upper_bits_ << 5 : 0, addr);
        return rom_at((upper_bits_ << 5) | rom_bank_, addr);
    }

    void write_rom(u16 addr, u8 value) override {
        switch (addr >> 13) {
        case 0: ram_enabled_ = (value & 0x0F) == 0x0A; break;
        case 1: rom_bank_ = (value & 0x1F) ? (value & 0x1F) : 1; break;
        case 2: upper_bits_ = value & 0x03; break;
        case 3: advanced_mode_ = value & 0x01; break;
        }
    }

    u8 read_ram(u16 addr) const override {
        if (!ram_enabled_ || ram_.empty()) return 0xFF;
        return ram_[ram_index(advanced_mode_ ? upper_bits_ : 0, addr)];
    }

    void write_ram(u16 addr, u8 value) override {
        if (!ram_enabled_ || ram_.empty()) return;
        ram_[ram_index(advanced_mode_ ? upper_bits_ : 0, addr)] = value;
    }

private:
    bool ram_enabled_ = false;
    bool advanced_mode_ = false;
    u8 rom_bank_ = 1;
    u8 upper_bits_ = 0;
};
```

`addr >> 13` divides the 32 KiB ROM range into four 8 KiB slices, numbered 0 to 3, one per register.

The zero-to-one translation happens when the five-bit register is written. It has a famous side effect: because only those five bits are checked, banks `0x20`, `0x40` and `0x60` cannot be selected either, since their low five bits are zero. Requests for them yield `0x21`, `0x41` and `0x61`.

In the default mode the lower window always shows bank 0 and RAM always uses bank 0. In advanced mode the two upper bits are applied everywhere, which lets large-ROM cartridges reach banks `0x20`, `0x40` and `0x60` through the lower window and lets large-RAM cartridges switch RAM banks.

Reads from disabled or absent RAM return `0xFF`.

### MBC2

MBC2 is a cost-reduced design with up to 256 KiB of ROM and a tiny built-in RAM of 512 four-bit values.

```cpp
class Mbc2 final : public BankedMapper {
public:
    using BankedMapper::BankedMapper;

    u8 read_rom(u16 addr) const override {
        return rom_at(addr < 0x4000 ? 0 : rom_bank_, addr);
    }

    void write_rom(u16 addr, u8 value) override {
        if (addr >= 0x4000) return;
        if (addr & 0x0100) {
            rom_bank_ = (value & 0x0F) ? (value & 0x0F) : 1;
        } else {
            ram_enabled_ = (value & 0x0F) == 0x0A;
        }
    }

    u8 read_ram(u16 addr) const override {
        return ram_enabled_ ? (ram_[addr & 0x01FF] | 0xF0) : 0xFF;
    }

    void write_ram(u16 addr, u8 value) override {
        if (ram_enabled_) ram_[addr & 0x01FF] = value & 0x0F;
    }

private:
    bool ram_enabled_ = false;
    u8 rom_bank_ = 1;
};
```

It has a single register range, `0x0000`–`0x3FFF`, and uses bit 8 of the address to distinguish two registers: with the bit clear the write controls RAM enable, with it set the write selects a four-bit ROM bank.

The RAM stores only the low nibble of each byte. The upper four bits read back as ones, hence the `| 0xF0`. Only nine address bits are decoded, so the 512 entries repeat across the whole `0xA000`–`0xBFFF` range; masking with `0x01FF` reproduces that. The header of an MBC2 cartridge declares no RAM, so the loader allocates the 512 bytes itself.

### MBC3 and the Real-Time Clock

MBC3 supports 2 MiB of ROM, 32 KiB of RAM and, on some cartridges, a battery-powered clock. It is the mapper behind the second generation of Pokémon games.

| Write to | Effect |
|---|---|
| `0x0000`–`0x1FFF` | `0x0A` enables RAM and clock access |
| `0x2000`–`0x3FFF` | Seven-bit ROM bank; 0 is treated as 1 |
| `0x4000`–`0x5FFF` | `0x00`–`0x03` selects a RAM bank; `0x08`–`0x0C` selects a clock register |
| `0x6000`–`0x7FFF` | Writing `0x00` then `0x01` latches the current time into the clock registers |

The clock registers appear in the RAM address range when selected:

| Select | Register | Range |
|---|---|---|
| `0x08` | Seconds | 0–59 |
| `0x09` | Minutes | 0–59 |
| `0x0A` | Hours | 0–23 |
| `0x0B` | Day counter, low eight bits | |
| `0x0C` | Bit 0: day counter bit 8. Bit 6: halt. Bit 7: day counter overflow | |

The latch exists because the clock keeps ticking while the game reads it. Without latching, a read sequence that straddles a rollover could observe 10:59:59 as 10:00:59.

```cpp
class Mbc3 final : public BankedMapper {
public:
    using BankedMapper::BankedMapper;

    u8 read_rom(u16 addr) const override {
        return rom_at(addr < 0x4000 ? 0 : rom_bank_, addr);
    }

    void write_rom(u16 addr, u8 value) override {
        switch (addr >> 13) {
        case 0: enabled_ = (value & 0x0F) == 0x0A; break;
        case 1: rom_bank_ = (value & 0x7F) ? (value & 0x7F) : 1; break;
        case 2: select_ = value; break;
        case 3:
            if (latch_previous_ == 0 && value == 1) {
                advance_clock();
                latched_ = clock_;
            }
            latch_previous_ = value;
            break;
        }
    }

    u8 read_ram(u16 addr) const override {
        if (!enabled_) return 0xFF;
        if (select_ <= 0x03 && !ram_.empty()) return ram_[ram_index(select_, addr)];
        if (select_ >= 0x08 && select_ <= 0x0C) return latched_[select_ - 0x08];
        return 0xFF;
    }

    void write_ram(u16 addr, u8 value) override {
        if (!enabled_) return;
        if (select_ <= 0x03 && !ram_.empty()) {
            ram_[ram_index(select_, addr)] = value;
        } else if (select_ >= 0x08 && select_ <= 0x0C) {
            advance_clock();
            clock_[select_ - 0x08] = value;
        }
    }

private:
    using HostClock = std::chrono::steady_clock;

    void advance_clock() {
        const auto elapsed =
            std::chrono::duration_cast<std::chrono::seconds>(HostClock::now() - last_update_);
        last_update_ += elapsed;
        if (clock_[4] & 0x40) return;

        const u64 days_before = clock_[3] | ((clock_[4] & 0x01) << 8);
        const u64 total = clock_[0] + clock_[1] * 60 + clock_[2] * 3600 + days_before * 86400 +
                          static_cast<u64>(elapsed.count());
        const u64 days = total / 86400;

        clock_[0] = static_cast<u8>(total % 60);
        clock_[1] = static_cast<u8>(total / 60 % 60);
        clock_[2] = static_cast<u8>(total / 3600 % 24);
        clock_[3] = static_cast<u8>(days);
        clock_[4] = static_cast<u8>((clock_[4] & 0xC0) | ((days >> 8) & 0x01));
        if (days > 511) clock_[4] |= 0x80;
    }

    bool enabled_ = false;
    u8 rom_bank_ = 1;
    u8 select_ = 0;
    u8 latch_previous_ = 0xFF;
    std::array<u8, 5> clock_{};
    std::array<u8, 5> latched_{};
    HostClock::time_point last_update_ = HostClock::now();
};
```

The mapper keeps two copies of the five clock registers: `clock_`, the live value, and `latched_`, the snapshot that reads return.

`advance_clock` brings the live value up to date using the host's monotonic clock. It measures the whole seconds elapsed since the last update, converts the registers to a total number of seconds, adds the elapsed time and converts back. If the halt bit is set, time is discarded instead of added. A day count above 511 sets the sticky overflow bit.

This is a deliberate simplification: the clock runs on host time, not emulated time, and it is not written to the save file, so it starts from zero on each launch. A production emulator stores the five registers and a wall-clock timestamp beside the save RAM and advances the clock by the difference when the game is loaded again.

### MBC5

MBC5 is the final mainstream mapper and the cleanest: up to 8 MiB of ROM, 128 KiB of RAM, and no special cases.

| Write to | Effect |
|---|---|
| `0x0000`–`0x1FFF` | `0x0A` enables RAM |
| `0x2000`–`0x2FFF` | Low eight bits of the ROM bank |
| `0x3000`–`0x3FFF` | Bit 8 of the ROM bank |
| `0x4000`–`0x5FFF` | Four-bit RAM bank |

```cpp
class Mbc5 final : public BankedMapper {
public:
    using BankedMapper::BankedMapper;

    u8 read_rom(u16 addr) const override {
        return rom_at(addr < 0x4000 ? 0 : rom_bank_, addr);
    }

    void write_rom(u16 addr, u8 value) override {
        switch (addr >> 12) {
        case 0:
        case 1: ram_enabled_ = (value & 0x0F) == 0x0A; break;
        case 2: rom_bank_ = static_cast<u16>((rom_bank_ & 0x100) | value); break;
        case 3: rom_bank_ = static_cast<u16>((rom_bank_ & 0x0FF) | ((value & 0x01) << 8)); break;
        case 4:
        case 5: ram_bank_ = value & 0x0F; break;
        }
    }

    u8 read_ram(u16 addr) const override {
        if (!ram_enabled_ || ram_.empty()) return 0xFF;
        return ram_[ram_index(ram_bank_, addr)];
    }

    void write_ram(u16 addr, u8 value) override {
        if (ram_enabled_ && !ram_.empty()) ram_[ram_index(ram_bank_, addr)] = value;
    }

private:
    bool ram_enabled_ = false;
    u16 rom_bank_ = 1;
    u8 ram_bank_ = 0;
};
```

The ROM bank is nine bits wide and split across two registers, so the switch divides the address space into 4 KiB slices with `addr >> 12`. Unlike its predecessors, MBC5 performs no zero translation: selecting bank 0 really maps bank 0 into the upper window. On rumble cartridges, bit 3 of the RAM bank register drives the motor instead of selecting a bank; a frontend with controller support could forward it.

### Reading the Header

```cpp
std::expected<CartridgeHeader, std::string> parse_header(std::span<const u8> rom) {
    if (rom.size() < 0x150) return std::unexpected("file is too small to be a Game Boy ROM");

    CartridgeHeader header;
    for (std::size_t i = 0x134; i < 0x144 && rom[i] >= 0x20 && rom[i] < 0x7F; ++i) {
        header.title.push_back(static_cast<char>(rom[i]));
    }
    header.supports_color = rom[0x143] & 0x80;
    header.type_code = rom[0x147];

    switch (header.type_code) {
    case 0x00: case 0x08: case 0x09:
        header.mapper = MapperKind::None;
        break;
    case 0x01: case 0x02: case 0x03:
        header.mapper = MapperKind::Mbc1;
        break;
    case 0x05: case 0x06:
        header.mapper = MapperKind::Mbc2;
        break;
    case 0x0F: case 0x10: case 0x11: case 0x12: case 0x13:
        header.mapper = MapperKind::Mbc3;
        break;
    case 0x19: case 0x1A: case 0x1B: case 0x1C: case 0x1D: case 0x1E:
        header.mapper = MapperKind::Mbc5;
        break;
    default:
        return std::unexpected(std::format("unsupported cartridge type 0x{:02X}", header.type_code));
    }

    switch (header.type_code) {
    case 0x03: case 0x06: case 0x09: case 0x0F: case 0x10: case 0x13: case 0x1B: case 0x1E:
        header.has_battery = true;
        break;
    }

    if (rom[0x148] > 8) return std::unexpected("invalid ROM size code");
    header.rom_size = std::size_t{0x8000} << rom[0x148];

    static constexpr std::array<std::size_t, 6> kRamSizes{0, 0x800, 0x2000, 0x8000, 0x20000, 0x10000};
    if (rom[0x149] >= kRamSizes.size()) return std::unexpected("invalid RAM size code");
    header.ram_size = header.mapper == MapperKind::Mbc2 ? 0x200 : kRamSizes[rom[0x149]];

    u8 checksum = 0;
    for (std::size_t i = 0x134; i <= 0x14C; ++i) checksum = static_cast<u8>(checksum - rom[i] - 1);
    header.checksum_valid = checksum == rom[0x14D];

    return header;
}
```

The function validates as it decodes and returns either a complete header or a description of what is wrong.

The title loop stops at the first byte that is not printable ASCII, which handles both zero padding and the newer layout where trailing title bytes carry other data.

Two `switch` statements decode the type byte: the first picks the mapper family, the second marks the variants that have a battery. Listing several `case` labels on one line is a compact way to say "any of these".

The ROM size is computed with `std::size_t{0x8000} << code`. Writing the literal as a `size_t` matters: shifting a plain `int` by a large amount could overflow.

The header checksum loop is the algorithm the boot ROM runs: start at zero and, for each header byte, subtract the byte and one more. A mismatch is recorded but not treated as fatal, because test ROMs and homebrew sometimes have incorrect checksums and an emulator that skips the boot ROM has no reason to refuse them.

### Constructing a Cartridge

```cpp
std::unique_ptr<Mapper> make_mapper(MapperKind kind, std::span<const u8> rom, std::span<u8> ram) {
    switch (kind) {
    case MapperKind::None: return std::make_unique<NoMbc>(rom, ram);
    case MapperKind::Mbc1: return std::make_unique<Mbc1>(rom, ram);
    case MapperKind::Mbc2: return std::make_unique<Mbc2>(rom, ram);
    case MapperKind::Mbc3: return std::make_unique<Mbc3>(rom, ram);
    case MapperKind::Mbc5: return std::make_unique<Mbc5>(rom, ram);
    }
    return nullptr;
}
```

The factory maps the enumeration to a concrete class. `std::make_unique` allocates the mapper and returns an owning pointer. The anonymous namespace ends after this function; the remaining definitions are members of `Cartridge` and need external linkage.

```cpp
std::expected<Cartridge, std::string> Cartridge::from_bytes(std::vector<u8> rom) {
    auto header = parse_header(rom);
    if (!header) return std::unexpected(header.error());

    Cartridge cartridge;
    cartridge.header_ = *header;
    cartridge.rom_ = std::move(rom);
    cartridge.rom_.resize(header->rom_size, 0xFF);
    cartridge.ram_.assign(header->ram_size, 0xFF);
    cartridge.mapper_ = make_mapper(header->mapper, cartridge.rom_, cartridge.ram_);
    return cartridge;
}

std::expected<Cartridge, std::string> Cartridge::load(const std::filesystem::path& path) {
    std::ifstream file(path, std::ios::binary);
    if (!file) return std::unexpected(std::format("cannot open {}", path.string()));

    std::vector<u8> bytes{std::istreambuf_iterator<char>(file), std::istreambuf_iterator<char>()};
    return from_bytes(std::move(bytes));
}
```

`from_bytes` parses the header, then takes ownership of the ROM bytes with `std::move`. It resizes the ROM to the size declared in the header, padding with `0xFF`, which guarantees the power-of-two size that the bank arithmetic relies on, even for truncated or over-dumped files. RAM is allocated and filled with `0xFF`. Only then is the mapper created, because its spans must point at the vectors' final storage.

`load` reads a file into a vector using a pair of stream iterators and hands it to `from_bytes`. The braces in the vector's initialisation are deliberate: with parentheses, C++ would parse the line as a function declaration.

### Battery Saves

```cpp
bool Cartridge::load_ram(const std::filesystem::path& path) {
    if (!header_.has_battery || ram_.empty()) return false;
    std::ifstream file(path, std::ios::binary);
    if (!file) return false;
    file.read(reinterpret_cast<char*>(ram_.data()), static_cast<std::streamsize>(ram_.size()));
    return true;
}

bool Cartridge::save_ram(const std::filesystem::path& path) const {
    if (!header_.has_battery || ram_.empty()) return false;
    std::ofstream file(path, std::ios::binary);
    if (!file) return false;
    file.write(reinterpret_cast<const char*>(ram_.data()), static_cast<std::streamsize>(ram_.size()));
    return file.good();
}
```

A save file is a raw dump of external RAM, the same format every other emulator uses, so saves are interchangeable. Both functions do nothing for cartridges without a battery. The frontend calls `load_ram` once at start-up and `save_ram` on exit. The `reinterpret_cast` is the one place where the stream library's `char` interface meets the emulator's `u8` storage.

A sturdier implementation also saves periodically, or shortly after the game disables RAM access following a write, so that a crash does not lose progress.


## The Memory Bus

The bus is the emulator's switchboard. Every byte the CPU reads or writes passes through it, and it is also where emulated time advances. It owns the two plain RAM regions directly and holds every device except the cartridge, which it borrows by reference.

This chapter refers to the timer, joypad, serial port, PPU and APU before they are built. Their headers come in later chapters; for now all you need to know is that each exposes `read`, `write` and `tick` functions.

```cpp
#pragma once

#include <array>
#include <span>
#include <vector>

#include "core/apu.hpp"
#include "core/cartridge.hpp"
#include "core/interrupts.hpp"
#include "core/joypad.hpp"
#include "core/ppu.hpp"
#include "core/serial.hpp"
#include "core/timer.hpp"
#include "core/types.hpp"

namespace gb {

class Bus {
public:
    explicit Bus(Cartridge& cartridge) : cartridge_(cartridge) {}
    Bus(const Bus&) = delete;
    Bus& operator=(const Bus&) = delete;

    u8 read(u16 addr) const;
    void write(u16 addr, u8 value);
    void tick();

    void map_boot_rom(std::span<const u8> image);
    u64 cycles() const { return cycles_; }

    Interrupts& interrupts() { return interrupts_; }
    Timer& timer() { return timer_; }
    Joypad& joypad() { return joypad_; }
    Serial& serial() { return serial_; }
    Ppu& ppu() { return ppu_; }
    Apu& apu() { return apu_; }

private:
    u8 read_io(u16 addr) const;
    void write_io(u16 addr, u8 value);
    void tick_dma();

    Cartridge& cartridge_;
    Interrupts interrupts_;
    Timer timer_{interrupts_};
    Joypad joypad_{interrupts_};
    Serial serial_{interrupts_};
    Ppu ppu_{interrupts_};
    Apu apu_;

    std::array<u8, 0x2000> wram_{};
    std::array<u8, 0x7F> hram_{};
    std::vector<u8> boot_rom_;
    bool boot_rom_mapped_ = false;

    u8 dma_register_ = 0xFF;
    u16 dma_source_ = 0;
    int dma_index_ = 0;
    bool dma_active_ = false;
    bool dma_starting_ = false;

    u64 cycles_ = 0;
};

}
```

The public interface is three functions: `read`, `write` and `tick`. The accessors below them let the CPU reach the interrupt controller and let the frontend reach the joypad, the frame buffer and the audio samples.

The order of the data members matters. C++ constructs members in declaration order, and the devices take a reference to `interrupts_`, so it must be declared before them. Writing `Timer timer_{interrupts_};` initialises the member in place.

Copying is deleted. A copied `Bus` would contain devices whose references still pointed into the original, which is exactly the kind of bug that takes a day to find.

`wram_` is the 8 KiB of work RAM and `hram_` the 127 bytes of high RAM. `cycles_` counts M-cycles since power-on; a 64-bit counter at one million increments per second lasts over half a million years.

### Reads

```cpp
#include "core/bus.hpp"

namespace gb {

u8 Bus::read(u16 addr) const {
    if (addr < 0x8000) {
        if (boot_rom_mapped_ && addr < 0x0100) return boot_rom_[addr];
        return cartridge_.read_rom(addr);
    }
    if (addr < 0xA000) return ppu_.read_vram(addr);
    if (addr < 0xC000) return cartridge_.read_ram(addr);
    if (addr < 0xE000) return wram_[addr - 0xC000];
    if (addr < 0xFE00) return wram_[addr - 0xE000];
    if (addr < 0xFEA0) return dma_active_ ? 0xFF : ppu_.read_oam(addr);
    if (addr < 0xFF00) return 0x00;
    if (addr < 0xFF80) return read_io(addr);
    if (addr < 0xFFFF) return hram_[addr - 0xFF80];
    return interrupts_.enable;
}
```

The function is the memory map from the hardware chapter turned into a chain of comparisons, ordered from low addresses to high. Each region subtracts its base address to index its own storage, or forwards to the device that owns it.

A few lines carry hardware knowledge:

- While the boot ROM is mapped it covers the first 256 bytes of the cartridge.
- Echo RAM subtracts `0xE000` and lands in the same array as work RAM.
- While a DMA transfer is running, the sprite table is in use and reads return `0xFF`.
- The unusable range returns zero.
- The last address is the interrupt enable register.

`read` is `const` and has no side effects. That is a deliberate design choice with a practical payoff: debuggers, trace loggers and tests can peek at memory without disturbing the machine.

An `if` chain performs up to nine comparisons per access. That is fast enough, but it is the first thing to optimise if you ever need to: a `switch` on the top four bits of the address, or a table of 256 page handlers, turns the dispatch into one indexed jump.

### Writes

```cpp
void Bus::write(u16 addr, u8 value) {
    if (addr < 0x8000) {
        cartridge_.write_rom(addr, value);
    } else if (addr < 0xA000) {
        ppu_.write_vram(addr, value);
    } else if (addr < 0xC000) {
        cartridge_.write_ram(addr, value);
    } else if (addr < 0xE000) {
        wram_[addr - 0xC000] = value;
    } else if (addr < 0xFE00) {
        wram_[addr - 0xE000] = value;
    } else if (addr < 0xFEA0) {
        if (!dma_active_) ppu_.write_oam(addr, value);
    } else if (addr < 0xFF00) {
        return;
    } else if (addr < 0xFF80) {
        write_io(addr, value);
    } else if (addr < 0xFFFF) {
        hram_[addr - 0xFF80] = value;
    } else {
        interrupts_.enable = value;
    }
}
```

The write path mirrors the read path. Writes to the ROM range go to the cartridge, where the mapper interprets them as commands. Writes to the sprite table are dropped during DMA, and writes to the unusable range are ignored.

### I/O Registers

```cpp
u8 Bus::read_io(u16 addr) const {
    if (addr >= 0xFF10 && addr <= 0xFF3F) return apu_.read(addr);
    if (addr == 0xFF46) return dma_register_;
    if (addr >= 0xFF40 && addr <= 0xFF4B) return ppu_.read(addr);

    switch (addr) {
    case 0xFF00: return joypad_.read();
    case 0xFF01: case 0xFF02: return serial_.read(addr);
    case 0xFF04: case 0xFF05: case 0xFF06: case 0xFF07: return timer_.read(addr);
    case 0xFF0F: return interrupts_.flags | 0xE0;
    default: return 0xFF;
    }
}
```

The sound and video chips each own a contiguous block of registers and decode it themselves. The DMA register sits inside the video block but belongs to the bus, so it is tested first. The remaining registers are dispatched one by one. Anything unmapped reads as `0xFF`.

The interrupt flag register has only five implemented bits; the top three always read as ones, hence `| 0xE0`.

```cpp
void Bus::write_io(u16 addr, u8 value) {
    if (addr >= 0xFF10 && addr <= 0xFF3F) {
        apu_.write(addr, value);
    } else if (addr == 0xFF46) {
        dma_register_ = value;
        dma_source_ = static_cast<u16>(value << 8);
        dma_starting_ = true;
    } else if (addr >= 0xFF40 && addr <= 0xFF4B) {
        ppu_.write(addr, value);
    } else if (addr == 0xFF00) {
        joypad_.write(value);
    } else if (addr == 0xFF01 || addr == 0xFF02) {
        serial_.write(addr, value);
    } else if (addr >= 0xFF04 && addr <= 0xFF07) {
        timer_.write(addr, value);
    } else if (addr == 0xFF0F) {
        interrupts_.flags = value & 0x1F;
    } else if (addr == 0xFF50) {
        if (value & 0x01) boot_rom_mapped_ = false;
    }
}
```

Writing the DMA register records the source page and arms a transfer. Writing a value with bit 0 set to `0xFF50` unmaps the boot ROM, which is the last thing the boot ROM does before jumping into the game. There is no way to map it back.

### Advancing Time

```cpp
void Bus::tick() {
    ++cycles_;
    timer_.tick();
    serial_.tick();
    tick_dma();
    for (int dot = 0; dot < 4; ++dot) ppu_.tick();
    apu_.tick();
}
```

One call is one M-cycle. The timer, serial port and audio unit each advance by one M-cycle. The PPU is ticked four times because it works in dots, and one dot is one T-cycle.

This function is the heartbeat of the emulator. Everything that happens "in the background" on a real Game Boy happens here, in lockstep with the CPU's bus accesses.

### OAM DMA

The sprite table lives at `0xFE00` and has 160 bytes. Games rebuild it every frame, and copying 160 bytes with CPU instructions is slow. The hardware therefore includes a small copy engine: write a page number `XX` to the DMA register and it copies `0xXX00`–`0xXX9F` into the sprite table by itself, one byte per M-cycle.

```cpp
void Bus::tick_dma() {
    if (dma_active_) {
        u16 source = static_cast<u16>(dma_source_ + dma_index_);
        if (source >= 0xE000) source -= 0x2000;
        ppu_.write_oam_dma(dma_index_, read(source));
        if (++dma_index_ == 0xA0) dma_active_ = false;
    }
    if (dma_starting_) {
        dma_starting_ = false;
        dma_active_ = true;
        dma_index_ = 0;
    }
}
```

While a transfer is active, each tick copies one byte. `write_oam_dma` bypasses the access checks that apply to the CPU, because the DMA engine has priority over the PPU's own use of the table.

A source page of `0xE0` or above would point into echo RAM and beyond, where the external bus has nothing to offer; the hardware ends up reading work RAM, which the subtraction of `0x2000` reproduces.

The `dma_starting_` flag models a one-cycle start-up delay. The write to the register happens in one M-cycle, the next M-cycle is idle, and copying begins in the one after. Processing the active transfer before promoting a newly armed one gives exactly that sequence, and it also handles a game that restarts DMA while one is already running: the old transfer continues for one more byte and then the new one takes over.

On real hardware the CPU can only reach high RAM during the transfer, because the DMA engine occupies the bus. This emulator blocks only the sprite table itself. Correct games already run their wait loop from high RAM, so the simplification is invisible to them.

### The Boot ROM

```cpp
void Bus::map_boot_rom(std::span<const u8> image) {
    boot_rom_.assign(image.begin(), image.end());
    boot_rom_mapped_ = boot_rom_.size() >= 0x0100;
}
```

If the frontend supplies a 256-byte boot image, it is copied and mapped over the start of the cartridge. The CPU then starts at address zero and runs the real power-on sequence. Without one, the machine is set up to look as if the boot ROM had already finished, which is described when the machine is assembled.

That closes the namespace and the file.


## The CPU

The SM83 has 245 documented base opcodes and 256 more behind the `0xCB` prefix. That sounds like a lot of work, and in many tutorials it is: five hundred hand-written functions. It does not have to be. The instruction set has a regular structure, and a decoder that follows that structure fits in a few hundred lines.

### Reading Assembly

Hardware documentation and debuggers describe instructions with short names called mnemonics. You do not need to write assembly to build an emulator, but you do need to read it.

| Mnemonic | Meaning |
|---|---|
| `LD dst, src` | Load: copy `src` into `dst` |
| `LDH` | Load to or from the high page, `0xFF00` plus an offset |
| `PUSH`, `POP` | Move a 16-bit register pair to or from the stack |
| `ADD`, `ADC`, `SUB`, `SBC` | Add, add with carry, subtract, subtract with carry |
| `AND`, `OR`, `XOR`, `CP` | Bitwise operations, and compare (a subtraction that only sets flags) |
| `INC`, `DEC` | Add or subtract one |
| `RLCA`, `RLA`, `RRCA`, `RRA`, and the `CB` family | Rotates and shifts |
| `BIT`, `SET`, `RES` | Test, set or clear a single bit |
| `JP`, `JR` | Jump to an absolute address, or by a relative offset |
| `CALL`, `RET`, `RST` | Call a subroutine, return from one, call a fixed low address |
| `DAA`, `CPL`, `SCF`, `CCF` | Decimal adjust, invert A, set carry, invert carry |
| `HALT`, `STOP`, `DI`, `EI` | Sleep, deep sleep, disable interrupts, enable interrupts |

Operands follow a consistent notation. A bare register name such as `B` or `HL` means the register's value. Parentheses mean "the memory at this address": `(HL)` is the byte that HL points to, and `(nn)` the byte at an address given in the instruction. `n` is an immediate byte, `nn` an immediate 16-bit value and `e` a signed offset. A condition such as `NZ` or `C` before the operand makes the instruction conditional on a flag.

### Registers and Flags

| Register | Width | Role |
|---|---|---|
| A | 8 | Accumulator: the implicit operand and destination of arithmetic |
| F | 8 | Flags; only the upper four bits exist |
| B, C, D, E | 8 | General purpose |
| H, L | 8 | General purpose; together they are the main memory pointer |
| SP | 16 | Stack pointer |
| PC | 16 | Program counter |

The 8-bit registers pair up into 16-bit ones: AF, BC, DE and HL. The first-named register is the high byte. Instructions written with `(HL)` mean "the byte in memory at the address held in HL".

The flags occupy the top half of F.

| Bit | Flag | Name | Set when |
|---|---|---|---|
| 7 | Z | Zero | The result was zero |
| 6 | N | Subtract | The last operation was a subtraction |
| 5 | H | Half carry | A carry or borrow crossed between bit 3 and bit 4 |
| 4 | C | Carry | A carry or borrow crossed out of bit 7, or a bit was shifted out |

Bits 3 to 0 of F do not exist in hardware and always read as zero.

```cpp
#pragma once

#include "core/bus.hpp"
#include "core/types.hpp"

namespace gb {

inline constexpr u8 kFlagZ = 0x80;
inline constexpr u8 kFlagN = 0x40;
inline constexpr u8 kFlagH = 0x20;
inline constexpr u8 kFlagC = 0x10;

struct Registers {
    u8 a = 0;
    u8 f = 0;
    u8 b = 0;
    u8 c = 0;
    u8 d = 0;
    u8 e = 0;
    u8 h = 0;
    u8 l = 0;
    u16 sp = 0;
    u16 pc = 0;

    u16 af() const { return word(f, a); }
    u16 bc() const { return word(c, b); }
    u16 de() const { return word(e, d); }
    u16 hl() const { return word(l, h); }

    void set_af(u16 value) { a = hi(value); f = lo(value) & 0xF0; }
    void set_bc(u16 value) { b = hi(value); c = lo(value); }
    void set_de(u16 value) { d = hi(value); e = lo(value); }
    void set_hl(u16 value) { h = hi(value); l = lo(value); }
};
```

The registers are stored as eight separate bytes. The pair accessors build 16-bit values on demand with `word(low, high)`, and the setters split them again. `set_af` masks the low byte with `0xF0` so that the non-existent flag bits can never become set, no matter what a program pops off the stack.

The default initialisers leave every register at zero, which is the true power-on state when a boot ROM is used.

### The Cpu Class

```cpp
class Cpu {
public:
    explicit Cpu(Bus& bus) : bus_(bus) {}

    void step();

    Registers& registers() { return reg_; }
    const Registers& registers() const { return reg_; }
    bool halted() const { return halted_; }

private:
    void tick() { bus_.tick(); }
    u8 read(u16 addr);
    void write(u16 addr, u8 value);
    u8 fetch8();
    u16 fetch16();
    void push16(u16 value);
    u16 pop16();

    u8 get_r8(int index);
    void set_r8(int index, u8 value);
    u16 get_r16(int index) const;
    void set_r16(int index, u16 value);
    bool condition(int index) const;

    void set_flags(bool z, bool n, bool h, bool c);
    void alu(int operation, u8 value);
    void add(u8 value, int carry);
    u8 subtract(u8 value, int carry);
    u8 increment(u8 value);
    u8 decrement(u8 value);
    void add_hl(u16 value);
    u16 sp_plus_offset(i8 offset);
    u8 rotate_shift(int operation, u8 value);
    void decimal_adjust();

    bool service_interrupt();
    void execute(u8 opcode);
    void execute_cb(u8 opcode);

    Bus& bus_;
    Registers reg_;
    bool ime_ = false;
    bool ime_pending_ = false;
    bool halted_ = false;
    bool halt_bug_ = false;
    bool locked_ = false;
};
```

The public interface is one function, `step`, which executes one instruction or services one interrupt. The registers are exposed for tests, debuggers and for setting the post-boot state.

The private section has four groups. The first is bus access. The second maps the numeric register codes found inside opcodes to actual registers. The third is the arithmetic and logic unit. The fourth is control: interrupts and the two decoders.

Five booleans complete the state:

| Member | Meaning |
|---|---|
| `ime_` | Interrupt master enable |
| `ime_pending_` | `EI` was executed; enable interrupts after the next instruction |
| `halted_` | The CPU is sleeping until an interrupt is requested |
| `halt_bug_` | The next opcode fetch must not advance PC |
| `locked_` | An illegal opcode was executed and the CPU is frozen |

### Every Bus Access Costs One Cycle

```cpp
#include "core/cpu.hpp"

#include <bit>

namespace gb {

u8 Cpu::read(u16 addr) {
    bus_.tick();
    return bus_.read(addr);
}

void Cpu::write(u16 addr, u8 value) {
    bus_.tick();
    bus_.write(addr, value);
}

u8 Cpu::fetch8() {
    return read(reg_.pc++);
}

u16 Cpu::fetch16() {
    const u8 low = fetch8();
    const u8 high = fetch8();
    return word(low, high);
}
```

These four functions are the timing model of the entire emulator. `read` and `write` advance the machine by one M-cycle and then perform the access. `fetch8` reads the byte at PC and increments PC. `fetch16` reads two bytes, low first, in two separate statements so that the order is guaranteed.

Because every instruction is built from these, instruction timing is never written down anywhere. An instruction that fetches an opcode, fetches two operand bytes and writes one byte to memory takes four M-cycles simply because it called these functions four times.

Some instructions spend an extra cycle on internal work without touching the bus, such as a 16-bit increment. Those call `tick()` directly.

```cpp
void Cpu::push16(u16 value) {
    tick();
    write(--reg_.sp, hi(value));
    write(--reg_.sp, lo(value));
}

u16 Cpu::pop16() {
    const u8 low = read(reg_.sp++);
    const u8 high = read(reg_.sp++);
    return word(low, high);
}
```

A push pre-decrements SP and writes the high byte first, so the value sits in memory low byte first, like every other 16-bit value. The leading `tick()` is the internal cycle the hardware spends adjusting SP before the writes. A pop reads the low byte, then the high byte, post-incrementing SP each time.

### Anatomy of an Opcode

Write any opcode in binary and split it into three fields.

```text
    bit   7   6   5   4   3   2   1   0
        +-------+-----------+-----------+
        |   x   |     y     |     z     |
        +-------+-----------+-----------+
                |   p   |
```

`x` is the top two bits, `y` the middle three, `z` the bottom three, and `p` the upper two bits of `y`. The value of `x` divides the opcode table into four blocks of 64.

| x | Opcodes | Contents |
|---|---|---|
| 0 | `0x00`–`0x3F` | Immediate loads, increments and decrements, 16-bit arithmetic, accumulator rotates, relative jumps |
| 1 | `0x40`–`0x7F` | `LD r, r'`: copy register `z` into register `y`. One slot is `HALT`. |
| 2 | `0x80`–`0xBF` | Arithmetic and logic: operation `y` applied to A and register `z` |
| 3 | `0xC0`–`0xFF` | Stack, calls, returns, absolute jumps, arithmetic with an immediate operand, high-page loads, the `CB` prefix |

The small fields index into fixed tables.

| Index | 8-bit register | 16-bit register | Condition | ALU operation | Rotate or shift |
|---|---|---|---|---|---|
| 0 | B | BC | NZ (zero clear) | ADD | RLC |
| 1 | C | DE | Z (zero set) | ADC | RRC |
| 2 | D | HL | NC (carry clear) | SUB | RL |
| 3 | E | SP, or AF for push and pop | C (carry set) | SBC | RR |
| 4 | H | | | AND | SLA |
| 5 | L | | | XOR | SRA |
| 6 | (HL) | | | OR | SWAP |
| 7 | A | | | CP | SRL |

Try it on two opcodes. `0x78` is `01 111 000`: block 1, destination 7, source 0, so `LD A, B`. `0x96` is `10 010 110`: block 2, operation 2, operand 6, so `SUB A, (HL)`. With this table, 128 of the 256 base opcodes are decoded by two lines of code, and the entire `CB` page follows the same scheme.

### Operand Tables in Code

```cpp
u8 Cpu::get_r8(int index) {
    switch (index) {
    case 0: return reg_.b;
    case 1: return reg_.c;
    case 2: return reg_.d;
    case 3: return reg_.e;
    case 4: return reg_.h;
    case 5: return reg_.l;
    case 6: return read(reg_.hl());
    default: return reg_.a;
    }
}

void Cpu::set_r8(int index, u8 value) {
    switch (index) {
    case 0: reg_.b = value; break;
    case 1: reg_.c = value; break;
    case 2: reg_.d = value; break;
    case 3: reg_.e = value; break;
    case 4: reg_.h = value; break;
    case 5: reg_.l = value; break;
    case 6: write(reg_.hl(), value); break;
    default: reg_.a = value; break;
    }
}
```

Index 6 is the reason these are functions and not an array of pointers: it is not a register but a memory access through HL, and it must go through `read` or `write` so that it costs a cycle. This one detail makes `LD B, (HL)` take two cycles where `LD B, C` takes one, with no special handling anywhere else.

```cpp
u16 Cpu::get_r16(int index) const {
    switch (index) {
    case 0: return reg_.bc();
    case 1: return reg_.de();
    case 2: return reg_.hl();
    default: return reg_.sp;
    }
}

void Cpu::set_r16(int index, u16 value) {
    switch (index) {
    case 0: reg_.set_bc(value); break;
    case 1: reg_.set_de(value); break;
    case 2: reg_.set_hl(value); break;
    default: reg_.sp = value; break;
    }
}

bool Cpu::condition(int index) const {
    switch (index) {
    case 0: return !(reg_.f & kFlagZ);
    case 1: return reg_.f & kFlagZ;
    case 2: return !(reg_.f & kFlagC);
    default: return reg_.f & kFlagC;
    }
}
```

The 16-bit table and the condition table work the same way. The conditions test the zero and carry flags in the order NZ, Z, NC, C.

### Flags

```cpp
void Cpu::set_flags(bool z, bool n, bool h, bool c) {
    reg_.f = static_cast<u8>((z << 7) | (n << 6) | (h << 5) | (c << 4));
}
```

Most instructions define all four flags at once, so one helper assembles F from four booleans. A `bool` converts to 0 or 1, and each is shifted to its bit position.

The table below summarises how each instruction family treats the flags. A dash means the flag is left alone.

| Instructions | Z | N | H | C |
|---|---|---|---|---|
| `ADD`, `ADC` | result is zero | 0 | carry out of bit 3 | carry out of bit 7 |
| `SUB`, `SBC`, `CP` | result is zero | 1 | borrow from bit 4 | borrow from beyond bit 7 |
| `AND` | result is zero | 0 | 1 | 0 |
| `OR`, `XOR` | result is zero | 0 | 0 | 0 |
| `INC r` | result is zero | 0 | carry out of bit 3 | – |
| `DEC r` | result is zero | 1 | borrow from bit 4 | – |
| `ADD HL, rr` | – | 0 | carry out of bit 11 | carry out of bit 15 |
| `ADD SP, e` and `LD HL, SP+e` | 0 | 0 | carry out of bit 3 | carry out of bit 7 |
| `RLCA`, `RRCA`, `RLA`, `RRA` | 0 | 0 | 0 | bit shifted out |
| `CB` rotates and shifts | result is zero | 0 | 0 | bit shifted out |
| `SWAP` | result is zero | 0 | 0 | 0 |
| `BIT n, r` | bit is zero | 0 | 1 | – |
| `DAA` | result is zero | – | 0 | set if the high digit was corrected |
| `CPL` | – | 1 | 1 | – |
| `SCF` | – | 0 | 0 | 1 |
| `CCF` | – | 0 | 0 | inverted |
| `INC rr`, `DEC rr`, loads, jumps, `PUSH` | – | – | – | – |

### Addition and Subtraction

```cpp
void Cpu::add(u8 value, int carry) {
    const int result = reg_.a + value + carry;
    const bool half = (reg_.a & 0x0F) + (value & 0x0F) + carry > 0x0F;
    reg_.a = static_cast<u8>(result);
    set_flags(reg_.a == 0, false, half, result > 0xFF);
}

u8 Cpu::subtract(u8 value, int carry) {
    const int result = reg_.a - value - carry;
    const bool half = (reg_.a & 0x0F) - (value & 0x0F) - carry < 0;
    set_flags((result & 0xFF) == 0, true, half, result < 0);
    return static_cast<u8>(result);
}
```

Both functions rely on integer promotion. The operands widen to `int`, so `result` holds the true mathematical answer, and the carry is visible as "greater than 255" or "less than zero".

The half carry is computed by repeating the operation on the low nibbles alone. If the low nibbles sum past 15, a carry crossed from bit 3 to bit 4. For subtraction, a negative low-nibble difference means a borrow.

The `carry` parameter is the incoming carry for `ADC` and `SBC`, and zero for plain `ADD` and `SUB`. `subtract` returns its result without storing it, because the compare instruction `CP` wants the flags of a subtraction but must leave A untouched.

```cpp
void Cpu::alu(int operation, u8 value) {
    const int carry = (reg_.f & kFlagC) ? 1 : 0;
    switch (operation) {
    case 0: add(value, 0); break;
    case 1: add(value, carry); break;
    case 2: reg_.a = subtract(value, 0); break;
    case 3: reg_.a = subtract(value, carry); break;
    case 4:
        reg_.a &= value;
        set_flags(reg_.a == 0, false, true, false);
        break;
    case 5:
        reg_.a ^= value;
        set_flags(reg_.a == 0, false, false, false);
        break;
    case 6:
        reg_.a |= value;
        set_flags(reg_.a == 0, false, false, false);
        break;
    default: subtract(value, 0); break;
    }
}
```

The dispatcher takes the three-bit operation code straight from the opcode. `AND` sets the half-carry flag, an oddity inherited from the 8080 family. The final case is `CP`, which discards the result.

```cpp
u8 Cpu::increment(u8 value) {
    const u8 result = static_cast<u8>(value + 1);
    set_flags(result == 0, false, (result & 0x0F) == 0x00, reg_.f & kFlagC);
    return result;
}

u8 Cpu::decrement(u8 value) {
    const u8 result = static_cast<u8>(value - 1);
    set_flags(result == 0, true, (result & 0x0F) == 0x0F, reg_.f & kFlagC);
    return result;
}
```

Increment and decrement preserve the carry flag, which is what allows them to serve as loop counters inside multi-byte arithmetic. The half-carry checks are shortcuts: an increment carried out of the low nibble exactly when the low nibble is now zero, and a decrement borrowed exactly when it is now `0xF`.

```cpp
void Cpu::add_hl(u16 value) {
    const int result = reg_.hl() + value;
    const bool half = (reg_.hl() & 0x0FFF) + (value & 0x0FFF) > 0x0FFF;
    set_flags(reg_.f & kFlagZ, false, half, result > 0xFFFF);
    reg_.set_hl(static_cast<u16>(result));
}

u16 Cpu::sp_plus_offset(i8 offset) {
    const u8 raw = static_cast<u8>(offset);
    const bool half = (reg_.sp & 0x0F) + (raw & 0x0F) > 0x0F;
    const bool carry = (reg_.sp & 0xFF) + raw > 0xFF;
    set_flags(false, false, half, carry);
    return static_cast<u16>(reg_.sp + offset);
}
```

`ADD HL, rr` is a 16-bit addition whose half carry comes from bit 11, the corresponding position in the high byte. It leaves the zero flag alone.

`ADD SP, e` and `LD HL, SP+e` share one helper. They add a signed byte to SP, but their flags are computed as if the offset were an unsigned byte added to the low byte of SP. This is one of the most commonly mis-implemented details of the CPU. The result itself uses the signed value.

### Rotates and Shifts

```cpp
u8 Cpu::rotate_shift(int operation, u8 value) {
    const u8 carry_in = (reg_.f & kFlagC) ? 1 : 0;
    const u8 bit7 = value >> 7;
    const u8 bit0 = value & 1;
    u8 result = 0;
    bool carry = false;

    switch (operation) {
    case 0: result = static_cast<u8>((value << 1) | bit7); carry = bit7; break;
    case 1: result = static_cast<u8>((value >> 1) | (bit0 << 7)); carry = bit0; break;
    case 2: result = static_cast<u8>((value << 1) | carry_in); carry = bit7; break;
    case 3: result = static_cast<u8>((value >> 1) | (carry_in << 7)); carry = bit0; break;
    case 4: result = static_cast<u8>(value << 1); carry = bit7; break;
    case 5: result = static_cast<u8>((value >> 1) | (value & 0x80)); carry = bit0; break;
    case 6: result = static_cast<u8>((value << 4) | (value >> 4)); break;
    default: result = value >> 1; carry = bit0; break;
    }

    set_flags(result == 0, false, false, carry);
    return result;
}
```

Eight operations share one function, selected by the same three-bit code that appears in `CB` opcodes.

| Code | Name | Bit 7 receives | Bit 0 receives | Carry receives |
|---|---|---|---|---|
| 0 | RLC, rotate left | bit 6 | old bit 7 | old bit 7 |
| 1 | RRC, rotate right | old bit 0 | bit 1 | old bit 0 |
| 2 | RL, rotate left through carry | bit 6 | old carry | old bit 7 |
| 3 | RR, rotate right through carry | old carry | bit 1 | old bit 0 |
| 4 | SLA, shift left | bit 6 | 0 | old bit 7 |
| 5 | SRA, arithmetic shift right | unchanged | bit 1 | old bit 0 |
| 6 | SWAP, exchange nibbles | bit 3 | bit 4 | 0 |
| 7 | SRL, logical shift right | 0 | bit 1 | old bit 0 |

"Through carry" means the carry flag acts as a ninth bit of the register, which lets programs shift multi-byte numbers one byte at a time. `SRA` keeps bit 7 so that a signed number stays negative when halved.

Each result is cast back to `u8` because the shifts were performed on promoted `int` values and may have produced bits above bit 7.

### Decimal Adjust

`DAA` fixes up A after a BCD addition or subtraction. Take 45 + 38 in BCD: `0x45 + 0x38` gives `0x7D`. The low digit, D, is not a decimal digit, so `DAA` adds `0x06` and A becomes `0x83`, the correct BCD answer.

```cpp
void Cpu::decimal_adjust() {
    u8 correction = 0;
    bool carry = reg_.f & kFlagC;

    if (reg_.f & kFlagN) {
        if (reg_.f & kFlagH) correction |= 0x06;
        if (carry) correction |= 0x60;
        reg_.a = static_cast<u8>(reg_.a - correction);
    } else {
        if ((reg_.f & kFlagH) || (reg_.a & 0x0F) > 0x09) correction |= 0x06;
        if (carry || reg_.a > 0x99) {
            correction |= 0x60;
            carry = true;
        }
        reg_.a = static_cast<u8>(reg_.a + correction);
    }

    set_flags(reg_.a == 0, reg_.f & kFlagN, false, carry);
}
```

After an addition, the low digit needs correcting if it exceeds 9 or if a half carry occurred, which means it went past 15 and wrapped. The high digit needs correcting if A exceeds `0x99` or a carry occurred, and in that case the carry flag is set to signal a hundreds digit.

After a subtraction, indicated by the N flag, only the flags decide: a half borrow means subtract 6, a full borrow means subtract `0x60`. The carry flag is never cleared by `DAA`.

This instruction is the classic source of failed CPU tests. The version above was checked against a reference implementation for all 4,096 combinations of A and the four flags.

### Interrupt Dispatch

```cpp
bool Cpu::service_interrupt() {
    const u8 pending = bus_.interrupts().pending();
    if (pending == 0) return false;

    halted_ = false;
    if (!ime_) return false;

    const int index = std::countr_zero(pending);
    bus_.interrupts().flags &= static_cast<u8>(~(1 << index));
    ime_ = false;

    tick();
    tick();
    push16(reg_.pc);
    reg_.pc = static_cast<u16>(0x0040 + index * 8);
    return true;
}
```

The function is called before every instruction. If nothing is pending it returns immediately.

A pending interrupt always wakes a halted CPU, even when the master enable is off. Only if IME is set does dispatch continue.

`std::countr_zero` counts trailing zero bits, which yields the index of the lowest set bit and therefore the highest-priority interrupt. That bit is cleared from IF, IME is turned off so the handler is not itself interrupted, and the CPU spends two idle cycles, pushes PC and jumps to the vector. Vectors are eight bytes apart starting at `0x0040`. The whole sequence takes five M-cycles.

The handler ends with `RETI`, which returns and sets IME again.

### The Step Function

```cpp
void Cpu::step() {
    if (locked_) {
        tick();
        return;
    }
    if (service_interrupt()) return;
    if (halted_) {
        tick();
        return;
    }
    if (ime_pending_) {
        ime_pending_ = false;
        ime_ = true;
    }

    const u8 opcode = read(reg_.pc);
    if (halt_bug_) {
        halt_bug_ = false;
    } else {
        ++reg_.pc;
    }
    execute(opcode);
}
```

Each call does exactly one of four things.

1. A locked CPU burns a cycle and does nothing else, forever.
2. If an interrupt is dispatched, that is the whole step.
3. A halted CPU burns a cycle. Time still passes for the rest of the machine, which is how the event that will wake it gets a chance to occur.
4. Otherwise an instruction is fetched and executed.

The `ime_pending_` block implements a subtle rule: `EI` does not enable interrupts immediately but after the instruction that follows it. Trace the sequence. `EI` executes and sets `ime_pending_`. On the next step, `service_interrupt` runs first and sees IME still off; then the pending flag turns IME on; then the following instruction executes. On the step after that, interrupts can finally be serviced. The delay lets a routine end with `EI` then `RET` without being interrupted between the two.

The opcode fetch is written out by hand instead of using `fetch8` so that the HALT bug, described next, can suppress the PC increment.

### HALT and Its Bug

`HALT` puts the CPU to sleep until an interrupt is requested. Games execute it once per frame to wait for vertical blank, which on real hardware saved battery and in an emulator is simply the idle loop. Three situations can occur when it executes.

| IME | Interrupt already pending | Behaviour |
|---|---|---|
| 1 | either | The CPU halts. When an interrupt is pending it wakes and services it. |
| 0 | no | The CPU halts. When an interrupt becomes pending it wakes and continues with the next instruction, without calling the handler. |
| 0 | yes | The **HALT bug**. The CPU does not halt, and it fails to increment PC when fetching the next opcode, so the byte after `HALT` is read twice. |

The third case is a real hardware defect, and some games trip over it or exploit it. With `halt_bug_` set, the byte following `HALT` is fetched as an opcode without advancing PC, so it executes and is then fetched again: as the same opcode a second time if it was a one-byte instruction, or as its own first operand if it takes operands.

`STOP` enters a deeper sleep that only a button press ends. Almost no original Game Boy software uses it, and its precise behaviour depends on a tangle of conditions. This emulator treats it as a two-byte no-op, which is the common pragmatic choice. On the Game Boy Color the same opcode triggers a CPU speed switch.

### Decoding and Executing

`execute` is one long function. It is shown in pieces; together they form a single body.

```cpp
void Cpu::execute(u8 opcode) {
    const int y = (opcode >> 3) & 0x07;
    const int z = opcode & 0x07;
    const int p = (opcode >> 4) & 0x03;
```

The three fields are extracted once.

```cpp
    if (opcode == 0x76) {
        if (!ime_ && bus_.interrupts().pending()) {
            halt_bug_ = true;
        } else {
            halted_ = true;
        }
        return;
    }
    if ((opcode >> 6) == 1) {
        set_r8(y, get_r8(z));
        return;
    }
    if ((opcode >> 6) == 2) {
        alu(y, get_r8(z));
        return;
    }
```

`0x76` sits where `LD (HL), (HL)` would be and is `HALT` instead; the condition inside it distinguishes the HALT bug from a normal halt. After that check, the two regular blocks are one line each. All 63 register-to-register loads are `set_r8(y, get_r8(z))`, and all 64 arithmetic instructions are `alu(y, get_r8(z))`.

```cpp
    switch (opcode & 0xC7) {
    case 0x04: set_r8(y, increment(get_r8(y))); return;
    case 0x05: set_r8(y, decrement(get_r8(y))); return;
    case 0x06: set_r8(y, fetch8()); return;
    case 0xC6: alu(y, fetch8()); return;
    case 0xC7:
        push16(reg_.pc);
        reg_.pc = static_cast<u16>(y * 8);
        return;
    }
```

Masking with `0xC7` keeps `x` and `z` and ignores `y`, so each case matches eight opcodes that differ only in which register they name.

| Case | Opcodes | Instruction |
|---|---|---|
| `0x04` | `04 0C 14 1C 24 2C 34 3C` | `INC r` |
| `0x05` | `05 0D 15 1D 25 2D 35 3D` | `DEC r` |
| `0x06` | `06 0E 16 1E 26 2E 36 3E` | `LD r, n` |
| `0xC6` | `C6 CE D6 DE E6 EE F6 FE` | ALU operation on A with an immediate byte |
| `0xC7` | `C7 CF D7 DF E7 EF F7 FF` | `RST`: a one-byte call to address `y × 8` |

When the register index is 6, `INC (HL)` naturally becomes read, modify, write, and takes three cycles.

```cpp
    switch (opcode & 0xCF) {
    case 0x01: set_r16(p, fetch16()); return;
    case 0x03:
        set_r16(p, static_cast<u16>(get_r16(p) + 1));
        tick();
        return;
    case 0x09:
        add_hl(get_r16(p));
        tick();
        return;
    case 0x0B:
        set_r16(p, static_cast<u16>(get_r16(p) - 1));
        tick();
        return;
    case 0xC1:
        if (p == 3) {
            reg_.set_af(pop16());
        } else {
            set_r16(p, pop16());
        }
        return;
    case 0xC5:
        push16(p == 3 ? reg_.af() : get_r16(p));
        return;
    }
```

Masking with `0xCF` ignores `p`, grouping the instructions that take a 16-bit register. In order: load a 16-bit immediate, increment, add to HL, decrement, pop and push. The increments, the decrements and the addition each spend one extra internal cycle. Push and pop use the alternative table in which index 3 means AF, not SP.

```cpp
    switch (opcode & 0xE7) {
    case 0x20: {
        const i8 offset = static_cast<i8>(fetch8());
        if (condition(y & 3)) {
            reg_.pc = static_cast<u16>(reg_.pc + offset);
            tick();
        }
        return;
    }
    case 0xC0:
        tick();
        if (condition(y)) {
            reg_.pc = pop16();
            tick();
        }
        return;
    case 0xC2: {
        const u16 target = fetch16();
        if (condition(y)) {
            reg_.pc = target;
            tick();
        }
        return;
    }
    case 0xC4: {
        const u16 target = fetch16();
        if (condition(y)) {
            push16(reg_.pc);
            reg_.pc = target;
        }
        return;
    }
    }
```

Masking with `0xE7` isolates the four conditional families: relative jump, return, absolute jump and call. Their timing depends on whether the condition holds, and the code shows why. A conditional jump always reads its operand, then spends one more cycle only if it jumps. A conditional return spends one cycle evaluating the condition, and three more if it returns.

For the relative jump, `y` runs from 4 to 7, so `y & 3` extracts the condition index. The cast to `i8` makes the offset signed, and the offset is relative to the address after the instruction, which PC already holds.

```cpp
    switch (opcode) {
    case 0x00: break;
    case 0x10: ++reg_.pc; break;

    case 0x07: case 0x0F: case 0x17: case 0x1F:
        reg_.a = rotate_shift(y, reg_.a);
        reg_.f &= kFlagC;
        break;
    case 0x27: decimal_adjust(); break;
    case 0x2F:
        reg_.a = static_cast<u8>(~reg_.a);
        reg_.f |= kFlagN | kFlagH;
        break;
    case 0x37: set_flags(reg_.f & kFlagZ, false, false, true); break;
    case 0x3F: set_flags(reg_.f & kFlagZ, false, false, !(reg_.f & kFlagC)); break;

    case 0x02: write(reg_.bc(), reg_.a); break;
    case 0x12: write(reg_.de(), reg_.a); break;
    case 0x0A: reg_.a = read(reg_.bc()); break;
    case 0x1A: reg_.a = read(reg_.de()); break;
    case 0x22:
        write(reg_.hl(), reg_.a);
        reg_.set_hl(static_cast<u16>(reg_.hl() + 1));
        break;
    case 0x32:
        write(reg_.hl(), reg_.a);
        reg_.set_hl(static_cast<u16>(reg_.hl() - 1));
        break;
    case 0x2A:
        reg_.a = read(reg_.hl());
        reg_.set_hl(static_cast<u16>(reg_.hl() + 1));
        break;
    case 0x3A:
        reg_.a = read(reg_.hl());
        reg_.set_hl(static_cast<u16>(reg_.hl() - 1));
        break;

    case 0x08: {
        const u16 addr = fetch16();
        write(addr, lo(reg_.sp));
        write(static_cast<u16>(addr + 1), hi(reg_.sp));
        break;
    }
    case 0xE0: write(static_cast<u16>(0xFF00 + fetch8()), reg_.a); break;
    case 0xF0: reg_.a = read(static_cast<u16>(0xFF00 + fetch8())); break;
    case 0xE2: write(static_cast<u16>(0xFF00 + reg_.c), reg_.a); break;
    case 0xF2: reg_.a = read(static_cast<u16>(0xFF00 + reg_.c)); break;
    case 0xEA: write(fetch16(), reg_.a); break;
    case 0xFA: reg_.a = read(fetch16()); break;

    case 0x18: {
        const i8 offset = static_cast<i8>(fetch8());
        reg_.pc = static_cast<u16>(reg_.pc + offset);
        tick();
        break;
    }
    case 0xC3:
        reg_.pc = fetch16();
        tick();
        break;
    case 0xE9: reg_.pc = reg_.hl(); break;
    case 0xCD: {
        const u16 target = fetch16();
        push16(reg_.pc);
        reg_.pc = target;
        break;
    }
    case 0xC9:
        reg_.pc = pop16();
        tick();
        break;
    case 0xD9:
        reg_.pc = pop16();
        tick();
        ime_ = true;
        break;

    case 0xE8: {
        const i8 offset = static_cast<i8>(fetch8());
        reg_.sp = sp_plus_offset(offset);
        tick();
        tick();
        break;
    }
    case 0xF8: {
        const i8 offset = static_cast<i8>(fetch8());
        reg_.set_hl(sp_plus_offset(offset));
        tick();
        break;
    }
    case 0xF9:
        reg_.sp = reg_.hl();
        tick();
        break;

    case 0xF3:
        ime_ = false;
        ime_pending_ = false;
        break;
    case 0xFB: ime_pending_ = true; break;
    case 0xCB: execute_cb(fetch8()); break;

    default: locked_ = true; break;
    }
}
```

The remaining opcodes are one of a kind. Reading the cases in order:

- `0x00` is `NOP`. `0x10` is `STOP`, which skips its padding byte.
- The four accumulator rotates reuse `rotate_shift` and then clear every flag except carry, because unlike their `CB` counterparts they always clear Z.
- `DAA`, then `CPL` (invert A), `SCF` (set carry) and `CCF` (invert carry).
- Loads between A and memory addressed by BC or DE, then the four variants through HL that also increment or decrement HL afterwards. Those post-increment forms are what make copy loops compact.
- `LD (nn), SP` stores the stack pointer in memory, low byte first.
- The high-page loads. `LDH` adds a one-byte operand, or register C, to `0xFF00`. They exist to make I/O register access short and fast. Below them are the loads with a full 16-bit address.
- Unconditional `JR`, `JP`, `JP HL`, `CALL`, `RET` and `RETI`. Note that `JP HL` jumps to the address in HL, not to an address read from memory, despite how some references print it.
- The stack pointer arithmetic: `ADD SP, e`, `LD HL, SP+e` and `LD SP, HL`.
- `DI` clears IME at once and cancels a pending enable. `EI` schedules the enable.
- `0xCB` fetches a second opcode byte and hands it to the other decoder.
- Anything else is one of the eleven unused opcodes. Executing one freezes the real CPU until power-off, and `locked_` reproduces that.

### The CB Page

```cpp
void Cpu::execute_cb(u8 opcode) {
    const int y = (opcode >> 3) & 0x07;
    const int z = opcode & 0x07;
    const u8 value = get_r8(z);

    switch (opcode >> 6) {
    case 0: set_r8(z, rotate_shift(y, value)); break;
    case 1: set_flags(!((value >> y) & 1), false, true, reg_.f & kFlagC); break;
    case 2: set_r8(z, static_cast<u8>(value & ~(1 << y))); break;
    default: set_r8(z, static_cast<u8>(value | (1 << y))); break;
    }
}
```

All 256 prefixed opcodes follow the `x`, `y`, `z` scheme without exception. `z` selects the operand, `x` selects the kind of operation and `y` is either the rotate code or a bit number.

| x | Instruction | Meaning |
|---|---|---|
| 0 | rotate or shift `y` | Apply the operation to the operand and store the result |
| 1 | `BIT y, r` | Set Z if bit `y` of the operand is zero; no write |
| 2 | `RES y, r` | Clear bit `y` |
| 3 | `SET y, r` | Set bit `y` |

The operand is read first in every case. With `(HL)` as the operand that read costs a cycle, and for everything except `BIT` the store costs another, which produces the documented timings of three cycles for `BIT n, (HL)` and four for the rest. That is the last line of the file.

### How the Timing Falls Out

No cycle counts were written into the decoder, yet every instruction has the right length. A few examples show why.

| Instruction | Bus activity | M-cycles |
|---|---|---|
| `NOP` | fetch | 1 |
| `LD B, n` | fetch, fetch operand | 2 |
| `INC (HL)` | fetch, read, write | 3 |
| `PUSH BC` | fetch, internal, write, write | 4 |
| `CALL nn` | fetch, fetch, fetch, internal, write, write | 6 |
| `RET` | fetch, read, read, internal | 4 |
| `RET NZ` not taken | fetch, internal | 2 |
| `RET NZ` taken | fetch, internal, read, read, internal | 5 |
| `JR NZ, e` | fetch, fetch operand, plus one internal if taken | 2 or 3 |
| `SET 3, (HL)` | fetch prefix, fetch opcode, read, write | 4 |

Just as important, each access lands in the right cycle. When `INC (HL)` targets a hardware register, the read happens in the second cycle and the write in the third, with the timer and the PPU advancing in between, exactly as on the console. Test suites probe precisely this.


## The Timer

The timer is four registers and a few dozen lines of code, and it is the best illustration in the whole machine of why you should emulate the circuit and not its documentation summary.

### The Four Timer Registers

| Address | Name | Function |
|---|---|---|
| `0xFF04` | DIV | Divider. Counts up at 16,384 Hz. Writing any value resets it to zero. |
| `0xFF05` | TIMA | Timer counter. Counts up at the selected rate; raises an interrupt on overflow. |
| `0xFF06` | TMA | Timer modulo. The value loaded into TIMA after an overflow. |
| `0xFF07` | TAC | Timer control. Bit 2 enables TIMA; bits 1–0 select its rate. |

| TAC bits 1–0 | TIMA rate | T-cycles per increment | Counter bit watched |
|---|---|---|---|
| 00 | 4,096 Hz | 1024 | 9 |
| 01 | 262,144 Hz | 16 | 3 |
| 10 | 65,536 Hz | 64 | 5 |
| 11 | 16,384 Hz | 256 | 7 |

Games use TIMA for anything that needs a steady beat independent of the frame rate, such as music drivers. By choosing TMA, a game sets how many increments pass between interrupts.

### The Real Circuit

The summary above suggests an implementation: keep a cycle counter and increment TIMA every 1024, 16, 64 or 256 T-cycles. That runs most games and fails most timer tests, because it is not what the hardware does.

```text
     system counter: 16 bits, +1 every T-cycle
    +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
    | 15 | 14 | 13 | 12 | 11 | 10 |  9 |  8 |  7 |  6 |  5 |  4 |  3 |  2 |  1 |  0 |
    +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+
     \_______________ DIV _______________/     |         |         |         |
                                    bit 9 -----+  bit 7 -+  bit 5 -+  bit 3 -+
                                               |         |         |         |
                                            +--+---------+---------+---------+--+
                                            |     4-way selector (TAC 1-0)      |
                                            +----------------+------------------+
                                                             |
                                    TAC bit 2 (enable) --- [AND]
                                                             |
                                                  [falling edge detector]
                                                             |
                                                         TIMA + 1
```

There is one 16-bit counter that increments on every T-cycle. DIV is nothing more than a window onto its upper eight bits. TAC selects one bit of the counter; that bit is combined with the enable bit; and TIMA increments whenever the combined signal falls from 1 to 0.

In steady state this is identical to the naive model: bit 9 falls once every 1024 T-cycles. The differences appear when software interferes.

- **Writing DIV** clears the entire counter. If the watched bit was 1, it falls to 0 and TIMA increments immediately.
- **Disabling the timer** through TAC while the watched bit is 1 makes the ANDed signal fall, and TIMA increments.
- **Changing the rate** can produce a falling edge in the same way.

None of this needs special code. Model the signal, detect the edge, and the quirks emerge on their own.

### Overflow Is Delayed

When TIMA overflows from `0xFF`, it does not reload instantly. For one M-cycle it reads `0x00`. At the start of the next M-cycle TMA is copied in and the interrupt is requested. Writes during this window behave specially:

- Writing TIMA during the cycle in which it reads zero cancels both the reload and the interrupt.
- Writing TIMA during the cycle in which the reload happens is ignored.
- Writing TMA during the reload cycle also updates TIMA, so the new value wins.

### Implementation

```cpp
#pragma once

#include "core/interrupts.hpp"
#include "core/types.hpp"

namespace gb {

class Timer {
public:
    explicit Timer(Interrupts& interrupts) : interrupts_(interrupts) {}

    void tick();
    u8 read(u16 addr) const;
    void write(u16 addr, u8 value);
    void set_divider(u16 value) { counter_ = value; }

private:
    bool input() const;
    void set_counter(u16 value);
    void detect_falling_edge(bool before);

    Interrupts& interrupts_;
    u16 counter_ = 0;
    u8 tima_ = 0;
    u8 tma_ = 0;
    u8 tac_ = 0;
    bool overflow_ = false;
    bool reloading_ = false;
};

}
```

`counter_` is the 16-bit system counter. `overflow_` marks the cycle in which TIMA sits at zero awaiting reload; `reloading_` marks the cycle in which the reload has just occurred. `set_divider` exists so that the machine can be initialised to the value the boot ROM leaves behind.

```cpp
#include "core/timer.hpp"

#include <array>

namespace gb {

void Timer::tick() {
    reloading_ = false;
    if (overflow_) {
        overflow_ = false;
        reloading_ = true;
        tima_ = tma_;
        interrupts_.request(Interrupt::Timer);
    }
    set_counter(static_cast<u16>(counter_ + 4));
}
```

Each tick is one M-cycle. First the delayed overflow from the previous cycle is completed: TMA is loaded, the interrupt is requested, and the cycle is flagged as a reload cycle. Then the counter advances by four T-cycles.

Advancing by four at a time cannot skip an edge. The counter is always a multiple of four, and the lowest bit the selector can watch is bit 3, which changes only every eight T-cycles.

```cpp
bool Timer::input() const {
    static constexpr std::array<u16, 4> kSelectedBit{1 << 9, 1 << 3, 1 << 5, 1 << 7};
    return (tac_ & 0x04) && (counter_ & kSelectedBit[tac_ & 0x03]);
}

void Timer::set_counter(u16 value) {
    const bool before = input();
    counter_ = value;
    detect_falling_edge(before);
}

void Timer::detect_falling_edge(bool before) {
    if (before && !input() && ++tima_ == 0) overflow_ = true;
}
```

`input` computes the signal that feeds the edge detector: timer enabled and the selected counter bit set. The table holds a mask for each of the four selectable bits.

`set_counter` is the only way the counter changes. It samples the signal, applies the new value and asks whether an edge occurred. `detect_falling_edge` increments TIMA when the signal went from high to low, and if that increment wrapped to zero it records the overflow for the next tick. The expression short-circuits, so TIMA is only incremented when there really was an edge.

```cpp
u8 Timer::read(u16 addr) const {
    switch (addr) {
    case 0xFF04: return hi(counter_);
    case 0xFF05: return tima_;
    case 0xFF06: return tma_;
    default: return tac_ | 0xF8;
    }
}

void Timer::write(u16 addr, u8 value) {
    switch (addr) {
    case 0xFF04:
        set_counter(0);
        break;
    case 0xFF05:
        if (!reloading_) {
            tima_ = value;
            overflow_ = false;
        }
        break;
    case 0xFF06:
        tma_ = value;
        if (reloading_) tima_ = value;
        break;
    case 0xFF07: {
        const bool before = input();
        tac_ = value & 0x07;
        detect_falling_edge(before);
        break;
    }
    }
}
```

A read of DIV returns the upper byte of the counter. A read of TAC has its five unused bits forced to one.

The write side is where the quirks live. Writing DIV goes through `set_counter(0)`, so a falling edge is noticed. Writing TAC samples the signal before and after the change. Writing TIMA or TMA applies the overflow-window rules described above. Because the CPU ticks the bus before each access, a write that arrives in the reload cycle sees `reloading_` set by the tick that immediately preceded it.

## The Joypad

The eight buttons are wired as a matrix of two rows and four columns, read through a single register, P1, at `0xFF00`.

```text
                       P1 bit 3    bit 2     bit 1    bit 0
                          |          |         |        |
   bit 4 = 0 selects --- Down ----- Up ------ Left --- Right
   bit 5 = 0 selects --- Start ---- Select -- B ------ A
```

The program writes bits 5 and 4 to choose a row, then reads bits 3 to 0 to see which buttons in that row are held. Everything is **active low**: a 0 selects a row, and a 0 means pressed. Bits 7 and 6 are unused and read as ones.

| Bit | Direction row selected | Button row selected |
|---|---|---|
| 3 | Down | Start |
| 2 | Up | Select |
| 1 | Left | B |
| 0 | Right | A |

A typical game selects one row, reads it, selects the other, reads it, and then deselects both by writing `0x30`.

```cpp
#pragma once

#include "core/interrupts.hpp"
#include "core/types.hpp"

namespace gb {

enum class Button : u8 { Right, Left, Up, Down, A, B, Select, Start };

class Joypad {
public:
    explicit Joypad(Interrupts& interrupts) : interrupts_(interrupts) {}

    u8 read() const {
        u8 lines = 0x0F;
        if (!(select_ & 0x10)) lines &= ~(pressed_ & 0x0F);
        if (!(select_ & 0x20)) lines &= ~(pressed_ >> 4);
        return 0xC0 | select_ | lines;
    }

    void write(u8 value) {
        const u8 before = read();
        select_ = value & 0x30;
        raise_on_falling_edge(before);
    }

    void set_button(Button button, bool down) {
        const u8 before = read();
        const u8 mask = static_cast<u8>(1 << static_cast<int>(button));
        pressed_ = down ? (pressed_ | mask) : (pressed_ & ~mask);
        raise_on_falling_edge(before);
    }

private:
    void raise_on_falling_edge(u8 before) {
        if (before & ~read() & 0x0F) interrupts_.request(Interrupt::Joypad);
    }

    Interrupts& interrupts_;
    u8 select_ = 0x30;
    u8 pressed_ = 0;
};

}
```

`pressed_` holds one bit per button, set when held: the low nibble is the direction row and the high nibble the button row, in the same order as the `Button` enumeration. That makes `set_button` a single shift.

`read` starts with all four lines high and pulls low the lines of pressed buttons in each selected row. If both rows are selected, a line is low when either of its buttons is held, as in the real matrix.

The joypad interrupt is requested when any of the four lines falls. Both ways that can happen are covered: a button going down in a selected row, and the program selecting a row in which a button is already held. Both paths compare the lines before and after the change.

In practice games rarely use this interrupt for input, because mechanical switch bounce makes it unreliable on hardware; they poll once per frame. Its real purpose is waking the console from `STOP`.

One frontend detail belongs here. A physical direction pad cannot press left and right at once, and some games misbehave if they see both. When input comes from a keyboard it is worth filtering opposing directions before calling `set_button`.

## The Serial Port

The link port shifts one byte out and one byte in at the same time, one bit per clock pulse. A full implementation that connects two emulators is a project of its own. A minimal one is still essential, for an unexpected reason: test ROMs print their results through the serial port.

| Address | Name | Function |
|---|---|---|
| `0xFF01` | SB | The byte to send; replaced by the byte received |
| `0xFF02` | SC | Bit 7: start transfer, cleared on completion. Bit 0: clock source, 1 for internal |

With the internal clock, bits move at 8,192 Hz, so a byte takes 8 × 512 = 4,096 T-cycles, or 1,024 M-cycles. When the transfer finishes, bit 7 of SC clears and the serial interrupt is requested. With nothing plugged in, the input line floats high and the received byte is `0xFF`. If the external clock is selected and no partner exists, the transfer never completes.

```cpp
#pragma once

#include <string>

#include "core/interrupts.hpp"
#include "core/types.hpp"

namespace gb {

class Serial {
public:
    explicit Serial(Interrupts& interrupts) : interrupts_(interrupts) {}

    void tick() {
        if (!active_ || ++elapsed_ < 1024) return;
        active_ = false;
        data_ = 0xFF;
        control_ &= 0x7F;
        interrupts_.request(Interrupt::Serial);
    }

    u8 read(u16 addr) const { return addr == 0xFF01 ? data_ : (control_ | 0x7E); }

    void write(u16 addr, u8 value) {
        if (addr == 0xFF01) {
            data_ = value;
            return;
        }
        control_ = value & 0x81;
        if (control_ == 0x81) {
            active_ = true;
            elapsed_ = 0;
            output_.push_back(static_cast<char>(data_));
        }
    }

    const std::string& output() const { return output_; }

private:
    Interrupts& interrupts_;
    u8 data_ = 0;
    u8 control_ = 0;
    bool active_ = false;
    int elapsed_ = 0;
    std::string output_;
};

}
```

Writing SC with both bit 7 and bit 0 set starts a transfer. The outgoing byte is appended to `output_` at that moment, which is all a test runner needs: after the ROM has run, `output()` holds everything it printed.

`tick` counts M-cycles while a transfer is active. After 1,024 it stores `0xFF` as the received byte, clears the start bit and requests the interrupt. Getting this timing and interrupt right matters even with no cable, because some games probe for a link partner at start-up and wait for the transfer to finish.

The six unused bits of SC read as ones.

## First Milestone: Running CPU Tests

You now have enough to execute real programs, and you should, before writing a single line of video code. Two components are still missing, and the bus refers to both, so give it placeholders.

A stand-in for the video chip, saved for now as `src/core/ppu.hpp`:

```cpp
#pragma once

#include <array>
#include <span>

#include "core/interrupts.hpp"
#include "core/types.hpp"

namespace gb {

class Ppu {
public:
    static constexpr int kWidth = 160;
    static constexpr int kHeight = 144;

    explicit Ppu(Interrupts&) {}

    void tick() {}
    u8 read(u16 addr) const { return addr == 0xFF44 ? 0x90 : 0xFF; }
    void write(u16, u8) {}
    u8 read_vram(u16 addr) const { return vram_[addr - 0x8000]; }
    void write_vram(u16 addr, u8 value) { vram_[addr - 0x8000] = value; }
    u8 read_oam(u16) const { return 0xFF; }
    void write_oam(u16, u8) {}
    void write_oam_dma(int, u8) {}

    std::span<const u8> framebuffer() const { return framebuffer_; }
    bool take_frame_ready() { return false; }

private:
    std::array<u8, 0x2000> vram_{};
    std::array<u8, kWidth * kHeight> framebuffer_{};
};

}
```

And one for the audio chip, as `src/core/apu.hpp`:

```cpp
#pragma once

#include <vector>

#include "core/types.hpp"

namespace gb {

class Apu {
public:
    static constexpr int kSampleRate = 48000;

    void tick() {}
    u8 read(u16) const { return 0xFF; }
    void write(u16, u8) {}

    std::vector<float>& samples() { return samples_; }

private:
    std::vector<float> samples_;
};

}
```

The placeholders have the same public functions as the real classes and do nothing, with two exceptions. Video RAM is backed by real storage, because test programs copy their text font into it. And reading LY returns `0x90`, line 144, permanently: programs that wait for vertical blank by polling LY then proceed at once instead of hanging.

Two listings from later in the guide complete the milestone: the `GameBoy` class from the chapter on assembling the machine, and the `gbtest` runner from the chapter on testing. Type them in now; each is explained where it appears. List `bus.cpp`, `cartridge.cpp`, `cpu.cpp`, `gameboy.cpp` and `timer.cpp` in the library, keep the frontend and unit test options off, and build.

Then run the individual CPU test ROMs through `gbtest`. Each prints its name and a verdict through the serial port. This is the moment the project becomes real: a program written decades ago for different hardware is executing on a CPU you built, and telling you whether you built it correctly. Fix what it reports before moving on. Every later component depends on the CPU, and a CPU bug is far easier to find now than when it is hiding behind a blank screen.

Replace each placeholder with the real class when you reach its chapter. After the PPU chapter, the frontend can show a picture with the audio placeholder still in place.


## The PPU

The pixel processing unit turns bytes in video memory into the picture on the LCD. It is the most intricate component of the machine, and the one where a little understanding of the hardware saves the most debugging. This chapter first explains how Game Boy graphics work, then builds a renderer that draws one scanline at a time.

### A Screen Made of Tiles

The Game Boy has no frame buffer. A 160 × 144 image at two bits per pixel would need 5,760 bytes, most of the 8 KiB of video RAM, and the CPU is far too slow to repaint that many bytes each frame. Instead, the picture is assembled from **tiles**: 8 × 8 pixel patterns that are defined once and reused all over the screen.

Three layers are composed out of tiles:

| Layer | Size | Purpose |
|---|---|---|
| Background | 256 × 256 pixels, a 32 × 32 grid of tiles | The scrolling playfield |
| Window | Up to the full screen, anchored to its top-left corner | Status bars, dialogue boxes, menus |
| Sprites (objects) | 40 movable 8 × 8 or 8 × 16 pieces | Characters, projectiles, cursors |

The PPU generates pixels on the fly, scanline by scanline, at the moment the LCD needs them. For every pixel it works out which tile of which layer is visible there and what colour that tile has at that position.

### Tiles and the Two-Bits-Per-Pixel Format

Each pixel of a tile is a **colour index** from 0 to 3. A tile row of eight pixels therefore needs 16 bits, and the format stores them as two bytes: the first byte holds the low bit of every pixel, the second holds the high bit. Bit 7 is the leftmost pixel.

Decode one row by stacking the two bytes:

```text
   second byte (high bits)   0x7E  =  0 1 1 1 1 1 1 0
   first byte  (low bits)    0x3C  =  0 0 1 1 1 1 0 0
                                      ---------------
   colour index per pixel             0 2 3 3 3 3 2 0
```

Each column is read top to bottom as a two-bit number. A full tile is eight such rows, 16 bytes in total.

### Video RAM Layout

| Range | Contents |
|---|---|
| `0x8000`–`0x87FF` | Tile data block 0: 128 tiles |
| `0x8800`–`0x8FFF` | Tile data block 1: 128 tiles |
| `0x9000`–`0x97FF` | Tile data block 2: 128 tiles |
| `0x9800`–`0x9BFF` | Tile map 0: 32 × 32 tile numbers |
| `0x9C00`–`0x9FFF` | Tile map 1: 32 × 32 tile numbers |

A tile map is a grid of one-byte tile numbers. A byte can name 256 tiles, but there are 384 in memory, so the PPU supports two ways to turn a number into an address.

| LCDC bit 4 | Tile number is | Tile N is found at | Blocks used |
|---|---|---|---|
| 1 | unsigned, 0 to 255 | `0x8000 + N × 16` | 0 and 1 |
| 0 | signed, -128 to 127 | `0x9000 + N × 16` | 2 and 1 |

Sprites always use the first method. The arrangement lets sprites and the background each have 128 tiles of their own, in blocks 0 and 2, and share the 128 tiles of block 1.

### The Background and Scrolling

The background is a 256 × 256 pixel plane, of which the screen shows a 160 × 144 window. The registers SCX and SCY give the position of the screen's top-left corner on that plane. When the visible area runs off an edge, it wraps around to the opposite side.

```text
        0                              255
      0 +--------------------------------+
        |                                |
        |      (SCX, SCY)                |
        |          +---------------+     |
        |          |               |     |
        |          |    screen     |     |
        |          |   160 x 144   |     |
        |          +---------------+     |
        |                                |
    255 +--------------------------------+
           background plane, wraps at the edges
```

Wrapping is what makes endless scrolling possible. As the screen moves right, the game rewrites the column of tiles that is about to come into view, just beyond the visible edge.

For a screen pixel at (x, y), the background position is ((x + SCX) mod 256, (y + SCY) mod 256). Dividing by 8 gives the tile's column and row in the map; the remainder gives the pixel within the tile.

### The Window

The window is a second tile layer that does not scroll. It is drawn on top of the background starting at screen position (WX - 7, WY) and covers everything to the right of and below that point. It has its own tile map selection but shares tile data with the background.

Two behaviours are easy to get wrong.

The window has its own **line counter**. The row of the window drawn on a scanline is not `LY - WY`; it is the number of scanlines on which the window has been drawn so far this frame. If a game hides the window for a few lines and shows it again, drawing resumes with the next window row, with no gap.

The vertical start is **latched**. At the beginning of each scanline the PPU compares LY with WY. Once they have matched, the window is considered started for the rest of the frame, even if WY changes.

### Sprites

Sprites are described by **object attribute memory**, a table of 40 entries of four bytes each at `0xFE00`.

| Byte | Meaning |
|---|---|
| 0 | Y position plus 16 |
| 1 | X position plus 8 |
| 2 | Tile number |
| 3 | Attributes |

| Attribute bit | Meaning |
|---|---|
| 7 | Priority: when 1, background colours 1–3 are drawn over the sprite |
| 6 | Flip vertically |
| 5 | Flip horizontally |
| 4 | Palette: 0 selects OBP0, 1 selects OBP1 |
| 3–0 | Used only on the Game Boy Color |

The position offsets let a sprite slide smoothly off the top and left edges: a sprite with Y = 16 and X = 8 sits exactly in the top-left corner, and smaller values push it partly or fully off-screen. Colour index 0 is transparent in sprites.

With LCDC bit 2 set, all sprites are 8 × 16: two tiles stacked vertically. Bit 0 of the tile number is ignored, so the top half is the even tile and the bottom half the odd tile that follows it.

The hardware can only draw **ten sprites per scanline**. At the start of each line it scans the table from entry 0 to 39 and keeps the first ten whose vertical range covers the line. The horizontal position plays no part in this selection, so a sprite hidden off the side of the screen still uses up a slot.

When sprites overlap, the one with the smaller X coordinate is drawn on top; if they have the same X, the one that comes first in the table wins. The priority bit is then applied to the winning sprite only. If the winner is marked "behind background" and the background pixel is not colour 0, the background shows, even if a lower-ranked sprite without that flag lies underneath.

### Palettes

Colour indices are not shades. A palette register maps each index to one of four shades, where 0 is the lightest and 3 the darkest.

```text
   BGP = 0xE4 = 11 10 01 00
                |  |  |  +-- index 0 -> shade 0
                |  |  +----- index 1 -> shade 1
                |  +-------- index 2 -> shade 2
                +----------- index 3 -> shade 3
```

BGP serves the background and window. OBP0 and OBP1 serve sprites; their lowest two bits are unused because index 0 is transparent. Rewriting a palette register changes the whole screen instantly, which is how games fade in and out and flash on impact.

### LCD Control

LCDC, at `0xFF40`, is the master configuration register.

| Bit | Function | When 0 | When 1 |
|---|---|---|---|
| 7 | LCD and PPU | Off | On |
| 6 | Window tile map | `0x9800` | `0x9C00` |
| 5 | Window | Hidden | Shown |
| 4 | Background and window tile data | Signed, `0x8800` base | Unsigned, `0x8000` base |
| 3 | Background tile map | `0x9800` | `0x9C00` |
| 2 | Sprite size | 8 × 8 | 8 × 16 |
| 1 | Sprites | Hidden | Shown |
| 0 | Background and window | Blank (white) | Shown |

Turning the LCD off stops the PPU entirely: LY returns to zero, the screen goes blank, and video memory becomes freely accessible. Games turn it off to load a lot of graphics at once. When it is turned back on, the PPU starts again from the top of the frame.

### Frame Timing and Modes

The PPU's unit of time is the **dot**, one T-cycle. A scanline lasts 456 dots, and a frame is 154 scanlines: 144 visible ones followed by 10 lines of vertical blanking.

```text
   dot      0        80                  252                     456
            +--------+--------------------+-----------------------+
  line 0    | mode 2 |       mode 3       |        mode 0         |
    ...     |  OAM   |      drawing       |   horizontal blank    |
  line 143  |  scan  |  (172 dots or more)|                       |
            +--------+--------------------+-----------------------+
  line 144  |                                                     |
    ...     |                 mode 1: vertical blank              |
  line 153  |                                                     |
            +-----------------------------------------------------+
```

| Mode | Name | Length | What the PPU does | CPU access |
|---|---|---|---|---|
| 2 | OAM scan | 80 dots | Selects the sprites for this line | Sprite table blocked |
| 3 | Drawing | 172 to 289 dots | Sends pixels to the LCD | Sprite table and video RAM blocked |
| 0 | Horizontal blank | The rest of the 456 | Idle | Everything accessible |
| 1 | Vertical blank | 10 full lines | Idle | Everything accessible |

"Blocked" means reads return `0xFF` and writes are ignored, because the PPU is using that memory. This is why games wait for a blanking period before changing graphics, and why vertical blank, about 1.1 milliseconds of unrestricted access, is when most updates happen.

The length of mode 3 varies. Each sprite on the line, a fine horizontal scroll and the start of the window all stretch it, and horizontal blank shrinks to compensate. The scanline renderer in this chapter uses the minimum, 172 dots, for every line.

### STAT and Line Compare

| Address | Name | Function |
|---|---|---|
| `0xFF41` | STAT | Status and interrupt selection |
| `0xFF44` | LY | Current scanline, 0 to 153. Read-only. |
| `0xFF45` | LYC | Line compare value |

| STAT bit | Meaning | Access |
|---|---|---|
| 6 | Request an interrupt when LY equals LYC | Read/write |
| 5 | Request an interrupt in mode 2 | Read/write |
| 4 | Request an interrupt in mode 1 | Read/write |
| 3 | Request an interrupt in mode 0 | Read/write |
| 2 | Set while LY equals LYC | Read-only |
| 1–0 | Current mode | Read-only |

The line compare feature is how games split the screen. To keep a status bar fixed while the playfield scrolls, a game sets LYC to the line where the bar begins and, in the interrupt handler, changes the scroll registers. Effects done this way, by changing registers at chosen scanlines, are called raster effects.

The four interrupt conditions do not request interrupts independently. They are ORed into a single internal signal, the **STAT line**, and an interrupt is requested only when that line rises from 0 to 1. If one enabled condition becomes true while another is still true, the line was already high and nothing happens. This is known as STAT blocking, and games depend on it.

### The Ppu Class

```cpp
#pragma once

#include <array>
#include <span>
#include <utility>

#include "core/interrupts.hpp"
#include "core/types.hpp"

namespace gb {

class Ppu {
public:
    static constexpr int kWidth = 160;
    static constexpr int kHeight = 144;

    explicit Ppu(Interrupts& interrupts) : interrupts_(interrupts) {}

    void tick();

    u8 read(u16 addr) const;
    void write(u16 addr, u8 value);
    u8 read_vram(u16 addr) const;
    void write_vram(u16 addr, u8 value);
    u8 read_oam(u16 addr) const;
    void write_oam(u16 addr, u8 value);
    void write_oam_dma(int index, u8 value) { oam_[index] = value; }

    std::span<const u8> framebuffer() const { return framebuffer_; }
    bool take_frame_ready() { return std::exchange(frame_ready_, false); }

private:
    enum class Mode : u8 { HBlank = 0, VBlank = 1, OamScan = 2, Drawing = 3 };

    bool lcd_on() const { return lcdc_ & 0x80; }
    void start_line();
    void update_stat_line();
    void render_scanline();
    void render_background(std::span<u8, kWidth> indices);
    void render_sprites(std::span<const u8, kWidth> indices);
    u8 tile_pixel(int tile_addr, int x, int y) const;

    Interrupts& interrupts_;
    std::array<u8, 0x2000> vram_{};
    std::array<u8, 0xA0> oam_{};
    std::array<u8, kWidth * kHeight> framebuffer_{};

    u8 lcdc_ = 0;
    u8 stat_ = 0;
    u8 scy_ = 0;
    u8 scx_ = 0;
    u8 ly_ = 0;
    u8 lyc_ = 0;
    u8 bgp_ = 0;
    u8 obp0_ = 0;
    u8 obp1_ = 0;
    u8 wy_ = 0;
    u8 wx_ = 0;

    Mode mode_ = Mode::HBlank;
    int dot_ = 0;
    int window_line_ = 0;
    bool window_triggered_ = false;
    bool stat_line_ = false;
    bool frame_ready_ = false;
};

}
```

The frame buffer stores one byte per pixel holding a shade from 0 to 3. Converting shades to actual colours is a presentation decision and belongs to the frontend.

`take_frame_ready` returns whether a frame was completed since the last call and clears the flag in one step using `std::exchange`.

The private state is the eleven registers, the current mode, the dot position within the scanline, the window line counter and its latch, the previous level of the STAT line and the frame flag.

### The State Machine

```cpp
#include "core/ppu.hpp"

#include <algorithm>

namespace gb {

void Ppu::tick() {
    if (!lcd_on()) return;

    ++dot_;
    switch (mode_) {
    case Mode::OamScan:
        if (dot_ == 80) mode_ = Mode::Drawing;
        break;
    case Mode::Drawing:
        if (dot_ == 252) {
            render_scanline();
            mode_ = Mode::HBlank;
        }
        break;
    case Mode::HBlank:
        if (dot_ == 456) {
            dot_ = 0;
            ++ly_;
            if (ly_ == kHeight) {
                mode_ = Mode::VBlank;
                frame_ready_ = true;
                interrupts_.request(Interrupt::VBlank);
            } else {
                start_line();
            }
        }
        break;
    case Mode::VBlank:
        if (dot_ == 456) {
            dot_ = 0;
            ++ly_;
            if (ly_ == 154) {
                ly_ = 0;
                window_line_ = 0;
                window_triggered_ = false;
                start_line();
            }
        }
        break;
    }
    update_stat_line();
}

void Ppu::start_line() {
    mode_ = Mode::OamScan;
    if (ly_ == wy_) window_triggered_ = true;
}
```

Each call advances one dot. When the LCD is off, nothing moves.

The `switch` is the timing diagram in code. OAM scan ends at dot 80. Drawing ends at dot 252, at which point the whole scanline is rendered in one go. Horizontal blank ends at dot 456: the line counter advances and either the next visible line begins or, after line 143, vertical blank starts. Entering vertical blank marks the frame as complete and requests the VBlank interrupt. Vertical blank counts ten more lines and then wraps to line 0, resetting the window state for the new frame.

`start_line` enters OAM scan and performs the window's vertical comparison.

```cpp
void Ppu::update_stat_line() {
    const bool line = ((stat_ & 0x40) && ly_ == lyc_) ||
                      ((stat_ & 0x20) && mode_ == Mode::OamScan) ||
                      ((stat_ & 0x10) && mode_ == Mode::VBlank) ||
                      ((stat_ & 0x08) && mode_ == Mode::HBlank);
    if (line && !stat_line_) interrupts_.request(Interrupt::Stat);
    stat_line_ = line;
}
```

The STAT line is recomputed after every dot and after every relevant register write. An interrupt is requested only on a rising edge. This is the same edge-detection pattern as the timer, with the opposite polarity.

### Reading and Writing PPU Registers

```cpp
u8 Ppu::read(u16 addr) const {
    switch (addr) {
    case 0xFF40: return lcdc_;
    case 0xFF41:
        return 0x80 | stat_ | (ly_ == lyc_ ? 0x04 : 0x00) | static_cast<u8>(mode_);
    case 0xFF42: return scy_;
    case 0xFF43: return scx_;
    case 0xFF44: return ly_;
    case 0xFF45: return lyc_;
    case 0xFF47: return bgp_;
    case 0xFF48: return obp0_;
    case 0xFF49: return obp1_;
    case 0xFF4A: return wy_;
    case 0xFF4B: return wx_;
    default: return 0xFF;
    }
}
```

Reading STAT assembles the value from its parts: bit 7 always set, the four stored enable bits, the live comparison result and the current mode.

```cpp
void Ppu::write(u16 addr, u8 value) {
    switch (addr) {
    case 0xFF40: {
        const bool was_on = lcd_on();
        lcdc_ = value;
        if (was_on && !lcd_on()) {
            ly_ = 0;
            dot_ = 0;
            mode_ = Mode::HBlank;
            stat_line_ = false;
            window_line_ = 0;
            window_triggered_ = false;
            framebuffer_.fill(0);
        } else if (!was_on && lcd_on()) {
            start_line();
            update_stat_line();
        }
        break;
    }
    case 0xFF41:
        stat_ = value & 0x78;
        if (lcd_on()) update_stat_line();
        break;
    case 0xFF42: scy_ = value; break;
    case 0xFF43: scx_ = value; break;
    case 0xFF45:
        lyc_ = value;
        if (lcd_on()) update_stat_line();
        break;
    case 0xFF47: bgp_ = value; break;
    case 0xFF48: obp0_ = value; break;
    case 0xFF49: obp1_ = value; break;
    case 0xFF4A: wy_ = value; break;
    case 0xFF4B: wx_ = value; break;
    }
}
```

LCDC needs care when bit 7 changes. Switching the LCD off resets the position to the top of the frame, puts the mode bits at zero, clears the window state and blanks the frame buffer. Switching it on starts line 0.

Only bits 6 to 3 of STAT are writable. Writing STAT or LYC can change the STAT line, so it is re-evaluated at once. LY is read-only, so there is no case for it.

### Memory Access Rules

```cpp
u8 Ppu::read_vram(u16 addr) const {
    if (lcd_on() && mode_ == Mode::Drawing) return 0xFF;
    return vram_[addr - 0x8000];
}

void Ppu::write_vram(u16 addr, u8 value) {
    if (lcd_on() && mode_ == Mode::Drawing) return;
    vram_[addr - 0x8000] = value;
}

u8 Ppu::read_oam(u16 addr) const {
    if (lcd_on() && (mode_ == Mode::OamScan || mode_ == Mode::Drawing)) return 0xFF;
    return oam_[addr - 0xFE00];
}

void Ppu::write_oam(u16 addr, u8 value) {
    if (lcd_on() && (mode_ == Mode::OamScan || mode_ == Mode::Drawing)) return;
    oam_[addr - 0xFE00] = value;
}
```

These four functions enforce the access table: video RAM is unreachable during drawing, and the sprite table during OAM scan and drawing. With the LCD off there are no restrictions.

Because this renderer always uses the shortest possible drawing period, it never blocks an access that hardware would allow. It may allow a few that hardware would block, which no correct game relies on.

### Rendering a Scanline

```cpp
void Ppu::render_scanline() {
    std::array<u8, kWidth> indices{};
    std::fill_n(framebuffer_.begin() + ly_ * kWidth, kWidth, u8{0});

    if (lcdc_ & 0x01) render_background(indices);
    if (lcdc_ & 0x02) render_sprites(indices);
}
```

The line is first cleared to shade 0. If the background is enabled it is drawn, and it records the colour index of every pixel in `indices`, which the sprite pass needs for priority decisions. If the background is disabled the indices stay zero, so sprites are never hidden behind it.

```cpp
u8 Ppu::tile_pixel(int tile_addr, int x, int y) const {
    const u8 low = vram_[tile_addr + y * 2];
    const u8 high = vram_[tile_addr + y * 2 + 1];
    const int shift = 7 - x;
    return static_cast<u8>((((high >> shift) & 1) << 1) | ((low >> shift) & 1));
}
```

This is the two-bits-per-pixel decoder from earlier. `tile_addr` is an offset into video RAM, each row is two bytes, and pixel `x` counts from the left, so it lives in bit `7 - x`.

### Drawing the Background and Window

```cpp
void Ppu::render_background(std::span<u8, kWidth> indices) {
    const bool window_visible = (lcdc_ & 0x20) && window_triggered_ && wx_ <= 166;
    const int window_left = wx_ - 7;

    for (int x = 0; x < kWidth; ++x) {
        const bool in_window = window_visible && x >= window_left;
        const int map_x = in_window ? x - window_left : (x + scx_) & 0xFF;
        const int map_y = in_window ? window_line_ : (ly_ + scy_) & 0xFF;
        const bool high_map = lcdc_ & (in_window ? 0x40 : 0x08);

        const int map_addr = (high_map ? 0x1C00 : 0x1800) + (map_y / 8) * 32 + map_x / 8;
        const u8 tile = vram_[map_addr];
        const int tile_addr = (lcdc_ & 0x10) ? tile * 16 : 0x1000 + static_cast<i8>(tile) * 16;

        const u8 index = tile_pixel(tile_addr, map_x % 8, map_y % 8);
        indices[x] = index;
        framebuffer_[ly_ * kWidth + x] = (bgp_ >> (index * 2)) & 0x03;
    }

    if (window_visible) ++window_line_;
}
```

For each of the 160 pixels the function decides whether the pixel belongs to the window or the background, and derives map coordinates accordingly.

The window covers a pixel when it is enabled, its vertical start has been latched, and the pixel is at or beyond its left edge. Window coordinates count from the window's own origin and use the window line counter. Background coordinates add the scroll registers and wrap with `& 0xFF`.

From there the two layers share a path. The tile map base is `0x1800` or `0x1C00` as an offset into video RAM, the map is 32 tiles wide, and the tile number is fetched. The tile data address uses either the unsigned scheme or the signed one, where the cast to `i8` reinterprets tile numbers 128 to 255 as negative offsets from `0x1000`.

The pixel's colour index is stored for the sprite pass and translated through BGP into a shade.

After the loop, the window line counter advances only if the window was visible on this line.

Fetching the tile for every pixel is wasteful, since eight adjacent pixels share a tile. It is also short and easy to verify, and at 23,040 pixels per frame the cost is negligible. A later chapter discusses faster and more accurate designs.

### Drawing Sprites

```cpp
void Ppu::render_sprites(std::span<const u8, kWidth> indices) {
    const int height = (lcdc_ & 0x04) ? 16 : 8;

    std::array<int, 10> visible{};
    int count = 0;
    for (int i = 0; i < 40 && count < 10; ++i) {
        const int top = oam_[i * 4] - 16;
        if (ly_ >= top && ly_ < top + height) visible[count++] = i;
    }

    std::stable_sort(visible.begin(), visible.begin() + count,
                     [this](int a, int b) { return oam_[a * 4 + 1] < oam_[b * 4 + 1]; });

    std::array<bool, kWidth> claimed{};
    for (int n = 0; n < count; ++n) {
        const int base = visible[n] * 4;
        const int top = oam_[base] - 16;
        const int left = oam_[base + 1] - 8;
        const u8 flags = oam_[base + 3];
        const u8 tile = height == 16 ? (oam_[base + 2] & 0xFE) : oam_[base + 2];
        const u8 palette = (flags & 0x10) ? obp1_ : obp0_;

        int row = ly_ - top;
        if (flags & 0x40) row = height - 1 - row;

        for (int column = 0; column < 8; ++column) {
            const int x = left + column;
            if (x < 0 || x >= kWidth || claimed[x]) continue;

            const u8 index = tile_pixel(tile * 16, (flags & 0x20) ? 7 - column : column, row);
            if (index == 0) continue;

            claimed[x] = true;
            if ((flags & 0x80) && indices[x] != 0) continue;
            framebuffer_[ly_ * kWidth + x] = (palette >> (index * 2)) & 0x03;
        }
    }
}
```

The first loop is OAM scan: walk the 40 entries in order and collect up to ten whose vertical extent includes the current line.

The stable sort orders those sprites by X coordinate. Stability keeps sprites with equal X in table order, which gives exactly the hardware's priority rule. The lambda captures `this` so it can read the sprite table.

The drawing loop then visits sprites from highest priority to lowest. For each, it works out which row of the sprite falls on this scanline, applying vertical flip, and walks its eight columns, applying horizontal flip. In 8 × 16 mode the low bit of the tile number is cleared, and rows 8 to 15 naturally spill into the following tile because tiles are contiguous in memory.

The `claimed` array implements the overlap rule. The first sprite to produce a non-transparent pixel at a position owns that position, and later sprites skip it. Ownership is recorded before the background priority test, so a high-priority sprite that is hidden behind the background still prevents lower-priority sprites from showing through.

That completes the renderer and the file.

### What This Renderer Cannot Do

A scanline renderer draws each line in a single instant, using whatever the registers hold at that moment. It handles every effect that changes registers between lines, which covers status bars, parallax strips and wavy distortions.

It cannot show changes made during the drawing period itself. A handful of games and many demos rewrite scroll or palette registers partway across a line, and reproducing those requires emulating the PPU's internal pixel pipeline dot by dot. That design, the pixel FIFO, is covered in the accuracy chapter. Build the scanline renderer first: it is the right tool for learning the PPU, and everything you learn carries over.


## The APU

The audio processing unit is where many emulator projects stall. It has the most registers, the most obscure behaviours and, unlike graphics, you cannot pause a sound and look at it. The way through is to see that the APU is built from a handful of small, independent mechanisms, each of which is a counter. Understand each counter, wire them together, and sound comes out.

### Sound in Numbers

Sound is a rapid variation in air pressure. A speaker creates it by moving back and forth in step with a voltage. Three properties of that back-and-forth motion matter to the ear:

| Property | Heard as |
|---|---|
| Frequency: cycles per second, in hertz | Pitch |
| Amplitude: how far it swings | Loudness |
| Shape of one cycle | Timbre, the character of the sound |

A computer represents sound as a list of **samples**: numbers giving the speaker position at evenly spaced instants. The number of samples per second is the **sample rate**; 48,000 Hz is standard. A sampled signal can represent frequencies up to half its sample rate. Content above that limit does not disappear when sampled carelessly: it folds back into the audible range as harsh, unrelated tones, an artefact called **aliasing**.

The Game Boy does not play recordings. It synthesises four simple waveforms in real time, and games make music by switching their pitch and volume on and off many times per second.

| Channel | Waveform | Extras |
|---|---|---|
| 1 | Square wave with selectable duty cycle | Volume envelope, frequency sweep |
| 2 | Square wave with selectable duty cycle | Volume envelope |
| 3 | 32 programmable four-bit samples | Four coarse volume levels |
| 4 | Pseudo-random noise | Volume envelope |

```text
   channel 1 --> DAC --+
   channel 2 --> DAC --+--> panning --> master volume --> high-pass filter --> left
   channel 3 --> DAC --+    (NR51)        (NR50)                           --> right
   channel 4 --> DAC --+
```

### The Building Blocks

Every channel is assembled from the same parts.

**A frequency timer.** A down-counter decremented every T-cycle. When it reaches zero it reloads and advances the channel's waveform by one step. A shorter reload period means a higher pitch.

**A waveform generator.** For the square channels, a position in an eight-step duty pattern. For the wave channel, a position in the sample table. For noise, a shift register.

**A length counter.** An optional timer that silences the channel after a set duration, so a game can fire a short sound effect and forget about it.

**A volume envelope.** An automatic fade that raises or lowers the volume in steps. The wave channel has a fixed volume shift instead.

**A DAC.** A digital-to-analogue converter that turns the channel's value, 0 to 15, into a voltage.

The slower parts are driven by a shared clock called the **frame sequencer**, which ticks at 512 Hz and distributes pulses according to a fixed eight-step pattern.

| Step | Length counters | Sweep | Envelopes |
|---|---|---|---|
| 0 | clock | | |
| 1 | | | |
| 2 | clock | clock | |
| 3 | | | |
| 4 | clock | | |
| 5 | | | |
| 6 | clock | clock | |
| 7 | | | clock |

Length counters are therefore clocked at 256 Hz, the sweep at 128 Hz and the envelopes at 64 Hz.

### Sound Registers

Each channel has up to five registers, named NRxy where x is the channel and y the register.

| Address | Name | Bits (7 to 0) | Function |
|---|---|---|---|
| `0xFF10` | NR10 | `-PPP NSSS` | Channel 1 sweep: pace, negate, shift |
| `0xFF11` | NR11 | `DDLL LLLL` | Duty, length load |
| `0xFF12` | NR12 | `VVVV APPP` | Initial volume, envelope direction, pace |
| `0xFF13` | NR13 | `PPPP PPPP` | Period, low eight bits |
| `0xFF14` | NR14 | `TL-- -PPP` | Trigger, length enable, period high three bits |
| `0xFF16`–`0xFF19` | NR21–NR24 | | Channel 2: same layout as NR11–NR14 |
| `0xFF1A` | NR30 | `E--- ----` | Channel 3 DAC enable |
| `0xFF1B` | NR31 | `LLLL LLLL` | Length load |
| `0xFF1C` | NR32 | `-VV- ----` | Volume: 0 mute, 1 full, 2 half, 3 quarter |
| `0xFF1D` | NR33 | `PPPP PPPP` | Period, low eight bits |
| `0xFF1E` | NR34 | `TL-- -PPP` | Trigger, length enable, period high bits |
| `0xFF20` | NR41 | `--LL LLLL` | Channel 4 length load |
| `0xFF21` | NR42 | `VVVV APPP` | Envelope |
| `0xFF22` | NR43 | `SSSS WDDD` | Clock shift, register width, divisor code |
| `0xFF23` | NR44 | `TL-- ----` | Trigger, length enable |
| `0xFF24` | NR50 | `-LLL -RRR` | Master volume, left and right |
| `0xFF25` | NR51 | `4321 4321` | Panning: upper nibble routes channels to left, lower nibble to right |
| `0xFF26` | NR52 | `P--- 4321` | Power; read-only status bit per channel |
| `0xFF30`–`0xFF3F` | Wave RAM | | 32 samples, two per byte, high nibble first |

Many bits are write-only and read back as 1. Period and length values cannot be read at all.

Writing a 1 to the **trigger** bit starts, or restarts, a channel: it is switched on, its frequency timer and envelope are reloaded, and a length counter that has run out is refilled.

Writing 0 to the power bit of NR52 switches the whole unit off and clears every register. Games do this to save battery during silence.

### Length Counter and Envelope

```cpp
#pragma once

#include <array>
#include <vector>

#include "core/types.hpp"

namespace gb {

struct LengthCounter {
    int counter = 0;
    bool enabled = false;

    bool clock() { return enabled && counter > 0 && --counter == 0; }
};
```

The length counter counts down from a value loaded through the channel's length register. `clock` is called at 256 Hz and returns true at the moment the counter reaches zero, which tells the caller to switch the channel off. A disabled or already-expired counter does nothing.

Length registers hold "how much to skip", not "how long to play": writing L loads the counter with 64 - L, or 256 - L for the wave channel.

```cpp
struct Envelope {
    u8 reg = 0;
    u8 volume = 0;
    u8 timer = 0;

    bool dac_on() const { return (reg & 0xF8) != 0; }
    void trigger();
    void clock();
};
```

`reg` is the raw envelope register. Its top nibble is the starting volume, bit 3 the direction and the low three bits the pace: how many 64 Hz ticks pass between volume steps.

The DAC of an envelope channel is controlled by the same register. It is on when any of the upper five bits is set, which means "starting volume above zero, or direction upward". Turning the DAC off switches the channel off.

The source file opens with its constants.

```cpp
#include "core/apu.hpp"

#include <cmath>

namespace gb {
namespace {

constexpr int kCpuClock = 4194304;

constexpr std::array<std::array<u8, 8>, 4> kDuty{{
    {0, 0, 0, 0, 0, 0, 0, 1},
    {1, 0, 0, 0, 0, 0, 0, 1},
    {1, 0, 0, 0, 0, 1, 1, 1},
    {0, 1, 1, 1, 1, 1, 1, 0},
}};

constexpr std::array<int, 8> kNoiseDivisor{8, 16, 32, 48, 64, 80, 96, 112};

constexpr std::array<u8, 0x17> kReadMask{
    0x80, 0x3F, 0x00, 0xFF, 0xBF,
    0xFF, 0x3F, 0x00, 0xFF, 0xBF,
    0x7F, 0xFF, 0x9F, 0xFF, 0xBF,
    0xFF, 0xFF, 0x00, 0x00, 0xBF,
    0x00, 0x00, 0x70,
};

float dac(bool on, u8 level) {
    return on ? static_cast<float>(level) / 7.5f - 1.0f : 0.0f;
}
```

`kDuty` holds the four square wave patterns. Reading across a row, the fraction of ones is the duty cycle: 12.5%, 25%, 50% and 75%. The 25% and 75% patterns are inversions of each other and sound the same to the ear.

`kNoiseDivisor` maps the three-bit divisor code of the noise channel to a base period in T-cycles.

`kReadMask` has one entry per register from NR10 to NR52. ORing a register's stored value with its mask yields what a read returns, with unreadable bits forced to 1.

`dac` models the converter: digital 0 to 15 maps linearly onto -1 to +1, and a disabled DAC outputs zero. The anonymous namespace closes after this function.

```cpp
void Envelope::trigger() {
    volume = reg >> 4;
    timer = reg & 0x07;
}

void Envelope::clock() {
    const u8 pace = reg & 0x07;
    if (pace == 0) return;
    if (timer > 0) --timer;
    if (timer != 0) return;

    timer = pace;
    if ((reg & 0x08) && volume < 15) ++volume;
    if (!(reg & 0x08) && volume > 0) --volume;
}
```

A trigger copies the starting volume into the live volume and reloads the step timer. On each 64 Hz clock, a pace of zero means the envelope is off. Otherwise the timer counts down, and when it expires the volume moves one step in the configured direction, stopping at the limits of 0 and 15.

### The Square Channels

```cpp
struct SquareChannel {
    bool enabled = false;
    u8 duty = 0;
    u8 step = 0;
    u16 period = 0;
    int timer = 0;
    LengthCounter length;
    Envelope envelope;

    void tick(int cycles);
    void trigger();
    u8 output() const;
};
```

```cpp
void SquareChannel::tick(int cycles) {
    timer -= cycles;
    while (timer <= 0) {
        timer += (2048 - period) * 4;
        step = (step + 1) & 0x07;
    }
}

void SquareChannel::trigger() {
    enabled = envelope.dac_on();
    if (length.counter == 0) length.counter = 64;
    timer = (2048 - period) * 4;
    envelope.trigger();
}

u8 SquareChannel::output() const {
    return enabled && kDuty[duty][step] ? envelope.volume : 0;
}
```

`period` is the 11-bit value from the two period registers. The frequency timer's reload value is `(2048 - period) * 4` T-cycles, and each expiry advances the duty position. Eight positions make one cycle of the waveform, so the tone's frequency is

```text
   4194304 / (8 * 4 * (2048 - period))  =  131072 / (2048 - period)  Hz
```

A period value of 1750 gives 131072 / 298 ≈ 440 Hz, the A above middle C.

`tick` takes a number of T-cycles and uses a loop because a very short period can expire more than once in a single call.

`trigger` performs the restart sequence. The channel only switches on if its DAC is on. `output` yields the current envelope volume while the duty pattern is high and zero while it is low.

### The Wave Channel

```cpp
struct WaveChannel {
    bool enabled = false;
    bool dac_on = false;
    u8 volume = 0;
    u8 position = 0;
    u8 sample = 0;
    u16 period = 0;
    int timer = 0;
    LengthCounter length;
    std::array<u8, 16> ram{};

    void tick(int cycles);
    void trigger();
    u8 output() const;
};
```

```cpp
void WaveChannel::tick(int cycles) {
    timer -= cycles;
    while (timer <= 0) {
        timer += (2048 - period) * 2;
        position = (position + 1) & 0x1F;
        const u8 byte = ram[position / 2];
        sample = (position & 1) ? (byte & 0x0F) : (byte >> 4);
    }
}

void WaveChannel::trigger() {
    enabled = dac_on;
    if (length.counter == 0) length.counter = 256;
    timer = (2048 - period) * 2;
    position = 0;
}

u8 WaveChannel::output() const {
    if (!enabled || volume == 0) return 0;
    return sample >> (volume - 1);
}
```

The wave channel plays back the 32 four-bit samples in wave RAM, over and over. Its timer runs twice as fast as a square channel's, `(2048 - period) * 2` T-cycles per sample, and a cycle has 32 steps, so its frequency is 65536 / (2048 - period) Hz. Games use it for bass lines, smooth lead instruments and, by rewriting wave RAM rapidly, crude sample playback.

Each timer expiry advances the position and latches the corresponding nibble into `sample`: the high nibble of each byte plays first. The volume control is not an envelope but a right shift: code 1 plays the sample as is, code 2 halves it, code 3 quarters it and code 0 mutes it.

Triggering resets the position to zero but does not reload `sample`, so the first value heard after a trigger is the last one latched before it. That is a real hardware quirk.

### The Noise Channel

```cpp
struct NoiseChannel {
    bool enabled = false;
    u8 reg = 0;
    u16 lfsr = 0x7FFF;
    int timer = 0;
    LengthCounter length;
    Envelope envelope;

    void tick(int cycles);
    void trigger();
    u8 output() const;
};
```

```cpp
void NoiseChannel::tick(int cycles) {
    const int shift = reg >> 4;
    if (shift >= 14) return;

    timer -= cycles;
    while (timer <= 0) {
        timer += kNoiseDivisor[reg & 0x07] << shift;
        const u16 feedback = (lfsr ^ (lfsr >> 1)) & 1;
        lfsr = static_cast<u16>((lfsr >> 1) | (feedback << 14));
        if (reg & 0x08) lfsr = static_cast<u16>((lfsr & ~0x40) | (feedback << 6));
    }
}

void NoiseChannel::trigger() {
    enabled = envelope.dac_on();
    if (length.counter == 0) length.counter = 64;
    timer = kNoiseDivisor[reg & 0x07] << (reg >> 4);
    lfsr = 0x7FFF;
    envelope.trigger();
}

u8 NoiseChannel::output() const {
    return enabled && !(lfsr & 1) ? envelope.volume : 0;
}
```

Noise comes from a **linear-feedback shift register** (LFSR): a 15-bit register that shifts right on every timer expiry, feeding the XOR of its two lowest bits back into the top.

```text
        +---------------------------------------------+
        |                                             |
        v                                             |
   +----+----+----+--   --+----+----+----+           XOR
   | 14 | 13 | 12 |  ...  |  2 |  1 |  0 |            ^ ^
   +----+----+----+--   --+----+----+--+-+            | |
                                    |  +--------------+ |
                                    +-------------------+
```

The sequence of bits falling out of bit 0 looks random but repeats after 32,767 steps, which sounds like hiss. With the width bit set, the feedback is also copied into bit 6, shortening the cycle to 127 steps and producing a metallic, buzzing tone.

The timer period is the divisor shifted left by the clock shift value. Shift values of 14 and 15 stop the clock entirely on hardware, which the early return reproduces. Triggering resets the register to all ones. The output is the envelope volume whenever bit 0 is zero.

### The Apu Class

```cpp
class Apu {
public:
    static constexpr int kSampleRate = 48000;

    Apu();

    void tick();
    u8 read(u16 addr) const;
    void write(u16 addr, u8 value);

    std::vector<float>& samples() { return samples_; }

private:
    struct Stereo {
        float left = 0.0f;
        float right = 0.0f;
    };

    void set_power(bool on);
    void write_square(SquareChannel& channel, int reg, u8 value);
    void clock_frame_sequencer();
    void clock_sweep();
    void trigger_sweep();
    u16 sweep_target();
    Stereo mix() const;
    float high_pass(float input, float& capacitor) const;

    std::array<u8, 0x17> regs_{};
    SquareChannel ch1_;
    SquareChannel ch2_;
    WaveChannel ch3_;
    NoiseChannel ch4_;
    bool powered_ = false;

    int frame_counter_ = 0;
    int frame_step_ = 0;

    bool sweep_enabled_ = false;
    int sweep_timer_ = 0;
    u16 sweep_shadow_ = 0;

    int sample_clock_ = 0;
    int sum_count_ = 0;
    Stereo sum_;
    float capacitor_left_ = 0.0f;
    float capacitor_right_ = 0.0f;
    float charge_factor_;
    std::vector<float> samples_;
};
```

`regs_` stores the raw value written to each register from NR10 to NR52, for read-back and for the few fields used directly. The four channel objects follow, then the frame sequencer state, the sweep unit's state and the resampler's state.

`samples()` exposes the output buffer: interleaved stereo, left then right, as 32-bit floats between -1 and 1. The frontend drains it once per frame.

```cpp
Apu::Apu()
    : charge_factor_(std::pow(0.999958f, static_cast<float>(kCpuClock) / kSampleRate)) {}
```

The constructor computes the high-pass filter coefficient, explained with the filter below.

### The Frame Sequencer

```cpp
void Apu::clock_frame_sequencer() {
    if (frame_step_ % 2 == 0) {
        if (ch1_.length.clock()) ch1_.enabled = false;
        if (ch2_.length.clock()) ch2_.enabled = false;
        if (ch3_.length.clock()) ch3_.enabled = false;
        if (ch4_.length.clock()) ch4_.enabled = false;
    }
    if (frame_step_ == 2 || frame_step_ == 6) clock_sweep();
    if (frame_step_ == 7) {
        ch1_.envelope.clock();
        ch2_.envelope.clock();
        ch4_.envelope.clock();
    }
    frame_step_ = (frame_step_ + 1) & 0x07;
}
```

This is the step table from earlier in code. Even steps clock all four length counters; steps 2 and 6 clock the sweep; step 7 clocks the three envelopes. The wave channel has no envelope.

### Frequency Sweep

Channel 1 can slide its pitch automatically, the classic effect behind jump sounds and laser zaps. On each sweep clock the period is recalculated:

```text
   new period = period ± (period >> shift)
```

```cpp
u16 Apu::sweep_target() {
    const u16 delta = sweep_shadow_ >> (regs_[0] & 0x07);
    const int target = (regs_[0] & 0x08) ? sweep_shadow_ - delta : sweep_shadow_ + delta;
    if (target > 2047) ch1_.enabled = false;
    return static_cast<u16>(target);
}

void Apu::trigger_sweep() {
    const int pace = (regs_[0] >> 4) & 0x07;
    const int shift = regs_[0] & 0x07;
    sweep_shadow_ = ch1_.period;
    sweep_timer_ = pace ? pace : 8;
    sweep_enabled_ = pace != 0 || shift != 0;
    if (shift != 0) sweep_target();
}

void Apu::clock_sweep() {
    if (--sweep_timer_ > 0) return;

    const int pace = (regs_[0] >> 4) & 0x07;
    sweep_timer_ = pace ? pace : 8;
    if (!sweep_enabled_ || pace == 0) return;

    const u16 target = sweep_target();
    if (target <= 2047 && (regs_[0] & 0x07) != 0) {
        sweep_shadow_ = target;
        ch1_.period = target;
        sweep_target();
    }
}
```

The sweep unit works on a private copy of the period, the **shadow** register, taken when the channel is triggered.

`sweep_target` computes the next period from the shadow value. If the result exceeds 2047, the largest value an 11-bit period can hold, the channel is switched off. This overflow check is how upward sweeps end.

`trigger_sweep` copies the period into the shadow register and reloads the sweep timer. A pace of zero is treated as eight. If the shift is non-zero, an overflow check runs immediately.

`clock_sweep` runs at 128 Hz. When the timer expires and sweeping is active, it computes the target, and if that is valid and the shift is non-zero, stores it to both the shadow register and the channel's period. It then runs the calculation a second time purely for the overflow check, discarding the result. That second check is authentic and audible: it ends some sounds one step earlier than a naive implementation would.

### Mixing

```cpp
Apu::Stereo Apu::mix() const {
    const std::array<float, 4> channels{
        dac(ch1_.envelope.dac_on(), ch1_.output()),
        dac(ch2_.envelope.dac_on(), ch2_.output()),
        dac(ch3_.dac_on, ch3_.output()),
        dac(ch4_.envelope.dac_on(), ch4_.output()),
    };
    const u8 volume = regs_[0x14];
    const u8 panning = regs_[0x15];

    Stereo out;
    for (int i = 0; i < 4; ++i) {
        if (panning & (0x10 << i)) out.left += channels[i];
        if (panning & (0x01 << i)) out.right += channels[i];
    }
    out.left *= static_cast<float>(((volume >> 4) & 0x07) + 1) / 32.0f;
    out.right *= static_cast<float>((volume & 0x07) + 1) / 32.0f;
    return out;
}
```

Each channel's digital output passes through its DAC. NR51 has one bit per channel per side: bits 4 to 7 route channels 1 to 4 to the left output, bits 0 to 3 to the right. NR50 holds a three-bit volume for each side, where 0 means one eighth and 7 means full volume, hence the `+ 1`. Dividing by 32 normalises the result, since four channels at full master volume can sum to ±4 × 8.

```cpp
float Apu::high_pass(float input, float& capacitor) const {
    const float output = input - capacitor;
    capacitor = input - output * charge_factor_;
    return output;
}
```

An enabled DAC with a silent channel does not output zero; it sits at one end of its range. The real console removes that constant offset with a capacitor in series with the output, which blocks steady voltages and passes changing ones. This two-line function is the standard model of it. The capacitor's stored level drifts toward the input, and the output is the difference between them.

On hardware the capacitor leaks by a factor of 0.999958 per T-cycle. The emulator applies the filter once per output sample, so the constructor raises that factor to the power of the number of T-cycles per sample, about 87.

Without this filter, emulated audio has loud pops and a drifting baseline. With it, the pops become the soft clicks real hardware makes when a DAC switches on.

### Producing Samples

```cpp
void Apu::tick() {
    if (powered_) {
        ch1_.tick(4);
        ch2_.tick(4);
        ch3_.tick(4);
        ch4_.tick(4);

        frame_counter_ += 4;
        if (frame_counter_ == 8192) {
            frame_counter_ = 0;
            clock_frame_sequencer();
        }
    }

    const Stereo now = mix();
    sum_.left += now.left;
    sum_.right += now.right;
    ++sum_count_;

    sample_clock_ += kSampleRate * 4;
    if (sample_clock_ < kCpuClock) return;
    sample_clock_ -= kCpuClock;

    const float count = static_cast<float>(sum_count_);
    samples_.push_back(high_pass(sum_.left / count, capacitor_left_));
    samples_.push_back(high_pass(sum_.right / count, capacitor_right_));
    sum_ = {};
    sum_count_ = 0;
}
```

One call is one M-cycle. When powered, each channel advances by four T-cycles and the frame sequencer counter advances toward its 8,192 T-cycle period.

The rest of the function is the **resampler**, which converts the APU's native rate to the host's. The channels can change output more than a million times per second; the sound card wants 48,000 samples per second. That is one output sample for roughly every 87.4 T-cycles.

Picking the instantaneous output at each sample time would alias badly on high notes. Instead the function accumulates the mixed output on every M-cycle and, when a sample is due, emits the average of everything accumulated since the last one. Averaging over the window is a simple low-pass filter, called a box filter, and removes most of the aliasing at almost no cost.

The decision of when a sample is due uses integer arithmetic to avoid drift. `sample_clock_` gains 48,000 × 4 per M-cycle and a sample is emitted each time it reaches 4,194,304. Over one emulated second it gains exactly 48,000 × 4,194,304, so exactly 48,000 samples are produced, with the uneven spacing between 21 and 22 M-cycles handled automatically.

Each averaged sample passes through the high-pass filter and is appended to the buffer.

### Reading and Writing Sound Registers

```cpp
u8 Apu::read(u16 addr) const {
    if (addr >= 0xFF30) return ch3_.ram[addr - 0xFF30];
    if (addr > 0xFF26) return 0xFF;
    if (addr == 0xFF26) {
        return static_cast<u8>((powered_ ? 0x80 : 0x00) | 0x70 | (ch4_.enabled << 3) |
                               (ch3_.enabled << 2) | (ch2_.enabled << 1) | ch1_.enabled);
    }
    return regs_[addr - 0xFF10] | kReadMask[addr - 0xFF10];
}
```

Wave RAM reads directly. Addresses between NR52 and wave RAM are unused. NR52 is assembled from the power state and the four channel enable flags, with its unused bits set. Everything else is the stored value ORed with its mask.

```cpp
void Apu::write(u16 addr, u8 value) {
    if (addr >= 0xFF30) {
        ch3_.ram[addr - 0xFF30] = value;
        return;
    }
    if (addr == 0xFF26) {
        set_power(value & 0x80);
        return;
    }
    if (!powered_ || addr > 0xFF26) return;

    regs_[addr - 0xFF10] = value;
    switch (addr) {
    case 0xFF11: case 0xFF12: case 0xFF13: case 0xFF14:
        write_square(ch1_, addr - 0xFF10, value);
        if (addr == 0xFF14 && (value & 0x80)) trigger_sweep();
        break;
    case 0xFF16: case 0xFF17: case 0xFF18: case 0xFF19:
        write_square(ch2_, addr - 0xFF15, value);
        break;
    case 0xFF1A:
        ch3_.dac_on = value & 0x80;
        if (!ch3_.dac_on) ch3_.enabled = false;
        break;
    case 0xFF1B: ch3_.length.counter = 256 - value; break;
    case 0xFF1C: ch3_.volume = (value >> 5) & 0x03; break;
    case 0xFF1D: ch3_.period = static_cast<u16>((ch3_.period & 0x700) | value); break;
    case 0xFF1E:
        ch3_.period = static_cast<u16>((ch3_.period & 0x0FF) | ((value & 0x07) << 8));
        ch3_.length.enabled = value & 0x40;
        if (value & 0x80) ch3_.trigger();
        break;
    case 0xFF20: ch4_.length.counter = 64 - (value & 0x3F); break;
    case 0xFF21:
        ch4_.envelope.reg = value;
        if (!ch4_.envelope.dac_on()) ch4_.enabled = false;
        break;
    case 0xFF22: ch4_.reg = value; break;
    case 0xFF23:
        ch4_.length.enabled = value & 0x40;
        if (value & 0x80) ch4_.trigger();
        break;
    }
}

void Apu::write_square(SquareChannel& channel, int reg, u8 value) {
    switch (reg) {
    case 1:
        channel.duty = value >> 6;
        channel.length.counter = 64 - (value & 0x3F);
        break;
    case 2:
        channel.envelope.reg = value;
        if (!channel.envelope.dac_on()) channel.enabled = false;
        break;
    case 3:
        channel.period = static_cast<u16>((channel.period & 0x700) | value);
        break;
    case 4:
        channel.period = static_cast<u16>((channel.period & 0x0FF) | ((value & 0x07) << 8));
        channel.length.enabled = value & 0x40;
        if (value & 0x80) channel.trigger();
        break;
    }
}
```

Wave RAM and NR52 are always writable. Every other register ignores writes while the unit is powered off.

The raw value is stored, and then the registers with side effects are decoded. The two square channels share `write_square`, which receives the register number 1 to 4. Channel 1 additionally initialises the sweep unit when triggered. Registers NR10, NR50 and NR51 need no decoding because they are read from `regs_` where they are used.

Note the two places where the DAC is controlled: the envelope registers of channels 1, 2 and 4, and NR30 for channel 3. In each, switching the DAC off also switches the channel off.

```cpp
void Apu::set_power(bool on) {
    if (on == powered_) return;
    powered_ = on;
    frame_counter_ = 0;
    frame_step_ = 0;
    if (on) return;

    const auto wave_ram = ch3_.ram;
    regs_.fill(0);
    ch1_ = {};
    ch2_ = {};
    ch3_ = {};
    ch4_ = {};
    ch3_.ram = wave_ram;
    sweep_enabled_ = false;
}
```

Powering off resets every register and all channel state, with one exception: wave RAM survives, so it is saved and restored around the reset. Powering on restarts the frame sequencer from step 0.

### What Is Simplified

The APU above produces correct music and effects for the behaviours games normally rely on. Hardware has further quirks that the dedicated audio test ROMs probe, and a professional-grade core implements them:

- The frame sequencer is really clocked by a falling edge of bit 12 of the timer's system counter, so writing DIV can clock it early.
- Enabling a length counter during the first half of a frame sequencer period clocks it once immediately.
- Writing the envelope register while a channel plays alters the volume in peculiar ways that some music drivers exploit, known as "zombie mode".
- Triggering has small start-up delays, and the wave channel misbehaves on the original model if triggered while it is reading a sample.
- Reading wave RAM while channel 3 is playing returns the byte currently being played, and only at certain instants.
- Clearing the sweep's negate bit after a downward calculation switches the channel off.
- On the original model, length registers remain writable while the unit is powered off.

Resampling can also be improved. The box filter is good, not perfect. The standard upgrade is band-limited synthesis, where each change in output level is added to the sample stream as a precomputed, alias-free step. Libraries such as blip_buf implement it, and it is a satisfying thing to write yourself once the basics work.


## Assembling the Machine

Every component now exists. One small class owns them, starts them in the right state and runs them a frame at a time.

```cpp
#pragma once

#include <span>

#include "core/bus.hpp"
#include "core/cartridge.hpp"
#include "core/cpu.hpp"

namespace gb {

class GameBoy {
public:
    static constexpr u64 kCyclesPerFrame = 70224 / 4;

    explicit GameBoy(Cartridge cartridge, std::span<const u8> boot_rom = {});

    void run_frame();
    void step() { cpu_.step(); }

    Cartridge& cartridge() { return cartridge_; }
    Bus& bus() { return bus_; }
    Cpu& cpu() { return cpu_; }

private:
    void apply_post_boot_state();

    Cartridge cartridge_;
    Bus bus_;
    Cpu cpu_;
};

}
```

`GameBoy` takes its cartridge by value and moves it into a member, so the machine owns the ROM for its whole life. The three members are declared in dependency order: the bus refers to the cartridge and the CPU refers to the bus, and C++ constructs members in the order they are declared.

Because its members hold references to one another, a `GameBoy` can be neither copied nor moved. Create it once, where it will live. Code that needs to hand one around, such as a test helper, holds it through a `std::unique_ptr`.

```cpp
#include "core/gameboy.hpp"

#include <array>
#include <utility>

namespace gb {

GameBoy::GameBoy(Cartridge cartridge, std::span<const u8> boot_rom)
    : cartridge_(std::move(cartridge)), bus_(cartridge_), cpu_(bus_) {
    if (boot_rom.size() >= 0x100) {
        bus_.map_boot_rom(boot_rom);
    } else {
        apply_post_boot_state();
    }
}
```

If a boot ROM image of at least 256 bytes is supplied, it is mapped and the CPU starts from address zero with every register cleared, exactly like a console being switched on. Otherwise the machine is placed directly in the state the boot ROM would have left.

### The Post-Boot State

The boot ROM scrolls the logo, plays the start-up chime, verifies the header and jumps to `0x0100`. Skipping it is an example of high-level emulation: instead of running the program, reproduce its results.

| Item | Value after the boot ROM |
|---|---|
| AF | `0x01B0` |
| BC | `0x0013` |
| DE | `0x00D8` |
| HL | `0x014D` |
| SP | `0xFFFE` |
| PC | `0x0100` |
| System counter | `0xABCC`, so DIV reads `0xAB` |
| IF | VBlank requested |
| Sound | Powered on, all channels routed, full volume |
| BGP | `0xFC` |
| LCDC | `0x91`: LCD on, background on, unsigned tile data |

```cpp
void GameBoy::apply_post_boot_state() {
    cpu_.registers() = {.a = 0x01, .f = 0xB0, .b = 0x00, .c = 0x13, .d = 0x00,
                        .e = 0xD8, .h = 0x01, .l = 0x4D, .sp = 0xFFFE, .pc = 0x0100};
    bus_.timer().set_divider(0xABCC);
    bus_.interrupts().flags = 0x01;

    static constexpr std::array<std::pair<u16, u8>, 7> kWrites{{
        {0xFF26, 0x80}, {0xFF11, 0x80}, {0xFF12, 0xF3}, {0xFF25, 0xF3},
        {0xFF24, 0x77}, {0xFF47, 0xFC}, {0xFF40, 0x91},
    }};
    for (const auto& [addr, value] : kWrites) bus_.write(addr, value);
}
```

The CPU registers are assigned with designated initialisers, which name each field and must be listed in declaration order.

The hardware registers are set by performing ordinary bus writes, in the order the boot ROM performs them. This is tidier than giving every component a second set of initial values: each component has exactly one power-on state, and the difference between a cold start and a skipped boot is a list of seven writes. The audio unit must be powered on first, because it ignores other writes while off.

Some games read the initial value of register A to tell console models apart, so these values are not arbitrary.

### Running a Frame

```cpp
void GameBoy::run_frame() {
    const u64 deadline = bus_.cycles() + kCyclesPerFrame;
    while (bus_.cycles() < deadline) {
        cpu_.step();
        if (bus_.ppu().take_frame_ready()) break;
    }
}
```

The frontend's unit of work is one video frame. The loop steps the CPU until the PPU reports that it has finished the last visible line.

The deadline covers the case where the LCD is switched off. No frames complete then, yet the frontend still needs control back regularly to process input and keep audio flowing, so the loop also ends after one frame's worth of cycles.

## The Frontend

The frontend is the only part of the project that talks to the operating system. It uses SDL3, a cross-platform C library that provides windows, 2D rendering, keyboard and controller input, and audio output on every major desktop and mobile platform.

Its job is a loop that repeats sixty times a second:

1. Read input events and forward button changes to the joypad.
2. Run the core for one frame.
3. Convert the frame buffer to colours and present it.
4. Hand the frame's audio samples to the sound device.
5. Wait until it is time for the next frame.

### Managing C Resources Safely

```cpp
#include <SDL3/SDL.h>
#include <SDL3/SDL_main.h>

#include <array>
#include <chrono>
#include <cstdlib>
#include <filesystem>
#include <fstream>
#include <iostream>
#include <iterator>
#include <memory>
#include <optional>
#include <string>
#include <thread>
#include <vector>

#include "core/gameboy.hpp"

namespace {

struct SdlSession {
    bool ok = SDL_Init(SDL_INIT_VIDEO | SDL_INIT_AUDIO);
    ~SdlSession() { SDL_Quit(); }
};

struct SdlDeleter {
    void operator()(SDL_Window* window) const { SDL_DestroyWindow(window); }
    void operator()(SDL_Renderer* renderer) const { SDL_DestroyRenderer(renderer); }
    void operator()(SDL_Texture* texture) const { SDL_DestroyTexture(texture); }
    void operator()(SDL_AudioStream* stream) const { SDL_DestroyAudioStream(stream); }
};

template <typename T>
using SdlPtr = std::unique_ptr<T, SdlDeleter>;
```

SDL is a C library: resources are created by one function and must be released by another. Forgetting a release on some early-return path is the classic C bug, and RAII removes it.

`SdlSession` initialises the library in its constructor, through a default member initialiser, and shuts it down in its destructor.

`SdlDeleter` is a function object with one overload per resource type. `SdlPtr<T>` is a `unique_ptr` that uses it. Wrapping the pointer returned by `SDL_CreateWindow` in an `SdlPtr<SDL_Window>` guarantees that `SDL_DestroyWindow` runs when the wrapper goes out of scope.

Destruction happens in reverse order of declaration. Because the session object is declared first in `main`, it is destroyed last, after the window, renderer, texture and audio stream have been released.

### Colours, Keys and Files

```cpp
constexpr std::array<gb::u32, 4> kPalette{0x00E0F8D0, 0x0088C070, 0x00346856, 0x00081820};

std::optional<gb::Button> button_for(SDL_Scancode code) {
    switch (code) {
    case SDL_SCANCODE_RIGHT: return gb::Button::Right;
    case SDL_SCANCODE_LEFT: return gb::Button::Left;
    case SDL_SCANCODE_UP: return gb::Button::Up;
    case SDL_SCANCODE_DOWN: return gb::Button::Down;
    case SDL_SCANCODE_X: return gb::Button::A;
    case SDL_SCANCODE_Z: return gb::Button::B;
    case SDL_SCANCODE_BACKSPACE: return gb::Button::Select;
    case SDL_SCANCODE_RETURN: return gb::Button::Start;
    default: return std::nullopt;
    }
}

std::vector<gb::u8> read_file(const std::filesystem::path& path) {
    std::ifstream file(path, std::ios::binary);
    return {std::istreambuf_iterator<char>(file), std::istreambuf_iterator<char>()};
}
```

`kPalette` maps the four shades to 32-bit colours in `0x00RRGGBB` form. These particular values imitate the green tint of the original LCD. Replace them with `0xFFFFFF`, `0xAAAAAA`, `0x555555` and `0x000000` for neutral greys.

`button_for` translates a keyboard scancode into a button, returning an empty `optional` for keys that are not mapped. Scancodes identify physical key positions, so the layout stays the same on non-QWERTY keyboards.

| Key | Button |
|---|---|
| Arrow keys | Direction pad |
| X | A |
| Z | B |
| Enter | Start |
| Backspace | Select |
| Tab (hold) | Fast forward |
| Escape | Quit |

The anonymous namespace closes after `read_file`.

### Start-Up

```cpp
int main(int argc, char* argv[]) {
    if (argc < 2) {
        std::cerr << "usage: gbemu <rom.gb> [boot_rom.bin]\n";
        return EXIT_FAILURE;
    }

    const std::filesystem::path rom_path = argv[1];
    auto cartridge = gb::Cartridge::load(rom_path);
    if (!cartridge) {
        std::cerr << "error: " << cartridge.error() << '\n';
        return EXIT_FAILURE;
    }

    const std::string title = "gbemu - " + cartridge->header().title;
    const auto save_path = std::filesystem::path(rom_path).replace_extension(".sav");
    cartridge->load_ram(save_path);

    const std::vector<gb::u8> boot_rom = argc > 2 ? read_file(argv[2]) : std::vector<gb::u8>{};
    gb::GameBoy gameboy(std::move(*cartridge), boot_rom);
```

The ROM is loaded first, so that a bad path fails with a message before any window appears. The save file path is the ROM path with its extension replaced by `.sav`, and existing save data is loaded into the cartridge before the cartridge is moved into the machine. An optional second argument names a boot ROM image.

```cpp
    const SdlSession session;
    if (!session.ok) {
        std::cerr << "SDL_Init failed: " << SDL_GetError() << '\n';
        return EXIT_FAILURE;
    }

    constexpr int kScale = 4;
    const SdlPtr<SDL_Window> window(SDL_CreateWindow(
        title.c_str(), gb::Ppu::kWidth * kScale, gb::Ppu::kHeight * kScale, SDL_WINDOW_RESIZABLE));
    const SdlPtr<SDL_Renderer> renderer(SDL_CreateRenderer(window.get(), nullptr));
    const SdlPtr<SDL_Texture> texture(SDL_CreateTexture(
        renderer.get(), SDL_PIXELFORMAT_XRGB8888, SDL_TEXTUREACCESS_STREAMING,
        gb::Ppu::kWidth, gb::Ppu::kHeight));
    if (!window || !renderer || !texture) {
        std::cerr << "SDL video setup failed: " << SDL_GetError() << '\n';
        return EXIT_FAILURE;
    }
    SDL_SetTextureScaleMode(texture.get(), SDL_SCALEMODE_NEAREST);
    SDL_SetRenderLogicalPresentation(renderer.get(), gb::Ppu::kWidth, gb::Ppu::kHeight,
                                     SDL_LOGICAL_PRESENTATION_INTEGER_SCALE);

    const SDL_AudioSpec spec{SDL_AUDIO_F32, 2, gb::Apu::kSampleRate};
    const SdlPtr<SDL_AudioStream> audio(
        SDL_OpenAudioDeviceStream(SDL_AUDIO_DEVICE_DEFAULT_PLAYBACK, &spec, nullptr, nullptr));
    if (audio) SDL_ResumeAudioStreamDevice(audio.get());
```

Four objects are created.

The **window** starts at four times the native resolution and can be resized.

The **renderer** draws into the window using the GPU. Setting a logical presentation of 160 × 144 with integer scaling tells SDL to scale the image by the largest whole factor that fits and centre it, so every Game Boy pixel becomes a crisp square block.

The **texture** is a 160 × 144 image in video memory that is updated every frame. "Streaming" access declares that intent, and nearest-neighbour scaling keeps pixel edges sharp.

The **audio stream** is opened on the default playback device with the format the core produces: 32-bit float, two channels, 48 kHz. SDL converts to whatever the device actually wants. Devices open paused, so the stream is resumed. Audio is optional; if no device can be opened, the emulator runs silently.

### The Main Loop

```cpp
    using Clock = std::chrono::steady_clock;
    const auto frame_time = std::chrono::duration_cast<Clock::duration>(
        std::chrono::duration<double>(70224.0 / 4194304.0));
    constexpr int kMaxQueuedBytes = gb::Apu::kSampleRate / 10 * 2 * static_cast<int>(sizeof(float));

    std::array<gb::u32, gb::Ppu::kWidth * gb::Ppu::kHeight> pixels{};
    auto deadline = Clock::now();
    bool running = true;

    while (running) {
        SDL_Event event;
        while (SDL_PollEvent(&event)) {
            if (event.type == SDL_EVENT_QUIT) {
                running = false;
            } else if (event.type == SDL_EVENT_KEY_DOWN || event.type == SDL_EVENT_KEY_UP) {
                if (event.key.repeat) continue;
                if (event.key.scancode == SDL_SCANCODE_ESCAPE) running = false;
                if (const auto button = button_for(event.key.scancode)) {
                    gameboy.bus().joypad().set_button(*button, event.key.down);
                }
            }
        }
        const bool fast_forward = SDL_GetKeyboardState(nullptr)[SDL_SCANCODE_TAB];

        gameboy.run_frame();

        const auto frame = gameboy.bus().ppu().framebuffer();
        for (std::size_t i = 0; i < pixels.size(); ++i) pixels[i] = kPalette[frame[i]];
        SDL_UpdateTexture(texture.get(), nullptr, pixels.data(), gb::Ppu::kWidth * sizeof(gb::u32));
        SDL_RenderClear(renderer.get());
        SDL_RenderTexture(renderer.get(), texture.get(), nullptr, nullptr);
        SDL_RenderPresent(renderer.get());

        auto& samples = gameboy.bus().apu().samples();
        if (audio && !fast_forward && SDL_GetAudioStreamQueued(audio.get()) < kMaxQueuedBytes) {
            SDL_PutAudioStreamData(audio.get(), samples.data(),
                                   static_cast<int>(samples.size() * sizeof(float)));
        }
        samples.clear();

        deadline += frame_time;
        if (fast_forward || deadline < Clock::now()) {
            deadline = Clock::now();
        } else {
            std::this_thread::sleep_until(deadline);
        }
    }

    gameboy.cartridge().save_ram(save_path);
    return EXIT_SUCCESS;
}
```

**Events.** `SDL_PollEvent` drains the queue of pending events. Key repeats generated by the operating system are ignored, since the joypad cares only about transitions. The `down` field distinguishes press from release.

**Emulation.** One call to `run_frame`.

**Video.** Each shade in the frame buffer is looked up in the palette to fill a 32-bit pixel array, which is uploaded to the texture and drawn. The last argument of `SDL_UpdateTexture` is the pitch, the number of bytes per row.

**Audio.** The samples the core produced during this frame are pushed to the stream, and the buffer is cleared. Pushing data is simpler than SDL's alternative of a callback running on another thread: there is no shared state and therefore no locking.

**Pacing.** A Game Boy frame lasts 70224 / 4194304 seconds, about 16.74 milliseconds. The loop keeps an absolute deadline and advances it by exactly one frame each iteration, then sleeps until that deadline. Using absolute deadlines means small sleep inaccuracies do not accumulate. If the emulator falls behind, the deadline is reset to now instead of trying to catch up with a burst of frames.

On exit, the cartridge RAM is written to the save file.

### Keeping Audio and Video in Step

Three clocks are involved: the emulated machine, the host's timer and the sound card's sample clock. They never agree exactly. If the emulator produces samples slightly faster than the sound card consumes them, the queue grows and sound lags further and further behind the picture; if slightly slower, the queue runs dry and the audio crackles.

The loop above uses the simplest workable policy: pace by the host timer, and if more than a tenth of a second of audio is already queued, drop this frame's samples. It keeps latency bounded with an occasional tiny discontinuity.

Better policies exist, and choosing among them is a real engineering decision.

| Strategy | How it works | Trade-off |
|---|---|---|
| Timer pacing with a queue cap | Sleep to a frame deadline; discard audio when the queue is too long | Simple; rare audible glitches |
| Audio-driven pacing | Run the core only when the audio queue falls below a target | Perfect audio; video timing follows the sound card |
| Dynamic rate control | Nudge the resampling ratio by a fraction of a percent to hold the queue at a target level | Smooth audio and video; more code |
| Display sync | Present with vertical sync and resample audio to match the display's rate | Smoothest scrolling; requires rate control |

Note also that the Game Boy's 59.73 Hz does not match a 60 Hz monitor. Without variable refresh rate, a frame is occasionally shown twice. Most people never notice.

At this point you have a complete emulator. Configure with both options on, build, and run `gbemu path/to/rom.gb`.


## Testing and Debugging

An emulator is a program whose specification is a physical object. You cannot reason your way to correctness; you have to measure. The Game Boy community has built an extraordinary set of test programs for exactly this purpose, and using them systematically is what separates a toy from a trustworthy core.

### Test ROMs

A test ROM is a Game Boy program that exercises some behaviour, compares what it observed with what real hardware does, and reports the verdict.

| Suite | Author | What it checks | How it reports |
|---|---|---|---|
| `cpu_instrs` | Blargg | Results and flags of every instruction | Serial port and screen |
| `instr_timing` | Blargg | Length in cycles of every instruction | Serial port and screen |
| `mem_timing`, `mem_timing-2` | Blargg | The cycle in which each instruction reads and writes | Serial port or cartridge RAM, and screen |
| `halt_bug` | Blargg | The HALT bug | Screen |
| `dmg_sound` | Blargg | Audio register behaviour | Cartridge RAM and screen |
| `oam_bug` | Blargg | Sprite table corruption on the original model | Cartridge RAM and screen |
| Mooneye Test Suite | Gekkio | Cycle-exact timer, interrupt, PPU and mapper behaviour | CPU registers at a breakpoint opcode |
| `dmg-acid2` | Matt Currie | PPU rendering rules, in one image | Compare the screen with a reference picture |
| `cgb-acid2` | Matt Currie | The same for Game Boy Color rendering | Compare the screen with a reference picture |
| Mealybug Tearoom tests | Matt Currie | Mid-scanline PPU register changes | Compare the screen with reference pictures |
| SameSuite | Lior Halphon | Audio, DMA and other fine timing | CPU registers at a breakpoint opcode |
| SM83 SingleStepTests | community | Every opcode from thousands of random states | JSON files consumed by unit tests |

The repository `c-sp/gameboy-test-roms` on GitHub packages builds of nearly all of these in one download.

Three reporting conventions cover most of them:

- **Serial text.** Blargg's earlier ROMs print characters through the serial port, ending in `Passed` or `Failed`.
- **Cartridge RAM.** Blargg's later ROMs write a status byte at `0xA000` (`0x80` while running, `0x00` on success), the signature `DE B0 61` at the next three addresses and a text log after that.
- **Magic breakpoint.** Mooneye-style ROMs execute the opcode `LD B, B` when finished. On success the registers B, C, D, E, H and L hold the Fibonacci numbers 3, 5, 8, 13, 21 and 34. On failure they all hold `0x42`.

### A Bring-Up Order That Works

Do not start with a commercial game. Games fail in ways that tell you nothing. Climb this ladder instead.

1. **CPU only.** Before the PPU exists, the CPU, bus, cartridge and serial port are enough to run the individual `cpu_instrs` ROMs. Run them one at a time: `01-special`, `02-interrupts`, `03-op sp,hl`, `04-op r,imm`, `05-op rp`, `06-ld r,r`, `07-jr,jp,call,ret,rst`, `08-misc instrs`, `09-op r,r`, `10-bit ops`, `11-op a,(hl)`. Number 2 needs the timer.
2. **Timing.** `instr_timing`, then `mem_timing`. These validate the cycle-ticking design.
3. **Picture.** `dmg-acid2`. It draws a face, and every wrong feature points at a specific PPU rule: sprite priority, window behaviour, tile addressing, the ten-sprite limit.
4. **Simple games.** Tetris and Dr. Mario use no mapper and little trickery.
5. **Mapper games.** Anything on MBC1, MBC3 or MBC5, to exercise banking and saves.
6. **Precision.** `halt_bug`, the Mooneye acceptance tests for timer and interrupts, then `dmg_sound`.

The combined `cpu_instrs.gb` is an MBC1 cartridge, so it will not run until that mapper works, even though the individual ROMs do.

### A Headless Test Runner

Running tests by opening a window and squinting does not scale. `gbtest` runs a ROM with no window, watches for a verdict and sets its exit code accordingly, which lets a build system run the whole suite.

```cpp
#include <cstdlib>
#include <format>
#include <fstream>
#include <iostream>
#include <string>
#include <string_view>

#include "core/gameboy.hpp"

namespace {

std::string trace_line(gb::GameBoy& gameboy) {
    const gb::Registers& r = gameboy.cpu().registers();
    gb::Bus& bus = gameboy.bus();
    return std::format(
        "A:{:02X} F:{:02X} B:{:02X} C:{:02X} D:{:02X} E:{:02X} H:{:02X} L:{:02X} "
        "SP:{:04X} PC:{:04X} PCMEM:{:02X},{:02X},{:02X},{:02X}",
        r.a, r.f, r.b, r.c, r.d, r.e, r.h, r.l, r.sp, r.pc,
        bus.read(r.pc), bus.read(static_cast<gb::u16>(r.pc + 1)),
        bus.read(static_cast<gb::u16>(r.pc + 2)), bus.read(static_cast<gb::u16>(r.pc + 3)));
}
```

`trace_line` formats the CPU state before an instruction: every register, the program counter and the four bytes at PC. Because `Bus::read` has no side effects, peeking at memory here does not disturb the emulation.

```cpp
void write_screenshot(gb::GameBoy& gameboy, const std::string& path) {
    static constexpr char kShades[4] = {'\xFF', '\xAA', '\x55', '\x00'};
    std::ofstream file(path, std::ios::binary);
    file << "P5\n" << gb::Ppu::kWidth << ' ' << gb::Ppu::kHeight << "\n255\n";
    for (const gb::u8 shade : gameboy.bus().ppu().framebuffer()) file.put(kShades[shade]);
}
```

A screenshot is written as a binary PGM file, a trivially simple greyscale format: a short text header followed by one byte per pixel. Any image viewer or image library can open it, which makes automated picture comparison a few lines of script.

```cpp
enum class Verdict { Running, Passed, Failed };

Verdict check(gb::GameBoy& gameboy) {
    const std::string& serial = gameboy.bus().serial().output();
    if (serial.find("Passed") != std::string::npos) return Verdict::Passed;
    if (serial.find("Failed") != std::string::npos) return Verdict::Failed;

    const gb::Registers& r = gameboy.cpu().registers();
    if (gameboy.bus().read(r.pc) != 0x40) return Verdict::Running;
    if (r.b == 3 && r.c == 5 && r.d == 8 && r.e == 13 && r.h == 21 && r.l == 34) return Verdict::Passed;
    if (r.b == 0x42 && r.c == 0x42 && r.d == 0x42) return Verdict::Failed;
    return Verdict::Running;
}
```

`check` implements two of the reporting conventions. It searches the serial output for Blargg's verdict words, and it detects the Mooneye breakpoint by looking for opcode `0x40` at PC with the Fibonacci or failure pattern in the registers. The anonymous namespace closes after this function.

```cpp
int main(int argc, char* argv[]) {
    std::string rom_path;
    std::string screenshot_path;
    int seconds = 60;
    bool trace = false;

    for (int i = 1; i < argc; ++i) {
        const std::string_view arg = argv[i];
        if (arg == "--trace") {
            trace = true;
        } else if (arg == "--seconds" && i + 1 < argc) {
            seconds = std::atoi(argv[++i]);
        } else if (arg == "--screenshot" && i + 1 < argc) {
            screenshot_path = argv[++i];
        } else {
            rom_path = arg;
        }
    }
    if (rom_path.empty()) {
        std::cerr << "usage: gbtest <rom.gb> [--seconds N] [--trace] [--screenshot out.pgm]\n";
        return 2;
    }

    auto cartridge = gb::Cartridge::load(rom_path);
    if (!cartridge) {
        std::cerr << "error: " << cartridge.error() << '\n';
        return 2;
    }
    gb::GameBoy gameboy(std::move(*cartridge));

    const gb::u64 limit = gb::u64{4194304 / 4} * static_cast<gb::u64>(seconds);
    Verdict verdict = Verdict::Running;
    while (verdict == Verdict::Running && gameboy.bus().cycles() < limit) {
        if (trace) std::cout << trace_line(gameboy) << '\n';
        gameboy.step();
        gameboy.bus().apu().samples().clear();
        verdict = check(gameboy);
    }

    if (!trace) std::cout << gameboy.bus().serial().output() << '\n';
    if (!screenshot_path.empty()) write_screenshot(gameboy, screenshot_path);

    switch (verdict) {
    case Verdict::Passed: std::cout << "PASS\n"; return 0;
    case Verdict::Failed: std::cout << "FAIL\n"; return 1;
    default: std::cout << "TIMEOUT\n"; return screenshot_path.empty() ? 3 : 0;
    }
}
```

The argument loop accepts a ROM path and three options. The main loop steps one instruction at a time until a verdict is reached or the emulated-time limit expires, discarding audio as it goes.

The exit code is 0 for a pass, 1 for a failure, 2 for a usage or loading error and 3 for a timeout. A timeout counts as success when a screenshot was requested, because picture-based tests never announce a verdict; the caller is expected to compare the image.

Typical use:

```sh
./build/gbtest roms/cpu_instrs/individual/01-special.gb
./build/gbtest roms/dmg-acid2.gb --seconds 3 --screenshot acid2.pgm
```

A passing Blargg ROM prints its name followed by `Passed`. For the combined CPU test, expect a line of `01:ok 02:ok` and so on through `11:ok`.

### Trace Comparison

When a CPU test fails, the report tells you which instruction family is wrong but not where your emulator first diverged. The decisive technique is to compare an execution trace, one line per instruction, against a trace from a known-good emulator. The first differing line is the bug.

`gbtest --trace` prints such a trace:

```text
A:01 F:B0 B:00 C:13 D:00 E:D8 H:01 L:4D SP:FFFE PC:0100 PCMEM:00,C3,13,02
A:01 F:B0 B:00 C:13 D:00 E:D8 H:01 L:4D SP:FFFE PC:0101 PCMEM:C3,13,02,CE
A:01 F:B0 B:00 C:13 D:00 E:D8 H:01 L:4D SP:FFFE PC:0213 PCMEM:21,00,C0,E5
```

This exact format is the one used by Gameboy Doctor, a small open-source tool that ships reference traces for each of the `cpu_instrs` ROMs and tells you the first line where yours differs and which register is wrong. Its reference traces assume that reading LY always returns `0x90`, so when using it, temporarily make the bus return that value for `0xFF44`.

Other emulators with good debuggers and trace loggers, such as SameBoy, BGB and Emulicious, serve the same purpose for games.

### Unit Tests

Test ROMs check the machine from the inside. Unit tests check components from the outside, run in milliseconds and pinpoint failures exactly. The project uses Catch2.

```cpp
#pragma once

#include <initializer_list>
#include <memory>
#include <vector>

#include "core/gameboy.hpp"

inline std::unique_ptr<gb::GameBoy> make_machine(std::initializer_list<gb::u8> program) {
    std::vector<gb::u8> rom(0x8000, 0x00);
    std::size_t addr = 0x0150;
    for (const gb::u8 byte : program) rom[addr++] = byte;

    auto machine = std::make_unique<gb::GameBoy>(gb::Cartridge::from_bytes(std::move(rom)).value());
    machine->cpu().registers().pc = 0x0150;
    machine->cpu().registers().sp = 0xD000;
    return machine;
}
```

`make_machine` builds a minimal ROM-only cartridge containing the given bytes at address `0x0150`, creates a machine around it and points PC at the program and SP at work RAM. It returns a `unique_ptr` because a `GameBoy` cannot be moved.

```cpp
#include <catch2/catch_test_macros.hpp>

#include "support.hpp"

using gb::kFlagC;
using gb::kFlagH;
using gb::kFlagN;
using gb::kFlagZ;

TEST_CASE("ADD sets half carry and carry", "[cpu]") {
    auto machine = make_machine({0x80});
    auto& reg = machine->cpu().registers();
    reg.a = 0x3A;
    reg.b = 0xC6;
    reg.f = 0;

    machine->step();

    REQUIRE(reg.a == 0x00);
    REQUIRE(reg.f == (kFlagZ | kFlagH | kFlagC));
}

TEST_CASE("DAA corrects a BCD addition", "[cpu]") {
    auto machine = make_machine({0x80, 0x27});
    auto& reg = machine->cpu().registers();
    reg.a = 0x45;
    reg.b = 0x38;

    machine->step();
    machine->step();

    REQUIRE(reg.a == 0x83);
    REQUIRE_FALSE(reg.f & kFlagC);
}
```

Each `TEST_CASE` has a descriptive name and optional tags in brackets. The tests follow an arrange, act, assert shape: put the CPU in a known state, step it, and `REQUIRE` the expected outcome. The first test is the addition worked by hand in the foundations chapter.

```cpp
TEST_CASE("instructions take the documented number of machine cycles", "[cpu][timing]") {
    struct Case {
        std::initializer_list<gb::u8> program;
        gb::u8 flags;
        int cycles;
    };
    const Case cases[] = {
        {{0x00}, 0x00, 1},
        {{0x34}, 0x00, 3},
        {{0xC5}, 0x00, 4},
        {{0xCD, 0x00, 0x20}, 0x00, 6},
        {{0x20, 0x05}, kFlagZ, 2},
        {{0x20, 0x05}, 0x00, 3},
        {{0xC0}, kFlagZ, 2},
        {{0xC0}, 0x00, 5},
        {{0xCB, 0x46}, 0x00, 3},
        {{0xCB, 0x86}, 0x00, 4},
    };

    for (const Case& test : cases) {
        auto machine = make_machine(test.program);
        machine->cpu().registers().f = test.flags;
        machine->cpu().registers().set_hl(0xC000);

        const gb::u64 before = machine->bus().cycles();
        machine->step();

        REQUIRE(machine->bus().cycles() - before == static_cast<gb::u64>(test.cycles));
    }
}
```

A table-driven test: one loop, many cases. Each case is a program, the flags to start with and the expected length in M-cycles. Measuring the bus cycle counter before and after one step verifies the timing that the decoder produces implicitly. Extending this table to all 501 opcodes is a worthwhile exercise.

```cpp
TEST_CASE("EI takes effect after the following instruction", "[cpu][interrupts]") {
    auto machine = make_machine({0xFB, 0x00, 0x00});
    machine->bus().interrupts().enable = 0x01;
    machine->bus().interrupts().flags = 0x01;
    auto& reg = machine->cpu().registers();

    machine->step();
    machine->step();
    REQUIRE(reg.pc == 0x0152);

    machine->step();
    REQUIRE(reg.pc == 0x0040);
    REQUIRE(machine->bus().read(0xCFFE) == 0x52);
    REQUIRE(machine->bus().read(0xCFFF) == 0x01);
}

TEST_CASE("HALT with a pending interrupt and IME clear repeats the next byte", "[cpu][interrupts]") {
    auto machine = make_machine({0x76, 0x04, 0x00});
    machine->bus().interrupts().enable = 0x04;
    machine->bus().interrupts().flags = 0x04;

    machine->step();
    machine->step();
    machine->step();

    REQUIRE(machine->cpu().registers().b == 2);
    REQUIRE(machine->cpu().registers().pc == 0x0152);
}
```

These two tests pin down behaviours that are easy to break during refactoring: the one-instruction delay of `EI`, including the return address that gets pushed, and the HALT bug executing the following byte twice.

```cpp
#include <catch2/catch_test_macros.hpp>

#include "core/timer.hpp"

TEST_CASE("TIMA overflow reloads from TMA one cycle late", "[timer]") {
    gb::Interrupts interrupts;
    gb::Timer timer(interrupts);
    timer.write(0xFF06, 0xF0);
    timer.write(0xFF05, 0xFF);
    timer.write(0xFF07, 0x05);

    for (int i = 0; i < 4; ++i) timer.tick();
    REQUIRE(timer.read(0xFF05) == 0x00);
    REQUIRE(interrupts.flags == 0x00);

    timer.tick();
    REQUIRE(timer.read(0xFF05) == 0xF0);
    REQUIRE(interrupts.flags == 0x04);
}

TEST_CASE("writing DIV can clock TIMA", "[timer]") {
    gb::Interrupts interrupts;
    gb::Timer timer(interrupts);
    timer.write(0xFF07, 0x05);

    timer.tick();
    timer.tick();
    timer.write(0xFF04, 0x00);

    REQUIRE(timer.read(0xFF05) == 0x01);
}
```

The timer can be tested in complete isolation, because it depends only on the small `Interrupts` struct. This is the payoff of the one-directional dependency design. The first test checks the delayed reload after overflow. The second checks that resetting DIV while the watched counter bit is high produces a falling edge.

Run everything with:

```sh
cmake -S . -B build -G Ninja -DGBEMU_TEST_ROMS=/path/to/roms
cmake --build build
ctest --test-dir build --output-on-failure
```

### Per-Instruction JSON Tests

The SingleStepTests project provides, for every opcode, a thousand test cases in JSON. Each case gives a complete initial state, registers and memory contents, the expected final state, and the expected bus activity on every cycle. They are the most thorough CPU tests available and they localise a failure to one opcode and one input.

They assume the CPU is attached to a flat 64 KiB RAM with no hardware behind it. To use them, the CPU needs to be able to run against a substitute bus. The usual approach is to make the CPU a template over its bus type, so that the same code compiles against both the real `Bus` and a trivial test bus that is nothing but an array and a cycle log. This is a good first refactoring exercise once everything works.

### Sanitizers and Debug Builds

Keep a build configuration with the sanitizers on, and run the unit tests and a few test ROMs in it regularly.

```sh
cmake -S . -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=Debug \
      -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer"
cmake --build build-asan
ctest --test-dir build-asan
```

AddressSanitizer reports out-of-bounds and use-after-free accesses the instant they happen, with a stack trace. UndefinedBehaviorSanitizer does the same for invalid shifts, signed overflow and misaligned access. Emulators index arrays with values computed by guest programs, which is exactly the situation where these tools earn their keep.

### A Debugging Playbook

Certain symptoms have well-known causes.

| Symptom | Usual cause |
|---|---|
| `cpu_instrs` 01 fails | `DAA`, or `POP AF` not clearing the low nibble of F |
| `cpu_instrs` 02 fails | `EI` delay, `HALT` wake-up, or timer interrupt |
| `cpu_instrs` 03 fails | Flags of `ADD SP, e` and `LD HL, SP+e` |
| Individual tests pass, combined ROM hangs | MBC1 banking |
| Blank screen, CPU seems fine | LY not advancing, VBlank interrupt never requested, or LCDC handling |
| Game stuck at the title or resets in a loop | Joypad register reading zero, which means every button held |
| Scrambled or wrong tiles | Signed tile addressing, or video RAM blocked when it should not be |
| Sprites shifted by 8 or 16 pixels | Missing position offsets |
| Sprites missing entirely | OAM DMA, sprite palettes, or the enable bit |
| Status bar tears or scrolls with the level | STAT interrupt, LYC comparison or window line counter |
| Game hangs when it should proceed | Serial interrupt never fires, or a mis-timed interrupt |
| Music at the wrong tempo | Timer rates or frame sequencer rate |
| Notes hang forever | Length counters |
| Clicks and crackle | Audio queue underrun or missing high-pass filter |
| Save file not kept | RAM enable handling or battery detection |
| Behaviour differs between runs | Uninitialised state |

### Tools Worth Building

The moment your emulator runs anything, start building tools into it. They repay the effort many times over.

- **Breakpoints and single stepping.** Stop when PC reaches an address; step one instruction; show the registers.
- **Watchpoints.** Stop when a given address is read or written. Invaluable for "who is corrupting this byte".
- **A disassembler.** Turn bytes back into mnemonics, driven by the same field decoding the CPU uses.
- **A tile viewer.** Draw all 384 tiles from video RAM in a grid. It shows at a glance whether graphics were loaded correctly.
- **A tile map viewer** with the screen rectangle overlaid, and a **sprite table viewer**.
- **An I/O register panel** with the bit fields decoded.
- **Per-channel audio mute**, to hear one channel in isolation.

A graphical interface library such as Dear ImGui integrates with SDL in an afternoon and makes these viewers easy to write.


## Accuracy: Beyond "It Runs Games"

The emulator you have built runs the timing-sensitive core of the machine correctly and makes deliberate simplifications elsewhere. This chapter maps the remaining distance to hardware-exact behaviour. It is where the craft gets deep, and where most of what distinguishes the best emulators lives.

### What Accuracy Means

Two emulators are equally accurate with respect to a program if that program cannot tell them apart. That definition is useful because it turns a vague goal into a measurable one: accuracy is the set of test programs you pass, plus the games and demos that behave identically.

| Level | Typical design | What works |
|---|---|---|
| Instruction-stepped | CPU runs a whole instruction, then other hardware catches up; scanline renderer | Most of the commercial library |
| Cycle-ticked | Hardware advances every M-cycle; scanline renderer | The above, plus timer and memory-timing tests and most raster effects. This guide's emulator. |
| Cycle-ticked with pixel pipeline | As above, with a dot-by-dot PPU | Mid-scanline effects, variable mode 3 length, the hardest demos |
| Sub-cycle | Hardware modelled at T-cycle or half-cycle resolution, per console revision | Essentially everything, including behaviours that differ between chip revisions |

Higher levels cost development time more than run time. The Game Boy is slow enough that even the most exact designs run in real time on modest hardware.

### The Pixel FIFO

A real PPU does not render a line at once. During mode 3 it produces one pixel per dot, and it obtains those pixels from a small pipeline that reads video memory only a few dots ahead of the beam. Emulating that pipeline is what makes mid-line effects come out right.

The pipeline has two parts.

The **fetcher** reads tile data in a fixed rhythm. Each step takes two dots:

1. Read the tile number from the tile map.
2. Read the low byte of the tile row.
3. Read the high byte of the tile row.
4. Push eight pixels into the queue. This only succeeds when the queue is empty; otherwise the fetcher waits and retries.

The **FIFO** is a queue of pixels. On every dot, if it holds any pixels, one is shifted out to the LCD.

In steady state the two fall into step: the fetcher needs eight dots to prepare eight pixels, and the LCD consumes eight pixels in eight dots.

```cpp
class BackgroundPipeline {
public:
    void start_line(u8 scx) {
        count_ = 0;
        fetch_column_ = 0;
        screen_x_ = 0;
        discard_ = scx & 7;
        step_ = Step::TileNumber;
        dots_ = 0;
    }

    bool tick() {
        if (++dots_ % 2 == 0) advance_fetcher();
        if (count_ == 0) return false;

        const u8 color = queue_[--count_];
        if (discard_ > 0) {
            --discard_;
            return false;
        }
        emit_pixel(screen_x_, color);
        return ++screen_x_ == 160;
    }

private:
    enum class Step { TileNumber, DataLow, DataHigh, Push };

    void advance_fetcher() {
        switch (step_) {
        case Step::TileNumber:
            tile_ = read_tile_number(fetch_column_);
            step_ = Step::DataLow;
            break;
        case Step::DataLow:
            low_ = read_tile_byte(tile_, 0);
            step_ = Step::DataHigh;
            break;
        case Step::DataHigh:
            high_ = read_tile_byte(tile_, 1);
            step_ = Step::Push;
            break;
        case Step::Push:
            if (count_ != 0) break;
            for (int bit = 0; bit < 8; ++bit) {
                queue_[bit] = static_cast<u8>((((high_ >> bit) & 1) << 1) | ((low_ >> bit) & 1));
            }
            count_ = 8;
            ++fetch_column_;
            step_ = Step::TileNumber;
            break;
        }
    }

    u8 read_tile_number(int column) const;
    u8 read_tile_byte(u8 tile, int plane) const;
    void emit_pixel(int x, u8 color);

    std::array<u8, 8> queue_{};
    int count_ = 0;
    int fetch_column_ = 0;
    int screen_x_ = 0;
    int discard_ = 0;
    int dots_ = 0;
    Step step_ = Step::TileNumber;
    u8 tile_ = 0;
    u8 low_ = 0;
    u8 high_ = 0;
};
```

This is a design sketch of the background half, not a drop-in replacement. `tick` is called once per dot during mode 3 and returns true when the 160th pixel has been emitted, which is when mode 3 ends. The three declared-only functions are where it meets the rest of the PPU: they read video memory using the registers as they are at that dot, which is the whole point.

The queue stores the leftmost pixel in the highest slot so that popping is a decrement. Fine horizontal scrolling falls out naturally: the first `SCX & 7` pixels of the line are popped and thrown away, which also makes mode 3 that many dots longer.

A complete pipeline adds three things.

**The window.** When the output position reaches the window's left edge on a line where the window is active, the queue is emptied and the fetcher restarts, reading from the window's tile map. The restart costs about six dots.

**Sprites.** When the output position reaches the X coordinate of one of the line's selected sprites, pixel output pauses while the fetcher is borrowed to read the sprite's tile row. The sprite's pixels are merged into a second queue that runs in parallel with the background queue: a sprite pixel is only placed in a slot that is still transparent, which yields the priority rule that earlier sprites win. Each sprite costs between six and eleven dots.

**Mixing.** As a pixel pair is shifted out, the sprite pixel is chosen if it is not transparent and not overridden by its priority flag, and the palette registers are applied at that instant.

The payoff is that the length of mode 3 is no longer a constant but emerges from what was drawn. Horizontal blank shortens to match, and the STAT interrupt for mode 0 fires at the right dot. Games that count cycles from that interrupt behave correctly, and the hardest test images, such as the Mealybug Tearoom set, become approachable.

### PPU Details

A list of behaviours that the scanline renderer in this guide does not model, roughly in order of how often they matter.

| Behaviour | Description |
|---|---|
| Variable mode 3 length | Discussed above. Affects any code timed from the horizontal blank interrupt. |
| STAT write glitch | On the original model, writing STAT momentarily enables every interrupt source for one cycle. If any condition is true, a spurious interrupt fires. At least two commercial games depend on it. |
| Line 153 | LY reads 153 for only the first few dots of that line and then reads 0 for the remainder. The LYC comparison follows. |
| First frame after enabling the LCD | The first line is a few dots short and reports mode 0 where mode 2 would be. The panel shows nothing until the next frame. |
| Mode 2 interrupt at line 144 | The OAM-scan interrupt source also fires at the start of vertical blank. |
| Extreme window positions | WX values of 0 and 166 misbehave in specific ways, including the window appearing on the following line. |
| OAM corruption bug | On the original model, incrementing or decrementing a 16-bit register that points into the sprite table during OAM scan corrupts the table. |
| Mid-frame LCDC changes | Toggling sprite size, tile data area or layer enables during mode 3 takes effect at specific fetcher steps. |

### Timer and Audio Coupling

The timer in this guide is exact at M-cycle resolution. One link remains: the audio frame sequencer does not have its own clock. It advances on a falling edge of bit 12 of the timer's system counter. The two normally stay in a fixed phase, but a write to DIV resets the counter and can clock the sequencer early. To model it, have the bus observe that bit around each timer update and call into the audio unit on a falling edge, exactly as the timer treats its own selected bit.

The list of audio quirks at the end of the APU chapter belongs here as well. Blargg's `dmg_sound` suite checks them one by one, and its ROMs are numbered in a sensible order of implementation.

### CPU and Bus Details

| Behaviour | Description |
|---|---|
| Interrupt dispatch cancellation | Dispatch pushes PC before choosing the vector. If the high-byte push lands on the IE register and disables the interrupt being serviced, the CPU jumps to `0x0000` instead. |
| `EI` followed by `HALT` | Has its own special case when an interrupt is already pending. |
| `STOP` | Whether it stops, halts, skips a byte or resets DIV depends on the buttons held and on pending interrupts. |
| DMA bus conflicts | During OAM DMA, the CPU's accesses outside high RAM do not reach their target and see the byte the DMA engine is transferring. |
| Unused memory | The range above the sprite table returns different values on different console revisions. |
| External bus with no device | Reading cartridge RAM that is absent or disabled returns `0xFF` on most cartridges, but mappers differ. |

### Console Revisions

"The Game Boy" is a family: the original DMG in a couple of CPU revisions, the Pocket (MGB), the Super Game Boy cartridges, and several Color revisions. They differ in boot ROM, in a few analogue characteristics, and in quirks.

The simplest visible difference is the value in register A after boot, which games use to detect the model.

| Model | A after boot |
|---|---|
| Original Game Boy, Super Game Boy | `0x01` |
| Game Boy Pocket, Super Game Boy 2 | `0xFF` |
| Game Boy Color, Game Boy Advance | `0x11` |

A serious emulator makes the model a configuration option and selects behaviours accordingly.

### How Accuracy Work Is Done

The process is the same every time, and it is worth internalising.

1. Pick one failing test ROM. Read its source code, which is almost always available, until you understand exactly what it measures.
2. Find the hardware behaviour in Pan Docs, in Gekkio's technical reference, or in the source of a highly accurate emulator such as SameBoy.
3. Write a unit test that captures the behaviour in isolation, and watch it fail.
4. Change the model, not the symptom. If a fix looks like `if (this_specific_case)`, the underlying circuit is probably being modelled at the wrong level.
5. Re-run the entire test suite. Accuracy fixes break other things with remarkable regularity, and only an automated suite will tell you.


## Game Boy Color

The Game Boy Color (CGB) is the same architecture with more of everything: more memory, colour palettes, per-tile attributes, a faster CPU mode and a second copy engine. The instruction set, the timer, the joypad, the serial port, the cartridge mappers and almost all of the audio unit are unchanged, so a finished monochrome emulator is most of a colour one.

This chapter upgrades the emulator you have built into one that runs both kinds of cartridge. It is a complete implementation: every function that changes is shown in full, and so is every function that is added.

### What Changes

| Area | Original | Color |
|---|---|---|
| CPU speed | 4.19 MHz | 4.19 MHz or 8.38 MHz, switchable by the game |
| Work RAM | 8 KiB | 32 KiB in eight 4 KiB banks |
| Video RAM | 8 KiB | 16 KiB in two banks |
| Colours | Four shades through three palette registers | 32,768 colours; eight background and eight sprite palettes of four colours each |
| Background tiles | Tile number only | Tile number plus a per-tile attribute byte |
| Sprite priority | By X coordinate, then table order | By table order only |
| Memory transfers | OAM DMA | OAM DMA plus a video RAM transfer engine |
| Extras | | Infrared port |
| Boot ROM | 256 bytes | 2,304 bytes |

### How the Upgrade Is Organised

The monochrome machine does not go away. A single value, the **model**, is chosen when the machine is created and passed to the two components whose behaviour depends on it: the bus, which gains registers and banked memory, and the PPU, which gains new rendering rules. In monochrome mode every new path is switched off and the emulator behaves exactly as before.

That gives you a safety net. After each step in this chapter, rebuild and run the tests you already have. They must keep passing, because nothing about the original console has changed.

The listings follow one convention. A listing of a function or class you already have replaces it entirely. A listing of something new is added to the file named in the text. Functions that are not mentioned stay as they are.

### Choosing a Model

Bit 7 of header byte `0x0143` says whether a cartridge supports colour. The loader already stores it as `supports_color`.

| Header value | Meaning | On a Game Boy Color |
|---|---|---|
| Bit 7 clear | Monochrome game | Runs in a compatibility mode with palettes chosen by the boot ROM |
| `0x80` | Works on both consoles | Runs in colour mode |
| `0xC0` | Colour only | Runs in colour mode; on an original console it shows a warning screen |

Colour-aware games confirm the hardware by checking that register A holds `0x11` when they start.

This emulator makes a simple choice: cartridges with the colour flag run on an emulated Game Boy Color, and all others run on an emulated original Game Boy. The compatibility mode, where a colour console colourises a monochrome game, is left out. It adds nothing to compatibility and a good deal of boot ROM detail.

Add the model to `types.hpp`, after the integer aliases:

```cpp
enum class Model : u8 { Dmg, Cgb };
```

### The New Registers

| Address | Name | Function |
|---|---|---|
| `0xFF4D` | KEY1 | Speed switch: bit 7 reports the current speed, bit 0 arms a switch |
| `0xFF4F` | VBK | Video RAM bank, bit 0 |
| `0xFF51`–`0xFF55` | HDMA1–HDMA5 | Video RAM transfer: source, destination, length and mode |
| `0xFF56` | RP | Infrared port |
| `0xFF68`, `0xFF69` | BCPS, BCPD | Background palette index and data |
| `0xFF6A`, `0xFF6B` | OCPS, OCPD | Sprite palette index and data |
| `0xFF6C` | OPRI | Sprite priority mode, set by the boot ROM |
| `0xFF70` | SVBK | Work RAM bank, bits 2–0 |

All of them read as `0xFF` on the original console, and the emulator must keep it that way, because games probe them to detect the hardware.

### Fifteen-Bit Colour

A colour on the CGB is a 15-bit number with five bits each for red, green and blue.

```text
   bit   15  14 13 12 11 10   9  8  7  6  5   4  3  2  1  0
        +---+---------------+---------------+---------------+
        | - |     blue      |     green     |      red      |
        +---+---------------+---------------+---------------+
```

Until now the frame buffer held a shade number from 0 to 3 for each pixel, and the frontend turned shades into colours. That cannot describe a colour picture, so the contract between core and frontend changes: the frame buffer now holds one 15-bit colour per pixel, in both modes. In monochrome mode the PPU looks each shade up in a fixed table of four colours. The frontend no longer cares which console is being emulated; it converts 15-bit colours to whatever the display wants.

### Palette Memory

Colour palettes live in two 64-byte memories that are not part of the address space. One serves the background and window, the other the sprites. Each holds eight palettes of four colours, and each colour takes two bytes, low byte first.

A palette memory is reached through a pair of registers. The **index register** selects one of the 64 bytes. The **data register** reads or writes the selected byte. If bit 7 of the index register is set, every write to the data register advances the index by one, wrapping from 63 to 0, so a game can load all eight palettes by setting the index once and writing 64 bytes in a row.

Add this class to `ppu.hpp`, above `Ppu`:

```cpp
class PaletteMemory {
public:
    PaletteMemory() { data_.fill(0xFF); }

    u8 read_index() const { return index_ | 0x40; }
    void write_index(u8 value) { index_ = value & 0xBF; }
    u8 read_data() const { return data_[index_ & 0x3F]; }

    void write_data(u8 value) {
        data_[index_ & 0x3F] = value;
        if (index_ & 0x80) index_ = static_cast<u8>(0x80 | ((index_ + 1) & 0x3F));
    }

    u16 color(int palette, int index) const {
        const int offset = palette * 8 + index * 2;
        return static_cast<u16>((data_[offset] | (data_[offset + 1] << 8)) & 0x7FFF);
    }

private:
    u8 index_ = 0;
    std::array<u8, 64> data_;
};
```

`index_` stores the index register: bits 5 to 0 are the position and bit 7 the auto-increment flag. Bit 6 does not exist and reads as one.

`write_data` stores the byte and, if auto-increment is on, steps the position while keeping the flag set. Reading the data register never advances the index.

`color` returns one 15-bit colour. Palette `p` occupies bytes `p * 8` to `p * 8 + 7`, and colour `i` within it starts at offset `i * 2`. The mask discards the unused sixteenth bit.

The constructor fills the memory with `0xFF`, which makes every colour white. The real boot ROM leaves the background palettes white, and a game that turns the screen on before loading its palettes should show a white screen, not a black one.

### The Updated Ppu Class

Replace the `Ppu` class in `ppu.hpp`:

```cpp
class Ppu {
public:
    static constexpr int kWidth = 160;
    static constexpr int kHeight = 144;

    Ppu(Interrupts& interrupts, Model model);

    void tick();

    u8 read(u16 addr) const;
    void write(u16 addr, u8 value);
    u8 read_vram(u16 addr) const;
    void write_vram(u16 addr, u8 value);
    void write_vram_dma(u16 addr, u8 value) { vram_[vram_bank_ * 0x2000 + (addr - 0x8000)] = value; }
    u8 read_oam(u16 addr) const;
    void write_oam(u16 addr, u8 value);
    void write_oam_dma(int index, u8 value) { oam_[index] = value; }

    std::span<const u16> framebuffer() const { return framebuffer_; }
    bool take_frame_ready() { return std::exchange(frame_ready_, false); }
    bool take_hblank_started() { return std::exchange(hblank_started_, false); }
    bool in_hblank() const { return mode_ == Mode::HBlank; }

private:
    enum class Mode : u8 { HBlank = 0, VBlank = 1, OamScan = 2, Drawing = 3 };

    bool lcd_on() const { return lcdc_ & 0x80; }
    u16 shade(u8 palette, u8 index) const;
    void start_line();
    void update_stat_line();
    void render_scanline();
    void render_background(std::span<u8, kWidth> pixels);
    void render_sprites(std::span<const u8, kWidth> pixels);
    u8 tile_pixel(int tile_addr, int x, int y) const;

    Interrupts& interrupts_;
    bool cgb_;
    std::array<u8, 0x4000> vram_{};
    std::array<u8, 0xA0> oam_{};
    std::array<u16, kWidth * kHeight> framebuffer_{};
    PaletteMemory bg_palettes_;
    PaletteMemory obj_palettes_;

    u8 lcdc_ = 0;
    u8 stat_ = 0;
    u8 scy_ = 0;
    u8 scx_ = 0;
    u8 ly_ = 0;
    u8 lyc_ = 0;
    u8 bgp_ = 0;
    u8 obp0_ = 0;
    u8 obp1_ = 0;
    u8 wy_ = 0;
    u8 wx_ = 0;
    u8 vram_bank_ = 0;

    Mode mode_ = Mode::HBlank;
    int dot_ = 0;
    int window_line_ = 0;
    bool window_triggered_ = false;
    bool stat_line_ = false;
    bool frame_ready_ = false;
    bool hblank_started_ = false;
};
```

The differences from the monochrome class:

- The constructor takes the model and is now defined in the source file.
- `vram_` doubles to 16 KiB to hold two banks, and `vram_bank_` records which one the CPU currently sees.
- `framebuffer_` holds 16-bit colours, and `framebuffer()` returns a span of them.
- Two `PaletteMemory` objects hold the colour palettes.
- `take_hblank_started` and `in_hblank` let the bus synchronise the video RAM transfer engine with horizontal blank, and `write_vram_dma` lets that engine write without the mode check that applies to the CPU.
- `shade` converts a monochrome palette lookup into a colour.
- The span parameters of the two render functions are renamed `pixels`, because each byte now carries a priority flag as well as a colour index.

### Colours and Construction

In `ppu.cpp`, add this block directly after the opening of `namespace gb`:

```cpp
namespace {

constexpr u16 rgb555(int red, int green, int blue) {
    return static_cast<u16>((red >> 3) | ((green >> 3) << 5) | ((blue >> 3) << 10));
}

constexpr std::array<u16, 4> kDmgColors{
    rgb555(0xE0, 0xF8, 0xD0),
    rgb555(0x88, 0xC0, 0x70),
    rgb555(0x34, 0x68, 0x56),
    rgb555(0x08, 0x18, 0x20),
};

constexpr u16 kWhite = 0x7FFF;

}

Ppu::Ppu(Interrupts& interrupts, Model model)
    : interrupts_(interrupts), cgb_(model == Model::Cgb) {
    framebuffer_.fill(cgb_ ? kWhite : kDmgColors[0]);
}

u16 Ppu::shade(u8 palette, u8 index) const {
    return kDmgColors[(palette >> (index * 2)) & 0x03];
}
```

`rgb555` builds a 15-bit colour from familiar 8-bit channel values by dropping the low three bits of each. `kDmgColors` is the four-shade palette of the original console, lightest first; these values give the green tint the frontend used to supply, and four greys would do just as well.

The constructor records whether colour mode is active and fills the frame buffer with the appropriate blank colour, since a zero-filled buffer would now mean black.

`shade` is the monochrome path: extract the two-bit shade for a colour index from a palette register and look it up in the table.

### Signalling Horizontal Blank

The transfer engine needs to know the moment each visible line enters horizontal blank. In `Ppu::tick`, the drawing case gains one line:

```cpp
    case Mode::Drawing:
        if (dot_ == 252) {
            render_scanline();
            mode_ = Mode::HBlank;
            hblank_started_ = true;
        }
        break;
```

The flag is set once per visible scanline and cleared when the bus collects it.

### Register Access

Replace `Ppu::read` and `Ppu::write`:

```cpp
u8 Ppu::read(u16 addr) const {
    switch (addr) {
    case 0xFF40: return lcdc_;
    case 0xFF41:
        return 0x80 | stat_ | (ly_ == lyc_ ? 0x04 : 0x00) | static_cast<u8>(mode_);
    case 0xFF42: return scy_;
    case 0xFF43: return scx_;
    case 0xFF44: return ly_;
    case 0xFF45: return lyc_;
    case 0xFF47: return bgp_;
    case 0xFF48: return obp0_;
    case 0xFF49: return obp1_;
    case 0xFF4A: return wy_;
    case 0xFF4B: return wx_;
    case 0xFF4F: return vram_bank_ | 0xFE;
    case 0xFF68: return bg_palettes_.read_index();
    case 0xFF69: return bg_palettes_.read_data();
    case 0xFF6A: return obj_palettes_.read_index();
    case 0xFF6B: return obj_palettes_.read_data();
    default: return 0xFF;
    }
}
```

```cpp
void Ppu::write(u16 addr, u8 value) {
    switch (addr) {
    case 0xFF40: {
        const bool was_on = lcd_on();
        lcdc_ = value;
        if (was_on && !lcd_on()) {
            ly_ = 0;
            dot_ = 0;
            mode_ = Mode::HBlank;
            stat_line_ = false;
            window_line_ = 0;
            window_triggered_ = false;
            framebuffer_.fill(cgb_ ? kWhite : kDmgColors[0]);
        } else if (!was_on && lcd_on()) {
            start_line();
            update_stat_line();
        }
        break;
    }
    case 0xFF41:
        stat_ = value & 0x78;
        if (lcd_on()) update_stat_line();
        break;
    case 0xFF42: scy_ = value; break;
    case 0xFF43: scx_ = value; break;
    case 0xFF45:
        lyc_ = value;
        if (lcd_on()) update_stat_line();
        break;
    case 0xFF47: bgp_ = value; break;
    case 0xFF48: obp0_ = value; break;
    case 0xFF49: obp1_ = value; break;
    case 0xFF4A: wy_ = value; break;
    case 0xFF4B: wx_ = value; break;
    case 0xFF4F: vram_bank_ = value & 0x01; break;
    case 0xFF68: bg_palettes_.write_index(value); break;
    case 0xFF69: bg_palettes_.write_data(value); break;
    case 0xFF6A: obj_palettes_.write_index(value); break;
    case 0xFF6B: obj_palettes_.write_data(value); break;
    }
}
```

Each gains five cases: the video RAM bank register, whose seven unused bits read as ones, and the index and data registers of the two palette memories. Turning the LCD off now fills the frame buffer with the blank colour of the current model.

The PPU does not check the model before answering for these addresses. The bus only forwards them in colour mode.

### Banked Video RAM

Replace `read_vram` and `write_vram`. The two sprite table functions are unchanged.

```cpp
u8 Ppu::read_vram(u16 addr) const {
    if (lcd_on() && mode_ == Mode::Drawing) return 0xFF;
    return vram_[vram_bank_ * 0x2000 + (addr - 0x8000)];
}

void Ppu::write_vram(u16 addr, u8 value) {
    if (lcd_on() && mode_ == Mode::Drawing) return;
    vram_[vram_bank_ * 0x2000 + (addr - 0x8000)] = value;
}
```

The CPU sees one 8 KiB bank at a time, selected by `vram_bank_`. In monochrome mode the bank is always 0 and the expression reduces to what it was before.

The PPU itself is not limited to one bank. While drawing it reads from both, and what it finds in the second bank is the heart of colour mode.

| Bank | `0x8000`–`0x97FF` | `0x9800`–`0x9FFF` |
|---|---|---|
| 0 | 384 tiles | The two tile maps: one tile number per cell |
| 1 | 384 more tiles | The two **attribute maps**: one attribute byte per cell |

### Tile Attributes

For every cell of a tile map, the byte at the same address in bank 1 says how to draw that cell.

| Bit | Meaning |
|---|---|
| 7 | Priority: this tile's colours 1–3 are drawn over sprites |
| 6 | Flip vertically |
| 5 | Flip horizontally |
| 4 | Unused |
| 3 | Take the tile's pixel data from video RAM bank 1 |
| 2–0 | Background palette number |

Attributes turn 256 tile numbers into a far larger vocabulary. One tile can appear in eight colour schemes and four orientations, and a second bank of 384 tiles is available per cell.

Replace `render_scanline` and `render_background`:

```cpp
void Ppu::render_scanline() {
    std::array<u8, kWidth> pixels{};
    std::fill_n(framebuffer_.begin() + ly_ * kWidth, kWidth, cgb_ ? kWhite : kDmgColors[0]);

    if (cgb_ || (lcdc_ & 0x01)) render_background(pixels);
    if (lcdc_ & 0x02) render_sprites(pixels);
}
```

Bit 0 of LCDC changes meaning in colour mode. On the original console it switches the background off. On the CGB the background is always drawn, and the bit instead controls whether the background can ever cover a sprite. The condition `cgb_ || (lcdc_ & 0x01)` expresses the first half of that; the sprite code handles the second.

```cpp
void Ppu::render_background(std::span<u8, kWidth> pixels) {
    const bool window_visible = (lcdc_ & 0x20) && window_triggered_ && wx_ <= 166;
    const int window_left = wx_ - 7;

    for (int x = 0; x < kWidth; ++x) {
        const bool in_window = window_visible && x >= window_left;
        const int map_x = in_window ? x - window_left : (x + scx_) & 0xFF;
        const int map_y = in_window ? window_line_ : (ly_ + scy_) & 0xFF;
        const bool high_map = lcdc_ & (in_window ? 0x40 : 0x08);

        const int map_addr = (high_map ? 0x1C00 : 0x1800) + (map_y / 8) * 32 + map_x / 8;
        const u8 tile = vram_[map_addr];
        const u8 attributes = cgb_ ? vram_[0x2000 + map_addr] : 0;

        const int column = (attributes & 0x20) ? 7 - map_x % 8 : map_x % 8;
        const int row = (attributes & 0x40) ? 7 - map_y % 8 : map_y % 8;
        const int bank = (attributes & 0x08) ? 0x2000 : 0;
        const int tile_addr = (lcdc_ & 0x10) ? tile * 16 : 0x1000 + static_cast<i8>(tile) * 16;

        const u8 index = tile_pixel(bank + tile_addr, column, row);
        pixels[x] = index | (attributes & 0x80);
        framebuffer_[ly_ * kWidth + x] =
            cgb_ ? bg_palettes_.color(attributes & 0x07, index) : shade(bgp_, index);
    }

    if (window_visible) ++window_line_;
}
```

The map lookup is as before, and always reads the tile number from bank 0. Adding `0x2000` to the same offset reaches the matching attribute byte in bank 1. In monochrome mode the attribute is zero, which disables every new feature below it.

The flips are applied to the coordinates inside the tile: a horizontal flip reads column `7 - x`, a vertical flip reads row `7 - y`. The bank bit becomes an offset of `0x2000` added to the tile data address, so `tile_pixel` needs no change at all.

Each entry of `pixels` now packs two things the sprite pass will need: the colour index in the low two bits and the tile's priority flag in bit 7.

The final colour comes from the background palette memory, using the palette number from the attribute, or from the BGP register through `shade` on the original console.

### Sprites and Priority

Sprite attribute bytes gain two fields in colour mode.

| Attribute bit | Original | Color |
|---|---|---|
| 7 | Behind background colours 1–3 | The same |
| 6, 5 | Vertical and horizontal flip | The same |
| 4 | Palette: OBP0 or OBP1 | Ignored |
| 3 | Unused | Take pixel data from video RAM bank 1 |
| 2–0 | Unused | Sprite palette number |

Deciding whether a sprite pixel or a background pixel is visible takes more inputs than before.

1. If the sprite pixel is transparent, the background shows.
2. If the background colour index is 0, the sprite shows.
3. If LCDC bit 0 is clear, the sprite shows.
4. If the tile's priority bit or the sprite's own priority bit is set, the background shows.
5. Otherwise the sprite shows.

Among overlapping sprites, colour mode ignores X coordinates entirely: the sprite that comes first in the table wins.

Replace `render_sprites`:

```cpp
void Ppu::render_sprites(std::span<const u8, kWidth> pixels) {
    const int height = (lcdc_ & 0x04) ? 16 : 8;

    std::array<int, 10> visible{};
    int count = 0;
    for (int i = 0; i < 40 && count < 10; ++i) {
        const int top = oam_[i * 4] - 16;
        if (ly_ >= top && ly_ < top + height) visible[count++] = i;
    }

    if (!cgb_) {
        std::stable_sort(visible.begin(), visible.begin() + count,
                         [this](int a, int b) { return oam_[a * 4 + 1] < oam_[b * 4 + 1]; });
    }

    std::array<bool, kWidth> claimed{};
    for (int n = 0; n < count; ++n) {
        const int base = visible[n] * 4;
        const int top = oam_[base] - 16;
        const int left = oam_[base + 1] - 8;
        const u8 flags = oam_[base + 3];
        const u8 tile = height == 16 ? (oam_[base + 2] & 0xFE) : oam_[base + 2];
        const int bank = (cgb_ && (flags & 0x08)) ? 0x2000 : 0;

        int row = ly_ - top;
        if (flags & 0x40) row = height - 1 - row;

        for (int column = 0; column < 8; ++column) {
            const int x = left + column;
            if (x < 0 || x >= kWidth || claimed[x]) continue;

            const u8 index = tile_pixel(bank + tile * 16, (flags & 0x20) ? 7 - column : column, row);
            if (index == 0) continue;
            claimed[x] = true;

            const bool background_opaque = (pixels[x] & 0x03) != 0;
            const bool background_wins =
                cgb_ ? (lcdc_ & 0x01) && ((pixels[x] & 0x80) || (flags & 0x80)) : (flags & 0x80) != 0;
            if (background_opaque && background_wins) continue;

            framebuffer_[ly_ * kWidth + x] =
                cgb_ ? obj_palettes_.color(flags & 0x07, index)
                     : shade((flags & 0x10) ? obp1_ : obp0_, index);
        }
    }
}
```

Three things changed.

The sort by X coordinate now runs only on the original console. In colour mode the selected sprites stay in table order, which is the priority order.

`bank` selects where the sprite's pixel data comes from, in the same way as for background tiles.

The priority decision is written as two questions. `background_opaque` asks whether the background pixel has a non-zero colour index, reading the low bits of the packed value. `background_wins` asks whether the background is entitled to cover this sprite: in colour mode that requires the master bit in LCDC and a priority flag on either the tile or the sprite; on the original console it is just the sprite's own flag. The sprite pixel is skipped only when both answers are yes.

The pixel's colour comes from the sprite palette memory in colour mode, and from OBP0 or OBP1 otherwise.

The OPRI register lets the boot ROM select the original console's X-coordinate rule on colour hardware, which it does for monochrome games. Games cannot change it afterwards, and since this emulator runs monochrome games on the monochrome model, the rule is tied to the model.

### Audio at Two Speeds

The audio unit runs at the same real rate in both CPU speeds, so it can no longer assume that one call means four T-cycles. In `apu.hpp`, change the declaration:

```cpp
    void tick(int cycles);
```

and replace the function in `apu.cpp`:

```cpp
void Apu::tick(int cycles) {
    if (powered_) {
        ch1_.tick(cycles);
        ch2_.tick(cycles);
        ch3_.tick(cycles);
        ch4_.tick(cycles);

        frame_counter_ += cycles;
        if (frame_counter_ >= 8192) {
            frame_counter_ -= 8192;
            clock_frame_sequencer();
        }
    }

    const Stereo now = mix();
    sum_.left += now.left;
    sum_.right += now.right;
    ++sum_count_;

    sample_clock_ += kSampleRate * cycles;
    if (sample_clock_ < kCpuClock) return;
    sample_clock_ -= kCpuClock;

    const float count = static_cast<float>(sum_count_);
    samples_.push_back(high_pass(sum_.left / count, capacitor_left_));
    samples_.push_back(high_pass(sum_.right / count, capacitor_right_));
    sum_ = {};
    sum_count_ = 0;
}
```

The number of T-cycles to advance is now a parameter. The frame sequencer test becomes `>=` with a subtraction, because the counter may step by two or by four and is no longer guaranteed to land exactly on 8,192. The sample clock advances in proportion to the cycles elapsed, so the output rate stays at exactly 48,000 samples per second of emulated time at either speed.

### The Updated Bus

Replace `bus.hpp`:

```cpp
#pragma once

#include <array>
#include <span>
#include <vector>

#include "core/apu.hpp"
#include "core/cartridge.hpp"
#include "core/interrupts.hpp"
#include "core/joypad.hpp"
#include "core/ppu.hpp"
#include "core/serial.hpp"
#include "core/timer.hpp"
#include "core/types.hpp"

namespace gb {

class Bus {
public:
    Bus(Cartridge& cartridge, Model model) : cartridge_(cartridge), model_(model) {}
    Bus(const Bus&) = delete;
    Bus& operator=(const Bus&) = delete;

    u8 read(u16 addr) const;
    void write(u16 addr, u8 value);
    void tick();

    void map_boot_rom(std::span<const u8> image);
    void try_speed_switch();
    u64 cycles() const { return cycles_; }
    Model model() const { return model_; }
    bool double_speed() const { return double_speed_; }

    Interrupts& interrupts() { return interrupts_; }
    Timer& timer() { return timer_; }
    Joypad& joypad() { return joypad_; }
    Serial& serial() { return serial_; }
    Ppu& ppu() { return ppu_; }
    Apu& apu() { return apu_; }

private:
    u8 read_io(u16 addr) const;
    void write_io(u16 addr, u8 value);
    u8 read_color_io(u16 addr) const;
    void write_color_io(u16 addr, u8 value);
    std::size_t wram_index(u16 addr) const;
    void tick_dma();
    void start_hdma(u8 value);
    void copy_hdma_block();

    Cartridge& cartridge_;
    Model model_;
    Interrupts interrupts_;
    Timer timer_{interrupts_};
    Joypad joypad_{interrupts_};
    Serial serial_{interrupts_};
    Ppu ppu_{interrupts_, model_};
    Apu apu_;

    std::array<u8, 0x8000> wram_{};
    std::array<u8, 0x7F> hram_{};
    std::vector<u8> boot_rom_;
    bool boot_rom_mapped_ = false;

    u8 dma_register_ = 0xFF;
    u16 dma_source_ = 0;
    int dma_index_ = 0;
    bool dma_active_ = false;
    bool dma_starting_ = false;

    u8 wram_bank_ = 0;
    bool double_speed_ = false;
    bool speed_switch_armed_ = false;

    u16 hdma_source_ = 0;
    u16 hdma_dest_ = 0;
    u8 hdma_blocks_ = 0x7F;
    bool hdma_active_ = false;

    u64 cycles_ = 0;
};

}
```

The constructor takes the model and hands it to the PPU. Work RAM grows to 32 KiB. New members hold the work RAM bank, the speed state and the transfer engine's registers, and new private functions implement them. `model` and `double_speed` are exposed for the machine class and for tests.

### Banked Work RAM

Work RAM becomes eight banks of 4 KiB. The lower half of the region, `0xC000`–`0xCFFF`, always shows bank 0. The upper half, `0xD000`–`0xDFFF`, shows the bank selected by SVBK, where a value of 0 selects bank 1.

Add this function to `bus.cpp` and replace `read` and `write`:

```cpp
std::size_t Bus::wram_index(u16 addr) const {
    const std::size_t offset = addr & 0x1FFF;
    if (offset < 0x1000) return offset;
    const std::size_t bank = wram_bank_ ? wram_bank_ : 1;
    return bank * 0x1000 + (offset - 0x1000);
}
```

Masking with `0x1FFF` reduces any address in the work RAM or echo RAM range to an offset within the 8 KiB region, so one function serves both. Offsets in the lower half index bank 0 directly. Offsets in the upper half are relocated into the selected bank.

On the original console the bank register cannot be written, so it stays at zero, the function always selects bank 1, and the layout is identical to the old 8 KiB array.

```cpp
u8 Bus::read(u16 addr) const {
    if (addr < 0x8000) {
        const bool in_boot_rom = addr < boot_rom_.size() && (addr < 0x0100 || addr >= 0x0200);
        if (boot_rom_mapped_ && in_boot_rom) return boot_rom_[addr];
        return cartridge_.read_rom(addr);
    }
    if (addr < 0xA000) return ppu_.read_vram(addr);
    if (addr < 0xC000) return cartridge_.read_ram(addr);
    if (addr < 0xFE00) return wram_[wram_index(addr)];
    if (addr < 0xFEA0) return dma_active_ ? 0xFF : ppu_.read_oam(addr);
    if (addr < 0xFF00) return 0x00;
    if (addr < 0xFF80) return read_io(addr);
    if (addr < 0xFFFF) return hram_[addr - 0xFF80];
    return interrupts_.enable;
}
```

```cpp
void Bus::write(u16 addr, u8 value) {
    if (addr < 0x8000) {
        cartridge_.write_rom(addr, value);
    } else if (addr < 0xA000) {
        ppu_.write_vram(addr, value);
    } else if (addr < 0xC000) {
        cartridge_.write_ram(addr, value);
    } else if (addr < 0xFE00) {
        wram_[wram_index(addr)] = value;
    } else if (addr < 0xFEA0) {
        if (!dma_active_) ppu_.write_oam(addr, value);
    } else if (addr < 0xFF00) {
        return;
    } else if (addr < 0xFF80) {
        write_io(addr, value);
    } else if (addr < 0xFFFF) {
        hram_[addr - 0xFF80] = value;
    } else {
        interrupts_.enable = value;
    }
}
```

Work RAM and echo RAM collapse into a single branch each. The boot ROM test is also generalised: the CGB boot ROM is 2,304 bytes and is mapped in two pieces, `0x0000`–`0x00FF` and `0x0200`–`0x08FF`, leaving a gap through which the cartridge header stays visible. The same expression handles the 256-byte image of the original console, for which the second range is empty.

### Colour I/O Registers

Replace `read_io` and `write_io`, and add the two functions after them:

```cpp
u8 Bus::read_io(u16 addr) const {
    if (addr >= 0xFF10 && addr <= 0xFF3F) return apu_.read(addr);
    if (addr == 0xFF46) return dma_register_;
    if (addr >= 0xFF40 && addr <= 0xFF4B) return ppu_.read(addr);
    if (addr >= 0xFF4C && model_ == Model::Cgb) return read_color_io(addr);

    switch (addr) {
    case 0xFF00: return joypad_.read();
    case 0xFF01: case 0xFF02: return serial_.read(addr);
    case 0xFF04: case 0xFF05: case 0xFF06: case 0xFF07: return timer_.read(addr);
    case 0xFF0F: return interrupts_.flags | 0xE0;
    default: return 0xFF;
    }
}
```

```cpp
void Bus::write_io(u16 addr, u8 value) {
    if (addr >= 0xFF10 && addr <= 0xFF3F) {
        apu_.write(addr, value);
    } else if (addr == 0xFF46) {
        dma_register_ = value;
        dma_source_ = static_cast<u16>(value << 8);
        dma_starting_ = true;
    } else if (addr >= 0xFF40 && addr <= 0xFF4B) {
        ppu_.write(addr, value);
    } else if (addr == 0xFF00) {
        joypad_.write(value);
    } else if (addr == 0xFF01 || addr == 0xFF02) {
        serial_.write(addr, value);
    } else if (addr >= 0xFF04 && addr <= 0xFF07) {
        timer_.write(addr, value);
    } else if (addr == 0xFF0F) {
        interrupts_.flags = value & 0x1F;
    } else if (addr == 0xFF50) {
        if (value & 0x01) boot_rom_mapped_ = false;
    } else if (addr >= 0xFF4C && model_ == Model::Cgb) {
        write_color_io(addr, value);
    }
}
```

Each gains one line that hands addresses from `0xFF4C` upward to a colour-specific function, but only in colour mode. On the original console those addresses fall through to the existing behaviour: reads return `0xFF` and writes do nothing.

```cpp
u8 Bus::read_color_io(u16 addr) const {
    switch (addr) {
    case 0xFF4D:
        return static_cast<u8>((double_speed_ ? 0x80 : 0x00) | 0x7E | (speed_switch_armed_ ? 0x01 : 0x00));
    case 0xFF55: return static_cast<u8>((hdma_active_ ? 0x00 : 0x80) | hdma_blocks_);
    case 0xFF6C: return 0xFE;
    case 0xFF70: return wram_bank_ | 0xF8;
    case 0xFF4F: case 0xFF68: case 0xFF69: case 0xFF6A: case 0xFF6B:
        return ppu_.read(addr);
    default: return 0xFF;
    }
}

void Bus::write_color_io(u16 addr, u8 value) {
    switch (addr) {
    case 0xFF4D: speed_switch_armed_ = value & 0x01; break;
    case 0xFF51: hdma_source_ = static_cast<u16>((hdma_source_ & 0x00FF) | (value << 8)); break;
    case 0xFF52: hdma_source_ = static_cast<u16>((hdma_source_ & 0xFF00) | (value & 0xF0)); break;
    case 0xFF53: hdma_dest_ = static_cast<u16>((hdma_dest_ & 0x00FF) | ((value & 0x1F) << 8)); break;
    case 0xFF54: hdma_dest_ = static_cast<u16>((hdma_dest_ & 0xFF00) | (value & 0xF0)); break;
    case 0xFF55: start_hdma(value); break;
    case 0xFF70: wram_bank_ = value & 0x07; break;
    case 0xFF4F: case 0xFF68: case 0xFF69: case 0xFF6A: case 0xFF6B:
        ppu_.write(addr, value);
        break;
    }
}
```

Reading KEY1 combines the current speed in bit 7, the armed flag in bit 0 and ones in the six unused bits. Reading HDMA5 returns the number of blocks remaining minus one, with bit 7 clear while a horizontal blank transfer is running and set otherwise. OPRI reads as the value the boot ROM leaves for a colour game. The work RAM bank register has five unused bits.

On the write side, the four address registers of the transfer engine each update half of a 16-bit value. The low four bits of both addresses are ignored, because transfers work in 16-byte blocks, and only five bits of the destination's high byte are used, because the destination is always inside video RAM. The video RAM bank and palette registers are forwarded to the PPU.

### Double Speed

A game can double the CPU clock. It writes 1 to bit 0 of KEY1 to arm the switch and executes `STOP`. The CPU resumes at twice the speed, and bit 7 of KEY1 reports the new state. Repeating the sequence switches back.

In double speed the CPU, the timer, the serial port and OAM DMA run twice as fast. The PPU and the APU do not: the screen still refreshes 59.73 times a second and notes keep their pitch. In a cycle-ticked design that takes one change. An M-cycle is still the unit in which the CPU and its close companions advance, but it now stands for two dots of PPU and APU time instead of four.

Replace `Bus::tick`, and add `try_speed_switch` after `tick_dma`:

```cpp
void Bus::tick() {
    ++cycles_;
    timer_.tick();
    serial_.tick();
    tick_dma();

    const int dots = double_speed_ ? 2 : 4;
    for (int dot = 0; dot < dots; ++dot) ppu_.tick();
    apu_.tick(dots);

    if (ppu_.take_hblank_started() && hdma_active_) copy_hdma_block();
}
```

```cpp
void Bus::try_speed_switch() {
    if (model_ != Model::Cgb || !speed_switch_armed_) return;
    speed_switch_armed_ = false;
    double_speed_ = !double_speed_;
    timer_.write(0xFF04, 0);
}
```

`tick` advances the PPU by two or four dots and passes the same count to the audio unit. The last line belongs to the transfer engine and is explained in the next section.

`try_speed_switch` does nothing unless the console is a CGB and a switch has been armed. Otherwise it disarms, flips the speed and resets the divider, which `STOP` always does.

The CPU calls it from the `STOP` instruction. In `Cpu::execute`, replace that case:

```cpp
    case 0x10:
        ++reg_.pc;
        bus_.try_speed_switch();
        break;
```

Two consequences follow from the speed change. In double speed a frame takes twice as many M-cycles, so nothing may assume 17,556 per frame. And the timer, which counts M-cycles, runs twice as fast in real time, exactly as on hardware; games that switch speed adjust their timer settings to match.

### The Video RAM Transfer Engine

Loading graphics is the bottleneck of a colour game, which may have twice the tile data and an attribute map to fill. The CGB adds a second copy engine, usually called HDMA, that moves data from ROM or RAM into video RAM in blocks of 16 bytes, far faster than a CPU loop.

| Register | Function |
|---|---|
| HDMA1, HDMA2 | Source address, high and low byte |
| HDMA3, HDMA4 | Destination address within video RAM, high and low byte |
| HDMA5 | Writing starts a transfer of `(value & 0x7F) + 1` blocks; bit 7 selects the mode |

| Mode | Behaviour |
|---|---|
| General purpose (bit 7 clear) | The whole transfer happens at once and the CPU is paused until it completes. |
| Horizontal blank (bit 7 set) | One block is copied at the start of each horizontal blank on visible lines, with the CPU paused for the duration of each block. |

The second mode is the clever one. Video RAM is only writable during blanking periods, and vertical blank is short. By sending 16 bytes in every horizontal blank, a game can stream more than 2 KiB of new tile data per frame without ever touching video RAM while it is locked.

Copying a block takes the same real time at either CPU speed, which is 8 M-cycles at normal speed and 16 at double speed. A horizontal blank transfer can be cancelled by writing HDMA5 with bit 7 clear while it is running.

Add these two functions to `bus.cpp`, after `try_speed_switch`:

```cpp
void Bus::start_hdma(u8 value) {
    if (hdma_active_ && !(value & 0x80)) {
        hdma_active_ = false;
        return;
    }

    hdma_blocks_ = value & 0x7F;
    if (value & 0x80) {
        hdma_active_ = true;
        if (ppu_.in_hblank()) copy_hdma_block();
        return;
    }

    const int blocks = hdma_blocks_ + 1;
    for (int block = 0; block < blocks; ++block) copy_hdma_block();
}

void Bus::copy_hdma_block() {
    for (int i = 0; i < 0x10; ++i) {
        const u16 dest = static_cast<u16>(0x8000 | (hdma_dest_ & 0x1FFF));
        ppu_.write_vram_dma(dest, read(hdma_source_));
        ++hdma_source_;
        ++hdma_dest_;
    }

    if (hdma_blocks_ == 0) {
        hdma_blocks_ = 0x7F;
        hdma_active_ = false;
    } else {
        --hdma_blocks_;
    }

    const int stall = double_speed_ ? 16 : 8;
    for (int cycle = 0; cycle < stall; ++cycle) tick();
}
```

`start_hdma` handles a write to HDMA5. The first test is the cancel case: a transfer is running and the new value has bit 7 clear. The remaining count is left alone, so a later read reports how much was left with bit 7 set.

Otherwise the block count is stored. For a horizontal blank transfer the engine is switched on, and if the PPU is in horizontal blank at this very moment the first block is copied straight away. For a general-purpose transfer every block is copied in a loop.

`copy_hdma_block` moves 16 bytes. The destination is forced into video RAM by keeping 13 bits of the address and setting the top bits to `0x8000`, and the write uses the PPU's unchecked path into the currently selected bank. After the block, the remaining count is decremented; when the last block has gone, the count becomes `0x7F` and the engine switches off, so HDMA5 reads `0xFF`.

The final loop is how the CPU pause is modelled. The CPU is not running during a transfer, but the rest of the machine is, so the bus advances the machine by 8 or 16 M-cycles before returning. For a general-purpose transfer the bus is inside a write that the CPU requested, and the CPU simply does not get control back until the transfer has finished.

For horizontal blank transfers the call comes from the last line of `Bus::tick`: when the PPU reports that a visible line has just entered horizontal blank and the engine is on, one block is copied. That makes `tick` call `copy_hdma_block`, which calls `tick` again. The recursion is safe because the outer call has finished all of its own work by then, and it cannot nest further because the next horizontal blank is more than a hundred M-cycles away. `take_hblank_started` is the left operand of the `&&` so that the PPU's flag is collected on every tick, whether or not a transfer is active.

### The Machine

In `gameboy.hpp`, the constructor gains a parameter:

```cpp
    explicit GameBoy(Cartridge cartridge, std::span<const u8> boot_rom = {}, bool allow_color = true);
```

Replace the three functions in `gameboy.cpp`:

```cpp
GameBoy::GameBoy(Cartridge cartridge, std::span<const u8> boot_rom, bool allow_color)
    : cartridge_(std::move(cartridge)),
      bus_(cartridge_, allow_color && cartridge_.header().supports_color ? Model::Cgb : Model::Dmg),
      cpu_(bus_) {
    if (boot_rom.size() >= 0x100) {
        bus_.map_boot_rom(boot_rom);
    } else {
        apply_post_boot_state();
    }
}
```

The model is decided in the initialiser of `bus_`. By that point `cartridge_` has been constructed, so its header can be read safely; reading the header of the `cartridge` parameter here would be a bug, because it has just been moved from. A colour-capable cartridge gets the colour model unless the caller passes `false` for `allow_color`, which lets a frontend offer "play in monochrome" for games that support both consoles.

```cpp
void GameBoy::apply_post_boot_state() {
    if (bus_.model() == Model::Cgb) {
        cpu_.registers() = {.a = 0x11, .f = 0x80, .b = 0x00, .c = 0x00, .d = 0xFF,
                            .e = 0x56, .h = 0x00, .l = 0x0D, .sp = 0xFFFE, .pc = 0x0100};
    } else {
        cpu_.registers() = {.a = 0x01, .f = 0xB0, .b = 0x00, .c = 0x13, .d = 0x00,
                            .e = 0xD8, .h = 0x01, .l = 0x4D, .sp = 0xFFFE, .pc = 0x0100};
    }
    bus_.timer().set_divider(0xABCC);
    bus_.interrupts().flags = 0x01;

    static constexpr std::array<std::pair<u16, u8>, 7> kWrites{{
        {0xFF26, 0x80}, {0xFF11, 0x80}, {0xFF12, 0xF3}, {0xFF25, 0xF3},
        {0xFF24, 0x77}, {0xFF47, 0xFC}, {0xFF40, 0x91},
    }};
    for (const auto& [addr, value] : kWrites) bus_.write(addr, value);
}
```

The CPU registers after the colour boot ROM differ from the monochrome ones, most importantly A, which holds `0x11`. The hardware writes that follow are the same for both models.

```cpp
void GameBoy::run_frame() {
    const u64 frame_cycles = bus_.double_speed() ? kCyclesPerFrame * 2 : kCyclesPerFrame;
    const u64 deadline = bus_.cycles() + frame_cycles;
    while (bus_.cycles() < deadline) {
        cpu_.step();
        if (bus_.ppu().take_frame_ready()) break;
    }
}
```

The safety deadline doubles in double speed, since a frame then lasts twice as many M-cycles.

### The Frontend

The frontend loses its palette table and gains a conversion function. In `main.cpp`, replace the `kPalette` constant with:

```cpp
constexpr gb::u32 to_xrgb8888(gb::u16 color) {
    const auto widen = [](gb::u32 channel) { return (channel << 3) | (channel >> 2); };
    const gb::u32 red = widen(color & 0x1F);
    const gb::u32 green = widen((color >> 5) & 0x1F);
    const gb::u32 blue = widen((color >> 10) & 0x1F);
    return (red << 16) | (green << 8) | blue;
}
```

Each five-bit channel is widened to eight bits. Shifting left by three alone would map the brightest value, 31, to 248 instead of 255; copying the top three bits into the bottom fills the range evenly, so that 0 maps to 0 and 31 maps to 255. The three channels are then packed into the `0x00RRGGBB` layout of the texture.

In the main loop, the two lines that fill the pixel array become:

```cpp
        const auto frame = gameboy.bus().ppu().framebuffer();
        for (std::size_t i = 0; i < pixels.size(); ++i) pixels[i] = to_xrgb8888(frame[i]);
```

Nothing else in the frontend changes. Colour games and monochrome games take the same path.

Displayed this way, colour games look vivid, often garishly so. The CGB's screen was a reflective LCD with no backlight and washed-out primaries, and artists chose their palettes to look right on it. Many emulators therefore offer a colour-correction option. A widely used approximation mixes a little of each channel into the others and lowers the peak brightness:

```cpp
constexpr gb::u32 to_xrgb8888_corrected(gb::u16 color) {
    const int red = color & 0x1F;
    const int green = (color >> 5) & 0x1F;
    const int blue = (color >> 10) & 0x1F;

    const int r = std::min(960, red * 26 + green * 4 + blue * 2) >> 2;
    const int g = std::min(960, green * 24 + blue * 8) >> 2;
    const int b = std::min(960, red * 6 + green * 4 + blue * 22) >> 2;
    return static_cast<gb::u32>((r << 16) | (g << 8) | b);
}
```

It needs `<algorithm>` for `std::min`. Whether to use it is a matter of taste, which is why it belongs in the frontend and not in the core.

### Screenshots in Colour

The test runner wrote greyscale images. Replace `write_screenshot` in `gbtest.cpp`:

```cpp
void write_screenshot(gb::GameBoy& gameboy, const std::string& path) {
    std::ofstream file(path, std::ios::binary);
    file << "P6\n" << gb::Ppu::kWidth << ' ' << gb::Ppu::kHeight << "\n255\n";
    for (const gb::u16 color : gameboy.bus().ppu().framebuffer()) {
        for (int shift = 0; shift <= 10; shift += 5) {
            const int channel = (color >> shift) & 0x1F;
            file.put(static_cast<char>((channel << 3) | (channel >> 2)));
        }
    }
}
```

The format changes from PGM to PPM, which is the same idea with three bytes per pixel: red, green, blue. The inner loop extracts the channels at bit offsets 0, 5 and 10, which is that order, and widens each to eight bits.

The usage message in `main` changes its example file name to match:

```cpp
        std::cerr << "usage: gbtest <rom.gb> [--seconds N] [--trace] [--screenshot out.ppm]\n";
```

### Testing Colour

The test helper needs a way to build a colour cartridge. Replace `tests/support.hpp`:

```cpp
#pragma once

#include <initializer_list>
#include <memory>
#include <vector>

#include "core/gameboy.hpp"

inline std::unique_ptr<gb::GameBoy> make_machine(std::initializer_list<gb::u8> program,
                                                 bool color = false) {
    std::vector<gb::u8> rom(0x8000, 0x00);
    if (color) rom[0x0143] = 0x80;
    std::size_t addr = 0x0150;
    for (const gb::u8 byte : program) rom[addr++] = byte;

    auto machine = std::make_unique<gb::GameBoy>(gb::Cartridge::from_bytes(std::move(rom)).value());
    machine->cpu().registers().pc = 0x0150;
    machine->cpu().registers().sp = 0xD000;
    return machine;
}
```

Setting header byte `0x0143` to `0x80` is all it takes for the machine to choose the colour model.

Add `tests/test_color.cpp`:

```cpp
#include <catch2/catch_test_macros.hpp>

#include "core/ppu.hpp"
#include "support.hpp"

TEST_CASE("palette data writes advance the index when asked to", "[color]") {
    gb::PaletteMemory memory;

    memory.write_index(0x80);
    memory.write_data(0x1F);
    memory.write_data(0x7C);
    REQUIRE(memory.color(0, 0) == 0x7C1F);
    REQUIRE(memory.read_index() == 0xC2);

    memory.write_index(0xBF);
    memory.write_data(0x00);
    REQUIRE(memory.read_index() == 0xC0);

    memory.write_index(0x02);
    memory.write_data(0x55);
    REQUIRE(memory.read_index() == 0x42);
}

TEST_CASE("work RAM banks are independent and bank 0 selects bank 1", "[color]") {
    auto machine = make_machine({}, true);
    gb::Bus& bus = machine->bus();

    bus.write(0xFF70, 2);
    bus.write(0xD000, 0x22);
    bus.write(0xFF70, 3);
    bus.write(0xD000, 0x33);
    bus.write(0xFF70, 0);
    bus.write(0xD000, 0x11);

    bus.write(0xFF70, 2);
    REQUIRE(bus.read(0xD000) == 0x22);
    REQUIRE(bus.read(0xF000) == 0x22);
    bus.write(0xFF70, 1);
    REQUIRE(bus.read(0xD000) == 0x11);
    REQUIRE(bus.read(0xFF70) == 0xF9);
}

TEST_CASE("colour registers are absent on the original model", "[color]") {
    auto machine = make_machine({});
    gb::Bus& bus = machine->bus();

    bus.write(0xFF70, 2);
    bus.write(0xFF4F, 1);

    REQUIRE(bus.read(0xFF70) == 0xFF);
    REQUIRE(bus.read(0xFF4F) == 0xFF);
    REQUIRE(bus.read(0xFF4D) == 0xFF);
}

TEST_CASE("STOP switches speed only when armed", "[color]") {
    auto machine = make_machine({0x10, 0x00, 0x3E, 0x01, 0xE0, 0x4D, 0x10, 0x00}, true);
    gb::Bus& bus = machine->bus();

    machine->step();
    REQUIRE_FALSE(bus.double_speed());
    REQUIRE(bus.read(0xFF4D) == 0x7E);

    machine->step();
    machine->step();
    REQUIRE(bus.read(0xFF4D) == 0x7F);

    machine->step();
    REQUIRE(bus.double_speed());
    REQUIRE(bus.read(0xFF4D) == 0xFE);
}

TEST_CASE("a general-purpose transfer copies its blocks and stalls the CPU", "[color]") {
    auto machine = make_machine({}, true);
    gb::Bus& bus = machine->bus();
    bus.write(0xFF40, 0x00);
    for (int i = 0; i < 32; ++i) bus.write(static_cast<gb::u16>(0xC000 + i), static_cast<gb::u8>(0x40 + i));

    bus.write(0xFF51, 0xC0);
    bus.write(0xFF52, 0x00);
    bus.write(0xFF53, 0x00);
    bus.write(0xFF54, 0x00);
    const gb::u64 before = bus.cycles();
    bus.write(0xFF55, 0x01);

    REQUIRE(bus.cycles() - before == 16);
    REQUIRE(bus.read(0x8000) == 0x40);
    REQUIRE(bus.read(0x801F) == 0x5F);
    REQUIRE(bus.read(0xFF55) == 0xFF);
}

TEST_CASE("a horizontal blank transfer moves one block per scanline", "[color]") {
    auto machine = make_machine({}, true);
    gb::Bus& bus = machine->bus();
    bus.write(0xFF40, 0x00);
    bus.write(0xFF40, 0x91);
    for (int i = 0; i < 30; ++i) bus.tick();

    bus.write(0xFF51, 0xC0);
    bus.write(0xFF52, 0x00);
    bus.write(0xFF53, 0x00);
    bus.write(0xFF54, 0x00);
    bus.write(0xFF55, 0x82);
    REQUIRE(bus.read(0xFF55) == 0x02);

    for (int i = 0; i < 114; ++i) bus.tick();
    REQUIRE(bus.read(0xFF55) == 0x01);

    for (int i = 0; i < 114 * 2; ++i) bus.tick();
    REQUIRE(bus.read(0xFF55) == 0xFF);
}
```

Six tests, one per mechanism.

The palette test checks storage, the auto-increment wrap from 63 to 0 and the case where auto-increment is off. It needs no machine at all, because `PaletteMemory` is self-contained.

The work RAM test writes a different value to the same address in three banks and reads them back, including through echo RAM and through the bank 0 alias.

The third test is the guard for everything else: on the original model, the colour registers must not exist.

The speed test runs a small program: `STOP` while unarmed, which must do nothing, then arm and `STOP` again.

The last two tests cover the transfer engine. The general-purpose test checks the copied bytes, the final status and that exactly 16 M-cycles passed for two blocks. The horizontal blank test starts a three-block transfer early in a scanline and steps the bus one scanline at a time, watching the remaining count fall.

Register the new file in `CMakeLists.txt`:

```cmake
    add_executable(unit_tests tests/test_cpu.cpp tests/test_timer.cpp tests/test_color.cpp)
```

For the renderer, the colour counterpart of the `dmg-acid2` image is `cgb-acid2`, by the same author. It exercises tile attributes, both video RAM banks, the priority rules and the master priority bit in a single picture. Run it through `gbtest` with `--screenshot` and compare the result with the reference image in its repository.

After that, try real software in this order: a game that supports both consoles, which should now appear in colour; then a colour-only game; then one known to use double speed and horizontal blank transfers.

### What Is Not Modelled

The implementation covers everything colour games rely on in normal operation. As with the original console, hardware has further details that a precision-focused emulator adds.

| Behaviour | Description |
|---|---|
| Compatibility mode | A monochrome game on colour hardware gets palettes chosen by the boot ROM from a table keyed on the game's title. |
| Speed switch pause | The CPU stops for roughly two thousand M-cycles while the clock changes. |
| Transfers and `HALT` | Horizontal blank transfers do not run while the CPU is halted. |
| Palette access during drawing | The palette data registers are inaccessible in mode 3, as video RAM is. |
| Infrared port | RP reads as "no signal" here. A few games use it to exchange data. |
| Undocumented registers | `0xFF72`–`0xFF77` include two that expose the audio channels' current digital outputs. |
| Fast serial clock | Bit 1 of SC selects a higher transfer rate. |
| Audio differences | The colour console's output filter and some trigger behaviours differ slightly from the original's. |
| Larger mappers | A few late cartridges use mapper variants with more RAM banks than the ones implemented here. |

Each of these is a contained project of the kind described in the accuracy chapter: find the test, read the documentation, write a failing unit test, model the mechanism.


## Engineering Beyond the Core

A core that passes tests is the foundation of an emulator, not the whole of it. This chapter covers the features and practices that turn a correct core into software people rely on.

### Save States

A save state is a snapshot of the entire machine that can be restored later. Since the core is deterministic and self-contained, a state is simply every member variable of every component, written out in a fixed order.

The elegant way to implement this is one function per component that lists its fields, used for both saving and loading. The trick is to make that function a template over an "archive" type.

```cpp
class StateWriter {
public:
    template <typename T>
        requires std::is_trivially_copyable_v<T>
    void field(const T& value) {
        const auto* bytes = reinterpret_cast<const u8*>(&value);
        buffer_.insert(buffer_.end(), bytes, bytes + sizeof(T));
    }

    std::vector<u8> take() { return std::move(buffer_); }

private:
    std::vector<u8> buffer_;
};

class StateReader {
public:
    explicit StateReader(std::span<const u8> data) : data_(data) {}

    template <typename T>
        requires std::is_trivially_copyable_v<T>
    void field(T& value) {
        if (data_.size() < sizeof(T)) {
            failed_ = true;
            return;
        }
        std::memcpy(&value, data_.data(), sizeof(T));
        data_ = data_.subspan(sizeof(T));
    }

    bool ok() const { return !failed_; }

private:
    std::span<const u8> data_;
    bool failed_ = false;
};
```

Both classes expose a `field` function. The writer appends the bytes of a value to a buffer; the reader copies bytes out of a buffer into a value. The `requires` clause restricts them to trivially copyable types, such as integers, booleans, enumerations and `std::array` of those, for which a byte copy is meaningful.

A component then describes itself once:

```cpp
template <typename Archive>
void Timer::serialize(Archive& archive) {
    archive.field(counter_);
    archive.field(tima_);
    archive.field(tma_);
    archive.field(tac_);
    archive.field(overflow_);
    archive.field(reloading_);
}
```

Called with a `StateWriter` it saves; called with a `StateReader` it loads. Because one function serves both directions, the order of fields can never fall out of sync.

Several rules keep save states robust:

- **Never serialise references or pointers.** They are wiring, not state, and are re-established by construction.
- **Do not include the ROM.** Store a hash of it instead and refuse to load a state made with a different game.
- **Do include** external RAM, mapper registers, and everything in the PPU and APU, including half-finished counters. A state taken mid-scanline must resume mid-scanline.
- **Start with a magic number and a version.** When you add a field, bump the version and handle old files deliberately.
- **Decide on portability.** Raw byte copies depend on the host's byte order and type sizes. Fixed-width types remove the size problem; if states must move between architectures, write multi-byte values in a defined byte order.

### Rewind and Fast Forward

Fast forward is free: skip the frame-pacing sleep and discard audio, as the frontend already does while Tab is held.

Rewind is built on save states. Capture a state into a ring buffer every frame or every few frames, and when the user holds the rewind key, pop states and restore them instead of emulating forward. The cost is memory. A raw state is a few tens of kilobytes, so a minute of per-frame history is over a hundred megabytes. Consecutive states are almost identical, though, so storing each as the XOR difference from its predecessor and run-length encoding the long runs of zeros shrinks it by an order of magnitude or more.

### Determinism

A deterministic core, given the same ROM, the same initial state and the same sequence of inputs, produces exactly the same frames and samples every time. The core in this guide has that property with one exception: the MBC3 clock reads host time. Passing a clock source into the cartridge, instead of reading the system clock directly, removes it.

Determinism is worth protecting because of what it enables:

- **Input movies.** Record only the buttons pressed on each frame and replay them to reproduce an entire session.
- **Regression tests.** Run a recorded input sequence for ten thousand frames and compare a hash of the final frame buffer against a stored value. Any unintended behavioural change fails the test.
- **Bug reports.** A state plus an input log reproduces a problem exactly.
- **Network play.** Rollback and lockstep protocols both require every peer to compute identical results.

### Performance

The design in this guide is not optimised, and it does not need to be. On a single modest cloud CPU core it ran the test scenes at roughly eighteen times real speed. Before changing anything for speed, measure. Use a sampling profiler such as `perf` on Linux, Instruments on macOS or the Visual Studio profiler, on a release build, and let it tell you where the time goes. Intuition about hot spots is wrong often enough to be dangerous.

When you do measure, expect the profile to be dominated by the per-dot PPU tick and the per-cycle APU tick, not the CPU decoder. The following techniques are listed roughly in order of payoff.

| Technique | Idea |
|---|---|
| Batch the PPU | Give `Ppu::tick` a dot count. If no mode boundary falls within the batch, add to the counter and return. |
| Lazy synchronisation | Let each component remember the cycle it was last updated to and catch up only when something observes it: a register access, or a scheduled event such as the next interrupt it can raise. |
| Event scheduler | The generalisation of the above: a sorted list of future events drives everything, and the CPU runs uninterrupted between them. |
| Faster bus dispatch | Replace the comparison chain with a table indexed by the high byte of the address. |
| Tile caching | Decode tiles into one-byte-per-pixel form when video RAM is written instead of when it is drawn. |
| Build settings | Release mode, link-time optimisation and profile-guided optimisation are worth tens of percent for no code changes. |

Lazy synchronisation and scheduling are where the large factors are, and they are also where timing bugs breed. Keep the simple cycle-ticked build available as a reference, and compare the two frame by frame.

### Portability

Because the core depends only on the standard library, it travels well.

- **WebAssembly.** Emscripten compiles the core and an SDL frontend to run in a browser with little or no change to the source.
- **Libretro.** Wrapping the core in the libretro API, a few dozen C functions, makes it run inside RetroArch on almost every platform ever made, with shaders, netplay and controller handling provided.
- **Embedded devices.** A core with no heap allocation after start-up and no floating point in its hot path runs on microcontrollers and handhelds. The audio path here uses floats; a fixed-point version is a small change.

### Code Quality and Automation

Treat the emulator like production software.

- **Formatting.** Adopt `clang-format` with a checked-in configuration and never argue about style again.
- **Static analysis.** `clang-tidy` catches real bugs: narrowing conversions, uninitialised members, suspicious copies.
- **Warnings.** The build already enables a strict set. Consider adding `-Wconversion`. It flags every implicit narrowing, which in emulator code means many explicit casts, but each one is a place where you decided what happens to the upper bits.
- **Continuous integration.** A workflow that builds on Linux, macOS and Windows and runs the unit tests and test ROMs on every commit will catch regressions the day they are introduced. Add a sanitizer job.
- **Fuzzing.** The ROM loader parses untrusted files, and the core indexes memory with values a ROM controls. A fuzzer feeds it millions of malformed inputs and reports any crash.

A fuzz target is a single function:

```cpp
#include <cstddef>
#include <cstdint>
#include <vector>

#include "core/gameboy.hpp"

extern "C" int LLVMFuzzerTestOneInput(const std::uint8_t* data, std::size_t size) {
    auto cartridge = gb::Cartridge::from_bytes(std::vector<gb::u8>(data, data + size));
    if (!cartridge) return 0;

    gb::GameBoy gameboy(std::move(*cartridge));
    for (int frame = 0; frame < 4; ++frame) {
        gameboy.run_frame();
        gameboy.bus().apu().samples().clear();
    }
    return 0;
}
```

Built with Clang's `-fsanitize=fuzzer,address,undefined`, this treats arbitrary bytes as a ROM, loads it and runs a few frames. Any out-of-bounds access or undefined operation anywhere in the core stops the run with the offending input saved to disk.

## Where to Go Next

### Milestones

A suggested path from the emulator in this guide to an expert-level one. Each step is a self-contained project.

1. Pass the full `cpu_instrs`, `instr_timing`, `mem_timing` and `halt_bug` ROMs, and match the `dmg-acid2` reference image.
2. Add a debugger: breakpoints, stepping, memory and tile viewers.
3. Template the CPU over its bus and pass the SingleStepTests suite.
4. Persist the MBC3 clock and add periodic saving.
5. Add save states, then rewind.
6. Implement the audio quirks until `dmg_sound` passes.
7. Replace the scanline renderer with a pixel FIFO; work through the Mooneye PPU tests and the Mealybug Tearoom images.
8. Match the `cgb-acid2` reference image, then work through the list of unmodelled behaviours at the end of the Game Boy Color chapter, starting with compatibility mode.
9. Add link cable emulation between two instances, then over a network.
10. Port the core to the web or to libretro.
11. Introduce a scheduler and measure the speed-up while keeping every test green.

### Other Systems

Everything here transfers. Natural next machines:

| System | What is new |
|---|---|
| NES | A 6502 CPU, a PPU with similar ideas and different quirks, and a huge variety of mappers |
| Game Boy Advance | A 32-bit ARM CPU with two instruction sets, bitmap and affine graphics modes, DMA and timers that matter far more |
| Master System and Game Gear | A true Z80, which will show you exactly what the SM83 left out |
| CHIP-8 | A weekend project, useful for teaching the basics to someone else |

### References

These are the sources the emulation community itself relies on.

| Resource | What it is |
|---|---|
| Pan Docs, `https://gbdev.io/pandocs/` | The primary hardware reference: every register, timing and known quirk |
| gbdev.io, `https://gbdev.io` | Community hub linking documentation, tools and forums |
| Game Boy: Complete Technical Reference by Gekkio, `https://gekkio.fi/files/gb-docs/gbctr.pdf` | A rigorous, cycle-level description of the CPU and core hardware |
| Opcode tables, `https://gbdev.io/gb-opcodes/optables/` | Every opcode with length, timing and flags |
| The Ultimate Game Boy Talk by Michael Steil | A one-hour conference talk covering the whole machine |
| Test ROM collection, `https://github.com/c-sp/gameboy-test-roms` | Prebuilt copies of the major test suites |
| Mooneye Test Suite, `https://github.com/Gekkio/mooneye-test-suite` | Precision hardware tests with source |
| dmg-acid2, `https://github.com/mattcurrie/dmg-acid2` | The PPU rendering test, with a guide to its failure modes |
| cgb-acid2, `https://github.com/mattcurrie/cgb-acid2` | The same test for Game Boy Color rendering |
| SingleStepTests, `https://github.com/SingleStepTests/sm83` | Per-instruction JSON tests |
| Gameboy Doctor, `https://github.com/robert/gameboy-doctor` | Trace comparison tool for CPU bring-up |
| SameBoy, `https://github.com/LIJI32/SameBoy` | A highly accurate open-source emulator; reading its source settles many questions |
| RGBDS, `https://rgbds.gbdev.io` | The standard assembler, for writing your own test programs |
| SDL documentation, `https://wiki.libsdl.org/SDL3/` | API reference for the frontend library |

Writing small test programs of your own in assembly is the final skill. When the documentation is silent on some behaviour, the people who find the answer are the ones who can write a ROM that measures it, run it on real hardware and encode the result as a test.

## Reference

### Opcode Map

Operands: `n` is an immediate byte, `nn` an immediate 16-bit value, `e` a signed offset byte. A dash marks an unused opcode that locks the CPU.

| | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 |
|---|---|---|---|---|---|---|---|---|
| **0x** | NOP | LD BC,nn | LD (BC),A | INC BC | INC B | DEC B | LD B,n | RLCA |
| **1x** | STOP | LD DE,nn | LD (DE),A | INC DE | INC D | DEC D | LD D,n | RLA |
| **2x** | JR NZ,e | LD HL,nn | LD (HL+),A | INC HL | INC H | DEC H | LD H,n | DAA |
| **3x** | JR NC,e | LD SP,nn | LD (HL-),A | INC SP | INC (HL) | DEC (HL) | LD (HL),n | SCF |
| **4x** | LD B,B | LD B,C | LD B,D | LD B,E | LD B,H | LD B,L | LD B,(HL) | LD B,A |
| **5x** | LD D,B | LD D,C | LD D,D | LD D,E | LD D,H | LD D,L | LD D,(HL) | LD D,A |
| **6x** | LD H,B | LD H,C | LD H,D | LD H,E | LD H,H | LD H,L | LD H,(HL) | LD H,A |
| **7x** | LD (HL),B | LD (HL),C | LD (HL),D | LD (HL),E | LD (HL),H | LD (HL),L | HALT | LD (HL),A |
| **8x** | ADD A,B | ADD A,C | ADD A,D | ADD A,E | ADD A,H | ADD A,L | ADD A,(HL) | ADD A,A |
| **9x** | SUB B | SUB C | SUB D | SUB E | SUB H | SUB L | SUB (HL) | SUB A |
| **Ax** | AND B | AND C | AND D | AND E | AND H | AND L | AND (HL) | AND A |
| **Bx** | OR B | OR C | OR D | OR E | OR H | OR L | OR (HL) | OR A |
| **Cx** | RET NZ | POP BC | JP NZ,nn | JP nn | CALL NZ,nn | PUSH BC | ADD A,n | RST 00h |
| **Dx** | RET NC | POP DE | JP NC,nn | — | CALL NC,nn | PUSH DE | SUB n | RST 10h |
| **Ex** | LDH (n),A | POP HL | LDH (C),A | — | — | PUSH HL | AND n | RST 20h |
| **Fx** | LDH A,(n) | POP AF | LDH A,(C) | DI | — | PUSH AF | OR n | RST 30h |

| | x8 | x9 | xA | xB | xC | xD | xE | xF |
|---|---|---|---|---|---|---|---|---|
| **0x** | LD (nn),SP | ADD HL,BC | LD A,(BC) | DEC BC | INC C | DEC C | LD C,n | RRCA |
| **1x** | JR e | ADD HL,DE | LD A,(DE) | DEC DE | INC E | DEC E | LD E,n | RRA |
| **2x** | JR Z,e | ADD HL,HL | LD A,(HL+) | DEC HL | INC L | DEC L | LD L,n | CPL |
| **3x** | JR C,e | ADD HL,SP | LD A,(HL-) | DEC SP | INC A | DEC A | LD A,n | CCF |
| **4x** | LD C,B | LD C,C | LD C,D | LD C,E | LD C,H | LD C,L | LD C,(HL) | LD C,A |
| **5x** | LD E,B | LD E,C | LD E,D | LD E,E | LD E,H | LD E,L | LD E,(HL) | LD E,A |
| **6x** | LD L,B | LD L,C | LD L,D | LD L,E | LD L,H | LD L,L | LD L,(HL) | LD L,A |
| **7x** | LD A,B | LD A,C | LD A,D | LD A,E | LD A,H | LD A,L | LD A,(HL) | LD A,A |
| **8x** | ADC A,B | ADC A,C | ADC A,D | ADC A,E | ADC A,H | ADC A,L | ADC A,(HL) | ADC A,A |
| **9x** | SBC A,B | SBC A,C | SBC A,D | SBC A,E | SBC A,H | SBC A,L | SBC A,(HL) | SBC A,A |
| **Ax** | XOR B | XOR C | XOR D | XOR E | XOR H | XOR L | XOR (HL) | XOR A |
| **Bx** | CP B | CP C | CP D | CP E | CP H | CP L | CP (HL) | CP A |
| **Cx** | RET Z | RET | JP Z,nn | CB prefix | CALL Z,nn | CALL nn | ADC A,n | RST 08h |
| **Dx** | RET C | RETI | JP C,nn | — | CALL C,nn | — | SBC A,n | RST 18h |
| **Ex** | ADD SP,e | JP HL | LD (nn),A | — | — | — | XOR n | RST 28h |
| **Fx** | LD HL,SP+e | LD SP,HL | LD A,(nn) | EI | — | — | CP n | RST 38h |

### Opcode Timing

M-cycles per instruction. Two numbers mean "condition false / condition true". The `CB` prefix adds its own fetch cycle to the prefixed instruction.

| | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **0x** | 1 | 3 | 2 | 2 | 1 | 1 | 2 | 1 | 5 | 2 | 2 | 2 | 1 | 1 | 2 | 1 |
| **1x** | 1 | 3 | 2 | 2 | 1 | 1 | 2 | 1 | 3 | 2 | 2 | 2 | 1 | 1 | 2 | 1 |
| **2x** | 2/3 | 3 | 2 | 2 | 1 | 1 | 2 | 1 | 2/3 | 2 | 2 | 2 | 1 | 1 | 2 | 1 |
| **3x** | 2/3 | 3 | 2 | 2 | 3 | 3 | 3 | 1 | 2/3 | 2 | 2 | 2 | 1 | 1 | 2 | 1 |
| **4x** | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 |
| **5x** | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 |
| **6x** | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 |
| **7x** | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 |
| **8x** | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 |
| **9x** | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 |
| **Ax** | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 |
| **Bx** | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 1 |
| **Cx** | 2/5 | 3 | 3/4 | 4 | 3/6 | 4 | 2 | 4 | 2/5 | 4 | 3/4 | +1 | 3/6 | 6 | 2 | 4 |
| **Dx** | 2/5 | 3 | 3/4 | — | 3/6 | 4 | 2 | 4 | 2/5 | 4 | 3/4 | — | 3/6 | — | 2 | 4 |
| **Ex** | 3 | 3 | 2 | — | — | 4 | 2 | 4 | 4 | 1 | 4 | — | — | — | 2 | 4 |
| **Fx** | 3 | 3 | 2 | 1 | — | 4 | 2 | 4 | 3 | 2 | 4 | 1 | — | — | 2 | 4 |

Prefixed instructions take 2 M-cycles on a register, 4 on `(HL)`, and 3 for `BIT n, (HL)`.

### CB-Prefixed Opcode Layout

| Opcode range | Instruction | Varies with |
|---|---|---|
| `0x00`–`0x07` | `RLC r` | Low three bits select B, C, D, E, H, L, (HL), A |
| `0x08`–`0x0F` | `RRC r` | |
| `0x10`–`0x17` | `RL r` | |
| `0x18`–`0x1F` | `RR r` | |
| `0x20`–`0x27` | `SLA r` | |
| `0x28`–`0x2F` | `SRA r` | |
| `0x30`–`0x37` | `SWAP r` | |
| `0x38`–`0x3F` | `SRL r` | |
| `0x40`–`0x7F` | `BIT b, r` | Bits 5–3 select the bit number |
| `0x80`–`0xBF` | `RES b, r` | |
| `0xC0`–`0xFF` | `SET b, r` | |

### Unused Register Bits

Bits that do not exist read as 1. Test ROMs check these.

| Register | Address | Bits that always read 1 |
|---|---|---|
| P1 | `0xFF00` | 7–6 |
| SC | `0xFF02` | 6–1 |
| TAC | `0xFF07` | 7–3 |
| IF | `0xFF0F` | 7–5 |
| STAT | `0xFF41` | 7 |
| NR10 | `0xFF10` | 7 |
| NR30 | `0xFF1A` | 6–0 |
| NR32 | `0xFF1C` | 7, 4–0 |
| NR52 | `0xFF26` | 6–4 |
| KEY1 (colour mode) | `0xFF4D` | 6–1 |
| VBK (colour mode) | `0xFF4F` | 7–1 |
| BCPS, OCPS (colour mode) | `0xFF68`, `0xFF6A` | 6 |
| SVBK (colour mode) | `0xFF70` | 7–3 |
| Unmapped I/O | various | 7–0 |

### Source File Assembly

Listings for each file appear in this guide in the order they belong in the file. Every core source file opens `namespace gb` after its includes and closes it at the end. The table describes the monochrome emulator; the Game Boy Color chapter then replaces or adds the functions it names, and says where each addition goes.

| File | Contents, in order |
|---|---|
| `types.hpp`, `interrupts.hpp`, `joypad.hpp`, `serial.hpp` | Shown whole |
| `cartridge.hpp`, `timer.hpp`, `ppu.hpp`, `bus.hpp`, `gameboy.hpp` | Shown whole |
| `cartridge.cpp` | Includes; anonymous namespace holding the mapper classes, header parser and factory; `from_bytes`, `load`; `load_ram`, `save_ram` |
| `timer.cpp` | `tick`; `input`, `set_counter`, `detect_falling_edge`; `read`, `write` |
| `bus.cpp` | `read`; `write`; `read_io`; `write_io`; `tick`; `tick_dma`; `map_boot_rom` |
| `cpu.hpp` | Flag constants and `Registers`; `Cpu` |
| `cpu.cpp` | Bus access; stack; operand tables; flags; arithmetic; rotates; `decimal_adjust`; `service_interrupt`; `step`; `execute`; `execute_cb` |
| `ppu.cpp` | `tick`, `start_line`; `update_stat_line`; `read`; `write`; memory access; `render_scanline`; `tile_pixel`; `render_background`; `render_sprites` |
| `apu.hpp` | `LengthCounter`; `Envelope`; `SquareChannel`; `WaveChannel`; `NoiseChannel`; `Apu` |
| `apu.cpp` | Anonymous namespace with tables and `dac`; envelope; square; wave; noise; constructor; frame sequencer; sweep; `mix`; `high_pass`; `tick`; `read`; `write`, `write_square`; `set_power` |
| `gameboy.cpp` | Constructor; `apply_post_boot_state`; `run_frame` |
| `main.cpp` | Includes; anonymous namespace with RAII wrappers and helpers; `main` |
| `gbtest.cpp` | Includes; anonymous namespace with `trace_line`, `write_screenshot`, `check`; `main` |

### Glossary

| Term | Meaning |
|---|---|
| APU | Audio processing unit: the sound hardware |
| Bank | A fixed-size slice of ROM or RAM that a mapper can switch into view |
| BCD | Binary-coded decimal: one decimal digit per nibble |
| Boot ROM | The 256-byte program inside the console that runs at power-on |
| CGB | Game Boy Color |
| DAC | Digital-to-analogue converter |
| DMA | Direct memory access: hardware that copies memory without the CPU |
| DMG | The original Game Boy, from its model code "Dot Matrix Game" |
| Dot | The PPU's time unit, equal to one T-cycle |
| FIFO | First in, first out: a queue; here, the PPU's pixel queue |
| HBlank, VBlank | The idle periods after each scanline and after each frame |
| HDMA | The Game Boy Color's video RAM transfer engine |
| HRAM | High RAM, the 127 bytes at `0xFF80` |
| IME | Interrupt master enable, a flag inside the CPU |
| LFSR | Linear-feedback shift register, the noise generator |
| M-cycle | Machine cycle: four T-cycles, one bus access |
| Mapper, MBC | The cartridge chip that performs bank switching |
| MMIO | Memory-mapped input/output: hardware registers that appear as memory addresses |
| Nibble | Four bits; half a byte |
| OAM | Object attribute memory: the sprite table |
| Opcode | The byte that identifies an instruction |
| PPU | Pixel processing unit: the video hardware |
| Raster effect | A visual effect made by changing registers at chosen scanlines |
| SM83 | The CPU core inside the Game Boy's LR35902 chip |
| T-cycle | One tick of the 4.194304 MHz master clock |
| Tile | An 8 × 8 pixel pattern, the unit of Game Boy graphics |
| VRAM | Video RAM: tile data and tile maps |
| WRAM | Work RAM: the console's general-purpose memory |