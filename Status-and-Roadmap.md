# Status and roadmap

As of December 2026.

## Tested on the robot (December 2026)

- **Motor control law** with the OTOS, without a Brain: a 90° turn, then 10 laps of a 15 cm square at full power, up to
  0.44 m/s. 2 to 5 mm of overshoot, no shaking while holding.
- **OTOS** self-test, calibration and mounting offset at cold boot: under 0.02°/s of heading drift when the robot stays still.
- **`DEBUG_MOTION_COMMANDS`**.

## Tested over SPI (2026-12-20)

Control board alone (no OTOS, motors, servos or battery), with an Analog Discovery 3 playing the Brain at 1 MHz.

On the real firmware:

- Every opcode and status code, CRC, seq, handshake, and the 500 ms silence stop.
- OTA: two full pushes (58,560 frames, no errors), reboot, `OtaConfirm`, and rollback when it isn't confirmed.

On a temporary build with a **simulated** OTOS, because the real firmware doesn't act on motion commands without one:

- `TargetPose`, `Stop` and `SetPose` set the right target, and the motor pins get the commanded duty.
- `SetServo` gives the right pulse on the right pin.

`cargo hil` passes too, except the two OTOS tests that need the sensor.

## Tested on the board before the December refactor

- SPI link to the Brain, warm restart after a panic, battery monitor.

## Still to run on the hardware

- **SetPose** (`0x08`) with a real OTOS: the write read back from the sensor (`cargo hil --test otos`).
- **The current firmware with the real Brain board**: the 2026-12-20 tests used the Analog Discovery instead.

## Stub or missing

- **Match start**: the boot button only logs presses.
- **UART0**: wired on the board, not claimed in code.

## Needs calibration on the real robot

The steps, in order, are on [[Bench Bring-up|Bench-Bring-up]].

- Control law: moves over 15 cm, where `max_wheel_speed` (1085 mm/s, computed) and `braking` matter. Measure the
  robot (top speed, breakaway duty, winding resistance, mass) to make the [[Simulator]] match it.
- OTOS linear and angular scale (registers `0x04` / `0x05`), against a ruler.
- Servo pulse range per servo model (`PULSE_MIN_US` / `PULSE_MAX_US`, currently 500-2500 µs).
- Battery reading: it shows about 10 V on a 2S pack, so the low-battery warning comes too late. Compare it with a multimeter.

## Needs a Brain (or a USB-SPI adapter) on the bench

The Brain side of the link: [ControlLink](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Brain/wiki/ControlLink).

- **Frame alignment after a short frame**: if the Brain sends fewer than 16 bytes (reset mid-frame, glitch), it's
  unknown whether the next frames stay aligned. Test: send a 15-byte frame, then normal ones, and check they decode.
- **Poll vs edge**: BrainComm checks the SPI transfer every 100 µs, because the esp-hal slave driver has no async API.
  Waiting on the CS rising edge would free some core-0 time.
- **Stale pose in replies**: a reply is built when the transfer is armed. If the Brain waits a long time before
  clocking it, the pose in it is that old.
