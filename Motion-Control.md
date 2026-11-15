# Motion control

All of it runs on core 1, in `MotorControlTask` (`src/motor_control/motors.rs`).

## The loop

Every 20 ms:

1. **Take every waiting command** from the `MOTION_COMMANDS` inbox. The last one wins: a `TargetPos` replaces the target,
   and a `Stop` is remembered until the pose is known. The inbox is read before the sensor, so commands keep
   flowing even during an OTOS outage.
2. **Read the OTOS** (12 bytes over I2C). On error, the motors are set to 0 for this tick and the loop skips
   to the next one. Steering on a stale position is worse than pausing for 20 ms. The warning is logged once when reads start
   failing, and once more when they recover.
3. **Resolve a pending Stop**: the target becomes the current pose with zero velocity.
4. **Compute** `target - current` (theta wrapped to take the short way round) and `dt` (capped at 50 ms).
5. **Control law**: `calculate_motor_commands(delta_pos, dt)` returns one signed duty per motor in -1000..=1000.
   **It is a stub that returns zeros for now** (see [[Status and Roadmap|Status-and-Roadmap]]).
6. **Drive** the three H-bridges with `motor_duty()`, and **publish** the pose to `ROBOT_POS` for BrainComm.

## Commands

| Command | Effect |
|---------|--------|
| `TargetPos { x, y, theta }` | Drive to this pose (world frame, mm and rad) |
| `Stop` | **Brake, then hold** the pose the robot was at when the Stop was handled. The robot doesn't coast: once the control law exists, it actively resists being pushed. |

Stop is sent by the Brain (opcode `0x01`) or by BrainComm itself after 500 ms without a valid frame (see [[Safety]]).
At boot a Stop is already pending, so the robot holds the pose of its first OTOS read. After a panic restart that pose
is kept from before the crash, and the robot doesn't drive back to (0, 0, 0).

## Units and frames

- Distances in **mm**, angles in **rad**, speeds in mm/s and rad/s, everything in `f32`.
- **World frame** = the OTOS frame at the last tracking reset (power-on): x forward, y left, theta counter-clockwise,
  in [-pi, pi).
- `delta_pos` is in the world frame. The control law has to rotate it by `-theta` into the robot frame before
  mapping it to the wheels.

## OTOS driver (`src/motor_control/otos.rs`)

Written against the sensor firmware's `Firmware/SFE/Inc/registers.h`.

| Register | Use |
|----------|-----|
| `0x00` product ID | must read `0x5F`. `init()` retries every 500 ms until it does |
| `0x06` IMU calibration | write the sample count (255, about 0.6 s), it counts down to 0 |
| `0x07` reset | `0x01` zeroes the tracked pose |
| `0x20`-`0x2B` | x, y, h, vx, vy, vh as six `i16` LE, read in one burst (the sensor latches a coherent snapshot) |

Scales (i16 full scale): ±10 m, ±180°, ±5 m/s, ±2000°/s. `decode_pose()` turns the 12 raw bytes into a `RobotPos`. `read_pos()` gives up after 5 ms (`Error::Timeout`), because
esp-hal's default I2C config never times out. The I2C calls in `init()` have no timeout.

`init()` on a **cold boot**: wait for the product ID, calibrate the IMU, wait up to 2 s for the countdown, then reset tracking.
The robot must stay still during this. If the IMU never finishes (the sensor's firmware gives up when it gets no IMU data), it logs a warning and
carries on, but the heading may drift.

`init()` **after a panic restart**: wait for the product ID, then return. The OTOS kept tracking on its own, so the
pose is still valid.

Not configured yet: the mounting offset (`0x10`-`0x15`, left at 0 because the sensor is centered) and the linear/angular
scale (`0x04`/`0x05`, left at default). Both need calibration on the real robot.
