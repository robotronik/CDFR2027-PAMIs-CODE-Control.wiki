# Bench bring-up

The first power-on of a PAMI, in order. Each step only needs the ones before it. Done once, on the first robot, in
December 2026 (see [[Status and Roadmap|Status-and-Roadmap]]).

Keep a hand on the emergency stop (`BAU1`) or the battery connector from step 3 on.

## 1. Before powering on

- Check the `SPI1` cable against both boards: pin 6 carries the battery voltage (see
  [Hardware](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/Hardware#board-to-board-link-spi1)). A cable wired for another board can put it on a GPIO.
- Peel the amber Kapton tape off the OTOS's optical chip, without touching the glass: it is only there for soldering.
- Plug the OTOS into `I2C1`, mounted flat. Its optical correction table was calibrated at 10 mm from the surface
  (OTOS repo, `Firmware/Lookup_Table_Calibration`): another height changes its scale, which step 4 measures.

## 2. Boot and the OTOS

Flash and watch the logs with `cargo run` (see [[Getting Started|Getting-Started]]). **Don't move the robot** from
power-on until `OTOS: ready`: the IMU calibrates then, and counts any motion as gyro offset.

`cargo run` resets the board twice (after flashing, then when the monitor opens), and the second reset can land in the
middle of the calibration: the robot then starts from an old pose. Before letting it drive, power-cycle it.

| Log | Meaning | What to do |
|-----|---------|------------|
| `OTOS: ready` | self-test, calibration and tracking reset done | nothing |
| `OTOS: not responding (...), retrying` | nothing answers at `0x17` | check the `I2C1` cable and the OTOS's 3.3 V |
| `OTOS: unexpected product id ..., retrying` | another chip answers at `0x17` | wrong device or address |
| `OTOS: IMU self-test failed, heading may be wrong` | the IMU's self-test failed | power-cycle; if it stays, the OTOS board is faulty |
| `OTOS: IMU error detected, heading unreliable` | the OTOS's IMU failed since its power-on | power-cycle the OTOS; if it stays, faulty board |
| `OTOS: optical chip error detected, position unreliable` | the optical chip failed since power-on | same; the robot can't track without it |
| `OTOS: IMU calibration did not finish, heading may drift` | the calibration didn't end within 2 s | the robot moved, or the IMU is dead |
| `MotorControl: OTOS read failed (...), braking` | a pose read failed or took over 5 ms | loose cable or noise on `I2C1` |

The error flags stay set until the OTOS itself is powered off: resetting the ESP32 alone doesn't clear them.

## 3. Motor order and spin direction

The robot on blocks, wheels free. In `src/debug.rs`, set `DEBUG_MOTION_COMMANDS = true` and
`DEBUG_ENABLE_BRAIN_COMM = false`, then put **one** pose in `pose_list`. On blocks the OTOS sees no motion, so the
error never shrinks and the wheels keep turning: cut the power after a few seconds.

![Robot frame and omni wheel placement, top view](https://raw.githubusercontent.com/wiki/robotronik/CDFR2027-PAMIs-CODE-Control/images/wheel-geometry.svg)

"Along" means the wheel pushes the way its arrow points in the figure, "against" the other way.

| `pose_list` | Motor 1 (-60°) | Motor 2 (60°) | Motor 3 (180°) |
|-------------|--------------|----------------|----------------|
| `x: 0.0, y: 0.0, theta: 0.2` (turn left) | along | along | along |
| `x: 20.0, y: 0.0, theta: 0.0` (forward) | along | against | still |
| `x: 0.0, y: 20.0, theta: 0.0` (left) | along | along | against |

These follow from `wheel = -sin(a)·x + cos(a)·y + rotation` in [Motion Control](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/Motion-Control#control-law).
A wheel turning the wrong way: swap the two wires on its `DC_OUT`. Wheels in the wrong places: change the order of
`WHEEL_ANGLES` in `control_law.rs`, or rewire.

Set both flags back before committing (`DEBUG_MOTION_COMMANDS` is committed `false`).

## 4. OTOS scale

`DEBUG_ENABLE_MOTORS = false`: the wheels roll freely and the OTOS is still read. Push the robot by hand along a ruler,
then turn it on the spot.

- Push it exactly 1000 mm: linear scale = 1000 / the distance the pose moved.
- Turn it 10 full turns: angular scale = 10 × 2π / the heading change (count the wraps through ±π).

The ControlBoard doesn't log its pose. Read it from the Brain's ControlLink log at debug level
(`status ... x ... mm y ... mm theta ... rad`), or add a temporary `debug!` in `MotorController::tick`.

The firmware doesn't write the OTOS's scale registers (`0x04`, `0x05`: 0.872 to 1.127 in 0.1 % steps) yet: `init()` would
write the measured values. The mounting offset is `MOUNTING_OFFSET` in `otos.rs`. If the robot sets off at the same angle
from its target in every direction, correct its `theta` by that angle (see the register table in [Motion Control](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/Motion-Control#otos-driver-srcmotor_controlotosrs)).

## 5. Robot constants

In `ControlParams::DEFAULT` (`control_law.rs`):

- `wheel_distance` (67.25 mm): robot centre to the wheel's contact point, with a ruler.
- `max_wheel_speed` (1085 mm/s, computed for 280 rpm at 6 V on a 7.4 V battery and 60 mm wheels): the wheel's surface speed at
  full duty. Measure the wheel's rpm at full speed (tachometer, or a phone video): speed = rpm × π × diameter / 60.

In `Robot::default()` (`sim/src/plant.rs`), for the [[Simulator]]:

- `breakaway_duty`: the lowest duty that starts a stopped wheel, on each wheel.
- `resistance_ohm`: a multimeter across the motor's two wires, motor unplugged from the board.
- `mass_kg`: the robot on a scale, battery included.

Then run the sweep (`cd sim && cargo run --release -- sweep`) and update the gains if a set is clearly better.

## 6. Tuning on the table

Back on the table, `DEBUG_MOTION_COMMANDS = true`, with several poses in `pose_list` and `SEND_DELAY_MS` longer than
the slowest move. Poses are relative to where the robot booted (x forward, y left), since nobody sends `SetPose`.
Start with short moves (50 mm, 0.3 rad).

The gains (`kp` 22, `ki` 60, `kd` 1.3) hold 10 laps of a 15 cm square at full power, with 2 to 5 mm of overshoot. On the
robot:

- It overshoots: lower `braking`, or raise `kd` a little.
- It twists or slips when it starts: lower `max_duty_rise`.
- It stops a few mm short: raise `ki` (it only acts within 50 mm of the target).
- It buzzes or shakes while holding: lower `kd` (3.5 shook at 11 Hz), then raise `DEADZONE_MM` (1 mm).

## 7. With the Brain

Set both debug flags back, connect the Brain, and work through "Needs a Brain (or a USB-SPI adapter) on the bench" on
[[Status and Roadmap|Status-and-Roadmap]].
