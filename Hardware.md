# Hardware

ESP32-S3-WROOM-1 on Robotronik's PAMI control board. `src/board.rs` is the single source of truth: if this page
and the code disagree, the code wins, so fix this page.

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

## Notes per subsystem

- **Motors**: DRV8871 H-bridges driven sign-magnitude. Forward is PWM on IN1 with IN2 low, backward is PWM on IN2
  with IN1 low, both low lets the motor coast, both high brakes. 20 kHz PWM, period 1000 counts, all three motors on the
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
