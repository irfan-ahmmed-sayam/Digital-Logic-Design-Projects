# Full Subtractor Circuit

## Overview

A Full Subtractor is a combinational logic circuit used in digital electronics to perform the subtraction of two binary bits along with a Borrow-in (Bin). It has three inputs: A, B, and Bin, and produces two outputs: Difference and Borrow-out (Bout).

## Objective

To design and simulate a Full Subtractor circuit using basic logic gates and ICs in Tinkercad.

## Components Used

- 74HC86 – Quad 2-Input XOR Gate IC
- 74HC04 – Hex Inverter IC
- 74HC08 – Quad 2-Input AND Gate IC
- 74HC32 – Quad 2-Input OR Gate IC
- 3 × Toggle Switches (Input A, B, and Bin)
- 2 × Resistors
- 2 × LEDs (Difference and Borrow-out Indicators)
- 1 × Breadboard
- 1 × Power Supply
- Connecting Wires

## Circuit Diagram

![Full Subtractor Circuit](circuit.png)

## Logic Expressions

- **Difference:** A ⊕ B ⊕ Bin
- **Borrow-out:** A'B + A'Bin + BBin

## Truth Table

| A | B | Bin | Difference | Bout |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

## Working Principle

The Full Subtractor performs binary subtraction using three input bits: A, B, and Bin.

- **74HC86 (XOR Gate):** Performs XOR operations to generate the Difference output.
- **74HC04 (NOT Gate):** Inverts the required input signals.
- **74HC08 (AND Gate):** Generates intermediate borrow signals.
- **74HC32 (OR Gate):** Combines borrow signals to generate the final Borrow-out.

The circuit generates Difference and Borrow-out according to the three binary inputs.

## Tinkercad Simulation

You can view and interact with the Full Subtractor circuit using the link below:

[View Full Subtractor Circuit on Tinkercad](https://www.tinkercad.com/things/4Jy8zTAKXyG-full-subtractor)

## Tools Used

- Tinkercad
- Digital Logic ICs
- Breadboard

---

**Project Category:** Digital Logic Design  
**Project Name:** Full Subtractor  
**Author:** Irfan Ahmmed Sayam