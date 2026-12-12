# ESP32 Traffic Light Controller 🚦

## Project Overview
The ESP32 Traffic Light Controller is an embedded systems project that simulates a basic traffic light system using three LEDs. It controls Red, Yellow, and Green LEDs in a predefined sequence with specific time intervals.

This project demonstrates the fundamentals of GPIO output control, sequential execution, timing functions, and embedded C++ programming using the ESP32.

## Components Used
- ESP32 DevKit C V4
- Red LED
- Yellow LED
- Green LED
- 3 × 220Ω Resistors
- Jumper Wires
- Wokwi Simulator

## Circuit Connections

| Component | ESP32 GPIO |
|---|---|
| Red LED | GPIO 2 |
| Yellow LED | GPIO 4 |
| Green LED | GPIO 5 |

Each LED is connected through a 220Ω current-limiting resistor, with its cathode connected to GND.

## Working Principle

The traffic light operates in the following sequence:

1. **Red LED ON:** Stays ON for 5 seconds.
2. **Yellow LED ON:** Stays ON for 2 seconds.
3. **Green LED ON:** Stays ON for 5 seconds.
4. The sequence repeats continuously.

Only one traffic light LED remains ON at a time.

## Programming Concepts
- GPIO pin configuration using `pinMode()`
- Digital output control using `digitalWrite()`
- HIGH and LOW states
- Variables and data types
- Timing control using `delay()`
- Sequential program execution
- `setup()` and `loop()` functions

## Simulation
The project was designed and tested using the Wokwi ESP32 simulator.

## Project Files
- `sketch.ino` – ESP32 C++ source code
- `diagram.json` – Circuit configuration
- `README.md` – Project documentation

## Wokwi Simulation
[Open Project in Wokwi]([https://wokwi.com/](https://wokwi.com/projects/482959684125346817)

## Learning Outcomes
Through this project, I practiced controlling multiple GPIO outputs, implementing timed sequences, and understanding how embedded systems execute instructions continuously.

## Circuit Diagram

![ESP32 Traffic Light Controller Circuit](cirucit%204.PNG)

## Simulation Result

![ESP32 Traffic Light Controller Simulation](simulation%204.PNG)


## Author
**Embedded Systems & ESP32 Learning Portfolio**

