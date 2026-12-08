---
title: Version 2.0
---

## Overview

Version 1 of the system works: three PCBs, each with its own Curiosity Nano and firmware, ran the pick-and-place handshake together and passed the Team System Verification. The integration also showed where a second version should improve.

* **The team link:** connector, cable and logic voltage.
* **The missing mechanical arm:** the arm structure and position feedback.
* **Shared firmware rules:** definitions that all three boards should use.

Each teammate's datasheet has a board-level Hardware V2.0 page; this page covers the system as a whole.

![Team 107 system in the Team System Verification](image/final/Team107_System_Verification.jpg)
**Figure 1:** Version 1 in the Team System Verification. The loose wires through the breadboard are the main thing Version 2.0 removes.

## System-Level Improvements

### 1. One connector and one cable for all three boards

**Version 1:**

* The boards' team connectors were not designed around one common cable.
* With no female-to-female jumper wires available, the eight signals were bridged through a breadboard on loose wires. The link was sometimes unstable when the wires were moved.

**Version 2.0:**

* Every board gets the same **keyed 2 × 4 IDC box header**, with pin 1 in the same corner and the same pinout.
* One **8-wire ribbon cable with three IDC connectors** joins all three boards.
* The key prevents reversed connections, and the crimped cable does not come loose.

**Requirements:** PR-09 (setup), PR-10 (modularity), PR-15 (beginners).

### 2. One logic voltage and protected inputs

**Version 1:**

* The Gripper PIC ran at 5 V, and the Arm and User PICs at 3.3 V.
* The 5 V OBJ_HELD output needed a 1.3 kΩ resistor in the breadboard wiring.
* Only the Arm board had pull-downs on its team-link inputs.

**Version 2.0:**

* All boards run their PICs at **3.3 V**. The Gripper keeps 5 V only for the servo and the op-amp, and limits the signals it sends to the PIC to 3.3 V.
* Every team-link input on every board gets a **1 kΩ series resistor and a 10 kΩ pull-down**, so a wrong voltage cannot damage a pin and a missing wire always reads as stop.

**Requirements:** PR-12, PR-14.

### 3. A real arm structure with position feedback

**Version 1:**

* The boards were verified on the bench, without an assembled arm.
* The joint motor ran for a fixed time instead of to a measured position, and the gripper was not mounted on an arm.

**Version 2.0:**

* Build the mechanical arm: a base, one joint link, and a mount for the Kitronik Klaw.
* Add a **potentiometer on the joint**, read by the Arm board through its spare analog header, so each move stops at a measured position.
* Add a simple two-point calibration that stores the pick and place readings.

**Requirements:** PR-02, PR-04, PR-05, PR-06, PR-13.

### 4. Repeatable gripper setup

**Version 1:**

* The servo turned the wrong way because of how it was mounted on the claw.
* The force thresholds depend on exactly where the FSR sits in the claw.

**Version 2.0:**

* A keyed servo horn and a mounting drawing, so the servo always goes in the same way.
* A calibration button on the Gripper board that records the "open" and "closed" positions and the no-load force reading.

**Requirements:** PR-03, PR-05, PR-08.

### 5. Simpler power

**Version 1:** each board had its own 9 V adapter, so the system needed three wall adapters plus three USB cables.

**Version 2.0:**

* One 9 V supply feeds a small power board, or a two-wire power cable alongside the ribbon cable.
* Each board keeps its own regulators.
* The Curiosity Nanos are powered from the 3.3 V rail, so USB is needed only for programming.

**Requirements:** PR-09, PR-15, PR-17.

### 6. Shared firmware definitions

**Version 1:** each board's firmware defined the team-link pins, levels and timing on its own. A mismatch in pause behavior was found only by reading all three programs side by side.

**Version 2.0:**

* One shared header file, `team_link.h`, holds the pin numbers, signal meanings, debounce times and timeouts, and is used by all three projects.
* Every board gets the same **link test mode**, which drives its outputs and shows its inputs on LEDs. The whole harness can then be checked in one minute before a demo.

**Requirements:** PR-15, PR-16, PR-18.


### 7. User Controls & Safety Hardware Improvements

**Version 1:**

- ULN2003A single-ended buzzer driver.
- Removable JP1 jumper header.
- Accidental physical damage to the JP1 connector.
- No dedicated regulator preload resistor.

**Version 2.0:**

- Replace the ULN2003A buzzer driver
  with a DRV8838 H-bridge.
- Use differential buzzer excitation.
- Replace JP1 with a bridged solder jumper.
- Add an 820-ohm regulator preload resistor.
- Improve connector protection.
- Evaluate independent hardware shutdown.

These changes are proposed schematic-level
improvements and have not been manufactured
or physically verified.

[User Controls & Safety Hardware V2.0](https://idtrfmnhcw.github.io/idtrfmnhcw_EGR304_F26.github.io/09-Hardware-V2/)

**Requirements:** PR-12, PR-14, PR-18.


## Priorities

| # | Improvement | Effort | Priority |
|---|---|---|---|
| 1 | Common keyed connector and ribbon cable | Low | High |
| 2 | 3.3 V logic everywhere, protected inputs | Low | High |
| 3 | Mechanical arm and joint position feedback | High | High |
| 4 | Repeatable gripper mounting and calibration | Medium | Medium |
| 5 | Single power supply | Medium | Medium |
| 6 | Shared firmware definitions and link test mode | Low | Medium |

The board-level changes are listed on each teammate's datasheet. For example, the Arm Motion Control board's [Hardware V2.0](https://crackoxide.github.io/CrackOxide_EGR304_Fall26.github.io/08-Hardware-V2/Hardware-V2/) page adds motor current sensing and a buck regulator.
