---
title: "Quick ELF Triage Checklist for CTF RE & Pwn"
description: "The short 2-minute checklist I run on Linux ELF binaries before opening Ghidra or GDB."
date: 2026-12-15 20:00:00 +0700
categories: [CTF Notes, Pwn]
tags: [ctf, pwn, reverse-engineering, elf, gdb]
---

Before firing up Ghidra or setting breakpoints in GDB, spending two minutes on basic triage usually saves a lot of wasted time. This is the quick order I run through on Linux ELF challenges.

## 1. Arch, format, and mitigations

Start with `elfscope` (or `file` + `checksec`):

```bash
elfscope ./chall --strings --string-filter "(flag\{|/bin/sh)"
```

What I look for right away:

| Mitigation | If disabled / partial |
| :--- | :--- |
| NX disabled | Stack is RWX; check if direct shellcode works |
| Canary disabled | Stack overflows can hit saved RBP / return address directly |
| PIE disabled | Fixed code/PLT/GOT addresses (`0x40xxxx`); no binary leak needed for ROP |
| RELRO none / partial | GOT is writable; GOT overwrite might be on the table |

## 2. Imports and strings

- Check for classic unsafe input calls (`gets`, `strcpy`, `scanf("%s")`, or `read` with a size larger than the buffer).
- Check `printf(buf)` / `fprintf` calls for format string bugs.
- Look for obvious win helpers (`system`, `execve`, `win`) or `/bin/sh` sitting in `.rodata`.

## 3. Entropy and packers

If overall entropy or a code section is `>= 7.00`, it's probably packed (UPX, etc.) or holding encrypted data. Check `strings` for `UPX!` and unpack it before wasting time in the decompiler.

## 4. Jump into Ghidra and GDB

- Open the binary in Ghidra or IDA, trace `main`, check buffer sizes and branch conditions.
- Use GDB (`pwndbg` / `GEF`) with cyclic patterns to verify exact RIP offsets and stack/heap layout.
- Keep your `pwntools` script split into `LOCAL`, `GDB`, and `REMOTE` modes so switching to the remote target doesn't break anything.
