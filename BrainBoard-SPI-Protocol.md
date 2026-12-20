# BrainBoard <-> PAMI SPI protocol

The BrainBoard is the SPI master (mode 0), the PAMI is the slave. Every transaction exchanges
exactly **16 bytes** in each direction. Multi-byte values are little-endian, floats are IEEE-754
`f32`, distances in **mm**, angles in **rad** (except the servo angle, see below).

## Frame

Poses (in `TargetPose`, `SetPose` and every reply) are in the OTOS frame until the Brain sends `SetPose`: origin
where the PAMI powered on, x forward, y left, theta counter-clockwise. The Brain sends its start pose with `SetPose`
once, at the start signal. From then on every pose is in the **table frame**, the same as the main robot and the
vision mast: origin at the table center, x across the 2000 mm width, y along the 3000 mm length, theta
counter-clockwise from +x.

## Handshake pin

The PAMI drives the handshake pin **high** when it has armed a transfer with a fresh reply frame,
and **low** as soon as that transfer completes. The Brain must only start a transaction while the
pin is high.

Wait for the **rising edge**, don't just read the level: software lowers the pin, up to about 100 µs after
the transfer (longer if Core 0 is busy). A frame sent in that time can be lost or corrupted.

## Silence timeout

If the handshake pin stays high for more than **500 ms** without a valid frame (good magic and CRC) from the Brain,
the PAMI handles it like a `Stop`: it brakes, then holds its position. Frames with a bad magic or CRC do not reset this timer. A Brain with nothing to send should still clock a `Nop` at least every
500 ms.

## Command frame (Brain -> PAMI)

| Byte  | Field  | Notes                                  |
|-------|--------|----------------------------------------|
| 0     | magic  | `0xA5`                                 |
| 1     | opcode | see below                              |
| 2     | seq    | free-running counter chosen by Brain   |
| 3..15 | data   | 12 bytes, layout depends on opcode     |
| 15    | crc    | CRC-8 of bytes 0..15                   |

| Opcode | Name        | Data                                                       |
|--------|-------------|------------------------------------------------------------|
| `0x00` | `Nop`       | ignored (send zeros). Use it to just read the position.    |
| `0x01` | `Stop`      | ignored. Brake, then hold the current position.            |
| `0x02` | `TargetPose` | `x: f32` (3..7), `y: f32` (7..11), `theta: f32` (11..15)   |
| `0x03` | `SetServo`  | `id: u8` (3), `angle_deg: u8` (4, 0..=180), rest ignored   |
| `0x04`..`0x07` | OTA | see [Firmware update (OTA)](#firmware-update-ota)   |
| `0x08` | `SetPose`   | same layout as `TargetPose`. Overwrites the OTOS pose (see [Frame](#frame)), then holds the current position. Non-finite floats give `BadArgument` |

## Reply frame (PAMI -> Brain)

| Byte  | Field  | Notes                                                       |
|-------|--------|-------------------------------------------------------------|
| 0     | magic  | `0xA5`                                                      |
| 1     | status | bits 0-4: result of the **previous** command, bits 5-7: flags (below) |
| 2     | seq    | seq byte of the previous command                            |
| 3..15 | pose   | `x: f32`, `y: f32`, `theta: f32`: latest odometry (mm, rad) |
| 15    | crc    | CRC-8 of bytes 0..15                                        |

SPI is full-duplex and the reply is loaded before the Brain clocks, so the status for command N
arrives in transaction N+1. To get it immediately, follow with a `Nop`. The first reply after
boot has status `Ack` and seq `0`.

![SPI exchange: the reply runs one exchange behind](https://raw.githubusercontent.com/wiki/robotronik/CDFR2027-PAMIs-CODE-Control/images/spi-exchange.svg)

| Status | Name            | Meaning                                         |
|--------|-----------------|-------------------------------------------------|
| `0x00` | `Ack`           | command accepted and queued                     |
| `0x01` | `BadMagic`      | byte 0 was not `0xA5`                           |
| `0x02` | `BadCrc`        | CRC mismatch                                    |
| `0x03` | `UnknownOpcode` | opcode not in the table                         |
| `0x04` | `BadArgument`   | non-finite float, servo id > 3, angle > 180, or a refused OTA step (see below) |
| `0x05` | `QueueFull`     | target task's inbox full, command dropped       |

### Status flags

Mask the flags off (`status & 0x1F`) before reading the status code.

| Bit | Mask   | Flag               | Meaning                                                                 |
|-----|--------|--------------------|-------------------------------------------------------------------------|
| 5   | `0x20` | restarted          | the PAMI rebooted after a crash, an OTA update or a rollback. Set until the first frame with a valid magic and CRC. Resend the current target. |
| 6   | `0x40` | odometry not ready | the OTOS hasn't produced a pose yet, `pose` is 0. Nothing moves, and motion commands get `QueueFull` once 4 are waiting (so does `OtaBegin`). Until then an `Ack` only means queued. |
| 7   | `0x80` | battery low        | battery below 7.0 V (2S LiPo at 3.5 V per cell). Clears above 7.2 V.    |

After a crash the PAMI cuts its motors and reboots (no OTOS calibration, so it is quick). The OTOS keeps tracking
during the reboot, so the position stays valid. The seq in the first reply goes back to 0.

## Firmware update (OTA)

The Brain pushes a new Control image (ESP-IDF app image, size a multiple of 8, at most the 1 MB slot) into the
Control's inactive OTA slot, 8 bytes per frame. All values are little-endian `u32`; the CRC is CRC-32/ISO-HDLC
(zlib's `crc32`) over the whole image.

| Opcode | Name         | Data                                  |
|--------|--------------|---------------------------------------|
| `0x04` | `OtaBegin`   | `size` (3..7)                         |
| `0x05` | `OtaData`    | `offset` (3..7), 8 image bytes (7..15) |
| `0x06` | `OtaEnd`     | `crc` (3..7)                          |
| `0x07` | `OtaConfirm` | `crc` (3..7), `size` (7..11)          |

The Control echoes any seq. The Brain uses fixed ones so it knows what a reply answers: `0x01` for Begin and
Data, `0xE0` for End, `0xC0` for Confirm.

**OTA reply.** From an accepted `OtaBegin` until the Control reboots, replies carry the transfer instead of
the pose: `position: u32` (3..7, the next offset the Control expects), `size: u32` (7..11), bytes 11..15 zero.
Any non-OTA command ends the transfer and pose replies come back.

| Step | Control does | Status |
|------|--------------|--------|
| `OtaBegin` | sends `Stop` to the motors, opens a transfer at position 0 (restarts one already open) | `Ack`; `BadArgument` if size is 0, not a multiple of 8 or too big; `QueueFull` if the Stop didn't fit |
| `OtaData` | writes the 8 bytes if `offset` is the expected position, erasing each 4 KB sector first; ignores any other offset (resend from `position`) | `Ack`; `BadArgument` with no open transfer |
| `OtaEnd` | checks position = size and the CRC, selects the new slot, **reboots right after the exchange that carries this Ack** | `Ack`; `BadArgument` on a missing chunk or CRC mismatch |
| `OtaConfirm` | checks the CRC of the running image, marks it valid | `Ack` if it runs that image; `BadArgument` if not (e.g. rolled back) |

**Trial boot.** The new image gets one boot. If the Control reboots again before an `OtaConfirm` matching its
image, it rolls back to the previous slot. A flash error during any step answers `BadArgument`.

![OTA push sequence with trial boot and confirmation](https://raw.githubusercontent.com/wiki/robotronik/CDFR2027-PAMIs-CODE-Control/images/ota-push.svg)

The Brain side is `pushImage` in the BrainBoard repo (`components/controlLink/src/otaPush.cpp`). How the Brain drives
this link is on its [ControlLink page](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Brain/wiki/ControlLink).
