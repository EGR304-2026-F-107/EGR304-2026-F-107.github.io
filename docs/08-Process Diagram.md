---
title: Process Diagram
---

## Introduction

The process diagram shows the proposed pick-and-place operating sequence across Team 107's three subsystems: User Controls & Safety (Dunyue Yang), Arm Motion Control (Yixiang Ren), and Gripper & Object Handling (Canyon Miller).

Each subsystem uses an independent PIC18F57Q43 Curiosity Nano and communicates through an eight-pin parallel interface.

The manufactured Gripper PCB uses a single J2 connector. A shared external wiring harness is proposed to replace the original daisy-chain arrangement.

The signal definitions are provided on the Message Structure page, and the firmware implementation is described on the Software Proposal page.

Independent Gripper sensor and interface testing has been completed. Automatic servo operation and the complete pick-and-place sequence remain pending verification.
 Arrows between columns are changes on the 8-pin jumper-wire link; the exact signals are defined on the [Message Structure](09-Message%20Structure.md) page, and the firmware behind each box is described in the [Software Proposal](07-Software%20Proposal.md).

## Research Question

How can three independent microcontrollers communicate through an eight-pin parallel interface to coordinate a safe and repeatable pick-and-place cycle?

The process diagram describes which subsystem performs each action, which signals are transmitted, and how the receiving subsystem responds.

The proposed sequence also includes safety checks, force feedback, and fault handling. These functions will be evaluated during integrated system testing.


## Process Diagram

![Team 107 process diagram](image/Team107_Process_Diagram.png)
**Figure 1:** Proposed process diagram for one complete pick-and-place cycle (click to enlarge). Automatic actuator movement, fault handling, and integrated safety responses remain pending verification.

## How to Read the Diagram

The following steps describe the proposed integrated operating sequence.

1. **Power-up:** Each board initializes its MCC-configured peripherals and establishes safe startup conditions before actuator movement.

2. **Start:** The User board sets SAFE_OK = 1 when operating conditions are safe. Pressing Start sets RUN_REQ = 1. The speed knob provides the SPEED_SET analog signal.

3. **Move to pick:** The Arm board drives the joint forward using PWM on RC4. After completing the programmed movement, it sets ARM_IN_POS = 1 and GRIP_CMD = 1.

4. **Grip:** The Gripper board checks the operating commands and closes the servo-operated claw. The FSR 402 measures gripping force through the MCP6004 signal conditioning circuit.

5. **Force detection:** The Gripper firmware averages 16 ADC samples. OBJ_HELD becomes HIGH when the reading reaches 1500 ADC counts and returns LOW when the reading falls to or below 1300 counts. These preliminary thresholds provide hysteresis.

6. **Force reporting:** The GRIP_FORCE signal is generated through a resistive voltage divider, producing approximately 0–3.2 V for the User board.

7. **Move to place:** After detecting OBJ_HELD, the Arm board clears ARM_IN_POS and moves toward the place position using reverse PWM on RC5. At the place position, it sets ARM_IN_POS = 1 and GRIP_CMD = 0.

8. **Release:** The Gripper opens, and OBJ_HELD returns LOW when the measured force reaches the release threshold. The User board records the completed cycle.

9. **Repeat:** The sequence repeats while RUN_REQ remains HIGH and safety conditions are satisfied.

10. **Stop path:** When SAFE_OK becomes LOW, the proposed system stops commanded actuator movement and activates the User board's warning indicators. Restarting should require a deliberate Start command.

The Gripper sensor measurements, threshold logic, and interface signals have passed independent bench testing. Automatic gripping, releasing, timeout handling, and safety responses remain pending implementation and verification.


## Results

### Subsystem Architecture

The system is divided into three independently developed subsystems:

- **Arm Motion Control:** DC gearmotor, FAN8100N H-bridge, and PWM motor control.
- **Gripper & Object Handling:** Kitronik Klaw Mk2 servo, FSR 402 force sensor, MCP6004 signal conditioning circuit, and PIC ADC.
- **User Controls & Safety:** Emergency stop, Start/Pause button, speed knob, status LEDs, and buzzer.

### Team Communication

The eight-pin parallel interface consists of five digital signals, two analog signals, and a common ground.

The manufactured Gripper PCB uses a single J2 connector. A proposed external shared wiring harness replaces the original internal pass-through arrangement.

Each signal has one designated driver and one or more receivers.

### Completed Gripper Verification

The following functions have passed independent bench testing:

- FSR 402 force sensor operation.
- MCP6004 signal conditioning.
- ADC measurements and grip detection thresholds.
- Debug LED operation.
- OBJ_HELD digital output.
- GRIP_FORCE analog output.
- SAFE_OK, RUN_REQ, GRIP_CMD, and ARM_IN_POS digital inputs.
- SPEED_SET analog input.
- J2 ground continuity.

All eight Gripper team interface pins have passed individual bench testing.

### System Risks and Mitigation

- Loss of the User board prevents normal operating and safety commands.
- Loss of the Arm board prevents normal arm movement.
- Loss of the Gripper board prevents normal object handling.
- Missing or disconnected signals require verified fail-safe input behavior.
- Differences between 3.3 V and 5 V logic levels require electrical compatibility checks before integration.

Independent subsystem testing, dedicated signal connections, accessible connectors, and debug indicators help reduce integration risks.

### Remaining Verification

- Servo pulse timing and physical movement.
- Automatic gripping and releasing.
- Force threshold calibration.
- Electrical compatibility between subsystems.
- Shared wiring harness operation.
- Emergency stop and fault handling.
- Complete pick-and-place demonstration.


## Resources

The diagram source (Mermaid `.mmd` file and exported PNG) is available as a [*Zip download*](image/Team107_Process_Diagram_source.zip). The `.mmd` file can be edited at [mermaid.live](https://mermaid.live).
