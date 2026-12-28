---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

I'm **gmozzff** (`0xT4mR3v`), a student in Vietnam mostly focused on reverse engineering, binary exploitation (pwn), and embedded firmware.

This site is where I drop CTF writeups, low-level notes I don't want to forget, and small CLI tools I build for my own workflow.

## Tools

Everything under [github.com/gmozzff](https://github.com/gmozzff) is written in pure Python 3.9+ using only the standard library so it runs anywhere without pip:

- **elfscope**: quick Linux ELF32/64 triage (checksec, entropy, dangerous symbols, strings).
- **espkit**: ESP32 / ESP32-C3 partition tables, `0xE9` app headers, NVS dumps, and Ghidra map scripts.
- **corelens**: static Linux ELF core dump and `NT_FILE` mapping inspection.
- **ropfind**: fast heuristic ROP gadget search for x86-64, x86, RISC-V, and AArch64.
- **pwnlab**: offline ELF runtime checks (Build-ID, RPATH/RUNPATH, glibc) and challenge folder setup.
- **binhash**: crypto constant scanning, Shannon entropy, and packer checks for ELF, PE, and raw files.

## Daily Setup

- **Languages:** C, C++, Python, Bash
- **RE / Pwn:** GDB (pwndbg / GEF), pwntools, Ghidra, IDA
- **Environment:** Linux, Kali, Docker, VS Code, Vim
