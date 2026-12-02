# Fulham Ballast I2C → Modbus RTU Gateway — Design Proposal

Status: **Draft v0.1** — architecture and interface definition. Items marked
**[OPEN]** need information from the Fulham ballast documentation or a
product decision before schematic capture.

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

## 2. Block diagram

```
          RJ45 "BUS A"   RJ45 "BUS B"
             |  |  |       |  |  |
             +--+--+-------+--+--+    (pins 4,5,7,8 wired straight through)
                |  D1/D0, VP, COM
       +--------+-------------------------------+
       | TVS + fault-protected RS-485 transceiver|---[DIP: 120R term]
       |   (THVD2450, +/-70 V bus fault)         |---[DIP: fail-safe bias]
       +-----------+-----------------------------+
                   | RX / TX / DE (hardware DE)
       +-----------+-----------+      +------------------------+
       |  STM32G031K8 (3.3 V)  |------| 8-pos DIP: address     |
       |  USART1 (RS-485 mode) |------| 4-pos DIP: baud/parity |
       |  I2C1 (FT pins)       |      +------------------------+
       |  GPIO in / out        |------ LEDs (PWR, BUS, BALLAST)
       +-----+-----------+-----+
             | I2C       | CTRL_CONNECTED out / BALLAST_READY in
       ------+-----------+------  (isolation barrier: see section 6)
             |           |
        +----+-----------+----+
        |  Ballast connector  |  VREF, GND, SDA, SCL, CTRL_CONN, READY
        +---------------------+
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
| 7        | VP     | Optional bus power, 5–24 V (see section 6)           |
| 8        | COM    | Signal / power common                                |
| Shell    | Shield | To chassis via 1 nF/2 kV ‖ 1 MΩ                       |

Why this works well with standard patch cables:

* Pins 4/5 are one twisted pair (blue) and pins 7/8 are another (brown).
  The data lines get a true twisted pair and VP/COM get their own pair.
* T568A and T568B differ only on pins 1, 2, 3 and 6, so **any straight-through
  Cat5e/Cat6 patch cable works**, whatever standard it was made to.
* 10/100 crossover cables also only swap 1/2/3/6 and still work. *Gigabit*
  crossover cables swap 4/5 with 7/8 and **will not work**. They are rare,
  but the install guide should say "straight-through patch cable only".
* Note the Modbus naming trap: Modbus D1 is the "+" line, which goes to the
  pin most transceiver datasheets call **A**. This is the most common RS-485
  wiring mistake. Using RJ45 removes it from the installer's hands.

### 3.2 Two jacks, daisy chain

* Both jacks are wired in parallel, pin for pin (4, 5, 7, 8 and shield). The
  on-board stub to the transceiver is a few mm, so it is electrically a
  daisy chain, not a star.
* Suggested part: a 2×1 ganged RJ45 jack with LEDs (e.g. Amphenol
  RJHSE-538x-02 family) or two single shielded jacks. Use the jack LEDs for
  status (section 8) so no extra light pipes are needed.
* Label the jacks **"MODBUS — NOT ETHERNET"**. Colored (non-black) jacks or
  a colored overlay help prevent someone plugging into a LAN switch.

### 3.3 Termination and biasing

Termination must be on only at the two physical ends of the chain, so it is
switch-selectable:

| Switch     | Function                                                   | Default |
|------------|------------------------------------------------------------|---------|
| TERM       | 120 Ω across D1–D0                                         | OFF     |
| BIAS       | Fail-safe bias: D1 pull-up, D0 pull-down (one node only; Modbus spec gives 450–650 Ω at 5 V, rescale for 3.3 V) | OFF |

These are separate slide switches (2-pos DIP) so they carry bus signals
directly and are independent of the firmware. The transceiver has built-in
receiver fail-safe, so BIAS normally stays OFF unless the master does not
provide bias.

### 3.4 Transceiver and protection

* **TI THVD2450** (or THVD2410 for slower slew) — 3–5.5 V supply, 1/8 unit
  load (up to 256 nodes), and **±70 V bus fault protection**. The fault
  protection matters because an RJ45 can be plugged into PoE equipment:
  802.3 Mode B PoE puts up to 57 V between the 4/5 and 7/8 pairs. A standard
  ±12 V-rated transceiver would be destroyed.
* SM712 asymmetric TVS (−7 V / +12 V) on D1/D0 for surge and ESD.
* Driver-enable from the MCU's USART hardware DE pin, so turnaround timing is
  exact with no software involvement.

## 4. Configuration DIP switches

One 8-position DIP for the address and one 4-position DIP for the serial
settings. Switches pull MCU pins to GND and use internal pull-ups, so
ON = 1. Settings are read at power-up and re-read every 100 ms. A change is
applied after the switch has been stable for 2 s and the bus is idle.

### 4.1 Address (SW1, 8 positions, binary, SW1-1 = LSB)

| Value   | Meaning                                                      |
|---------|--------------------------------------------------------------|
| 0       | Use the software address stored in flash (default 247)       |
| 1–247   | Modbus slave address                                         |
| 248–255 | Invalid → fall back to software address, BUS LED blinks error |

Print a binary/decimal address table on the enclosure label or in the install
sheet. (Alternative worth considering: two decimal rotary switches give
addresses 1–99 with no binary arithmetic for the installer. Most single
RS-485 segments are well under 99 nodes.)

### 4.2 Serial settings (SW2, 4 positions)

All-OFF gives the Modbus-standard default **19200 8E1**.

| SW2-2 | SW2-1 | Baud    |   | SW2-4 | SW2-3 | Framing                     |
|:-----:|:-----:|---------|---|:-----:|:-----:|-----------------------------|
| OFF   | OFF   | 19200   |   | OFF   | OFF   | 8E1 (Modbus default)        |
| OFF   | ON    | 9600    |   | OFF   | ON    | 8O1                         |
| ON    | OFF   | 38400   |   | ON    | OFF   | 8N2 (Modbus "no parity")    |
| ON    | ON    | 115200  |   | ON    | ON    | 8N1 (common, non-standard)  |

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
| 100     | Status bits: b0 ballast ready, b1 CTRL_CONNECTED state, b2 I2C OK, b3 cache stale, b4 DIP change pending, b5 DIP address invalid |
| 101     | I2C error count (wraps)                                                  |
| 102     | Milliseconds since last good ballast poll (saturates at 65535)           |
| 103     | Modbus CRC/framing error count                                           |
| 104     | Firmware version (major << 8 \| minor)                                   |
| 105     | Active Modbus address                                                     |
| 106     | Active baud code / framing code (from DIP or software)                   |
| 107–112 | MCU 96-bit unique ID (serial number)                                     |

### 5.3 Gateway configuration (holding registers, stored in flash)

| Address | Content                                                              | Default |
|---------|----------------------------------------------------------------------|---------|
| 200     | Software Modbus address (used when DIP address = 0)                  | 247     |
| 201     | Controller timeout, seconds (0 = CTRL_CONNECTED always on)           | 10      |
| 202     | Ballast poll interval, ms                                             | 100     |
| 203     | Write 0xA5A5 to save 200–202 to flash; 0x5A5A to reboot              | —       |

### 5.4 Discrete inputs and coils

| Table           | Address | Content                                                    |
|-----------------|---------|------------------------------------------------------------|
| Discrete inputs | 0       | BALLAST_READY                                               |
| Discrete inputs | 1       | CTRL_CONNECTED output state                                 |
| Coils           | 0       | Force CTRL_CONNECTED on (overrides the automatic behavior) |

## 6. Ballast-side signals and the isolation barrier

### 6.1 CTRL_CONNECTED (gateway → ballast)

Asserted when the gateway has received a valid Modbus frame **addressed to
it** within the controller timeout (register 201, default 10 s). It drops if
the master stops polling, so the ballast can fall back to its standalone
behavior. Coil 0 can force it on.

### 6.2 BALLAST_READY (ballast → gateway)

Read on a GPIO, debounced (20 ms), reported in discrete input 0 and status
bit b0. While the ballast is not ready, the gateway skips I2C polling and
returns exception 0x0B for ballast registers.

### 6.3 I2C electrical

* The STM32G0 I2C and GPIO pins chosen are 5 V-tolerant (FT). Pull-ups go to
  the ballast's own logic supply (**VREF** on the ballast connector), so the
  bus runs at whatever level the ballast expects (3.3 V or 5 V) without a
  level translator.
* 100 kHz standard mode. 32 registers at 100 kHz is about 4 ms per full poll.
* Keep the gateway-to-ballast cable short (under ~0.5 m). I2C is not meant
  for long cables. That is why the gateway sits at the ballast and the long
  run is RS-485.
* ESD diodes (e.g. TPD4E05) on SDA, SCL and the two discrete lines.

### 6.4 Power and isolation — **[OPEN] decision needed**

The RS-485 bus runs between fixtures that can be on different circuits, so
ground differences and surges are likely. There should be galvanic isolation
between the bus and the ballast. Where the barrier goes depends on where the
gateway gets power:

| Option | Power source                                   | Isolation                                                                                                   | Notes |
|--------|------------------------------------------------|-------------------------------------------------------------------------------------------------------------|-------|
| **A**  | Ballast aux supply (if the ballast has one)    | Isolate the RS-485 side: TI **ISOW1412** (isolated transceiver with built-in DC-DC)                          | Bus needs no power; VP pin unused. Simplest install. |
| **B**  | Bus VP pin 7 (12–24 V from a PSU at the master) | Isolate the ballast side: **ISO1640** I2C isolator + **ISO7721** for the two discrete signals; ballast side powered from ballast VREF | No ballast aux supply needed. Needs a PSU on the bus and voltage-drop budget for long chains. |

Recommendation: **Option A if the ballast provides an aux supply**, because
the installer only has to plug in patch cables. Otherwise Option B.

## 7. MCU

**STM32G031K8** (LQFP-32 / UFQFPN-32), about US$1:

* USART1 with hardware RS-485 driver-enable and receiver timeout (handles the
  Modbus 3.5-character frame gap in hardware).
* I2C on 5 V-tolerant pins.
* Enough GPIO for 12 DIP lines, 2 ballast signals and 3 LEDs without a shift
  register.
* 64 KB flash: room for firmware plus one page for configuration storage.
* 96-bit unique ID used as the serial number.
* Independent watchdog enabled. A hung I2C bus is recovered by clocking SCL 9
  times and issuing STOP before re-initialising the peripheral.

SWD header (Tag-Connect TC2030, no-legs) for programming and debug.

## 8. Indicators

| LED                    | Behavior                                                                   |
|------------------------|----------------------------------------------------------------------------|
| PWR (green, jack A)    | On = powered; slow blink = invalid DIP address                             |
| BUS (yellow, jack A/B) | Flash on each frame addressed to this unit; fast blink = CRC errors        |
| BALLAST (green/red)    | Green = ready and I2C OK; red = I2C failure; off = ballast not ready       |

## 9. Open questions for Fulham / product

1. Ballast I2C details: 7-bit address, register width (8/16-bit), byte order,
   auto-increment block reads supported, maximum clock rate.
2. Which of the ~32 registers are writable, value ranges, and any unlock or
   write sequence. Are any registers EEPROM-backed (write cycle time, wear)?
3. Does the ballast connector provide a logic supply (VREF) and/or an aux
   supply able to power the gateway (≈ 50 mA at 3.3 V for Option A)?
4. Active level and drive type of `CTRL_CONNECTED` and `BALLAST_READY`
   (active-high/low, push-pull/open-drain, internal pull-ups).
5. Ballast connector type and pinout on the Fulham side.
6. Power and isolation choice (section 6.4).
7. DIP switches vs. decimal rotary switches for the address (section 4.1).
8. Enclosure: DIN rail, inside the fixture, or surface mount? This sets the
   board outline and how accessible the switches are.

## 10. Next steps

1. Resolve the open questions above (mostly from the Fulham I2C/interface
   spec).
2. Schematic capture (KiCad) and BOM costing.
3. Firmware: Modbus RTU slave state machine, I2C poll/cache, DIP handling,
   flash config. Can be prototyped now on a NUCLEO-G031K8 with a THVD2450
   breakout, using a stub ballast register model until hardware is available.
