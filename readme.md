# Line Follower Robot 🤖

## Overview
The Line Follower Robot is an Arduino-based robotic system designed to detect and follow a predefined path using IR sensors.
Developed as part of the EEE Project Competition, the project demonstrates basic concepts of robotics, sensor interfacing, and motor control.

## Components Used
- Arduino Uno
- IR Sensors
- Motor Driver Module (L293D)
- DC Motors
- Robot Chassis and Wheels
- Battery Supply
- Connecting Wires

## Working Principle
The robot uses IR sensors to detect the line on the surface. Based on the sensor inputs, the Arduino processes the signals and sends appropriate control
commands to the motor driver.

The motor driver controls the DC motors to adjust the robot's movement, allowing it to follow the path and navigate turns.

## Arduino Code

```cpp
int leftSensor = 2;
int rightSensor = 3;

int A = 4;   // Left motor
int B = 5;
int C = 6;   // Right motor
int D = 7;

// Function definitions
void forward() {
  digitalWrite(A, LOW);
  digitalWrite(B, HIGH);
  digitalWrite(C, HIGH);
  digitalWrite(D, LOW);
}

void leftTurn() {
  digitalWrite(A, HIGH);
  digitalWrite(B, LOW);
  digitalWrite(C, HIGH);
  digitalWrite(D, LOW);
}

void rightTurn() {
  digitalWrite(A, LOW);
  digitalWrite(B, HIGH);
  digitalWrite(C, LOW);
  digitalWrite(D, HIGH);
}

void stopMotors() {
  digitalWrite(A, LOW);
  digitalWrite(B, LOW);
  digitalWrite(C, LOW);
  digitalWrite(D, LOW);
}

void setup() {
  pinMode(leftSensor, INPUT);
  pinMode(rightSensor, INPUT);

  pinMode(A, OUTPUT);
  pinMode(B, OUTPUT);
  pinMode(C, OUTPUT);
  pinMode(D, OUTPUT);
}

void loop() {
  int left = digitalRead(leftSensor);
  int right = digitalRead(rightSensor);

  if (left == 1 && right == 1) {
    forward();
  }
  else if (left == 1 && right == 0) {
    leftTurn();
  }
  else if (left == 0 && right == 1) {
    rightTurn();
  }
  else {
    stopMotors();
  }
}
```
## Circuit
<img width="600" height="700" alt="image" src="C:\Users\Jose\Downloads\robo.jpg"/>

## Features
- Automatic line detection and tracking
- Smooth navigation through turns
- Real-time sensor-based motor control

## Technologies Used
- Arduino
- Embedded C/C++
- Infrared Sensing
- Motor Control

## Learning Outcomes
- Understanding IR sensor interfacing
- Working with motor driver circuits
- Implementing basic embedded control logic
- Gaining hands-on experience in robotics

## Project Context
Developed as part of the EEE Project Competition, this project provided practical exposure to microcontroller-based systems and basic robotics.
