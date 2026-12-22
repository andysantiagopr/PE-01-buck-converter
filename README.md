# PE-01 | 12 V to 5 V buck converter

**Stage — design and simulation.** No hardware results yet.

I’m building a small regulated 5 V supply from a 12 V DC source using a fixed-output TI LM2575 and individual through-hole parts. My first question is whether the output stays near 5 V as the load current increases tenfold. My second is how much input power becomes heat or other losses.

## What counts as success?

- [ ] Explain both switching states and predict duty cycle, period and load power.
- [ ] Run an open-loop simulation and explain why real feedback matters.
- [ ] Draw the fixed-output schematic, verify part ratings and assemble a compact soldered board.
- [ ] Test 100, 47, 20 and 10 Ω loads separately at 12 V input. My proposed project criterion is 4.75–5.25 V at every load. This is a project tolerance, not a chip guarantee.
- [ ] Aim for efficiency above 75% at 500 mA. Report the measured result even if it misses the goal.
- [ ] Publish voltage and efficiency plots, build photos and a short report identifying one design improvement.

The first build targets 50–500 mA (up to 2.5 W). The regulator's 1 A rating is a stretch goal for a later test after verifying current ratings, layout and temperatures.

## Work plan

| Week | Task | Evidence |
|---|---|---|
| 1 | Define requirements, sketch current paths and calculate predictions | [Guide](docs/PE-01-Build-Guide.md) and [journal](docs/journal.md) |
| 2 | Run [LTspice model](simulations/buck.cir) and draw the hardware schematic | Annotated plots and pin numbers |
| 3 | Check part numbers, plan the layout and solder | Final parts list and both sides of board |
| 4 | Power up with a current limit and test one load at a time | [Measurement log](measurements/bench.csv) |
| 5 | Compare predictions, simulation and measurements | [Report outline](docs/report.md) and demo |

Start with Session 1 in the guide. Keep the first sketch even if you revise it.
