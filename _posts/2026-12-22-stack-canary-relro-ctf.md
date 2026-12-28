---
title: "Stack Canaries and RELRO in CTF Binary Triage"
date: 2026-12-22 21:00:00 +0700
description: "Quick notes on how stack canaries and RELRO actually work under the hood, and what to check beyond checksec output."
categories: [CTF Notes, Pwn]
tags: [stack-canary, relro, linux, ctf, pwn, binary-mitigations]
---

Running `checksec` on a challenge binary gives you a quick green/red summary, but it helps to know what stack canaries and RELRO actually protect and where their limits are.

## Stack canaries

When a function is compiled with stack protection, the prologue copies a guard value onto the stack right before the saved registers and return address. Before returning, the epilogue compares that slot against the expected guard. If they don't match, it jumps straight to `__stack_chk_fail`.

On Linux x86-64 with glibc, you'll usually see the guard loaded from `%fs:0x28`. Keep in mind that's a glibc/Linux detail, not a universal x86-64 rule; other libc implementations and architectures do it differently.

A canary is just a tripwire. It doesn't stop an out-of-bounds write from corrupting local variables before the guard, and not every function even gets one. `-fstack-protector-strong` instruments way more functions than the basic flag, so don't assume seeing `__stack_chk_fail` in imports means the specific function you care about is protected.

What I usually check in disassembly:

- Does the target function actually load and check the guard in its prologue/epilogue?
- Can I leak it? On glibc x86-64 the lowest byte is usually `0x00` to stop casual string leaks (`puts`/`printf`), though overwriting that single null byte is a classic CTF trick when you have a print right after.
- Does the crash happen inside `__stack_chk_fail`? Remember that only tells you the canary was touched at function exit, not which write caused it.

## RELRO (Partial vs. Full)

The dynamic loader needs writable memory while resolving symbols at startup. When you link with `-z relro`, the linker puts relocation structures in a `PT_GNU_RELRO` segment so the loader can flip those pages to read-only once startup finishes.

With lazy binding (the default), PLT imports aren't resolved until the first time you call them, so the `.got.plt` slots have to stay writable. That's **Partial RELRO**.

If you also pass `-z now`, the loader resolves every PLT import up front at startup (`BIND_NOW`) and marks the whole GOT read-only afterward. That's **Full RELRO**:

```bash
-Wl,-z,relro,-z,now
```

Don't trust section names alone; check the program headers and dynamic tags directly:

```bash
readelf -lW ./lab | grep GNU_RELRO
readelf -dW ./lab | grep -E 'BIND_NOW|FLAGS'
readelf -rW ./lab
```

Full RELRO kills the classic GOT overwrite, though obviously it does nothing against other bugs like heap corruption, stack pivots, or overwriting function pointers stored elsewhere in writable memory.

## Checking the compiler output yourself

If you want to see both in action on a tiny test binary:

```c
#include <stdio.h>

__attribute__((noinline))
static int copy_label(const char *source) {
    char label[32];
    snprintf(label, sizeof label, "%s", source);
    return label[0];
}

int main(void) {
    return copy_label("firmware-lab");
}
```

Compile with stack protector, PIE, and full RELRO, then inspect it:

```bash
gcc -O0 -g -fstack-protector-strong -fPIE -pie     -Wl,-z,relro,-z,now -o lab lab.c

readelf -hW ./lab
readelf -lW ./lab
readelf -dW ./lab
objdump -d ./lab
```

Look at `copy_label` in `objdump` and you'll see the `%fs:0x28` load at the top and the `xor`/`je`/`call __stack_chk_fail` check right before `ret`.

## Quick triage summary

| Mitigation | What it stops | First question to ask |
| :--- | :--- | :--- |
| Stack canary | Blind stack overwrites past the guard | Can I leak the canary, or is the target function unprotected? |
| Full RELRO | Overwriting GOT entries | Is there another writable target (stack, heap, hooks, function pointers)? |
| PIE + ASLR | Hardcoded code/libc addresses | Where can I get a runtime leak? |
| NX | Running shellcode on the stack/heap | What existing code paths or ROP gadgets are available? |

Each mitigation is independent, so bypassing one doesn't magically turn off the others. Check the actual disassembly and program headers instead of guessing from a one-line `checksec` banner.
