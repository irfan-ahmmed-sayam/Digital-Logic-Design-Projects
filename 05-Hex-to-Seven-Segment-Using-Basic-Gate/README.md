# Hexadecimal to Seven-Segment Display Using Basic Logic Gates

## Overview

A Seven-Segment Display is an electronic display device used to represent numerical and hexadecimal values. In this project, a Seven-Segment Display circuit is designed using basic logic gates instead of a dedicated decoder IC.

The circuit uses combinational logic to decode input signals and control the seven individual segments of the display.

## Objective

To design and simulate a Hexadecimal to Seven-Segment Display circuit using basic logic gates and multiple logic ICs in Tinkercad.

## Components Used

### Logic ICs

- 1 × 74HC04 – Hex Inverter IC
- Multiple 74HC08 – Quad 2-Input AND Gate ICs
- Multiple 74HC32 – Quad 2-Input OR Gate ICs

**Total Logic ICs: 18**

### Other Components

- 1 × 7-Segment Display
- 1 × DIP Switch (4-position)
- Resistors
- 1 × Power Supply
- Connecting Wires

## Circuit Diagram

![Hex to Seven-Segment Display Circuit](circuit.png)

## Working Principle

The circuit converts 4-bit binary input signals into corresponding hexadecimal values displayed on a Seven-Segment Display.

The DIP Switch provides four binary inputs, representing hexadecimal values from 0 to F.

The logic gates process these input combinations and generate the required output signals to control the seven display segments (a, b, c, d, e, f, and g).

### IC Functions

- **74HC04 (NOT Gate):** Generates inverted input signals.
- **74HC08 (AND Gate):** Performs AND operations to generate intermediate logic conditions.
- **74HC32 (OR Gate):** Combines logic conditions to generate segment control signals.

## Display Output

The circuit is designed to represent hexadecimal characters from 0 to F using a Seven-Segment Display.

## Tinkercad Simulation

You can view and interact with the Seven-Segment Display circuit using the link below:

[View Hex to Seven-Segment Display Circuit on Tinkercad](https://www.tinkercad.com/things/gXK3DUjMRiq-hex-to-7-segment-using-basic-gate)

## Tools Used

- Tinkercad
- Digital Logic ICs
- Seven-Segment Display
- DIP Switches
- Breadboard

---

**Project Category:** Digital Logic Design  
**Project Name:** Hexadecimal to Seven-Segment Display  
**Author:** Irfan Ahmmed Sayam