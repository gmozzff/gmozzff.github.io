---
title: "Stack Canaries and RELRO in CTF Binary Triage"
date: 2026-12-22 21:00:00 +0700
description: "Understand stack-protector checks, the GNU_RELRO segment, lazy binding, and what canary leaks or full RELRO mean in an authorized CTF lab."
categories: [CTF Notes, Pwn]
tags: [stack-canary, relro, linux, ctf, pwn, binary-mitigations]
---

Stack canaries and RELRO protect different pieces of a Linux process. A canary checks whether a stack frame's guard value changed before a protected function returns. RELRO changes the permissions of relocation-related data after the dynamic loader has written it.

Knowing what each mitigation protects is more useful than treating a checksec summary as a yes/no answer.

## Stack protector: detect a changed stack guard

When a compiler instruments a function, its prologue saves a guard value in the stack frame. Before returning, the function compares the saved value with the process's expected guard. If they differ, control goes to <code>__stack_chk_fail</code> instead of the normal return path.

On common Linux x86-64 builds using glibc, generated code often reads the thread-local guard through <code>%fs:0x28</code>. That offset is an implementation detail, not a universal x86-64 ABI rule. Other compilers, C libraries, and architectures can use different mechanisms.

A canary is a tripwire. It does not stop an out-of-bounds write from changing other data, and it is not present in every function. The compiler's stack-protector option controls which functions receive checks; <code>-fstack-protector-strong</code> covers more common stack-buffer cases than the basic option.

### What an analyst checks

- Look for a guard load in the function prologue and a comparison near the return.
- Check whether the binary references <code>__stack_chk_fail</code>. That is a useful clue, but it does not prove that every interesting function is protected.
- Track whether the bug can disclose the guard. On common glibc x86-64 systems, the low byte is zero, but that convention is not portable and should not be treated as a universal fact.
- Determine which stack values the write can reach. A canary check usually runs at function exit, so a crash there identifies detection rather than the exact source of corruption.

In a CTF challenge, a canary leak can let a solver preserve the value while studying a separate control-flow bug. Without a reliable disclosure or a path that avoids the check, a straightforward overwrite that reaches the return address is likely to fail at the guard comparison.

## RELRO: protect relocation data after startup

The dynamic loader needs writable memory while applying relocations. The linker can mark a range as <code>PT_GNU_RELRO</code>; after startup relocations, the loader changes the covered pages to read-only.

With lazy binding, the loader resolves a PLT function when it is first called. The associated GOT slot must stay writable so the loader can store the final address. This is why <code>-z relro</code> without eager binding is commonly called partial RELRO.

With eager binding, all PLT imports are resolved before normal application code runs. The loader can then protect more of the GOT. A common full-RELRO link command is:

~~~bash
-Wl,-z,relro,-z,now
~~~

The exact protected range depends on the linker and ELF layout. Check the program header and dynamic flags instead of relying only on section names.

~~~bash
readelf -lW ./lab | grep GNU_RELRO
readelf -dW ./lab | grep -E 'BIND_NOW|FLAGS'
readelf -rW ./lab
~~~

Full RELRO blocks the classic technique of redirecting execution by overwriting a writable PLT GOT slot. It does not remove unrelated memory-safety bugs or prove that all writable data is harmless.

## Reproduce the compiler output in a small lab

This sample uses a bounded copy. It is suitable for examining compiler output without adding an unsafe input path:

~~~c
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
~~~

Build it with stack protection, PIE, and full RELRO:

~~~bash
gcc -O0 -g -fstack-protector-strong -fPIE -pie \
    -Wl,-z,relro,-z,now -o lab lab.c

readelf -hW ./lab
readelf -lW ./lab
readelf -dW ./lab
objdump -d ./lab
~~~

Inspect <code>copy_label</code> for a stack-guard save and check before return. The disassembly can vary with compiler version and optimization level, so compare the control flow rather than looking for one exact instruction sequence.

## Think about the protections together

A useful triage table separates the mechanisms:

| Mitigation | Main effect | Question to ask |
| :--- | :--- | :--- |
| Stack protector | Detects a changed stack guard before return | Can the affected function be corrupted without crossing the check, or is there a lab-contained disclosure? |
| RELRO + NOW | Makes the covered relocation data read-only after startup | Is the proposed target actually a writable relocation slot? |
| PIE and ASLR | Randomize code and mapping addresses at runtime | Which addresses are link-time values, and which require a runtime leak? |
| NX | Prevents execution from non-executable data pages | Which existing executable code paths are reachable? |

For authorized CTF work, record what the binary actually enables, inspect the relevant function and program headers, and test a hypothesis only against the challenge binary. A canary and RELRO are separate defenses; bypassing one does not disable the other.
