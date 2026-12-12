# Architecture

## Two cores, six tasks

The ESP32-S3 has two cores, and each one runs its own Embassy executor.

| Core | Task | Job | Rate |
|------|------|-----|------|
| 1 | `MotorControlTask` | Reads the OTOS, runs the control law, drives the 3 motors | 100 Hz (10 ms tick) |
| 0 | `BrainCommTask` | SPI slave to the BrainBoard, routes requests, sends replies | one frame per Brain transaction |
| 0 | `ServoControlTask` | Sets the 4 servo PWM outputs | on command |
| 0 | `BatteryTask` | Measures the battery, publishes a low flag | 1 Hz |
| 0 | `LedTask` | Heartbeat LED | toggles every 500 ms |
| 0 | `ButtonTask` | Logs boot-button presses (match start later) | on press |

Core 1 is kept for the motor loop alone, so SPI traffic or logging can't make the control loop late.
It has its own 8 KB stack (`STACK_CORE_1` in `main.rs`).

## Tasks own their hardware

Every task gets its pins and peripherals moved in when it's spawned. Nothing else can touch them, which
the borrow checker enforces. There are no global mutable variables. Tasks talk only through
`embassy_sync` channels, which are declared as statics in `main.rs` and passed in as endpoints:

```mermaid
flowchart LR
    subgraph core0 ["Core 0"]
        brain_comm[BrainComm]
        battery[Battery]
        servo[ServoControl]
        debug["DebugMotionCommands<br/>(only with DEBUG_MOTION_COMMANDS)"]
    end
    subgraph core1 ["Core 1"]
        motor[MotorControl]
    end
    brain_comm -->|"MOTION_COMMANDS<br/>Channel, 4"| motor
    debug -.->|MOTION_COMMANDS| motor
    motor -->|"ROBOT_POSE<br/>Watch, latest pose"| brain_comm
    battery -->|"BATTERY_LOW<br/>Watch, bool"| brain_comm
    brain_comm -->|"SERVO_COMMANDS<br/>Channel, 4"| servo
```

- A **Channel** is a queue: every command is delivered once, in order. It has a fixed depth (4). If it's full,
  BrainComm drops the command and replies `QueueFull`.
- A **Watch** holds only the latest value. BrainComm reads the newest pose or battery flag without waiting,
  and an empty Watch means "no value yet". The "odometry not ready" flag in the SPI reply comes from that.
- Anything that crosses cores uses `CriticalSectionRawMutex`.

Each task module defines its own inbox: the command enum, a depth constant, and the `Channel`/`Sender`/`Receiver`
type aliases (`motor_control/motor_commands.rs`, `servo_control/servo_commands.rs`).

## Boot sequence (`src/main.rs`)

1. Start the logger, then `Board::init()`: clocks at max, the Embassy time driver on TIMG0, every pin set to a
   safe level (motor and servo pins low).
2. `trial_boot()`: an OTA image that was booted once and never confirmed is rolled back, and the chip restarts.
3. Start core 1. The OTOS driver is created **inside** the core-1 closure, because async esp-hal drivers bind their
   interrupt to the core that creates them. MotorControl is then spawned there.
4. Spawn the core-0 tasks: LED, button, battery, servos, BrainComm.
5. MotorControl runs the OTOS IMU self-test, logs any error flags from its status register, calibrates the IMU
   (about 0.6 s, robot must stay still), zeroes the pose, then starts its 10 ms loop.
   Until its first OTOS read, BrainComm flags "odometry not ready".

After a panic or an OTA update the chip restarts itself and step 5 skips the self-test and calibration, so the pose survives (see [[Safety]]).

## Debug flags (`src/debug.rs`)

For bench tests, each component can be turned off by setting its flag to `false`. The firmware logs a warning at
boot when one is off. **Never commit one set to `false`.**

| Flag | When `false` |
|------|--------------|
| `DEBUG_ENABLE_BRAIN_COMM` | No SPI link to the Brain, so no OTA either: reflash over USB |
| `DEBUG_ENABLE_MOTOR_CONTROL` | Core 1 doesn't start: no OTOS, no motors. Nothing empties the motion inbox, so after 4 commands the Brain gets `QueueFull`, including for `OtaBegin` |
| `DEBUG_ENABLE_MOTORS` | The wheels roll freely but the OTOS is still read: push the robot by hand to check its pose |
| `DEBUG_ENABLE_SERVOS` | The servos ignore commands |
| `DEBUG_ENABLE_BATTERY` | Low battery is never reported |

`DEBUG_MOTION_COMMANDS` works the other way round: it is committed `false`. Set to `true`, it starts a task that
sends a hard-coded list of `TargetPose`s to MotorControl, one per `SEND_DELAY_MS`, to tune the control loop without a
Brain. Turn `DEBUG_ENABLE_BRAIN_COMM` off with it: with no Brain connected, BrainComm sends a `Stop` after 500 ms that
cancels the first pose. Poses are relative to where the robot booted, since nobody sends `SetPose`.

The OTOS alone has no flag, because the control loop can't drive without a pose. The [Brain](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Brain/wiki/Architecture) has flags like these in its `main.cpp`.

## Request path, end to end

1. BrainComm arms a 16-byte SPI DMA transfer with its reply and raises the handshake pin.
2. The Brain clocks 16 bytes. The PAMI receives the command and sends the reply at the same time.
3. `handle_frame()` checks the frame (magic, CRC, opcode, arguments), then `try_send`s it to the owning task.
4. The status (`Ack`, `QueueFull`, or the decode error) goes into the **next** reply. SPI is full-duplex, so
   the current reply was already loaded before the command arrived.
5. MotorControl takes every waiting command at its next tick (the last one wins), and ServoControl applies its
   command right away.

## Source layout

Modules use the `foo.rs` + `foo/` layout: the root file declares private submodules and re-exports the public API.

```
src/
├── main.rs            entry point: statics, core 1 start, task spawns, panic handler
├── lib.rs             makes the modules importable from tests/
├── board.rs           pin map and peripheral ownership (the single source of truth)
├── debug.rs           flags that turn components off
├── brain_comm/        communication.rs (task, SPI link, handle_frame) + protocol.rs (wire format, pure) + ota.rs (image push, trial boot)
├── motor_control/     motor_control_task.rs (task) + motors.rs (PWM) + control_law.rs (PID, pure) + otos.rs (driver) + motor_commands.rs + robot_state.rs (RobotPose, RobotVel, wrap_angle)
├── servo_control/     servos.rs (task, LEDC) + servo_commands.rs
└── utility/           battery.rs, button.rs, led.rs
tests/hil/             on-board test suites, one file per suite
tests/host/            HAL-free maths tests, run on the PC
sim/                   control-law simulator (see [[Simulator]])
```

The maths and the protocol (angle wrapping, CRC, frame decoding, duty computation, OTOS decoding, battery
hysteresis) are kept free of HAL types. The motor maths is tested on the PC in `tests/host/`.
