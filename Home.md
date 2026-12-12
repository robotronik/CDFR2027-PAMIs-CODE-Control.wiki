# PAMI control firmware

Firmware for the control board of Robotronik's PAMI robots (Coupe de France de Robotique 2027).
The board is an ESP32-S3 running Rust `no_std` on esp-hal 1.2 and the Embassy async executor.

The board does the low-level work. It drives the 3-wheel holonomic drivetrain, reads the OTOS odometry sensor,
moves 4 servos and watches the battery. It doesn't plan anything: the **BrainBoard** sends it commands over SPI
(go to a pose, stop, set a servo) and gets the robot's position back in every reply. The Brain firmware has its own
[wiki](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Brain/wiki).

```mermaid
flowchart LR
    brain["BrainBoard<br/>(strategy)"] <-->|SPI| control["ESP32-S3 control board<br/>(this firmware)"]
    control --> motors["3 DC motors<br/>(DRV8871)"]
    control --> servos["4 RC servos"]
    otos["OTOS odometry"] -->|I2C| control
    battery["Battery voltage"] -->|ADC| control
```

## Pages

| Page | What's in it |
|------|--------------|
| [[Getting Started\|Getting-Started]] | Toolchain, build, flash, logs |
| [[Architecture]] | Cores, tasks, channels, boot sequence, source layout |
| [[Hardware]] | Pin map and which task owns which peripheral |
| [[BrainBoard SPI Protocol\|BrainBoard-SPI-Protocol]] | Wire format between the Brain and the PAMI |
| [[Motion Control\|Motion-Control]] | Motor loop, OTOS driver, units and frames, what Stop does |
| [[Servos, Battery and IO\|Servos-Battery-and-IO]] | Servo PWM, battery monitor, LED, button |
| [[Safety]] | What happens when the Brain goes silent, the sensor drops out, or the firmware panics |
| [[Testing]] | On-board and host test suites, CI |
| [[Simulator]] | Desktop app to tune the control law against a motor model |
| [[Contributing]] | Code conventions, adding a command or a task |
| [[Status and Roadmap\|Status-and-Roadmap]] | What works, what's a stub, what needs calibration |
