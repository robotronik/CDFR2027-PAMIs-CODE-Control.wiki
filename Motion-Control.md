# Motion control

All of it runs on core 1, in `MotorControlTask` (`src/motor_control/motors.rs`).

## The loop

Every 20 ms:

1. **Take every waiting command** from the `MOTION_COMMANDS` inbox. The last one wins: a `TargetPose` replaces the target,
   and a `Stop` is remembered until the pose is known. The inbox is read before the sensor, so commands keep
   flowing even during an OTOS outage.
2. **Read the OTOS** (12 bytes over I2C). On error, the motors brake (both H-bridge inputs high) for this tick and the loop skips
   to the next one. Steering on a stale position is worse than pausing for 20 ms. The warning is logged once when reads start
   failing, and once more when they recover.
3. **Resolve a pending Stop**: the target becomes the current pose.
4. **Compute** `target - current` (theta wrapped to take the short way round) and `dt` (capped at 50 ms).
5. **Control law**: `ControlLoop::calculate_motor_commands(error, velocity, heading, dt)` returns one signed duty per
   motor in -1000..=1000 (see [Control law](#control-law) below).
6. **Drive** the three H-bridges with `motor_duty()`, and **publish** the pose to `ROBOT_POSE` for BrainComm.

## Commands

| Command | Effect |
|---------|--------|
| `TargetPose { x, y, theta }` | Drive to this pose (world frame, mm and rad) |
| `SetPose { x, y, theta }` | Write this pose into the OTOS (registers `0x20`-`0x25`), then hold where the robot is in the new frame. A `TargetPose` taken in the same tick still wins. If the write fails, the motors brake and it is retried next tick |
| `Stop` | **Brake, then hold** the pose the robot was at when the Stop was handled. The robot doesn't coast: the control loop actively resists being pushed. |

Stop is sent by the Brain (opcode `0x01`) or by BrainComm itself after 500 ms without a valid frame (see [[Safety]]).
At boot a Stop is already pending, so the robot holds the pose of its first OTOS read. After a panic restart that pose
is kept from before the crash, and the robot doesn't drive back to (0, 0, 0).

## Units and frames

- Distances in **mm**, angles in **rad**, speeds in mm/s and rad/s, everything in `f32`.
- **World frame** = the OTOS frame at the last tracking reset (power-on): x forward, y left, theta counter-clockwise,
  in [-pi, pi). Once the Brain's `SetPose` has written the start pose, it is the **table frame** (see the
  [[SPI protocol|BrainBoard-SPI-Protocol]]).
- `RobotPose` is a pose only (x, y, theta). The OTOS velocity comes separately as `RobotVel` (vx, vy, omega), also in
  the world frame. The pose error is in the world frame too; the control law uses the heading to find which way each
  wheel faces.

## Control law

`ControlLoop` (`src/motor_control/control_law.rs`, HAL-free) holds the PID state (the integral of the error) and its
`ControlParams` (gains, integral limit, wheel distance). Try values in the [[Simulator]] first.

1. **One PID per world axis** (x, y, theta). Theta is multiplied by `wheel_distance` so it is in mm of wheel travel,
   like x and y, and one set of gains fits all three axes.
   - P: the pose error `target - current`.
   - I: the error summed over time, clamped to ±`integral_limit` (anti-windup). It is reset on every new target and on Stop.
   - D: `-velocity` from the OTOS. Targets don't move, so the error changes at minus the robot's speed. Using the sensor
     velocity means there is no jump when a new target arrives.
2. **Project onto the wheels.** Wheel i sits at `WHEEL_ANGLES[i]` (0°, 120°, 240°) in the robot frame and pushes along
   the tangent. With `a = WHEEL_ANGLES[i] + heading`:
   `wheel_i = -sin(a) * x_command + cos(a) * y_command + rotation_command`.
3. **Saturate together.** If one wheel would exceed 1000, all three are scaled by the same factor, so the robot keeps
   its direction and just goes slower. Then each is rounded to an `i16`.

| Constant | Value | Status |
|----------|-------|--------|
| `kp`, `ki`, `kd` (`ControlParams::DEFAULT`) | 1.0, 0.1, 0.1 (duty per mm, per mm.s, per mm/s) | placeholders, tune on the robot |
| `integral_limit` | 100 mm.s | placeholder |
| `wheel_distance` | 1.0 mm | placeholder, measure center to wheel contact. With 1 mm the robot barely turns |
| `WHEEL_ANGLES` | 0, 2π/3, 4π/3 | check motor order and spin sign on the robot |

## OTOS driver (`src/motor_control/otos.rs`)

Written against the sensor firmware's `Firmware/SFE/Inc/registers.h`.

| Register | Use |
|----------|-----|
| `0x00` product ID | must read `0x5F`. `init()` retries every 500 ms until it does |
| `0x06` IMU calibration | write the sample count (255, about 0.6 s), it counts down to 0 |
| `0x07` reset | `0x01` zeroes the tracked pose |
| `0x20`-`0x2B` | x, y, h, vx, vy, vh as six `i16` LE, read in one burst (the sensor latches a coherent snapshot) |
| `0x20`-`0x25` (write) | `set_pose()` writes x, y, h in one burst: the sensor only applies a pose once all six bytes are written |

Scales (i16 full scale): ±10 m, ±180°, ±5 m/s, ±2000°/s. `decode_pose()` turns the 12 raw bytes into a `(RobotPose, RobotVel)` pair, and `read_pose()` returns the same. `encode_pose()` is its inverse for the 6 position bytes. `read_pose()` gives up after 5 ms (`Error::Timeout`), because
esp-hal's default I2C config never times out. The I2C calls in `init()` have no timeout.

`init()` on a **cold boot**: wait for the product ID, calibrate the IMU, wait up to 2 s for the countdown, then reset tracking.
The robot must stay still during this. If the IMU never finishes (the sensor's firmware gives up when it gets no IMU data), it logs a warning and
carries on, but the heading may drift.

`init()` **after a panic restart**: wait for the product ID, then return. The OTOS kept tracking on its own, so the
pose is still valid.

Not configured yet: the mounting offset (`0x10`-`0x15`, left at 0 because the sensor is centered) and the linear/angular
scale (`0x04`/`0x05`, left at default). Both need calibration on the real robot.
