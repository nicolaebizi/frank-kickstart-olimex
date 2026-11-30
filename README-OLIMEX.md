# FRANK Kickstart — Olimex RP2350-PC (RO + EN)

Portul launcherului **frank-kickstart** (rh1tech) pe tabla **Olimex RP2350-PC** (RP2350A, 16 MB flash, 8 MB PSRAM). The Olimex port of the **frank-kickstart** firmware launcher.

## RO — Despre

**frank-kickstart** este un launcher de firmware-uri UF2 pentru plăci RP2350 cu ieșire HDMI: un browser de card SD cu cover art, care scrie firmware-ul ales direct în flash, fără BOOTSEL și fără computer. Se pornește de pe card (`kickstart/`), afișează lista `.uf2`-urilor pe un ecran HDMI 640x480@60, iar la instalare scrie firmware-ul în flash și îl lansează (reboot controlat prin watchdog scratch). Butoanele rămân în launcher: orice tastă în timpul contoarin invers de 4 secunde deschide meniul.

Acest depozit este portul pentru **Olimex RP2350-PC**:

| Semnal | GPIO (Olimex RP2350-PC) |
|--------|--------------------------|
| HDMI HSTX CLK-/+, D0-/+, D1-/+, D2-/+ | **12–19** (ordinea liniilor Rev.A1 a Olimex) |
| SD card (SPI1) CS / SCK / MOSI / MISO | **9 / 10 / 11 / 24** |
| Consolă debug UART0 TX / RX | **0 / 1** (115200 baud) |
| PSRAM CS (QMI CS1) | **GP8** — forțat! |
| NES/SNES, PS/2 | — nu există pe placă (pinii nu sunt expuși; GPIO22 = codec LDO) |

La fel ca originalul, necesită **16 MB flash** și **8 MB PSRAM**; input-ul vine exclusiv din **USB HID** (gamepad-uri și tastaturi, host USB nativ).

### FIX-urile portului Olimex (fata de M1/M2/Z0)

1. **PSRAM CS = 8 forțat** — `get_psram_pin()` returnează întotdeauna GPIO 8, indiferent de pachetul siliciului (pe Olimex PSRAM-ul e legat fizic la GP8; detectarea RP2350A/RP2350B e ocolită).
2. **Rețeta PSRAM „war1" (QPI 126 MHz)** — ca pe build-ul frank-war1 OLIMEX, dovedit pe această placă la 252 MHz: reset la modul SPI la pornire (alt firmware poate lăsa PSRAM-ul în QPI și comanda 0x35 se garblează), apoi `0x35` QPI-enable la divisor direct 10, apoi citire quad `0xEB` / scriere quad `0x38` cu dummy 6; 252 MHz / PSRAM_MAX_FREQ_MHZ 133 → divisor 2 = **126 MHz SCK**, RXDELAY 3.
3. **Flash la 63 MHz fixat** — frecvența flash-ului QMI e pin-uită explicit la divizor 4 (63 MHz, în limita de 80 MHz a QMI-ului pe această placă; RXDELAY 4), ca să nu poate regresa niciodată la div 3 = 84 MHz.
4. **Tastatura USB „ungated"** — driverele nespad/ps2kbd sunt compilate off pe OLIMEX (pinii nu sunt expuși), iar input-ul USB HID (tastatură + gamepad) e activ mereu, fără condiții.
5. **Ștergerea scratch[1-3]** — la consumarea `SCRATCH_MAGIC_BOOT`, `before_main()` golește watchdog `scratch[1..3]`: un seter vechi lăsat de un alt firmware (de ex. `'P3BT'` în scratch[1]) nu mai ajunge la firmware-ul următor.
6. **Instalare atomică** — markerul ZERO_BLOCK (`FLASH_MAGIC_OVER`, sectorul 0 original al imaginii) e scris ** ultima**, după toate celelalte sectoare: o întrerupere lasă launcherul „neinstalat" (meniul), niciodată „instalat + imagine parțială" (buclă de crash). Blocurile UF2 cu flagul „file container" (0x8000) sunt ignorate.

Bonus: la boot se rulează un **self-test PSRAM** (2 MB, 5 pattern-uri) înainte de alocări, rezultatul apare pe UART0.

### Build

```bash
export PICO_SDK_PATH=/cale/catre/pico-sdk
cmake -B build-olimex-cs8 -S . -DBOARD_VARIANT=OLIMEX
cmake --build build-olimex-cs8
# rezultat: build-olimex-cs8/frank-kickstart.uf2
```

### Instalare

1. Puneți `frank-kickstart.uf2` pe placă în mod BOOTSEL (țineți apăsat BOOTSEL la conectare și copiați fișierul).
2. Pe cardul SD (FAT32/exFAT) creați directorul `kickstart/` și puneți pentru fiecare firmware:
   - `nume.uf2` — firmware-ul
   - `nume.bmp` — cover art (opțional, BMP indexat 8-bit, max 240x320)
   - `nume.xml` — metadata (opțional):

```xml
<firmware>
  <title>Nume Firmware</title>
  <version>1.00</version>
  <author>Autor</author>
  <website>https://example.com</website>
  <description>Descriere.</description>
  <boards>olimex</boards>
</firmware>
```

3. Introduceți cardul, porniți: la prima pornire apare meniul; se alege firmware-ul (Stânga/Dreapta + Enter pe tastatură USB sau gamepad USB), launcherul îl scrie în flash cu progress vizibil și îl lansează.

### Compatibilitate (din `kickstart/`, pe OLIMEX)

**Merge:** DOOM/frank-idtech1, **frank-war1** (Quake 1), **frank-c64**, **frank-snes**, **frank-386**, **prince** (Prince of Persia) și clonele lor construite pentru `olimex`/RP2350A cu 16 MB flash.

**NU merge:** **Speccy** (pico-speccy/SpeccyP, build-urile 16 MB) și **frank-os** — au layout de flash special pe 16 MB care intră în conflict cu zona launcherului. Acestea se instalează **manual** (BOOTSEL, direct pe placă).

## EN — About

**frank-kickstart** is a UF2 firmware launcher for RP2350 boards with HDMI output: an SD card browser with cover art that writes the chosen firmware straight into the board's flash, without BOOTSEL or a computer. It runs from the SD card (`kickstart/`), lists the `.uf2` files on a 640x480@60 HDMI screen, and boots the installed firmware through a controlled watchdog reboot. Pressing any key during the 4-second countdown opens the menu.

This repository is the port for the **Olimex RP2350-PC**:

| Signal | GPIO (Olimex RP2350-PC) |
|--------|--------------------------|
| HDMI HSTX CLK-/+, D0-/+, D1-/+, D2-/+ | **12–19** (Olimex Rev.A1 lane order) |
| SD card (SPI1) CS / SCK / MOSI / MISO | **9 / 10 / 11 / 24** |
| Debug console UART0 TX / RX | **0 / 1** (115200 baud) |
| PSRAM CS (QMI CS1) | **GP8** — forced! |
| NES/SNES, PS/2 | — not present on the board (pins not broken out; GPIO22 is the codec LDO) |

Like the original, it needs **16 MB flash** and **8 MB PSRAM**; input is USB HID only (gamepads and keyboards, native USB host).

### Olimex port fixes (vs. M1/M2/Z0)

1. **PSRAM CS = 8 forced** — `get_psram_pin()` always returns GPIO 8 regardless of the silicon package (the PSRAM is hard-wired to GP8 on this board; the RP2350A/RP2350B detection is bypassed).
2. **The "war1" PSRAM recipe (QPI 126 MHz)** — the same recipe as the frank-war1 OLIMEX build, proven on this board at 252 MHz: reset to SPI mode first (another firmware may have left the PSRAM in QPI, garbling the 0x35 command), then `0x35` QPI-enable at direct-clock divisor 10, then quad read `0xEB` / quad write `0x38` with 6 dummy cycles; 252 MHz / PSRAM_MAX_FREQ_MHZ 133 → divisor 2 = **126 MHz SCK**, RXDELAY 3.
3. **Flash pinned at 63 MHz** — the QMI flash clock is explicitly pinned to divisor 4 (63 MHz, inside the QMI 80 MHz spec on this board; RXDELAY 4) so it can never regress to div 3 = 84 MHz.
4. **USB keyboard ungated** — the nespad/ps2kbd drivers are compiled out on OLIMEX (their pins are not broken out) and USB HID input (keyboard + gamepad) is always active, unconditionally.
5. **scratch[1-3] wiped** — when consuming `SCRATCH_MAGIC_BOOT`, `before_main()` clears watchdog `scratch[1..3]`: a stale value left by another firmware (e.g. `'P3BT'` in scratch[1]) can no longer reach the next firmware.
6. **Atomic install** — the ZERO_BLOCK marker (`FLASH_MAGIC_OVER`, the image's original sector 0) is written **last**, after all other sectors: an interrupted install leaves the launcher "not installed" (the menu), never "installed + partial image" (a crash loop). UF2 blocks with the "file container" flag (0x8000) are skipped.

Bonus: a **PSRAM self-test** (2 MB, 5 patterns) runs at boot before any allocations; the result is printed on UART0.

### Build

```bash
export PICO_SDK_PATH=/path/to/pico-sdk
cmake -B build-olimex-cs8 -S . -DBOARD_VARIANT=OLIMEX
cmake --build build-olimex-cs8
# result: build-olimex-cs8/frank-kickstart.uf2
```

### Installation

1. Flash `frank-kickstart.uf2` in BOOTSEL mode (hold BOOTSEL while plugging in, copy the file).
2. On an SD card (FAT32/exFAT) create a `kickstart/` directory and put, for each firmware:
   - `name.uf2` — the firmware
   - `name.bmp` — cover art (optional, 8-bit indexed BMP, at most 240x320)
   - `name.xml` — metadata (optional):

```xml
<firmware>
  <title>Firmware Name</title>
  <version>1.00</version>
  <author>Author</author>
  <website>https://example.com</website>
  <description>Description.</description>
  <boards>olimex</boards>
</firmware>
```

3. Insert the card and power on: the first start shows the menu. Pick a firmware (Left/Right + Enter on a USB keyboard or USB gamepad); the launcher writes it into flash with a progress bar and launches it.

### Compatibility (from `kickstart/`, on the OLIMEX)

**Works:** DOOM/frank-idtech1, **frank-war1** (Quake 1), **frank-c64**, **frank-snes**, **frank-386**, **prince** (Prince of Persia) and their clones built for `olimex`/RP2350A with 16 MB flash.

**Does NOT work:** **Speccy** (pico-speccy/SpeccyP, the 16 MB builds) and **frank-os** — they use a special 16 MB flash layout that collides with the launcher's area. Install those **manually** (BOOTSEL, straight onto the board).

## Controls / Controloale

| USB gamepad / USB keyboard | Action |
|----------------------------|--------|
| Left / Right, Arrows | Browse |
| A / Start, Enter | Install and launch (or launch, if already in flash) |
| B, Esc | Cancel the "install anyway" question |
| Select + Start for 3 s | Reboot into BOOTSEL |

## Credits

- **[frank-kickstart](https://github.com/rh1tech/frank-kickstart)** by **rh1tech** ([Mikhail Matveev](https://rh1.tech), `xtreme@rh1.tech`), GPL-3.0 — the launcher this port is based on; upstream: https://github.com/rh1tech/frank-kickstart
- **[pico-launcher](https://github.com/DnCraptor/pico-launcher)** by **[xrip](https://github.com/xrip)** and **[DnCraptor](https://github.com/DnCraptor)** — boot redirect mechanism, UF2 flashing pattern, flash layout
- Olimex for the **RP2350-PC** board; the Raspberry Pi Foundation for the RP2350 and the Pico SDK

## License

GPL-3.0 — see [LICENSE](LICENSE). Port for the Olimex RP2350-PC by Nicolae Muntean, 2026.
