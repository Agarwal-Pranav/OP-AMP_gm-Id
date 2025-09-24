# Two-Stage OP-AMP Design using gm/ID Methodology

This repository contains the design, simulation, and analysis of a two-stage operational amplifier (OP-AMP) using the gm/ID methodology. The work is performed in Cadence Virtuoso, focusing on achieving high gain, stability, and robust analog circuit performance.


## Overview

The two-stage OP-AMP is a fundamental building block in analog circuit design. Leveraging the gm/ID methodology allows for efficient transistor sizing and biasing, balancing performance metrics such as gain, speed, and power consumption.

**Key Features:**
- High open-loop gain
- Stable phase margin
- Reliable operation across process, voltage, and temperature (PVT) variations
- Extensive DC, AC, and transient simulation coverage

## Design Methodology

The design process follows these steps:

1. **Specification Definition:** Set target specs for gain, bandwidth, phase margin, and power.
2. **gm/ID Sizing:** Use gm/ID curves to select optimal transistor sizes for each stage, ensuring efficiency and matching design goals.
3. **Schematic Implementation:** Construct the two-stage OP-AMP in Cadence Virtuoso.
4. **Biasing:** Design bias circuits for proper operation.
5. **Verification:** Simulate DC operating point, AC frequency response, and transient behavior.

## Simulation Results

- **DC Analysis:** Confirms biasing and correct operating points for all transistors.
- **AC Analysis:** Validates gain, bandwidth, and phase margin.
- **Transient Analysis:** Tests step response and stability under switching conditions.

