# ESP32 Automotive Shift-Light Controller

An eight-channel automotive RPM shift-light controller designed in KiCad for the UC Irvine Anteater Electric Racing Electronics Team's 2026 recruitment project.

## Project Overview

The objective was to design a dashboard indicator system that communicates when a driver should shift gears based on engine RPM. The design was required to use an ESP32-WROOM-32UE microcontroller, a nominal 12 V supply, at least four LEDs, practical MOSFET circuitry, and an additional supporting circuit.

My implementation features:
- Five green LEDs that illuminate sequentially as RPM increases.
- Three red LEDs that provide a shift warning near engine redline.
- Eight N-channel MOSFET low-side switching channels.
- An LM2596S-3.3 buck regulator to supply 3.3 V to the ESP32.
- RPM-based control pseudocode and supporting component calculations.

**Project status:** Schematic and PCB layout design completed. The circuit has not yet been physically fabricated or tested.

## Circuit Schematic

The schematic was designed in KiCad and includes the ESP32, 12V-to-3.3V buck converter, and eight MOSFET-based LED driver channels.

![ESP32 Automotive Shift-Light Circuit Schematic](schematic-preview.png)

## PCB Layout

PCB layout developed in KiCad for the eight-channel shift-light controller.

## Additional Documentation

- [Technical Project Notebook](technical-notebook.pdf) — Original design notes, component research, calculations, and engineering decisions.
- [RPM Control Pseudocode](F1%20Shift%20Light%20Pseudocode.pdf) — LED activation and shift-warning logic.
- [Schematic PDF](AER_F1_Shift_Light_PCB_Schematic.pdf) — Full schematic for viewing without KiCad.

![KiCad PCB Layout](pcb-preview.png)

## Engineering Design Decisions

### 1. Power Regulation

The system receives a nominal 12 V supply, while the ESP32-WROOM-32UE requires 3.3 V. I selected the LM2596S-3.3 switching buck regulator rather than a linear regulator to reduce power dissipation during voltage conversion.

The supporting circuitry includes an inductor, Schottky diode, and input/output capacitors based on the regulator's reference design.

### 2. MOSFET LED Drivers

Each of the eight LED channels uses an N-channel MOSFET configured as a low-side switch.

I selected this architecture because the ESP32's 3.3 V GPIO outputs can control the MOSFET gates while the LEDs operate from the 12 V supply.

Each channel includes:
- A gate resistor to limit transient gate-charging current.
- A gate pulldown resistor to keep the MOSFET off when the GPIO is floating.
- A current-limiting resistor for the LED.

### 3. LED Activation Logic

The display uses five green LEDs and three red LEDs.

As engine RPM increases, the green LEDs illuminate sequentially. Near redline, the red LEDs activate and eventually flash to indicate an approaching shift point.

I developed RPM-dependent control pseudocode to define the lighting sequence without implementing firmware.

### 4. Design Verification and Limitations

I performed component calculations and KiCad electrical-rule checks as part of the design process.

The schematic and PCB layout have been created, but the design has not undergone physical fabrication or electrical testing. Further work includes verifying PCB design-rule compliance, checking component footprints, and conducting hardware validation.

## Additional Documentation

- [Technical Project Notebook](technical-notebook.pdf) — Original design notes, component research, calculations, and engineering decisions.
- [RPM Control Pseudocode](F1%20Shift%20Light%20Pseudocode.pdf) — LED activation and shift-warning logic.
- [Schematic PDF](AER_F1_Shift_Light_PCB_Schematic.pdf) — Full schematic for viewing without KiCad.
