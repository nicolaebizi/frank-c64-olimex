# FRANK-C64 Olimex RP2350PC — Firmware v1.08-olimex

Firmware HW-validat pentru placa **Olimex RP2350PC (Rev.A1)**: HDMI funcțional
(lane-uri neregulate, rework PIO), PSRAM 8 MB pe GP8, card SD pe spi1,
tastatură/gamepad USB HID, consola UART GP0 și **DRIVE 9** — a doua unitate
disk (1541 #2), testată pe hardware de utilizator.

## Fișier

`frank-c64-olimex.uf2` = `PCp2-frank-c64-HDMI-504MHz-F66-P166-PWM-v1.08.uf2`
(build-c64-7: BOARD_VARIANT=PC, VIDEO_TYPE=HDMI, AUDIO_TYPE=PWM, CPU 504 MHz,
PSRAM 166 MHz, USB HID, consolă UART GP0)

SHA-256:
`c62257440e0c9ccc778c13213a947c93e338f81ea74de7f3455443f780755c37`

## Config placă (Rev.A1, RP2350B QFN-80)

- HDMI: PIO **`out pins, 8`** pe pins 12..19, **fără side-set** — clock-ul
  e încapsulat în fluxul de date (biții 2/3). Lane-uri **D0=12/13,
  CK=14/15, D2=16/17, D1=18/19** (fereastra serializatorului = bit0→pin12
  ... bit7→pin19); `invert_diffpairs=0` (fix culori)
- HDMI conv: tabel **256 indici × 32 B** (5 din 8 cuvinte folosite), adresa
  `(X<<13) | (index<<5)` — program conv **`in x,19` / 0x4033**, X =
  base>>13, bloc **8 KB aliniat 8 KB**; shift-out **32 bit** (4 câmpuri × 8
  bit/word)
- PSRAM: 8 MB APS6404L pe QMI **CS1 = GPIO8** (fixat — siliciul e RP2350B, dar
  PSRAM-ul NU e pe GP47)
- SD: **spi1** — CS=9, SCK=10, MOSI=11, MISO=24 (GPIO22 = LDO codec, nu DAT3!)
- NES/SNES pad: **off** (LATCH=GPIO9 = CS-ul SD; NESPAD_ENABLED=0)
- Tastatură/gamepad: **USB HID** (TinyUSB host, controller nativ RP2350);
  USB CDC stdio exclus reciproc → off
- Consolă debug: **UART GP0 @ 115200** (GP0/GP1 = UEXT1), activată explicit
  pentru BOARD_PC; PS/2 never initialized
- Audio: **PWM GP26 (L) / GP27 (R)** → filtru → PAM8003 → difuzoare; slice 13
  (13A/13B), un singur canal DMA (fără al doilea canal — pins pe același slice)

## Flash

BOOT1 + RESET → **RPI-RP2** → copiază `frank-c64-olimex.uf2`. Placa
repornește: HDMI 640×480@60 → ecranul de start FRANK-C64.

## Necesar pe cardul SD (FAT32)

- Folderul `c64/` cu imaginile disk (**D64**/D81) descărcate separat de
  utilizator (ex. de pe [CSDb](https://csdb.dk/)) — **datele de joc NU sunt
  incluse în acest repo / release**, indiferent de statutul freeware
  (C64-GAMES.zip rămâne local utilizatorului).

## DRIVE 9 — a doua unitate (limitările DOS-level)

Din **F10 → Disk UI → Mount 9 (2nd drive)**: imaginea D64 devine **dispozitiv
9** (DrivePath[1] în Frodo, recreat de IEC::NewPrefs). Util pentru:

- `LOAD"FILE",9,1` / `SAVE"FILE",9` / `LOAD"$",9` (director pe ecran)
- jocuri/aplicații cu două unități (copiere disk-to-disk, backup)

**Limitări (DOS-level):** dispozitivul 9 este un 1541 „DOS-level", ca și
drive-ul 8 din acest build (Emul1541Proc off pe RP2350). Protecțiile și
fastloader-ele care vorbesc direct cu CPU-ul drive-ului (calea cycle-exact)
NU funcționează pe dispozitivul 9. Firmware-ul oficial pe 8 funcționează
normal; unitatea 9 este cea mai utilă pentru operații standard LOAD/SAVE/OPEN
și combinatele cu două unități.

## Controale

- **F10** — Disk UI (Load/Run, Mount 8, **Mount 9**)
- **F9** — swap joystick port
- **F11** — RESTORE (NMI)
- **Ctrl+Alt+Del** — reset C64 (demontează drive 8/9 + cartuș)
- Săgeți = joystick; **R-Ctrl / R-Alt** = fire
- Tastatura completă: mapare VICE-style (vezi README-ul upstream)

## Build (comanda exactă)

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

Rezultat: `build-c64-7/PCp2-frank-c64-HDMI-504MHz-F66-P166-PWM-v1.08.uf2`.
Valide pe placă: **504/166** (acest build) și **378/133**.
`BOARD_VARIANT=PC` forțează `PS2_KEYBOARD_ENABLED=OFF` și `UART_ENABLED=ON`.

## Credits

- Cod sursă & portare: [rh1tech/frank-c64](https://github.com/rh1tech/frank-c64)
  (Mikhail Matveev) & DnCraptor; suport Olimex RP2350PC (ramura PC): HDMI
  rework, PSRAM GP8, SD spi1, USB HID + UART, DRIVE 9
- **Frodo4** — Christian Bauer, GPL (baza emulatorului)
- FatFs — ChaN (BSD); FatFs filesystem driver folosit pentru cardul SD
