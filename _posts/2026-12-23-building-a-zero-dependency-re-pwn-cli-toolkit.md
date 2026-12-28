---
title: "Why I Built 6 Zero-Dependency RE & Pwn CLI Tools in Pure Python"
date: 2026-12-23 10:00:00 +0700
description: "Notes on building elfscope, espkit, corelens, ropfind, pwnlab, and binhash using only the Python standard library."
categories: [Security Tools, Binary Analysis]
tags: [python, elf, esp32, pwn, reverse-engineering, cli, tools]
pin: false
---

Whenever I spin up a fresh VM or minimal Docker container for a CTF, half the time `pip` is broken, there's no internet, or some native C extension refuses to compile. I got tired of dealing with that during the first five minutes of a challenge, so over the past month I wrote six small CLI tools under [github.com/gmozzff](https://github.com/gmozzff).

The only hard rule I set for all of them: **Python 3.9+ standard library only, no external dependencies.**

## Why bother with zero dependencies?

Big tools like Ghidra, IDA, and pwntools are irreplaceable once you're actually reversing or writing an exploit. For quick first-pass triage, though, I wanted something I can drop onto Windows, Linux, WSL, or a stripped container and run immediately.

A few practical things came out of keeping them small:

- They run anywhere Python 3.9 to 3.13 is installed without setting up a venv.
- Every tool outputs plain terminal tables, `--json` for piping into scripts, and `--markdown` for pasting straight into writeups.
- Parsing raw ELF headers, `PT_NOTE` segments, or ESP32 partition tables directly with `struct` keeps the code short enough to read in one sitting and easy to unit test.

## The 6 tools

All six repos share the same `src/` + `tests/` layout, `unittest` suite, MIT license, and GitHub Actions CI (`ruff` + Python 3.9-3.13 matrix):

| Tool | What it does | Status |
| :--- | :--- | :--- |
| `elfscope` | ELF32/64 triage, checksec, dangerous symbols, entropy, strings | v0.2.0 |
| `espkit` | ESP32 / ESP32-C3 partition tables, `0xE9` headers, Ghidra maps, NVS | v0.2.0 |
| `corelens` | Static Linux ELF core dump and `NT_FILE` mapping inspector | v0.1.0 |
| `ropfind` | Heuristic ROP gadget search for x86-64 and RISC-V | v0.1.0 |
| `pwnlab` | Offline ELF runtime triage and CTF folder scaffolding | v0.1.0 |
| `binhash` | Crypto constant detection, Shannon entropy, packer checks | v0.1.0 |

## A few patterns I reused across all six

### Bounds-checking raw binary reads

CTF binaries and firmware dumps love having stripped section tables, weird alignments, or intentionally broken headers. Instead of letting `struct.unpack_from` crash halfway through a file, every parser checks bounds first and returns warnings when something is truncated:

```python
import struct


def read_u32_le(buf: bytes, offset: int) -> int:
    if offset < 0 or offset + 4 > len(buf):
        raise ValueError(f"Truncated u32 at offset 0x{offset:x}")
    return struct.unpack_from("<I", buf, offset)[0]
```

### Keeping parsing separate from printing

Each tool splits the parser from the formatter. The core functions take bytes or a file path and return plain dataclasses/dicts, and the CLI layer formats them into text, JSON, or Markdown. That makes tests fast because I can build tiny synthetic ELF or firmware buffers in memory without spawning subprocesses.

## How I actually use them

For a normal Linux pwn/RE binary, I run `elfscope` first to see arch, mitigations, imports, and entropy. If entropy looks packed or strings are missing, I run `binhash`. From there it's `ropfind` for quick gadgets, `pwnlab` to set up the working folder, and `corelens` if a local crash drops a core file.

For ESP32-C3 firmware dumps (like the CSC 2026 REV03 challenge pinned on the homepage), `espkit` saves the repetitive first ten minutes: it finds the partition table, parses the `0xE9` segments, dumps readable NVS entries, and spits out a Ghidra script to map the memory blocks.

## What's left

`elfscope` and `espkit` are already on `v0.2.0`. Next up is bringing `binhash`, `corelens`, `pwnlab`, and `ropfind` to `v0.2.0` (sliding-window entropy, `NT_PRSTATUS`/`NT_AUXV` crash details, pwnlab templates, and bad-byte filtering in `ropfind`). Everything is MIT-licensed on GitHub if you want to poke around or borrow the parsers.
