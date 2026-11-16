# Servos, battery and IO

All on core 0.

## ServoControl (`src/servo_control/servos.rs`)

- 4 servos on the LEDC peripheral, low-speed timer 0, 50 Hz, 14-bit duty.
- `ServoCommand::SetAngle { id: u8, angle_deg: u8 }`: `id` 0..=3, angle 0..=180°. The Brain sends it with opcode `0x03`,
  and the decoder already rejects bad ids and angles.
- `servo_duty(angle)` maps 0-180° linearly to a **500-2500 µs** pulse (409-2048 counts) and clamps above 180°.
  This is a generic range: calibrate it for the servo model you mount (`PULSE_MIN_US` / `PULSE_MAX_US`).
- No pulse until the first command, so a servo doesn't jump at boot.

## Battery (`src/utility/battery.rs`)

- Every second: average 16 calibrated ADC readings, multiply by 4 (divider), and get the battery in mV.
- 2S LiPo thresholds with hysteresis, so motor current sag doesn't make the flag flicker:
  low below **7000 mV** (3.5 V per cell), cleared again at **7200 mV**.
- The flag goes to BrainComm through the `BATTERY_LOW` watch and shows up as bit 7 of every reply's status byte.
  The PAMI doesn't act on it by itself: the Brain decides.
- On USB power with no battery, it reads about 1.6 V and reports low. That's expected.

## LED and button

- `LedTask`: the status LED (GPIO16) toggles every 500 ms. If it stops blinking, core 0 is stuck.
- `ButtonTask`: logs each press of the boot button (GPIO0) once: 50 ms debounce on press, then it waits for release plus 50 ms. It does nothing else for now. It's meant to become the match start
  or a mode switch.
