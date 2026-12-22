# PE-01 | DC-DC Buck Converter

## 1. Project Overview

This project focuses on the design, simulation, construction, and testing of a DC-DC buck converter capable of stepping down a 12 V DC input to a regulated 5 V DC output.

The primary purpose of this project is to develop a foundational understanding of power electronics and analog electronics while gaining practical experience with electrical engineering equipment, circuit analysis, hardware assembly, testing, and technical documentation.

Buck converters are fundamental building blocks in modern electrical systems, with applications ranging from USB chargers and consumer electronics to unmanned aerial vehicles (UAVs), aircraft, and naval vessels. These systems rely on efficient voltage conversion to supply electronic components with their required operating voltages.

This project follows a hands-on, learning-by-doing approach, combining independent research, manufacturer datasheets, AI-assisted learning, circuit simulation, and physical experimentation. The Texas Instruments LM2575 reference design serves as the foundation for the circuit implementation.

Project success will be evaluated through the construction of a functional prototype, verification of output voltage regulation, measurement of power conversion efficiency, and comprehensive documentation of the design process, experimental results, challenges, and lessons learned. 


## 2. Engineering Objectives

- Design, construct, and validate a functional DC-DC buck converter prototype.
- Develop practical experience with LTspice for circuit simulation and KiCad for schematic design.
- Develop proficiency in operating electrical engineering laboratory equipment and following appropriate safety procedures.
- Produce professional engineering documentation throughout the project lifecycle.
- Interpret and apply manufacturer datasheets, technical specifications, and circuit schematics, with particular emphasis on the Texas Instruments LM2575 switching regulator.
- Perform theoretical calculations and compare predicted circuit behavior with simulated and experimental results.
- Develop practical troubleshooting and problem-solving skills through hands-on experimentation.
- Publish the completed project on GitHub and seek constructive feedback from professors, fellow engineering students, and industry professionals to identify opportunities for improvement. 

## 3. Design Requirements

The DC-DC buck converter shall be designed, simulated, constructed,
and tested according to the following electrical, physical, and
performance requirements.

### 3.1 Electrical Specifications

| Parameter | Requirement | Unit |
|---|---:|---|
| Input Voltage | 12 | V DC |
| Nominal Output Voltage | 5 | V DC |
| Output Voltage Tolerance | ±5 | % |
| Minimum Acceptable Output Voltage | 4.75 | V |
| Maximum Acceptable Output Voltage | 5.25 | V |
| Initial Output Current Range | 50–500 | mA |
| Maximum Output Current (Stretch Goal) | 1 | A |
| Maximum Output Power (Stretch Goal) | 5 | W |
| Nominal Switching Frequency | 52 | kHz |
| Target Conversion Efficiency at 500 mA | >75 | % |
| Converter Topology | Asynchronous Buck | — |
| Regulation Method | Closed-Loop Feedback | — |

### 3.2 Hardware Requirements

- Utilize the Texas Instruments LM2575T-5.0 switching regulator.
- Implement the converter using individual electronic components.
- Incorporate a 330 µH power inductor for energy storage.
- Incorporate a 1N5822 Schottky diode for freewheeling current.
- Utilize input and output capacitors for voltage filtering.
- Construct the circuit on a solderable perfboard.
- Provide dedicated input and output screw terminals.
- Follow manufacturer recommendations for component placement,
  grounding, and switching current paths.
- Verify component voltage, current, and thermal ratings prior
  to operation.

### 3.3 Software and Equipment Requirements

| Software / Equipment | Purpose |
|---|---|
| LTspice | Circuit simulation and waveform analysis |
| KiCad | Schematic capture |
| VS Code | Technical documentation |
| GitHub | Version control and project portfolio |
| Python | Data analysis and visualization |
| DC Bench Power Supply | Controlled DC input |
| Digital Multimeter | Voltage and current measurements |
| Oscilloscope | Switching waveform and voltage ripple analysis |
| Soldering Station | Physical circuit assembly |

### 3.4 Testing and Validation Requirements

The converter shall be evaluated under different resistive loads
to determine its electrical performance and operating characteristics.

| Load Resistance | Expected Output Current | Expected Output Power |
|---|---:|---:|
| 100 Ω | 50 mA | 0.25 W |
| 47 Ω | 106 mA | 0.53 W |
| 20 Ω | 250 mA | 1.25 W |
| 10 Ω | 500 mA | 2.50 W |

- Verify output voltage under no-load and loaded conditions.
- Evaluate voltage regulation across the specified load range.
- Measure input and output voltage and current.
- Calculate power conversion efficiency.
- Observe switching waveforms and output voltage ripple
  using an oscilloscope when available.
- Evaluate component temperatures during operation.
- Compare theoretical, simulated, and experimental results.
- Document discrepancies and potential design improvements.

### 3.5 Safety Requirements

- Perform initial testing using a current-limited DC bench supply.
- Verify component polarity and circuit continuity before
  applying power.
- Disconnect power before modifying circuit connections.
- Remain within manufacturer-specified component ratings.
- Monitor components for excessive heating.
- Perform full-load testing only after successful lower-current
  validation and thermal assessment.

### 3.6 Documentation Requirements

- Project overview and engineering objectives.
- Component datasheets and bill of materials (BOM).
- Circuit schematic and theoretical calculations.
- LTspice simulation files and waveform captures.
- Hardware assembly photographs.
- Experimental measurements and performance graphs.
- Troubleshooting records and lessons learned.
- Final engineering report.

## 4. Theory of Operation

## 5. Circuit Schematic

## 6. Bill of Materials

## 7. Simulation and Analysis

## 8. Hardware Implementation

## 9. Testing and Experimental Results

## 10. Lessons Learned

## 11. Future Improvements

## 12. References