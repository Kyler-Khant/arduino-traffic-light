# Arduino Traffic Light System

## Overview
My first multi-LED Arduino project, designed to simulate
a basic traffic light system using digital outputs.

## Components
- Arduino Uno
- Breadboard
- Red, yellow and green LEDs
- Three 300 ohm resistors
- Jumper wires

## Pin Configuration

| Component | Arduino Pin |
|-----------|-------------|
| Red LED   | D7          |
| Yellow LED| D6          |
| Green LED | D5          |
| Ground    | GND         |

## Working Principle
- Green LED: 3 seconds
- Yellow LED: 1 second
- Red LED: 3 seconds
- Repeat continuously

## Skills Learned
- Breadboard circuit construction
- Digital output control
- Using current-limiting resistors
- Shared ground connections
- Arduino C++ programming
- Using pinMode(), digitalWrite() and delay()

## Challenges and Solutions
Initially, I struggled to understand why an LED appeared
continuously illuminated without a delay after setting
the output to LOW.

I also learned how to use a shared ground rail while
controlling multiple LEDs independently.

## Future Improvements
- Add a pedestrian crossing button
- Add a buzzer
- Replace delay() with millis() for non-blocking control
