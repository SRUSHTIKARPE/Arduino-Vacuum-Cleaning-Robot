# Arduino Vacuum Cleaning Robot

An Arduino-based obstacle-avoiding vacuum cleaning robot using an ultrasonic sensor, servo motor, four DC motors, and an Adafruit Motor Shield.

## 📌 Project Overview

This project is an Arduino-based autonomous vacuum cleaning robot designed to move around while detecting and avoiding obstacles.

The HC-SR04 ultrasonic sensor measures the distance from obstacles. The sensor is mounted on an SG90 servo motor, allowing it to scan both the left and right directions. When an obstacle is detected within 15 cm, the robot stops, moves backward, checks both directions, and turns toward the direction with more available space.

The robot also includes a vacuum/suction mechanism for cleaning.

## 🛠️ Components Required

* Arduino Uno
* HC-SR04 Ultrasonic Sensor
* SG90 Servo Motor
* 4 DC Gear Motors
* Adafruit Motor Shield
* Robot Chassis
* 4 Wheels
* Battery
* Vacuum Fan / Suction Motor
* Jumper Wires

## 💻 Software & Libraries

* Arduino IDE
* C/C++
* AFMotor Library
* NewPing Library
* Servo Library

## ⚙️ Working

1. The ultrasonic sensor measures the distance from obstacles.
2. The robot moves forward when no obstacle is detected.
3. If an obstacle is detected within 15 cm, the robot stops.
4. The robot moves backward for a short distance.
5. The servo rotates the ultrasonic sensor toward the right.
6. The distance on the right side is measured.
7. The servo rotates toward the left.
8. The distance on the left side is measured.
9. The Arduino compares the right and left distances.
10. The robot turns toward the direction with more available space.
11. The robot continues moving forward.
12. The vacuum mechanism is used for collecting dust and debris.

## 🔌 Hardware Connections

### Ultrasonic Sensor

| HC-SR04 | Arduino |
| ------- | ------- |
| TRIG    | A0      |
| ECHO    | A1      |
| VCC     | 5V      |
| GND     | GND     |

### Servo Motor

| Servo  | Arduino |
| ------ | ------- |
| Signal | D10     |
| VCC    | 5V      |
| GND    | GND     |

### DC Motors

| Motor Shield Port | Motor Position |
| ----------------- | -------------- |
| M1                | Left Front     |
| M2                | Right Front    |
| M3                | Left Rear      |
| M4                | Right Rear     |

The four DC motors are controlled using the Adafruit Motor Shield and the `AFMotor` library.

## 🚀 Features

* Automatic obstacle detection
* Autonomous movement
* Four-wheel drive
* Left and right obstacle scanning
* Automatic direction selection
* Servo-controlled ultrasonic sensor
* Four DC motor control
* Vacuum/suction cleaning mechanism

## 📷 Project Images

### Robot

![Vacuum Cleaning Robot](images/robot.jpg)

### Circuit Diagram

![Circuit Diagram](images/circuit.jpg)

## 📁 Project Structure

```text
Arduino-Vacuum-Cleaning-Robot/
│
├── Vacuum_Cleaning_Robot/
│   └── Vacuum_Cleaning_Robot.ino
│
├── README.md
│
└── images/
    ├── robot.jpg
    └── circuit.jpg
```

## 📚 Libraries Required

Install the following libraries in Arduino IDE:

```text
AFMotor
NewPing
Servo
```

## 👩‍💻 Author

Srushti Karpe

### Circuit

![Circuit Diagram](images/circuit.jpg)

