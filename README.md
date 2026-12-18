# I2C Master–Slave RTL Design and Verification

A SystemVerilog implementation of an I2C master–slave communication system with a class-based, constrained-random verification environment. The project demonstrates serial communication, FSM-based RTL design, clock division, bidirectional data transfer and automated reference-model checking.

## Key Features

- Separate master and slave controllers, each implemented using a **9-state FSM**.
- **7-bit addressing** and **8-bit single-byte read/write transactions**.
- START, STOP, ACK and final-read NACK handling.
- Four-phase timing logic with a **400:1 clock division ratio** for a nominal 100 kHz I2C bus from a 40 MHz system clock.
- **128 × 8-bit (128-byte) slave memory**, initialized with its address values.
- Class-based SystemVerilog testbench with **20 configured constrained-random transactions** and equal read/write randomization weights.
- Automated read-data comparison using an independent memory-based scoreboard.
