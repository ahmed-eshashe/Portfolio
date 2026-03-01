# Custom Arduino UNO-Compatible PCB

This repository contains the complete Altium Designer project for a custom-designed PCB that is fully compatible with the Arduino UNO. This project demonstrates skills in schematic design, multi-sheet project organization, and PCB layout, resulting in a manufacturable and functional Arduino clone.

## Project Overview

The goal of this project was to replicate the core functionality of the popular Arduino UNO platform on a custom-designed board. This involved designing the schematic, laying out the PCB, and organizing the project in a modular way. The final design is a testament to understanding the underlying hardware of one of the most popular development boards in the world.

## Key Features

*   Fully compatible with the Arduino UNO R3 form factor and pinout.
*   Onboard ATmega328P microcontroller, the same as a standard UNO.
*   USB connectivity for programming and serial communication via an ATmega16U2.
*   Standard 6-pin ICSP header for direct programming.
*   Onboard 5V and 3.3V voltage regulators.
*   User-controllable LED on pin 13.

## Hardware Components

| Component              | Part Number       | Description                                      |
| ---------------------- | ----------------- | ------------------------------------------------ |
| Main Microcontroller   | ATmega328P-PU     | The main processor, runs Arduino sketches.       |
| USB-to-Serial          | ATmega16U2-MUR    | Manages USB communication and programming.       |
| Crystal Oscillator     | 16MHz             | Provides the clock signal for the ATmega328P.    |
| Voltage Regulator      | (Not Specified)   | Provides stable 5V and 3.3V power to the board.  |

## Project Structure

The project is organized in a hierarchical/multi-sheet structure within Altium Designer:

*   **Main.SchDoc**: The top-level schematic sheet that connects all the modules.
*   **ATMEGA328P-PU.SchDoc**: Schematic for the main microcontroller and its supporting components.
*   **ATMEGA16U2-MUR.SchDoc**: Schematic for the USB-to-serial converter.
*   **Power.SchDoc**: The power supply and regulation circuitry.
*   **connectors.SchDoc**: Pin headers and connectors for shields and peripherals.
*   **LEDs.SchDoc**: Indicator LEDs.
*   **SAMEH_PCB.PcbDoc**: The final PCB layout file.

## Technologies Used

*   **CAD Software**: Altium Designer
*   **Hardware**:
    *   Atmel ATmega328P-PU Microcontroller
    *   Atmel ATmega16U2-MUR Microcontroller