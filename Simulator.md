# Simulator

`sim/` is a desktop app for tuning the control law without the robot. It runs the **real** firmware control law
(`src/motor_control/control_law.rs` and `robot_state.rs`, included with `#[path]`, never copied) against a model of
the motors, and shows the result in a window.

```sh
cd sim
cargo run --release
```

It builds with stable Rust for the PC (pinned in `sim/rust-toolchain.toml`), so no `export-esp.sh` and no board.

## The window

- **Left**: sliders for the gains (Kp, Ki, Kd, integral limit, wheel distance), the motor model (max speed, tau,
  deadband) and the run (start and target pose, θ in degrees, duration). Any change re-runs the whole simulation
  (a 5 s run takes well under 1 ms). *Reset to defaults* restores the values below. Under the sliders, a
  **Performance** table grades each axis (x, y, θ) in green, yellow or red.
- **Centre**: top view of the run. It shows the robot, its trail, the target, an arrow per wheel for its command
  (red when saturated) and the robot's velocity arrow. Underneath are play/pause, speed (0.25x to 2x) and a time
  scrubber.
- **Right**: x/y error, θ error and the three wheel commands over time, with a cursor at the replay time.

## Metrics

| Metric | Meaning |
|--------|---------|
| rise | 10 % to 90 % of the step |
| settle | time after which the error stays inside the band: 2 % of the step, at least 2 mm / 1° |
| overshoot | how far past the target it went, in % of the step |
| ss error | mean absolute error over the last 0.5 s |
| osc | number of times the error changes sign |
| saturated | % of control ticks where a wheel is at full duty |

An axis is **SETTLED** if it settles, **SLOW/OVERSHOOT** if it settles after more than 2 s or overshoots by more
than 20 %, and **NOT SETTLED** otherwise. The thresholds are consts at the top of `sim/src/main.rs`.

## Motor model

Each wheel's speed follows its duty with a first-order lag:

- **max speed**: wheel surface speed at full duty. The default is 1822 mm/s (JGA25-370 at 600 rpm, 58 mm omni wheels).
- **tau**: motor time constant, 0.3 s by default.
- **deadband**: duty fraction under which the motor doesn't turn, 8 % by default.

The robot's motion comes from the wheel speeds through the inverse of the firmware's wheel projection. The model is
stepped every 1 ms and the control law runs every 20 ms, like on the board. There's no wheel slip, no battery sag and
no OTOS noise. Max speed, tau and deadband are estimates until they're measured on the robot.

## What it shows so far

With the placeholder gains the robot never settles. The 8 % deadband needs a command of 80, so `kp * error` stalls
under 80 mm of error, and with `wheel_distance` at 1 mm the heading is barely controlled. Setting the wheel distance
to about 80 mm makes θ settle.

## Code

| File | Contents |
|------|----------|
| `sim/src/main.rs` | `SimConfig` and its defaults, `simulate`, metric grading |
| `sim/src/plant.rs` | motor and kinematics model |
| `sim/src/metrics.rs` | step-response metrics (unit tested, `cd sim && cargo test`) |
| `sim/src/gui.rs` | the egui window |

The simulator isn't built in CI.
