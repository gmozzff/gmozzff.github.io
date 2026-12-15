---
title: "elfscope: Tự xây dựng công cụ phân tích ELF không phụ thuộc thư viện ngoài"
date: 2026-12-15 21:00:00 +0700
categories: [Security Tools, Binary Analysis]
tags: [elf, reverse-engineering, pwn, python, tools]
pin: true
---

Chào mừng đến với blog kỹ thuật của mình — nơi lưu trữ các ghi chú **Reverse Engineering**, **Binary Exploitation (Pwn)** và writeup CTF.

Để mở màn, mình giới thiệu **[`elfscope`](https://github.com/gmozzff/elfscope)** — công cụ CLI viết hoàn toàn bằng Python Standard Library (0 dependency) giúp thực hiện bước triage đầu tiên trên mọi binary ELF32/ELF64 trong một lệnh duy nhất.

## Tại sao mình viết `elfscope`?

Mỗi khi nhận một bài CTF Pwn hoặc Reverse Engineering, quy trình quen thuộc luôn là chạy lần lượt `file`, `checksec`, `readelf`, `strings` và kiểm tra entropy xem binary có bị pack không. `elfscope` gom toàn bộ quy trình đó thành một công cụ gọn nhẹ, chạy được ngay trên mọi môi trường Linux/Kali/WSL mà không cần cài thêm thư viện ngoài.

## Các tính năng chính

- **Parse trực tiếp ELF32 & ELF64** (little-endian và big-endian) để trích xuất kiến trúc, Entry Point, Interpreter, `DT_NEEDED` và bảng symbol (`.dynsym`, `.symtab`).
- **Kiểm tra cơ chế bảo vệ:** `RELRO` (Full/Partial/None), `Stack Canary`, `NX`, `PIE/DSO`, `FORTIFY_SOURCE`, `RPATH/RUNPATH`, và trạng thái `Stripped`.
- **Quét bề mặt lỗi phổ biến:** Tự động gắn cờ các hàm nguy hiểm (`gets`, `strcpy`, `sprintf`, `printf`, `system`, `mprotect`...) và trích chuỗi ASCII kèm offset bằng regex.
- **Tính Shannon Entropy từng section:** Cảnh báo nhanh các section có entropy `>= 7.00` (dấu hiệu pack hoặc mã hóa).
- **Xuất báo cáo linh hoạt:** Hỗ trợ Terminal, `--json` và `--markdown` để dán thẳng vào writeup.

## Ví dụ sử dụng nhanh

```bash
git clone https://github.com/gmozzff/elfscope.git
cd elfscope
PYTHONPATH=src python3 -m elfscope ./challenge --strings --string-filter "/bin/sh"
```

Bạn có thể xem toàn bộ mã nguồn và đóng góp tại [github.com/gmozzff/elfscope](https://github.com/gmozzff/elfscope).
