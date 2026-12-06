---
title: Reflection
---

## Lessons Learned

These are the ten most important things Team 107 learned while designing, building and integrating the Simple Educational Robotic Arm.

1. **Agree on the physical interface before anyone lays out a PCB.**
    * We agreed early on the eight signals and their pin numbers, but not on one connector type, its orientation, or the cable that would join the three boards.
    * When the boards came back, no single cable fitted all three. The lab also had no female-to-female jumper wires, so the final system was wired through a breadboard with loose wires.
    * The signal definitions were the easy part; the connector and cable needed the same attention.
2. **Agree on one logic voltage for the whole team.**
    * Two boards ran their PICs at 3.3 V and one at 5 V, because each board's power design was made separately.
    * We found the mismatch only when we compared schematics before connecting the boards, and we had to add a series resistor on OBJ_HELD.
    * A single line in the interface definition, "all signals are 0 / 3.3 V", would have prevented it.
3. **Simple signals are easy to debug.**
    * Using one wire per signal, with exactly one board driving each wire, meant every message could be checked with a multimeter or an LED.
    * When something did not work, we could tell within seconds which board was not driving its line.
4. **Design every input to fail safe.**
    * Pull-down resistors, outputs that start low at reset, and a rule that a stop needs a deliberate Start press made the system stop whenever a wire came loose.
    * This mattered more than we expected, because the breadboard wiring did come loose during testing.
5. **Give every board a way to test itself alone.**
    * Each board had a stand-alone test mode: motor and link tests on the Arm board, a push-button gripper test on the Gripper board, and signal logging on the User board.
    * With these, each teammate could finish their own check-off without waiting for the others, and integration started from three known-good boards.
6. **Read each other's code before integrating.** We found a real bug only by reading all three programs side by side:
    * The Gripper board freezes when RUN_REQ goes low, so a pause made the Arm board's grip timeout expire and report a false fault.
    * Each program was correct on its own; the problem was in how they worked together.
7. **Mechanical details change the software.**
    * The gripper servo turned the wrong way because of how it was mounted on the claw.
    * Keeping directions, positions and thresholds as named constants made changes like this quick, instead of a search through the code.
8. **Check part availability and vendor rules early.**
    * One motor had to be replaced late in the design, because the original supplier was not an approved vendor.
    * Checking the approved-vendor list, stock and price before finishing component selection would have saved a schematic and BOM revision.
9. **Bring up hardware in a fixed order.**
    * Soldering the power section first, then measuring every rail at the test points before plugging in the microcontroller, protected the Curiosity Nano boards.
    * Test points and a GND point beside each rail made this quick.
10. **Keep the documentation in step with the hardware.**
    * As the design changed (new motor, single gripper connector, breadboard bus, firmware versions), older pages kept describing earlier plans.
    * Updating the schematic, BOM, connection tables and code version every time something changed was much easier than fixing everything at the end.

## Recommendations for Future Students

1. **Learn KiCad before the schematic assignment.** Practice the full flow on a small circuit: symbol, footprint, PCB, design rules check and Gerber export. Checking footprints against the real parts takes longer than drawing the schematic.
2. **Learn MCC Melody and the pin limits of your microcontroller early.** On the PIC18F57Q43 the PWM outputs can only be routed to some ports. Set up a quick MCC project to confirm every peripheral can reach the pin you plan to use before you draw the schematic.
3. **Practice through-hole soldering and using a multimeter.** Being able to solder cleanly, measure voltage and check continuity will save hours of debugging when your PCB arrives.
4. **Get comfortable with Git, GitHub and Markdown.** Commit and push small changes often, check that the site builds after every push, and keep source files (draw.io, KiCad, MPLAB X) in the repository, not only exported images.
5. **Write a one-page interface agreement with your teammates in the first weeks.** It should list the signals, pin numbers, connector type, cable, logic voltage and who drives each signal. Have everyone design to it, and connect two boards with simple test code as early as possible.
