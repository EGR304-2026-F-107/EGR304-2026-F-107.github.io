---
title: Resources
---

## Final System Images

![Team 107 system during the Team System Verification](image/final/Team107_System_Verification.jpg)
**Figure 1:** The final Team 107 system during the Team System Verification. The Arm Motion Control board is at the top, the Gripper & Object Handling board at the left (with the FSR 402 force sensor), and the User Controls & Safety board at the right (with the speed knob, buttons and buzzer). The breadboard in the middle is used only as the eight-wire bus between the team headers.

![Arm Motion Control board, assembled](image/final/PCB_Assembled_Top.jpg)
**Figure 2:** The finished Arm Motion Control board, with the Curiosity Nano, the FAN8100N H-bridge and the J3 team header.

![Arm Motion Control board, bare PCB](image/final/PCB_Raw_Top.jpg)
**Figure 3:** The bare Arm Motion Control PCB as received from the manufacturer, with the YR initials and the TEAM107 marking.

More photos of each board are on the individual datasheets:

* [Arm Motion Control (Yixiang Ren)](https://crackoxide.github.io/CrackOxide_EGR304_Fall26.github.io/06-PCB-Design/PCB-Design/)
* [Gripper & Object Handling (Canyon Miller)](https://canyonmill60.github.io/EGR304DataSheetTemplate/)
* [User Controls & Safety (Dunyue Yang)](https://idtrfmnhcw.github.io/idtrfmnhcw_EGR304_F26.github.io/)

## Videos

No video of the final system has been uploaded yet. A video added later will be embedded here.

## CAD

No 3D-printed or machined parts were designed for this project, so there are no SolidWorks or Fusion 360 files. The only mechanical design is in each board's KiCad project: the PCB outlines and mounting holes.

## Code

Each board's final MPLAB X project is on its teammate's datasheet:

| Subsystem | Code page |
|---|---|
| Arm Motion Control | [Microcontroller Code](https://crackoxide.github.io/CrackOxide_EGR304_Fall26.github.io/07-Microcontroller-Code/Microcontroller-Code/) and [Resources (final project zip, firmware 1.3)](https://crackoxide.github.io/CrackOxide_EGR304_Fall26.github.io/09-Resources/Resources/) |
| Gripper & Object Handling | [Individual datasheet](https://canyonmill60.github.io/EGR304DataSheetTemplate/) |
| User Controls & Safety | [User Controls & Safety firmware](https://idtrfmnhcw.github.io/idtrfmnhcw_EGR304_F26.github.io/08%20Microcontroller%20Code/) |

## Source Files for the Team Diagrams

| Diagram | Source package |
|---|---|
| Team block diagram (draw.io and PNG) | [Team107_Updated_Block_Diagram.zip](image/Team107_Updated_Block_Diagram.zip) |
| Process diagram (Mermaid and PNG) | [Team107_Process_Diagram_source.zip](image/Team107_Process_Diagram_source.zip) |
| Message sequence (Mermaid and PNG) | [Team107_Updated_Message_Sequence_source.zip](image/Team107_Updated_Message_Sequence_source.zip) |
| User Controls firmware flowchart (draw.io and PNG) | [Team107_UserControls_Firmware_Flowchart_source.zip](image/Team107_UserControls_Firmware_Flowchart_source.zip) |
| User Controls state diagram (draw.io and PNG) | [Team107_UserControls_State_Diagram_source.zip](image/Team107_UserControls_State_Diagram_source.zip) |

The UML diagrams for the top 5 software changes are written in Mermaid directly on the [Team Block Diagram](06-team-block-diagram.md#top-5-changes-to-the-software-design-since-the-software-proposal) page, so their source is in that page's Markdown.
