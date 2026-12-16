---
title: "CSC 2026 Final — REV03 Reverse Engineering Writeup (ESP32-C3 Firmware)"
date: 2026-12-16 09:00:00 +0700
categories: [CTF Writeups, Reverse Engineering]
tags: [ctf, reverse-engineering, csc-2026, esp32, risc-v, ghidra, firmware, hill-cipher, writeup]
author: 0xT4mR3v
pin: true
---

*By: `0xT4mR3v`*

### Challenge: REV03

![REV03 Challenge Description](/assets/img/posts/csc-2026-final-rev03/img-00.png)

The challenge provides a flash dump from a smart safe running on an **ESP32-C3**, which requires the right token to unlock. The token goes through a custom transformation before being compared, and the flag itself is encrypted with AES — so locating the token verification logic is only half the battle.

For firmware inspection I used a hex editor and **Ghidra**, and wrote the solver in **Python**.

## 1. Inspecting the Firmware

### File Structure

Before jumping straight into Ghidra, let's inspect the dump first:

![Initial file inspection](/assets/img/posts/csc-2026-final-rev03/img-01.png)

The file is exactly **4 MB**. Output from `file` isn't very trustworthy here, so I switched to inspecting the raw hex.

The first byte is `0xe9` — the standard ESP image magic. On an ESP32-C3, however, both the bootloader at `0x0` and the application image start with `0xe9`, so that byte alone doesn't tell us whether this is a standalone app or a full flash dump.

The exact 4 MB size strongly points to a full flash dump (compiled app images have irregular sizes, whereas SPI flash chips come in 2/4/8/16 MB — and 4 MB is standard on ESP32-C3). If it's a full dump, the partition table should sit at `0x8000`:

![Partition table at 0x8000](/assets/img/posts/csc-2026-final-rev03/img-02.png)

Sure enough, the partition table is right at `0x8000`, giving us the following layout:

| Partition | Offset | Purpose |
| :--- | :--- | :--- |
| `nvs` | `0x9000` | Stores safe state blobs (`b0`..`b3`) |
| `phy_init` | `0xf000` | RF calibration data |
| `factory` | `0x10000` | Main application firmware |

So we have the bootloader at `0x0`, the main app at `0x10000` (starting with another `0xe9` magic byte), and `nvs` at `0x9000`. Near the beginning of the file we also see the string `v5.3`, indicating it was built with **ESP-IDF v5.3**.

### Extracting `app.bin` and `nvs.bin`

We only need the application partition for reversing and the NVS partition for stored data, so let's carve out `app.bin` and `nvs.bin` using `dd`:

![Extracting app.bin and nvs.bin with dd](/assets/img/posts/csc-2026-final-rev03/img-03.png)

This gives us two clean files:

![Extracted app.bin and nvs.bin](/assets/img/posts/csc-2026-final-rev03/img-04.png)

Next, let's run `strings` on `app.bin` to see what the binary reveals:

![Strings output from app.bin](/assets/img/posts/csc-2026-final-rev03/img-05.png)

The strings already sketch out the behavior: the firmware prompts for a token and prints `ACCESS GRANTED` on success. There is also `TOKEN ROTATED`, implying a token rotation mechanism, and `U OPEN C SET` hints at two commands: `U` to unlock the safe and `C` to change the token. Now let's reverse how the token is verified.

## 2. Analyzing the Application in Ghidra

### Selecting the Architecture

Now we load `app.bin` into Ghidra. Unlike older Xtensa-based ESP32 chips, the **ESP32-C3** uses **32-bit RISC-V**, so we must select 32-bit little-endian RISC-V with compressed instructions enabled — picking the wrong language will produce garbage disassembly:

![Selecting RISC-V 32-bit little-endian in Ghidra](/assets/img/posts/csc-2026-final-rev03/img-06.png)

Select **`RISCV / default / 32 / little / gcc`** (the second entry).

Because we imported a raw binary, Ghidra maps the entire file starting at `0x0`. In reality, the code executes at `0x42000020`, while instructions like `lui a0, 0x3c034` reference read-only data in `0x3c03xxxx`. Since the two regions are far apart, rebasing the whole file won't work — we need to map each segment individually.

### Remapping Memory Segments

When Ghidra asks whether to analyze immediately, click **No**. Right now the binary still sits at `ram:00000000`, so running auto-analysis early would disassemble instructions without resolving string references.

![Initial Ghidra memory view](/assets/img/posts/csc-2026-final-rev03/img-07.png)

Open **Window → Memory Map**, delete the default `ram` block (the underlying `FileBytes` remain intact), and click **Add Memory Block** to create these two blocks (Type: `Default`, Source: `File Bytes` of `app.bin`):

| Name | Start Address | Length | File Offset | Permissions / Role |
| :--- | :--- | :--- | :--- | :--- |
| `drom` | `0x3c030020` | `0xa828` | `0x20` | `R` — Strings and constants |
| `irom` | `0x42000020` | `0x20538` | `0x10020` | `R + X` — Main application code |

The two `iram` blocks (`0x40380000` / `0x4038433c`) aren't needed for the core logic and can be skipped.

After remapping, run **Analysis → Auto Analyze** with default options. Then open **Window → Defined Strings** to locate `ACCESS GRANTED` or `TOKEN?`, and check **References → Show References to Address**.

### Locating the Token Verification Function

`Show References` comes up empty — Ghidra's RISC-V analyzer often misses split `lui`/`addi` address pairs, leaving xrefs blank even though code references those strings.

The token verification function lives at **`0x42007812`**. Press **G** to jump there; if Ghidra hasn't created a function yet and displays `??`, press **D** to disassemble. After renaming variables for readability, the decompiled logic looks like this:

```c
int verify(const char *token)
{
    uint8_t transformed[0x40];
    int transformed_len = 0;

    int result = FUN_ram_42006ad6(
        (const uint8_t *)token,
        transformed,
        sizeof(transformed),
        &transformed_len
    );

    if (result == 0) {
        return 0;  // Invalid token or disallowed character.
    }

    if (transformed_len == 40 &&
        memcmp(transformed, (void *)0x3fc8f4ec, 40) == 0) {
        return 1;  // Token matches: unlock safe.
    }

    return 0;
}
```

![Decompiled verify function in Ghidra](/assets/img/posts/csc-2026-final-rev03/img-08.png)

The input token is never compared directly: it first passes through `FUN_ram_42006ad6`, must produce exactly 40 bytes (matching the length of NVS blob `b0`), and must match the buffer at `0x3fc8f4ec`. Note that `handle_line` invokes this indirectly via `ecall` (`a7 = 0xa`) through a trap handler that dispatches to `0x42007812`, but that dispatch layer doesn't alter the verification logic.

### The Transformation Function: Hill Cipher (mod 256)

Double-clicking `FUN_ram_42006ad6` reveals three nested loops: an outer loop iterating in 8-byte blocks, and two inner loops (`i`, `j` from `0` to `7`). The core operation is:

```c
acc += (uint8_t)input[block + j] * matrix[i * 8 + j];
out[block + i] = (uint8_t)acc;
```

Each output byte is the dot product of an 8-byte input block with a row of `matrix`, truncated to 1 byte (i.e., modulo 256).

`matrix` points to `0x3fc8f40c`, which holds the 64-byte `b3` blob — an exact 8×8 matrix. This is a **Hill cipher modulo 256**: given the key matrix (`b3`) and ciphertext (`b0`), inverting the matrix mod 256 directly recovers the token.

One important detail: incomplete trailing blocks are padded with `'A'` (`0x41`) instead of `0x00`, so we must strip trailing `'A'` bytes after decryption (and pad with `'A'` when re-verifying).

Renaming `FUN_ram_42006ad6` to `hill_transform` (select the symbol and press **L**):

![Renamed hill_transform function in Ghidra](/assets/img/posts/csc-2026-final-rev03/img-09.png)

## 3. Recovering the Token and Decrypting the Flag

Now we return to the terminal where we extracted `nvs.bin`.

Our Python solver will:
1. Parse the ESP32 NVS pages to extract blobs `b0`..`b3`.
2. Build the 8×8 matrix from `b3`, compute its inverse mod 256 via Gauss-Jordan elimination, and multiply by `b0` to recover the token.
3. Re-run `hill(token)` to verify it reproduces `b0` exactly.
4. Derive the AES-256-CBC key as `SHA-256(token)` with `IV = b2`, and decrypt `b1` to obtain the flag.

Install `pycryptodome` if needed (on Kali Linux, add `--break-system-packages`):

```bash
pip3 install pycryptodome --break-system-packages
```

`solve.py` (placed in the same directory as `nvs.bin`):

```python
#!/usr/bin/env python3
import hashlib
import struct

from Crypto.Cipher import AES

# Parse blobs b0..b3 from ESP32 NVS partition
data = open("nvs.bin", "rb").read()
PAGE = 4096
blobs = {}

for p in range(len(data) // PAGE):
    page = data[p * PAGE : (p + 1) * PAGE]
    if struct.unpack("<I", page[:4])[0] == 0xFFFFFFFF:  # empty page
        continue

    bitmap, entries = page[32:64], page[64:]
    i = 0

    while i < 126:
        st = (bitmap[i // 4] >> ((i % 4) * 2)) & 3  # 2-bit entry state
        if st == 3:
            i += 1
            continue

        e = entries[i * 32 : (i + 1) * 32]
        typ = e[1]  # 0x42 = blob data
        span = e[2]
        key = e[8:24].split(b"\x00")[0].decode(errors="ignore")

        if st == 2 and typ == 0x42:
            dlen = struct.unpack("<H", e[24:26])[0]
            blobs[key] = entries[(i + 1) * 32 : (i + 1) * 32 + dlen]

        i += span if span > 0 else 1

b0, b1, b2, b3 = blobs["b0"], blobs["b1"], blobs["b2"], blobs["b3"]
print("b0", len(b0), b0.hex())
print("b3", len(b3), b3.hex())


# Invert 8x8 matrix mod 256 via Gauss-Jordan (pivot must be odd)
def inv256(a):
    return pow(a, -1, 256)


def mat_inv_mod256(M):
    n = len(M)
    A = [
        row[:] + [1 if i == j else 0 for j in range(n)]
        for i, row in enumerate(M)
    ]

    for c in range(n):
        piv = next(r for r in range(c, n) if A[r][c] % 2 == 1)
        A[c], A[piv] = A[piv], A[c]

        inv = inv256(A[c][c] % 256)
        A[c] = [(x * inv) % 256 for x in A[c]]

        for r in range(n):
            if r != c and A[r][c] % 256:
                f = A[r][c] % 256
                A[r] = [
                    (A[r][k] - f * A[c][k]) % 256
                    for k in range(2 * n)
                ]

    return [row[n:] for row in A]


M = [[b3[i * 8 + j] for j in range(8)] for i in range(8)]
Minv = mat_inv_mod256(M)

# Recover token = Minv * b0 in 8-byte blocks
pw = bytearray()

for blk in range(0, len(b0), 8):
    out = b0[blk : blk + 8]
    pw += bytes(
        sum(Minv[j][i] * out[i] for i in range(8)) % 256
        for j in range(8)
    )

token = bytes(pw).rstrip(b"A")  # strip 'A' padding
print("\n[+] Unlock TOKEN:", token.decode())


# Re-verify Hill(token) == b0
def roundup8(L):
    return L + 8 if L % 8 == 0 else L + (8 - L % 8)


def hill(inp):
    s3 = roundup8(len(inp))
    buf = inp + b"A" * (s3 - len(inp))
    out = bytearray()

    for b in range(0, s3, 8):
        for i in range(8):
            out.append(sum(buf[b + j] * M[i][j] for j in range(8)) % 256)

    return bytes(out)


print("[+] Verify Hill(token) == b0:", hill(token) == b0)

# Key = SHA256(token), AES-256-CBC, IV = b2
key = hashlib.sha256(token).digest()
pt = AES.new(key, AES.MODE_CBC, b2).decrypt(b1)
flag = pt[:-pt[-1]]  # strip PKCS7 padding

print("\n[+] FLAG:", flag.decode())
```

## 4. Result

Running `python3 solve.py`:

![Running solve.py to recover token and flag](/assets/img/posts/csc-2026-final-rev03/img-10.png)

- **Token:** `UvuvwevwevweOnyetenyevweUgwemubwemOsas`
- **Flag:** **`CSCV2026{class1c_r3sp3ct}`**
