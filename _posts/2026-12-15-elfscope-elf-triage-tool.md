---
title: "elfscope: Building a Zero-Dependency ELF Binary Triage Tool in Python"
date: 2026-12-15 21:00:00 +0700
categories: [Security Tools, Binary Analysis]
tags: [elf, reverse-engineering, pwn, python, tools]
pin: true
---

Welcome to my technical blog — a space for **Reverse Engineering**, **Binary Exploitation (Pwn)** notes, and CTF writeups.

To kick things off, I'm sharing **[`elfscope`](https://github.com/gmozzff/elfscope)**, a lightweight CLI tool written purely with the Python Standard Library (zero third-party runtime dependencies) that automates initial ELF32/ELF64 binary triage in a single command.

## Why Build `elfscope`?

Whenever you start a CTF Pwn or Reverse Engineering challenge, the first two minutes are always the same: running `file`, `checksec`, `readelf`, `strings`, and checking section entropy for signs of packing. `elfscope` combines all of these checks into one portable tool that runs out of the box on Linux, Kali, and WSL without installing external dependencies.

## Key Features

- **Pure-Python ELF32 & ELF64 Parser:** Reads little-endian and big-endian headers directly to extract architecture, entry point, interpreter, linked libraries (`DT_NEEDED`), and symbol tables (`.dynsym`, `.symtab`).
- **Exploit Mitigation Checks:** Evaluates `RELRO` (Full/Partial/None), `Stack Canary`, `NX`, `PIE/DSO`, `FORTIFY_SOURCE`, `RPATH/RUNPATH`, and `Stripped` status.
- **Dangerous Symbol & String Scanning:** Flags high-interest functions (`gets`, `strcpy`, `sprintf`, `printf`, `system`, `mprotect`, etc.) and extracts printable ASCII strings with exact file offsets and regex filtering.
- **Section Shannon Entropy:** Computes per-section and full-file entropy (`0.00–8.00`), highlighting sections at `>= 7.00` that may indicate packing or encryption.
- **Flexible Output Formats:** Supports ANSI-colored terminal output, structured `--json` for scripting, and `--markdown` ready to paste directly into CTF writeups.

## Quick Example

```bash
git clone https://github.com/gmozzff/elfscope.git
cd elfscope
PYTHONPATH=src python3 -m elfscope ./challenge --strings --string-filter "/bin/sh"
```

Check out the full source code, tests, and documentation on [github.com/gmozzff/elfscope](https://github.com/gmozzff/elfscope).
