# Panasonic Lumix DMC-FZ45 / DMC-FZ40 — Reverse Engineering & Modding Blueprint

## 1. Hardware & Execution Environment

- **Camera**: Panasonic Lumix DMC-FZ45 (Europe/Asia) / DMC-FZ40 (North America)
- **SoC**: Panasonic **Venus Engine HD II** (MN103S / AM33 32-bit RISC, `mn10300:LE:32:default`)
- **RTOS**: µITRON
- **Firmware Analyzed**: `FZ45_V11.bin` (`v1.1` / BCD `0x0111`, `10 814 976` bytes / `0xA50600`)
- **UPD Encryption**: Panasonic **UPD Mode 2** (`encMode=1`, `hashMode=2`)
  - Uses the **exact same MT19937 + plaintext bit-parity skip cipher** and the **exact same 16-byte master key** (`0c9ef8efe6cd114f1f441e3e6735c285`) discovered on the Lumix DMC-TZ6!
  - Integrity check: `MD5(Plaintext[0x200..EOF])` stored at `0x040..0x04F` (`4efd14bf780f382490f98c571dfc6086`).
  - Bit-for-bit roundtrip verified: `SHA-256 = b993b85e456e21264bd9d48b0bdf54db4ef5178dcda6ca1746e53a81253deba7`.

---

## 2. Partition Table (15 Partitions at `0x000400`)

| # | Name | File Offset | Size | Flash Address | Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x000600` | `0x004000` (16 KB) | `0x00000000` | MN103S bootloader (`MOV 0x754FFFF0, A0 ; MOV A0, SP`, MMIO `0x9C01501A/1C`) |
| `01` | `program` | `0x004600` | `0x558000` (5.34 MB) | `0x00010000` | Main µITRON firmware, SDRAM load base **`0x77880000`** |
| `02` | `storage` | `0x55C600` | `0x000000` (0 B) | `0x00600000` | EEPROM region marker |
| `03` | `eep_ow_a` | `0x55C600` | `0x002000` (8 KB) | `0x00600000` | EEPROM overwrite bank A |
| `04` | `eep_ow_b` | `0x55E600` | `0x002000` (8 KB) | `0x00604000` | EEPROM overwrite bank B |
| `05` | `eep_adj` | `0x560600` | `0x003000` (12 KB) | `0x00608000` | Sensor/lens calibration parameters |
| `06` | `eep_fix` | `0x563600` | `0x005000` (20 KB) | `0x0060B000` | Fixed hardware constants |
| `07` | `history` | `0x568600` | `0x010000` (64 KB) | `0x00610000` | System error & diagnostic log |
| `08` | `opedata` | `0x578600` | `0x028000` (160 KB) | `0x00620000` | Operation data |
| `09` | `osdover` | `0x5A0600` | `0x240000` (2.25 MB) | `0x00648000` | UTF-16LE multilingual UI strings (magic `0x12345678`) |
| `10` | `osddata` | `0x7E0600` | `0x200000` (2.00 MB) | `0x00888000` | Fonts & UI bitmaps |
| `11` | `ninsho_fc1` | `0x9E0600` | `0x004000` (16 KB) | `0x011B4000` | Face recognition / authentication data 1 |
| `12` | `ninsho_fc2` | `0x9E4600` | `0x018000` (96 KB) | `0x011B8000` | Face recognition / authentication data 2 |
| `13` | `frame_pack` | `0x9FC600` | `0x050000` (320 KB) | `0x011D4000` | Photo frame overlays |
| `14` | `avchd_info` | `0xA4C600` | `0x004000` (16 KB) | `0x01224000` | AVCHD Lite 720p video configuration/metadata |

---

## 3. Discovered Subsystems & Modding Entry Points (`01_program.bin`)

- **Exact SDRAM Load Address (VMA)**: **`0x77880000`** (reset vector `0x77880018` at offset `0x0000`).
- **Free Code Cave**: `0x54942C..0x557FFF` (**59.0 KB** of `0xFF` padding at the tail of `01_program.bin`).
- **Model Identity Block**:
  - `0x00FF10` (`0x7788FF10`): `DMC-FZ40`
  - `0x00FF30` (`0x7788FF30`): `FZ40_`
  - Shared codebase reference: `DMC-GF1` at `0x3A0BC8`
- **Hidden Factory / Service Entry Points**:
  - `A:\FZ40e.upd` (`0x3DFFF9`) / `A:\FZ40.upd` (`0x3E0005`)
  - `\FZ40.AHX` (`0x3E000F`) / `\FZ40E.AHX` (`0x3E001A`)
  - `A:\FIRMWARE.BIN` (`0x3B10E1`) / `B:\FIRMWARE.BIN` (`0x3B10D1`)
  - `A:\ROMDATA.BIN` (`0x3B10C2`) / `B:\ROMDATA.BIN` (`0x3B10B3`)
  - `A:\SETUP.ADJ` (`0x377105`) / `B:\SETUP.ADJ` (`0x3770F7`)
- **RAW & AVCHD Video**:
  - `.RW2` (`0x37524B`, `0x3B5576`, `0x3B5981`, `0x3B59C4`) and `.RAW` (`0x375251`, `0x3B557C`, `0x3B5987`, `0x3B59F3`)
  - `\PRIVATE\AVCHD\BDMV` (`0x3654D7`) — potential target for bitrate/time-limit mods (never supported by PTool!).
- **Battery Lockout (`09_osdover.bin`)**:
  - UTF-16LE string `"THIS BATTERY CANNOT..."` at offset **`0x1061CA`**.
