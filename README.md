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

### 4.1 Buck Converter Operating Principles

### 4.2 Theoretical Calculations

### 1. Design Parameters

| Parameter | Symbol | Value |
|---|---|---:|
| Input Voltage | Vin | 12 V |
| Output Voltage | Vout | 5 V |
| Switching Frequency | fs | 52 kHz |
| Inductance | L | 330 µH |
| Input Capacitance | Cin | 100 µF |
| Output Capacitance | Cout | 330 µF |
| Initial Load Resistance | RL | 100 Ω |
| Assumed Efficiency | η | 80% |

### 2. Theoretical Duty Cycle

The duty cycle represents the percentage of each switching cycle during which the internal transistor remains ON.

$$
D = \frac{V_{out}}{V_{in}}
$$

$$
D = \frac{5}{12} = 0.4167
$$

- **Duty Cycle (ON): 41.67%**
- **Duty Cycle (OFF): 58.33%**

### 3. Switching Period

The switching period represents the duration of one complete switching cycle.

$$
T = \frac{1}{f_s}
$$

$$
T = \frac{1}{52000} = 1.923 \times 10^{-5}\ s
$$

- **Switching Period: 19.23 µs**

### 4. Transistor ON Time

$$
T_{on} = D \times T
$$

$$
T_{on} = 0.4167 \times 19.23
$$

- **ON Time: 8.01 µs**

### 5. Transistor OFF Time

$$
T_{off} = (1-D) \times T
$$

$$
T_{off} = 0.5833 \times 19.23
$$

- **OFF Time: 11.22 µs**

Verification:

$$
T_{on} + T_{off} = 8.01 + 11.22 = 19.23\ \mu s
$$

### 6. Expected Output Current

Using Ohm's Law and an initial load resistance of 100 Ω:

$$
I_{out} = \frac{V_{out}}{R_L}
$$

$$
I_{out} = \frac{5}{100} = 0.05\ A
$$

- **Expected Output Current: 50 mA**

### 7. Expected Output Power

$$
P_{out} = V_{out} \times I_{out}
$$

$$
P_{out} = 5 \times 0.05
$$

- **Expected Output Power: 0.25 W**

### 8. Estimated Input Power

Assuming a converter efficiency of 80%:

$$
P_{in} = \frac{P_{out}}{\eta}
$$

$$
P_{in} = \frac{0.25}{0.80}
$$

- **Estimated Input Power: 0.3125 W**

### 9. Estimated Input Current

$$
I_{in} = \frac{P_{in}}{V_{in}}
$$

$$
I_{in} = \frac{0.3125}{12}
$$

- **Estimated Input Current: 26.04 mA**

### 10. Estimated Power Loss

$$
P_{loss} = P_{in} - P_{out}
$$

$$
P_{loss} = 0.3125 - 0.25
$$

- **Estimated Power Loss: 0.0625 W**

### 11. Theoretical Load Analysis

| Load Resistance | Output Current | Output Power | Est. Input Power | Est. Input Current | Est. Power Loss |
|---:|---:|---:|---:|---:|---:|
| 100 Ω | 50.00 mA | 0.2500 W | 0.3125 W | 26.04 mA | 0.0625 W |
| 47 Ω | 106.4 mA | 0.5319 W | 0.6649 W | 55.41 mA | 0.1330 W |
| 22 Ω | 227.3 mA | 1.136 W | 1.420 W | 118.4 mA | 0.2841 W |
| 10 Ω | 500.0 mA | 2.500 W | 3.125 W | 260.4 mA | 0.6250 W |

### 12. Theoretical Observations

- Output current increases as load resistance decreases.
- Output power increases as load resistance decreases at a constant output voltage.
- Higher input voltage requires a lower ideal duty cycle for a constant output voltage.
- Switching frequency determines the duration of each switching cycle.
- Power losses reduce the overall efficiency of the converter.

### 13. Assumptions and Limitations

- Duty cycle and switching time calculations assume an ideal buck converter operating in continuous conduction mode (CCM).
- Actual switching behavior may differ under light-load conditions and due to component losses.
- An efficiency of 80% is assumed for preliminary power calculations.
- Actual efficiency, voltage regulation, switching behavior, and power losses will be evaluated through simulation and experimental testing.

## 5. Circuit Schematic

### 5.1 Preliminary Hand-Drawn Schematic

![PE-01 Hand-Drawn Schematic](schematics/PE-01-schematic-rev1.webp)

*Figure 1 — Preliminary circuit schematic, Revision 1.0, December 28, 2026.*

## 6. Bill of Materials

The following Bill of Materials documents the electronic components,
prototyping materials, and test equipment acquired for the design,
assembly, and testing of the 12 V to 5 V DC-DC buck converter.

All prices are listed in USD.

### 3.1 Electronic Components

| Ref. | Component | Part Number | Specifications | Qty Required | Qty Purchased | Unit Cost | Total Cost |
|------|-----------|-------------|----------------|-------------:|--------------:|----------:|-----------:|
| U1 | Switching Voltage Regulator | LM2575T-5.0/NOPB | 5 V, 1 A, TO-220-5 | 1 | 3 | $4.49 | $13.47 |
| L1 | Power Inductor | 7447231331 | 330 µH, 1.4 A, 290 mΩ | 1 | 3 | $1.89 | $5.67 |
| D1 | Schottky Diode | 1N5822 | 40 V, 3 A, DO-201 | 1 | 5 | $0.71 | $3.55 |
| C1 | Input Electrolytic Capacitor | EEU-FR1V101B | 100 µF, 35 V, ±20% | 1 | 5 | $0.78 | $3.90 |
| C2 | Output Electrolytic Capacitor | EEU-FC1E331 | 330 µF, 25 V, ±20% | 1 | 5 | $0.77 | $3.85 |
| HS1 | Aluminum Heatsink | TO-220 | Aluminum, TO-220 compatible | 1 | 2 | $0.59 | $1.18 |
| | **Subtotal** | | | | | | **$31.62** |

**Supplier:** DigiKey Electronics

### 3.2 Prototyping Materials and Accessories

| Item | Brand | Specifications | Quantity | Cost |
|------|-------|----------------|----------|-----:|
| Ceramic Capacitor Assortment | BOJACK | 0.1–10 µF, 10 values | 300 pcs | $9.99 |
| Double-Sided Perfboard Kit | QSYZAIL | 5 board sizes, screw terminals, headers and jumpers | 54 pcs | $11.99 |
| Solid-Core Hookup Wire | Ledvillage | 22 AWG, tinned copper, PVC insulation, 6 colors | 180 ft | $15.99 |
| | | | **Subtotal** | **$37.97** |

**Supplier:** Amazon

### 3.3 Test Equipment and Load Testing

| Equipment | Brand | Specifications | Quantity | Cost |
|-----------|-------|----------------|----------|-----:|
| Variable DC Bench Power Supply | NANKADF | 0–30 V, 0–10 A, 300 W | 1 | $44.99 |
| Ceramic Cement Power Resistor Kit | MOKMMKIT | 0.05–100 Ω, 10 W, ±5%, 25 values | 50 pcs | $15.99 |
| | | | **Subtotal** | **$60.98** |

**Supplier:** Amazon

### 3.4 Project Cost Summary

| Category | Cost (USD) |
|----------|-----------:|
| Electronic Components | $31.62 |
| Prototyping Materials and Accessories | $37.97 |
| Test Equipment and Load Testing | $60.98 |
| **Total Listed Material and Equipment Cost** | **$130.57** |
| **Estimated Core Component Cost per Prototype** | **$9.23** |

### 3.5 Engineering Notes

- Additional electronic components were purchased to provide spare parts
  for troubleshooting, replacement, and future design iterations.
- The LM2575T-5.0 is a fixed-output switching regulator that eliminates
  the need for an external feedback voltage divider.
- The power resistor assortment will be used to simulate different
  electrical loads and evaluate converter performance.
- The adjustable DC bench power supply will provide a controlled input
  voltage during initial testing and performance characterization.
- Reusable test equipment and unused inventory are excluded from the
  estimated cost per prototype.
- The estimated prototype cost includes one of each component listed
  in Section 3.1. Perfboard, wiring, connectors, and other consumables
  will be accounted for after final assembly.
- Amazon prices reflect the displayed product listings. Taxes, shipping,
  and order-specific price adjustments are excluded from the listed costs.
- Final component quantities and reference designators are subject to
  revision following schematic development, simulation, and testing.




## 7. Simulation and Analysis

## 8. Hardware Implementation

## 9. Testing and Experimental Results

## 10. Lessons Learned

## 11. Future Improvements

## 12. References