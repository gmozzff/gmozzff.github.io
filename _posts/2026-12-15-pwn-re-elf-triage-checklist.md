---
title: "Checklist triage nhanh một binary ELF trong CTF Reverse Engineering & Pwn"
date: 2026-12-15 20:00:00 +0700
categories: [CTF Notes, Pwn & RE]
tags: [ctf, pwn, reverse-engineering, elf, gdb, writeup]
---

Trước khi mở Ghidra, IDA hay đặt breakpoint trong GDB, dành 2 phút triage đúng cách giúp bạn xác định ngay hướng tiếp cận và tránh mất thời gian vào ngõ cụt.

## 1. Kiểm tra định dạng, kiến trúc và cơ chế bảo vệ

Chạy nhanh `elfscope` (hoặc `file` + `checksec`):

```bash
elfscope ./chall --strings --string-filter "(flag\{|/bin/sh)"
```

Những điểm cần chú ý ngay lập tức:

| Mitigation | Trạng thái tắt (`Disabled` / `None`) gợi ý hướng nào? |
| :--- | :--- |
| **NX Disabled** | Stack có quyền thực thi (`RWX`) — kiểm tra khả năng chạy shellcode trực tiếp |
| **Canary Disabled** | Stack buffer overflow có thể ghi đè trực tiếp Saved RBP / Return Address |
| **PIE Disabled** | Địa chỉ code/PLT/GOT cố định (`0x40xxxx`) — thuận lợi dựng ROP chain không cần leak binary base |
| **RELRO None / Partial** | Bảng GOT có quyền ghi — xem xét kỹ thuật **GOT Overwrite** (ví dụ qua Format String hoặc arbitrary write) |

## 2. Kiểm tra symbol nhập và chuỗi tĩnh

- Tìm các hàm nhập liệu không kiểm tra độ dài (`gets`, `strcpy`, `scanf("%s")`, `read` với size lớn hơn buffer).
- Tìm các hàm định dạng (`printf(buf)`) để kiểm tra lỗi **Format String**.
- Tìm hàm đích có sẵn (`system`, `win`, `execve`) hoặc chuỗi `/bin/sh` trong `.rodata`.

## 3. Kiểm tra Entropy & dấu hiệu Pack

Nếu tổng entropy hoặc một section bất thường đạt mức `>= 7.00`, binary nhiều khả năng đã bị nén (UPX) hoặc mã hóa payload. Kiểm tra nhanh bằng `strings` xem có dấu vết `UPX!` trước khi phân tích sâu trong decompiler.

## 4. Chuyển sang phân tích tĩnh & động

1. Mở binary trong **Ghidra** hoặc **IDA** để đọc luồng `main`, xác định kích thước buffer và điều kiện rẽ nhánh.
2. Debug động với **GDB (`pwndbg` / `PEDA`)** để đo chính xác offset tới `RIP` bằng cyclic pattern và kiểm tra layout stack/heap thực tế.
3. Viết script khai thác tách rõ chế độ `LOCAL` / `GDB` / `REMOTE` bằng `pwntools`.
