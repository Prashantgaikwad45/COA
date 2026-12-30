# COA — Computer Organization & Architecture

College coursework archive containing **NASM x86-64 Linux assembly assignments**, CPU Sim snippets, and exam revision notes.

## Contents
- `COA_Assignment_03.asm` — Menu-driven arithmetic (addition, subtraction, multiplication, division)
- `COA_Assignment_04.asm` — BCD ↔ Hexadecimal conversion menu
- `COA_Assignment_05.asm` — Multiplication via successive addition and shift-and-add
- `COA_Assignment_06.asm` — Menu-driven string operations (length, copy, reverse, compare, concatenate)
- `COA_Assignment_07.asm` — Quadratic equation roots using x87 FPU and `printf`/`scanf`
- `CPU_SIM.txt` — CPU Sim arithmetic snippets
- `COA_Algorithms_Quick_Revision_ALL.txt`, `Coa_combinations.txt`, `Coa_combintions.txt`, `string_operations_all_20_combinations.txt`, `string_operations_all_35_combinations.txt` — Exam revision & program combination dumps

## Assembling (Linux x86-64)
For standalone syscall assignments (`03`–`06`):
```bash
nasm -f elf64 COA_Assignment_03.asm -o prog.o
ld prog.o -o prog
./prog
```
For `COA_Assignment_07.asm` (uses `printf`/`scanf`):
```bash
nasm -f elf64 COA_Assignment_07.asm -o prog.o
gcc -no-pie prog.o -o prog
./prog
```
