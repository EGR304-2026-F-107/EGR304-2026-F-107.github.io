---
title: Team Block Diagram
---

## Introduction

This block diagram shows how our team's three boards work together in a pick-and-place robotic arm system. Each board uses a Microchip PIC18F57Q43 Curiosity Nano and handles one primary function:

- **Arm Motion Control:** Drives a 6 V gearmotor through a FAN8100N H-bridge.
- **Gripper & Object Handling:** Controls the Kitronik Klaw Mk2 servo-operated gripper and measures gripping force using an FSR 402 force sensor and MCP6004 signal conditioning circuit.
- **User Controls & Safety:** Reads the emergency stop, start/pause button, and speed knob while controlling the status LEDs and buzzer.

The updated system uses a proposed shared eight-pin wiring harness rather than a daisy-chain connection through the Gripper board. The Gripper board now uses a single J2 eight-pin connector, eliminating the need for a second connector.

Pins 1–5 carry digital signals (SAFE_OK, RUN_REQ, GRIP_CMD, OBJ_HELD, and ARM_IN_POS), pins 6–7 carry analog signals (SPEED_SET and GRIP_FORCE), and pin 8 provides a common ground.

The Gripper board uses an external 9 V DC power supply and an L7805 voltage regulator to provide a regulated 5 V supply. The grip force signal is conditioned by the MCP6004 and scaled through a resistive voltage divider to approximately 0–3.2 V.

Individual testing of the Gripper board has successfully verified the force sensor, signal conditioning circuit, microcontroller sensor reading, debug LED, and all eight team interface pins. Team-wide voltage compatibility and integrated operation remain to be verified.

## Research Question

* With only have 8-pin connectors. How to divide functionality across the team in a way that minimizes interconnections between teammates?
* Does the system layout ensure each teammate meets minimum project requirements?
* What are the risks to the current system if lose a teammate? How to de-risk the system design by grouping and/or distributing similar functions between teammates?

## Images

[![Updated Team Block Diagram](image/Team107_Updated_Block_Diagram.png)](image/Team107_Updated_Block_Diagram.png)

**Figure 1:** Updated Team 107 block diagram showing the single-connector gripper subsystem and proposed shared eight-pin team interface.


**Figure 1:** Updated Team 107 block diagram showing the single-connector gripper subsystem and proposed shared eight-pin team interface.


## Team Connection Tables

The updated system uses a proposed shared eight-pin wiring harness to connect the Arm Motion Control, Gripper & Object Handling, and User Controls & Safety subsystems.

Each subsystem uses one team interface connector. The Gripper board uses J2, eliminating the original second connector and internal pass-through arrangement. Corresponding signals will be connected through the external wiring harness.

### Table 1: Shared Team Interface

| Pin | Signal | Source | Destination | Type | Description |
|---|---|---|---|---|---|
| 1 | SAFE_OK | User (RD0) | Arm (RD0), Gripper (RD0) | Digital | HIGH = safe to operate; LOW = stop motion |
| 2 | RUN_REQ | User (RD1) | Arm (RD1), Gripper (RD1) | Digital | Start or pause request |
| 3 | GRIP_CMD | Arm (RD2) | Gripper (RD2) | Digital | HIGH = close gripper; LOW = open gripper |
| 4 | OBJ_HELD | Gripper (RD3) | Arm (RD3), User (RD3) | Digital | Indicates that the grip force threshold has been reached |
| 5 | ARM_IN_POS | Arm (RD4) | Gripper (RD4), User (RD4) | Digital | Indicates that the arm has reached its target position |
| 6 | SPEED_SET | User (RA2, DAC1) | Arm (RA1), Gripper (RA1) | Analog | Speed request, nominally 0–3.3 V |
| 7 | GRIP_FORCE | Gripper (MCP6004 and voltage divider) | User (RA1) | Analog | Measured grip force, approximately 0–3.2 V |
| 8 | GND | Common ground | All subsystems | Ground | Shared electrical reference |

### Table 2: Gripper Connector Verification

| J2 Pin | Signal | Gripper Connection | Verification Method | Result |
|---|---|---|---|---|
| 1 | SAFE_OK | RD0 | Digital HIGH and LOW input test | Passed |
| 2 | RUN_REQ | RD1 | Digital HIGH and LOW input test | Passed |
| 3 | GRIP_CMD | RD2 | Digital HIGH and LOW input test | Passed |
| 4 | OBJ_HELD | RD3 | Output voltage measured during force sensor operation | Passed |
| 5 | ARM_IN_POS | RD4 | Digital HIGH and LOW input test | Passed |
| 6 | SPEED_SET | RA1 | Analog loopback and ADC threshold test | Passed |
| 7 | GRIP_FORCE | Resistive voltage divider | Analog output voltage measurement | Passed |
| 8 | GND | PCB ground | Continuity test | Passed |

All eight Gripper connector pins have passed independent bench testing.

### Electrical Compatibility

The original team interface was designed for 3.3 V logic. The manufactured Gripper PCB operates from a regulated 5 V supply. Digital input thresholds and output voltage compatibility must be verified before connecting the three subsystems. Level-shifting circuitry may be required.

The shared wiring harness and full team communication remain pending integration testing.

The meaning and timing of each signal are described on the Message Structure page.
## Results

1. **Minimized interconnections:** The system is divided into three independent subsystems. Five digital signals, two analog signals, and a common ground are shared through an eight-pin team interface.

2. **Subsystem functionality:**
    - The Arm Motion Control board uses a DC gearmotor, H-bridge, and PWM control.
    - The Gripper & Object Handling board uses a servo, FSR 402 force sensor, MCP6004 signal conditioning circuit, and ADC.
    - The User Controls & Safety board uses an emergency stop, buttons, speed knob, status LEDs, and buzzer.

3. **Gripper subsystem verification:** The manufactured Gripper PCB has successfully passed independent bench testing of its power supply, force sensor, signal conditioning circuit, microcontroller sensor reading, debug LED, and all eight team interface pins.

4. **Improved modularity:** The Gripper board now uses a single J2 connector instead of two connectors. A proposed external shared wiring harness replaces the original internal pass-through arrangement.

5. **Remaining integration risks:**
    - Loss of the User Controls & Safety board prevents normal safety and operating commands.
    - Loss of the Arm Motion Control board prevents arm movement.
    - Loss of the Gripper board prevents object handling.
    - Differences in subsystem operating voltages must be resolved before connecting the boards.

Independent subsystem testing reduces integration risks by allowing each teammate to verify hardware and software functionality before connecting the complete system.


## Design Decision-Making Process

### Division of Subsystems

The robotic arm is divided into Arm Motion Control, Gripper & Object Handling, and User Controls & Safety. This allows each teammate to independently develop, manufacture, program, and test their subsystem.

### Eight-Pin Parallel Interface

An eight-pin parallel interface was selected instead of serial communication because each signal has a dedicated connection. This simplifies troubleshooting and allows digital and analog signals to be verified using a multimeter, oscilloscope, or debug LED.

### Single Gripper Connector

The original Gripper design included two connectors to support a daisy-chain arrangement. The manufactured Gripper PCB uses a single J2 eight-pin connector.

A shared external wiring harness is proposed to connect the three subsystems without requiring internal pass-through connections on the Gripper PCB.

### Independent Power Supplies

Each subsystem has its own power circuitry to support independent operation and testing.

The Gripper PCB uses an external 9 V DC supply and an L7805 regulator to provide a regulated 5 V supply. All subsystems will share a common ground through pin 8 of the team interface.

Digital voltage compatibility must be verified before connecting the subsystems.

### Grip Force Signal Conditioning

The FSR 402 measures pressure applied to the gripper. The MCP6004 conditions the sensor signal before it is read by the PIC ADC.

A resistive voltage divider scales the conditioned signal to approximately 0–3.2 V for the GRIP_FORCE output. This replaces the originally proposed DAC-based output.

### Hardware Verification

Individual connector testing was performed using controlled HIGH and LOW inputs, analog loopback testing, voltage measurements, and ground continuity measurements.

All eight pins of the Gripper interface passed independent bench testing. Full system integration remains to be completed.


## How the block diagram meets the product requirements

| Requirement | How the architecture addresses it |
|---|---|
| PR-01 Pick-and-place sequence | ARM_IN_POS, GRIP_CMD, and OBJ_HELD coordinate the proposed arm and gripper sequence. |
| PR-02 / PR-04 Repeatable, stable motion | The Arm board uses a regulated motor supply and PWM speed control. |
| PR-03 / PR-08 Gripper control | The servo and FSR 402 provide the hardware required for gripping and force feedback. |
| PR-07 / PR-16 Programmable movement | Firmware and SPEED_SET provide the intended movement and speed commands. |
| PR-10 / PR-11 Modular, expandable | Independent PCBs and a shared eight-pin interface support modular subsystem development. |
| PR-12 Stop motion | SAFE_OK provides the intended safety command. Integrated stop behavior remains to be verified. |
| PR-14 Electrical limits | Independent regulated supplies and voltage compatibility checks support safe electrical operation. |
| PR-15 Beginner accessibility | Dedicated subsystem functions, debug LEDs, and accessible connectors simplify testing and troubleshooting. |

## Conclusions and Future Work

The updated block diagram represents the current hardware architecture of Team 107's Simple Educational Robotic Arm.

The Gripper & Object Handling subsystem has been manufactured and independently tested. The updated design uses a single eight-pin J2 connector, an external regulated power supply, and an analog grip force output generated through a resistive voltage divider.

All eight Gripper interface pins have passed individual bench testing.

Future work includes:

- Verifying servo PWM and physical gripper movement.
- Implementing automatic gripping and releasing.
- Confirming voltage compatibility between all three subsystems.
- Implementing and testing the proposed shared wiring harness.
- Verifying emergency stop and safety behavior.
- Demonstrating communication between all three subsystems.
- Completing the Team System Verification demonstration.

The block diagram and connection tables will be updated as necessary following integrated system testing and instructor feedback.


## Resources

- [Updated Team Block Diagram (PNG)](image/Team107_Updated_Block_Diagram.png)
- [Editable Draw.io File](image/Team107_Updated_Block_Diagram.drawio)
- [Complete Block Diagram ZIP Package](image/Team107_Updated_Block_Diagram.zip)



