# Fulham Gateway — Software & Security Notes (PARKED)

**Not under consideration yet.** The current phase is hardware design only
(see README.md). These notes were taken out of the earlier design drafts so
the work isn't lost; they will be revisited when firmware and security are
in scope. Nothing here constrains the hardware design. Section references
below point to design draft v0.6 (git history).

## 1. Modbus register map

Supported function codes: 01, 02, 03, 04, 05, 06, 16 and 43/14 (device
identification). Addresses below are 0-based protocol addresses (add
40001 / 30001 / 10001 / 00001 for the traditional notation).

### 1.1 Ballast mirror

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

### 1.2 Gateway status (input registers)

| Address | Content                                                                  |
|---------|--------------------------------------------------------------------------|
| 100     | Status bits: b0 ballast ready, b1 CTRL_CONNECTED state, b2 I2C OK, b3 cache stale, b4 DIP change pending, b5 DIP address invalid, b6–b7 reserved |
| 101     | I2C error count (wraps)                                                  |
| 102     | Milliseconds since last good ballast poll (saturates at 65535)           |
| 103     | Modbus CRC/framing error count                                           |
| 104     | Firmware version (major << 8 \| minor)                                   |
| 105     | Active Modbus address                                                     |
| 106     | Active baud code / framing code (from DIP or software)                   |
| 107–109 | Factory MAC address from eFuse (48 bits) — used as the unit serial number |
| 110     | Supply voltage at VP, in 0.1 V (from ESP32-S3 ADC via divider)           |

### 1.3 Gateway configuration (holding registers, stored in NVS)

| Address | Content                                                              | Default |
|---------|----------------------------------------------------------------------|---------|
| 200     | Software Modbus address (used when DIP address = 0)                  | 247     |
| 201     | Controller timeout, seconds (0 = CTRL_CONNECTED always on)           | 10      |
| 202     | Ballast poll interval, ms                                             | 100     |
| 203     | Reserved                                                             | —       |
| 204     | Write 0xA5A5 to save 200–202 to NVS; 0x5A5A to reboot | — |

### 1.4 Discrete inputs and coils

| Table           | Address | Content                                                    |
|-----------------|---------|------------------------------------------------------------|
| Discrete inputs | 0       | BALLAST_READY                                               |
| Discrete inputs | 1       | CTRL_CONNECTED output state                                 |
| Coils           | 0       | Force CTRL_CONNECTED on (overrides the automatic behavior) |
| Coils           | 1       | Identify: blink all LEDs for 30 s (find a unit in a ceiling) |

## 2. Serial configuration console

When a terminal opens the USB serial port, the firmware offers a simple
line-based command console. It covers the same settings as the Modbus
configuration registers (section 5.3) and uses the same NVS storage, so
either path can be used.

| Command                         | Action                                                        |
|---------------------------------|---------------------------------------------------------------|
| `status`                        | Firmware version, serial number, active address/baud/framing and their source (DIP or NVS), ballast ready, I2C/Modbus error counters, supply voltage |
| `get` / `set <name> <value>`    | Read or change `address`, `baud`, `framing`, `ctrl_timeout`, `poll_ms` |
| `save` / `defaults`             | Save settings to NVS / restore factory settings              |
| `ballast dump`                  | Print all 32 ballast registers                                |
| `ballast read <reg>` / `write <reg> <val>` | Single ballast register access (same rules as Modbus writes) |
| `identify`                      | Blink LEDs (same as coil 1)                                   |
| `update`                        | Enter firmware-update mode (section 9.3)                      |
| `reboot`                        | Restart                                                       |

* The DIP-switch rule still applies: non-zero DIP settings override the
  saved values, and `status` shows which one is in force, so there is never
  doubt about why a setting isn't taking effect.
* Add a `--json` output mode so a PC configuration tool can drive the same
  console later without a second protocol.
* Modbus keeps running while the console is in use.
* **[OPEN]** Should configuration changes over USB need a PIN or password?
  Physical access is already required, so the default proposal is no.

## 3. Firmware update over USB

Two paths:

1. **Field update (normal)**: a small PC tool (or `update` in the console
   followed by a file transfer) streams the signed image over the USB serial
   port into the inactive OTA partition (ESP-IDF dual-partition OTA). The
   gateway keeps serving Modbus during the transfer and reboots only at the
   end (about 1 s outage). The new image must confirm itself after boot or
   the bootloader rolls back to the old one. A ~1 MB image takes roughly
   10–30 s at USB full speed.
2. **Factory programming and recovery**: `esptool` through the ESP32-S3 ROM
   bootloader. Over the USB-Serial/JTAG port, esptool can reset the chip into
   download mode itself, so no BOOT button is needed. This also recovers a
   unit whose application is damaged.

## 4. Security of an exposed port

Anyone with a laptop can reach this port, so production units should have:

* **Secure boot v2**: only firmware signed with your key will run.
* **Flash encryption** (release mode): firmware and settings can't be read
  out or altered by direct flash access.
* **Secure download mode**: the ROM bootloader accepts only a restricted
  command set, so it can't be used to read flash.
* JTAG debugging disabled by eFuse in production; the USB serial function
  stays enabled.

These are one-way eFuse settings, so the signing-key handling and the
production provisioning procedure need to be defined before the first
production run. Development boards are left unfused.

