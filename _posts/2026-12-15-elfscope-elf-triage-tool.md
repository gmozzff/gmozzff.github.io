---
title: "elfscope: A Zero-Dependency ELF Triage CLI in Python"
description: "A small pure-Python CLI tool I wrote to replace running file, checksec, readelf, strings, and entropy checks by hand."
date: 2026-12-15 21:00:00 +0700
categories: [Security Tools, Binary Analysis]
tags: [elf, reverse-engineering, pwn, python, tools]
---

Every time I open a new Linux pwn or RE challenge, the first two minutes are always the exact same loop: `file`, `checksec`, `readelf`, `strings`, and checking whether any section looks packed.

I wrote [elfscope](https://github.com/gmozzff/elfscope) to pack all of that into a single command using only the Python standard library, so it works out of the box on Linux, Kali, and WSL without installing anything extra.

## What it checks

- **ELF32/64 headers:** endianness, arch, entry point, interpreter, `DT_NEEDED` libraries, and `.dynsym` / `.symtab` symbols.
- **Mitigations:** RELRO (Full/Partial/None), Stack Canary, NX, PIE, `FORTIFY_SOURCE`, `RPATH`/`RUNPATH`, and whether the binary is stripped.
- **Interesting symbols & strings:** highlights common sinks/targets (`gets`, `strcpy`, `sprintf`, `printf`, `system`, `mprotect`, etc.) and pulls ASCII strings with file offsets and regex filtering.
- **Section entropy:** calculates Shannon entropy per section and flags anything `>= 7.00` that might be packed or encrypted.
- **Output formats:** colored terminal output by default, plus `--json` for scripts and `--markdown` for writeups.

## Quick usage

```bash
git clone https://github.com/gmozzff/elfscope.git
cd elfscope
PYTHONPATH=src python3 -m elfscope ./challenge --strings --string-filter "/bin/sh"
```

Source code and tests are up at [github.com/gmozzff/elfscope](https://github.com/gmozzff/elfscope).
