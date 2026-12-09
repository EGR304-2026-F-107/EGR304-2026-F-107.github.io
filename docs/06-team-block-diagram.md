---
title: Team Block Diagram
---

## Introduction

This block diagram shows how our team's three boards work together in a pick-and-place robotic arm system. Each board uses a Microchip PIC18F57Q43 Curiosity Nano and handles one primary function:

- **Arm Motion Control:** Drives a 6 V gearmotor through a FAN8100N H-bridge.
- **Gripper & Object Handling:** Controls the Kitronik Klaw Mk2 servo-operated gripper and measures gripping force using an FSR 402 force sensor and MCP6004 signal conditioning circuit.
- **User Controls & Safety:** Reads the emergency stop, start/pause button, and speed knob while controlling the status LEDs and buzzer.

In the final system, each board's eight-pin team header is wired pin-for-pin to a solderless breadboard, which serves as the shared eight-wire bus. The lab had no female-to-female jumper wires for a direct harness, so the breadboard was used instead. This replaces the original daisy-chain through the Gripper board; the Gripper board uses a single J2 eight-pin connector, so no second connector is needed.

Pins 1–5 carry digital signals (SAFE_OK, RUN_REQ, GRIP_CMD, OBJ_HELD, and ARM_IN_POS), pins 6–7 carry analog signals (SPEED_SET and GRIP_FORCE), and pin 8 provides a common ground.

The Gripper board uses an external 9 V DC power supply and an L7805 voltage regulator to provide a regulated 5 V supply. The grip force signal is conditioned by the MCP6004 and scaled through a resistive voltage divider to approximately 0–3.2 V.

Each board first passed its own Hardware Verification. The three boards then passed the **Team System Verification** together: sensor and button inputs on one board changed the state of the system, and the actuators on the other boards responded. See [Final Results](#final-results-team-system-verification) below.

## Research Question

* With only have 8-pin connectors. How to divide functionality across the team in a way that minimizes interconnections between teammates?
* Does the system layout ensure each teammate meets minimum project requirements?
* What are the risks to the current system if lose a teammate? How to de-risk the system design by grouping and/or distributing similar functions between teammates?

## Images

[![Updated Team Block Diagram](image/Team107_Updated_Block_Diagram.png)](image/Team107_Updated_Block_Diagram.png)

**Figure 1:** Final Team 107 block diagram. The Gripper subsystem has a single connector; the three team headers share an eight-wire bus, built on a breadboard in the final system, with a 1.3 kΩ series resistor on OBJ_HELD.


## Team Connection Tables

The final system uses a shared eight-wire bus to connect the Arm Motion Control, Gripper & Object Handling, and User Controls & Safety subsystems. In the final build the bus is a breadboard with one row per signal.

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

The team interface was defined for 0 / 3.3 V logic. The Arm and User boards run their PICs at 3.3 V from USB. The manufactured Gripper PCB powers its PIC from its regulated 5 V supply, so its one digital output, OBJ_HELD, is a 5 V signal.

* **5 V into 3.3 V:** the team placed a **1.3 kΩ series resistor** in the OBJ_HELD line on the breadboard. It limits the current into the 3.3 V PICs' input protection diodes to about 1 mA, well inside the pins' rating.
* **3.3 V into 5 V:** the 3.3 V signals from the Arm and User boards drive the Gripper board's 5 V inputs directly. They were read correctly in the system verification.
* **Common ground:** all three boards share ground through pin 8.

The meaning and timing of each signal are described on the Message Structure page.
## Results

1. **Minimized interconnections:** The system is divided into three independent subsystems. Five digital signals, two analog signals, and a common ground are shared through an eight-pin team interface.

2. **Subsystem functionality:**
    - The Arm Motion Control board uses a DC gearmotor, H-bridge, and PWM control.
    - The Gripper & Object Handling board uses a servo, FSR 402 force sensor, MCP6004 signal conditioning circuit, and ADC.
    - The User Controls & Safety board uses an emergency stop, buttons, speed knob, status LEDs, and buzzer.

3. **Gripper subsystem verification:** The manufactured Gripper PCB has successfully passed independent bench testing of its power supply, force sensor, signal conditioning circuit, microcontroller sensor reading, debug LED, and all eight team interface pins.

4. **Improved modularity:** The Gripper board uses a single J2 connector instead of two connectors. A shared external bus (a breadboard in the final build) replaces the original internal pass-through arrangement.

5. **Remaining integration risks:**
    - Loss of the User Controls & Safety board prevents normal safety and operating commands.
    - Loss of the Arm Motion Control board prevents arm movement.
    - Loss of the Gripper board prevents object handling.
    - The 5 V / 3.3 V difference was resolved with a series resistor on OBJ_HELD (see Electrical Compatibility).

Independent subsystem testing reduces integration risks by allowing each teammate to verify hardware and software functionality before connecting the complete system.


## Design Decision-Making Process

### Division of Subsystems

The robotic arm is divided into Arm Motion Control, Gripper & Object Handling, and User Controls & Safety. This allows each teammate to independently develop, manufacture, program, and test their subsystem.

### Eight-Pin Parallel Interface

An eight-pin parallel interface was selected instead of serial communication because each signal has a dedicated connection. This simplifies troubleshooting and allows digital and analog signals to be verified using a multimeter, oscilloscope, or debug LED.

### Single Gripper Connector

The original Gripper design included two connectors to support a daisy-chain arrangement. The manufactured Gripper PCB uses a single J2 eight-pin connector.

A shared external bus connects the three subsystems without requiring internal pass-through connections on the Gripper PCB. In the final build this bus is a breadboard with one row per signal.

### Independent Power Supplies

Each subsystem has its own power circuitry to support independent operation and testing.

The Gripper PCB uses an external 9 V DC supply and an L7805 regulator to provide a regulated 5 V supply. The Arm board uses its own 9 V supply for the motor and USB for the PIC, and the User board uses USB and its own 9 V supply. All subsystems share a common ground through pin 8 of the team interface.

Because the Gripper PIC runs at 5 V, OBJ_HELD passes through a 1.3 kΩ (¼ W) series resistor before reaching the 3.3 V boards.

In the block diagram, power is shown by supply voltage. Each board's regulators are drawn at the top, and a dashed box groups the PIC and every part that needs the same voltage; an arrow from each regulator shows which box it supplies. The Arm and User PICs get 3.3 V from the MIC5353 regulator on the Curiosity Nano, which runs from USB 5 V. On the Arm board the LM317T supplies the 6 V motor rail (FAN8100N PVCC and the gearmotor) and the L7805 supplies the FAN8100N's 5 V logic input. On the User board the L7805CV supplies the 5 V buzzer. The whole Gripper board runs from its L7805 5 V rail.

### Grip Force Signal Conditioning

The FSR 402 measures pressure applied to the gripper. The MCP6004 conditions the sensor signal before it is read by the PIC ADC.

A resistive voltage divider scales the conditioned signal to approximately 0–3.2 V for the GRIP_FORCE output. This replaces the originally proposed DAC-based output.

### Hardware Verification

Individual connector testing was performed using controlled HIGH and LOW inputs, analog loopback testing, voltage measurements, and ground continuity measurements.

All eight pins of the Gripper interface passed independent bench testing. Each board then passed its individual Hardware Verification, and the complete system passed the Team System Verification.


## How the block diagram meets the product requirements

| Requirement | How the architecture addresses it |
|---|---|
| PR-01 Pick-and-place sequence | ARM_IN_POS, GRIP_CMD, and OBJ_HELD coordinate the arm and gripper sequence, as demonstrated in the Team System Verification. |
| PR-02 / PR-04 Repeatable, stable motion | The Arm board uses a regulated motor supply and PWM speed control. |
| PR-03 / PR-08 Gripper control | The servo and FSR 402 provide the hardware required for gripping and force feedback. |
| PR-07 / PR-16 Programmable movement | Firmware and SPEED_SET provide the intended movement and speed commands. |
| PR-10 / PR-11 Modular, expandable | Independent PCBs and a shared eight-pin interface support modular subsystem development. |
| PR-12 Stop motion | Pressing the E-stop drops SAFE_OK. The Arm motor stops within about 1 ms and the gripper holds still, and a deliberate Start press is needed to continue. |
| PR-14 Electrical limits | Independent regulated supplies and voltage compatibility checks support safe electrical operation. |
| PR-15 Beginner accessibility | Dedicated subsystem functions, debug LEDs, and accessible connectors simplify testing and troubleshooting. |

## Final Results (Team System Verification)

![Team 107 system during the Team System Verification](image/final/Team107_System_Verification.jpg)
**Figure 2:** The three PCBs connected during the Team System Verification. The Arm Motion Control board is at the top, the Gripper & Object Handling board at the left (with the FSR 402), and the User Controls & Safety board at the right. The breadboard in the middle carries only the eight team-link wires.

| What was shown | Boards involved | Result |
|---|---|---|
| Team number marking on each PCB | All | Shown |
| Start press sets RUN_REQ; the arm motor runs forward to the pick position | User → Arm | Passed |
| ARM_IN_POS and GRIP_CMD go high, and the gripper servo closes | Arm → Gripper | Passed |
| FSR 402 force (conditioned by the MCP6004) sets OBJ_HELD, and the arm reverses to the place position | Gripper → Arm, User | Passed |
| GRIP_CMD goes low, the gripper opens, OBJ_HELD clears, and the cycle repeats | Arm ↔ Gripper | Passed |
| The speed knob changes SPEED_SET and the arm motor speed | User → Arm | Passed |
| E-stop drops SAFE_OK: the motor stops, the gripper holds, and the red LED and buzzer turn on | User → Arm, Gripper | Passed |

**Problems found during integration:**

* **Servo direction:** the gripper servo turned the wrong way because of how it was mounted on the claw. The open and close directions depend on the mounting, not only on the code.
* **Connectors:** the three boards' team connectors did not support one common cable. With no female-to-female jumper wires available, the signals were bridged through a breadboard on loose wires, and the link was sometimes unstable when the wires were moved.
* **Logic levels:** the Gripper board's 5 V OBJ_HELD needed a series resistor before it could be connected to the 3.3 V boards.

These problems drive the team's [Version 2.0](11-Version-2.md) plan.

## Conclusions

The block diagram represents the final hardware architecture of Team 107's Simple Educational Robotic Arm. All three subsystems were manufactured, tested individually, and verified together as one system through the eight-pin parallel interface.

The main lesson is about the team link:

* **What worked:** dedicated wires with one driver each made every signal easy to check with a meter or an LED.
* **What should have been fixed first:** the physical connector and the logic voltage should have been agreed on before the PCBs were laid out.

## Message Structure: Design and Decision-Making

The full signal definitions are on the [Message Structure](09-Message%20Structure.md) page. This section explains why the messages look the way they do.

1. **Levels, not packets.** The team first considered sending UART commands such as `MOVE` and `GRIP_OPEN` between boards. It chose one wire per signal instead, where the level of the wire is the message.
    * No framing, parsing, checksums or baud-rate matching is needed, so each board's link code is a few pin reads and writes.
    * A student can check every message with a multimeter or an LED (PR-15, PR-18).
2. **One driver per wire.** Each of the eight signals has exactly one board that drives it, and every other board only reads it. Two outputs can never fight on the same line, and every signal has one owner to debug.
3. **High means "go", low means "stop".** SAFE_OK, RUN_REQ and OBJ_HELD are active-high, and the Arm board pulls its inputs down. A crashed board, a reset or an unplugged wire reads as 0, which every board already treats as stop or not ready (PR-12).
4. **A handshake, not a schedule.** The Arm board leads the cycle, but no board assumes how long another one takes.
    * The Arm board raises ARM_IN_POS and GRIP_CMD and then waits for OBJ_HELD.
    * The Gripper board waits for GRIP_CMD and ARM_IN_POS before it closes.
    * Timeouts on the Arm board (3 s, one retry) catch a step that never finishes.
5. **Hold levels long enough to be seen.** Each signal is held as a level, never sent as a short pulse. The receivers debounce their inputs (10 ms on the Arm board), so noise on the loose wires is ignored.
6. **Analog only where a number is needed.** SPEED_SET and GRIP_FORCE are 0–3.3 V voltages, from a DAC and a resistor divider. They carry a value, not a command, so neither one can start motion by itself.
7. **Restart is deliberate.** After a stop, the boards do not resume when SAFE_OK returns. The User board clears RUN_REQ, and the Arm board waits for a new 0 → 1 edge on RUN_REQ, which is a new Start press.

**What we would change:** the message design itself worked well. Its weak point was the physical layer underneath it. The connector, the cable and the logic voltage were not fixed in the interface definition, which forced the breadboard wiring and the extra resistor. See [Version 2.0](11-Version-2.md).

## Top 5 Changes to the Software Design Since the Software Proposal

The [Software Proposal](07-Software%20Proposal.md) described one state machine per board with the SAFE_OK check first in every loop. That structure was kept. These five changes came from building, testing and integrating the firmware.

### 1. The gripper waits for full permission and holds still while the arm travels

**Issue:**

* The proposal said the gripper closes when GRIP_CMD = 1.
* If the servo receives pulses from power-up, it can move before the rest of the system is ready.
* A simple "open whenever the close condition is not met" rule would also drop the object as soon as the arm left the pick position, because ARM_IN_POS goes back to 0 while the arm is moving.

**Resolution:** the Gripper firmware now behaves as in the diagram below.

* The servo stays disabled until SAFE_OK, RUN_REQ, ARM_IN_POS and GRIP_CMD are all high.
* It holds its position whenever permission is lost or ARM_IN_POS = 0.
* It closes slowly (2 µs of pulse width per 20 ms frame) and stops at the force threshold, after a timeout or at its travel limit.
* The force thresholds in the final firmware are 400 / 300 ADC counts, replacing the 1500 / 1300 counts in the proposal.

```mermaid
stateDiagram-v2
    [*] --> Disabled
    Disabled --> Closing: all four signals = 1
    Closing --> Holding: force >= 400
    Closing --> GripFault: timeout / travel limit
    Holding --> Opening: GRIP_CMD = 0 at place
    GripFault --> Opening: GRIP_CMD = 0
    Opening --> Closing: GRIP_CMD = 1
    note right of Holding
        stays closed while ARM_IN_POS = 0
        or SAFE_OK / RUN_REQ = 0
    end note
```

**Figure 3:** Gripper firmware states (UML state diagram).

### 2. Pause freezes the handshake timeouts

**Issue:**

* The Gripper board freezes when RUN_REQ = 0 (change 1).
* So when the user pressed Pause while the arm was waiting at the pick or place position, the gripper never moved.
* The Arm board's 3 s grip and release timeouts kept counting, and the arm went to FAULT even though nothing was wrong.

**Resolution:** after the team compared the three boards' code, the Arm firmware (version 1.3) stops its grip and release timeouts while RUN_REQ = 0. Pause now means the same thing on every board.

```mermaid
sequenceDiagram
    participant U as User board
    participant A as Arm board
    participant G as Gripper board
    A->>G: ARM_IN_POS = 1, GRIP_CMD = 1 (at pick)
    U->>A: RUN_REQ = 0 (Pause pressed)
    U->>G: RUN_REQ = 0
    Note over G: holds the claw still
    Note over A: grip timeout stops counting (v1.3)
    U->>A: RUN_REQ = 1 (Start pressed)
    U->>G: RUN_REQ = 1
    G->>A: OBJ_HELD = 1 (force reached)
    A->>G: ARM_IN_POS = 0, arm moves to place
```

**Figure 4:** A pause during the grip step (UML sequence diagram).

### 3. Start, Pause and E-stop handling on the User board

**Issue:**

* The proposal said only "Start/Pause toggles RUN_REQ".
* A bouncing contact could toggle RUN_REQ twice on one press.
* A button held down could toggle it again and again.

**Resolution:**

* **Start/Pause button:** the User firmware accepts a press only after 8 ms of stable contact, and it re-arms only after 15 ms of stable release. So one press toggles RUN_REQ exactly once.
* **E-stop:** the raw E-stop input is checked several times in every loop, before and after the slow ADC work. It drops SAFE_OK and RUN_REQ at once. SAFE_OK returns only after 30 ms of stable release, and RUN_REQ stays low until the next press.
* **Arm board:** it requires that new 0 → 1 edge on RUN_REQ before it moves again.

```mermaid
stateDiagram-v2
    [*] --> Stopped
    Stopped --> Ready: E-stop released for 30 ms (SAFE_OK = 1)
    Ready --> Running: Start press (RUN_REQ = 1)
    Running --> Paused: press (RUN_REQ = 0)
    Paused --> Running: press (RUN_REQ = 1)
    Ready --> Stopped: E-stop pressed
    Running --> Stopped: E-stop pressed (SAFE_OK = 0, RUN_REQ = 0)
    Paused --> Stopped: E-stop pressed
```

**Figure 5:** User board control states (UML state diagram).

### 4. Speed is limited at the source and locked for each cycle

**Issue:**

* The proposal said only that the Arm board reads SPEED_SET.
* Three problems had to be handled:
    * The User board's DAC could output its full supply voltage.
    * A 0 V SPEED_SET, the knob turned fully down, would stop the motor in the middle of a cycle.
    * Changing speed between the pick move and the place move made the two moves unequal, so the arm drifted.

**Resolution:**

* **User board:** limits its DAC code so SPEED_SET never goes above about 3.2 V.
* **Arm board, speed range:** maps 0–3.3 V to 35–100 % PWM duty, so 0 V means "slowest", not "stopped".
* **Arm board, per cycle:** reads the speed once at the start of each cycle. It then scales the move time by 60 % ÷ duty, so the arm turns about the same angle at any speed, and it uses the same duty and time for the place move as for the pick move.

### 5. Built-in test modes replace serial debugging

**Issue:** the proposal planned an optional `printf` over UART for debugging. A board that needs a PC terminal is hard to test on its own, and a full demo needed all three boards working at the same time.

**Resolution:** each board got a stand-alone test path that needs only its own buttons and LEDs.

* **Arm board:**
    * It dropped the UART completely.
    * Its TEST mode runs the motor forward and in reverse from the debug button, and toggles and reads every team-link pin, with the result shown on the debug LED.
    * In the team mode, the debug button can stand in for OBJ_HELD, so the cycle can still be shown if the force sensor does not trigger.
* **Gripper board:** it has a `STANDALONE_TEST` build that opens and closes the claw from its own push button.
* **User board:** it keeps a non-blocking UART status line, one character per loop, so logging never delays the E-stop check.

Together these let each teammate verify their board alone before integration, and they kept the team demo from depending on one sensor.

## Resources

- [Updated Team Block Diagram (PNG)](image/Team107_Updated_Block_Diagram.png)
- [Editable Draw.io File](image/Team107_Updated_Block_Diagram.drawio)
- [Complete Block Diagram ZIP Package](image/Team107_Updated_Block_Diagram.zip)



