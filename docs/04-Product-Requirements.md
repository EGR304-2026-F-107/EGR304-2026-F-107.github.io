---
title: Product Requirements
---

## Project Objective
Our project aims to develop a low-cost, modular desktop robotic arm capable of performing precise and repeatable automated pick-and-place tasks. The system is intended to demonstrate how repetitive tasks can be automated while remaining accessible to engineering students, STEM educators, hobbyists, makers, and beginning robotics programmers.<br>
The product requirements were developed from the user needs identified during the Voice of the Customer benchmarking process. Existing products such as the Elephant Robotics myCobot 280, Yahboom DOFBOT, DOBOT Magician, Hiwonder xArm 1S, and Adeept 5-DOF Robotic Arm Kit were examined to identify desirable features and common problems.<br>
The primary objectives of the product are to:

1. Provide precise and repeatable robotic movement.
2. Reliably grasp, move, and release objects.
3. Maintain a low overall system cost.
4. Make assembly and calibration straightforward.
5. Provide simple and understandable programming and control.
6. Use modular hardware and software that can be expanded.
7. Provide clear documentation and troubleshooting information.
8. Provide an educational platform for learning robotics and embedded systems.
9. Operate safely in a classroom, laboratory, or desktop environment.
10. Provide a stable physical platform for repeated pick-and-place operations.

The final design should balance performance, affordability, accessibility, and educational value rather than focusing exclusively on maximum industrial performance.
<br>
## Stakeholders
### Target group
**Engineering Students**<br>
Students are expected to be one of the primary users of the robotic arm. The system should allow students to learn about robotics, embedded systems, programming, sensors, motors, control systems, and automation through hands-on experimentation.<br>
**STEM Educators**<br>
Teachers and instructors may use the robotic arm as a classroom demonstration or laboratory platform. The system should therefore be easy to set up, demonstrate, and explain.<br>
**Hobbyists and Makers**<br>
Hobbyists should be able to use the robotic arm for experimentation, custom programming, and small automation projects without requiring expensive industrial equipment.<br>
**Beginning Robotics Programmers**<br>
The system should provide a relatively low learning curve so that users with limited robotics experience can begin programming and operating the arm.<br>
**Small-Scale Automation Users**<br>
The system should demonstrate basic automation concepts such as repetitive movement, object sorting, and pick-and-place operations.<br>
### Secondary Stakeholders
**Project Team**<br>
The engineering team is responsible for designing, assembling, programming, testing, and documenting the product.<br>
**Future Designers and Developers**<br>
Because the system is intended to be modular, future users should be able to modify or expand the hardware and software without redesigning the entire system.<br>
**Manufacturers and Suppliers**<br>
Manufacturing stakeholders need components that are affordable, available, compatible, and practical to assemble.<br>

## Use Cases
### Use Case #1: Engineering Student Performing Pick-and-Place
An engineering student uses the robotic arm in a laboratory to learn about automated pick-and-place operations.<br>
The student places several small objects within the designated workspace and starts the robotic arm. The arm moves to a predefined position, activates the gripper, picks up an object, moves to another predefined position, releases the object, and returns to its starting position.<br>
The student then modifies the program to change the object's starting or ending position.<br>
**User Requirements**<br>
The system should:<br>
Complete the pick-and-place sequence consistently.<br>
Position the gripper accurately enough to grasp the intended object.<br>
Repeat the sequence multiple times without requiring manual recalibration.<br>
Allow the user to modify movement parameters.<br>
Provide understandable programming examples.<br>
Allow the student to observe the relationship between software commands and physical movement.<br>
Provide a safe method of stopping the arm if unexpected movement occurs.<br>
**Verification**<br>
This use case can be verified through a repeated pick-and-place test. The arm will be commanded to perform the same operation multiple times and the success rate, positioning error, and calibration stability will be recorded.<br>
### Use Case #2: STEM Educator Demonstrating Robotic Automation
A STEM educator uses the robotic arm during a classroom demonstration.<br>
The educator demonstrates how a repetitive manual task can be automated by programming the arm to move objects between two locations.<br>
Students observe the movement and then modify the program to change the movement sequence.<br>
<br>
**User Requirements**<br>
The system should:<br>
.Be simple enough to demonstrate without extensive setup.<br>
.Provide clear startup instructions.<br>
.Provide clear programming examples.<br>
.Allow students to modify the robotic sequence.<br>
.Operate safely around users.<br>
.Provide visible or understandable feedback about the system's operating state.<br>
.Be sufficiently reliable to complete a classroom demonstration without repeated troubleshooting.<br>
**Verification**<br>
The educator setup procedure will be timed and documented. The system will also be tested through repeated demonstrations to determine whether the arm can complete the programmed task consistently.
<br>

## Design Aspects
### 1. Hardware / Product Design <br>
The robotic arm should use a compact desktop form factor suitable for a laboratory, classroom, or workbench.<br>
<br>
The mechanical design should prioritize:<br>
1.1 Stable operation.<br>
1.2 Repeatable joint movement.<br>
1.3 Reliable object handling.<br>
1.4 Accessible components.<br>
1.5 Modular construction.<br>
1.6 Easy maintenance.<br>
1.7 Low vibration.<br>
1.8 Compact size.<br>
1.9 Affordable components.<br>
1.10 The arm should include an end effector capable of securely gripping the intended demonstration objects.<br>
1.11 The mechanical structure should be sufficiently rigid that repeated movement does not cause excessive movement or instability.
<br>
**Hardware Requirements** <br>
*The base shall remain stable during normal operation.<br>
*The joints shall provide controlled movement.<br>
*The gripper shall securely hold the intended test objects.<br>
*Components should be replaceable individually when practical.<br>
*Wiring should be organized and protected from moving components.<br>
*The system should provide an accessible emergency stop or software-controlled stop mechanism.<br>
  <br>
### 2. **Software / Functionality**<br>
The software should provide simple control of the robotic arm while allowing advanced users to modify the system.<br>
<br>
The system should support:<br>
2.1 Manual movement.<br>
2.2 Programmed movement.<br>
2.3 Pick-and-place sequences.<br>
2.4 Position control.<br>
2.5 Gripper control.<br>
2.6 Calibration.<br>
2.7 Basic error handling.<br>
2.8 Future sensor integration.<br>
2.9 Future computer-vision integration.<br>
2.10 The software should use a modular structure so that additional functions can be added without completely rewriting the control system.
<br>
**Software Requirements**<br>
The software will:
*Allow the user to command individual robotic movements.
*Allow the user to execute a programmed sequence.
*Allow the user to control the gripper.
*Provide a method for calibration.
*Provide clear instructions for starting the system.
*Provide understandable examples for beginning programmers.
*Allow future sensors or accessories to be integrated.

### 3. Interactivity & User Experience <br>
The robotic arm should provide an approachable user experience for users with limited robotics experience.
<br>
The user interface should prioritize:<br>
3.1 Simple controls.<br>
3.2 Clear feedback.<br>
3.3 Understandable error messages.<br>
3.4 Straightforward calibration.<br>
3.5 Accessible documentation.<br>
3.6 Minimal unnecessary setup.<br>
3.7 The system should allow a beginner to progress from basic manual movement to programmed automation.<br>
3.8 The user should not need extensive robotics knowledge to perform the basic pick-and-place demonstration.<br>
### 4. Customization <br>
The system should be designed so that users can modify or expand the robotic arm.<br>
<br>
Potential customization should include:<br>
4.1 Different end effectors.<br>
4.2 Additional sensors.<br>
4.3 Computer vision.<br>
4.4 Alternative control interfaces.<br>
4.5 Different programmed movement sequences.<br>
4.6 Additional objects or sorting tasks.<br>
4.7 Software modifications.<br>
4.8 Future robotic arm improvements.<br>
4.9 The modular design should allow components to be replaced or upgraded without requiring replacement of the complete system.
<br>
### 5. Manufacturing <br>
The product should use commonly available components where practical to reduce cost and simplify replacement.
<br>
Manufacturing considerations include:<br>
5.1 Low component cost.<br>
5.2 Availability of replacement components.<br>
5.3 Repeatable assembly.<br>
5.4 Accessible fasteners and connectors.<br>
5.5 Organized wiring.<br>
5.6 Modular components.<br>
5.7 Minimal specialized manufacturing equipment.<br>
5.8 Assembly instructions should be clear enough that a user with basic technical skills can construct or service the system.<br>
<br>
### 6. Regulations <br>
6.1 The product shall use a low-voltage power system suitable for a desktop educational environment and shall properly insulate exposed electrical connections.<br>
6.2 The robotic arm shall incorporate mechanical or software-based joint limits to prevent movement beyond the safe operating range of each joint.<br>
6.3 The product shall include an accessible emergency stop or power-disconnect mechanism capable of immediately stopping robotic motion.<br>
6.4 The base shall remain stable without tipping or significant displacement when the robotic arm operates at its maximum specified payload and reach.<br>
6.5 The end effector shall securely grasp and release objects within the specified payload range without damaging the objects during normal operation.<br>
6.6 The product shall complete at least 100 consecutive pick-and-place cycles without mechanical failure or loss of basic functionality.<br>
6.7 The robotic arm shall include protection against motor overload or prolonged stalled conditions to reduce the risk of overheating and component damage.<br>
6.8 The product shall provide documentation specifying safe operating procedures, maximum payload, workspace limitations, assembly, and calibration requirements.<br>
<br>
## Requirement Criteria Specifications

| ID | Requirement | Verification Method | Target |
|---|---|---|---|
| PR-01 | The robotic arm shall perform a programmed pick-and-place sequence. | Demonstration | Complete the sequence successfully at least 9 out of 10 attempts. |
| PR-02 | The arm shall repeatedly move to programmed positions. | Test | At least 90% of repeated movements shall fall within the project's defined positioning tolerance. |
| PR-03 | The gripper shall securely hold the intended test object. | Test | Successfully hold and move the designated object through the complete test sequence. |
| PR-04 | The system shall maintain stable operation during repeated movement. | Test | Complete at least 20 consecutive pick-and-place cycles without requiring manual repositioning. |
| PR-05 | The system shall provide a calibration procedure. | Demonstration | A new user shall be able to complete calibration using the provided instructions. |
| PR-06 | Calibration shall remain sufficiently consistent for repeated demonstrations. | Test | Complete the defined pick-and-place test without recalibration during the test sequence. |
| PR-07 | The system shall provide programmable movement control. | Demonstration | User can modify at least one programmed movement and observe the corresponding physical change. |
| PR-08 | The system shall provide gripper control. | Demonstration | User can command the gripper to open and close through the control software. |
| PR-09 | The system shall provide clear setup instructions. | Inspection/Demonstration | A first-time user can follow the instructions to start the system successfully. |
| PR-10 | The system shall support modular hardware expansion. | Inspection | At least one component can be replaced or added without redesigning the entire system. |
| PR-11 | The system shall support future sensor integration. | Inspection/Analysis | Controller and software architecture shall provide an available interface for additional sensors. |
| PR-12 | The system shall provide a method of stopping robotic motion. | Demonstration | User can stop the arm during operation without disconnecting the complete system. |
| PR-13 | The robotic arm shall remain physically stable during normal operation. | Test | Base shall not move outside the defined operating area during the repeated-motion test. |
| PR-14 | The system shall use components within their specified electrical operating limits. | Analysis/Test | Measured voltage and current shall remain within component specifications. |
| PR-15 | The system shall be accessible to beginning robotics users. | User Test | A beginner can complete the basic startup and demonstration procedure using the provided documentation. |
| PR-16 | The system shall provide educational value through programmable operation. | Demonstration | User can modify a programmed sequence and successfully execute the modified sequence. |
| PR-17 | The system shall remain within the team's defined project budget. | Analysis | Total parts cost for the three subsystems shall not exceed the combined BOM estimate of **$254.67** (Arm Motion Control $128.35 + Gripper & Object Handling $44.30 + User Controls & Safety $82.02), before shipping and tax. |
| PR-18 | The system shall provide clear troubleshooting information. | Inspection/User Test | Documentation shall include solutions for the most common setup, calibration, and programming problems. |

## Requirement Traceability

| User Need Category | Related Product Requirements |
|---|---|
| Accuracy & Repeatability | PR-01, PR-02, PR-04 |
| Gripper & Object Handling | PR-03 |
| Programming & Control | PR-07, PR-08 |
| Documentation & Troubleshooting | PR-05, PR-09, PR-18 |
| Education & User Experience | PR-15, PR-16 |
| Sensors, Vision & Expansion | PR-10, PR-11 |
| Calibration, Maintenance & Repair | PR-05, PR-06, PR-10 |
| Assembly, Wiring & Components | PR-10, PR-14 |
| Power, Stability & Physical Design | PR-13, PR-14 |
| Safety | PR-12, PR-14 |
| Cost & Accessibility | PR-15, PR-17 |

## Open Questions

1.) What is the maximum object weight that the robotic arm needs to pick up?<br>
2.) What object dimensions should the gripper accommodate?<br>
3.) What positioning accuracy is required for successful pick-and-place operation?<br>
4.) How many degrees of freedom are required for the intended demonstrations?<br>
5.) Which microcontroller or processor will be used for the final design?<br>
6.) Which motors and motor drivers provide the appropriate combination of cost, torque, and positioning accuracy?<br>
7.) What sensors should be included in the initial design?<br>
8.) Should computer vision be included in the initial prototype or reserved for future expansion?<br>
9.) What programming language or development environment should be used?<br>
10.) What control interface will provide the best balance between simplicity and flexibility?<br>
11.) What is the maximum acceptable total project cost?<br>
12.) What safety mechanism should be used as the emergency stop?<br>
13.) How much calibration should be required after powering on the system?<br>
14.) What testing procedure will be used to define and measure repeatability?<br>
15.) What manufacturing or fabrication method will be used for the arm structure?<br>
16.) Which components should be designed to be replaceable?<br>
17.) What documentation is necessary for a beginning robotics student to successfully assemble and program the system?<br>
18.) What future sensors, end effectors, or software features should the modular architecture support?<br>

### Questions Answered by the Design So Far

| Question | Answer from the current design |
|---|---|
| 4.) Degrees of freedom | First prototype: one motorized arm joint plus the gripper; more joints are future work |
| 5.) Microcontroller | PIC18F57Q43 Curiosity Nano on all three boards (3.3 V logic) |
| 6.) Motors and drivers | Arm: DFRobot FIT0579 6 V micro metal gearmotor (298:1) with an onsemi FAN8100N H-bridge. Gripper: Kitronik Klaw Mk2 servo claw |
| 7.) Initial sensors | FSR 402 grip-force sensor on the Gripper board; joint position sensing is left to the Arm board's expansion header |
| 8.) Computer vision | Reserved for future expansion |
| 9.) Language and environment | C with MPLAB X, XC8 and MCC Melody |
| 10.) Control interface | User board with E-stop, Start/Pause button, speed knob, status LEDs and buzzer; boards linked by an 8-pin parallel jumper-wire link (see [Message Structure](09-Message%20Structure.md)) |
| 12.) Emergency stop | Normally closed E-stop on the User board drives SAFE_OK; any board that sees SAFE_OK = 0 or a missing wire stops |
| 16.) Replaceable components | Curiosity Nanos on female headers, socketed driver ICs, screw-terminal motor connections and a removable jumper wires |

## Final Status of the Requirements

This table records how far each requirement was met by the final system, as shown in the Team System Verification. The verification was a bench demonstration of the three boards without an assembled arm structure, so the requirements that need a physical arm could not be tested.

| ID | Status | Evidence or reason |
|---|---|---|
| PR-01 | Partly met | The full pick-and-place handshake (move, grip, carry, release, repeat) ran between the three boards; no physical arm was attached |
| PR-02 | Not tested | Needs an assembled arm and position feedback ([Version 2.0](11-Version-2.md)) |
| PR-03 | Partly met | The gripper closed and stopped at the FSR force threshold; a full carry of a test object needs the arm structure |
| PR-04 | Not tested | Needs an assembled arm |
| PR-05 | Partly met | Motion times, speed range and force thresholds are named constants a user can change; no guided calibration procedure yet |
| PR-06 | Not tested | Needs an assembled arm |
| PR-07 | Met | The speed knob changes the arm speed, and move times are editable constants |
| PR-08 | Met | The gripper opens and closes on GRIP_CMD; it also has a stand-alone push-button test |
| PR-09 | Partly met | Setup steps are documented on the team and individual websites; not yet tested with a first-time user |
| PR-10 | Met | Three independent PCBs; the Curiosity Nanos plug into headers and can be replaced |
| PR-11 | Met | Spare-pin expansion headers, including analog-capable pins, are on the boards |
| PR-12 | Met | The E-stop drops SAFE_OK: the arm motor stops at once, the gripper holds, and restart needs a deliberate Start |
| PR-13 | Not tested | Needs an assembled arm base |
| PR-14 | Met | Each board's power budget checks its rails; the 5 V / 3.3 V signal mismatch was handled with a series resistor |
| PR-15 | Partly met | Debug LEDs, test modes and documentation are in place; not tested with a beginner |
| PR-16 | Met | Firmware constants (move time, speed range, thresholds) can be changed and reloaded over USB |
| PR-17 | Met | Parts already in hand were reused; each board's final BOM is on its datasheet |
| PR-18 | Met | Troubleshooting notes, test points and the stand-alone test modes are documented on the websites |

Two of the earlier answers changed in the final build:

* **Logic voltage (question 5):** the Gripper board powers its PIC from 5 V; the other two boards use 3.3 V.
* **Control interface (question 10):** the 8-pin link was wired through a breadboard, not with direct jumper wires.
