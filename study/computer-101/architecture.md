|                  | RISC                              | CISC                              |
| ---------------- | --------------------------------- | --------------------------------- |
| Full form        | Reduced Instruction Set Computing | Complex Instruction Set Computing |
| Idea             | Small, simple instructions        | Large, complex instructions       |
| Instruction size | Usually fixed                     | Variable                          |
| Execution        | Often 1 cycle per instruction     | May take multiple cycles          |
| Hardware design  | Simpler CPU design                | More complex CPU design           |
| Compiler role    | Compiler does more work           | CPU does more work                |
| Examples         | ARM Holdings ARM, RISC-V          | x86/x64                           |

## RISC

Break steps into individual instructions. Do many simple steps quickly.

```
load A
load B
add
store
```

## CISC

Do more work in one instruction.

```
add [memoryA], [memoryB]
```

# How programs work

Source code (c++, java, js) -> intermediate bytecode lang (interpreter or JIT; compiler) -> CPU (binary encoded instructions)

It always goes to the CPU.

### Digital logic and Logic Gates

https://www.electronics-tutorials.ws/logic/logic_10.html

## CPU

→ Fetch instruction
→ Decode
→ Execute
→ Access memory
→ Repeat

                +-------------------+
                |       RAM         |
                +-------------------+
                          ^
                          |
                    Memory Controller
                          ^
                          |
        +-----------------------------------+
        |               CPU                 |
        |                                   |
        |  +-----------------------------+  |
        |  |           Core              |  |
        |  |                             |  |
        |  |  Registers                  |  |
        |  |  ALU / FPU                  |  |
        |  |  Instruction Decoder        |  |
        |  |                             |  |
        |  |  L1 Cache                   |  |
        |  +-------------^---------------+  |
        |                |                  |
        |           L2 Cache                |
        |                |                  |
        |           L3 Cache                |
        +-----------------------------------+

#### Registers

Tiny ultra-fast storage inside CPU. Used for current calculations, instruction operands, temporary values. Fastest memory in the system. CPU operates mostly on registers. e.g. The address of the next instruction lives in register.

Registers are usually same size as word width of the architecture, on 64bit arch - registers hold 64bits (8 bytes). Registers can also be accessed partially, to only access a part of data they hold.

- rax: 64 bit x86 register
- eax: 32 bit register - extended ax, version 2 of 8086.
- ax: 16 bit, first 8086 version. (ah and al are the two 8 bit registers). 8085 only had al (called "a" back then).

### ALU

Performs arithmetic operations like add, sub, comparision and bitwise stuff.
FPU -> floating point unit handles decimals, scientific calcs, vector math etc.

### Instruction Decoder

Converts machine code into internal operations. Modern x86 CPUs internally translate instructions into micro-operations (uOps).

## Why cache in CPU

RAM is extremely slow compared to CPU speed. CPU would constantly stall waiting for RAM if not have its own memory to use.

Approximate latency
| Component | Latency |
| --------- | ---------------- |
| Registers | ~1 cycle |
| L1 cache | ~1-4 cycles |
| L2 cache | ~10 cycles |
| L3 cache | ~40-70 cycles |
| RAM | ~100-300+ cycles |

1. L1: Smallest and fastest. Present per core of the CPU, split into L1 instruction cache and L1 data cache. Stores immediately needed data/instructions. Size: 32KB to 128KB.
2. L2: Larger but slower, present per core. Acts as backup to L1. Size: 256KB to 2MB
3. L3: Much larger, shared across cores. Size: 8MB to 64MB+

CPU wants data -> check L1 -(miss)-> check L2 -(miss)-> check L3 -(miss)-> get from RAM

## Misc notes:

- Caches fetch memory in chunks called cache lines. usually 64 bytes, so even if CPU needs arr[0] element, it loads nearby data too.
- Modern CPUs contain multiple cores and each core executes independently, has its own registers/L1/L2.
- One physical core can run multiple logical threads. Idea is to use idle execution resources better.

### Modern CPU perf bottlenecks

- Memory latency: CPUs are vastly faster than RAM, so when data is not in cache the CPU stalls waiting hundreds of cycles for memory fetches. Modern CPUs hide this using deep cache hierarchies, prefetchers, and out-of-order execution

- Cache misses: A cache miss happens when requested data is absent from L1/L2/L3 cache and must be fetched from slower memory levels. Pointer-heavy or random-access workloads cause many misses and severely hurt performance. Contigious memory segment data structures like arrays are more ideal.

- Branch misprediction: Modern CPUs predict outcomes of branches (if, loops, jumps) to keep pipelines full. If prediction is wrong, speculative work is discarded and the pipeline is flushed. Branch predictors: 1-bit predictor (uses last branch outcome), 2-bit saturating counter, Branch History Table (BHT), Global history predictors, Tournament predictors (multiple predictors simultaneously, meta-predictor chooses whom to trust).

- Thermal limits: CPUs generate heat proportional to power usage; once thermal thresholds are reached, clocks are reduced (“thermal throttling”) to prevent damage.
