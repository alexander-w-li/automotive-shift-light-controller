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
