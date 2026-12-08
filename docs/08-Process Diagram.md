---
title: Process Diagram
---

## Introduction

The process diagram shows the pick-and-place operating sequence across Team 107's three subsystems, as proposed and then verified in the Team System Verification: User Controls & Safety (Dunyue Yang), Arm Motion Control (Yixiang Ren), and Gripper & Object Handling (Canyon Miller).

Each subsystem uses an independent PIC18F57Q43 Curiosity Nano and communicates through an eight-pin parallel interface.

The manufactured Gripper PCB uses a single J2 connector. In the final build the three team headers share an eight-wire bus on a breadboard, replacing the original daisy-chain arrangement.

The signal definitions are provided on the Message Structure page, and the firmware implementation is described on the Software Proposal page.

Each subsystem was first tested on its own. Automatic servo operation and the complete pick-and-place sequence were then verified with all three boards in the Team System Verification.
 Arrows between columns are changes on the 8-pin jumper-wire link; the exact signals are defined on the [Message Structure](09-Message%20Structure.md) page, and the firmware behind each box is described in the [Software Proposal](07-Software%20Proposal.md).

 
The User Controls & Safety subsystem has
also completed individual functional verification.

Emergency-stop monitoring, Start/Pause control,
speed adjustment, status indication, UART
diagnostics, and team signal transmission
and reception have been verified.

The following User Controls & Safety state
diagram documents the implemented operating
states and safety behavior of the final
Revision B firmware.

Full three-board integration was verified
separately in the Team System Verification.


## Research Question

How can three independent microcontrollers communicate through an eight-pin parallel interface to coordinate a safe and repeatable pick-and-place cycle?

The process diagram describes which subsystem performs each action, which signals are transmitted, and how the receiving subsystem responds.

The sequence also includes safety checks, force feedback, and fault handling. These were evaluated in the Team System Verification.


## Process Diagram

![Team 107 process diagram](image/Team107_Process_Diagram.png)
**Figure 1:** Process diagram for one complete pick-and-place cycle (click to enlarge). The actuator movement and the E-stop response were verified in the Team System Verification.


### User Controls & Safety — Operating State Diagram

[![User Controls and Safety State Diagram](image/Team107_UserControls_State_Diagram.png)](image/Team107_UserControls_State_Diagram.png)

**Figure 2:** Operating-state diagram of the
User Controls & Safety subsystem using
Firmware Revision B and PCB Revision A.1.

The state diagram represents the implemented
User board control logic independently of
the complete three-board sequence.

#### Operating States

| State | SAFE_OK | RUN_REQ | DAC Output | Green LED | Red LED |
| --- | --- | --- | --- | --- | --- |
| Initialization | 0 | 0 | 0 V | OFF | Startup warning |
| Ready | 1 | 0 | Adjustable | Blinking | OFF |
| Running | 1 | 1 | Adjustable | ON | OFF |
| Paused | 1 | 0 | Adjustable | Blinking | OFF |
| Emergency Stop | 0 | 0 | 0 V | OFF | ON |
| ADC Fault | 0 | 0 | 0 V | OFF | ON |

#### Initialization

The microcontroller initializes its
MCC-configured peripherals with SAFE_OK,
RUN_REQ, and the DAC output set to zero.

Safety permission is enabled after the
emergency-stop input remains inactive
for the configured recovery interval.

The system does not automatically
enter the running state.

#### Start, Pause, and Resume

The Start/Pause button uses active-low
input detection, software debouncing,
and a latched operating state.

- A new Start press enables RUN_REQ
  when safety conditions are satisfied.
- A subsequent press disables RUN_REQ
  and pauses the requested operation.
- Another accepted press resumes operation.
- Releasing the button is required
  before another press can be accepted.

The speed command remains adjustable
during safe ready, running, and paused
conditions.

#### Emergency Stop

Emergency-stop monitoring has priority
over normal operating-state control.

When an emergency-stop condition occurs,
the User board:

- Sets SAFE_OK to LOW.
- Sets RUN_REQ to LOW.
- Sets the DAC output to zero.
- Clears the running state.
- Resets partial cycle tracking.
- Activates the warning indicators.

After the emergency-stop input is released
and the safety recovery interval is completed,
the subsystem returns to the ready state.

A new Start command is required to resume
operation.

#### ADC Fault Handling

The firmware includes a bounded ADC
conversion wait to prevent indefinite
blocking.

An ADC timeout causes the same stop
commands as an emergency-stop condition.

The ADC fault remains latched until
the microcontroller is reset.

#### Team Signal Monitoring

The User board monitors GRIP_CMD,
OBJ_HELD, ARM_IN_POS, and GRIP_FORCE
through the J2 interface.

The firmware uses object detection
and arm position feedback to track
the expected pick-and-place sequence.

The diagnostic cycle counter is reset
at the partial-sequence level when
operation is paused or stopped.

This counter is intended for diagnostic
monitoring rather than independent
actuator safety control.

The state diagram describes the implemented
User board firmware. The actuator
responses on the other boards were
verified in the Team System Verification.


## How to Read the Diagram

The following steps describe the final operating sequence.

1. **Power-up:** Each board initializes its MCC-configured peripherals and establishes safe startup conditions before actuator movement.

2. **Start:** The User board sets SAFE_OK = 1 when operating conditions are safe. Pressing Start sets RUN_REQ = 1. The speed knob provides the SPEED_SET analog signal.

3. **Move to pick:** The Arm board drives the joint forward using PWM on RC4. After completing the programmed movement, it sets ARM_IN_POS = 1 and GRIP_CMD = 1.

4. **Grip:** The Gripper board checks the operating commands and closes the servo-operated claw. The FSR 402 measures gripping force through the MCP6004 signal conditioning circuit.

5. **Force detection:** The Gripper firmware averages 16 ADC samples. OBJ_HELD becomes HIGH when the reading reaches 400 ADC counts and returns LOW at or below 300 counts. These final thresholds (1500 / 1300 in the proposal) provide hysteresis.

6. **Force reporting:** The GRIP_FORCE signal is generated through a resistive voltage divider, producing approximately 0–3.2 V for the User board.

7. **Move to place:** After detecting OBJ_HELD, the Arm board clears ARM_IN_POS and moves toward the place position using reverse PWM on RC5. At the place position, it sets ARM_IN_POS = 1 and GRIP_CMD = 0.

8. **Release:** The Gripper opens, and OBJ_HELD returns LOW when the measured force reaches the release threshold. The User board records the completed cycle.

9. **Repeat:** The sequence repeats while RUN_REQ remains HIGH and safety conditions are satisfied.

10. **Stop path:** When SAFE_OK becomes LOW, the system stops commanded actuator movement and activates the User board's warning indicators. Restarting requires a deliberate Start command.

The Gripper sensor measurements, threshold logic and interface signals passed independent bench testing. Automatic gripping and releasing, timeout handling and the E-stop response were implemented in each board's final firmware and shown in the Team System Verification.


## Results

### Subsystem Architecture

The system is divided into three independently developed subsystems:

- **Arm Motion Control:** DC gearmotor, FAN8100N H-bridge, and PWM motor control.
- **Gripper & Object Handling:** Kitronik Klaw Mk2 servo, FSR 402 force sensor, MCP6004 signal conditioning circuit, and PIC ADC.
- **User Controls & Safety:** Emergency stop, Start/Pause button, speed knob, status LEDs, and buzzer.

### Team Communication

The eight-pin parallel interface consists of five digital signals, two analog signals, and a common ground.

The manufactured Gripper PCB uses a single J2 connector. A shared external eight-wire bus, built on a breadboard in the final system, replaces the original internal pass-through arrangement.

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


### Completed User Controls & Safety Verification

The User Controls & Safety subsystem
has successfully passed individual
functional verification.

| Function | Expected Behavior | Result |
| --- | --- | --- |
| Initialization | Safe startup output states | Implemented |
| Emergency Stop | SAFE_OK and RUN_REQ disabled | Pass |
| Start | RUN_REQ enabled when safe | Pass |
| Pause | RUN_REQ disabled | Pass |
| Resume | New Start/Pause command accepted | Pass |
| Restart Prevention | New Start required after E-stop | Pass |
| Speed Adjustment | Adjustable DAC speed reference | Pass |
| Grip Force Monitoring | ADC feedback reception | Pass |
| Status LEDs | Ready, running, and warning indication | Pass |
| Digital Signal Transmission | SAFE_OK and RUN_REQ | Pass |
| Digital Signal Reception | GRIP_CMD, OBJ_HELD, ARM_IN_POS | Pass |
| Analog Signal Transmission | SPEED_SET | Pass |
| Analog Signal Reception | GRIP_FORCE | Pass |
| UART Diagnostics | Status monitoring through PuTTY | Pass |
| Buzzer | Audible warning | Pass before JP1 damage |
| ADC Timeout Handling | Latched firmware fault | Implemented; separate fault-injection test not documented |

The User Controls & Safety subsystem
successfully demonstrated digital and
analog signal transmission and reception.

The original ULN2003A buzzer driver
successfully operated during hardware
verification.

Subsequent accidental physical damage
to the JP1 connector affected the
reliability of the buzzer connection.

These results describe individual
subsystem verification and do not
establish complete three-board operation.

For detailed hardware and firmware results,
refer to the
[User Controls & Safety Individual Datasheet](https://idtrfmnhcw.github.io/idtrfmnhcw_EGR304_F26.github.io/).


### System Risks and Mitigation

- Loss of the User board prevents normal operating and safety commands.
- Loss of the Arm board prevents normal arm movement.
- Loss of the Gripper board prevents normal object handling.
- Missing or disconnected signals must fail safe. The Arm board's 10 kΩ pull-downs make a missing wire read as stop.
- The Gripper PIC runs at 5 V and the others at 3.3 V. The 5 V OBJ_HELD output was connected through a 1.3 kΩ series resistor.

Independent subsystem testing, dedicated signal connections, accessible connectors, and debug indicators help reduce integration risks.


#### User Controls & Safety Considerations

The User board provides firmware-based
emergency-stop monitoring and operating
permission signals.

Restart prevention has been implemented
and verified at the subsystem level.

The emergency-stop function is not an
independent safety-rated hardware
shutdown mechanism.

The original buzzer connection was
affected by accidental JP1 connector
damage after successful functional
verification.

Future hardware improvements include
a lower-profile solder jumper and
an improved H-bridge buzzer driver.

These improvements are documented
separately as Hardware Version 2.0
and are not part of the manufactured
Revision A.1 PCB.


### Final Verification (Team System Verification)

- Servo pulse timing and physical movement: verified. The servo first turned the wrong way because of how it was mounted.
- Automatic gripping and releasing: verified.
- Force thresholds: set to 400 / 300 ADC counts in the final firmware.
- Electrical compatibility between subsystems: resolved with a 1.3 kΩ series resistor on OBJ_HELD.
- Shared eight-wire bus: verified, using a breadboard because no common cable fitted all three boards.
- Integrated E-stop response and deliberate restart: verified.
- Complete pick-and-place handshake: demonstrated with the three boards on the bench, without an assembled arm structure.


## Resources

The diagram source (Mermaid `.mmd` file and exported PNG) is available as a [*Zip download*](image/Team107_Process_Diagram_source.zip). The `.mmd` file can be edited at [mermaid.live](https://mermaid.live).



### User Controls & Safety Process Resources

- [View Operating State Diagram (PNG)](image/Team107_UserControls_State_Diagram.png)
- [Download Editable Draw.io File](image/Team107_UserControls_State_Diagram.drawio)
- [Download Complete Source Package (ZIP)](image/Team107_UserControls_State_Diagram_source.zip)
- [User Controls & Safety Individual Datasheet](https://idtrfmnhcw.github.io/idtrfmnhcw_EGR304_F26.github.io/)



