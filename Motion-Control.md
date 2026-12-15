# Motion control

All of it runs on core 1, in `MotorControlTask` (`src/motor_control/motor_control_task.rs`). `Motors` (`motors.rs`) owns
the PWM and only does two things: `drive` and `brake`.

## The loop

Every 10 ms, `MotorController::tick()`:

1. **Takes every waiting command** from the `MOTION_COMMANDS` inbox. The last one wins: a `TargetPose` replaces the target,
   and a `Stop` is remembered until the pose is known. The inbox is read before the sensor, so commands keep
   flowing even during an OTOS outage.
2. **Writes a pending `SetPose`** to the OTOS. If that fails, the motors brake, the tick ends and it is retried on the next one.
3. **Reads the OTOS** (12 bytes over I2C). On error, the motors brake (both H-bridge inputs high) for this tick and the loop skips
   to the next one. Steering on a stale position is worse than pausing for 10 ms. The warning is logged once when reads start
   failing, and once more when they recover.
4. **Resolves a pending Stop**: the target becomes the current pose.
5. **Computes** `target - current` (theta wrapped to take the short way round) and `dt` (capped at 50 ms).
6. **Runs the control law**: `ControlLoop::calculate_motor_commands(error, velocity, heading, dt)` returns one signed duty
   per motor, between -1000 and 1000 (`FULL_DUTY`, see [Control law](#control-law) below).
7. **Drives** the three H-bridges, and **publishes** the pose to `ROBOT_POSE` for BrainComm.

## Commands

| Command | Effect |
|---------|--------|
| `TargetPose(RobotPose)` | Drive to this pose (world frame, mm and rad) |
| `SetPose(RobotPose)` | Write this pose into the OTOS (registers `0x20`-`0x25`), then hold where the robot is in the new frame. A `TargetPose` taken in the same tick still wins. If the write fails, the motors brake and it is retried next tick |
| `Stop` | **Brake, then hold** the pose the robot was at when the Stop was handled. The robot doesn't coast: the control loop actively resists being pushed. |

Stop is sent by the Brain (opcode `0x01`) or by BrainComm itself after 500 ms without a valid frame (see [[Safety]]).
At boot a Stop is already pending, so the robot holds the pose of its first OTOS read. After a software restart (a panic
or an OTA update) that pose is kept from before it, and the robot doesn't drive back to (0, 0, 0).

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
`ControlParams` (gains, integral limit, wheel distance, max wheel speed). Try values in the [[Simulator]] first.

![Position control loop, run every 10 ms](https://raw.githubusercontent.com/wiki/robotronik/CDFR2027-PAMIs-CODE-Control/images/control-loop.svg)

1. **One PID per world axis** (x, y, theta). Theta is multiplied by `wheel_distance` so it is in mm of wheel travel,
   like x and y, and one set of gains fits all three axes.
   - P: the pose error `target - current`. Far from the target, the x and y gain is lowered so the robot never goes faster
     than it can stop from at `braking`: `speed = sqrt(2 * braking * distance)`. Under 1 mm (`DEADZONE_MM`) it counts as zero, so the motors don't jitter while
     holding.
   - I: the error summed over time, clamped to ±`integral_limit` (anti-windup). It is reset by every
     command, and stays at 0 while the error is over 50 mm (`INTEGRAL_ZONE_MM`), so long moves don't wind it up.
   - D: `-velocity` from the OTOS. Targets don't move, so the error changes at minus the robot's speed. Using the sensor
     velocity means there is no jump when a new target arrives.
2. **Project onto the wheels.** Wheel i sits at `WHEEL_ANGLES[i]` (-60°, 60°, 180°) in the robot frame, whose x axis (forward)
   points between motors 1 and 2, and pushes along
   the tangent. With `a = WHEEL_ANGLES[i] + heading`:
   `wheel_i = -sin(a) * x_command + cos(a) * y_command + rotation_command`.
   This is a wheel speed in mm/s. Dividing it by `max_wheel_speed` gives the duty.
3. **Saturate together.** If one wheel would exceed 1000, all three are scaled by the same factor, so the robot keeps
   its direction and just goes slower. The largest duty may also only rise by `max_duty_rise` per period: hard starts twist
   the robot. Easing off is not limited. Then each is rounded to an `i16`.

![Robot frame and omni wheel placement, top view](https://raw.githubusercontent.com/wiki/robotronik/CDFR2027-PAMIs-CODE-Control/images/wheel-geometry.svg)

| Constant | Value | Status |
|----------|-------|--------|
| `kp`, `ki`, `kd` (`ControlParams::DEFAULT`) | 22, 60, 1.3 (wheel mm/s per mm, per mm.s, per mm/s) | `kd` tuned on the robot (3.5 shook at 11 Hz), `kp` and `ki` in the simulator |
| `integral_limit` | 2.5 mm.s | tuned in the simulator |
| `max_duty_rise` | 20 per 10 ms (full duty in 0.5 s) | tested on 10 and 15 cm squares |
| `braking` | 1000 mm/s² | same, check on long moves |
| `wheel_distance` | 67.25 mm | measured, center to wheel contact |
| `max_wheel_speed` | 1085 mm/s | computed (280 rpm at 6 V, 7.4 V battery, 60 mm wheels), measure it |
| `INTEGRAL_ZONE_MM`, `DEADZONE_MM` | 50 mm, 1 mm | check on the robot |
| `WHEEL_ANGLES` | -π/3, π/3, π | order and spin sign checked on the robot |

## OTOS driver (`src/motor_control/otos.rs`)

Written against the sensor firmware's `Firmware/SFE/Inc/registers.h`.

| Register | Use |
|----------|-----|
| `0x00` product ID | must read `0x5F`. `init()` retries every 500 ms until it does |
| `0x06` IMU calibration | write the sample count (255, about 0.6 s), it counts down to 0 |
| `0x07` reset | `0x01` zeroes the tracked pose |
| `0x10`-`0x15` offset | sensor pose on the robot (`MOUNTING_OFFSET`): x, y, h like the position, six bytes in one burst |
| `0x0F` self-test | write `0x01` to start; bit 2 = passed, bit 3 = failed. Tests the IMU only, about 25 ms |
| `0x1F` status | bit 6 = optical chip error, bit 7 = IMU error. Set by any failure since power-on, never cleared |
| `0x20`-`0x2B` | x, y, h, vx, vy, vh as six `i16` LE, read in one burst (the sensor latches a coherent snapshot) |
| `0x20`-`0x25` (write) | `set_pose()` writes x, y, h in one burst: the sensor only applies a pose once all six bytes are written |

Scales (i16 full scale): ±10 m, ±180°, ±5 m/s, ±2000°/s. `decode_pose_and_velocity()` turns the 12 raw bytes into a `(RobotPose, RobotVel)` pair, and `read_pose_and_velocity()` returns the same. `encode_pose()` is its inverse for the 6 position bytes. Every I2C call gives up after 5 ms (`Error::Timeout`), because
esp-hal's default I2C config never times out.

`init()` on a **cold boot**: wait for the product ID, run the IMU self-test (up to 100 ms), log the status register's
error flags, write the mounting offset, wait 100 ms, calibrate the IMU, wait up to 2 s for the countdown, then reset tracking. The robot must stay still during this.
The 100 ms matter: the self-test offsets the gyro, and calibrating right after it left about 1°/s of heading drift.
A failed self-test or an error flag only logs a warning. A bus error makes `init()` retry every 500 ms. If the IMU never finishes (the sensor's firmware gives up when it gets no IMU data), it logs a warning and
carries on, but the heading may drift.

`init()` **after a software restart** (panic, OTA): wait for the product ID, then return. The OTOS kept tracking on its own, so the
pose is still valid.

The mounting offset is (0, 0, -4°): the sensor is centered, and the angle makes the robot move where its wheels push it.
The linear/angular scale (`0x04`/`0x05`) is still at its default and needs calibration on the real robot.
