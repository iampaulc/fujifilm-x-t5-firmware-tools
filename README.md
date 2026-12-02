# Fujifilm X-T5 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-T5** (Unknown, Type 6) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (XP5 Signed Setup Envelope)**
- **Firmware Tested**: `FWUP0030.DAT` (v4.50, 109.37 MB)
- **SHA-256**: `99b8b71607b5cc94435447b704427c780669b94758e8cc8ffbc136f0ced885f9`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x300274.bin` | `0x300274` | 64-bit | `0x1101000` | `0x14d9b5c` | 1 | `decompiled/stream_00_0x300274.c.gz` |
| `stream_01_0x820274.bin` | `0x820274` | 64-bit | `0x28eb000` | `0x292ffa4` | 1 | `decompiled/stream_01_0x820274.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0030.DAT
node open-camera-firmware.mjs unpack FWUP0030.DAT unpacked/
```
