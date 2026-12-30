# SD_MasterController — PC ↔ Controller Protocol (V1.x hardware)

**Device:** Phantom Master Controller (customer-facing name **SD_MasterController**), ESP32-S3 main MCU.
**Role:** the PC is the brain; the controller executes commands and reports events.
**Status:** command/event catalog is **frozen** — opcodes are fixed unless changed deliberately.
**Hardware:** this document covers **V1.x boards** — the revision with **no** CH32 SWIO aux-flashing line.
Firmware built for it answers `0x11` to `GET_HW_VERSION` (0x1E). The aux-flash group (0xA5–0xA9) does not exist
in this firmware and answers `0x03 UNSUPPORTED`. For V2.x boards, which add it, see `PROTOCOL_V2.md`.

> This document is the human / PC-team reference. It is regenerated from the firmware's
> protocol definitions on request. Multi-byte values are **big-endian**.

---

## 1. Transport

Two interchangeable links carry the same framed bytes:

- **USB CDC-ACM** (native USB on the S3). Default transport — **the controller always boots on USB**; switch to BLE per session with `SET_COMMS_MODE` or the mode button. (`defaultCommsMode` in `SET/GET_MACHINE_CONFIG` is stored but not applied at boot.)
- **BLE** — service UUID `0x0180`, single characteristic `0xDEAD` (write + notify), framed bytes identical to USB.

Only one link is active at a time. The mode button on the machine (via the aux MCU) asks the controller to toggle
USB ⇄ BLE; the controller broadcasts `EVT_MODE_BUTTON` on the current link before switching.

**Keep-alive:** the controller suppresses all outbound frames until the PC link is up, and treats the link as down
if no valid frame arrives within **5000 ms** (`HOSTLINK_LINK_TIMEOUT_MS`). Send any command (e.g. `PING`) at least
that often (≈ every 500 ms is the rate the console uses) to hold the link. On timeout the controller stops all
motion, aborts any calibration/ball sequence, and returns to IDLE (a machine in FAULT stays in FAULT), emitting
`EVT_STATE_CHANGED` with reason 1.

`HOSTLINK_MAX_PAYLOAD` = **240 bytes**.

---

## 2. Frame format

```
0x23 '#' | ADDR | CMD/EVT | LEN | PAYLOAD[LEN] | CHECKSUM | 0x21 '!'
```

- `0x23` `'#'` start-of-frame, `0x21` `'!'` end-of-frame. Neither byte is ever used as a CMD/EVT value.
- `ADDR` = **0x01** (the controller). One byte, reserved for future multi-node routing.
- `CMD/EVT` = the opcode. Responses echo the command opcode; events are unsolicited.
- `LEN` = payload length (0..240).
- `CHECKSUM` = 8-bit additive sum of `ADDR + CMD + LEN + PAYLOAD`, mod 256 (SOF/EOF excluded).
- A **response** payload is `[STATUS, data...]`. An **event** has no response.

### Status codes (first byte of every response)

| Code | Name | Meaning |
|------|------|---------|
| 0x00 | OK | Success. |
| 0x01 | WRONG_STATE | Command not allowed in the current machine state. |
| 0x02 | BAD_PARAM | A payload field was out of range or the wrong length. |
| 0x03 | UNSUPPORTED_IN_CONFIG | Not available for how this machine is configured. |
| 0x04 | BUSY | A sequence (ball/home) is running. |
| 0x05 | FRAME_ERROR | Checksum / framing error. |
| 0x06 | NOT_PRESENT | The addressed peripheral is not fitted. |
| 0x07 | BUS_ERROR | Aux / I²C / bus failure. |
| 0x08 | FAULTED | Move refused: the slot has an active encoder / overcurrent / stall / reversed-limit fault. |
| 0x09 | NOT_CALIBRATED | Span aiming refused: the slot has no calibrated limits yet (run `AUTO_CALIBRATE_ALL`, then `SAVE_CONFIG`). Returned by `MOVE_SPAN_PERCENT` (0x32) and `GET_SPAN_PERCENT` (0x88). |
| 0x0A | WHEELS_STOPPED | `RELEASE_BALL` (0x59) / `TEST_BALL` (0x57) refused because both wheels are stopped; the ball stays loaded. Spin the wheels up, then retry. |
| 0x0B | BALL_PRESENT | `SET_WHEEL_DUTY` (0x40) refused to **start** the wheels because a ball is already in the release beam (IR2) between them. Clear the ball and retry. Only a start from stopped is blocked; a stop or a re-command while spinning is always accepted. Enforced only when the release IR is fitted. Not a latched fault — no `CLEAR_ERRORS` needed. |
| 0x0C | FAIL | The request was valid but the action itself failed — today always an NVS write that did not stick. Returned by `SAVE_CONFIG` (0x08), `FACTORY_RESET` (0x09) and `SET_DEVICE_ID` (0x0D). Retry; if it persists the flash/NVS partition needs attention. |

**Magic value** (for guarded commands): `0xA55AC33C` (u32).

---

## 3. Types

`u8/i8` = 1 byte · `u16/i16/u32` = big-endian. `slot` u8 (0 RW, 1 LW, 2 TILT, 3 PAN) ·
`direction` u8 (0 forward, 1 reverse) · `edge` u8 (0 LOW, 1 HIGH) · `wheel` u8 (0 L, 1 R) ·
`angle` i16 tenths-of-a-degree · `duty` u16 0..1000 (= 0.0–100.0 %) · wheel raw-test duty i16 −1000..1000 ·
`percent` u16 0..1000 (tenths of a percent) · `pot` u16 raw counts · `time` u16 ms ·
PID gains: wire value = gain × 1000 (u16) · wheel telemetry `current` i16 in 0.1 A.

---

## 4. Machine states and gating

| State | Value | What is allowed |
|-------|-------|-----------------|
| INIT | 0 | `PING`, `GET_STATE` only. |
| IDLE | 1 | Config, calibration, getters, `SET_STATE`. |
| TEST | 2 | **Everything** — all motion, low-level pokes (0x70), wheels, feeder, gate, encoders, config, getters. |
| CALIBRATING | 3 | Calibration commands + `CAL_STOP` + getters (transient; not settable directly by the PC). |
| RUNNING | 4 | Game motion, wheels, release, feeder, homing, getters. No config writes, no 0x70 pokes. |
| FAULT | 5 | Getters, `GET_ERROR_STATUS`, `CLEAR_ERRORS`, config writes/getters. |
| OTA | 6 | OTA (0xA1–0xA4) + `PING` + getters; motion stopped. Entered only via `OTA_BEGIN` from IDLE. |

**Limit-block (all states, incl. TEST):** before moving a slot, the target-direction limit switch is checked; if it
is already pressed the move is refused and `EVT_LIMIT` is raised; an edge while moving stops that slot.

**Entering IDLE stops everything:** a `SET_STATE` into IDLE from any motion state calls stop-all-motion
(wheels / actuators / feeder / gate) and aborts any ball sequence.

---

## 5. Commands

Payloads shown as `request → response data` (the response's leading STATUS byte is implied).

### System (0x01–0x0F)

| Op | Name | Request → Response |
|----|------|--------------------|
| 01 | PING | — → — |
| 02 | GET_FW_VERSION | — → `versionLen u8, versionChars...` (ASCII, length-prefixed, e.g. `"1.0.3"` — `PROJECT_VER`, identical on both products) |
| 03 | GET_DEVICE_ID | — → `deviceId u16` |
| 04 | GET_STATE | — → `state u8` |
| 05 | SET_STATE | `state u8` → — (into IDLE ⇒ stop all motion + abort ball sequence) |
| 06 | GET_ERROR_STATUS | — → `active u32, latched u32` |
| 07 | CLEAR_ERRORS | — → — |
| 08 | SAVE_CONFIG | — → — (persist RAM config to NVS; `0x0C FAIL` if the NVS write failed) |
| 09 | FACTORY_RESET | `magic u32` → — (`0x0C FAIL` if the erase/save failed) |
| 0A | REBOOT | `magic u32` → — |
| 0B | SET_COMMS_MODE | `mode u8` (0 USB, 1 BLE) → — — ACKed on the **old** link, then switches. `0x06 NOT_PRESENT` if BLE is asked for on a unit whose BLE stack did not come up at boot (USB keeps working; the mode button is ignored on such a unit). |
| 0C | GET_SNAPSHOT | — → see §8 |
| 0D | SET_DEVICE_ID | `deviceId u16` → — (written through to its own NVS namespace at once, no `SAVE_CONFIG` needed; `0x0C FAIL` if the write failed) |
| 0E | GET_BALL_COUNT | — → `count u32` |
| 0F | SET_BALL_COUNT | `magic u32, count u32` → — (developer only) |

### Config / Admin (0x10–0x1E)

| Op | Name | Request → Response |
|----|------|--------------------|
| 10 | SET_SLOT_CONFIG | `slot u8, capFlags u8, encoderDipAddr u8` → — — `BAD_PARAM` for a bad slot/DIP address **or** for `hasEncoder` while the wheel driver is PMDC (the encoders and the PMDC board share the one RS485 port). A rejected request leaves the slot unchanged. |
| 11 | GET_SLOT_CONFIG | `slot u8` → `capFlags u8, encoderDipAddr u8` |
| 12 | SET_MACHINE_CONFIG | `releaseMechanism u8, spanPctPreferredFb u8, defaultCommsMode u8, autoScoringEnabled u8, wheelDriver u8` → — (shorter frames are tolerated: a missing 4th / 5th byte keeps the stored value. Send `wheelDriver` **only** when the operator picked one, so a plain Set can never flip a PMDC machine back to BLDC.) |
| 13 | GET_MACHINE_CONFIG | — → `releaseMechanism u8, spanPctPreferredFb u8, defaultCommsMode u8, autoScoringEnabled u8, wheelDriver u8` (5 bytes; a 4-byte reply means firmware < 1.2 — treat it as BLDC) |
| 14 | SET_PID_GAINS | `slot u8, kp u16, ki u16, kd u16, dutyFloor u8, dutyCeiling u8, deadband u16` → — |
| 15 | GET_PID_GAINS | `slot u8` → `kp u16, ki u16, kd u16, dutyFloor u8, dutyCeiling u8, deadband u16` |
| 16 | **SET_CURRENT_THRESHOLDS** | `thr[4] u16 (RW,LW,TILT,PAN, raw counts)` → — — **8-byte payload** |
| 17 | **GET_CURRENT_THRESHOLDS** | — → `thr[4] u16` — **8-byte payload** |
| 18 | SET_SPAN_PCT_FEEDBACK | `slot u8, feedbackSource u8` → — |
| 19 | SET_IR_CONFIG | `hasFeederIr u8, hasReleaseIr u8, countSource u8` → — (three separate bytes, not a packed flag byte) |
| 1A | GET_IR_CONFIG | — → `hasFeederIr u8, hasReleaseIr u8, countSource u8` |
| 1B | GET_SPAN_PCT_FEEDBACK | `slot u8` → `feedbackSource u8` |
| 1C | SET_MOTOR_INVERT | `slot u8, invert u8 (0/1)` → — — per-slot motor-direction invert for a mechanically reversed slot. Flips **only** the motor output; limits, soft limits and PID still reason in the logical direction. Applied live (the slot is stopped first); `SAVE_CONFIG` to persist. |
| 1D | GET_MOTOR_INVERT | `slot u8` → `invert u8` |
| 1E | **GET_HW_VERSION** | — → `hardwareVersion u8` — packed revision: high nibble major, low nibble minor (`0x11` = V1.1, `0x20` = V2.0). No payload, cannot fail. Served in every state except INIT. |

> **`capFlags` bits (0x10/0x11):** b0 present, b1 hasEncoder, b2 hasPot, b3 hasLowLimitSwitch, b4 hasHighLimitSwitch, b5 pidEnabled.
>
> **`wheelDriver` (0x12/0x13 byte 5):** 0 = BLDC — two VESC controllers over CAN; 1 = PMDC — the SD PMDC two-wheel
> board over RS485. Selects which motor driver the firmware binds the throwing wheels to. **Read once at boot**: a
> change takes effect only after `SAVE_CONFIG` **and** a reboot. `SET_MACHINE_CONFIG` edits RAM like every other
> setter, so the PC must send `SAVE_CONFIG` after it (the console does this automatically). Only select the driver
> that is physically fitted.
>
> **Current thresholds are in raw ADC counts (0..1023), not amps.** They are owned and stored by the controller
> (NVS) and pushed to the aux MCU, which keeps them in RAM. The over-current **debounce is fixed in the aux
> firmware** and is **not** part of this command (the former `debounceMs` field was removed — payloads are now
> 8 bytes). Tune a threshold by driving a known load, reading the current back, and setting it a margin above.
> The PMDC board and the angle encoders share the one RS485 port, so they are mutually exclusive:
> `SET_MACHINE_CONFIG` with `wheelDriver = 1` is `BAD_PARAM` while any slot has `hasEncoder`, and
> `SET_SLOT_CONFIG` with `hasEncoder` is `BAD_PARAM` while the driver is PMDC. Clear one before setting the other.
> Both checks live in the config store, so they apply however the value arrives.
>
> **`GET_HW_VERSION` (0x1E):** which board revision this firmware image was **built for**. It is a compile-time
> constant (`CONFIG_HW_VERSION`), not a stored setting — there is no SET, and a factory reset cannot change it.
> Read it before starting an OTA and send the matching binary: **major 1 → the 1.x image, major 2 → the 2.x image**.
> Because it is baked into the image, it describes the build rather than the PCB: a board already carrying the
> wrong binary reports that wrong binary's revision. It tells you what is running, not what the hardware is.
>
> **`motorInvert` (0x1C/0x1D) defaults to false on every slot, on both products.** A mechanically mirrored machine
> is corrected in its own build's PWM pin map (the forward/reverse GPIO pair is swapped) rather than by this flag,
> so do not read `invert = 0` as "this machine is not mirrored". The flag stays available for a one-off slot that
> is wired backwards. **Units commissioned before firmware 1.0.3 may still have `invert = 1` stored**; on a build
> whose pin map is already swapped that double-inverts the slot, so clear it (or `FACTORY_RESET`) after updating.

### Calibration (0x20–0x2C) — 0x21/0x23 skipped (reserved SOF/EOF bytes)

| Op | Name | Request → Response |
|----|------|--------------------|
| 20 | AUTO_CALIBRATE_SLOT | `slot u8` → — (limit-switch slots only) |
| 22 | MANUAL_CAL_JOG | `slot u8, direction u8, duty u16, timeMs u16` → — |
| 24 | MANUAL_SAVE_LOW | `slot u8` → — |
| 25 | MANUAL_SAVE_HIGH | `slot u8` → — |
| 26 | CAL_STOP | `slot u8` → — |
| 27 | GET_LIMITS | `slot u8` → `lowLimit i16, highLimit i16, travelTimeMs u16 (reverse HIGH→LOW), forwardTravelMs u16 (forward LOW→HIGH), unit u8` (9 bytes) |
| 28 | CLEAR_LIMITS | `slot u8` → — |
| 29 | MANUAL_SET_VALUE | `slot u8, end u8 (0 LOW / 1 HIGH), value i16` → — (type a cal end without jogging; CALIBRATING only) |
| 2A | AUTO_CALIBRATE_ALL | — → — (chains every switch-fitted slot; per-slot `EVT_CAL_DONE`, then `EVT_CAL_ALL_DONE` 0xB8; stops on `EVT_CAL_FAILED`) |
| 2B | HOME_SLOT | `slot u8` → — (re-zero at the LOW switch, then move to the slot's HOME percent). `0x09 NOT_CALIBRATED` if the span is not calibrated; `0x08 FAULTED` on a slot with an active stall / reversed-limit / over-current / encoder bit (clear with `CLEAR_ERRORS` first); `BUSY` while that slot calibrates. |
| 2C | HOME_ALL | — → — (chains every calibrated, non-faulted slot RW→PAN; terminal `EVT_HOME_ALL_DONE` 0xB9 — a fault-gated slot is skipped and its mask bit stays clear). `0x09 NOT_CALIBRATED` if no slot can be homed; `BUSY` if a home chain or ball sequence is running. |

> Auto-cal (switches-only slot): seek HIGH → down to LOW (reverse time, 1 s settle on each switch before reading) →
> back up to HIGH (forward time); it **ends on the HIGH datum**. Pot/encoder slots finish right after reading LOW
> (they never use travel times). After any cal, limits are **RAM-only** — send `SAVE_CONFIG` (0x08) to persist.

### Actuator motion (0x30–0x36)

| Op | Name | Request → Response |
|----|------|--------------------|
| 30 | MOVE_ANGLE | `slot u8, angle i16` → — (needs encoder) |
| 31 | MOVE_POSITION | `slot u8, potTarget u16` → — (needs pot) |
| 32 | MOVE_SPAN_PERCENT | `slot u8, percent u16, feedbackOverride u8` → — (NACKs `0x09 NOT_CALIBRATED` if the slot has no limits, `0x08 FAULTED` if it has an active fault) |
| 33 | MOVE_TIME | `slot u8, direction u8, duty u16, timeMs u16` → — |
| 34 | STOP_ACTUATOR | `slot u8` → — |
| 35 | STOP_ALL_ACTUATORS | — → — |
| 36 | SET_ACTUATOR_MANUAL_DUTY | `slot u8, direction u8, duty u16` → — |

> **MOVE_TIME** ends the instant a hardware limit (`EVT_LIMIT` 0x9A) or a calibrated soft limit on a switchless
> pot/encoder slot (`EVT_SOFT_LIMIT` 0xB0) in the travel direction stops the motor — it posts **only** that end's
> event and **no** `EVT_ACTUATOR_TARGET_REACHED`. Target-reached fires only when the full time elapses with no end hit.
>
> **Span naming:** `percent` on 0x32 / 0x88 is a value **0..1000 along the slot's calibrated travel** (0 = LOW end,
> 1000 = HIGH end). The customer-facing guide calls these **`MOVE_SPAN_COUNT` / `GET_SPAN_COUNT`** and the value a
> *count* (0–1000), to avoid the "percent" confusion — opcodes, byte layouts and the wire range are identical. The
> firmware symbols are still `*_SPAN_PERCENT`; rename them in HostLink only if you want the code to match the guide.

### Wheels (0x40–0x42)

| Op | Name | Request → Response |
|----|------|--------------------|
| 40 | SET_WHEEL_DUTY | `leftDuty u16, rightDuty u16` → — — NACKs `0x0B BALL_PRESENT` when a **start** (both wheels stopped → non-zero) is commanded with a ball in the release beam. |
| 41 | STOP_WHEELS | — → — |
| 42 | GET_WHEEL_TELEMETRY | — → per L,R: `measuredDuty i16, rpm i16, current i16 (0.1 A), fault u8` |

> **BLDC (VESC) vs PMDC — what differs on the wire.** The commands are the same; the behaviour behind them is not.
>
> | | BLDC (VESC · CAN) | PMDC (SD board · RS485) |
> |---|---|---|
> | duty range | −1000..1000 (reverse allowed) | **0..1000 only** — a negative duty NACKs `BAD_PARAM` |
> | setpoint | near-instant | the board **ramps** toward the target: 0→40 % ≈ 10 s, 40→100 % ≈ 18 s; a reduction **short-brakes** for a few seconds (measuredDuty reads 0 while the target is intact) |
> | `EVT_WHEEL_DUTY_REACHED` (0x93) | per wheel, once measured ≈ target | **both wheels together**, once the board reports both at target **and** a ~2.5 s settle has passed — expect it 10–21 s after a start. Wait for it before `FEED_BALL`. |
> | `rpm` | shaft rpm | always 0 (no speed sensor) |
> | `current` | motor current, 0.1 A | rough, **display only** (uncalibrated IS sense) |
> | `fault` | VESC code, or 0xF0 stall / 0xF1 lost (driver-found) | PMDC code: 1 over-voltage · 2 under-voltage · 3 over-current |
> | stop | ramp to zero, release on spin-down | short-brake (the hardware has no coast) |
> | `CLEAR_ERRORS` | un-latches a driver stall / lost fault | nothing to clear — the board clears itself |

### Ball / feeder (0x50–0x5E)

| Op | Name | Request → Response |
|----|------|--------------------|
| 50 | RELEASE_GATE_OPEN | — → — |
| 51 | RELEASE_GATE_CLOSE | — → — |
| 52 | RELEASE_GATE_PULSE | `openMs u16` → — |
| 53 | FEEDER_SET | `duty u16` → — |
| 54 | GET_RELEASE_FEEDER_STATE | — → `gate u8, feederDuty u16, feederConnected u8, releaseConnected u8, mechanism u8` |
| 55 | GET_FEEDER_STATE | — → `feederConnected u8, feederDuty u16` |
| 56 | GET_SOLENOID_STATE | — → `releaseConnected u8, gate u8, mechanism u8` |
| 57 | TEST_BALL | — → — (ack-only; outcome via `EVT_BALL_READY` 0xB6 / `EVT_CHECK_BALLS` 0xB7; NACKs `0x0A WHEELS_STOPPED` if both wheels are stopped) |
| 58 | FEED_BALL | — → — (ack-only, non-blocking sequence) |
| 59 | RELEASE_BALL | — → — (ack-only, non-blocking sequence; NACKs `0x0A WHEELS_STOPPED` if both wheels are stopped — the loaded ball is kept) |
| 5A | GET_BALL_STATUS | — → `ready u8, seqState u8, ir1 u8, ir2 u8` |
| 5B | SET_BALL_RELEASE_MS | `ms u16` → — (solenoid release-pulse width, stored in config, 10..5000, default 600) |
| 5C | GET_BALL_RELEASE_MS | — → `ms u16` |
| 5D | SET_FEED_DUTY | `duty u16` → — (feeder duty the ball sequences feed at, stored in config, 100..1000, default 900) |
| 5E | GET_FEED_DUTY | — → `duty u16` |

> **FEEDER_SET** during a running ball sequence: a non-zero duty NACKs BUSY, but **duty 0 is accepted and cancels an
> in-progress feed** — it stops the feeder and aborts the load/feed sequence to IDLE (silent, STATUS OK), leaving
> wheels and actuators untouched. Ball sequences, wheels, gate and feeder are served in TEST / RUNNING / CALIBRATING.

### Angle encoders (0x60–0x66) — AS5600 over Modbus RTU; slot → DIP address from config

| Op | Name | Request → Response |
|----|------|--------------------|
| 60 | ENCODER_SCAN | — → `presentMask u8, healthyMask u8` (bit0 = addr1 … bit3 = addr4) |
| 61 | GET_ENCODER_ANGLE | `slot u8` → `angle i16, healthy u8` |
| 62 | SET_ENCODER_ZERO_HERE | `slot u8` → — |
| 63 | SET_ENCODER_DIRECTION | `slot u8, direction u8` (0 CW, 1 CCW) → — |
| 64 | GET_ENCODER_INFO | `slot u8` → `raw u16, angle i16, magnet u8, deviceStatus u8, lastError u16` |
| 65 | GET_ENCODER_ZERO_OFFSET | `slot u8` → `zeroOffset u16` |
| 66 | GET_ENCODER_DIRECTION | `slot u8` → `direction u8` (0 CW, 1 CCW) |

### TEST-only (0x70–0x7C) — served in TEST; NACK WRONG_STATE elsewhere

| Op | Name | Request → Response |
|----|------|--------------------|
| 70 | TEST_ACTUATOR_RAW | `slot u8, direction u8, duty u16` → — (limit-block still applies) |
| 71 | TEST_ACTUATOR_STOP | `slot u8` → — |
| 72 | TEST_READ_POT | `slot u8` → `raw u16` |
| 73 | TEST_READ_LIMITS | — → `limitMask u16` (bit = slot*2 + edge) |
| 74 | TEST_READ_CURRENT | — → `cur[4] u16` |
| 75 | TEST_FEEDER_RAW | `duty u16` → — |
| 76 | TEST_GATE_RAW | `on u8` → — |
| 77 | TEST_READ_IR | — → `feederIr u8, releaseIr u8` |
| 78 | TEST_BLE_LED | `on u8` → — |
| 79 | TEST_READ_DETECTS | — → `feederDetect u8, releaseDetect u8, mechanismSelector u8` |
| 7A | TEST_OLED | `pattern u8` → — |
| 7B | TEST_ENCODER_RAW | `dipAddress u8 (1..4)` → `raw u16` |
| 7C | TEST_WHEEL_RAW | `wheel u8, duty i16` → — |

### Getters (0x80–0x88)

| Op | Name | Request → Response |
|----|------|--------------------|
| 80 | GET_ALL_POTS | — → `pot[4] u16` (0xFFFF = not fitted) |
| 81 | GET_ALL_LIMITS | — → `limitMask u16` |
| 82 | GET_ALL_CURRENTS | — → `cur[4] u16` |
| 83 | GET_IR_STATE | — → `feederIr u8, releaseIr u8, ballCount u32` |
| 84 | GET_ACTUATOR_STATE | `slot u8` → `runMode u8, target i16, measured i16, atTarget u8, moving u8` |
| 85 | GET_AUX_STATE | — → `feederDetect u8, releaseDetect u8, mechanism u8, auxFaultBits u8, intActive u8` |
| 86 | GET_SLOT_POT | `slot u8` → `raw u16` |
| 87 | GET_SLOT_LIMITS | `slot u8` → `lowPressed u8, highPressed u8` |
| 88 | GET_SPAN_PERCENT | `slot u8` → `percent i16` (0..1000, where it is now; inverse of 0x32). NACKs `0x09 NOT_CALIBRATED` if the slot has no calibrated limits. A switches-only (TIME) slot reports its dead-reckoned position once calibrated/homed |

> `0x27 GET_LIMITS` returns the saved calibration **values**; `0x81 GET_ALL_LIMITS` / `0x87 GET_SLOT_LIMITS` return the
> current switch **states**.

### OTA (0xA1–0xA4)

| Op | Name | Request → Response |
|----|------|--------------------|
| A1 | OTA_BEGIN | `totalSize u32` → — (IDLE only; stops motion, enters OTA state 6) |
| A2 | OTA_WRITE | `chunk bytes` → — (one image chunk; OTA state only) |
| A3 | OTA_END | — → — (validate + commit; **acks OK first, then reboots**). `0x07 AUX_ERROR` and back to IDLE if fewer bytes arrived than `OTA_BEGIN` declared, or the image fails validation. |
| A4 | OTA_ABORT | — → — (discard partial, back to IDLE) |

### Scoring (0xC0–0xC7) — ESP-NOW run detection; requires `autoScoringEnabled` + reboot

| Op | Name | Notes |
|----|------|-------|
| C0 | SCORING_ARM | Arm the hit window. |
| C1 | SET_SCORING_PARAMS | Channel / wait window / blink pattern (stored in the `scoring_cfg` NVS namespace). |
| C2 | GET_SCORING_PARAMS | Read them back. |
| C3 | GET_ROSTER | Known board nodes. |
| C4 | GET_SCORING_MAC | This controller's ESP-NOW MAC. |
| C5 | SCORING_BLINK | Blink a board node for identification. |
| C6 | SET_BOARD_CFG | `zone u8 ('D'\|'E'), runs u8 (3\|4)` → — — target boards (nodes 9/10): a lane-map label and what they score. Persisted in `scoring_cfg`. |
| C7 | GET_BOARD_CFG | — → `zone u8, runs u8` |

---

## 5a. Products (which machine am I talking to?)

Two machines share this protocol and this hardware revision, built from **separate firmware trees**:

| | Entertainment | Professional |
|---|---|---|
| Actuator feedback | standard actuators, **no** position feedback | **pot** actuators (ADC position feedback) |
| Wheel motors | PMDC or BLDC | BLDC |
| Limit switches | both ends, all 4 slots | both ends, all 4 slots |
| Default `deviceId` | **`0x0001`** | **`0x0002`** |
| Default `wheelDriver` | **1 (PMDC)** | **0 (BLDC/VESC)** |
| Default `capFlags` `hasPot` | 0 | **1** |

`GET_FW_VERSION` is **the same on both** (`PROJECT_VER`, e.g. `1.0.3`) and `GET_HW_VERSION` reports the board, not
the product — so neither identifies the machine. To tell them apart, read `GET_DEVICE_ID` (0x03); on a unit that has
never been assigned an id it still carries its build's default, 1 or 2. For a unit whose id the operator has since
changed, infer the product from `GET_SLOT_CONFIG` (0x11) instead: `hasPot` set on the slots means Professional.

These are only **defaults** — every flag in the table is settable at runtime, so a configured machine can deviate
from its build. Treat them as the starting state of a factory-reset unit, not as a guarantee.

---

## 6. Events (controller → PC, unsolicited)

| Op | Name | Payload |
|----|------|---------|
| 90 | EVT_BOOT | `versionLen u8, versionChars...` (same string as GET_FW_VERSION) |
| 91 | EVT_STATE_CHANGED | `newState u8, reason u8` (reason enum in §7) |
| 92 | EVT_ACTUATOR_TARGET_REACHED | `slot u8` |
| 93 | EVT_WHEEL_DUTY_REACHED | `wheel u8` |
| 94 | EVT_BALL_RELEASED | `ballCount u32` |
| 95 | EVT_FEEDER_IR | — |
| 96 | EVT_CAL_DONE | `slot u8, low i16, high i16, travelTimeMs u16, forwardTravelMs u16, unit u8` (recorded in RAM; `SAVE_CONFIG` to persist) |
| 97 | EVT_CAL_FAILED | `slot u8, reason u8` |
| 98 | EVT_OVERCURRENT | `channelMask u8` (bit0 RW … bit3 PAN; one event can carry several slots) |
| 99 | EVT_AUX_FAULT | `faultBits u8` |
| 9A | EVT_LIMIT | `slot u8, edge u8, pressed u8` |
| 9B | EVT_ENCODER_FAULT | `slot u8, reason u8` |
| 9C | EVT_VESC_FAULT | `wheel u8, faultCode u8` (0 = fault CLEARED, nonzero = active). On a **PMDC** machine the same event carries the PMDC code (1 OV · 2 UV · 3 OC); a supply fault arrives for **both** wheels. |
| 9D | EVT_MODE_BUTTON | `newMode u8` (0 USB / 1 BLE — the mode just toggled to; sent on the current link before the switch) |
| 9E | EVT_ERROR | `active u32, latched u32` |
| 9F | EVT_ACTUATOR_STALLED | `slot u8` |
| B0 | EVT_SOFT_LIMIT | `slot u8, edge u8, pressed u8` (calibrated end on a switchless pot/encoder slot; same payload as EVT_LIMIT, own opcode) |
| B1 | EVT_SCORE | scoring hit |
| B2 | EVT_SCORING_ARMED | scoring window armed |
| B3 | EVT_SCORING_MISS | no hit in the window |
| B4 | EVT_SCORING_SPURIOUS | hit outside an armed window |
| B5 | EVT_NODE_STATUS | board-node status |
| B6 | EVT_BALL_READY | `ready u8` |
| B7 | EVT_CHECK_BALLS | — |
| B8 | EVT_CAL_ALL_DONE | `mask u8` + 4 × `{low i16, high i16, travelMs u16, forwardMs u16, unit u8}` (per-slot stride 9) |
| B9 | EVT_HOME_ALL_DONE | `mask u8` (bit s set = slot s homed; fires once when a HOME_ALL chain finishes — a stalled slot's bit is cleared) |

**Opcode map:** getters `0x80–0x8F` · events `0x90–0x9F` · OTA + system `0xA0–0xAF` (OTA `0xA1–0xA4`) ·
extended events `0xB0–0xBF` · scoring `0xC0–0xCF`.

**Ball-count rule:** `EVT_BALL_RELEASED` fires on the configured count-source IR, and that edge bumps the lifetime
count; the other IR (if fitted) reports `EVT_FEEDER_IR` only and does not count.

---

## 7. Enums & error registry

**state:** 0 INIT · 1 IDLE · 2 TEST · 3 CALIBRATING · 4 RUNNING · 5 FAULT · 6 OTA.
**runMode:** 0 idle · 1 angle · 2 position · 3 span-percent · 4 time · 5 calibrating.
**feedbackSource:** 0 auto · 1 encoder · 2 pot · 3 time.
**mechanism:** 0 solenoid · 1 geared.
**commsMode:** 0 USB · 1 BLE.
**countSource:** 0 RELEASE_IR · 1 FEEDER_IR.
**magnet:** 0 none · 1 detected · 2 weak · 3 strong.
**EVT_STATE_CHANGED reason:** 0 commanded (SET_STATE) · 1 link-timeout (no frame for 5 s, or DTR off) · 2 fatal-fault · 3 fault-cleared · 4 calibration (started/finished) · 5 startup.
**EVT_CAL_FAILED reason:** 0 none · 1 no-limits · 2 no-feedback · 3 timeout · 4 encoder · 5 aborted.
**EVT_ENCODER_FAULT reason:** 0 none · 1 timeout · 2 crc · 3 magnet · 4 bad-value.

**Error registry** (bit index = error code; used by `GET_ERROR_STATUS`, `EVT_ERROR`):

| Bit | Error | Fatal? |
|-----|-------|--------|
| 1–4 | OVERCURRENT_ACTUATOR_RW / LW / TILT / PAN | fatal |
| 5 | ESTOP | fatal |
| 6 / 7 | VESC_LEFT / RIGHT_OFFLINE | fatal |
| 8 | CAN_BUS_OFF | fatal |
| 9–12 | ENCODER_RW / LW / TILT / PAN | non-fatal |
| 13 | RS485_BUS | non-fatal |
| 14 | F4P6_OFFLINE | fatal |
| 15 | DISPLAY_OFFLINE | non-fatal |
| 16 | NVS | non-fatal |
| 17 | BOOT_INCOMPLETE | fatal |
| 18 | INTERNAL | fatal |
| 19 / 20 | VESC_LEFT / RIGHT_FAULT | fatal |
| 21 | F4P6_FAULT | fatal |
| 22–25 | ACTUATOR_STALL_RW / LW / TILT / PAN | non-fatal |
| 26–29 | ACTUATOR_LIMIT_FAULT_RW / LW / TILT / PAN | non-fatal |

**Bits 6/7 and 19/20 are reused by driver type.** On a PMDC machine (`wheelDriver` = 1) the firmware reports the
PMDC board through the same four bits: 6/7 = `PMDC_L/R_OFFLINE` (the one RS485 link is down — both set together),
19/20 = `PMDC_L/R_FAULT` (board over/under-voltage — set together, since a supply fault concerns both wheels). The
PC should relabel by the driver it read from `GET_MACHINE_CONFIG`. Bit 8 `CAN_BUS_OFF` and 13 `RS485_BUS` keep their
meaning (13 is the encoder Modbus bus, not the PMDC link).

**Reversed-limit fault (bits 26–29):** raised when an actuator, during a normal move **or a calibration phase**, trips
the end stop opposite its direction (forward should only reach HIGH, reverse only LOW) — the two limit switches are
wired crossed. The slot brakes, abandons any calibration (`EVT_CAL_FAILED` reason 5), and locks (moves NACK
`0x08 FAULTED`) until `CLEAR_ERRORS`. No dedicated event opcode: it surfaces only through the `EVT_ERROR` mask.
A move that starts resting on the opposite switch is allowed to leave it; a switch still held after a ~500 ms grace
(the actuator is driving *into* it) is what trips the fault.

---

## 8. GET_SNAPSHOT (0x0C) payload (after STATUS)

```
state u8,
active u32, latched u32,
per slot [RW, LW, TILT, PAN] { runMode u8, measured i16, moving u8 },
limitMask u16,
per wheel [L, R] { measuredDuty i16, rpm i16, current i16, fault u8 },
feederIr u8, releaseIr u8, gate u8, feederDuty u16, mechanism u8,
ballCount u32
```

---

## 9. Configuration & persistence (NVS)

Two NVS namespaces for the machine, plus scoring:

- **`machine_cfg`** — the config blob (magic + `CONFIG_VERSION` + CRC32 inside), device id, and the current
  thresholds. `FACTORY_RESET` erases **only** this namespace (never all of NVS — that would wipe the radio PHY
  calibration).
- **`machine_life`** — only the lifetime ball count (u32). Survives a factory reset; resettable only by the
  developer `SET_BALL_COUNT`.
- **`scoring_cfg`** — scoring settings (own magic/version/CRC), independent of the machine blob.

**Per slot (RW/LW/TILT/PAN):** present; hasEncoder + encoderDipAddr (1–4); hasPot; hasLowLimitSwitch;
hasHighLimitSwitch; PID kp/ki/kd, dutyFloor, dutyCeiling, deadband; lowLimit, highLimit (in that slot's feedback
unit — pot counts or encoder tenths-of-a-degree); travelTimeMs (reverse HIGH→LOW) + forwardTravelMs
(forward LOW→HIGH, switches-only span); spanFeedbackSource.

**Machine-wide:** releaseMechanism; `currentThreshold[4]` (raw counts, pushed to the aux MCU at boot and on change);
spanPreferredFeedback; hasFeederIr; hasReleaseIr; ballReleaseCountSource; defaultCommsMode; deviceId;
autoScoringEnabled; ballReleaseMs; feederDuty; **wheelDriver** (0 BLDC/VESC, 1 PMDC — read once at boot).
Per slot also: **motorInvert** (defaults false on both products — see §5).

**Build-time defaults differ by product** (§5a): `deviceId` starts at 1 on Entertainment and 2 on Professional, and
`wheelDriver` at PMDC and BLDC respectively. The id is seeded into `machine_id` on first boot only, so a unit that
already has one keeps it — use `SET_DEVICE_ID` (0x0D) to change it.

> The over-current **debounce is no longer stored or configurable** — it is a fixed constant in the aux MCU
> firmware. (Removed from the config blob; see `SET`/`GET_CURRENT_THRESHOLDS`.)

**`CONFIG_VERSION` = 2** (machine blob) and **`SCORING_CONFIG_VERSION` = 1** (scoring blob). Both were reset with
firmware 1.0 so everything starts from there; v2 added `wheelDriver`. The board revision is **not** stored here: it
is the compile-time `CONFIG_HW_VERSION` macro, read back with `GET_HW_VERSION` (0x1E), so there is nothing to
commission and a factory reset cannot lose it. A blob written by older firmware fails the
version (or size) check on load, so the controller falls back to defaults and saves them — i.e. after flashing a
version that changed the blob, each device **resets to default config once** and the operator should re-apply and
`SAVE_CONFIG` their settings. The device id (`machine_id`) and ball count (`machine_life`) are never affected.

**Limit rule:** a fitted switch is the end; with no switch, the manually-saved feedback value is the end. Limits
persist and are re-learned only on an explicit auto-cal or manual-save.

---

## 10. Interfacing checklist

1. Open the link (USB CDC or BLE `0x0180`/`0xDEAD`) and send `PING` (0x01); expect STATUS 0x00.
2. Poll `GET_FW_VERSION` (0x02) and `GET_STATE` (0x04); send a frame at least every 5000 ms (≈ every 500 ms) to hold the link.
3. Drive the machine with `SET_STATE` into TEST or RUNNING as appropriate (note the per-state gating in §4).
4. Listen for events (§6) at all times — they are unsolicited and share the link with responses.
5. Persist any config change with `SAVE_CONFIG` (0x08).
6. Before any OTA, read `GET_HW_VERSION` (0x1E) and send only the image whose major version matches.
