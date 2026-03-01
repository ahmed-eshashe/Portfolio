# Low-Voltage & Safety Circuits for Formula Student

This repository contains the design files for the low-voltage and safety system of a Formula Student electric vehicle, developed as part of the **Cairo University Racing Team (CURT)**. The projects include the LVS1, LVS2, and BSPD boards. Below is a summary of the work and responsibilities associated with these projects.

---

## Work Summary – Cairo University Racing Team (CURT)

**Role: Low Voltage & Safety Systems Engineer**

As part of the Electrical Team at CURT, I was responsible for the design, development, and validation of critical low-voltage and safety PCBs for the Formula Student vehicle. My work focused on compliance with Formula Student (FS) safety rules, system reliability, and fail-safe operation.

### LVS1 & LVS2 Boards (Low Voltage System Boards)

The **LVS1 and LVS2** boards were responsible for managing and distributing the vehicle’s 12V low-voltage power system, which powers control units, sensors, actuators, and safety circuits. My responsibilities included power distribution design, signal conditioning, safety/redundancy implementation, and PCB design/validation.

### BSPD Board (Brake System Plausibility Device)

The **BSPD** is a critical safety board mandated by Formula Student rules to detect unsafe conditions related to braking and motor power. Its objective is to shut down the traction system if the vehicle detects simultaneous braking and throttle application beyond defined thresholds. My responsibilities included plausibility logic design, signal processing, shutdown system integration, and compliance testing.

---

## Project Files & Technologies

The Altium Designer project files for all three boards can be found in their respective directories.

### 1. BSPD (Brake System Plausibility Device)
*   **Directory**: `BSPD/`
*   **Project File**: `BSPD.PrjPcb`
*   **Description**: Contains the schematics and PCB layout for the BSPD safety circuit.

### 2. LVS1 (Low Voltage System Board 1)
*   **Directory**: `LVS1/`
*   **Project File**: `LVS1/PCB/LVS1_BOARD_SAMEH.PrjPcb`
*   **Description**: The first of the two low-voltage system boards.

### 3. LVS2 (Low Voltage System Board 2)
*   **Directory**: `LVS2/`
*   **Project File**: `LVS2/PCB/LVS_Board2.PrjPcb`
*   **Description**: The second low-voltage system board.

### Technologies Used
*   **CAD Software**: Altium Designer
*   **Core Skills**: Automotive Electronics, Safety-Critical Systems (ISO 26262 concepts), PCB Design, Power Distribution, Signal Integrity, System Validation, Formula Student Rules Compliance.
