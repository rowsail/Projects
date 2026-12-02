# Fulham Ballast I2C → Modbus RTU Gateway — Hardware Design

Status: **Draft v1.4 — hardware only.** Software and security are out of
scope for now; earlier notes on them are parked in `SOFTWARE_NOTES.md`.
Items marked **[OPEN]** need information from the Fulham ballast
documentation or a product decision before schematic capture.

## 1. Scope

A small board that sits beside a Fulham ballast, connects to it over I2C plus
two discrete signals, and connects to an RS-485 Modbus RTU bus.

| Interface        | Hardware                                                          |
|------------------|-------------------------------------------------------------------|
| Bus              | RS-485, 2 × RJ45 (daisy chain), Modbus data pinout                 |
| Bus power        | 12–24 V on RJ45 **pin 1**, common on pin 8 (moved from pin 7, section 3.1) |
| Ballast          | RJ12 (6P6C): 5 V, GND, I2C (40 kHz, 5 V logic), `CTRL_CONNECTED` (out), `BALLAST_READY` (in); isolated, I2C accelerator on ballast side |
| Configuration    | Binary DIP switches: 8-pos (address), 4-pos (baud/framing), 2-pos (termination/bias) |
| Service          | USB-C (device, not isolated): production programming and occasional configuration only |
| Processor        | ESP32-S3-WROOM-1U-N8, radio unused, U.FL unconnected              |
| RF               | None                                                              |
| Isolation        | Ballast interface isolated, ≥ 1500 Vrms isolators (ballast I2C and 5 V are safe/SELV) |
| Temperature      | −40 to +85 °C operating, all parts                                |
| Enclosure        | To be determined                                                  |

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
   ===+===========+===  isolation barrier, >= 1500 Vrms (ISO1640 + ISO7721)
      | I2C       |      side 2 powered from ballast 5 V
      | (5 V)     |
   [LTC4311 I2C accelerator, ballast side]
      |           |
   +--+-----------+----------------+
   |  RJ12 6P6C ballast connector  |  5V, GND, SDA, SCL, CTRL_CONN, READY
   +-------------------------------+
```

## 3. RS-485 / RJ45 interface

### 3.1 Pinout — Modbus RJ45 data pins, bus power moved to pin 1

The *Modbus over Serial Line Specification V1.02* RJ45 pinout puts D1/D0 on
pins 4/5, optional power (VP) on pin 7 and common on pin 8. This design keeps
the data and common pins but **moves VP to pin 1**:

| RJ45 pin   | Signal | Notes                                                   |
|-----------:|--------|---------------------------------------------------------|
| 1          | VP     | Bus power 12–24 V (**not** pin 7 as in the Modbus spec) |
| 2, 3, 6, 7 | —      | Not connected                                           |
| 4          | D1     | "B / +" line → transceiver **A** (non-inverting) pin    |
| 5          | D0     | "A / −" line → transceiver **B** (inverting) pin        |
| 8          | COM    | Signal and power common                                 |
| Shell      | Shield | To chassis via 1 nF/2 kV ‖ 1 MΩ                          |

**Why pin 1:** the ballast cable is RJ12, and an RJ12 (6-position) plug fits
into an RJ45 jack, where it contacts only RJ45 pins 2–7. The ballast cannot
tolerate 24 V. With VP on pin 1 and COM on pin 8, a ballast cable plugged
into a bus jack by mistake can never reach bus power, whatever the RJ12
pinout.

Consequences:

* **Third-party Modbus RJ45 equipment:** data still works with standard
  devices. Bus power does not: a standard device won't take power from
  pin 1, and a standard master supplying VP on pin 7 won't power these
  gateways (pin 7 is unconnected here, so nothing is shorted either).
* **Cables:** use straight-through Cat5e/Cat6 patch cables. T568A and T568B
  both carry pin 1 straight through, so either works. **Crossover cables
  (10/100 or gigabit) will not work**: they move pin 1 to pin 3, so the next
  unit gets no power. Nothing is damaged; the unit just stays dark.
* Pin 1 and pin 8 are not a twisted pair. For DC power this is acceptable;
  D1/D0 keep their own twisted pair (pins 4/5, blue).
* PoE mis-plug: Mode A puts PoE on pins 1/2 vs 3/6; with 3/6 unconnected
  there's no return path. Mode B puts it on 4/5 vs 7/8; the transceiver's
  ±70 V rating covers that.
* Modbus D1 is the "+" line and goes to the pin most transceiver datasheets
  call **A**. Get this right once on the PCB and installers can't get it
  wrong.

### 3.2 Jacks and daisy chain

* Two shielded jacks wired in parallel pin for pin (1, 4, 5, 8, shield).
  The stub to the transceiver is a few mm, so the chain is electrically a
  true daisy chain.
* Part: 2×1 ganged RJ45 with LEDs (e.g. Amphenol RJHSE-538x-02 family) or two
  single shielded jacks with LEDs. No magnetics (these are not Ethernet
  jacks).
* Pins 1/8 carry the whole chain's power current through the board. Size the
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
  between pairs).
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

Binary DIP switches confirmed for all three. Print a binary/decimal address
table on the label. Use parts rated −40 to +85 °C (many DIP switches are
rated only −20 or −25 °C; check).

## 5. Ballast interface

### 5.1 Connector and signals

6-position, 6-contact RJ12 (6P6C) jack on the gateway. The ballast provides
**5 V power** and uses **5 V logic**. I2C runs at **40 kHz**.

| Signal           | Direction         | Hardware path                                          |
|------------------|-------------------|--------------------------------------------------------|
| 5 V              | Ballast → gateway | Powers isolator side 2 and the I2C accelerator only    |
| GND              | —                 | Ballast-side ground, isolated from bus/USB ground      |
| SDA, SCL         | Bidirectional     | LTC4311 accelerator → ISO1640 isolated I2C             |
| `CTRL_CONNECTED` | Gateway → ballast | ISO7721 channel 1, 5 V push-pull                       |
| `BALLAST_READY`  | Ballast → gateway | ISO7721 channel 2                                      |

The gateway itself stays powered from the bus (section 6). The ballast's 5 V
only feeds the ballast side of the isolation barrier, roughly 5–10 mA.

### 5.2 RJ12 pinout

Defined by Fulham. The gateway's RJ12 jack is wired to match.

### 5.3 Isolation and level translation

* The ESP32-S3 is **not 5 V tolerant** (abs. max 3.6 V); the ballast is 5 V
  logic.
* **Requirement: isolators rated at least 1500 Vrms.** The ballast I2C and
  5 V are safe (SELV); the isolation is for ground separation and noise, not
  shock protection.
* **ISO1640** (I2C) and **ISO7721** (dual channel, one each direction) in the
  8-pin SOIC (D) package, rated 3000 Vrms: double the requirement, and
  smaller and cheaper than the wide-body versions. Side 1 at 3.3 V from the
  gateway, side 2 at 5 V from the ballast. Each gives isolation and
  3.3 V ↔ 5 V translation in one part.
* The barrier keeps ballast grounds off the RS-485 bus, which is shared by
  every gateway on the chain.
* `CTRL_CONNECTED` must be inactive while the ESP32-S3 is in reset or
  unpowered. ISO7721 (default output high) or ISO7721F (default output low)
  is chosen once the ballast's active level is known **[OPEN]**.
* If the ballast's `BALLAST_READY` output is open-drain, add a pull-up to
  5 V on side 2 **[OPEN]**.

### 5.4 I2C at 40 kHz with accelerator

* ESP32-S3 I2C clock set to 40 kHz (supported by the I2C peripheral).
* **LTC4311** I2C rise-time accelerator on the ballast side (side 2 of the
  ISO1640), powered from the ballast 5 V, placed close to the RJ12. It drives
  rising edges with a boost current once a line passes its threshold, which
  gives clean edges on the cable without strong pull-ups.
* Side 2 pull-ups: ~10 kΩ to 5 V (the accelerator does the fast part of the
  rise). Side 1 pull-ups: 2.2–4.7 kΩ to 3.3 V on the short on-board trace.
* The ISO1640 side 2 is a standard I2C pin (the static-offset output is on
  side 1, facing the ESP32), so it can share a bus with the LTC4311.
  Confirm on the bench.
* The ballast has no I2C pull-ups; **the gateway provides them** (both
  sides of the ISO1640, values above).
* Keep the cable short; with the accelerator, ~1 m is a reasonable upper
  limit to plan for.

### 5.5 Protection

* ESD array (e.g. TPD4E05U06, 4 lines) on SDA, SCL, CTRL and READY, plus a
  TVS/zener (5.6 V) on the 5 V pin, all at the RJ12.
* Reverse-polarity protection on the ballast 5 V input (P-MOSFET or
  low-drop Schottky; the isolators and LTC4311 run fine from ~4.5 V).
* 100 Ω series resistors on the four signal lines.

## 6. Power

### 6.1 Bus power input (VP)

* VP enters on RJ45 pin 1 (section 3.1).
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

Pins 1 and 8 are single 24 AWG conductors (≈ 0.084 Ω/m each, 0.17 Ω/m loop).
At ~70 mA × 3.3 V ÷ 85 % ≈ 0.27 W per node:

| Supply | Per node | 32 nodes | Drop over 100 m, all load at far end   |
|--------|----------|----------|----------------------------------------|
| 24 V   | ~11 mA   | ~0.36 A  | ~6 V                                   |
| 12 V   | ~23 mA   | ~0.73 A  | ~12 V — too much; shorter chains only  |

24 V is recommended. Longer chains can use a second injection point.

### 6.5 USB ground

USB is **not isolated**: USB ground = logic ground = bus COM, so a connected
laptop is tied to the bus common while plugged in. There is no mains hazard
because the ballast side is isolated. The service guide should recommend
running the laptop on battery when connecting to an installed unit.

### 6.6 Option: power the gateway from the ballast 5 V (isolated DC-DC)

Instead of bus power, an isolated 5 V → 3.3 V converter (≥ 1500 Vrms) fed
from the ballast 5 V could power the processor and RS-485 transceiver. The
signal isolators stay as they are. Estimated loads on the isolated 3.3 V:

| Load                              | Idle      | Transmitting | Design peak |
|-----------------------------------|-----------|--------------|-------------|
| ESP32-S3, radio off (80–160 MHz)  | 25–40 mA  | 25–40 mA     | ~100 mA (boot, flash writes) |
| THVD2450 (quiescent / driving 54 Ω bus load) | ~2 mA | ~40 mA | ~45 mA |
| ISO1640 + ISO7721 side 1          | ~6 mA     | ~6 mA        | ~6 mA       |
| LEDs (2–3 at 2 mA)                | ~6 mA     | ~6 mA        | ~10 mA      |
| DIP pull-ups, bias, misc          | ~2 mA     | ~2 mA        | ~5 mA       |
| **Total at 3.3 V**                | **~45 mA (0.15 W)** | **~85 mA (0.28 W)** | **~165 mA (0.55 W)** |

Small isolated converters are only 60–75 % efficient at these loads. Adding
the ballast-side loads fed directly from 5 V (isolator side 2, LTC4311,
pull-ups: ~6 mA):

| Condition                  | Current from ballast 5 V |
|----------------------------|--------------------------|
| Idle                       | **~55–60 mA**            |
| Transmitting a reply       | **~95–100 mA**           |
| Design peak                | **~150–160 mA**          |
| Bus fault (shorted D1/D0 while transmitting) | driver current limit can briefly exceed this; the converter must current-limit and the ESP32-S3 must recover cleanly |

So the ballast 5 V would need to supply **about 150 mA continuous, 200 mA
with margin**. Candidate converters: TI UCC12040 (5 V in, 3.3 V out,
500 mW, 3 kVrms) is just short at peak (≈ 150 mA); a TI SN6505B transformer
driver + ≥ 1500 Vrms transformer + LDO gives more headroom and ~75 %
efficiency. Ways to reduce: LEDs at 1 mA or off when idle, CPU at 80 MHz.

If adopted: no bus power on the RJ45 (pin 1 unused, standard Modbus data
pinout), no 24 V PSU and no chain voltage-drop limit. USB power stays ORed
onto the 3.3 V rail as now. **[OPEN: ballast 5 V current capability]**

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
* Temperature: the -N8 is rated −40 to +85 °C ambient, matching the
  requirement (confirm against the current Espressif datasheet when
  ordering).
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
* **Use:** production programming and occasional configuration only; never
  connected in normal operation. So:
  * It does not need to be on the outside of the enclosure. Behind a
    removable cover or inside the enclosure (opened for configuration) is
    fine, and keeps out dust and casual tampering. Position depends on the
    enclosure **[OPEN]**.
  * Mating cycles are not a concern; a standard mid-mount receptacle is
    enough.
  * USB VBUS still powers the board on its own (section 6.2), so production
    programming and bench configuration need no bus or ballast power.
  * ESD protection stays: occasional handling is when ESD events happen.
  * The non-isolated ground only matters during a service visit (laptop on
    battery recommended, section 6.5).

## 9. Indicators

| LED     | Location                                 | Driven by       |
|---------|------------------------------------------|-----------------|
| PWR     | RJ45 jack LED (green)                    | GPIO48, ~2 mA   |
| BUS     | RJ45 jack LED (yellow)                   | GPIO47, ~2 mA   |
| BALLAST | Bi-colour green/red, near ballast connector | GPIO41/42    |

ESP32-S3 GPIOs drive these directly at 2–5 mA through series resistors.

## 10. Operating temperature (−40 to +85 °C)

Every part must be rated for at least −40 to +85 °C. Most ICs chosen are
rated −40 to +125 °C. Items to check in particular:

| Item                   | Note                                                              |
|------------------------|-------------------------------------------------------------------|
| ESP32-S3-WROOM-1U-N8   | −40 to +85 °C (at the limit; the module self-heats a little)      |
| DIP switches           | Many are −20/−25 °C minimum; choose −40 °C rated                  |
| USB-C, RJ45, RJ12 jacks | Some are rated only to −25/−30 °C; check, including jack LEDs    |
| Capacitors             | Ceramic X7R or better; no aluminium electrolytics                 |
| PTC fuse               | Hold current drops when hot, rises when cold; size for +85 °C     |
| LEDs                   | Check brightness at temperature extremes                          |

## 11. PCB and mechanical

* **4-layer** board recommended: solid ground plane under the module, the
  USB differential pair, and the RS-485/power input.
* **Isolation barrier (≥ 1500 Vrms)**: a copper keep-out on **all layers**
  between gateway side and ballast side, crossed only by the ISO1640 and
  ISO7721 bodies. Make it at least as wide as the isolators' own pin-row
  spacing (~4 mm for SOIC-8) so the PCB doesn't lower their rating.
* The ballast side is a separate island with its own ground pour; no
  mounting holes or metal fixings bridging the gap.
* Optional production test: 1500 Vrms across the barrier.
* Protection parts (TVS, ESD) at the connectors, with short, wide returns.
* RJ45 jacks on one edge; RJ12 ballast jack on the opposite edge; USB-C and DIP switches where reachable after
  installation. Final placement depends on the enclosure (to be determined).
* RJ45 and USB-C shells joined to a chassis pour on the SELV side, bled to
  ground through 1 nF/2 kV ‖ 1 MΩ. Nothing from the ballast side connects to
  this pour.

## 12. Preliminary key-parts list

| Function             | Part (proposed)                                   | Qty |
|----------------------|---------------------------------------------------|-----|
| Processor module     | ESP32-S3-WROOM-1U-N8                              | 1   |
| RS-485 transceiver   | TI THVD2450                                       | 1   |
| Bus TVS              | SM712                                             | 1   |
| RJ45 jacks           | Shielded, with LEDs, no magnetics (2×1 or 2 single) | 1–2 |
| I2C isolator         | TI ISO1640, SOIC-8, 3000 Vrms                     | 1   |
| I2C accelerator      | ADI LTC4311 (ballast side)                        | 1   |
| Digital isolator     | TI ISO7721 or ISO7721F, SOIC-8, 3000 Vrms (1 fwd / 1 rev) | 1   |
| Buck regulator       | TI LMR36506 (or equivalent)                       | 1   |
| USB LDO              | TI TLV75733P                                      | 1   |
| Ideal diodes         | TI LM66100                                        | 2   |
| Input TVS            | SMBJ33A                                           | 1   |
| PTC fuse             | ~500 mA hold                                      | 1   |
| USB-C receptacle     | GCT USB4105 (or equivalent)                       | 1   |
| USB ESD              | USBLC6-2SC6                                       | 1   |
| Ballast-side ESD     | TPD4E05U06 + 5.6 V TVS on 5 V                     | 1+1 |
| DIP switches         | 8-pos, 4-pos, 2-pos, −40 °C rated                 | 3   |
| Ballast connector    | RJ12 6P6C jack, −40 °C rated                      | 1   |

## 13. Open questions (hardware)

Answered: ballast I2C and 5 V are safe, isolate with ≥ 1500 Vrms isolators;
ballast cannot tolerate 24 V (bus power moved to RJ45 pin 1);
RJ12 6P6C ballast connector; ballast 5 V power and 5 V logic;
I2C 40 kHz with accelerator; gateway provides the I2C pull-ups; USB not isolated; binary DIP switches;
−40 to +85 °C.

Still open:

1. RJ12 pinout (from Fulham; needed for the schematic).
2. Current available from the ballast 5 V pin: ~5–10 mA with bus power, or
   ~150–200 mA to power the whole gateway (section 6.6).
3. Active level and drive type of `CTRL_CONNECTED` and `BALLAST_READY`.
4. Bus power: is a 24 V PSU at the master acceptable, and is the
   non-standard VP-on-pin-1 pinout acceptable (section 3.1)?
5. Enclosure (to be determined): sets board outline and access to switches,
   USB-C and connectors.

## 14. Next steps

1. Get the RJ12 pinout and remaining ballast details from Fulham
   (questions 1–3).
2. Schematic capture (KiCad).
3. BOM costing and availability check.
4. PCB layout.
5. Bench check of the risky parts before layout: ESP32-S3-DevKitC-1U +
   THVD2450 + ISO1640 + LTC4311 against a real ballast at 40 kHz, and a
   power measurement for the chain budget.
