# Embedded Irrigation Controller

> Embedded firmware in C for an STM32 F401RE running a 24-hour autonomous 3-zone irrigation cycle, with UART terminal setup, PWM motor control, and interrupt-driven RPM measurement.

Built for **ECE 298 — Instrumentation and Prototyping Laboratory** at the University of Waterloo. Designed and prototyped over a single academic term.

## Overview

A controller for a terraced vineyard irrigation system. A central reservoir is filled from an underground spring via an inlet pipe, then water is distributed to three irrigation zones at different elevations (25ft, 50ft, 60ft HEAD), each requiring different pump speeds and pressures. The system runs autonomously over a 24-hour cycle, simulated at 300× real-time speed.

## Features

- **24-hour autonomous irrigation cycle** with a scaled internal clock (300× real-time)
- **Two operating modes**: SETUP (UART terminal configuration) and RUN (autonomous execution)
- **3-zone water distribution** with per-zone pump speed and timing control
- **Bidirectional UART** terminal interface for configuration and hourly status reporting
- **PWM motor control** for both the DC pump motor and the servo-driven zone selector
- **Interrupt-driven RPM measurement** via a slotted optical encoder
- **Ultrasonic depth sensing** for reservoir water level via the HC-SR04 and STM32 timer peripheral
- **Manual override** via ADC-read potentiometer for pump speed
- **Visual feedback** via RGB LED (color-coded per zone), seven-segment depth display, and onboard Nucleo LEDs
- **Safety logic**: motor kill-switch and visual alarm when the reservoir hits 0% depth

## Hardware

| Component | Description |
|-----------|-------------|
| **MCU** | STM32 Nucleo-F401RE (ARM Cortex-M4) |
| **Motor driver** | L9110 H-Bridge for DC pump motor |
| **Servo** | PWM-controlled, drives zone/inlet selector |
| **Depth sensor** | HC-SR04 ultrasonic, read via timer peripheral |
| **RPM sensor** | Slotted optical encoder, interrupt-driven pulse counting |
| **Potentiometer** | ADC-read manual speed control |
| **Display** | Seven-segment depth indicator + RGB status LED |
| **Input** | B1 user push-button for mode switching |

All interfaces use 3.3V/5V signal voltage translation buffers between the STM32 and external 5V devices.

## Software Architecture

- Written in **C** using **STM32 CubeIDE** with HAL drivers
- Two-mode state machine (SETUP ↔ RUN) with B1 button transition
- Custom scaled-clock module: simulation time runs 300× faster than real time, while RPM calculations use real-time intervals
- Hourly status reporting via UART terminal: wall-clock hour, active zone/inlet, motor speed (% PWM), measured RPM, reservoir depth (%)
- Interrupt-driven peripherals: timer capture for ultrasonic distance, GPIO interrupts for encoder pulse counting and button input
- Direction reversal between inlet filling and zone irrigation

## Hardware Design

Full prototype designed in **Proteus EDA**:

- Complete schematic with all components, interfaces, and voltage translation buffers
- PCB layout with component placement and copper routing
- Component selection from manufacturer datasheets for pin planning, electrical specs, and interface compatibility

## Project Context

This was Project 1 for ECE 298 (Spring 2026), a hands-on instrumentation and prototyping course covering embedded firmware, peripheral driver development, schematic capture, PCB layout, and datasheet interpretation. Final deliverables included a working feasibility demo on the Nucleo-F401RE and a complete Proteus schematic + PCB layout.
