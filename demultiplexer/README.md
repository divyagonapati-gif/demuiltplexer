# 1-to-4 Demultiplexer Using Verilog HDL

## Description

This project implements a 1-to-4 Demultiplexer using Verilog HDL. A demultiplexer is a combinational logic circuit that transfers a single input signal to one of four output lines based on the select input.

The design contains:
- One data input
- Two select lines
- Four output lines

The select lines determine which output receives the input data while all other outputs remain LOW.

## Features

- Combinational logic design
- 1 input and 4 output lines
- Two-bit select control
- Simple Verilog implementation
- Simulation using Icarus Verilog and GTKWave

## Truth Table

| Select | Input | Output |
|--------|-------|--------|
|00|D|Y0 = D|
|01|D|Y1 = D|
|10|D|Y2 = D|
|11|D|Y3 = D|

## Block Diagram
