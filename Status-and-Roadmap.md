# Status and roadmap

As of December 2026.

## Tested on the robot (December 2026)

- **Motor control law** with the OTOS, without a Brain: a 90° turn, then 10 laps of a 15 cm square at full power, up to
  0.44 m/s. 2 to 5 mm of overshoot, no shaking while holding.
- **OTOS** self-test, calibration and mounting offset at cold boot: under 0.02°/s of heading drift when the robot stays still.
- **`DEBUG_MOTION_COMMANDS`**.

## Tested on the board before the December refactor

- SPI link to the Brain: 16-byte frames, CRC, every status code, flags, handshake, 500 ms silence stop.
- Panic motor stop, warm restart after a panic.
- Servo PWM output, battery monitor.

Run `cargo hil` to check them again.

## Written, not run on the board yet

- **SetPose** (`0x08`): writing the start pose into the OTOS. Its HIL tests (decoding, `encode_pose` round trip, a
  write read back from the sensor) compile but haven't run on the board.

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
