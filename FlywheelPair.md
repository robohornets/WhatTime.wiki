![Static Badge](https://img.shields.io/badge/Minimum_Version-v0.1.1-brightgreen)

## Usage
```java
import com.btwrobotics.WhatTime.frc.FlywheelPair;
```
The FlywheelPair class allows you to manage two motors together as a single unit, ideal for systems like dual-motor shooters, intakes, or feeders. It runs both motors at the same speed and handles directional inversion based on the configuration of the motors.

## Constructor
```java
public FlywheelPair(MotorWrapper motor1, MotorWrapper motor2, double speed)
```
Creates a new FlywheelPair with the given motor wrappers and a default speed to use for running.

## Methods
```java
public void runForward()
```
Runs both motors forward using the default speed.

```java
public void runForward(double overrideSpeed)
```
Runs both motors forward using an override speed.

```java
public void runBackward()
```
Runs both motors backward using the default speed.

```java
public void runBackward(double overrideSpeed)
```
Runs both motors backward using an override speed.

```java
public void stopMotors()
```
Stops both motors by setting their speeds to 0.

## Example Usage
```java
MotorWrapper leftMotor = new MotorWrapper(new TalonFX(1), false);
MotorWrapper rightMotor = new MotorWrapper(new TalonFX(2), true);
FlywheelPair shooter = new FlywheelPair(leftMotor, rightMotor, 0.7);

Commands.run(
    () -> {
        shooter.runForward(); // runs both motors at 70%
        shooter.runBackward(0.5); // runs both motors backward at 50%
        shooter.stopMotors(); // stops both motors
    }
)
```