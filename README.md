# IMU-Controlled Robotic Vehicle (Gesture Control)

A **gesture-controlled robot**: an IMU worn on the hand captures tilt/motion, a transmitter sends the data wirelessly, and a receiver on the robot drives the motors in real time. No joystick — just hand gestures.

![IMU](https://img.shields.io/badge/IMU-accelerometer%20%2B%20gyro-22d3ee?style=flat-square)
![Wireless](https://img.shields.io/badge/Wireless-real--time%20control-a78bfa?style=flat-square)
![Embedded](https://img.shields.io/badge/Embedded-motor%20control-34d399?style=flat-square)

## Demo

![Gesture robot demo](media/demo.gif)

## Aim
Design and implement a robotic vehicle whose motion is controlled wirelessly by hand gestures, demonstrating real-time sensor-based control and embedded integration.

## Block diagram

![Block diagram](docs/block.png)

```
IMU → transmitter controller → wireless → receiver controller → motor driver → DC motors
```

## Objectives
1. Study the working principle of an IMU (accelerometer + gyroscope).
2. Interface an IMU with a microcontroller.
3. Transmit motion data wirelessly between controller and robot.
4. Control vehicle movement via hand gestures.
5. Handle real-time sensor data processing and motor control.

## Working principle
- The IMU is mounted on a **glove / handheld transmitter**.
- Tilting the hand changes acceleration and orientation readings.
- The transmitter microcontroller converts these into **forward / backward / left / right** commands and sends them wirelessly.
- The **receiver** on the robot decodes the commands and drives the motor driver, steering the DC motors — continuously, for smooth real-time control.

## Hardware
Microcontrollers · IMU sensor · wireless modules (TX/RX) · motor driver · DC geared motors · buck converter · battery · chassis + caster wheels.

## Limitations
- Accuracy depends on IMU calibration
- Wireless interference can affect performance
- Needs a stable power supply
- Range limited by the wireless module

## Result
The IMU-controlled vehicle was successfully designed and implemented — the robot responded accurately to hand gestures with effective wireless communication and real-time motor control.

📄 [Project report (PDF)](docs/report.pdf)

## Author
**Jude Victor A.** — [LinkedIn](https://www.linkedin.com/in/jude-victor1609) · [Portfolio](https://judeportfolio-sigma.vercel.app)
