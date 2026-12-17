<div align="center">

# 🚀 RISC-V Chip Design Program
## Day 1: Introduction to RISC-V ISA & GNU Compiler Toolchain

![ISA](https://img.shields.io/badge/ISA-RISC--V-blue?style=for-the-badge)
![Toolchain](https://img.shields.io/badge/Toolchain-GNU%20GCC-orange?style=for-the-badge)
![Simulator](https://img.shields.io/badge/Simulator-Spike-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Day%201-Completed-success?style=for-the-badge)

*From C code to RISC-V assembly to machine code.*

</div>

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Objectives](#2-objectives)
3. [Tools Used](#3-tools-used)
4. [Theory](#4-theory)
5. [Lab 1: Sum of 1 to N](#5-lab-1-sum-of-1-to-n)
6. [Lab 2: Optimization Levels (O1 vs Ofast)](#6-lab-2-optimization-levels-o1-vs-ofast)
7. [Lab 3: Unsigned Highest Number](#7-lab-3-unsigned-highest-number)
8. [Lab 4: Signed Highest Number](#8-lab-4-signed-highest-number)
9. [Debugging with Spike](#9-debugging-with-spike)
10. [Key Takeaways](#10-key-takeaways)
11. [Acknowledgements](#11-acknowledgements)

---

## 1. Introduction

**RISC-V** is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computing (RISC) principles. It is free to use, modular and extensible, which makes it ideal for learning and custom chip design.

Day 1 covers how a high-level **C program** is compiled into **assembly** and then **machine code**, and how to run and verify it on the **Spike** RISC-V simulator.

[⬆ Back to top](#table-of-contents)

---

## 2. Objectives

- Understand the application → compiler → assembler → hardware flow
- Compile C programs with the RISC-V GNU toolchain
- Study the generated assembly and compare optimization levels
- Understand signed and unsigned integer representation
- Run and debug programs on the Spike simulator

[⬆ Back to top](#table-of-contents)

---

## 3. Tools Used

| Tool | Purpose |
|------|---------|
| `gcc` | Compile C for the host machine |
| `riscv64-unknown-elf-gcc` | Cross-compile C for RISC-V |
| `riscv64-unknown-elf-objdump` | Disassemble the compiled binary |
| `spike` | RISC-V ISA simulator |
| `pk` | Proxy kernel used with Spike |
| Ubuntu (VirtualBox VM) | Development environment |

[⬆ Back to top](#table-of-contents)

---

## 4. Theory

### Compilation Flow

```
C Program → Compiler → Assembly → Assembler → Machine Code → RISC-V Hardware
```

### Integer Representation

| Format | Range (n bits) |
|--------|----------------|
| Unsigned | 0 to 2ⁿ − 1 |
| Signed (2's complement) | −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1 |

### Compiler Flags

| Flag | Meaning |
|------|---------|
| `-O1` | Basic optimization |
| `-Ofast` | Aggressive optimization |
| `-march=rv64i` | 64-bit base integer ISA |
| `-mabi=lp64` | LP64 ABI |

[⬆ Back to top](#table-of-contents)

---

## 5. Lab 1: Sum of 1 to N

A C program that adds the numbers from 1 to N, compiled and run first with the host GCC and then with the RISC-V toolchain.

```bash
gcc sum1ton.c -o sum1ton
./sum1ton

riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
spike pk sum1ton.o
```

**Source code:**

<img src="sum1ton.png" alt="sum1ton code" width="700"/>

**Output:**

<img src="sum1ton_result.png" alt="sum1ton result" width="700"/>

[⬆ Back to top](#table-of-contents)

---

## 6. Lab 2: Optimization Levels (O1 vs Ofast)

The program was compiled with `-O1` and `-Ofast`, and the disassembly was compared to see how many instructions each level generates.

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
riscv64-unknown-elf-objdump -d sum1ton.o | less

riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

**`-O1` result:**

<img src="sum1ton_O1_no.of%20bits%20.png" alt="O1 instruction count" width="700"/>

**`-Ofast` result:**

<img src="sum1ton_Ofast_no.of%20bits.png" alt="Ofast instruction count" width="700"/>

| Flag | Instructions in `main` |
|------|------------------------|
| `-O1` | *(fill from screenshot)* |
| `-Ofast` | *(fill from screenshot)* |

[⬆ Back to top](#table-of-contents)

---

## 7. Lab 3: Unsigned Highest Number

A program that finds the highest value an unsigned 64-bit integer can hold: **2⁶⁴ − 1 = 18446744073709551615**.

**Code:**

<img src="unsignedHighestnumber_code.png" alt="unsigned highest code" width="700"/>

**Output:**

<img src="unsignedHighestnumber.png" alt="unsigned highest output" width="700"/>

[⬆ Back to top](#table-of-contents)

---

## 8. Lab 4: Signed Highest Number

A program that finds the highest value a signed 64-bit integer can hold: **2⁶³ − 1 = 9223372036854775807**.

**Code:**

<img src="signedHighest_code.png" alt="signed highest code" width="700"/>

**Output:**

<img src="signedHeighest.png" alt="signed highest output" width="700"/>

[⬆ Back to top](#table-of-contents)

---

## 9. Debugging with Spike

Spike's interactive debug mode lets us step through the program and inspect registers and the program counter.

```bash
spike -d pk sum1ton.o
```

<img src="debugging.png" alt="Spike debugging" width="700"/>

[⬆ Back to top](#table-of-contents)

---

## 10. Key Takeaways

- The compiler turns C into ISA-specific assembly, which the assembler turns into machine code
- Optimization flags change instruction count and generated code
- Signed and unsigned types have different ranges due to 2's complement
- Spike lets us run and debug RISC-V programs without hardware

[⬆ Back to top](#table-of-contents)

---

## 11. Acknowledgements

- **VLSI System Design (VSD)** for the program and material
- **RISC-V International** for the open ISA
- Mentors and peers for their support

<div align="center">

⭐ *Thanks for visiting!* ⭐

</div>
