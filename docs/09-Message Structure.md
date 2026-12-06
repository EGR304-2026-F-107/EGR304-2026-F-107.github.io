---
title: Message Structure
---

## Introduction

Team 107's robotic arm uses an eight-pin parallel communication interface rather than serial messages. Each signal has a dedicated wire and one designated driver.

The interface connects the User Controls & Safety, Arm Motion Control, and Gripper & Object Handling subsystems.

The manufactured Gripper PCB uses a single J2 eight-pin connector. In the final system the three team headers are wired pin-for-pin to a breadboard used as a shared eight-wire bus, replacing the original daisy-chain arrangement.

The interface consists of five digital signals, two analog signals, and a common ground.

This page defines the signal assignments, the electrical rules, and the communication sequence used in the final system for a complete pick-and-place cycle.

All eight Gripper interface pins passed independent bench testing, and the complete handshake between the three boards passed the Team System Verification.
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

The SPEED_SET signal has a range of 0–3.3 V. The User firmware limits its DAC so it stays below about 3.2 V, and the Arm board maps it to 35–100 % motor duty. 0 V means slowest, not stopped.

The GRIP_FORCE signal has a measured range of approximately 0–3.2 V and is generated directly by the MCP6004 output through a 10 kOhm and 18 kOhm resistive voltage divider.

The Gripper firmware reads all five incoming digital and analog control signals and updates OBJ_HELD using the force sensor measurements.

The Arm board has 10 kΩ pull-downs on SAFE_OK, RUN_REQ and OBJ_HELD, so a disconnected wire reads 0, which it treats as stop.


### Electrical Rules

- Each team interface signal must have only one designated output driver.
- All three subsystems must share a common electrical ground through pin 8.
- Connector pin numbers and signal assignments are checked against the connection tables before the boards are connected.
- Wiring changes must be performed with subsystem power disconnected.
- The manufactured Gripper PCB operates from a regulated 5 V supply.
- The other subsystems were originally documented as operating with 3.3 V logic.
- The Gripper board's 5 V OBJ_HELD output reaches the 3.3 V boards through a **1.3 kΩ series resistor**, which limits the current into their input protection diodes to about 1 mA.
- The 3.3 V outputs of the Arm and User boards are read correctly by the Gripper board's 5 V inputs.
- Each signal is held as a level, never sent as a pulse. The Arm board debounces its inputs for 10 ms.
- Incorrect wiring or incompatible voltage levels may damage the microcontrollers.
- The GRIP_FORCE analog output is scaled to approximately 0–3.2 V through a resistive voltage divider.

With these rules in place, the three boards were connected and verified together in the Team System Verification.


## Message Sequence

[![Updated Message Sequence](image/Team107_Updated_Message_Sequence.png)](image/Team107_Updated_Message_Sequence.png)

**Figure 1:** Signal sequence for one complete pick-and-place cycle in the final system, using the single J2 Gripper connector and the shared eight-wire bus.

## Handshake Rules

The following rules describe the final operating sequence, as implemented in each board's firmware.

1. **Safety permission:** SAFE_OK must be HIGH before commanded actuator movement is permitted. A LOW signal requests the system to stop.

2. **Operating request:** The User board controls RUN_REQ. The Arm and Gripper boards receive this signal.

3. **Arm control:** The Arm board leads the pick-and-place sequence and is the designated driver of GRIP_CMD and ARM_IN_POS.

4. **Gripper control:** The Gripper firmware keeps the servo disabled until SAFE_OK, RUN_REQ, ARM_IN_POS and GRIP_CMD are all HIGH.
    * It then closes the claw slowly while GRIP_CMD = 1 and ARM_IN_POS = 1, and opens it when GRIP_CMD = 0 at a position.
    * It holds its position while ARM_IN_POS = 0 (arm travelling), or when SAFE_OK or RUN_REQ is LOW.

5. **Force detection:** The Gripper firmware averages 16 ADC samples from the FSR 402 sensor. OBJ_HELD becomes HIGH at 400 ADC counts and returns LOW at or below 300 ADC counts. These thresholds are in the final firmware; the proposal used 1500 / 1300.

6. **Object handling:** The Arm board waits for OBJ_HELD before carrying an object.
    * If OBJ_HELD does not arrive within 3 s, it clears GRIP_CMD, waits 1 s and retries once, then goes to FAULT.
    * While RUN_REQ = 0 these timeouts stop counting, because the gripper is holding still.

7. **Force reporting:** GRIP_FORCE continuously provides the conditioned sensor voltage through the hardware voltage divider.

8. **Restart:** Following a safety stop, the User board clears RUN_REQ, and the Arm board waits for a new 0 → 1 edge on RUN_REQ, which is a deliberate Start press.

9. **Analog signals:** SPEED_SET provides the requested arm speed. GRIP_FORCE provides force sensor information to the User board. Neither analog signal should independently initiate movement.

The Gripper sensor readings, threshold logic and interface signals passed bench testing. The actuator responses, timeout handling and E-stop behavior were shown in the Team System Verification.


## Example: One Cycle on the Wires

The following table shows the communication sequence of the final system.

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

This is the sequence the three boards ran in the Team System Verification.

### Verification Status

- All eight Gripper interface pins: independently tested.
- Grip detection and release thresholds: bench tested.
- GRIP_FORCE analog output: bench tested.
- Physical servo movement: verified. The servo first turned the wrong way because of how it was mounted on the claw.
- Automatic gripping and releasing: verified in the Team System Verification.
- Voltage compatibility: resolved with a 1.3 kΩ series resistor on OBJ_HELD.
- Complete team handshake: verified in the Team System Verification.
- Emergency stop response: verified. The arm motor stops and the gripper holds.


## Resources

- [Updated Message Sequence (PNG)](image/Team107_Updated_Message_Sequence.png)
- [Editable Mermaid Source (MMD)](image/Team107_Updated_Message_Sequence.mmd)
- [Complete Message Sequence Source Package (ZIP)](image/Team107_Updated_Message_Sequence_source.zip)

The Mermaid source file can be edited at [Mermaid Live](https://mermaid.live/).
