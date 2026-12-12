# Status and roadmap

As of December 2026.

The December refactor (`Motors`, `MotorController`, `SpiLink`, the debug flags) compiles and passes the host tests, but
**hasn't run on a board yet**. First check: `cargo hil`, whose `board` suite tests the new `Motors`, then a move and a Stop
on the robot.

## Works and was tested on the board (before the refactor)

- SPI link to the Brain: 16-byte frames, CRC, every status code, flags, handshake, 500 ms silence stop.
- OTOS driver: init, IMU calibration, pose reads (checked against the sensor firmware's register map).
- Motor PWM output, panic motor stop, warm restart after a panic.
- Servo PWM output, battery monitor.

## Written, not run on the board yet

- **Motor control law**: PID per axis plus projection onto the 3 omni wheels (see [[Motion Control|Motion-Control]]).
  Its tests run on the PC (`tests/host/`), and the [[Simulator]] runs it against a motor model.

- **OTOS self-test and status check** at cold boot, and the 5 ms timeout on every OTOS I2C call.

- **`DEBUG_MOTION_COMMANDS`**: the pose sequence for tuning the control loop without a Brain.

- **SetPose** (`0x08`): writing the start pose into the OTOS. Its HIL tests (decoding, `encode_pose` round trip, a
  write read back from the sensor) compile but haven't run on the board.

## Stub or missing

- **Match start**: the boot button only logs presses.
- **UART0**: wired on the board, not claimed in code.

## Needs calibration on the real robot

The steps, in order, are on [[Bench Bring-up|Bench-Bring-up]].

- Control law: `wheel_distance` (center to wheel, 80 mm for now) and `max_wheel_speed` (1822 mm/s, computed), motor order and spin sign in
  `WHEEL_ANGLES`, then the gains `kp` / `ki` / `kd` and `integral_limit` in `ControlParams::DEFAULT`. Measure the
  motors (max speed, time constant, deadband) to make the [[Simulator]] match the robot.
- OTOS linear and angular scale (registers `0x04` / `0x05`), and the mounting offset if the sensor isn't centered.
- Servo pulse range per servo model (`PULSE_MIN_US` / `PULSE_MAX_US`, currently 500-2500 µs).
- Battery reading against a multimeter (divider tolerance).

## Needs a Brain (or a USB-SPI adapter) on the bench

The Brain side of the link: [ControlLink](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Brain/wiki/ControlLink).

- **Frame alignment after a short frame**: if the Brain sends fewer than 16 bytes (reset mid-frame, glitch), it's
  unknown whether the next frames stay aligned. Test: send a 15-byte frame, then normal ones, and check they decode.
- **Poll vs edge**: BrainComm checks the SPI transfer every 100 µs, because the esp-hal slave driver has no async API.
  Waiting on the CS rising edge would free some core-0 time.
- **Stale pose in replies**: a reply is built when the transfer is armed. If the Brain waits a long time before
  clocking it, the pose in it is that old.
