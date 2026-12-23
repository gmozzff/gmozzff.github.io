---
title: "Building a Zero-Dependency RE & Pwn CLI Toolkit in Pure Python"
date: 2026-12-23 10:00:00 +0700
description: "Design notes behind six zero-dependency Python CLI tools for ELF triage, ESP32 firmware analysis, core dumps, ROP gadgets, crypto signatures, and CTF workspaces."
categories: [Security Tools, Binary Analysis]
tags: [python, elf, esp32, pwn, reverse-engineering, cli, tools]
pin: false
---

When triaging a CTF binary, an embedded firmware dump, or a Linux core file, the fastest workflow is often the one that does not break when `pip` cannot reach the internet or when native C extensions fail to compile on a fresh box.

Over the past month, I put together a focused suite of six small, single-purpose CLI tools under [github.com/gmozzff](https://github.com/gmozzff) built on one strict constraint: **Python 3.9+ standard library only, zero external runtime dependencies**.

## Why Zero Dependencies?

Heavy analysis frameworks are great once you are deep inside an investigation, but early triage has different priorities:

* **Instant portability**: Every tool runs anywhere Python 3.9–3.13 is installed—Windows, Linux VMs, WSL, or minimal Docker containers—without needing `pwntools`, `capstone`, or `pyelftools` to be pre-installed.
* **Predictable output for pipelines**: Every CLI supports terminal tables alongside structured `--json` and Markdown output, making it straightforward to pipe triage results into scripts or directly into CTF writeups.
* **Small, auditable parsers**: Reading raw ELF headers, `PT_NOTE` segments, ESP32 partition tables, or sliding-window entropy with `struct` keeps the code transparent and easy to test with synthetic fixtures.

## Overview of the Six-Tool Suite

Each repository follows the same `src/` + `tests/` layout, `unittest` suite, MIT license, and GitHub Actions CI (`ruff` lint + test matrix across Python 3.9–3.13):

| Tool | Primary Focus | Current Status |
| :--- | :--- | :--- |
| [elfscope](https://github.com/gmozzff/elfscope) | Linux ELF32/64 binary triage, checksec mitigations, dangerous symbols, entropy, and string extraction | `v0.2.0` released |
| [espkit](https://github.com/gmozzff/espkit) | ESP32 / ESP32-C3 firmware analysis: partition tables, `0xE9` image headers, Ghidra memory maps, and NVS parsing | `v0.2.0` released |
| [corelens](https://github.com/gmozzff/corelens) | Static Linux ELF core dump and `NT_FILE` memory mapping inspection | `v0.1.0` (`v0.2.0` in progress) |
| [ropfind](https://github.com/gmozzff/ropfind) | Heuristic ROP gadget search for x86-64 and RISC-V ELF binaries | `v0.1.0` (`v0.2.0` in progress) |
| [pwnlab](https://github.com/gmozzff/pwnlab) | Offline ELF triage and repeatable CTF exploit workspace scaffolding | `v0.1.0` (`v0.2.0` in progress) |
| [binhash](https://github.com/gmozzff/binhash) | Static crypto constant detection, Shannon entropy profiling, and packer triage for ELF, PE, and raw files | `v0.1.0` (`v0.2.0` in progress) |

## Core Design Patterns Across the Toolkit

### 1. Defensive Binary Parsing with `struct`

Real-world CTF binaries and firmware images frequently contain stripped section tables, odd alignments, or intentionally mangled headers. Instead of assuming well-formed input, each parser validates slice bounds explicitly before calling `struct.unpack_from`, returning structured warnings rather than crashing with an unhandled `struct.error`.

For example, parsing an ELF header or an ESP32 `0xE9` image segment follows the same defensive pattern:

```python
import struct


def read_u32_le(buf: bytes, offset: int) -> int:
    if offset < 0 or offset + 4 > len(buf):
        raise ValueError(f"Truncated u32 at offset 0x{offset:x}")
    return struct.unpack_from("<I", buf, offset)[0]
```

### 2. Separating Analysis Models from Formatters

Every tool splits its core logic into two clean layers:

1. **Pure analysis layer**: Takes raw bytes or a file path and returns plain `dataclass` objects or dictionaries.
2. **Output renderer**: Formats that exact same data structure into ANSI-clean terminal text, machine-readable JSON, or Markdown tables.

This separation keeps `unittest` suites fast and deterministic—tests can build minimal synthetic ELF or firmware byte buffers in memory and assert directly on the structured result without spawning subprocesses for every case.

### 3. Automated CI & Tag-Driven Releases

Every repository runs two GitHub Actions workflows:

* **`ci.yml`**: Runs `ruff check .` and `python -m unittest` across Python `3.9` through `3.13` on every push and pull request.
* **`release.yml`**: Triggers automatically on `v*` tag pushes to publish a GitHub Release with generated release notes directly from merged PRs.

## Chaining the Tools in a Real Triage Workflow

### Linux Pwn / Reverse Engineering Flow

1. **Initial binary check**: Run `elfscope` to inspect ELF architecture, mitigations (PIE, NX, Canary, RELRO), dangerous imports, and section entropy.
2. **Packing & crypto check**: If entropy spikes or strings look sparse, run `binhash` to spot packed sections or embedded crypto constants.
3. **Gadget & workspace prep**: Use `ropfind` for quick x86-64 or RISC-V gadget discovery and `pwnlab` to scaffold a clean challenge directory.
4. **Post-crash inspection**: When a local test crashes and produces a core dump, inspect `NT_FILE` mappings and crash state statically with `corelens`.

### Embedded Firmware Flow (ESP32 / ESP32-C3)

When reversing an ESP32-C3 flash dump (such as in the pinned **CSC 2026 Final REV03** writeup on this blog), `espkit` handles the repetitive first ten minutes automatically:

* Locates and decodes the partition table (`nvs`, `phy_init`, `factory`, `ota_*`).
* Parses the `0xE9` application image header and segment layout.
* Exports a Ghidra-friendly memory map and dumps readable NVS key-value entries before you even open a disassembler.

## What's Next for `v0.2.0`

With `elfscope v0.2.0` and `espkit v0.2.0` now tagged and released, the next milestone brings `binhash`, `corelens`, `pwnlab`, and `ropfind` up to `v0.2.0` with deeper analysis capabilities—sliding-window entropy and batch scanning in `binhash`, `NT_PRSTATUS`/`NT_AUXV` crash correlation in `corelens`, template profiles in `pwnlab`, and bad-byte filtering plus gadget categorization in `ropfind`.

All six repositories are open-source under the MIT license—feel free to explore the code, open issues, or adapt the parsers for your own CTF workflow.