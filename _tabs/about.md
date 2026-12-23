---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

Hi, I'm **gmozzff** — a **Reverse Engineering**, **Binary Exploitation (Pwn)**, and **Embedded Firmware** enthusiast and software developer.

## What You'll Find Here

- **CTF Writeups (RE, Pwn & Firmware):** Walkthroughs covering x86/x64 and RISC-V analysis, ESP32-C3 firmware reversing, exploit mitigations (`NX`, `PIE`, `Canary`, `RELRO`), and exploit scripting.
- **Low-Level Notes:** Practical notes on ELF internals, dynamic linking (`PLT`/`GOT`), core dumps, and memory layouts.
- **Zero-Dependency Security Tools:** Pure Python 3.9+ CLI utilities built with the standard library only:
  - [`elfscope`](https://github.com/gmozzff/elfscope) — Linux ELF32/64 binary triage, checksec mitigations, entropy, and dangerous symbols.
  - [`espkit`](https://github.com/gmozzff/espkit) — ESP32 / ESP32-C3 firmware partition table, `0xE9` image, Ghidra memory map, and NVS analysis.
  - [`corelens`](https://github.com/gmozzff/corelens) — Static Linux ELF core dump and `NT_FILE` mapping inspector.
  - [`ropfind`](https://github.com/gmozzff/ropfind) — Heuristic ROP gadget finder for x86-64, x86, RISC-V, and AArch64 ELF binaries.
  - [`pwnlab`](https://github.com/gmozzff/pwnlab) — Offline ELF runtime triage (Build-ID, RPATH/RUNPATH, glibc) and CTF workspace scaffolding.
  - [`binhash`](https://github.com/gmozzff/binhash) — Static crypto signature, Shannon entropy, and packer triage for ELF, PE, and raw binaries.

## Core Toolkit

- **Languages:** `C`, `C++`, `Python`, `Bash`
- **RE & Pwn:** `GDB (pwndbg / GEF)`, `pwntools`, `Ghidra`, `IDA`
- **Environment:** `Linux`, `Kali Linux`, `Docker`, `VS Code`, `Vim`

> *"Read the assembly. Question the assumptions. Break to understand."*
