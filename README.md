# Panasonic Lumix DMC-FZ45 / DMC-FZ40 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation** for the **Panasonic Lumix DMC-FZ45 / DMC-FZ40** (Venus Engine HD II, Panasonic MN103S / AM33, µITRON RTOS) — powered by our **universal** zero-dependency `lumix_fw_tool.mjs` CLI.

> Never supported by PTool — now 100% decrypted, re-signable bit-for-bit, and decompiled to C.

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Uses the exact same **MT19937 + plaintext bit-parity skip** cipher and 16-byte master key (`0c9ef8efe6cd114f1f441e3e6735c285`) as the DMC-TZ6.
  - Integrity hash verified: `MD5(Plaintext[0x200..EOF])` = `4efd14bf780f382490f98c571dfc6086` (`@0x040..0x04F`).
  - Bit-for-bit roundtrip verified: `SHA-256 = b993b85e456e21264bd9d48b0bdf54db4ef5178dcda6ca1746e53a81253deba7`.
- **Universal Zero-Dependency CLI (`lumix_fw_tool.mjs`)**:
  - Works out-of-the-box on **DMC-FZ45 / FZ40**, **DMC-TZ6 / ZS1**, and other Panasonic Lumix MN103S `UPD` Mode 2 cameras (no external key/state JSON needed, plus `--key <32-hex>` override).
  - Commands: `info`, `decrypt`, `encrypt` (`--version X.YY` + auto MD5), `unpack`, `repack`, `wrap-elf auto`, `scan`.
- **Full C Decompilation Included (`decompiled/fz45_program_all.c`)**:
  - `01_program.bin` mapped at its exact SDRAM execution base **`0x77880000`** (`mn10300:LE:32:default`).
  - **12,513 / 12,515 functions** decompiled (**99.80% clean**, **535,419 lines of C**, ~13 MB) + searchable function index (`decompiled/functions_index.txt`).
- **All 15 Partitions Extracted (`decrypted_partitions/`)**:
  - Bootloader, main program (`5.34 MB`), 4 EEPROM partitions, history log, `opedata`, OSD text & font partitions, face recognition (`ninsho_fc1`/`fc2`), `frame_pack`, and **`avchd_info`** (AVCHD Lite 720p).
- **Modding-Ready Findings**:
  - **59 KB free code cave** (`0x54942C..0x557FFF`) at the tail of `01_program.bin`.
  - **Hidden factory/service entry points**: `A:\FZ40.upd`, `A:\FZ40e.upd`, `\FZ40.AHX`, `A:\FIRMWARE.BIN`, `A:\ROMDATA.BIN`, `A:\SETUP.ADJ`.
  - **Battery lockout UI string** `"THIS BATTERY CANNOT..."` at `0x1061CA` in `09_osdover.bin`.
  - **RAW (`.RW2`/`.RAW`) & AVCHD (`\PRIVATE\AVCHD\BDMV`)** tables located in `01_program.bin`.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | **Universal** zero-dependency Node.js CLI for Panasonic Lumix UPD Mode 2 firmwares |
| `decompiled/fz45_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77880000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 15 extracted partitions from v1.1 + `partitions.json` |
| `FZ45_V11.bin` / `FZ45_V11_DECRYPTED.bin` | Official & decrypted v1.1 firmware images |
| `FZ45_MODDING_BLUEPRINT.md` | Memory map, 15-partition layout, service files, RAW/AVCHD & battery targets |
| `HANDOFF.md` | Quick-start guide to resume reverse engineering / modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## CLI Tool Usage (`lumix_fw_tool.mjs`)

Requires [Node.js](https://nodejs.org/) v18+.

```bash
# Inspect firmware metadata
node lumix_fw_tool.mjs info FZ45_V11.bin

# Decrypt & verify MD5
node lumix_fw_tool.mjs decrypt FZ45_V11.bin FZ45_V11_DECRYPTED.bin

# Quick firmware X-ray
node lumix_fw_tool.mjs scan FZ45_V11_DECRYPTED.bin

# Unpack all 15 partitions
node lumix_fw_tool.mjs unpack FZ45_V11_DECRYPTED.bin decrypted_partitions

# Repack edited partitions & re-encrypt with version bump
node lumix_fw_tool.mjs repack FZ45_V11_DECRYPTED.bin decrypted_partitions FZ45_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FZ45_MOD_DEC.bin FZ45_V12.bin --version 1.20

# Wrap 01_program.bin as ELF32 MN10300 for Ghidra (auto-detects 0x77880000)
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fz45_program.elf auto
```
