---
title: Message Structure
---

## Introduction

Team 107's robotic arm uses an eight-pin parallel communication interface rather than serial messages. Each signal has a dedicated wire and one designated driver.

The interface connects the User Controls & Safety, Arm Motion Control, and Gripper & Object Handling subsystems.

The manufactured Gripper PCB uses a single J2 eight-pin connector. A shared external wiring harness is proposed to replace the original daisy-chain arrangement.

The interface consists of five digital signals, two analog signals, and a common ground.

This page defines the signal assignments, electrical requirements, and proposed communication sequence for a complete pick-and-place cycle.

All eight Gripper interface pins have passed independent bench testing. Integrated communication and automatic actuator operation remain pending verification.
 The [Process Diagram](08-Process%20Diagram.md) shows the same cycle from each board's point of view.

## Signal Definitions

Each team interface signal has one designated driver and one or more receivers.

| Pin | Signal | Type | Driver | Receiver(s) | HIGH or increasing voltage | LOW or decreasing voltage |
|---|---|---|---|---|---|---|
| 1 | SAFE_OK | Digital | User RD0 | Arm RD0, Gripper RD0 | Permission to operate | Stop request |
| 2 | RUN_REQ | Digital | User RD1 | Arm RD1, Gripper RD1 | Start or continue | Pause request |
| 3 | GRIP_CMD | Digital | Arm RD2 | Gripper RD2 | Close gripper | Open gripper |
| 4 | OBJ_HELD | Digital | Gripper RD3 | Arm RD3, User RD3 | Grip threshold reached | Grip not detected |
| 5 | ARM_IN_POS | Digital | Arm RD4 | Gripper RD4, User RD4 | Arm at target | Arm not at target |
| 6 | SPEED_SET | Analog | User RA2 DAC | Arm RA1, Gripper RA1 | Higher speed request | Lower speed request |
| 7 | GRIP_FORCE | Analog | Gripper voltage divider | User RA1 | Higher sensor reading | Lower sensor reading |
| 8 | GND | Ground | Common ground | All subsystems | Common electrical reference | Common electrical reference |

The SPEED_SET signal has a proposed range of 0–3.3 V.

The GRIP_FORCE signal has a measured range of approximately 0–3.2 V and is generated directly by the MCP6004 output through a 10 kOhm and 18 kOhm resistive voltage divider.

The Gripper firmware reads all five incoming digital and analog control signals and updates OBJ_HELD using the force sensor measurements.

The behavior of disconnected inputs must be verified before system integration.


### Electrical Rules

- Each team interface signal must have only one designated output driver.
- All three subsystems must share a common electrical ground through pin 8.
- Connector pin numbers and signal assignments must be verified before connecting the boards.
- Wiring changes must be performed with subsystem power disconnected.
- The manufactured Gripper PCB operates from a regulated 5 V supply.
- The other subsystems were originally documented as operating with 3.3 V logic.
- Digital voltage compatibility and input thresholds must be verified before integration.
- Level-shifting circuitry may be required to safely connect 5 V and 3.3 V digital signals.
- Input pull-down resistors and disconnected-wire behavior must be verified on each manufactured PCB.
- Incorrect wiring or incompatible voltage levels may damage the microcontrollers.
- The GRIP_FORCE analog output is scaled to approximately 0–3.2 V through a resistive voltage divider.

The Gripper interface has passed independent bench testing. The proposed shared wiring harness must not be connected until electrical compatibility has been confirmed.


## Message Sequence

[![Updated Message Sequence](image/Team107_Updated_Message_Sequence.png)](image/Team107_Updated_Message_Sequence.png)

**Figure 1:** Updated proposed signal sequence for one complete pick-and-place cycle using the single J2 Gripper connector and proposed shared eight-pin wiring harness. Integrated operation and safety behavior remain pending verification.

## Handshake Rules

The following rules describe the proposed integrated operating sequence.

1. **Safety permission:** SAFE_OK must be HIGH before commanded actuator movement is permitted. A LOW signal requests the system to stop.

2. **Operating request:** The User board controls RUN_REQ. The Arm and Gripper boards receive this signal.

3. **Arm control:** The Arm board leads the pick-and-place sequence and is the designated driver of GRIP_CMD and ARM_IN_POS.

4. **Gripper control:** The proposed Gripper firmware closes or opens the claw according to GRIP_CMD when the arm is in position and operating conditions permit movement.

5. **Force detection:** The Gripper firmware averages 16 ADC samples from the FSR 402 sensor. OBJ_HELD becomes HIGH at 1500 ADC counts and returns LOW at or below 1300 ADC counts.

6. **Object handling:** The Arm board waits for OBJ_HELD before carrying an object. Grip timeout and retry behavior remain pending implementation and verification.

7. **Force reporting:** GRIP_FORCE continuously provides the conditioned sensor voltage through the hardware voltage divider.

8. **Restart:** Following a safety stop, restarting should require a deliberate Start command.

9. **Analog signals:** SPEED_SET provides the requested arm speed. GRIP_FORCE provides force sensor information to the User board. Neither analog signal should independently initiate movement.

The Gripper sensor readings, threshold logic, and individual interface signals have passed bench testing.

Automatic actuator responses, timeout handling, and integrated safety behavior remain pending verification.


## Example: One Cycle on the Wires

The following table represents the proposed integrated communication sequence.

| Step | SAFE_OK | RUN_REQ | ARM_IN_POS | GRIP_CMD | OBJ_HELD | Expected behavior |
|---|---|---|---|---|---|---|
| Idle | 1 | 0 | 0 | 0 | 0 | Waiting for Start |
| Start | 1 | 1 | 0 | 0 | 0 | Arm moving to pick |
| At pick | 1 | 1 | 1 | 1 | 0 | Gripper closing |
| Gripped | 1 | 1 | 1 | 1 | 1 | Grip threshold reached |
| Carrying | 1 | 1 | 0 | 1 | 1 | Arm moving to place |
| At place | 1 | 1 | 1 | 0 | 1 | Gripper opening |
| Released | 1 | 1 | 1 | 0 | 0 | Cycle complete |
| E-stop | 0 | 0 | X | X | X | Safety stop requested |

X indicates a signal state that is not specified in this example.

This table describes the intended signal sequence rather than measured integrated system results.

### Verification Status

- All eight Gripper interface pins: independently tested.
- Grip detection and release thresholds: bench tested.
- GRIP_FORCE analog output: bench tested.
- Physical servo movement: pending.
- Automatic gripping and releasing: pending.
- Voltage compatibility: pending.
- Complete team handshake: pending.
- Emergency stop response: pending.


## Resources

- [Updated Message Sequence (PNG)](image/Team107_Updated_Message_Sequence.png)
- [Editable Mermaid Source (MMD)](image/Team107_Updated_Message_Sequence.mmd)
- [Complete Message Sequence Source Package (ZIP)](image/Team107_Updated_Message_Sequence_source.zip)

The Mermaid source file can be edited at [Mermaid Live](https://mermaid.live/).
