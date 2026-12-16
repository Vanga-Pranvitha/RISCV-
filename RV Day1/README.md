# RISC-V Day 1 Lab Notes

## ISA, compiler workflow, simulation, and integer data

This README records my first-day RISC-V exercises. I followed a C program from source code through cross-compilation, inspected the resulting instructions, ran the executable in Spike, and reviewed how fixed-width integers represent values.

The exercises were completed in an Ubuntu virtual machine. Commands and generated instruction addresses can vary with the installed toolchain, so use the values from your own terminal when updating the notes and screenshots.

## Setup

Tools used during the exercises:

- Ubuntu running in Oracle VirtualBox
- Native GCC and the RISC-V GNU compiler
- Spike and the Proxy Kernel (`pk`)
- RISC-V `objdump`
- Vim

## 1. A quick RISC-V vocabulary

RISC-V is an open instruction set architecture. An ISA specifies the machine operations software can request and the rules hardware follows when executing them. The base instruction set can be combined with extensions for additional capabilities.

| Name | Meaning |
| --- | --- |
| ISA | Instruction Set Architecture |
| RISC | Reduced Instruction Set Computer |
| RV32I | 32-bit base integer instruction set |
| RV64I | 64-bit base integer instruction set |
| ABI | Application Binary Interface: conventions used at compiled-code boundaries |
| GCC | GNU Compiler Collection |
| Spike | Functional RISC-V instruction set simulator |

### Screenshot 1 — RISC-V introduction
<img width="1366" height="768" alt="Screenshot (320)" src="https://github.com/user-attachments/assets/57d96ff2-f3f3-41ed-ac96-8bf9fc437522" />



### From C source to simulated execution

The compiler toolchain turns the source program into an executable for the selected RISC-V target. `objdump` helps inspect the machine code, while Spike runs the executable without a physical RISC-V board.

```mermaid
flowchart LR
    A[C source] --> B[RISC-V GCC]
    B --> C[Assembly and object code]
    C --> D[Linked RISC-V executable]
    D --> E[Spike with pk]
    D --> F[objdump inspection]
    E --> G[Program output]
```

### Screenshot 2 — Software and hardware flow

<img width="1366" height="768" alt="Screenshot (322)" src="https://github.com/user-attachments/assets/434d4d6d-7c91-49ed-b042-61a54bc746da" />


### Screenshot 3 — Compilation flow detail

<img width="1366" height="768" alt="Screenshot (323)" src="https://github.com/user-attachments/assets/875551e5-ce98-4215-85aa-f422e505b1a0" />

### Workshop topics

The session connected ISA concepts with C programming, cross-compilation, assembly inspection, simulation, debugging, and integer representation.

### Screenshot 4 — Day 1 workshop topics

<img width="1366" height="768" alt="Screenshot (326)" src="https://github.com/user-attachments/assets/fb21bde7-8eca-422c-9494-573138843616" />


## 2. Native C exercise: add the integers from 1 to N

I started with a small loop to check the expected result before building for RISC-V. This version uses `N = 100`; changing the value to `5` gives a second quick check.

Save as `sum1ton.c`:

```c
#include <stdio.h>

int main(void)
{
    int n = 100;
    int sum = 0;

    for (int i = 1; i <= n; ++i) {
        sum += i;
    }

    printf("sum from 1 to %d = %d\n", n, sum);
    return 0;
}
```

Build and run it with the host compiler:

```bash
gcc -Wall -Wextra -O0 sum1ton.c -o sum_native
./sum_native
```

Expected result for `N = 100`:

```text
sum from 1 to 100 = 5050
```

For `N = 5`, the result is `15`. The values can also be checked with `N * (N + 1) / 2`.

### Screenshot 5 — Native build and output for N = 5

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_20_18_07" src="https://github.com/user-attachments/assets/75b12ea3-dc97-4c88-b914-62411078c2f9" />


### Screenshot 6 — Native build and output for N = 100

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_20_22_47" src="https://github.com/user-attachments/assets/fb9fb6e1-969a-49eb-a264-312b3d3ca07e" />


## 3. Cross-compile and inspect the executable

The RISC-V compiler targets a different processor architecture from the host machine. I built two versions with different optimization settings so I could compare the generated code.

```bash
riscv64-unknown-elf-gcc -O1 -march=rv64i -mabi=lp64 \
  -o sum_O1.elf sum1ton.c

riscv64-unknown-elf-gcc -Ofast -march=rv64i -mabi=lp64 \
  -o sum_Ofast.elf sum1ton.c
```

Here, `-march=rv64i` selects the RV64I base ISA and `-mabi=lp64` selects the LP64 calling/data convention. `-O1` enables basic optimization; `-Ofast` enables more aggressive optimization options. The actual output depends on the compiler version and flags.

The `.elf` suffix is just a filename choice. Since these commands do not use `-c`, GCC proceeds through linking rather than stopping at an object file.

Inspect the executable with:

```bash
riscv64-unknown-elf-objdump -d sum_Ofast.elf | less
```

In `less`, search for `main` by typing `/main`. The exact addresses and instruction sequence may differ between builds. With the fixed input in this example, an optimizer may simplify or pre-compute some of the loop's work; compare the `-O1` and `-Ofast` output rather than expecting one fixed disassembly listing.

### Screenshot 7 — RISC-V build commands

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_20_28_18" src="https://github.com/user-attachments/assets/3fee5cce-1f35-470d-b3a5-caa40316a650" />


### Screenshot 8 — Disassembly of main

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_20_33_45" src="https://github.com/user-attachments/assets/b2d200aa-53d0-4b83-96d3-f7a0d5063b85" />

### Screenshot 9 — Additional disassembly

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_20_41_43" src="https://github.com/user-attachments/assets/c68da417-af24-4980-85f0-524609dc5d0d" />


## 4. Run the program in Spike and inspect registers

Spike can execute a RISC-V program in simulation. In this setup, `pk` supplies the proxy-kernel environment expected by the executable.

```bash
spike pk sum_Ofast.elf
```

The program should print the same sum as the native build. To enter the interactive debugger:

```bash
spike -d pk sum_Ofast.elf
```

Useful debugger actions include:

| Action | Purpose |
| --- | --- |
| `until pc 0 <address>` | Continue until a chosen address |
| `reg 0 a0` | Display register `a0` for hart 0 |
| `reg 0 sp` | Display the stack pointer for hart 0 |
| Press Enter | Step one instruction |
| `q` | Leave the debugger |

Use an address from your own disassembly in place of `<address>`. A typical function prologue may adjust `sp` to reserve stack space, then restore it before returning. Which registers change depends on the generated instructions, so record values from your own run.

### Screenshot 10 — Spike program run

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_20_52_06" src="https://github.com/user-attachments/assets/4ce4c41d-c186-4a81-afef-7de3e0693346" />

### Screenshot 11 — Spike register and stack debugging

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_21_03_02" src="https://github.com/user-attachments/assets/d88c48d2-038f-4245-acd4-96b7c849f983" />


## 5. Integer ranges and representation

Unsigned integers represent values starting at zero. For an `N`-bit unsigned value, the range is `0` through `2^N - 1`.

| Width | Unsigned range |
| ---: | ---: |
| 8 bits | 0 to 255 |
| 16 bits | 0 to 65,535 |
| 32 bits | 0 to 4,294,967,295 |
| 64 bits | 0 to 18,446,744,073,709,551,615 |

On RISC-V, signed integer values use two's-complement representation. An `N`-bit signed value ranges from `-2^(N-1)` to `2^(N-1) - 1`.

| Width | Signed range |
| ---: | ---: |
| 8 bits | -128 to 127 |
| 16 bits | -32,768 to 32,767 |
| 32 bits | -2,147,483,648 to 2,147,483,647 |
| 64 bits | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |

### Unsigned integer experiment

The unsigned 64-bit limit can be printed directly with `ULLONG_MAX`. For the lab, record the program and output you captured. If your original experiment used `pow()`, retain that screenshot as part of the experiment and use the note below when interpreting its result.

#### Screenshot 12 — Unsigned integer program

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_22_23_24" src="https://github.com/user-attachments/assets/0f528519-f895-42e6-b7c9-9413440cc2c3" />


#### Screenshot 13 — Maximum unsigned integer output
<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_22_23_24" src="https://github.com/user-attachments/assets/0e8b1d36-af14-4cae-9dbc-2d0db8570615" />


#### Screenshot 14 — Testing powers of two

<img width="902" height="492" alt="image" src="https://github.com/user-attachments/assets/43646174-81d3-424a-84db-a13caf5fe7d9" />


#### Screenshot 15 — Results for different powers

<img width="930" height="511" alt="image" src="https://github.com/user-attachments/assets/baeed69f-5cf4-48fe-824a-dee5b78cf3f4" />


### Signed integer experiment

For signed limits, `LLONG_MAX` and `LLONG_MIN` from `<limits.h>` give the bounds of `long long` without floating-point calculations or narrowing conversions.

#### Screenshot 16 — Signed integer program

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_22_37_10" src="https://github.com/user-attachments/assets/4bb59a5c-544e-4a08-b293-0661934d5f05" />

#### Screenshot 17 — Signed integer output

<img width="1366" height="655" alt="VirtualBox_riscv_15_12_2026_22_36_51" src="https://github.com/user-attachments/assets/c22428d0-23a4-4584-8fc4-3937dd83d310" />

### Use the limits from `<limits.h>`

Floating-point calculations are a poor way to construct the largest integer values: a `double` cannot represent every integer near the 64-bit limits exactly. The standard limit macros give the intended integer bounds directly.

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("unsigned long long max = %llu\n", ULLONG_MAX);
    printf("long long max = %lld\n", LLONG_MAX);
    printf("long long min = %lld\n", LLONG_MIN);
    return 0;
}
```

Expected values on the LP64 RISC-V target used for this exercise:

```text
unsigned long long max = 18446744073709551615
long long max = 9223372036854775807
long long min = -9223372036854775808
```

The matching `printf` conversions are `%llu` for `unsigned long long` and `%lld` for `long long`. Avoid narrowing these values to `int`; an `int` is 32 bits with the LP64 ABI.

## What I learned

- The ISA describes the operations software can ask the processor to perform.
- A cross-compiler emits code for its selected target rather than the computer running GCC.
- Compiler optimization can change the instruction sequence while preserving program behavior.
- Disassembly and Spike debugging provide different views of the same executable: instruction text and runtime state.
- Integer width, signedness, and type conversions affect the range of representable values.
- `<limits.h>` is a safer source for C integer bounds than calculating them with floating-point math.

## Wrap-up

These exercises connected a short C program to RISC-V machine code and simulator execution. Comparing host and target runs, then checking the disassembly and register state, made the compile-and-run process more concrete. The integer experiments also showed why selecting the right C type and conversion matters when working near numeric limits.
