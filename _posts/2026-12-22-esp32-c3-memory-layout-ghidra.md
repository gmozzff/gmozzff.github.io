---
title: "ESP32-C3 Memory Layout and Ghidra Setup"
date: 2026-12-22 20:00:00 +0700
description: "Map ESP32-C3 DROM, IROM, IRAM, and DRAM address windows, decode esp_app_desc_t, and prepare a raw firmware image in Ghidra."
categories: [Firmware, Reverse Engineering]
tags: [esp32-c3, firmware, ghidra, esp-idf, memory-map, risc-v]
---

An ESP32-C3 application binary is a sequence of image headers and loadable segments, not a flat ELF file. Before analyzing code in Ghidra, identify the chip, parse each segment's load address, and map the bytes to the right address space.

This note covers the common ESP32-C3 memory windows used by ESP-IDF applications. Exact usable regions depend on the chip revision, linker script, and flash configuration. Refer to the [ESP32-C3 Technical Reference Manual](https://documentation.espressif.com/esp32-c3_technical_reference_manual_en.pdf) for the complete address map.

## The main address windows

The ESP32-C3 uses a RISC-V 32-bit core. Its flash cache maps external flash into separate data and instruction windows:

| Region | Common address window | Use |
| :--- | :--- | :--- |
| DROM | <code>0x3C000000–0x3C7FFFFF</code> | Read-only application data, including constant tables and strings |
| IROM | <code>0x42000000–0x427FFFFF</code> | Instructions fetched from external flash |
| DRAM SRAM | <code>0x3FC80000–0x3FCDFFFF</code> | Data access to internal SRAM |
| IRAM SRAM | <code>0x4037C000–0x403DFFFF</code> | Instruction access to internal SRAM |

The DROM and IROM windows are virtual cache mappings. Their 8 MiB address ranges do not mean the board has 8 MiB of flash. The bootloader configures the flash MMU to map the available flash contents into these windows. DRAM and IRAM are access paths into internal memory; do not treat every address in their broad ranges as usable SRAM.

ESP-IDF separates the memory buses: DROM and DRAM are accessed through the data bus, while IROM and IRAM are accessed through the instruction bus. See the [ESP-IDF memory types guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/memory-types.html) for the platform-specific details.

## Read the image before opening Ghidra

The ESP image starts with magic byte <code>0xE9</code>. Each segment then carries a load address and length before its payload. A flash dump may also contain a bootloader and partition table, so the first <code>0xE9</code> byte alone does not identify the application.

For a full flash dump, first locate the partition table and the app partition. Then use the app segment headers to distinguish file offsets from load addresses:

- The file offset tells you where bytes live in the dump.
- The load address tells Ghidra where the CPU sees those bytes after the bootloader configures the MMU.
- They are different values and should not be substituted for one another.

The DROM segment of an application binary begins with the 256-byte <code>esp_app_desc_t</code> structure. The [ESP-IDF image-format reference](https://github.com/espressif/esp-idf/blob/master/docs/en/api-reference/system/app_image_format.rst) documents its fields. The structure starts with magic <code>0xABCD5432</code> and includes the project version, project name, compile time/date, ESP-IDF version, and ELF SHA-256. A parser can use the magic word to avoid interpreting unrelated DROM bytes as metadata.

## Map the segments in Ghidra

Create a new Ghidra project and import the raw application image or full dump as a raw binary. For an ESP32-C3, select the RISC-V little-endian 32-bit language, commonly displayed as <code>RISCV:LE:32:default</code>. The image header is metadata; the code lives in the segment payloads.

A quick triage command can print the segment table and write a mapping script:

~~~bash
espkit flash_dump.bin --markdown -o triage.md --ghidra-script map_esp32c3.py
~~~

Run the generated script from Ghidra's Script Manager. It reads the input dump path embedded by <code>espkit</code> and creates initialized DROM, IROM, and IRAM blocks at the segment load addresses. Review the block list and permissions after running the script. A segment outside those three regions remains visible in the report but is not mapped by this helper.

## Common mistakes

- **Treating file offsets as addresses.** A segment at file offset <code>0x12000</code> can be mapped at a DROM address such as <code>0x3C00xxxx</code>.
- **Importing the whole flash dump as one code block.** Bootloader, partition-table, NVS, and app bytes have different roles.
- **Using the ESP32 map for every ESP chip.** ESP32-C3 is RISC-V; many other ESP32 variants use Xtensa and have different memory maps.
- **Assuming the full virtual window is backed by flash.** MMU mappings and the board's flash size limit the actual contents.
- **Mapping a segment twice.** Existing Ghidra blocks can overlap a generated block; resolve conflicts before analysis.

A useful first pass is to record the partition offsets, inspect the app header and segment list, decode <code>esp_app_desc_t</code>, and then let Ghidra analyze the correctly mapped code. Keep the chip-specific TRM nearby when a segment falls outside the common windows shown above.
