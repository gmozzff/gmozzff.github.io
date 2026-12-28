---
title: "ESP32-C3 Memory Layout and Ghidra Setup"
date: 2026-12-22 20:00:00 +0700
description: "How ESP32-C3 DROM, IROM, IRAM, and DRAM windows work, how to parse esp_app_desc_t, and how to map raw firmware in Ghidra."
categories: [Firmware, Reverse Engineering]
tags: [esp32-c3, firmware, ghidra, esp-idf, memory-map, risc-v]
---

An ESP32-C3 firmware dump isn't a flat ELF you can just drop into Ghidra and hit Analyze. It's a raw flash image with a bootloader, partition table, and `0xE9` app segments that only make sense once they're mapped to the right virtual addresses.

Here are the notes I keep handy when setting up an ESP32-C3 dump in Ghidra.

## Main ESP32-C3 address windows

Unlike the older Xtensa-based ESP32, the ESP32-C3 runs a 32-bit RISC-V core. Its flash cache maps external flash into separate data and instruction windows:

| Region | Typical window | Purpose |
| :--- | :--- | :--- |
| DROM | `0x3C000000 - 0x3C7FFFFF` | Read-only data from flash (strings, const tables) |
| IROM | `0x42000000 - 0x427FFFFF` | Code fetched from external flash |
| DRAM SRAM | `0x3FC80000 - 0x3FCDFFFF` | Data access to internal SRAM |
| IRAM SRAM | `0x4037C000 - 0x403DFFFF` | Instruction access to internal SRAM |

Those 8 MiB DROM/IROM windows are virtual cache ranges configured by the bootloader MMU, not the physical flash size on the board. Same idea for DRAM/IRAM: exact usable bounds depend on the chip revision and linker script, so check the ESP32-C3 Technical Reference Manual if a segment lands somewhere weird.

## Inspect the dump before opening Ghidra

ESP application images start with magic byte `0xE9`, followed by segments that each store their own load address and length. In a full flash dump, the bootloader at `0x0` also starts with `0xE9`, so don't stop at the first `0xE9` you see.

Find the partition table first (usually at `0x8000`), locate the `factory` or `ota_*` app partition, and read the segment headers from there. Keep two numbers straight:

- **File offset:** where the bytes sit inside your `.bin` dump.
- **Load address:** where the CPU actually sees those bytes after the MMU maps them.

Mixing those two up is the fastest way to break every string reference in Ghidra.

Inside the DROM segment, ESP-IDF apps start with a 256-byte `esp_app_desc_t` struct marked by magic `0xABCD5432`. Parsing it gives you the project name, firmware version, build date/time, ESP-IDF version, and ELF SHA-256 right away.

## Mapping segments in Ghidra

Import the app image (or full dump) as a **Raw Binary** and pick 32-bit little-endian RISC-V (`RISCV:LE:32:default`). Don't let Ghidra auto-analyze before remapping, or it will disassemble everything at `0x0` with broken xrefs.

If you don't want to type every memory block by hand, I use `espkit` to print the segment table and generate a Ghidra mapping script:

```bash
espkit flash_dump.bin --markdown -o triage.md --ghidra-script map_esp32c3.py
```

Run `map_esp32c3.py` from Ghidra's Script Manager to create the DROM, IROM, and IRAM blocks at their real load addresses, check the block permissions in Window -> Memory Map, and then run Auto Analyze.

## Mistakes that waste time

- **Using file offsets as load addresses:** a segment at file offset `0x12000` might belong at `0x3C00xxxx` in DROM.
- **Importing the whole 4 MB dump as one block:** bootloader, partition table, NVS, and app code don't belong in the same flat region.
- **Using an Xtensa ESP32 memory map on an ESP32-C3:** ESP32-C3 is RISC-V and has different base addresses.
- **Forgetting to delete the default `ram` block at `0x0`:** overlapping blocks will confuse Ghidra's analyzer.
