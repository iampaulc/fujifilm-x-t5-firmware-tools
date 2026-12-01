# fujifilm-x-t5-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T5** (`FWUP0030.DAT`, v4.50).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T5** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0030.DAT` (v4.50, 109.37 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `99b8b71607b5cc94435447b704427c780669b94758e8cc8ffbc136f0ced885f9` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x300274.bin` | `0x300274` | 64-bit | `0x1101000` | `0x14d9b5c` | 1 | `decompiled/stream_00_0x300274.c.gz` |
| `stream_01_0x820274.bin` | `0x820274` | 64-bit | `0x28eb000` | `0x292ffa4` | 1 | `decompiled/stream_01_0x820274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0030.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0030.DAT
node open-camera-firmware.mjs unpack FWUP0030.DAT unpacked/
```
