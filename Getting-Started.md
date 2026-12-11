# Getting started

## Install the toolchain (once)

Upstream Rust doesn't support the ESP32-S3's Xtensa cores, so the toolchain comes from `espup`.

```sh
# rustup from https://rustup.rs first
cargo install espup espflash
espup install                              # writes ~/export-esp.sh
cargo install probe-rs-tools --locked      # only needed for on-board tests
```

Give your user access to the USB serial port, then log out and back in:

```sh
sudo usermod -a -G dialout $USER           # Arch / Fedora: uucp instead of dialout
```

The repo pins the `esp` toolchain in `rust-toolchain.toml`. The build target is `xtensa-esp32s3-none-elf`,
set in `.cargo/config.toml`, so a plain `cargo build` is enough.

## Every new terminal

```sh
source ~/export-esp.sh
```

Without it the build fails at link time because the Xtensa linker isn't found. You can put this in your shell
profile or a direnv `.envrc`.

## Build, flash, monitor

```sh
cargo build                 # debug build
cargo run --release         # flash over USB with espflash, then open the serial monitor
```

`Ctrl+C` leaves the monitor. On boot you should see:

```text
INFO - Board config start (reset reason: Some(...))
INFO - Board config done
```

After that you'll see `OTOS: not responding` warnings every 500 ms if the sensor isn't plugged in. You'll also see
`no valid frame for 500 ms` if no BrainBoard is connected. Both are expected on a bare board.
To turn a component off, see the debug flags in [[Architecture]].

## Logs

The firmware logs with the `log` crate (`info!`, `warn!`, `debug!`), printed over USB serial by `esp-println`.
The filter is the `ESP_LOG` variable in `.cargo/config.toml`, and it's read **at build time**:

```toml
[env]
ESP_LOG = "info,pami_control::motor_control=debug"
```

Rebuild after changing it. At `debug`, BrainComm logs every request and MotorControl logs every command.

## On-board tests

See [[Testing]]. The short version, with the board on USB:

```sh
cargo hil --test math --test protocol --test board --test ota
```
