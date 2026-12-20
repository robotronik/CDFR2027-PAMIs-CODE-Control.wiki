# Testing

Tests that touch the HAL run **on the board** with [embedded-test](https://github.com/probe-rs/embedded-test)
(`tests/hil/`), and probe-rs collects the results over USB (RTT). QEMU and the Espressif emulator don't handle the
Embassy timers, so there's no emulator option.

The HAL-free maths (`wrap_angle`, `RobotPose` subtraction, `motor_duty`, the control law) runs **on the PC** in
`tests/host/`, a small stable-Rust crate that includes the firmware files with `#[path]`:

```sh
cd tests/host
cargo test
```

## Running

Board on USB, `source ~/export-esp.sh`, then:

```sh
cargo hil                                           # every suite
cargo hil --test math --test protocol --test board --test ota  # everything that doesn't need the OTOS
cargo hil --test protocol                           # one suite
```

`cargo hil` is an alias in `.cargo/config.toml` that swaps the espflash runner for `probe-rs run`.
It stops at the first suite that fails, so without the OTOS plugged in, use the second line.

Every test runs in a fresh boot of the board, so statics (channels) start empty in each test.
The probe-rs reset reads as a software restart (`CoreSw`), so `otos_init_then_read_near_origin` skips the
OTOS reset and can fail if the sensor moved: power-cycle first.

## Suites

| Suite | File | Needs | Covers |
|-------|------|-------|--------|
| host | `tests/host/src/lib.rs` | PC | `wrap_angle`, `RobotPose` subtraction, `motor_duty`, control law (wheel projection, heading, saturation, deadzone, integral clamp, D-term sign), plus recorded outputs that catch any change in rounding |
| math | `tests/hil/math.rs` | board | `servo_duty`, battery hysteresis |
| protocol | `tests/hil/protocol.rs` | board | CRC-8, frame decoding (SetPose included) and every error status, reply encoding and flags, `handle_frame` routing and `QueueFull` |
| board | `tests/hil/board.rs` | board | `Motors` drives a motor pin high at 100 % duty, and the panic motor stop really pulls it low |
| ota | `tests/hil/ota.rs` | board | BEGIN size checks and `QueueFull`, out-of-order DATA, END position and CRC checks, CONFIRM, a non-OTA request cancelling the transfer, trial boot (New, PendingVerify rollback, blank otadata). Writes ota_1 and otadata, then resets otadata so the board keeps booting ota_0 |
| otos | `tests/hil/otos.rs` | board + OTOS | pose decoding (3 tests), `encode_pose` round trip, plus a real init and read at rest and a real pose write read back |

Each test has a one-line comment above it saying what it checks and what result it expects.

## Adding a suite

1. Create `tests/hil/<name>.rs`, starting from an existing suite (`#[embedded_test::tests]` module, `#[init]` that sets up RTT logging).
2. Add it to `Cargo.toml`:
   ```toml
   [[test]]
   name = "<name>"
   path = "tests/hil/<name>.rs"
   harness = false
   ```
3. Tests import from the library crate (`pami_control::...`), which is why the firmware is split into `lib.rs` + `main.rs`.

## Not covered by tests

The 500 ms watchdog (checked by hand over SPI on 2026-12-20), the warm restart (embedded-test can't follow a reboot, so it was checked by hand once on the
serial monitor), the battery mV conversion, and the motor loop itself (the control law maths is tested, the task around it isn't).
For OTA: the reboot after END (a full push, reboot and rollback were checked by hand on 2026-12-20, with an Analog
Discovery 3 as the Brain) and a push from a real Brain (its host tests run against a simulated Control).

## CI

`.github/workflows/rust_ci.yml` runs on every push to `master` and on every PR. There's no board in CI, so the on-board
suites are only **compiled**: `cargo build --release`, `cargo test --no-run`, and
`cargo clippy --lib --bins --tests -- -D warnings`. Any clippy warning fails the build. The host tests do run
(`cd tests/host && cargo test`).
