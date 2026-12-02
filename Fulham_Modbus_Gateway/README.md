# Fulham Ballast I2C → Modbus RTU Gateway — Hardware Design

Status: **Draft v0.7 — hardware only.** Software and security are out of
scope for now; earlier notes on them are parked in `SOFTWARE_NOTES.md`.
Items marked **[OPEN]** need information from the Fulham ballast
documentation or a product decision before schematic capture.

## 1. Scope

A small board that sits beside a Fulham ballast, connects to it over I2C plus
two discrete signals, and connects to an RS-485 Modbus RTU bus.

| Interface        | Hardware                                                          |
|------------------|-------------------------------------------------------------------|
| Bus              | RS-485, 2 × RJ45 (daisy chain), Modbus standard pinout             |
| Bus power        | 12–24 V on RJ45 pin 7, common on pin 8                            |
| Ballast          | I2C + `CTRL_CONNECTED` (out) + `BALLAST_READY` (in), isolated     |
| Configuration    | 8-pos DIP (address), 4-pos DIP (baud/framing), 2-pos DIP (termination/bias) |
| Service          | USB-C (device), for firmware loading and a serial console          |
| Processor        | ESP32-S3-WROOM-1U-N8, radio unused, U.FL unconnected              |
| RF               | None                                                              |

## 2. Block diagram

```
          RJ45 "BUS A"   RJ45 "BUS B"                      USB-C
             |  |  |       |  |  |                        (device, CC 5.1k)
             +--+--+-------+--+--+                          |        |
                |  D1/D0         | VP 12-24 V, COM          | VBUS   | D+/D-
                |                |                          |        | (ESD)
   +------------+------------+   |  +-----------------+  +--+-----+ |
   | TVS + THVD2450 RS-485   |   +--| Buck -> 3.3 V   |  | LDO    | |
   | (+/-70 V fault prot.)   |      | 0.5 A           |  | 3.3 V  | |
   +--+---------+------------+      +--------+--------+  +--+-----+ |
      |         | RX/TX/DE                   |              |       |
  [DIP: TERM,   |                      ideal diode     ideal diode  |
   BIAS]        |                            +------+-------+       |
                |                                   | 3V3           |
   +------------+-----------------------------------+--+            |
   |  ESP32-S3-WROOM-1U (3.3 V, NOT 5 V tolerant)      |            |
   |  UART1                 USB (GPIO19/20)            |------------+
   |  I2C0, GPIO            U.FL unconnected           |
   +--+-----------+------------+-----------------------+
      | I2C       | CTRL_CONN, |  8-pos + 4-pos DIP, LEDs
      | (3.3 V)   | READY      |
   ===+===========+===  isolation barrier (ISO1640 + ISO7721)
      | I2C       |      levels set by ballast VREF (3.3 V or 5 V)
   +--+-----------+----------------+
   |       Ballast connector       |  VREF, GND, SDA, SCL, CTRL_CONN, READY
   +-------------------------------+
```

## 3. RS-485 / RJ45 interface

### 3.1 Pinout — Modbus standard RJ45

The *Modbus over Serial Line Specification V1.02* defines an RJ45 pinout.
Using it keeps the gateway compatible with other Modbus RJ45 equipment.

| RJ45 pin | Signal | Notes                                                |
|---------:|--------|------------------------------------------------------|
| 1, 2, 6  | —      | Not connected                                        |
| 3        | PMC    | Optional in the spec, not used (NC)                  |
| 4        | D1     | "B / +" line → transceiver **A** (non-inverting) pin |
| 5        | D0     | "A / −" line → transceiver **B** (inverting) pin     |
| 7        | VP     | Bus power 12–24 V                                    |
| 8        | COM    | Signal and power common                              |
| Shell    | Shield | To chassis via 1 nF/2 kV ‖ 1 MΩ                       |

* Pins 4/5 are one twisted pair (blue); pins 7/8 another (brown).
* T568A and T568B differ only on pins 1, 2, 3 and 6, so **any
  straight-through Cat5e/Cat6 patch cable works**. 10/100 crossover cables
  also work. *Gigabit* crossover cables swap 4/5 with 7/8 and must not be
  used (the transceiver's ±70 V rating survives it).
* Modbus D1 is the "+" line and goes to the pin most transceiver datasheets
  call **A**. Get this right once on the PCB and installers can't get it
  wrong.

### 3.2 Jacks and daisy chain

* Two shielded jacks wired in parallel pin for pin (4, 5, 7, 8, shield).
  The stub to the transceiver is a few mm, so the chain is electrically a
  true daisy chain.
* Part: 2×1 ganged RJ45 with LEDs (e.g. Amphenol RJHSE-538x-02 family) or two
  single shielded jacks with LEDs. No magnetics (these are not Ethernet
  jacks).
* Pins 7/8 carry the whole chain's power current through the board. Size the
  jack-to-jack copper for ≥ 1.5 A.
* Label "MODBUS — NOT ETHERNET". Coloured jacks or an overlay help.

### 3.3 Termination and bias (SW3, 2-pos DIP)

| Switch     | Function                                                                      | Default |
|------------|-------------------------------------------------------------------------------|---------|
| SW3-1 TERM | 120 Ω across D1–D0 (ends of chain only)                                       | OFF     |
| SW3-2 BIAS | D1 pull-up to 3.3 V, D0 pull-down to COM (one node per bus only; Modbus spec gives 450–650 Ω at 5 V, rescale for 3.3 V) | OFF |

Pure hardware: the switch contacts sit directly in the bus lines. Currents
are signal level, so any standard DIP switch is fine.

### 3.4 Transceiver and protection

* **TI THVD2450** (THVD2410 if a slower edge rate is preferred): 3–5.5 V,
  1/8 unit load, receiver fail-safe, **±70 V bus fault protection**. The
  fault rating covers RJ45 mis-plugging into PoE equipment (up to 57 V
  between pairs) and a gigabit crossover cable putting VP on the data lines.
* **SM712** asymmetric TVS (−7 / +12 V) on D1/D0, at the jacks.
* DE and /RE tied together and driven by one GPIO.

## 4. Configuration switches

| Ref | Type      | Function                     | Wiring                           |
|-----|-----------|------------------------------|----------------------------------|
| SW1 | 8-pos DIP | Modbus address, binary       | Switch to GND, internal pull-ups |
| SW2 | 4-pos DIP | 2 bits baud, 2 bits framing  | Switch to GND, internal pull-ups |
| SW3 | 2-pos DIP | Termination / bias           | In the bus lines (section 3.3)   |

* Side- or top-actuated depends on the enclosure **[OPEN]**.
* Switch inputs avoid the ESP32-S3 strapping pins (section 7.2), so a switch
  left ON can't change the boot mode.
* Proposed label legend (all OFF = 19200 8E1, the Modbus default):

| SW2-2 | SW2-1 | Baud   |   | SW2-4 | SW2-3 | Framing |
|:-----:|:-----:|--------|---|:-----:|:-----:|---------|
| OFF   | OFF   | 19200  |   | OFF   | OFF   | 8E1     |
| OFF   | ON    | 9600   |   | OFF   | ON    | 8O1     |
| ON    | OFF   | 38400  |   | ON    | OFF   | 8N2     |
| ON    | ON    | 115200 |   | ON    | ON    | 8N1     |

**[OPEN]** Alternative for SW1: two decimal rotary switches (address 1–99),
easier for installers than binary. Uses the same 8 GPIOs (2 × BCD).

## 5. Ballast interface

### 5.1 Signals

| Signal           | Direction         | Hardware path                                      |
|------------------|-------------------|----------------------------------------------------|
| SDA, SCL         | Bidirectional     | ISO1640 isolated I2C                               |
| `CTRL_CONNECTED` | Gateway → ballast | ISO7721 channel 1                                  |
| `BALLAST_READY`  | Ballast → gateway | ISO7721 channel 2                                  |
| VREF             | Ballast → gateway | Powers isolator side 2 (3–5.5 V)                   |
| GND              | —                 | Ballast-side ground (isolated from bus/USB ground) |

### 5.2 Isolation and level translation

* The ESP32-S3 is **not 5 V tolerant** (abs. max 3.6 V). The ballast side
  may be 5 V logic.
* **ISO1640** (I2C) and **ISO7721** (dual channel, one each direction):
  side 1 at 3.3 V from the gateway, side 2 from ballast **VREF**. Each gives
  galvanic isolation and level translation in one part.
* The isolation keeps ballast/mains-referenced grounds off the RS-485 bus,
  which is shared by every gateway on the chain.
* I2C pull-ups on both sides: side 1 to 3.3 V, side 2 to VREF (values per the
  ISO1640 datasheet and cable capacitance; start at 2.2 kΩ).
* `CTRL_CONNECTED` leaves the ISO7721 as a push-pull output at VREF levels.
  If the ballast input needs open-drain, add a small N-MOSFET **[OPEN]**.
* `CTRL_CONNECTED` must be inactive while the ESP32-S3 is in reset: the
  ISO7721 default-output option and/or a pull resistor on the GPIO set this
  once the ballast's active level is known **[OPEN]**.
* **[OPEN]** If the ballast connector has no VREF, add a 1 W isolated DC-DC
  (3.3 V → 5 V or 3.3 V) to power side 2.

### 5.3 Protection and cabling

* ESD array (e.g. TPD4E05U06) on SDA, SCL and the two discrete lines, ballast
  side, at the connector.
* Optional series resistors (33–100 Ω) on each line for ringing/ESD.
* Keep the gateway-to-ballast cable short (< ~0.5 m): I2C is not a field bus.
* **[OPEN]** Connector type and pinout to match the Fulham side.

## 6. Power

### 6.1 Bus power input (VP)

* Reverse-polarity protection (P-MOSFET or Schottky), PTC fuse (~500 mA
  hold), TVS **SMBJ33A** on VP–COM, input bulk capacitor.
* Wide-input buck to 3.3 V, ≥ 500 mA (e.g. TI **LMR36506**, 60 V / 0.6 A, or
  similar). Espressif recommends ≥ 500 mA supply capability for the module.
* Divider from VP to an ADC1 pin for supply monitoring.

### 6.2 USB power input

* VBUS (5 V) → 3.3 V LDO (e.g. **TLV75733P**, 1 A).
* Buck output and LDO output each feed the 3.3 V rail through an ideal diode
  (**LM66100** × 2). The board runs from USB alone (bench), bus alone, or
  both, and neither source can back-feed the other.
* Divider from VBUS to a GPIO for USB-present detection.

### 6.3 3.3 V loads (estimates, confirm on prototype)

| Load                       | Typical                                        |
|----------------------------|------------------------------------------------|
| ESP32-S3 module, radio off | 25–40 mA                                       |
| THVD2450                   | ~1 mA idle, more when driving a terminated bus |
| ISO1640 + ISO7721 side 1   | ~5–8 mA                                        |
| LEDs                       | 2–5 mA each                                    |
| **Total**                  | **~50–70 mA**                                  |

### 6.4 Chain power budget

Pins 7 and 8 are single 24 AWG conductors (≈ 0.084 Ω/m each, 0.17 Ω/m loop).
At ~70 mA × 3.3 V ÷ 85 % ≈ 0.27 W per node:

| Supply | Per node | 32 nodes | Drop over 100 m, all load at far end   |
|--------|----------|----------|----------------------------------------|
| 24 V   | ~11 mA   | ~0.36 A  | ~6 V                                   |
| 12 V   | ~23 mA   | ~0.73 A  | ~12 V — too much; shorter chains only  |

24 V is recommended. Longer chains can use a second injection point.

### 6.5 USB ground

USB ground = logic ground = bus COM, so a connected laptop is tied to the bus
common while plugged in. There is no mains hazard (the ballast side is
isolated). **[OPEN]** Accept this (service guide: laptop on battery), or add
a full-speed USB isolator (ADuM3160/ADuM4160) plus isolated supply,
≈ US$5–8 per board.

## 7. Processor module — ESP32-S3-WROOM-1U-N8

### 7.1 Module

* ESP32-S3-WROOM-1U-N8: 8 MB quad flash, no PSRAM. Avoid octal-PSRAM
  variants (e.g. -N8R8): they use GPIO35–37.
* U.FL connector left unconnected; no antenna. The product has no RF
  function, and no antenna keep-out is needed, so the module can sit
  anywhere on the board.
* EN: 10 kΩ pull-up + 1 µF to GND (Espressif reset RC), plus a test pad.
* GPIO0 (BOOT): 10 kΩ pull-up and a test pad; no external button.
* Decoupling per Espressif hardware design guidelines (10 µF + 0.1 µF at
  the 3V3 pin).
* **[OPEN]** Temperature: check the module's ambient rating against the
  in-fixture temperature.
* Regulatory: with no radio function the product should be tested as an
  unintentional radiator (e.g. FCC Part 15B, CE EMC). Confirm with the lab.

### 7.2 GPIO allocation (proposed)

| Function                  | GPIO                        | Notes                                   |
|---------------------------|-----------------------------|-----------------------------------------|
| RS-485 TX / RX / DE       | 17 / 18 / 16                | UART1 (any pins via GPIO matrix)        |
| I2C SDA / SCL             | 8 / 9                       | To ISO1640 side 1                       |
| CTRL_CONNECTED out        | 10                          | To ISO7721; pull resistor sets reset state |
| BALLAST_READY in          | 11                          | From ISO7721                            |
| SW1 address bits 1–8      | 4, 5, 6, 7, 12, 13, 14, 15  | Internal pull-ups                       |
| SW2 bits 1–4              | 21, 38, 39, 40              | Internal pull-ups                       |
| LED PWR / BUS             | 48 / 47                     | Jack LEDs                               |
| LED BALLAST green / red   | 42 / 41                     | Bi-colour LED                           |
| VP sense                  | 1 (ADC1_CH0)                | Divider, e.g. 100 k / 10 k              |
| VBUS sense                | 2                           | Divider, e.g. 10 k / 20 k               |
| USB D− / D+               | 19 / 20                     | Fixed USB pins                          |
| UART0 TX / RX             | 43 / 44                     | Test pads only (bring-up)               |
| Strapping                 | 0, 3, 45, 46                | Not used for I/O; GPIO0 → BOOT pad      |
| Spare                     | 35, 36, 37                  | Free on -N8 (no octal PSRAM)            |

## 8. USB-C port

* USB 2.0 Type-C receptacle, 16-pin (e.g. GCT USB4105), device only:
  **5.1 kΩ pull-downs on CC1 and CC2** so C-to-C cables provide VBUS.
  No USB-PD.
* D+/D− from both orientations joined; 90 Ω differential routing to
  GPIO19/20, following Espressif's USB layout guidance.
* **USBLC6-2SC6** (or similar) on D+, D−, VBUS at the connector.
* Shell to chassis via the same RC as the RJ45 shields.
* Reachable without removing the gateway, with a dust plug. Exact position
  depends on the enclosure **[OPEN]**.

## 9. Indicators

| LED     | Location                                 | Driven by       |
|---------|------------------------------------------|-----------------|
| PWR     | RJ45 jack LED (green)                    | GPIO48, ~2 mA   |
| BUS     | RJ45 jack LED (yellow)                   | GPIO47, ~2 mA   |
| BALLAST | Bi-colour green/red, near ballast connector | GPIO41/42    |

ESP32-S3 GPIOs drive these directly at 2–5 mA through series resistors.

## 10. PCB and mechanical

* **4-layer** board recommended: solid ground plane under the module, the
  USB differential pair, and the RS-485/power input.
* **Isolation barrier**: no copper on any layer between side 1 and side 2
  under the ISO1640/ISO7721. Creepage/clearance to suit the ballast-side
  voltage class **[OPEN]** (if the ballast low-voltage side is SELV, the
  isolators' basic rating is ample).
* Protection parts (TVS, ESD) at the connectors, with short, wide returns.
* RJ45 jacks on one edge; USB-C and DIP switches where reachable after
  installation; ballast connector on the edge opposite the bus.
* RJ45 and USB-C shells joined to a chassis pour, bled to ground through
  1 nF/2 kV ‖ 1 MΩ.

## 11. Preliminary key-parts list

| Function             | Part (proposed)                                   | Qty |
|----------------------|---------------------------------------------------|-----|
| Processor module     | ESP32-S3-WROOM-1U-N8                              | 1   |
| RS-485 transceiver   | TI THVD2450                                       | 1   |
| Bus TVS              | SM712                                             | 1   |
| RJ45 jacks           | Shielded, with LEDs, no magnetics (2×1 or 2 single) | 1–2 |
| I2C isolator         | TI ISO1640                                        | 1   |
| Digital isolator     | TI ISO7721 (1 forward / 1 reverse)                | 1   |
| Buck regulator       | TI LMR36506 (or equivalent)                       | 1   |
| USB LDO              | TI TLV75733P                                      | 1   |
| Ideal diodes         | TI LM66100                                        | 2   |
| Input TVS            | SMBJ33A                                           | 1   |
| PTC fuse             | ~500 mA hold                                      | 1   |
| USB-C receptacle     | GCT USB4105 (or equivalent)                       | 1   |
| USB ESD              | USBLC6-2SC6                                       | 1   |
| Ballast-side ESD     | TPD4E05U06                                        | 1   |
| DIP switches         | 8-pos, 4-pos, 2-pos                               | 3   |
| Ballast connector    | **[OPEN]** match Fulham                           | 1   |

## 12. Open questions (hardware)

1. Ballast connector type and pinout.
2. Does the ballast provide VREF (3–5.5 V, a few mA) for the isolators?
3. Ballast logic level (3.3 V or 5 V), and drive type/active level of
   `CTRL_CONNECTED` and `BALLAST_READY` (push-pull/open-drain, pull-ups).
4. Ballast I2C maximum clock rate and its bus capacitance (sets pull-ups).
5. Ballast-side voltage class (SELV?) for isolation creepage/clearance.
6. Bus power: is a 24 V PSU at the master acceptable?
7. USB ground: non-isolated, or add a USB isolator?
8. Enclosure: DIN rail, inside the fixture, or surface mount (board outline,
   switch and USB-C access)?
9. In-fixture ambient temperature (module and component grades).
10. Address switch: binary DIP or decimal rotary?

## 13. Next steps

1. Get the Fulham interface details (questions 1–5).
2. Schematic capture (KiCad).
3. BOM costing and availability check.
4. PCB layout.
5. Bench check of the risky parts before layout: ESP32-S3-DevKitC-1U +
   THVD2450 + ISO1640 against a real ballast, and a power measurement for
   the chain budget.
