# Hardware

ESP32-S3-WROOM-1 on Robotronik's PAMI control board. `src/board.rs` is the single source of truth: if this page
and the code disagree, the code wins, so fix this page.

The board design is `ControlBoard/` in [CDFR2027-PAMIs-ELEC](https://github.com/robotronik/CDFR2027-PAMIs-ELEC/tree/master/ControlBoard) (KiCad), also
viewable [in the browser with KiCanvas](https://kicanvas.org/?github=https://github.com/robotronik/CDFR2027-PAMIs-ELEC/tree/master/ControlBoard). The pin map below was checked against
its netlist (ELEC commit `158dd19`, 2026-12-12): every pin matches.

## Pin map

| Subsystem | Signal | GPIO | Peripheral | Owner task |
|-----------|--------|------|------------|------------|
| Motor 1 | IN1 / IN2 | 4 / 5 | MCPWM0 operator 0 | MotorControl |
| Motor 2 | IN1 / IN2 | 6 / 7 | MCPWM0 operator 1 | MotorControl |
| Motor 3 | IN1 / IN2 | 8 / 9 | MCPWM0 operator 2 | MotorControl |
| OTOS (connector I2C1) | SDA / SCL | 17 / 18 | I2C0, 400 kHz | MotorControl |
| Brain link (connector SPI1) | CLK / CS / handshake | 38 / 39 / 40 | SPI2 slave + DMA_CH0 | BrainComm |
| | MISO / MOSI | 41 / 42 | | |
| Servos | SERVO_1 / SERVO_2 | 47 / 48 | LEDC channels 0 / 1 | ServoControl |
| | SERVO_3 / SERVO_4 | 14 / 15 | LEDC channels 2 / 3 | ServoControl |
| Battery | BATTERY_LEVEL | 1 | ADC1_CH0, 30k/10k divider (Vbat / 4) | Battery |
| Status LED | STATUS_LED | 16 | GPIO, active high | Led |
| Boot button | SW_BOOT1 | 0 | GPIO, active low, internal pull-up | Button |
| Debug UART (connector UART1) | TX / RX | 43 / 44 | UART0 | not used, not claimed in `board.rs` |

Logs and flashing go through the ESP32-S3's built-in USB port, not through UART0.

## Connectors

From the ELEC schematic. Pin 1 is the first pin of each connector's footprint.

| Connector | Type | Pins |
|-----------|------|------|
| `SPI1` | JST XH, 7 pins | to the BrainBoard, see below |
| `I2C1` | JST XH, 4 pins | 1 SCL, 2 SDA, 3 +3.3 V, 4 GND (the OTOS) |
| `SERVO_1` to `SERVO_4` | JST XH, 3 pins | 1 GND, 2 +5 V, 3 signal |
| `DC_OUT_1` to `DC_OUT_3` | JST XH, 2 pins | motor 1 to 3: DRV8871 OUT1, OUT2 |
| `UART1` | 2.54 mm header, 4 pins | 1 GND, 2 TX (IO43), 3 RX (IO44), 4 +3.3 V |
| `C_BATT1` | XT30 | battery: 1 +, 2 GND |
| `BAU1` | XT30 | emergency stop button, in series with the battery + (then fuse `F1` and `Q1`, giving `BATT`) |
| `USB_C1` | USB-C | USB 2.0 to the ESP32-S3: flashing and logs |

### Board-to-board link (`SPI1`)

| Signal | `SPI1` pin | Control GPIO | Brain GPIO | Driven by |
|--------|-----------|--------------|------------|-----------|
| CLK | 1 | 38 | 12 | Brain |
| CS | 2 | 39 | 10 | Brain |
| Handshake | 3 | 40 | 9 | Control |
| MISO | 4 | 41 | 11 | Control |
| MOSI | 5 | 42 | 13 | Brain |
| BATT | 6 | | | battery voltage, after the emergency stop and fuse |
| GND | 7 | | | |

The Brain GPIOs come from `main/board.hpp` in the [Brain repo](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Brain).
The BrainBoard's connector pin order is in its Altium files and isn't checked here: check a cable against both boards
before plugging it in, since pin 6 carries the battery voltage.

## Notes per subsystem

- **Motors**: JGA25-370, 280 rpm at 6 V, on 60 mm omni wheels. DRV8871 H-bridges in drive/brake PWM: forward keeps IN1
  high with the PWM on IN2, backward keeps IN2 high with the PWM on IN1, so the motor brakes between pulses. Coasting
  between pulses would leave almost no torque at low duty. Both low coasts, both high brakes. 20 kHz PWM, period 1000 counts, all three motors on the
  same MCPWM timer so they switch in phase.
- **Brain link**: SPI mode 0, the PAMI is the slave. CS has the internal **pull-up** turned on, so an unplugged cable reads
  as idle instead of noise. The handshake pin is a PAMI output (see [[BrainBoard SPI Protocol|BrainBoard-SPI-Protocol]]).
- **OTOS**: Robotronik's clone of the SparkFun Optical Tracking Odometry Sensor
  ([repo](https://github.com/robotronik/Optical_Tracking_Odometry_Sensor)): an STM32C011 with a PAA5163 optical
  flow sensor and an LSM6DSO IMU, running SparkFun's firmware. 7-bit I2C address `0x17`. It is its own MCU and keeps tracking
  while the ESP32 reboots.
- **Servos**: standard RC servos, 50 Hz, 14-bit LEDC duty. No pulse is sent until the first command, so the servos
  stay limp at boot.
- **Battery**: 2S LiPo. The ADC uses 11 dB attenuation with eFuse curve calibration, and the result is in mV.

## Peripheral ownership

`Board::init()` turns every pin into a typed driver or a raw pin, and groups the remaining peripherals in
`BoardPeripherals`. `main.rs` moves each piece into the one task that uses it. The only code that bypasses
this is the panic handler: `Board::stop_motors_after_panic()` takes GPIO4-9 back from MCPWM with `steal()` to force
the motors low (see [[Safety]]).
