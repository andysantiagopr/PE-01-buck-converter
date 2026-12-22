# PE-01 | From 12 V to a regulated 5 V

**Winter intersession · five weeks · first session 45 minutes**

Build a low-voltage DC supply on perfboard. A bench supply provides 12 V. The LM2575 switches that input on and off. An inductor and capacitor smooth the pulses into a 5 V output. A feedback wire tells the chip what voltage reached the load so it can adjust the switching. A removable resistor stands in for a device using that power.

**Engineering question** — When the load goes from 50 to 500 mA, how much does the output voltage change, and how efficiently does the converter deliver power?

## Session 1 | Draw it before you build it

1. **5 minutes.** Open the project in VS Code. Read the README and put the engineering question into your own words in the journal.
2. **15 minutes.** Open [TI's LM2575-N datasheet](https://www.ti.com/lit/ds/symlink/lm2575-n.pdf) at printed page 12, Figure 25, fixed output. Sketch it by hand. Label VIN, SW, GND and VOUT. Add a load resistor between VOUT and GND. Use the values in the parts table below.
3. **10 minutes.** Trace current with two colors. During ON, follow VIN through the internal switch and inductor to the load and back to the source. During OFF, start at ground, go through the diode to SW, then through the inductor and load back to ground. The inductor current continues in the same direction. The capacitor takes or supplies the difference between inductor current and load current.
4. **10 minutes.** Predict the duty cycle and the current and power of a 10 Ω load. Check your work below.
5. **5 minutes.** Save a photo of your sketch and one question. Explain why the output connector goes after the inductor. Stop here today.

### Check your work

For ideal continuous inductor current, average inductor voltage over a full cycle is zero. During ON it sees 12 − 5 = 7 V. During OFF it sees approximately −5 V. So 7D − 5(1 − D) = 0, giving D = 5/12 = **41.7%**. D is the fraction of each cycle that the switch is on.

At a nominal 52 kHz, one cycle lasts 19.23 µs. The ideal ON time is 8.01 µs. Real diode and switch drops change this. The fixed regulator controls duty cycle automatically.

At 5 V, current I = V/R and resistor power P = V²/R. These are predictions.

| Load | Current | Dissipation |
|---|---:|---:|
| 100 Ω | 50 mA | 0.25 W |
| 47 Ω | 106 mA | 0.53 W |
| 20 Ω | 250 mA | 1.25 W |
| 10 Ω | 500 mA | 2.50 W |

## Materials | One prototype

Based on the shopping selections. Record the exact manufacturer and part number from each bag before assembly. Quantities below are for use on the bench, independent of pack size.

| ID | Qty | Selected specification | Job and verification |
|---|---:|---|---|
| U1 | 1 | TI LM2575T-5.0/NOPB, fixed 5 V, TO-220-5, 52 kHz nominal | Switch and controller. Confirm fixed 5 V suffix and package drawing. |
| L1 | 1 | 330 µH power inductor | Smooths current. Verify saturation current of at least 1.5 A as a project target, thermal current rating and winding resistance. |
| D1 | 1 | 1N5822 Schottky, nominal 3 A, 40 V | Carries current during OFF. Verify exact diode datasheet and band orientation. |
| CIN | 1 | 100 µF, 35 V aluminum electrolytic | Supplies pulsed input current. Verify ripple current rating and polarity. |
| COUT | 1 | 330 µF, 25 V aluminum electrolytic | Smooths output. Check equivalent series resistance (ESR) at switching frequencies and ripple rating. TI warns that below 0.05 Ω can cause instability in continuous operation. |
| CB | 0–1 | 100 nF, 50 V ceramic, marked 104 | Optional local input bypass in parallel with CIN. Dielectric unspecified. |
| J1, J2 | 2 | Two-position screw terminals, 5.08 mm pitch | Input and output. Dry-fit pins and check current rating. |
| Board | 1 | 2.54 mm isolated-pad perfboard | Keep the power stage compact even on a large board. |
| Wire | As needed | 22 AWG solid copper hookup wire | Short links. Red for positive rails and black for ground. |
| Sink | 0–1 | TO-220 heatsink | Check mounting clearance and tab connection before fitting. |
| Loads | 1 each | 100, 47, 20 and 10 Ω, 10 W each | External loads used one at a time. Measure resistance cold and disconnected. |

Changes from the first plan include 1N5822 in place of 1N5819, a 25 V output capacitor in place of 16 V, and 20 Ω in place of 22 Ω. TI's test circuit uses some different parts. Verify substitutions against the design guidance before powering up.

**Bench equipment** — NANKADF 0–30 V / 0–10 A adjustable supply set for 12 V, multimeter, insulated leads, soldering iron, solder, cutters, strippers, eye protection, ventilation and a heat-resistant surface. Use a lab oscilloscope for ripple if available. A DC meter alone cannot establish switching ripple.

## Week 2 | Simulate and draw the real circuit

1. Open simulations/buck.cir in LTspice and run the transient simulation. Add traces V(sw), V(out) and I(L1), with current in its own pane. Inspect startup, then zoom into the final 60 µs.
2. Measure the pulse period, peak and minimum inductor current, and output voltage. Save a screenshot with units. Does current rise during ON and fall during OFF?
3. Change only Rload from 10 to 100 Ω. Rerun. Look for current reaching zero. This open-loop model lacks feedback, so the output may rise at light load. Never use its fixed duty cycle as a hardware instruction.
4. Draw the real regulator circuit separately in KiCad or on paper. Check the package orientation against TI's connection diagram. Use this checklist for the fixed TO-220 device.

| Node | Connect together |
|---|---|
| VIN | J1 positive, U1 pin 1, CIN positive, optional CB lead |
| SW | U1 pin 2, D1 banded cathode, first end of L1 |
| VOUT | Second end of L1, COUT positive, J2 positive, U1 pin 4 feedback sensed at COUT positive |
| GND | J1 and J2 negatives, U1 pin 3, U1 pin 5 for always enabled, D1 anode, both electrolytic negatives, remaining CB lead |

**Pin 2 carries switching pulses. Take the regulated 5 V from VOUT after L1.** Follow TI Figure 25 for physical routing. A connection table alone cannot show loop area.

## Week 3 | Build with power disconnected

1. Check the actual component datasheets against the materials table. Resolve unknown ratings before testing. Practice soldering on a spare pad.
2. Draw a top view and a mirrored solder-side view. Place CIN and D1 right at U1. Keep the loop from CIN through U1 and D1 back to CIN very small. Use a compact common ground near pin 3. Avoid long ground chains.
3. Dry-fit U1, L1 and COUT. Keep SW short and route the feedback wire away from SW and the inductor. Mark J1 and J2 polarity.
4. Solder the power stage in small groups, checking each joint. Add feedback, pin 5 ground and connectors. Photograph both sides.
5. Verify each node against the drawing with the board unpowered and discharged. Inspect for bridges, reversed electrolytics and a reversed diode. A capacitor can cause a brief continuity beep. Investigate a persistent rail short. L1 normally has low DC resistance, so continuity through it is expected.
6. Compare the board and schematic with TI Figure 25 or have a lab instructor review them before power-up.

## Week 4 | First power and load tests

1. Use only the low-voltage DC outputs. With the board disconnected, set 12 V and an initial 0.10 A current limit per the supply manual. Verify polarity and voltage with the meter. Disable the output before attaching J1. Leave J2 unloaded.
2. Put the meter in DC volts with leads in COM and V. Connect across J2. Enable briefly. Expect near 5 V. No-load is a sanity check. If voltage is clearly wrong, current limiting persists, or anything heats rapidly, disable immediately and inspect. Do not increase current to force startup.
3. Disable output, verify discharge and connect 100 Ω across J2. Keep resistors off the board on a nonflammable surface. Enable, record readings, then power down before changing loads. Repeat with 47, 20 and 10 Ω. Let loads cool.
4. After a successful lighter test, allow more input current for the next load. At 75% efficiency, expected input current is Pout/(12 × 0.75). For 20 Ω that is about 0.14 A and for 10 Ω about 0.28 A. Suggested input limits for those steps are 0.20 A and 0.35 A respectively. Verify the supply stays in constant voltage mode. Investigate any unexpected current or heating before continuing.
5. Record VIN at J1 and VOUT at J2. Estimate IOUT from VOUT and actual load resistance. Use the supply reading for an approximate IIN and note its precision. Never put a meter in current mode across an output. For ripple, verify the circuit ground and scope earth connection with lab staff, then use a short ground spring at COUT negative and probe COUT positive. Never clip scope ground to SW.
6. Stop at 500 mA for this build. Log unmeasured temperature or ripple as unknown. A steady meter reading alone cannot prove stability.

## Week 5 | Show the evidence

- Calculate Pin = Vin × Iin, Pout = Vout × Iout, efficiency = 100 × Pout/Pin and loss = Pin − Pout. Use amperes. If input current rounds to zero, leave efficiency blank. Recheck any apparent efficiency over 100%.
- Plot measured Vout and efficiency against load current. Report Vout at 50 mA minus Vout at 500 mA in millivolts. Check the proposed 4.75–5.25 V band at each load and the >75% efficiency goal at 500 mA.
- Put the finished photo, key measurements and plots in the README. Keep simulated and measured data separate. Include a problem you diagnosed and what you would change on a PCB.

### References

- [TI LM2575-N datasheet, Rev. E](https://www.ti.com/lit/ds/symlink/lm2575-n.pdf) — connection diagrams, Figure 25, fixed output design procedure and capacitor guidance on printed page 18.
- [Vishay 1N5822 family reference](https://www.vishay.com/docs/88526/1n5820.pdf) — verify the actual manufacturer on the bag.
