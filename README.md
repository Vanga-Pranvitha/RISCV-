# RISC-V Workshop: Day 1 and Day 2

This repository contains my notes and lab work from the first two days of a RISC-V system design workshop. The exercises move from the RISC-V instruction set and software toolchain to ABI-based function calls and a basic processor verification flow.

## Repository contents

| Folder | Main topics | Detailed notes |
| --- | --- | --- |
| `RV Day1` | RISC-V ISA, GNU compiler toolchain, Spike, assembly inspection, integer representation | [Open the Day 1 README](RV%20Day1/README.md) |
| `RV Day2` | ABI, register conventions, C-to-assembly calls, PicoRV32 verification | [Open the Day 2 README](RV%20Day2/README.md) |

## Day 1 — ISA and GNU toolchain

Day 1 introduces the RISC-V Instruction Set Architecture and the path from C source code to target machine instructions. The labs include:

- RISC-V terms, base integer ISA variants, and the software-to-hardware flow.
- A C program that adds the integers from 1 to N, built with native GCC.
- Cross-compilation with the RISC-V GNU toolchain and comparison of optimization settings.
- Disassembly with `objdump` and execution with Spike and the Proxy Kernel (`pk`).
- Register and stack inspection during simulator debugging.
- Signed and unsigned integer ranges, two's-complement representation, and C integer limits.

The detailed walkthrough and numbered screenshot slots are in [`RV Day1/README.md`](RV%20Day1/README.md).

## Day 2 — ABI and verification flow

Day 2 focuses on how compiled functions exchange data and how a small RISC-V design can be simulated. The labs include:

- The difference between the ISA and the Application Binary Interface (ABI).
- Register names and roles, argument passing, return values, and preserved registers.
- Byte, word, and double-word memory access with load and store instructions.
- A C program that calls an assembly routine to calculate a sum.
- Building, running, and inspecting the program with RISC-V GCC, Spike, and `objdump`.
- Converting firmware and simulating the PicoRV32 core with Icarus Verilog and VVP.

The detailed walkthrough and numbered screenshot slots are in [`RV Day2/README.md`](RV%20Day2/README.md).

## Common tools

- Ubuntu Linux
- Native GCC and the RISC-V GNU compiler toolchain
- Spike and Proxy Kernel (`pk`)
- RISC-V `objdump`
- PicoRV32 Verilog RTL
- Icarus Verilog, VVP, and GTKWave

## Learning summary

Together, the two days connect C programs to RISC-V instructions, show how the ABI supports function calls, and introduce simulator-based execution and RTL verification. The lab notes include commands, explanations, observed behavior, and replaceable screenshot locations.

