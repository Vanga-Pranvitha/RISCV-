# RISC-V Day 2: ABI and Verification Notes

## Function calls, memory operations, and a basic RTL simulation

These notes cover the second day of the RISC-V system design workshop. The exercises introduce the Application Binary Interface (ABI), use an assembly routine from C, and follow a simple processor verification flow with PicoRV32 and Icarus Verilog.

The screenshot slots below follow the **same order as the 16 images in the supplied reference**. Save your own images in the `screenshots/` folder using the filenames shown, or change the image paths to match your filenames.

## Tools and topics

- Ubuntu and the RISC-V GNU toolchain
- Spike and the Proxy Kernel (`pk`)
- PicoRV32 Verilog RTL
- Icarus Verilog (`iverilog`) and VVP
- Python firmware-format conversion script
- GTKWave for waveform viewing

The day is organized into three parts:

1. ABI, memory access, and register names.
2. Calling an assembly function from C.
3. Building and simulating a small RISC-V design.

## 1. ABI basics

The **Application Binary Interface (ABI)** is the set of conventions that lets compiled functions and program components work together. It covers argument and return-value locations, register preservation, stack usage, and data layout.

An ISA describes operations the processor can execute. An ABI describes conventions software follows when using those operations to communicate across function boundaries.

| ISA | ABI |
| --- | --- |
| Defines instructions and architectural behavior | Defines conventions for compiled software |
| Includes operations such as add, load, and store | Specifies argument, return, and preserved registers |
| Describes the processor-facing instruction interface | Describes how separately compiled functions cooperate |

### Screenshot 1 — ABI introduction
<img width="1366" height="768" alt="Screenshot (353)" src="https://github.com/user-attachments/assets/f68084c7-e4af-486a-95c1-221e12b223f9" />

<img width="1366" height="768" alt="Screenshot (355)" src="https://github.com/user-attachments/assets/b2c53441-7ead-46e2-937d-50c55c920957" />


## 2. Double words and memory access

RV64 uses 64-bit general-purpose registers. A double word is 64 bits, or 8 bytes. Memory is byte-addressable, so each byte has its own address. A naturally aligned double-word access begins at an address divisible by 8.

| Unit | Size |
| --- | ---: |
| Byte | 8 bits |
| Halfword | 16 bits |
| Word | 32 bits |
| Double word | 64 bits |

Common load and store instructions include:

| Load | Meaning | Store | Meaning |
| --- | --- | --- | --- |
| `lb` | Load byte | `sb` | Store byte |
| `lh` | Load halfword | `sh` | Store halfword |
| `lw` | Load word | `sw` | Store word |
| `ld` | Load double word | `sd` | Store double word |

### Screenshot 2 — Memory layout and double-word access
<img width="1366" height="768" alt="Screenshot (358)" src="https://github.com/user-attachments/assets/23944019-26ea-4d85-b277-658195fd6124" />



## 3. Add values and move data

The following small example loads two constants, adds them, and leaves the result in a temporary register:

```asm
.section .text
.globl main

main:
    li t0, 10
    li t1, 20
    add t2, t0, t1
    ret
```

After these instructions, `t2` contains 30. A load/add/store sequence can operate on values held in memory:

```asm
ld t0, 0(a0)
ld t1, 8(a0)
add t2, t0, t1
sd t2, 16(a0)
```

This sequence reads two double words using the address in `a0`, adds them, and writes the result at offset 16.

### Screenshot 3 — Load, add, and store example
<img width="1366" height="768" alt="Screenshot (359)" src="https://github.com/user-attachments/assets/d765e7bf-c9a4-4eeb-88e4-76c959d0c46c" />


## 4. Integer registers and ABI names

RISC-V has 32 integer registers, numbered `x0` through `x31`. Assembly programs commonly use ABI names to indicate their roles.

| Register | ABI name | Common role |
| --- | --- | --- |
| x0 | `zero` | Constant zero |
| x1 | `ra` | Return address |
| x2 | `sp` | Stack pointer |
| x3 | `gp` | Global pointer |
| x4 | `tp` | Thread pointer |
| x5–x7 | `t0`–`t2` | Temporaries |
| x8 | `s0` / `fp` | Saved register / frame pointer |
| x9 | `s1` | Saved register |
| x10–x17 | `a0`–`a7` | Arguments; `a0` and `a1` also carry return values |
| x18–x27 | `s2`–`s11` | Saved registers |
| x28–x31 | `t3`–`t6` | Temporaries |

The caller may expect `s0`–`s11` and `sp` to retain their values across a call. Argument and temporary registers can be changed by the called function. `ra` holds the return address and is commonly overwritten by a nested call, so a function that needs its incoming return address later must preserve it.

### Screenshot 4 — Register numbers and ABI names

<img width="1366" height="768" alt="Screenshot (362)" src="https://github.com/user-attachments/assets/e68c97b9-9973-4ed9-ab19-0998104fe3ac" />


## 5. Call an assembly routine from C

This lab has a C program call an external assembly function named `load`. The C declaration must match the function's argument and result types.

Save the C source as `1to9_custom.c`:

```c
#include <stdio.h>

extern int load(int start, int count);

int main(void)
{
    int last = 9;
    int result = load(0, last + 1);

    printf("Sum from 1 to %d = %d\n", last, result);
    return 0;
}
```

The second argument is 10, so the assembly function accumulates values from 0 up to, but not including, 10. Including zero does not change the sum, and the expected result is 45.

### Screenshot 5 — C program that calls `load`

<img width="1366" height="768" alt="Screenshot (365)" src="https://github.com/user-attachments/assets/a67941a1-e7a7-4cfd-a532-92d673e6fe3f" />


<img width="1366" height="768" alt="Screenshot (367)" src="https://github.com/user-attachments/assets/8836bc8b-66f2-4dd5-bd46-b25a000765b6" />


## 6. Assembly implementation and calling convention

Save this routine as `load.s`:

```asm
.section .text
.global load
.type load, @function

load:
    add  a4, a0, zero      # accumulator = start
    add  a2, a0, a1        # end value = start + count
    add  a3, a0, zero      # current value = start

loop:
    add  a4, a3, a4        # accumulator += current value
    addi a3, a3, 1         # current value++
    blt  a3, a2, loop      # continue while current value < end

    add  a0, a4, zero      # return result in a0
    ret
```

The first two function arguments arrive in `a0` and `a1`. The routine uses `a2`–`a4` as working registers and puts the return value in `a0`. For `load(0, 10)`, the loop adds 0 through 9 and returns 45.

```text
C caller -> a0/a1 arguments -> load assembly routine
         <- a0 result        <- loop completes
```

### Screenshot 6 — ABI function-call flow

<img width="581" height="499" alt="image" src="https://github.com/user-attachments/assets/bbcb9f9e-bf44-42af-a33e-0fa51f837839" />


## 7. Build, run, and inspect the function call

The reference lab uses the following RV64 command to compile and link the C and assembly sources:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i \
  -o 1to9_custom.elf 1to9_custom.c load.s
```

Run it with Spike and the Proxy Kernel:

```bash
spike pk 1to9_custom.elf
```

Expected output:

```text
bbl loader
Sum from 1 to 9 = 45
```

Inspect generated instructions with:

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.elf | less
```

Search within `less` using `/load` or `/main`, then press `q` to exit. Addresses and instruction sequences depend on the linker and compiler options.

### Screenshot 7 — Build, execution, or disassembly evidence

<img width="1366" height="655" alt="VirtualBox_riscv_16_12_2026_00_02_32" src="https://github.com/user-attachments/assets/f7c21dff-0477-436c-8d9d-87a7065d4f4a" />


## 8. Verification flow with PicoRV32

The final lab moves from running a RISC-V executable in Spike to simulating processor RTL. PicoRV32 is a compact RISC-V core written in Verilog. A testbench supplies clock and reset signals, connects memory, and observes the processor's behavior while firmware runs.

| Tool or file | Role in the flow |
| --- | --- |
| RISC-V GCC | Compiles C and assembly for the target |
| `objcopy` | Converts executable contents to a memory-file format |
| `hex8tohex32.py` | Reformats byte-oriented hex data into 32-bit words |
| `picorv32.v` | Processor RTL source |
| `testbench.v` | Test environment around the processor |
| Icarus Verilog | Compiles Verilog into a simulation executable |
| VVP | Runs the compiled simulation |
| GTKWave | Opens waveform data when generated |

### Lab directory

The course files are in `riscv_workshop_collaterals/labs`:

```bash
cd ~/riscv_workshop_collaterals/labs
ls -ltr
```

Files used in the flow include `testbench.v`, `picorv32.v`, `start.s`, `start.ld`, `riscv.ld`, `syscalls.c`, `rv32im.sh`, `hex8tohex32.py`, and the C/assembly sources.

### What the testbench does

The testbench provides a clock, holds the core in reset, releases reset, and connects the PicoRV32 memory interface to a simulated memory array. The firmware hex file is loaded into that memory before execution.

In the supplied example, a clock toggle such as `always #5 clk = ~clk;` creates a 10 ns clock period. The reset is active-low (`resetn`) and is released after the testbench's reset wait. Memory signals such as `mem_addr`, `mem_wdata`, `mem_rdata`, `mem_valid`, `mem_ready`, and `mem_wstrb` support reads and writes between the core and memory model.

### Screenshot 8 — Verification setup (reference Figure 8)

<img width="1366" height="655" alt="VirtualBox_riscv_16_12_2026_00_10_08" src="https://github.com/user-attachments/assets/6ddb57c4-d38a-455b-b0e3-45967507ac08" />


### Screenshot 9 — Verification step (reference Figure 9)

<img width="1366" height="655" alt="VirtualBox_riscv_16_12_2026_00_10_35" src="https://github.com/user-attachments/assets/d099f284-144b-405e-9956-a2b3d1908a12" />


<img width="1366" height="655" alt="VirtualBox_riscv_16_12_2026_00_14_54" src="https://github.com/user-attachments/assets/bc26c652-c96c-4fa5-ab12-287b4994b6ec" />



### Screenshot 11 — Verification step (reference Figure 11)

<img width="932" height="481" alt="image" src="https://github.com/user-attachments/assets/0e9afbb9-d105-4394-8097-670e45fc6c11" />


### Screenshot 12 — Verification step (reference Figure 12)

<img width="932" height="481" alt="image" src="https://github.com/user-attachments/assets/fcc650bb-8bc4-4925-b704-76dd5d84be87" />

### Screenshot 13 — Verification step (reference Figure 13)

<img width="1366" height="655" alt="VirtualBox_riscv_16_12_2026_00_18_44" src="https://github.com/user-attachments/assets/f060a7b7-94b9-4523-a5d3-68fa35deb5d4" />

### Screenshot 14 — Verification step (reference Figure 14)
<img width="1366" height="655" alt="VirtualBox_riscv_16_12_2026_00_19_35" src="https://github.com/user-attachments/assets/12add908-cb5d-4926-8725-1bb6c9790b66" />


### Screenshot 15 — Verification step (reference Figure 15)

<img width="927" height="401" alt="image" src="https://github.com/user-attachments/assets/70cb1deb-145d-4ca8-865b-b43cea1f3ced" />



### Build and simulate the RV32IM lab

The verification script targets RV32IM with the ILP32 ABI. This target differs from the RV64 program used in the earlier Spike exercise.

The reference flow compiles the program pieces, links firmware, converts the firmware image, then runs the Verilog simulation. The course script `rv32im.sh` automates these steps:

```bash
chmod +x rv32im.sh
./rv32im.sh
```

The main stages are:

```text
C and assembly sources
        -> RV32IM compiler and linker
        -> firmware ELF
        -> hexadecimal firmware image
        -> PicoRV32 testbench
        -> Icarus Verilog / VVP simulation
        -> printed result and optional waveform
```

The image conversion step shown in the lab is:

```bash
python3 hex8tohex32.py firmware.hex > firmware32.hex
```

If running each stage by hand, use the commands and linker scripts provided with the course collateral, since startup and system-call support depend on that lab setup.

### Reading the simulation result

The Spike run for the assembly function should report a sum of 45. The PicoRV32 examples also change the C input and show results such as a sum through 3 equal to 6, or a sum through 2 equal to 3. The reference output then displays `TRAP`; check the course testbench's trap handling to determine whether it marks expected program completion in that setup.

## Commands at a glance

| Task | Example command |
| --- | --- |
| Enter the lab directory | `cd ~/riscv_workshop_collaterals/labs` |
| List lab files | `ls -ltr` |
| Build the RV64 C/assembly example | `riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.elf 1to9_custom.c load.s` |
| Run with Spike | `spike pk 1to9_custom.elf` |
| Disassemble | `riscv64-unknown-elf-objdump -d 1to9_custom.elf` |
| Start the course verification script | `./rv32im.sh` |
| Run a compiled Verilog simulation | `vvp -N testbench.vvp` |
| View a generated waveform | `gtkwave testbench.vcd` |

## What I learned

- The ISA defines processor instructions; the ABI defines compiled-code conventions.
- ABI register names identify argument, return, saved, and temporary registers.
- C can call an assembly routine when declarations and calling conventions match.
- `a0` and `a1` carry the first arguments, and `a0` carries this routine's result.
- An RTL testbench can load firmware into memory and exercise a processor core in simulation.
- Firmware conversion, Verilog compilation, and VVP simulation form a basic verification flow.

## Wrap-up

Day 2 connected software conventions with processor behavior. I used the ABI to pass inputs to an assembly function and return its result to C, then followed a separate flow that builds firmware and runs it against PicoRV32 in simulation. The numbered image slots preserve the order of the screenshots in the supplied reference, making it straightforward to replace them with my own captures.
