# ladebug: Custom x86_64 Debugger (Architecture Overview)

*Source code is private per Columbia University policy. This document outlines the system design and core implementation details.*

## Overview
`ladebug` is a C-based debugger for x86_64 Linux executables. It implements breakpoints, single-stepping, symbol resolution, and backtracing using `ptrace`, direct memory manipulation, and ELF parsing.

Building it required solving three core problems: controlling execution, safely modifying process memory, and reconstructing program state without runtime support.

---

## Core Systems

### Process Control & ASLR Handling
The debugger forks a tracee, disables ASLR using `personality(ADDR_NO_RANDOMIZE)`, and establishes control via `ptrace(PTRACE_TRACEME)` before `execv`. The parent process then attaches and drives execution.

---

### Breakpoints & Instruction Patching
Breakpoints are implemented by injecting `INT3 (0xcc)` into the target’s memory.

Because `ptrace` operates on 8-byte words, inserting a single byte requires masking:
- Read 8-byte word (`PTRACE_PEEKDATA`)
- Zero target byte via bitmask
- Insert `0xcc`
- Write back with `PTRACE_POKEDATA`

On `SIGTRAP`, the debugger:
- Rewinds `rip` by 1  
- Restores original instruction  
- Single-steps (`PTRACE_SINGLESTEP`)  
- Reinserts breakpoint  
- Resumes execution  

---

### ELF Parsing & Symbol Resolution
The debugger maps the executable with `mmap` and parses:
- `Elf64_Ehdr` → section headers  
- `SHT_SYMTAB` + string table  

Addresses are resolved by scanning function symbols (`STT_FUNC`) and matching against `[st_value, st_value + st_size]`.

---

### Stack Unwinding (Backtrace)
Backtraces are reconstructed manually using frame pointers:
- `rbp` → previous frame  
- `rbp + 8` → return address  

The debugger walks the stack by repeatedly:
- Reading next frame pointer  
- Resolving return addresses via the symbol table  
- Printing the call chain  

This works without external libraries, relying purely on register state and memory inspection.

---
