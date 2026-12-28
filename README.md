# Simple Alarm System

A Digital Electronics project that detects an opened door or window and raises an audible and visual alarm using logic gates and a 555 timer.

## Overview

A door/window sensor provides the input to a logic chain built from 74HC-series ICs. When the sensor state changes, the logic enables a 555 timer operating in astable mode, which drives a buzzer and an LED to alert the user.

## Components and logic chain

- **Door/window sensor** — detects opening/closing
- **74HC04** — NOT gates (inversion/conditioning of the sensor signal)
- **74HC00** — NAND gates
- **74HC08** — AND gates
- **74HC32** — OR gates
- **555 timer (astable mode)** — generates the oscillating signal for the alert
- **Buzzer and LED** — audible and visual alarm outputs

## Simulation

The circuit was designed and simulated in **Tinkercad**, verifying the logic behaviour and the 555-timer-driven buzzer/LED response before hardware implementation.

## Project report

See the project PDF in this repository: [Project.pdf](3C88DB6F-76C3-4162-8A97-38F9EEAA61A5-Project.pdf)

## Limitations and future work

- The alarm does not latch: it stops when the door/window is closed again. A latch (for example, an SR latch) would keep the alarm active until manually reset.
- There is no entry/exit delay. Adding a delay stage would give time to arm/disarm the system.
- Future improvements could include a keypad/RFID arm-disarm control, battery backup and a wireless notification module.
