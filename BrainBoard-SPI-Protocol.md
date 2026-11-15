# BrainBoard <-> PAMI SPI protocol

The BrainBoard is the SPI master (mode 0), the PAMI is the slave. Every transaction exchanges
exactly **16 bytes** in each direction. Multi-byte values are little-endian, floats are IEEE-754
`f32`, distances in **mm**, angles in **rad** (except the servo angle, see below).

## Handshake pin

The PAMI drives the handshake pin **high** when it has armed a transfer with a fresh reply frame,
and **low** as soon as that transfer completes. The Brain must only start a transaction while the
pin is high.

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
| `0x02` | `TargetPos` | `x: f32` (3..7), `y: f32` (7..11), `theta: f32` (11..15)   |
| `0x03` | `SetServo`  | `id: u8` (3), `angle_deg: u8` (4, 0..=180), rest ignored   |

## Reply frame (PAMI -> Brain)

| Byte  | Field  | Notes                                                       |
|-------|--------|-------------------------------------------------------------|
| 0     | magic  | `0xA5`                                                      |
| 1     | status | bits 0-4: result of the **previous** command, bits 5-7: flags (below) |
| 2     | seq    | seq byte of the previous command                            |
| 3..15 | pos    | `x: f32`, `y: f32`, `theta: f32`: latest odometry (mm, rad) |
| 15    | crc    | CRC-8 of bytes 0..15                                        |

SPI is full-duplex and the reply is loaded before the Brain clocks, so the status for command N
arrives in transaction N+1. To get it immediately, follow with a `Nop`. The first reply after
boot has status `Ack` and seq `0`.

| Status | Name            | Meaning                                         |
|--------|-----------------|-------------------------------------------------|
| `0x00` | `Ack`           | command accepted and queued                     |
| `0x01` | `BadMagic`      | byte 0 was not `0xA5`                           |
| `0x02` | `BadCrc`        | CRC mismatch                                    |
| `0x03` | `UnknownOpcode` | opcode not in the table                         |
| `0x04` | `BadArgument`   | non-finite float, servo id > 3, or angle > 180  |
| `0x05` | `QueueFull`     | target task's inbox full, command dropped       |

### Status flags

Mask the flags off (`status & 0x1F`) before reading the status code.

| Bit | Mask   | Flag               | Meaning                                                                 |
|-----|--------|--------------------|-------------------------------------------------------------------------|
| 5   | `0x20` | restarted          | the PAMI rebooted after a crash. Set until the first frame with a valid magic and CRC. Resend the current target. |
| 6   | `0x40` | odometry not ready | the OTOS hasn't produced a position yet, `pos` is 0. Nothing moves, and motion commands get `QueueFull` once 4 are waiting. |
| 7   | `0x80` | battery low        | battery below 7.0 V (2S LiPo at 3.5 V per cell). Clears above 7.2 V.    |

After a crash the PAMI cuts its motors and reboots (no OTOS calibration, so it is quick). The OTOS keeps tracking
during the reboot, so the position stays valid. The seq in the first reply goes back to 0.
