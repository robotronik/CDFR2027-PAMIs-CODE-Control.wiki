# Status and roadmap

As of November 2026.

## Works and is tested on the board

- SPI link to the Brain: 16-byte frames, CRC, every status code, flags, handshake, 500 ms silence stop.
- OTOS driver: init, IMU calibration, pose reads (checked against the sensor firmware's register map).
- Motor PWM output, panic motor stop, warm restart after a panic.
- Servo PWM output, battery monitor.

## Stub or missing

- **Motor control law**: `calculate_motor_commands` returns zeros, so the robot doesn't move yet. It needs the wheel
  geometry (wheel radius, angle of each wheel and its distance from the center) and then gain tuning.
- **Match start**: the boot button only logs presses.
- **UART0**: the pins are reserved but nothing uses them.

## Needs calibration on the real robot

- OTOS linear and angular scale (registers `0x04` / `0x05`), and the mounting offset if the sensor isn't centered.
- Servo pulse range per servo model (`PULSE_MIN_US` / `PULSE_MAX_US`, currently 500-2500 µs).
- Battery reading against a multimeter (divider tolerance).

## Needs a Brain (or a USB-SPI adapter) on the bench

- **Frame alignment after a short frame**: if the Brain sends fewer than 16 bytes (reset mid-frame, glitch), it's
  unknown whether the next frames stay aligned. Test: send a 15-byte frame, then normal ones, and check they decode.
- **Poll vs edge**: BrainComm checks the SPI transfer every 100 µs, because the esp-hal slave driver has no async API.
  Waiting on the CS rising edge would free some core-0 time.
- **Stale pose in replies**: a reply is built when the transfer is armed. If the Brain waits a long time before
  clocking it, the pose in it is that old.
