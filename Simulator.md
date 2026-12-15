# Simulator

`sim/` is a desktop app for tuning the control law without the robot. It runs the **real** firmware control law
(`src/motor_control/control_law.rs` and `robot_state.rs`, included with `#[path]`, never copied) against a model of
the motors, wheels and OTOS, and shows the result in a window.

```sh
cd sim
cargo run --release
```

It builds with stable Rust for the PC (pinned in `sim/rust-toolchain.toml`), so no `export-esp.sh` and no board.

## The window

- **Left**: sliders for the gains (Kp, Ki, Kd, integral limit, wheel distance, max wheel speed), the robot (battery, motor
  speed at 6 V, winding resistance, breakaway duty, backlash, mass, grip, wheel distance) and the run (start and target pose, θ in degrees, duration). Any change re-runs the whole simulation
  (about 10 ms for a 5 s run). *Reset to defaults* restores the values below. Under the sliders, a
  **Performance** table grades each axis (x, y, θ) in green, yellow or red.
- **Centre**: top view of the run. It shows the robot, its trail, the target, an arrow per wheel for its command
  (red when saturated) and the robot's velocity arrow. Underneath are play/pause, speed (0.25x to 2x) and a time
  scrubber.
- **Right**: x/y error, θ error and the three wheel commands over time, with a cursor at the replay time.

## The sweep

```sh
cargo run --release -- sweep
```

Scores 420 gain sets on 20 robots that vary around the default one, then the best 8 and the current gains (`*`) on 100
other robots. It takes about a minute on 24 threads. Lower cost is better: settling time, plus penalties for overshoot, a wrong final
pose and chatter while holding. Costs that differ by a few percent are a tie: the estimates aren't that good.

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

## Robot model

One model for the window and the sweep, stepped once per 20 kHz PWM period (50 µs). The control law runs every 10 ms, like on
the board.

- **Motors**: winding current under drive/brake PWM, back-EMF, the DRV8871 current limit, gear friction (a stopped wheel needs
  the *breakaway duty* to start) and backlash.
- **Wheels and robot**: mass, inertia, and wheels that slip past their grip.
- **OTOS**: the sensor's own Kalman filter, its noise and register resolution. The control law steers on this pose, and
  the metrics and error plots use it too. The top view shows the true pose.

Not modelled: battery sag, OTOS scale errors, an uneven table.

The defaults are in `Robot::default()` (`sim/src/plant.rs`). Battery voltage, motor speed, wheel diameter and wheel distance are
known, the rest are **estimates** until measured on the robot. Once you measure one, put it there and shrink its spread in
`varied_robots` (`sim/src/sweep.rs`), then run the sweep again. The firmware's gains were tuned here, so they are only as good as
those estimates.

## Code

| File | Contents |
|------|----------|
| `sim/src/main.rs` | `SimConfig` and its defaults, `simulate`, metric grading |
| `sim/src/plant.rs` | `Robot` and its defaults, motor, wheel and robot physics |
| `sim/src/otos.rs` | OTOS filter, noise and register resolution |
| `sim/src/sweep.rs` | gain sweep: candidate gains, test moves, spread of each estimate |
| `sim/src/metrics.rs` | step-response metrics (unit tested, `cd sim && cargo test`) |
| `sim/src/gui.rs` | the egui window |

The simulator isn't built in CI.
