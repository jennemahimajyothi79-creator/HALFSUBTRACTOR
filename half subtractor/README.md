# Half Subtractor using Verilog

## Overview

This project implements a 1-bit Half Subtractor using Verilog HDL. A Half Subtractor subtracts one binary bit (B) from another (A) and produces two outputs: Difference and Borrow.

## Features

- Verilog HDL implementation
- Testbench for functional verification
- Simulation waveform generation
- Truth table and documentation
- Beginner-friendly digital logic project

## Project Structure

```
Half-Subtractor/
├── src/
├── testbench/
├── simulation/
├── docs/
└── README.md
```

## Logic Equations

Difference = A ^ B

Borrow = (~A) & B

## Truth Table

| A | B | Difference | Borrow |
|---|---|------------|--------|
|0|0|0|0|
|0|1|1|1|
|1|0|1|0|
|1|1|0|0|

## How to Run

Compile:

```bash
iverilog -o half_subtractor src/half_subtractor.v testbench/half_subtractor_tb.v
```

Run:

```bash
vvp half_subtractor
```

Generate waveform:

```bash
gtkwave half_subtractor.vcd
```

## Simulation Result

The testbench verifies all four possible input combinations. The generated waveform confirms the correctness of the Difference and Borrow outputs.

## Author

Your Name