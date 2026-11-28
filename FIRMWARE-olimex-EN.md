# FRANK-C64 Olimex RP2350PC — Firmware v1.08-olimex

HW-validated firmware for the **Olimex RP2350PC (Rev.A1)** board: working HDMI
(irregular lanes, PIO rework), 8 MB PSRAM on GP8, SD card on spi1, USB HID
keyboard/gamepad, UART console on GP0 and **DRIVE 9** — a second disk drive
(1541 #2), tested on user hardware.

## File

`frank-c64-olimex.uf2` = `PCp2-frank-c64-HDMI-504MHz-F66-P166-PWM-v1.08.uf2`
(build-c64-7: BOARD_VARIANT=PC, VIDEO_TYPE=HDMI, AUDIO_TYPE=PWM, CPU 504 MHz,
PSRAM 166 MHz, USB HID, UART console GP0)

SHA-256:
`c62257440e0c9ccc778c13213a947c93e338f81ea74de7f3455443f780755c37`

## Board config (Rev.A1, RP2350B QFN-80)

- HDMI: PIO **`out pins, 8`** on pins 12..19, **no side-set** — the clock is
  embedded in the data stream (bits 2/3). Lanes **D0=12/13, CK=14/15,
  D2=16/17, D1=18/19** (serializer window = bit0→pin12 ... bit7→pin19);
  `invert_diffpairs=0` (color fix)
- HDMI conv: table **256 indices × 32 B** (5 of 8 words used), address
  `(X<<13) | (index<<5)` — conv program **`in x,19` / 0x4033**, X = base>>13,
  **8 KB block aligned 8 KB**; shift-out **32 bit** (4 fields × 8 bits/word)
- PSRAM: 8 MB APS6404L on QMI **CS1 = GPIO8** (fixed — the silicon is RP2350B,
  but the PSRAM is NOT on GP47)
- SD: **spi1** — CS=9, SCK=10, MOSI=11, MISO=24 (GPIO22 = codec LDO, not DAT3!)
- NES/SNES pad: **off** (LATCH=GPIO9 = SD CS; NESPAD_ENABLED=0)
- Keyboard/gamepad: **USB HID** (TinyUSB host, native RP2350 controller);
  USB CDC stdio mutually exclusive → off
- Debug console: **UART GP0 @ 115200** (GP0/GP1 = UEXT1), explicitly enabled
  for BOARD_PC; PS/2 never initialized
- Audio: **PWM GP26 (L) / GP27 (R)** → filter → PAM8003 → speakers; slice 13
  (13A/13B), single DMA channel (no second channel — pins on the same slice)

## Flash

BOOT1 + RESET → **RPI-RP2** → copy `frank-c64-olimex.uf2`. The board reboots:
HDMI 640×480@60 → FRANK-C64 start screen.

## Required on the SD card (FAT32)

- A `c64/` folder with the disk images (**D64**/D81) downloaded separately by
  the user (e.g. from [CSDb](https://csdb.dk/)) — **game data is NOT included
  in this repo / release**, regardless of freeware status (C64-GAMES.zip stays
  local to the user).

## DRIVE 9 — second drive (DOS-level limitations)

From **F10 → Disk UI → Mount 9 (2nd drive)**: the D64 image becomes **device
9** (DrivePath[1] in Frodo, recreated by IEC::NewPrefs). Useful for:

- `LOAD"FILE",9,1` / `SAVE"FILE",9` / `LOAD"$",9` (directory on screen)
- two-drive games/applications (disk-to-disk copy, backup)

**Limitations (DOS-level):** device 9 is a "DOS-level" 1541, just like drive 8
in this build (Emul1541Proc off on RP2350). Protections and fastloaders that
talk directly to the drive CPU (the cycle-exact path) do NOT work on device 9.
Official firmware on 8 works normally; drive 9 is most useful for standard
LOAD/SAVE/OPEN operations and the two-drive combinations.

## Controls

- **F10** — Disk UI (Load/Run, Mount 8, **Mount 9**)
- **F9** — swap joystick port
- **F11** — RESTORE (NMI)
- **Ctrl+Alt+Del** — C64 reset (unmounts drive 8/9 + cartridge)
- Arrow keys = joystick; **R-Ctrl / R-Alt** = fire
- Full keyboard: VICE-style mapping (see the upstream README)

## Build (exact command)

```bash
cmake -DPICO_SDK_PATH=/path/to/pico-sdk \
      -DPICO_PLATFORM=rp2350-arm-s \
      -DBOARD_VARIANT=PC \
      -DVIDEO_TYPE=HDMI \
      -DAUDIO_TYPE=PWM \
      -DCPU_SPEED=504 \
      -DPSRAM_SPEED=166 \
      -DUSB_HID_ENABLED=ON \
      -DCMAKE_BUILD_TYPE=Release \
      -G Ninja -B build-c64-7 -S .
cmake --build build-c64-7 --parallel 6
```

Result: `build-c64-7/PCp2-frank-c64-HDMI-504MHz-F66-P166-PWM-v1.08.uf2`.
Board-validated: **504/166** (this build) and **378/133**.
`BOARD_VARIANT=PC` forces `PS2_KEYBOARD_ENABLED=OFF` and `UART_ENABLED=ON`.

## Credits

- Source code & port: [rh1tech/frank-c64](https://github.com/rh1tech/frank-c64)
  (Mikhail Matveev) & DnCraptor; Olimex RP2350PC support (PC branch): HDMI
  rework, PSRAM GP8, SD spi1, USB HID + UART, DRIVE 9
- **Frodo4** — Christian Bauer, GPL (emulator basis)
- FatFs — ChaN (BSD); FatFs filesystem driver used for the SD card
