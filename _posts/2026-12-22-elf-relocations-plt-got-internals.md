---
title: "ELF Relocations and PLT/GOT Internals on x86-64"
date: 2026-12-22 19:00:00 +0700
description: "How dynamic imports get resolved on Linux x86-64: .rela.plt, R_X86_64_JUMP_SLOT, lazy binding, PIE load bias, and RELRO."
categories: [CTF Notes, Binary Analysis]
tags: [elf, linux, x86-64, relocation, plt, got, dynamic-linking]
---

When a dynamically linked Linux binary calls something like `puts`, it doesn't know where `puts` lives in libc until runtime. On x86-64, the relocation table, PLT, GOT, and dynamic loader (`ld.so`) wire that call up for you.

Here's a short reference on how one imported call actually travels from the relocation entry to libc.

## Relocation records

In an ELF64 binary, dynamic relocations usually sit in `.rela.dyn` and `.rela.plt`. Section names are handy when reading a file statically, but at runtime `ld.so` looks at dynamic tags (`DT_JMPREL`, `DT_PLTRELSZ`, `DT_PLTREL`) instead.

Each `Elf64_Rela` entry has three fields:

| Field | What it holds |
| :--- | :--- |
| `r_offset` | Virtual address to patch (add the load bias at runtime if PIE/shared object) |
| `r_info` | Upper 32 bits = dynamic symbol index, lower 32 bits = relocation type |
| `r_addend` | Explicit addend for the relocation calculation |

Normal imported functions use `R_X86_64_JUMP_SLOT`, where `r_offset` points directly to that function's GOT slot. Global data or eager references in `.rela.dyn` typically use `R_X86_64_GLOB_DAT`.

## How lazy binding works

With lazy binding enabled, the first call to an imported function takes a detour:

1. Code calls the function's PLT stub.
2. The PLT stub jumps indirectly through its GOT slot. Before resolution, that slot just points back into the next instruction of the PLT stub.
3. The stub pushes the relocation index and jumps to `PLT0`, which calls into `ld.so`.
4. `ld.so` resolves the symbol name and overwrites the GOT slot with the real address in libc.
5. Execution continues into libc. Every call after that jumps straight through the updated GOT slot.

One thing to watch out for: modern toolchains often use `.plt.sec` and Intel CET `endbr64` instructions, so PLT entry sizes and layouts aren't always the classic 16-byte stubs from old tutorials. Always check `readelf` and the actual disassembly rather than assuming a fixed stride.

## Commands to inspect a binary

```bash
readelf -dW ./chall | grep -E 'JMPREL|PLTRELSZ|PLTREL|BIND_NOW'
readelf -rW ./chall
readelf -SW ./chall | grep -E '\.plt|\.got'
objdump -d -j .plt -j .plt.sec ./chall
```

A typical jump-slot entry looks like this:

```text
000000004018  000300000007 R_X86_64_JUMP_SLOT 0000000000000000 puts + 0
```

Here `0x4018` is the link-time virtual address of `puts`'s GOT slot, not a file offset. If the binary is PIE, the real address in GDB will be `pie_base + 0x4018`.

## Where RELRO fits in

Because `ld.so` has to write resolved addresses into the GOT, linking with `-z relro` marks the `PT_GNU_RELRO` range read-only after startup, while leaving `.got.plt` writable if lazy binding is still on (Partial RELRO).

Adding `-z now` (`-Wl,-z,relro,-z,now`) forces `ld.so` to resolve all PLT entries at startup so the GOT can be locked down read-only too (Full RELRO). That takes GOT overwrites off the table, though PIE and ASLR are still separate checks.

## Quick check order when reversing

1. Check `DT_JMPREL` and `readelf -rW` to map each `R_X86_64_JUMP_SLOT` to its GOT slot.
2. Disassemble `.plt` / `.plt.sec` to see whether lazy or eager binding is in use.
3. Verify `PT_GNU_RELRO` and `BIND_NOW` together instead of trusting section names.
4. Remember to add the PIE base before comparing static `readelf` offsets with GDB addresses.
