# Safety

The rule of thumb: when something goes wrong, the motors stop or hold position, and the Brain gets told.

| Failure | What the PAMI does | What the Brain sees |
|---------|--------------------|---------------------|
| No valid frame for 500 ms | Sends itself a `Stop` (brake, then hold) | Nothing: it isn't talking. When it comes back, frames are handled normally |
| SPI cable unplugged | CS pull-up keeps the bus idle, then the 500 ms timeout above | Same |
| Corrupted frame | Rejected, nothing queued. Bad magic/CRC doesn't reset the 500 ms timeout | `BadMagic` / `BadCrc` / `UnknownOpcode` / `BadArgument` in the next reply |
| Inbox full | Command dropped | `QueueFull` |
| OTOS read fails or takes over 5 ms | Motors brake for that tick, retried every 10 ms, one log line | "odometry not ready" flag until a read succeeds |
| OTOS absent at boot | Waits for it, retrying every 500 ms | "odometry not ready" flag, pose 0 |
| Battery below 7.0 V | Logs a warning only | "battery low" flag |
| Panic (firmware crash) | Motors off, reboot, pose kept | Handshake stops, then "restarted" flag |

## Brain silence watchdog

In `brain_comm/communication.rs`, the run loop remembers when the last valid frame (good magic and CRC) arrived. While a
transfer is armed, `wait_for_brain()` checks it: past `BRAIN_TIMEOUT` (500 ms), BrainComm puts a `MotionCommand::Stop` in the
motion inbox, once per transfer. A noisy bus that only delivers bad frames resends Stop on each one, which is harmless. If the inbox is full, it retries every poll until the
Stop gets in. A Brain with nothing to say should send a `Nop` at least every 500 ms.

## Panic: stop, restart

A panic is a Rust crash: an `unwrap` on an error, an out-of-bounds index, an explicit `panic!`. The handler in
`main.rs` does this:

1. **`Board::stop_motors_after_panic()`**: takes GPIO4-9 back from MCPWM and drives them low, so the H-bridges coast.
   The other core may still be running the motor loop, but it only writes MCPWM registers, which no longer reach
   the pins. This is checked on the board by `tests/hil/board.rs`.
2. **Log the panic message** over serial.
3. **`software_reset()`**: a warm restart of both cores.

On the next boot, `Board::was_restarted_by_software()` (reset reason = `CoreSw`) changes two things:

- `Otos::init()` skips the IMU calibration and the tracking reset. The OTOS kept tracking during the reboot, so
  the pose stays valid and there's no 0.6 s calibration wait.
- BrainComm sets the **restarted** flag (`0x20`) in every reply until the first valid frame from the Brain. The Brain
  should then resend its current target. The reply seq also drops back to 0.

Limits:
- Every `software_reset()` is treated like a panic restart: the OTOS pose is kept and the restarted flag is set. Besides
  the panic handler, OTA calls it after `OtaEnd` and after a rollback.
- There's no reboot-loop counter. A panic on every boot keeps rebooting with the motors off, which is safe but
  useless. The Brain sees the restarted flag every time.
- A probe-rs reset also reads as `CoreSw`, so it counts as a panic restart and the OTOS pose is kept.
  Power-cycle the board for a clean boot.
- A hardware reset (watchdog, brown-out) is a cold boot: the OTOS is recalibrated and the pose is zeroed.
- The OTOS keeping its pose across a restart hasn't been checked with the sensor plugged in yet.
