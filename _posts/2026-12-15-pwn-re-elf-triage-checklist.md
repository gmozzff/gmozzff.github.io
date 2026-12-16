---
title: "Quick ELF Binary Triage Checklist for CTF Reverse Engineering & Pwn"
date: 2026-12-15 20:00:00 +0700
categories: [CTF Notes, Pwn & RE]
tags: [ctf, pwn, reverse-engineering, elf, gdb, writeup]
---

Before opening Ghidra, IDA, or setting breakpoints in GDB, spending two minutes on structured triage quickly reveals the attack surface and prevents chasing dead ends.

## 1. Check Architecture, Format, and Mitigations

Start with `elfscope` (or `file` + `checksec`):

```bash
elfscope ./chall --strings --string-filter "(flag\{|/bin/sh)"
```

Key signals to look for immediately:

| Mitigation | What `Disabled` / `None` Typically Suggests |
| :--- | :--- |
| **NX Disabled** | Executable stack (`RWX`) — check whether direct shellcode execution is viable |
| **Canary Disabled** | Stack buffer overflows can directly overwrite Saved RBP / Return Address |
| **PIE Disabled** | Fixed code/PLT/GOT addresses (`0x40xxxx`) — simplifies building ROP chains without a binary base leak |
| **RELRO None / Partial** | Writable GOT entries — consider **GOT Overwrite** (e.g., via Format String or arbitrary write primitives) |

## 2. Inspect Imported Symbols and Static Strings

- Look for unbounded input sinks (`gets`, `strcpy`, `scanf("%s")`, or `read` calls exceeding buffer capacity).
- Check format sinks (`printf(buf)`, `fprintf`) for potential **Format String** vulnerabilities.
- Scan for built-in win targets (`system`, `execve`, `win`) or useful strings like `/bin/sh` in `.rodata`.

## 3. Check Entropy & Packing Indicators

If the overall binary or an unusual section has Shannon entropy `>= 7.00`, it is likely packed (e.g., UPX) or contains encrypted/compressed payloads. Check `strings` for `UPX!` signatures and unpack before diving into the decompiler.

## 4. Move Into Static & Dynamic Analysis

1. Load the binary in **Ghidra** or **IDA** to trace `main`, map buffer sizes, and inspect control-flow conditions.
2. Debug dynamically with **GDB (`pwndbg` / `PEDA`)** to measure exact `RIP` offsets using cyclic patterns and verify live stack/heap layouts.
3. Structure your `pwntools` exploit script with clean `LOCAL`, `GDB`, and `REMOTE` modes for reproducible testing.
