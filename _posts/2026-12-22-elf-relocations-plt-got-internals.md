---
title: "ELF Relocations and PLT/GOT Internals on x86-64"
date: 2026-12-22 19:00:00 +0700
description: "A practical guide to dynamic ELF relocations, R_X86_64_JUMP_SLOT, PLT/GOT resolution, PIE load bias, and RELRO."
categories: [CTF Notes, Binary Analysis]
tags: [elf, linux, x86-64, relocation, plt, got, dynamic-linking]
---

Dynamic imports in an ELF executable are connected to shared-library functions at runtime. On Linux x86-64, the relocation records, Global Offset Table (GOT), Procedure Linkage Table (PLT), and dynamic loader cooperate to resolve those calls.

This note follows one imported function from the executable's relocation table to its resolved address. It focuses on common x86-64 ELF files; linker flags and newer PLT layouts can change the exact instructions.

## The records behind an imported call

A dynamically linked executable usually has relocation records in sections such as <code>.rela.dyn</code> and <code>.rela.plt</code>. At runtime, the loader primarily follows dynamic tags, including <code>DT_JMPREL</code>, <code>DT_PLTRELSZ</code>, and <code>DT_PLTREL</code>. Section names are useful when inspecting a file, but the dynamic tags are what make the tables discoverable at runtime.

An x86-64 <code>Elf64_Rela</code> record has three fields:

| Field | Meaning |
| :--- | :--- |
| <code>r_offset</code> | The virtual address of the location to update. For a position-independent object, add the object's load bias at runtime. |
| <code>r_info</code> | Packs the dynamic-symbol index and relocation type. The upper 32 bits hold the symbol index; the lower 32 bits hold the type. |
| <code>r_addend</code> | The explicit addend used by the relocation formula. |

A typical imported function uses <code>R_X86_64_JUMP_SLOT</code>. Its <code>r_offset</code> identifies the GOT slot used by the PLT entry. A symbol reference in <code>.rela.dyn</code> may instead use <code>R_X86_64_GLOB_DAT</code>, which also fills a GOT slot but is normally resolved during startup.

## Lazy binding, one call at a time

With lazy binding enabled, the first call to an imported function takes a longer path:

1. The caller branches to the function's PLT entry.
2. The PLT entry jumps through its GOT slot. Before resolution, the slot routes execution back into the PLT resolver sequence.
3. The PLT resolver passes the corresponding relocation index to the dynamic loader.
4. The loader looks up the symbol using the dynamic symbol and string tables, then writes the resolved address into the GOT slot.
5. The call proceeds to the shared-library implementation. Later calls use the updated slot.

The exact stub is not a stable byte pattern. Classic PLT entries often contain an indirect jump, a relocation index, and a branch to PLT0. Newer toolchains can use <code>.plt.sec</code>, Intel CET's <code>endbr64</code>, or linker-specific layouts. Confirm addresses with the relocation table and disassembly instead of assuming a fixed PLT stride.

## Inspect a binary

Use read-only tools to compare the relocation, dynamic-tag, and instruction views:

~~~bash
readelf -dW ./chall | grep -E 'JMPREL|PLTRELSZ|PLTREL|BIND_NOW'
readelf -rW ./chall
readelf -SW ./chall | grep -E '\.plt|\.got'
objdump -d -j .plt -j .plt.sec ./chall
~~~

A relocation line may resemble this abbreviated form:

~~~text
000000004018  000300000007 R_X86_64_JUMP_SLOT 0000000000000000 puts + 0
~~~

The offset is the GOT slot's link-time virtual address. It is not necessarily a file offset, nor is it the process's final absolute address. For a PIE or shared object, the runtime address is the load bias plus <code>r_offset</code>. Use the program headers to map virtual addresses to file bytes.

## Where RELRO changes the picture

The dynamic loader needs to write relocation results. A binary linked with <code>-z relro</code> marks a range described by <code>PT_GNU_RELRO</code> for read-only protection after relocation. With lazy binding, unresolved PLT slots still need writes later, so the linker leaves the relevant GOT area writable.

Adding eager binding with <code>-z now</code> resolves PLT entries at startup. The loader can then protect the GOT portion covered by RELRO. This combination is commonly called full RELRO:

~~~bash
-Wl,-z,relro,-z,now
~~~

Full RELRO removes the classic writable-GOT target from the usual CTF playbook. It does not prevent every memory-corruption bug, and it does not make code or data addresses predictable. PIE and ASLR remain separate protections.

## A compact analysis checklist

- Locate <code>DT_JMPREL</code> and the associated relocation size.
- Match each <code>R_X86_64_JUMP_SLOT</code> symbol to its GOT slot.
- Disassemble the corresponding PLT entry and note whether the file uses lazy binding or an eager-binding layout.
- Check <code>PT_GNU_RELRO</code> and <code>BIND_NOW</code> together; a section name alone does not prove runtime permissions.
- Account for the PIE load bias before comparing static and runtime addresses.

These relationships make relocation tables useful for binary triage, debugging, and authorized CTF analysis. They also explain why a tool can report a GOT slot reliably while treating a guessed PLT address as a heuristic.
