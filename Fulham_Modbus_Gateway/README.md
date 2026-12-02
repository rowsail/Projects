# Fulham Ballast I2C → Modbus RTU Gateway — Design Proposal

Status: **Draft v0.3** — architecture and interface definition, based on an
ESP32-S3 module with an external (U.FL) antenna. **Wi-Fi is not used**; the
only radio is Bluetooth LE. Items marked **[OPEN]** need
information from the Fulham ballast documentation or a product decision
before schematic capture.

Changes from v0.1: MCU changed from STM32G031 to **ESP32-S3-WROOM-1U**
(U.FL antenna connector). Because the ESP32-S3 is not 5 V tolerant and draws
much more power, the ballast interface (section 6) and power/isolation
(section 7) have been reworked.

Changes from v0.2: Wi-Fi removed. Bluetooth LE remains for commissioning
(section 9). Firmware updates move to the RS-485 bus. Power budget
(section 7) recalculated without Wi-Fi; the regulator shrinks to 500 mA.

## 1. Purpose

A small board that sits beside a Fulham ballast, talks to it over I2C, and
exposes its ~32 registers as Modbus RTU registers on an RS-485 bus. It also
handles the ballast's two discrete signals:

| Signal              | Direction          | Meaning                                  |
|---------------------|--------------------|------------------------------------------|
| `CTRL_CONNECTED`    | Gateway → ballast  | A controller (Modbus master) is present  |
| `BALLAST_READY`     | Ballast → gateway  | Ballast is ready                          |

Installation goals:

* No screw-terminal RS-485 wiring: use RJ45 so installers can buy ready-made
  patch cables.
* Two RJ45 jacks per unit so units daisy-chain without tees.
* Modbus address, baud rate and framing set with DIP switches.
* Bluetooth LE is available for commissioning from a phone (section 9).
  Wi-Fi is not used. Modbus RTU over RS-485 stays the primary
  interface.

## 2. Block diagram

```
          RJ45 "BUS A"   RJ45 "BUS B"
             |  |  |       |  |  |
             +--+--+-------+--+--+    (pins 4,5,7,8 wired straight through)
                |  D1/D0         | VP (12-24 V), COM
   +------------+--------------+ |   +----------------------------+
   | TVS + THVD2450 RS-485     | +---| Buck 24 V -> 3.3 V, 0.5 A  |
   | (+/-70 V fault protected) |     +-------------+--------------+
   +------------+--------------+---[DIP: 120R term]  | 3V3
                | RX / TX / DE(RTS)  [DIP: bias]     |
   +------------+----------------------------+       |
   |  ESP32-S3-WROOM-1U (3.3 V, NOT 5 V tol.) |<------+
   |  UART1 (RS-485 half-duplex mode)        |------ 8-pos DIP: address
   |  I2C0, GPIO in/out                      |------ 4-pos DIP: baud/parity
   |  USB (GPIO19/20) -> programming pads    |------ LEDs (PWR, BUS, BALLAST)
   |  [U.FL] --pigtail--> bulkhead antenna   |
   +-----+-------------------+---------------+
         | I2C (3.3 V)       | CTRL_CONNECTED out / BALLAST_READY in
   ======+===================+=======  isolation barrier (ISO1640 + ISO7721)
         | I2C (ballast VREF)|  levels set by ballast VREF (3.3 V or 5 V)
   +-----+-------------------+-----+
   |       Ballast connector       |  VREF, GND, SDA, SCL, CTRL_CONN, READY
   +-------------------------------+
```

## 3. RS-485 / RJ45 interface

### 3.1 Pinout — use the Modbus standard RJ45 pinout

The *Modbus over Serial Line Specification V1.02* already defines an RJ45
pinout. Using it means the gateway is compatible with off-the-shelf Modbus
RJ45 devices, gateways and cables.

| RJ45 pin | Signal | Notes                                                |
|---------:|--------|------------------------------------------------------|
| 1        | —      | Not connected                                        |
| 2        | —      | Not connected                                        |
| 3        | PMC    | Optional, not used (leave NC)                        |
| 4        | D1     | "B / +" line → transceiver **A** (non-inverting) pin |
| 5        | D0     | "A / −" line → transceiver **B** (inverting) pin     |
| 6        | —      | Not connected                                        |
| 7        | VP     | Bus power, 12–24 V (powers the gateway, section 7)   |
| 8        | COM    | Signal / power common                                |
| Shell    | Shield | To chassis via 1 nF/2 kV ‖ 1 MΩ                       |

Why this works well with standard patch cables:

* Pins 4/5 are one twisted pair (blue) and pins 7/8 are another (brown).
  The data lines get a true twisted pair and VP/COM get their own pair.
* T568A and T568B differ only on pins 1, 2, 3 and 6, so **any straight-through
  Cat5e/Cat6 patch cable works**, whatever standard it was made to.
* 10/100 crossover cables also only swap 1/2/3/6 and still work. *Gigabit*
  crossover cables swap 4/5 with 7/8 and **will not work** (and would put
  bus power on the data lines — the transceiver's ±70 V rating survives
  this). The install guide should say "straight-through patch cable only".
* Note the Modbus naming trap: Modbus D1 is the "+" line, which goes to the
  pin most transceiver datasheets call **A**. This is the most common RS-485
  wiring mistake. Using RJ45 removes it from the installer's hands.

### 3.2 Two jacks, daisy chain

* Both jacks are wired in parallel, pin for pin (4, 5, 7, 8 and shield). The
  on-board stub to the transceiver is a few mm, so it is electrically a
  daisy chain, not a star.
* Size the pin 7/8 traces and jack-to-jack path for the whole chain's power
  current passing through (≥ 1.5 A), not just this unit's load.
* Suggested part: a 2×1 ganged RJ45 jack with LEDs (e.g. Amphenol
  RJHSE-538x-02 family) or two single shielded jacks. Use the jack LEDs for
  status (section 10) so no extra light pipes are needed.
* Label the jacks **"MODBUS — NOT ETHERNET"**. Colored (non-black) jacks or
  a colored overlay help prevent someone plugging into a LAN switch.

### 3.3 Termination and biasing

Termination must be on only at the two physical ends of the chain, so it is
switch-selectable:

| Switch | Function                                                                                  | Default |
|--------|-------------------------------------------------------------------------------------------|---------|
| TERM   | 120 Ω across D1–D0                                                                        | OFF     |
| BIAS   | Fail-safe bias: D1 pull-up, D0 pull-down (one node only; Modbus spec gives 450–650 Ω at 5 V, rescale for 3.3 V) | OFF |

These are separate slide switches (2-pos DIP) so they carry bus signals
directly and are independent of the firmware. The transceiver has built-in
receiver fail-safe, so BIAS normally stays OFF unless the master does not
provide bias.

### 3.4 Transceiver and protection

* **TI THVD2450** (or THVD2410 for slower slew) — 3–5.5 V supply, 1/8 unit
  load, and **±70 V bus fault protection**. The fault protection matters
  because an RJ45 can be plugged into PoE equipment: 802.3 Mode B PoE puts up
  to 57 V between the 4/5 and 7/8 pairs. A standard ±12 V-rated transceiver
  would be destroyed.
* SM712 asymmetric TVS (−7 V / +12 V) on D1/D0 for surge and ESD.
* Driver-enable from the ESP32-S3 UART RTS pin in **RS-485 half-duplex
  mode** (`UART_MODE_RS485_HALF_DUPLEX` in ESP-IDF). The UART hardware drives
  DE, so turnaround timing does not depend on task scheduling.

## 4. Configuration DIP switches

One 8-position DIP for the address and one 4-position DIP for the serial
settings. Switches pull ESP32-S3 GPIOs to GND and use internal pull-ups, so
ON = 1. **Do not use strapping pins (GPIO0, 3, 45, 46) for switches**, because
a switch left ON could change the boot mode. Settings are read at power-up
and re-read every 100 ms. A change is applied after the switch has been
stable for 2 s and the bus is idle.

### 4.1 Address (SW1, 8 positions, binary, SW1-1 = LSB)

| Value   | Meaning                                                      |
|---------|--------------------------------------------------------------|
| 0       | Use the software address stored in NVS (default 247); can be set over Modbus or BLE |
| 1–247   | Modbus slave address                                         |
| 248–255 | Invalid → fall back to software address, BUS LED blinks error |

Print a binary/decimal address table on the enclosure label or in the install
sheet. (Alternative worth considering: two decimal rotary switches give
addresses 1–99 with no binary arithmetic for the installer.)

### 4.2 Serial settings (SW2, 4 positions)

All-OFF gives the Modbus-standard default **19200 8E1**.

| SW2-2 | SW2-1 | Baud    |   | SW2-4 | SW2-3 | Framing                     |
|:-----:|:-----:|---------|---|:-----:|:-----:|-----------------------------|
| OFF   | OFF   | 19200   |   | OFF   | OFF   | 8E1 (Modbus default)        |
| OFF   | ON    | 9600    |   | OFF   | ON    | 8O1                         |
| ON    | OFF   | 38400   |   | ON    | OFF   | 8N2 (Modbus "no parity")    |
| ON    | ON    | 115200  |   | ON    | ON    | 8N1 (common, non-standard)  |

DIP switches always win over software settings when they are non-zero, so an
installer can always recover a unit by setting the switches.

## 5. Modbus register map

Supported function codes: 01, 02, 03, 04, 05, 06, 16 and 43/14 (device
identification). Addresses below are 0-based protocol addresses (add
40001 / 30001 / 10001 / 00001 for the traditional notation).

### 5.1 Ballast mirror

| Table              | Address | Content                                                 |
|--------------------|---------|---------------------------------------------------------|
| Holding registers  | 0–31    | Ballast registers 0x00–0x1F, read/write                  |
| Input registers    | 0–31    | Same values, read-only (for masters that prefer IRs)    |

* **Reads** are served from a RAM cache. The firmware polls the whole
  ballast register block every 100 ms (configurable). This keeps Modbus
  response time short and independent of I2C timing.
* **Writes** (FC06/FC16) are written through to the ballast over I2C, read
  back to confirm, and then the cache is updated. The Modbus reply is sent
  only after the I2C write completes.
* Writes to registers the ballast defines as read-only return exception
  **02 (Illegal Data Address)**. Out-of-range values return **03**.
* If the ballast does not answer on I2C, or the cache is older than 2 s, the
  gateway returns exception **0x0B (Gateway Target Device Failed to
  Respond)**. This is the exception Modbus defines for this case, so SCADA
  systems show the fault correctly instead of reading stale data.
* **[OPEN]** Ballast register width (8 or 16 bit). If 8-bit, the value is in
  the low byte and the high byte reads 0.

### 5.2 Gateway status (input registers)

| Address | Content                                                                  |
|---------|--------------------------------------------------------------------------|
| 100     | Status bits: b0 ballast ready, b1 CTRL_CONNECTED state, b2 I2C OK, b3 cache stale, b4 DIP change pending, b5 DIP address invalid, b6 reserved, b7 BLE connection active |
| 101     | I2C error count (wraps)                                                  |
| 102     | Milliseconds since last good ballast poll (saturates at 65535)           |
| 103     | Modbus CRC/framing error count                                           |
| 104     | Firmware version (major << 8 \| minor)                                   |
| 105     | Active Modbus address                                                     |
| 106     | Active baud code / framing code (from DIP or software)                   |
| 107–109 | Factory MAC address from eFuse (48 bits) — used as the unit serial number |
| 110     | Supply voltage at VP, in 0.1 V (from ESP32-S3 ADC via divider)           |

### 5.3 Gateway configuration (holding registers, stored in NVS)

| Address | Content                                                              | Default |
|---------|----------------------------------------------------------------------|---------|
| 200     | Software Modbus address (used when DIP address = 0)                  | 247     |
| 201     | Controller timeout, seconds (0 = CTRL_CONNECTED always on)           | 10      |
| 202     | Ballast poll interval, ms                                             | 100     |
| 203     | BLE mode: 0 off, 1 on for 15 min after power-up, 2 always on         | 1       |
| 204     | Write 0xA5A5 to save 200–203 to NVS; 0x5A5A to reboot; 0xB007 to enter firmware-update mode (section 9.1) | — |

### 5.4 Discrete inputs and coils

| Table           | Address | Content                                                    |
|-----------------|---------|------------------------------------------------------------|
| Discrete inputs | 0       | BALLAST_READY                                               |
| Discrete inputs | 1       | CTRL_CONNECTED output state                                 |
| Coils           | 0       | Force CTRL_CONNECTED on (overrides the automatic behavior) |
| Coils           | 1       | Identify: blink all LEDs for 30 s (find a unit in a ceiling) |

## 6. Ballast-side signals

### 6.1 CTRL_CONNECTED (gateway → ballast)

Asserted when the gateway has received a valid Modbus frame **addressed to
it** within the controller timeout (register 201, default 10 s). It drops if
the master stops polling, so the ballast can fall back to its standalone
behavior. Coil 0 can force it on. The ESP32-S3 drives this pin low during
reset and boot, so the ballast sees "no controller" until firmware is
running — choose a GPIO with no boot-time glitch (not a strapping pin, not
GPIO19/20 USB).

### 6.2 BALLAST_READY (ballast → gateway)

Read on a GPIO, debounced (20 ms), reported in discrete input 0 and status
bit b0. While the ballast is not ready, the gateway skips I2C polling and
returns exception 0x0B for ballast registers.

### 6.3 Voltage levels — ESP32-S3 is **not** 5 V tolerant

The ESP32-S3 GPIOs have an absolute maximum of VDD + 0.3 V (3.6 V). The
ballast side may be 5 V logic, so the ESP32 must never see ballast signals
directly.

The isolation barrier in section 7 solves this at no extra cost: the
**ISO1640** (I2C) and **ISO7721** (2 discrete channels) each run side 1 at
3.3 V from the gateway and side 2 from the ballast's **VREF**, anywhere from
3 V to 5.5 V. Each isolator translates the levels, and the ballast's I2C
pull-ups go to VREF.

If isolation is dropped (not recommended), the replacements are:

* I2C: **TCA9406** or **PCA9306** bidirectional translator.
* BALLAST_READY: **SN74LVC1G17** buffer at 3.3 V (input tolerates 5.5 V).
* CTRL_CONNECTED: **SN74AHCT1G125** at VREF if the ballast needs a 5 V
  high; a direct 3.3 V drive works only if the ballast's VIH ≤ ~2.3 V.

### 6.4 I2C electrical

* 100 kHz standard mode. 32 registers at 100 kHz is about 4 ms per full poll.
* Keep the gateway-to-ballast cable short (under ~0.5 m). I2C is not meant
  for long cables. That is why the gateway sits at the ballast and the long
  run is RS-485.
* ESD diodes (e.g. TPD4E05) on SDA, SCL and the two discrete lines, ballast
  side.
* Firmware recovers a stuck bus by clocking SCL 9 times and sending STOP
  before reinitialising the driver.

## 7. Power and isolation

With Wi-Fi unused, the ESP32-S3 draws roughly 25–40 mA at 3.3 V running
(CPU at 80 MHz is enough), a little more with BLE advertising or connected,
and short peaks of roughly 100–150 mA during BLE transmit. These are
estimates to confirm on the prototype. That is still more than a small MCU,
and more than a ballast aux output may provide, so the recommended scheme
stays:

**Bus-powered gateway, isolated ballast side.**

* A PSU at the Modbus master (or anywhere on the chain) puts 12–24 V on RJ45
  pin 7 (VP) / pin 8 (COM). Each gateway takes power from the bus.
* Input: reverse-polarity protection, PTC fuse (~500 mA hold), TVS (SMBJ33A),
  then a wide-input buck regulator to 3.3 V, ≥ 500 mA (e.g. TI LMR36506,
  60 V / 0.6 A, or similar). Add ~47 µF bulk on 3.3 V for BLE transmit bursts.
* The bus (D1/D0, VP, COM) is one SELV domain shared by all gateways and the
  PSU, so the RS-485 transceiver does not need isolation.
* Each gateway isolates itself from its ballast with **ISO1640 + ISO7721**,
  side 2 powered from ballast VREF. This keeps ballast/mains-referenced
  grounds off the bus, and does the 3.3 V ↔ 5 V translation (section 6.3).

**[OPEN]** Does the ballast connector provide VREF (a few mA at 3–5.5 V for
the isolators' ballast side)? If not, add a small isolated DC-DC
(e.g. 1 W, 3.3 V → 5 V) to power side 2.

### 7.1 Power budget for a daisy chain

Pins 7 and 8 are single 24 AWG conductors (≈ 0.084 Ω/m each, 0.17 Ω/m loop).

| Case                    | Avg per node at 24 V | 32 nodes | Drop over 100 m, all load at far end |
|-------------------------|----------------------|----------|--------------------------------------|
| BLE off                 | ~0.15 W (6 mA)       | ~0.2 A   | ~3.4 V                               |
| BLE advertising / connected | ~0.2 W (8 mA)    | ~0.26 A  | ~4.4 V                               |

With a 24 V supply and a buck that runs down to ~6 V there is a large margin,
so long chains can be powered from one supply. A 12 V supply also works for
shorter chains. Confirm these numbers on the prototype.

## 8. MCU — ESP32-S3-WROOM-1U

**ESP32-S3-WROOM-1U-N8** (8 MB flash, no PSRAM needed), the U.FL
antenna-connector version of the WROOM-1.

* **UART1** in RS-485 half-duplex mode: RTS drives the transceiver DE,
  and the hardware RX timeout (`uart_set_rx_timeout`, in character times)
  detects the Modbus 3.5-character end of frame.
* **I2C0** to the ISO1640.
* Plenty of GPIO for 12 DIP lines, 2 ballast signals, 3 LEDs and a VP-sense
  ADC input, avoiding strapping pins (GPIO0, 3, 45, 46) and USB (GPIO19/20).
* **NVS** (flash key/value store) for configuration.
* Task watchdog plus interrupt watchdog enabled.
* Firmware: **ESP-IDF** with Espressif's **esp-modbus** component (Modbus
  RTU slave) and the **NimBLE** Bluetooth host. Wi-Fi is disabled in the
  build configuration, which saves flash and RAM.
* **Programming/debug**: native USB (GPIO19/20) brought to a Tag-Connect
  TC2030 footprint or a small USB-C used only for factory programming. The
  built-in USB-Serial/JTAG gives both flashing and debugging with no
  USB-UART chip. Add BOOT (GPIO0) and EN pads/buttons.
* **Temperature [OPEN]**: luminaire interiors run hot. Check the ambient
  rating of the chosen WROOM-1U variant against the measured in-fixture
  temperature; Espressif offers module variants with different temperature
  grades.

### 8.1 Antenna (U.FL)

* The U.FL is the right choice for BLE here: the gateway will usually be
  inside a metal fixture, where a PCB antenna would barely work. Run a U.FL-to-RP-SMA
  (or SMA) bulkhead pigtail to the enclosure or fixture wall and mount the
  antenna outside the metal.
* The module has no on-board antenna, so no PCB antenna keep-out is needed
  and the module can sit anywhere on the board.
* U.FL connectors are rated for only ~30 mating cycles and pull out under
  vibration. Fit the pigtail at assembly, retain the cable (tie point or
  adhesive), and do not ask installers to plug/unplug it.
* **Certification**: the module's FCC/IC/CE approvals cover only the antenna
  types and maximum gains listed in Espressif's filing. Pick an antenna from
  that list (or of the same type and equal or lower gain). A different
  antenna means additional certification testing.

## 9. Bluetooth LE and firmware updates

Bluetooth LE is an add-on; the gateway is fully functional with it off.
Wi-Fi is not used.

| Feature        | Transport | Purpose                                                            |
|----------------|-----------|--------------------------------------------------------------------|
| Commissioning  | BLE       | Phone app reads status and ballast registers, sets the software address, and identifies the unit (blink) without opening the fixture |
| Diagnostics    | BLE       | Read the same register map as Modbus, plus error counters          |

* BLE mode (register 203) defaults to **on for 15 minutes after power-up**:
  installers get a window to commission, and the radio is quiet afterwards.
  It can also be enabled over Modbus.
* Security: BLE pairing with a per-unit passkey printed on the label. Writes
  over BLE require a paired connection.
* **[OPEN]** Is BLE commissioning wanted at all? If not, the radio and U.FL
  connector are unused and a smaller part (e.g. ESP32-S3 chip-down, or a
  non-radio MCU) would be cheaper.

### 9.1 Firmware update over RS-485

Without Wi-Fi, updating installed units over BLE would mean visiting each
one with a phone. Updating over the Modbus bus is more practical:

* Writing 0xB007 to holding register 204 puts the unit in update mode. The
  host then sends the image in blocks with FC16 to a reserved register
  window, followed by a CRC/length check and a commit command. (Block
  layout to be defined in the firmware spec.)
* The image goes into the inactive OTA partition (ESP-IDF dual-partition
  OTA). The new image must confirm itself after boot or the bootloader rolls
  back to the old one.
* Images are signed (secure boot v2) and flash encryption is enabled in
  production.
* At 115200 baud a ~1 MB image takes about 2 minutes per unit. Updates are
  addressed to one unit at a time, so the rest of the bus keeps working.

## 10. Indicators

| LED                    | Behavior                                                                   |
|------------------------|----------------------------------------------------------------------------|
| PWR (green, jack A)    | On = powered; slow blink = invalid DIP address                             |
| BUS (yellow, jack A/B) | Flash on each frame addressed to this unit; fast blink = CRC errors        |
| BALLAST (green/red)    | Green = ready and I2C OK; red = I2C failure; off = ballast not ready       |
| All                    | Blink together = Identify (coil 1 or BLE)                                  |

## 11. Open questions for Fulham / product

1. Ballast I2C details: 7-bit address, register width (8/16-bit), byte order,
   auto-increment block reads supported, maximum clock rate.
2. Which of the ~32 registers are writable, value ranges, and any unlock or
   write sequence. Are any registers EEPROM-backed (write cycle time, wear)?
3. Does the ballast connector provide a logic supply (VREF) for the
   isolators' ballast side?
4. Logic level (3.3 V or 5 V), active level and drive type of
   `CTRL_CONNECTED` and `BALLAST_READY`.
5. Ballast connector type and pinout on the Fulham side.
6. Bus power: is a 24 V PSU at the master acceptable (section 7)?
7. Is BLE commissioning wanted (section 9)? If not, the radio module is unnecessary.
8. In-fixture ambient temperature, for the module's temperature grade.
9. DIP switches vs. decimal rotary switches for the address (section 4.1).
10. Enclosure: DIN rail, inside the fixture, or surface mount? This sets the
    board outline, switch access, and where the antenna bulkhead goes.

## 12. Next steps

1. Resolve the open questions above (mostly from the Fulham I2C/interface
   spec).
2. Schematic capture (KiCad) and BOM costing.
3. Firmware (ESP-IDF + esp-modbus): Modbus RTU slave, I2C poll/cache, DIP
   handling, NVS config, then firmware update over RS-485 and BLE
   commissioning. Can be prototyped
   now on an **ESP32-S3-DevKitC-1U** with a THVD2450 breakout, using a stub
   ballast register model until hardware is available.
4. Measure real current draw (BLE off/on) to confirm the chain power
   budget in section 7.1.
