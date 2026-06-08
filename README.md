# CO-Project-2024 — RISC-V Assembler & Simulator

Hey, c0d3l0v3r here. This was our Computer Organisation (CO) course project for 2024 — a fully working **RISC-V Assembler** (C++) paired with a **functional Simulator** (Python) that can actually execute the binary it produces.

---

## 👥 Team Members

| Name | Roll No. |
|------|----------|
| Decee Rao | 2023186 |
| Abhinav Mangla | 2023023 |
| Anurag Gupta | 2023112 |
| Harsh Pal | 2023232 |

---

## 📌 What This Project Does

### 🔧 Assembler (`Assembler.cpp` / `Assembler.py`)
Takes a RISC-V assembly source file (`input.txt`) and converts it into 32-bit binary machine code (`Output.txt`).

- Parses and tokenizes assembly instructions
- Supports all **six RISC-V instruction formats**: R, I, S, B, U, J
- Maps mnemonic → opcode, funct3, funct7 → correctly encoded 32-bit binary
- Full 32-register file encoding (`zero` through `t6`)
- Label resolution for branch/jump targets
- **Syntax & semantic validation** with line-level error reporting:
  - Invalid instruction mnemonics
  - Invalid register names
  - Immediate value out-of-range checks
  - Enforces `beq zero,zero,0` as program terminator

### ⚙️ Simulator (`Simulator.py`)
Reads the assembled binary output and **executes it cycle by cycle**, simulating RISC-V hardware behaviour.

- Decodes 32-bit binary back into instruction type via opcode/funct3/funct7
- Maintains a full **register file** (32 registers, initialized per ABI conventions)
- Simulates a **data memory segment** starting at `0x00010000` (32 words)
- Implements all standard instructions:
  - **R-type**: `add`, `sub`, `sll`, `slt`, `sltu`, `xor`, `srl`, `or`, `and`
  - **I-type**: `addi`, `sltiu`, `lw`, `jalr`
  - **S-type**: `sw`
  - **B-type**: `beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu`
  - **U-type**: `lui`, `auipc`
  - **J-type**: `jal`
- **Bonus custom instructions**: `mul` (multiply), `rst` (reset all registers), `rvrs` (bit-reverse a register)
- Per-cycle output: dumps `PC`, all 32 register values, and final memory state to file
- Handles two's complement arithmetic, sign extension, and PC-relative addressing correctly

---

## 📂 File Structure

```
CO-Project-2024/
├── Assembler.cpp        # Main C++ assembler implementation
├── Assembler.py         # Python assembler (alternate implementation)
├── Assembler2.cpp       # Extended assembler variant
├── final_assembler.cpp  # Final submission assembler
├── assembler.cpp        # Draft assembler
├── Simulator.py         # RISC-V functional simulator
├── input.txt            # Sample RISC-V assembly program
├── Output.txt           # Assembled binary output (32-bit per line)
├── i.txt                # Additional input file
└── members.txt          # Team member list
```

---

## 🚀 How to Run

### Step 1 — Assemble
```bash
# Using C++ assembler
g++ -o assembler Assembler.cpp
./assembler
# Input: input.txt → Output: Output.txt
```

```bash
# Or using Python assembler
python3 Assembler.py
```

### Step 2 — Simulate
```bash
python3 Simulator.py Output.txt sim_output.txt
```

The simulator writes cycle-by-cycle state to `sim_output.txt`:
- Each line: `PC | R0 R1 ... R31` (in binary, prefixed with `0b`)
- After halt: full memory dump in `address:value` format

---

## 🧪 Sample Input / Output

**`input.txt`** (sample assembly):
```asm
slt  t4, t1, t0
lui  t0, -100
addi s0, gp, 100
sltiu s1, s0, 200
...
beq  zero, zero, 0    ; halt
```

**`Output.txt`** (assembled 32-bit binary):
```
00000000010100110010111010110011
11111111111111111111001010110111
00000110010000011000010000010011
...
00000000000000000000000001100011
```

---

## 📐 Supported RISC-V Instructions

| Format | Instructions |
|--------|-------------|
| **R** | `add`, `sub`, `sll`, `slt`, `sltu`, `xor`, `srl`, `or`, `and` |
| **I** | `addi`, `sltiu`, `lw`, `jalr` |
| **S** | `sw` |
| **B** | `beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu` |
| **U** | `lui`, `auipc` |
| **J** | `jal` |
| **Custom** | `mul`, `rst` (reset), `rvrs` (bit-reverse) |

---

## ⚠️ Assembler Validation Rules

- Immediate ranges are strictly enforced:
  - I/S-type: `[-4096, 4095]`
  - B-type: `[-8192, 8191]`
  - J-type: `[-2097152, 2097151]`
- Program **must** end with `beq zero, zero, 0` (used as halt)
- `beq zero, zero, 0` **must not** appear before the last instruction
- Unrecognised mnemonics or register names produce a line-level error

---

*Built as part of the Computer Organisation course, 2024.*
# custom-assembler-simulator
