# Assembly

Text representation of binary caus humans got skill issue. Binary and assembly code are equivalent.

- Instruction: a sentence in assembly
- Operation: what do you want the instruction to do
- Operand: what do you want the instruction to do it to

since assembly is direct binary representation, it also has variations depending on CPU architecture. e.g. x86, arm, risc-v.

### Syntax pattern

```
<OPERATION> <OPERAND/S>
```

## Writing assembly

CPU has data in registers. To move data into registers:

```
mov rax, 0x222
```

this moves number 0x222 into rax. The data directly specified in instruction is called "Immediate Value" (e.g. 0x222 here). 0x222 is hex for decimal number 546. We could also mention the decimal number directly. though we prefer hex representations

```
mov al, 0x5
```

this way can also move data to partial registers.

NOTE:
in 64 bit registers, if you partially write to the 32bit portion (eax). Then the CPU will zero out the rest of the remaining bits and it would work as a 32 bit registr.

This is done for performance:

- Modern CPUs do out-of-order execution and register renaming. The CPU pipeline tries to figure out which instructions depend on which other instructions so it can run independent ones in parallel.
- If a 32bit write preserved the upper 32 bits, then every mov eax, X would depend on whoever last wrote to rax (because the CPU has to fetch the old upper bits to merge them). That's a false dependency and your code logically only cares about the lower 32 bits, but the CPU is forced to wait

e.g.

```
mov rax, 0xALICEBOB12345678   ; A: writes the full 64 bits
mov eax, 7                    ; B: writes only the lower 32 bits
```

- If mov eax, 7 preserved the upper 32 bits → then B's final result is 0xALICEBOB_00000007. To produce that, the CPU must read the upper bits from A first. So B has to wait for A. That's a dependency.
- If mov eax, 7 zeros the upper 32 bits → then B's final result is just 0x00000000_00000007. The CPU doesn't need anything from A at all. B can run immediately, in parallel with A.

mov data between registers!

```
mov rbx, rax       ; moves data from rax to rbx
```

**Note:** mov doesnt MOVE the data. it COPIES it.

### Move signed numbers

```
mov eax, -1             ; moves -1 (0xffffffff) to 32bit part
movsx rax, eax
```

movsx is needed, else just mov would: 0x00000000ffffffff which is another number lol. so movsx preserves the 2's complement. it is now 0xffffffffffffffff

### Interacting with the OS

We use "syscall" or system call which goes through our CPU and allows us to interacts with the OS. Each syscall is indicated by its system call number, e.g. 0 and onwards. e.g 42 - connect socket to a remote server.

To invoke the syscall:

```
mov rax, 42
syscall
```

## Explore

[https://app.x64.halb.it/](https://app.x64.halb.it/)
