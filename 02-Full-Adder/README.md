# Full Adder Circuit

## Overview

A Full Adder is a combinational logic circuit used in digital electronics to perform the addition of three single-bit binary inputs. These inputs are A, B, and Carry-in (Cin). It produces two outputs: Sum and Carry-out (Cout).

## Objective

To design and simulate a Full Adder circuit using basic logic gates and ICs in Tinkercad.

## Components Used

- 74HC86 – Quad 2-Input XOR Gate IC
- 74HC08 – Quad 2-Input AND Gate IC
- 74HC32 – Quad 2-Input OR Gate IC
- 3 × Toggle Switches (Input A, B, and Cin)
- 2 × Resistors
- 2 × LEDs (Sum and Carry-out Indicators)
- 1 × Breadboard
- 1 × Power Supply
- Connecting Wires

## Circuit Diagram

![Full Adder Circuit](circuit.png)

## Logic Expressions

- **Sum:** A ⊕ B ⊕ Cin
- **Carry-out:** AB + Cin(A ⊕ B)

## Truth Table

| A | B | Cin | Sum | Cout |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

## Working Principle

The Full Adder performs binary addition using three input bits: A, B, and Cin.

- **74HC86 (XOR Gate):** Performs XOR operations to generate the Sum output.
- **74HC08 (AND Gate):** Performs AND operations to generate intermediate carry signals.
- **74HC32 (OR Gate):** Combines carry signals to produce the final Carry-out.

The circuit generates the Sum and Carry-out outputs according to the three binary inputs.

## Tinkercad Simulation

You can view and interact with the Full Adder circuit using the link below:

[View Full Adder Circuit on Tinkercad](https://www.tinkercad.com/things/3EWIj5oSwzb-full-adder)

## Tools Used

- Tinkercad
- Digital Logic ICs
- Breadboard

---

**Project Category:** Digital Logic Design  
**Project Name:** Full Adder  
**Author:** Irfan Ahmmed Sayam