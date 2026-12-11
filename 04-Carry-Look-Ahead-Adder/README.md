# Carry Look-Ahead Adder (CLA)

## Overview

A Carry Look-Ahead Adder (CLA) is a digital combinational circuit designed to perform fast binary addition. Unlike a conventional Ripple Carry Adder, it reduces carry propagation delay by calculating carry signals in advance using Generate and Propagate logic.

## Objective

To design and simulate a Carry Look-Ahead Adder circuit using digital logic ICs in Tinkercad.

## Components Used

- 2 × 74HC86 – Quad 2-Input XOR Gate IC
- 2 × 74HC08 – Quad 2-Input AND Gate IC
- 1 × 74HC32 – Quad 2-Input OR Gate IC
- 4 × SPST DIP Switches
- 5 × LEDs (Output Indicators)
- 5 × Resistors
- 1 × Breadboard
- 1 × Power Supply
- Connecting Wires

## Circuit Diagram

![Carry Look-Ahead Adder Circuit](circuit.png)

## Logic Expressions

- **Propagate:** P = A ⊕ B
- **Generate:** G = A · B
- **Sum:** S = P ⊕ Cin
- **Carry-out:** Cout = G + (P · Cin)

## Working Principle

The Carry Look-Ahead Adder improves addition speed by calculating carry signals using Generate and Propagate logic.

- **74HC86 (XOR Gate):** Generates Propagate signals and Sum outputs.
- **74HC08 (AND Gate):** Generates Generate and intermediate carry signals.
- **74HC32 (OR Gate):** Combines signals to produce carry outputs.

The circuit reduces the dependency on sequential carry propagation, making binary addition faster than a conventional Ripple Carry Adder.

## Tinkercad Simulation

You can view and interact with the Carry Look-Ahead Adder circuit using the link below:

[View Carry Look-Ahead Adder Circuit on Tinkercad](https://www.tinkercad.com/things/cqFeV1QukvW-cla)

## Tools Used

- Tinkercad
- Digital Logic ICs
- SPST DIP Switches
- Breadboard

---

**Project Category:** Digital Logic Design  
**Project Name:** Carry Look-Ahead Adder (CLA)  
**Author:** Irfan Ahmmed Sayam