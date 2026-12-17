<div align="center">

# 🚀 RISC-V Chip Design Program
## Day 2: Application Binary Interface (ABI) & Basic Verification Flow


*How software talks to hardware, and how we verify it.*

</div>

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Objectives](#2-objectives)
3. [Tools Used](#3-tools-used)
4. [Theory: ABI & Register Convention](#4-theory-abi--register-convention)
5. [Workshop Collaterals](#5-workshop-collaterals)
6. [Lab 1: Custom 1 to N Program with Assembly](#6-lab-1-custom-1-to-n-program-with-assembly)
7. [Lab 2: load.S Assembly Routine](#7-lab-2-loads-assembly-routine)
8. [Lab 3: Running on the PicoRV32 Core](#8-lab-3-running-on-the-picorv32-core)
9. [Key Takeaways](#9-key-takeaways)
10. [Acknowledgements](#10-acknowledgements)

---

## 1. Introduction

Day 1 showed how C becomes assembly. Day 2 goes deeper into the **Application Binary Interface (ABI)**, the contract that defines how registers, the stack and function calls are used so that compiled code, libraries and the OS work together.

We also look at the **basic verification flow**: running the same program on a software simulator (Spike) and on an RTL core (**PicoRV32**) to check that they behave the same.



---

## 2. Objectives

- Understand what an ABI is and why it is needed
- Learn the RISC-V register names and calling convention
- Call an assembly routine from C
- Run the program on an RTL RISC-V core
- Compare software and hardware simulation results



---

## 3. Tools Used

| Tool | Purpose |
|------|---------|
| `riscv64-unknown-elf-gcc` | Compile C and assembly |
| `riscv64-unknown-elf-objdump` | Disassemble binaries |
| `spike` | RISC-V ISA simulator |
| `iverilog` | Verilog RTL simulation |
| `PicoRV32` | Open-source RISC-V RTL core |
| Ubuntu (VirtualBox VM) | Development environment |



---

## 4. Theory: ABI & Register Convention

The ABI defines register usage, the calling convention, data sizes and alignment, and the stack layout.

| Register | ABI Name | Description | Saved by |
|----------|----------|-------------|----------|
| x0 | zero | Hard-wired zero | n/a |
| x1 | ra | Return address | Caller |
| x2 | sp | Stack pointer | Callee |
| x3 | gp | Global pointer | n/a |
| x4 | tp | Thread pointer | n/a |
| x5–x7 | t0–t2 | Temporaries | Caller |
| x8 | s0 / fp | Saved register / frame pointer | Callee |
| x9 | s1 | Saved register | Callee |
| x10–x11 | a0–a1 | Arguments / return values | Caller |
| x12–x17 | a2–a7 | Function arguments | Caller |
| x18–x27 | s2–s11 | Saved registers | Callee |
| x28–x31 | t3–t6 | Temporaries | Caller |

RISC-V is **byte-addressable** and **little-endian**.



---

## 5. Workshop Collaterals

The workshop collaterals repository was cloned to get the labs, the assembly files and the PicoRV32 scripts.

```bash
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
cd riscv_workshop_collaterals
ls
```

<img src="collaterals.png" alt="Workshop collaterals" width="700"/>


---

## 6. Lab 1: Custom 1 to N Program with Assembly

A custom C program that sums 1 to N, where the loop is done by calling an assembly function.

**Code:**

<img src="1ton_custom_code.png" alt="1ton custom code" width="700"/>

**Compile and run on Spike:**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1ton_custom.o 1ton_custom.c load.S
spike pk 1ton_custom.o
```

**Result and instruction count:**

<img src="1ton_custom%20bits.png" alt="1ton custom output" width="700"/>


---

## 7. Lab 2: load.S Assembly Routine

The assembly file is called from C and follows the ABI. Arguments arrive in `a0`–`a7` and the result is returned in `a0`.

<img src="load.s_code.png" alt="load.S code" width="700"/>


---

## 8. Lab 3: Running on the PicoRV32 Core

The same program was run on the **PicoRV32** RTL core with the provided script and `iverilog`, to confirm that the hardware gives the same result as Spike.

```bash
bash rv32im.sh
```

<img src="picorv32.png" alt="PicoRV32 simulation" width="700"/>



---

## 9. Key Takeaways

- The ABI lets separately compiled code work together
- Arguments are passed in `a0`–`a7` and results return in `a0`–`a1`
- Caller-saved and callee-saved registers prevent data being overwritten across calls
- Running the same program on Spike and on RTL is the basic verification flow



---

## 10. Acknowledgements

- **VLSI System Design (VSD)** for the program and material
- **RISC-V International** for the open ISA
- Mentors and peers for their support

<div align="center">

⭐ *Thanks for visiting!* ⭐

</div>
