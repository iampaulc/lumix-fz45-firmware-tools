# Session Handoff — Panasonic Lumix DMC-FZ45 / DMC-FZ40

Point any new AI session or developer to this file (`HANDOFF.md`) + `FZ45_MODDING_BLUEPRINT.md`.

## What Is Already Done (100% Verified)
1. **Crypto Verified Bit-for-Bit via Universal Tool (`lumix_fw_tool.mjs`)**:
   - `FZ45_V11.bin` uses the exact same Panasonic **UPD Mode 2** cipher (MT19937 + plaintext parity skip) and the exact same 16-byte master key (`0c9ef8efe6cd114f1f441e3e6735c285`) as the DMC-TZ6.
   - `lumix_fw_tool.mjs` has zero external dependencies (generates the MT19937 state directly from the key, supports `--key` override, `info`, `decrypt`, `encrypt --version`, `unpack`, `repack`, `wrap-elf auto`, and `scan`).
   - Roundtrip verified bit-for-bit: `SHA-256 = b993b85e456e21264bd9d48b0bdf54db4ef5178dcda6ca1746e53a81253deba7`.
2. **All 15 Partitions Extracted** in `decrypted_partitions/` (`00_boot.bin` .. `14_avchd_info.bin`).
3. **Full Ghidra 12.2 MN103S C Decompilation Exported** in `decompiled/fz45_program_all.c` + `decompiled/functions_index.txt` (base VMA `0x77880000`).

## Quick Commands
```bash
# Inspect firmware header
node lumix_fw_tool.mjs info FZ45_V11.bin

# Decrypt & verify MD5
node lumix_fw_tool.mjs decrypt FZ45_V11.bin FZ45_V11_DECRYPTED.bin

# Unpack all 15 partitions
node lumix_fw_tool.mjs unpack FZ45_V11_DECRYPTED.bin decrypted_partitions

# Quick firmware X-ray
node lumix_fw_tool.mjs scan FZ45_V11_DECRYPTED.bin

# Repack edited partitions and re-encrypt with version bump
node lumix_fw_tool.mjs repack FZ45_V11_DECRYPTED.bin decrypted_partitions FZ45_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FZ45_MOD_DEC.bin FZ45_V12.bin --version 1.20

# Wrap 01_program.bin as ELF32 MN10300 (auto-detects 0x77880000)
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fz45_program.elf auto
```

## Suggested Next Steps
1. **3rd-Party Battery Unlock**: Trace callers of `"THIS BATTERY CANNOT..."` (`09_osdover.bin` @ `0x1061CA`) in `decompiled/fz45_program_all.c` (note: official v1.1 was specifically a battery compatibility update!).
2. **AVCHD Lite 720p Bitrate / Recording Limit Mods**: Inspect `14_avchd_info.bin` and AVCHD handlers in `decompiled/fz45_program_all.c`.
3. **RAW / Hidden Feature Flags**: Trace `.RW2`/`.RAW` and service mode triggers (`A:\FZ40.upd`, `\FZ40.AHX`, `A:\FIRMWARE.BIN`).
