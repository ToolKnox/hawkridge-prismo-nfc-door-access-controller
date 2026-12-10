# Prismo NFC Door Access Controller

![Prismo NFC door access controller with its glowing printed face](images/cover.jpg)

Tap a card, open the door. Prismo is a small NFC access controller for a workshop, makerspace or home: hold an NFC card or key fob against the glowing face and, if the card is on the list, the lights turn green, the buzzer chirps and the output switches for five seconds to release a 12 V magnetic door lock. It can also run in machine mode, where a card switches a tool on and a second tap switches it off. An ESP32-C3 SuperMini and a PN532 reader sit on one single-sided board that is easy to solder, and four RGB LEDs shine through the 3D printed face. The controller keeps its own card list, so it keeps working without a network; with the self-hosted Prismo web app you add cards, see who opened the door and connect it to Home Assistant over MQTT.

Remix of [Prismo](https://github.com/nu31hackerspace/prismo) by NU 31 Hacker Space, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The two print files are in `print-files/`. Everything else the guide names - the KiCad projects (`hardware/`), the MicroPython firmware with `build.sh` and `flash.sh` (`firmware/`), the Prismo web app (`backend/`, `client/`, `docker-compose.dev.yml`, `docker-stack.yml`) and `docs/mqtt-contract.md` - is in `source/upstream/`, the original Prismo repository; the paths below are relative to that folder.

This guide builds the controller from the files in the GitHub repository: the Prismo main board (revision 1.0.0-RC.3), the small 12 V lock driver board, and the two printed housing parts. The lock side is low voltage only: a plug-in 12 V DC adapter powers everything. Nothing in this build is wired to mains.

### What you need

- The parts in the Bill of Material.
- Two circuit boards that you make or order yourself. The KiCad projects are in the repository: `hardware/main/pcb.kicad_pcb` (main board, single-sided) and `hardware/DC_normal_close/DC_normal_close.kicad_pcb` (12 V lock driver). Open each in KiCad 8 or newer and use File > Fabrication Outputs > Gerbers and Drill Files, then upload the zip to any PCB service (1 layer or 2 layers, 1.6 mm). Because the main board is single-sided you can also etch it at home.
- Print files: `MainPart.3mf` (front housing with the light face) and `BoxForDC_PCB.3mf` (back box for the driver board).
- A computer with Chrome or Edge (for flashing in the browser) and a USB-C data cable.

### 1. Flash the firmware first

Prismo runs MicroPython on the ESP32-C3. The application is frozen into one firmware image, so you only write one file.

1. Plug the bare ESP32-C3 SuperMini into your computer with the USB-C data cable.
2. Open the Prismo web app in Chrome or Edge and open the flasher. The hosted app (https://prismo.nu31.space/) asks you to sign in with Google before it flashes (`client/src/pages/Landing.tsx`, line 145). Sign in on the hosted app, or use your own server (see step 2), or use `firmware/build.sh` + `flash.sh` (item 3). Click Flash. The browser asks which serial port to use; pick the ESP32-C3.
3. Alternative without the web app: build and flash from the repository with `firmware/build.sh` and `firmware/flash.sh <port>` (needs the ESP-IDF toolchain; the first build downloads about 1-2 GB).
4. After flashing, press the board's reset button. On first boot it has no Wi-Fi settings, so it reports "No WiFi configured" on the serial console and starts in offline mode with its local card list.

### 2. Choose how you add cards

The controller only stores a list of allowed cards. A card is identified by the SHA-256 hash of its UID written as lowercase hex (`firmware/src/reader.py`, lines 78-79). It opens the door from that local list even when the network is down (`firmware/src/config.py`, line 18).

**With the Prismo server (recommended).** The `backend/` and `client/` folders are a web app with an MQTT broker. Run it on a home server with Docker (see `docker-compose.dev.yml` and `docker-stack.yml` in the repository). In the app, open your device, click Connect to Device in Setup Device and enter your 2.4 GHz Wi-Fi name, password and the MQTT URL. The device then appears online, every card tap is reported, and the server pushes the full card list to it (MQTT topic `prismo/<device-uuid>/cmd/sync`, see `docs/mqtt-contract.md`).

**Offline, without a server.**

1. Install `mpremote` on your computer (`pip install mpremote`) and open the serial console with `mpremote connect <port>`.
2. Tap a card on the finished reader. The console prints a line like `[INFO] Key scanned {'uid': '<64 hex characters>', 'allowed': False}`. Copy that hash.
3. Stop the app with Ctrl-C, then write the list to the board, for example `mpremote fs cp config.json :config.json` with a local file containing `{"allowed_users": [{"uid": "<hash>"}]}`. Add one entry per card and reset the board.

Wi-Fi, MQTT and the mode (door or machine) are stored separately from the card list; a factory reset clears the settings but keeps the card list (firmware README, Device Settings over USB).

### 3. Print the housing

- Front housing `MainPart.3mf`: print it in translucent or clear PETG. The four LEDs shine through the face and the slotted window, which is what gives the glowing face in the photos. Upstream prints the housing with 100 % infill.
- Back box `BoxForDC_PCB.3mf`: PETG only, any colour. Do not use PLA: the 7805 regulator warms the closed box.
- Both parts are 69 x 69 x 25 mm and share the four corner holes, so the front housing sits on top of the back box and both are fixed to the wall or door frame through the corners with screws that suit your surface.
- The upstream design also has a separate light panel that is not part of the released files. You do not need it: the translucent front housing does the same job.

### 4. Solder the main board

Use the silkscreen on the board. The pin assignments come from `firmware/src/config.py`, lines 274-284.

1. **ESP32-C3 SuperMini (U1).** Solder the pin headers into the board on the side with the SuperMini outline, then put the SuperMini on the headers with its USB-C socket pointing to the `USB` mark and solder it.
2. **PN532 socket.** Solder the 1x8 female header for the PN532 next to the SuperMini. The PN532 talks over SPI: SCK GPIO 1, MISO GPIO 2, MOSI GPIO 3, SS GPIO 4.
3. **LEDs (D1-D4).** The RC.3 board uses four WS2812B LEDs in the 5050 SMD package (the older RC.2 board in some upstream photos used 5 mm through-hole LEDs). Tin one pad, place each LED with its corner mark on the pad marked on the silkscreen, solder that pad, then the other three. The LEDs are chained on GPIO 9.
4. **Capacitors.** Solder the four 100 nF capacitors (one next to each LED) and the two 100 uF electrolytic capacitors. On the electrolytic ones the long leg goes to `+`.
5. **Buzzer (BZ1) and resistor (R1).** The firmware plays short melodies by PWM on GPIO 7 (`firmware/src/buzzer.py`), so fit a passive buzzer, without a built-in oscillator. The `+` leg goes to the `+` pad. The board's buzzer holes are 7.6 mm apart (`hardware/main/pcb.kicad_pcb`, footprint MagneticBuzzer_ProSignal_ABI-010-RC); if your buzzer's legs are closer together, bend them out gently before soldering. The 100 ohm resistor sets the volume; a bigger value makes it quieter.
6. **Diode (D5).** 1N4007, the band goes to the side marked on the silkscreen.
7. **SIG / GND / +5V (J3).** Solder a 1x3 female header. `+5V` and `GND` bring power from the driver board; `SIG` is the output on GPIO 20.
8. **PN532 module.** Solder its male header (the 8-pin row), and set its two mode switches to SPI as printed on the module (usually switch 1 OFF, switch 2 ON).

### 5. Solder the 12 V lock driver board

The schematic note reads: "SIG LOW = 12V ON / Closed, SIG HIGH = 12V OFF / Open" (`hardware/DC_normal_close/DC_normal_close.kicad_sch`). The board feeds 12 V to the lock while the door is locked and cuts it for 5 seconds when a valid card is read (`firmware/src/reader_ui.py`, lines 28-35; `SUCCESS_SIGNAL_DURATION = 5000` in `firmware/src/config.py`, line 269). Use it with a **power-to-lock** 12 V magnetic lock or a fail-safe 12 V strike.

Parts by reference (from `hardware/DC_normal_close/BOM_LCSC.csv`):

- U1 L7805CV regulator (makes 5 V for the main board), C2 330 nF and C3 100 nF next to it.
- Q1 BC337 transistor, Q2 IRF540N MOSFET, R1 and R3 10k, R2 2.2k.
- C1 and C4 100 uF 25 V electrolytic (long leg to `+`).
- D1 1N4007 across the lock terminals (band to `+12V`).
- J1 `12V_IN` and J2 `12V_LOCKER` screw terminals, J3 1x3 female header to the main board.

Fit the heatsink to the 7805 (about 2 W at 0.3 A): one M3 x 6 screw through the tab into the heatsink thread. Print the back box in PETG, not PLA. Keep the 7805 and its heatsink clear of the box walls: the heatsink sits behind the tab and overhangs the board edge, so check the gap when you lay the board in the box.

### 6. Wire it

1. Join the two J3 headers with three jumper wires: SIG to SIG, GND to GND, +5V to +5V. Check the labels on both boards; do not rely on wire position.
2. Lock: the two lock wires go to `12V_LOCKER` (J2). Match `+12V` and `LCK-` printed on the board.
3. Power: screw the barrel-jack adapter onto `12V_IN` (J1), `+` to `+12V`, `-` to `GND`, and plug in the 12 V adapter. Only use a plug-in 12 V DC adapter; do not wire the board to mains.
4. A power-to-lock magnetic lock releases when the power fails. That is the usual choice for an escape route, but plan for it if security matters.

### 7. Assemble the housing

1. Melt two M3 heat-set inserts into the two bosses inside the front housing, and two into the back box. The driver board has two M3 mounting holes (H1, H2, diagonally opposite); lay the board in the back box first and use the two bosses that line up with them.
2. Screw the two M3 x 12 mm standoffs through the PN532 mounting holes into the inserts, with the PN532 header facing up.
3. Lower the main board, component side down, so the PN532 header goes into the 1x8 socket, and fix the board to the standoffs with two M3 x 6 mm screws. If the header does not reach the socket, use shorter standoffs; upstream does not state the length.
4. Fix the driver board in the back box with the other two M3 x 6 mm screws, pass the 3-wire lead through, close the housing and mount both parts through the corner holes.

### 8. First run

1. Plug in the 12 V adapter. The LEDs play a start animation and the buzzer gives a short test sound.
2. Without a network the face turns red when it is ready; with Wi-Fi and MQTT connected it turns blue (`firmware/src/reader_ui.py`, lines 8-9 and 24-26).
3. Tap an allowed card: green light, two-tone chirp, the lock releases for 5 seconds. An unknown card gives a red light and two low beeps.
4. Machine mode (set in Setup Device): the first tap switches the output on, the next tap switches it off.

### Troubleshooting

- **No reaction to cards:** the PN532 switches are not on SPI, or the module sits in the socket the wrong way round. Watch the serial console: "PN532 init permanently failed" means the reader is not answering.
- **Card is read but always refused:** the hash in the card list does not match. Copy the hash from the "Key scanned" line exactly.
- **Wi-Fi does not connect:** the ESP32-C3 only works on 2.4 GHz networks. Move the router closer or use a network name without a 5 GHz-only band.
- **Lock never releases:** check SIG on the driver board goes to 3.3 V for 5 seconds after a valid tap, and that the lock is a power-to-lock type. A power-to-open strike works the opposite way with this board.
- **LEDs dark or wrong colours:** one LED rotated or a cold joint breaks the chain from that LED onwards. Reflow the first dark LED.
- **Buzzer silent or only clicks:** an active buzzer was fitted. Use a passive one.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-prismo-nfc-door-access-controller/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=prismo-nfc-door-access-controller)
- [Bill of Material (PDF)](docs/Prismo%20NFC%20Door%20Access%20Controller%20%28ESP32-C3%29%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Prismo%20NFC%20Door%20Access%20Controller%20%28ESP32-C3%29%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 2 print files (3MF): the front housing with the light face and the back box for the 12 V lock driver board, unchanged from the original.
- `source/upstream/` - the original Prismo repository at commit `602306c289a6d07fe9426998214a652ba4b33b81`: KiCad projects for the main board and the lock driver board, MicroPython firmware, the web app and MQTT broker setup, the housing files, photos, the README and the MIT `LICENSE`. The KiCad 3D component models (`hardware/libs/models/*.step`) and the assembly STEP files (`hardware/prismo.step`, `hardware/led_pcb.step`) are left out; they stay at the original commit.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: NU 31 Hacker Space, Prismo - https://github.com/nu31hackerspace/prismo (commit `602306c289a6d07fe9426998214a652ba4b33b81`).

MIT License - see `LICENSE` (the upstream licence text, Copyright (c) 2026 NU 31 Hacker Space, also kept at `source/upstream/LICENSE`).

Changes in this repository: a new build guide (flash first, adding cards offline or with the self-hosted server, soldering both boards, wiring the 12 V lock with a plug-in adapter, housing assembly, first run and troubleshooting) and Bill of Material, and the print files collected in `print-files/`. Print files are unchanged.
