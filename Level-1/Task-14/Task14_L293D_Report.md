# L293D Motor Driver – Datasheet Report

**Course:** AI-ML-001  
**Level:** 1  
**Task:** 14 – Datasheets Report Writing  
**Topic:** L293D Motor Driver

## 1. Introduction

The L293D is a 16-pin motor driver integrated circuit (IC). It is used to control the direction and movement of DC motors and stepper motors.

A microcontroller such as Arduino produces low-current signals, which cannot directly supply enough current to operate most motors. The L293D acts as an interface between the microcontroller and the motor.

It allows motors to rotate in both clockwise and anticlockwise directions. It can also control motor speed using Pulse Width Modulation (PWM).

## 2. Main Features

- 16-pin integrated circuit.
- Contains four half-H driver circuits.
- Can control two DC motors independently.
- Supports bidirectional motor control.
- Separate logic and motor power supplies.
- Built-in output clamp diodes for inductive transient protection.
- Operating motor supply range: 4.5 V to 36 V.
- Continuous output current: 600 mA per channel.
- Peak output current: 1.2 A per channel.

## 3. Pin Configuration

The L293D has 16 pins.

| Pin | Name | Function |
|---|---|---|
| 1 | 1,2EN | Enables motor driver channels 1 and 2 |
| 2 | 1A | Input for channel 1 |
| 3 | 1Y | Output for channel 1 |
| 4, 5 | GND | Ground |
| 6 | 2Y | Output for channel 2 |
| 7 | 2A | Input for channel 2 |
| 8 | VCC2 | Motor power supply |
| 9 | 3,4EN | Enables motor driver channels 3 and 4 |
| 10 | 3A | Input for channel 3 |
| 11 | 3Y | Output for channel 3 |
| 12, 13 | GND | Ground |
| 14 | 4Y | Output for channel 4 |
| 15 | 4A | Input for channel 4 |
| 16 | VCC1 | Logic power supply |

### Power Supply Pins

- **VCC1 (Pin 16):** Supplies power to the internal logic circuit. It is normally connected to 5 V.
- **VCC2 (Pin 8):** Supplies power to the motor-driving circuits.
- **GND:** Pins 4, 5, 12 and 13 are connected to ground.

## 4. Internal Structure of L293D

The L293D contains four half-H driver circuits.

These driver circuits use transistor-based output stages to control the current flowing through the motor.

The internal output stage includes:
- Darlington transistor sink circuitry.
- Pseudo-Darlington source circuitry.
- Logic input and enable circuitry.
- Output clamp diodes for inductive transient suppression.

The four driver channels are arranged in two pairs:
- Channels 1 and 2 are controlled by enable pin 1,2EN.
- Channels 3 and 4 are controlled by enable pin 3,4EN.

Together, two half-H drivers can form an H-bridge to control one DC motor.

## 5. What is an H-Bridge?

An H-bridge is an electronic circuit used to control the direction of a DC motor.

It consists of four switching elements arranged in a shape resembling the letter H. The motor is connected between the two sides of the circuit.

### Working Principle

- When one diagonal pair of switches is activated, current flows through the motor in one direction.
- When the opposite diagonal pair is activated, current flows in the reverse direction.
- This reverses the motor's rotation.

The L293D uses its internal driver circuits to perform this function.

## 6. What is PWM?

PWM stands for Pulse Width Modulation.

It is a technique used to control the average power delivered to an electrical device by rapidly switching a signal ON and OFF.

PWM is commonly used to control DC motor speed.

### Duty Cycle

Duty cycle is the percentage of one complete PWM period during which the signal remains ON.

Formula:

Duty Cycle = (ON Time / Total Time) × 100

Examples:

- 25% duty cycle: Signal is ON for 25% of the period.
- 50% duty cycle: Signal is ON for half of the period.
- 75% duty cycle: Signal is ON for 75% of the period.

Increasing the duty cycle generally increases the average voltage applied to the motor and its speed, depending on the motor and load.

### PWM with L293D

A PWM signal can be applied to an enable pin or a suitable input control signal.

For example, applying PWM to pin 1,2EN can control the average drive applied to a motor connected to the first two channels.

## 7. Working of L293D with a DC Motor

The L293D can control a DC motor using two input pins and an enable pin.

For the first motor, the relevant pins are:
- Enable: Pin 1
- Input 1: Pin 2
- Input 2: Pin 7
- Output 1: Pin 3
- Output 2: Pin 6

### Direction Control

| Enable | Input 1 | Input 2 | Motor Operation |
|---|---|---|---|
| HIGH | HIGH | LOW | One direction |
| HIGH | LOW | HIGH | Opposite direction |
| HIGH | LOW | LOW | Both outputs LOW |
| HIGH | HIGH | HIGH | Both outputs HIGH |
| LOW | X | X | Outputs disabled |

The actual motor response to the both-outputs-same-state conditions depends on the motor and circuit. These states are not the same as reversing direction.

## 8. Applications

The L293D is used in:
- Robotics projects.
- Arduino-based vehicles.
- DC motor control systems.
- Stepper motor control.
- Small automation projects.
- Latching relay control.

## 9. Advantages

- Simple to interface with microcontrollers.
- Supports bidirectional motor control.
- Can control two DC motors independently.
- Has separate logic and motor supplies.
- Includes output clamp diodes.

## 10. Limitations

- The continuous output current is limited to 600 mA per channel.
- It produces voltage loss in its output stage.
- It can generate heat during operation.
- It is not suitable for motors that require current beyond its ratings.
- Proper power supply and grounding are necessary.

## 11. Conclusion

The L293D is a useful motor driver IC for controlling DC motors and stepper motors. It acts as an interface between a microcontroller and a motor, allowing control of motor direction and speed.

By studying the L293D, we understand important electronics concepts such as integrated circuits, H-bridges, PWM, transistor-based drivers and motor control.

It is commonly used in beginner robotics and embedded-system projects.

## 12. References

1. Texas Instruments – L293D Product Page: https://www.ti.com/product/L293D
2. Texas Instruments – L293x Quadruple Half-H Drivers Datasheet: https://www.ti.com/lit/ds/symlink/l293d.pdf
