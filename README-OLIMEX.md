# FRANK-C64 pentru Olimex RP2350PC (Rev.A1) / FRANK-C64 for Olimex RP2350PC (Rev.A1)

Port al **frank-c64 v1.08** (emulator Commodore 64 pe RP2350, bazat pe
**Frodo4** — GPL, Christian Bauer) pe placa **Olimex RP2350PC** — HW-validat:
HDMI funcțional, PSRAM 8 MB pe GP8, card SD pe spi1, tastatură/gamepad USB HID,
sunet PWM GP26/27 și **DRIVE 9** — a doua unitate disk (1541 #2), cu test
hardware de utilizator.

A port of **frank-c64 v1.08** (Commodore 64 emulator on RP2350, based on
**Frodo4** — GPL, by Christian Bauer) to the **Olimex RP2350PC** board —
hardware-validated: working HDMI, 8 MB PSRAM on GP8, SD card on spi1,
USB HID keyboard/gamepad, PWM audio on GP26/27 and **DRIVE 9** — the second
disk drive (1541 #2), with user hardware testing.

Upstream: [github.com/rh1tech/frank-c64](https://github.com/rh1tech/frank-c64) ·
Official: **[frank.rh1.tech](https://frank.rh1.tech/)**

---

## Configurare hardware / Hardware configuration

| Subsistem | Detalii |
|---|---|
| MCU | **RP2350B (QFN-80)**, flash 16 MB, **CPU 504 MHz / PSRAM 166 MHz** (valide și 378/133) |
| HDMI | PIO rework: **`out pins, 8`** pe fereastra continuă 12..19, **fără side-set** — ordine neregulată de lane-uri: **D0=12/13, CK=14/15 (în câmp, biții 2/3), D2=16/17, D1=18/19** |
| HDMI conv | tabel **256 indici**, intrare **32 B** (5 din 8 cuvinte folosite): `conv in x,19` / **0x4033**, index shiftat 5, X = base>>13, **bloc 8 KB aliniat 8 KB** |
| HDMI polaritate | **`invert_diffpairs = 0`** — fix culori (XOR-ul suplimentar producea culori complementare pe RP2350PC) |
| PSRAM | 8 MB **APS6404L pe QMI CS1 = GPIO8** — placă fixată; NOTĂ: siliciul e RP2350B, dar PSRAM-ul NU e pe GP47 (auto-detect package greșit aici, fix înainte de detectare) |
| SD | **spi1**: CS=9, SCK=10, MOSI=11, MISO=24 (netlist Rev.A1; wiring-ul upstream PC CLK=6/CMD=7/D0=4/D3=22 era greșit — GPIO22 = LDO codec) |
| NES/SNES pad | **dezactivat** (LATCH=GPIO9 colisionează cu CS-ul cardului SD; NESPAD_ENABLED=0) |
| Tastatură/gamepad | **USB HID** — TinyUSB host pe USB-ul nativ al plăcii; PS/2 off (GPIO0/1 = UEXT1 UART) |
| Consolă UART | **GP0 @ 115200** — stdio UART activat explicit pentru BOARD_PC (upstream îl are OFF) |
| Audio | **PWM GP26 (L) / GP27 (R)** → difuzoare PAM; ambele pe slice 13 (13A/13B) — un singur canal DMA |

## DRIVE 9 — a doua unitate disk / second disk drive

**Română:** Noutatea principală a portării: **Mount 9** — montarea unei imagini
D64 ca **dispozitiv 9** (a doua unitate 1541), la nivel DOS. Util:
`LOAD"FILE",9,1`, `SAVE"FILE",9`, `LOAD"$",9`, copiere disk-to-disk în
jocuri/aplicații cu două unități. Se alege din **F10 → Disk UI → Mount 9
(2nd drive)**.

**English:** The main novelty of this port: **Mount 9** — mounting a D64 image
as **device 9** (a second 1541 drive), at DOS level. Useful for
`LOAD"FILE",9,1`, `SAVE"FILE",9`, `LOAD"$",9` and disk-to-disk copying in
two-drive games/applications. Select it from **F10 → Disk UI → Mount 9
(2nd drive)**.

Limitări (DOS-level): protecțiile/fastloader-ele care vorbesc direct cu
CPU-ul drive-ului (slot-ul cycle-exact) NU funcționează pe dispozitivul 9 —
acesta este un 1541 „DOS-level", ca și drive-ul 8 din acest build (Emul1541Proc
off pe RP2350). Limitations (DOS-level): protection schemes / fastloaders that
talk directly to the drive CPU (cycle-exact path) do NOT work on device 9 —
it is a DOS-level 1541, same as drive 8 in this build (Emul1541Proc off on
RP2350).

## Build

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

Rezultat / Result: `build-c64-7/PCp2-frank-c64-HDMI-504MHz-F66-P166-PWM-v1.08.uf2`.

`BOARD_VARIANT=PC` forțează automat: `PS2_KEYBOARD_ENABLED=OFF` (GPIO0/1 =
UEXT1 UART, nu PS/2) și `UART_ENABLED=ON` (consola pe GP0/GP1).

## DATELE DE JOC — NU sunt incluse / GAME DATA — NOT included

**Română:** `C64-GAMES.zip` și orice imagini disk (`*.d64`), program (`*.prg`),
t64/g64 — **NU sunt incluse în acest repo și NU se publică**, chiar dacă
deseori sunt freeware: drepturile rămân la autori/deținători și datele de joc
rămân locale utilizatorului. Descarcă-le separat (de exemplu de pe
**[CSDb](https://csdb.dk/)** — inventarul legitim de release-uri C64) și
copiază-le pe cardul SD formatat FAT32 în folderul `c64/`.

**English:** `C64-GAMES.zip` and any disk (`*.d64`), program (`*.prg`),
t64/g64 images — **NOT included in this repo and NOT published**, even when
they are commonly freeware: rights remain with the authors/rights-holders and
game data stays local to the user. Download them separately (e.g. from
**[CSDb](https://csdb.dk/)** — the legitimate C64 release archive) and copy
them to a FAT32-formatted SD card in the `c64/` folder.

## Flash

1. Ține apăsat **BOOT1** + apasă **RESET** → apare unitatea **RPI-RP2**.
2. Copiază `PCp2-frank-c64-HDMI-504MHz-F66-P166-PWM-v1.08.uf2` (din
   `build-c64-7/`, sau din Release).
3. Placa repornește: HDMI 640×480@60 → ecranul de start FRANK-C64.

## Controale / Controls

- **F10** — Disk UI (Load/Run, Mount 8, **Mount 9**)
- **F9** — swap joystick port
- **F11** — RESTORE (NMI)
- **Ctrl+Alt+Del** — reset C64 (demontează drive 8/9 + cartuș)
- Tastele de joc / game keys: săgeți = joystick, **R-Ctrl / R-Alt** = fire
- Tastatura completă: mapare VICE-style (vezi README-ul upstream)

## Început rapid / Quick start

1. Flash-uiește firmware-ul (vezi **Flash**).
2. Pe cardul SD (FAT32), folderul `c64/` cu imaginile D64 descărcate separat.
3. **F10** → alege imaginea → **Load (Run)** sau **Mount 9 (2nd drive)**.

## Credits

- **frank-c64 / FRANK (Murmulator)** — Mikhail Matveev (rh1tech); driver VGA,
  PWM audio, build system — DnCraptor
- **Frodo4** — Christian Bauer, GPL (baza emulatorului)
- Suport **Olimex RP2350PC** (ramura PC): HDMI rework (lane-uri neregulate),
  PSRAM GP8, SD spi1, USB HID + UART, DRIVE 9 — portarea noastră, HW-validată

## License

GNU General Public License v2 or later. Vezi / See [LICENSE](LICENSE).
