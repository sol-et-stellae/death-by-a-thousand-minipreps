# Protocol: two-person, 96-sample Zyppy miniprep

This file is the only source of values for the simulation. A value that is not here is unknown. Show it as "?" and do not guess.

Source: Moose, 2026-12-03, unless a line says otherwise. Lines marked **UNVERIFIED** are the Robot's reading and need Moose's check.

## The idea in one paragraph

Two people prepare 96 plasmid samples with the Zymo Zyppy Plasmid Miniprep Kit. Each sample goes into its own 1.5 mL tube, as in the kit's single-tube protocol, but the people move 6 samples at a time with a 12-channel pipette. Every 12-channel pipette carries only 6 tips, in every other position. That spacing matches the tube rack, so one pipette pass fills 6 tubes in a line. A full plate takes about 3 h for two people.

## Terms

Each term names one thing only. Use these words in the code, the page and the docs.

- **Person 1** works on plate rows A–D. **Person 2** works on plate rows E–H.
- **Pipette**: a 12-channel P1000 pipette. Each person has one. It always carries 6 tips, in every other position.
- **Pass**: one movement of the pipette with its 6 tips. A pass serves the odd wells (1, 3, 5, 7, 9, 11) or the even wells (2, 4, 6, 8, 10, 12) of one plate row.
- **Plate row**: one horizontal line of 12 wells on a 96-well plate, for example A1 to A12.
- **Plate column**: one vertical line of 8 wells, for example A1 to H1.
- **Batch**: 2 plate rows, which is 24 samples. Each person does 2 batches.
- **Culture plate**: a 96-well deep-well plate. Each well holds 600 µL of cells, resuspended in PBS.
- **Lysis plate**: a 96-well deep-well plate. Each well holds 100 µL of 7X Lysis Buffer (blue).
- **Neutralization buffer**: Zyppy Neutralization Buffer (yellow).
- **Reservoir**: one reservoir of neutralization buffer, on ice. The two people share it.
- **Regular tip**: a standard P1000 tip.
- **Wide-orifice tip**: a P1000 tip with a wide opening.
- **Tip box**: a box of tips. After tip prep, each tip box holds tips in every other plate column only.
- **Spare tip box**: an empty tip box that receives tips during tip prep.
- **Tube rack**: the blue rack for 1.5 mL tubes. The distance between its slots is the distance between every other channel of the pipette. A rack row has 12 slots.
- **Capless tube**: a tube without a cap. Size: ? (Moose said 1.5 mL. An August bench label says "Lysis 2mL tubes".)
- **Capped tube**: a 1.5 mL Eppendorf tube with a cap.
- **Pipette mix**: the person aspirates and dispenses in the same wells, to mix. Never write "mix strokes".

## Scope of the MVP

The MVP has four parts. It stops when all 96 samples are in capless tubes in the tube racks.

1. Tip prep
2. Lysis
3. Neutralization
4. Transfer to capless tubes

### 1. Tip prep (show it briefly)

A person does this by hand before the run. It takes a long time in real life. The simulation shows it in a few seconds.

1. Start with a full tip box and a spare tip box.
2. Move every other plate column of tips from the full tip box into the spare tip box.
3. Result: two tip boxes. Each has tips in 6 plate columns, in every other position. Across a row of the box, the pipette picks up 6 tips.

Tip prep is done for regular tips and for wide-orifice tips. The wide-orifice pattern is **UNVERIFIED**, but a pass of 6 tubes requires it.

### 2. Lysis

For each plate row, in 2 passes (odd wells, then even wells):

1. Pick up 6 regular tips.
2. Aspirate all 600 µL of culture from the culture plate.
3. Dispense it *into* the 100 µL of lysis buffer in the lysis plate. This order matters. It lets the person pipette mix at once, without a tip change.
4. Pipette mix.
5. Eject the tips.

Work fast. The lysis timer for the plate row starts at lysis.

### 3. Neutralization, and 4. Transfer to capless tubes

These two parts are one continuous action with the same tips. For each plate row, in 2 passes:

1. Pick up 6 wide-orifice tips.
2. Aspirate 350 µL of neutralization buffer from the reservoir.
3. Dispense it into the lysis plate. The sample is now about 1050 µL.
4. Turn the volume dial up to about 1050 µL with the thumb.
5. Pipette mix. The blue lysate turns yellow when the neutralization is complete.
6. Aspirate all of the sample and dispense it into 6 capless tubes in the tube rack.
7. Eject the tips.

### Timing

- Lysis to neutralization is exactly 2 min for each plate row.
- Each plate row starts 60 s after the one before it. The 60 s gives time for neutralization, pipette mix and transfer to capless tubes.

One batch (confirmed by Moose, 2026-12-03):

| Time | Action |
|---|---|
| 0:00 | Lysis, first plate row |
| 1:00 | Lysis, second plate row |
| 2:00 | Neutralization and transfer, first plate row |
| 3:00 | Neutralization and transfer, second plate row |

### Tube rack layout

- One pass fills 6 slots that are next to each other in one rack row.
- A plate row needs 2 rack rows: one for the odd wells and one for the even wells.
- The second rack row starts one slot to the right (an indent). The indent shows that the two rack rows hold the same plate row.
- Odd wells go in the first rack row, even wells in the second.
- An empty rack row separates one plate row from the next.
- Source: August bench photos, labelled "A·odd", "A·even", "C·odd", "C·even". Moose said any contiguous slots are fine.

### Pipette mix

Do not prescribe how to pipette mix. People pipette mix how they want. The simulation shows a pipette mix but gives no count and no rule.

For reference only, not for the page: Moose's own rule of thumb is 10 times, at 90% of the volume in the well.

## After the MVP (not built yet)

Moose described these steps on 2026-12-03. Values and order are not complete.

- The centrifuge has a 24-place rotor. It holds capless tubes with silica columns in them.
- Columns: the August photos show EconoSpin columns in 2 mL collection tubes, 12 in one rack row, one rack row per plate row. Moose earlier said "zymo column". Which one: ?
- The August photos show two centrifuges on the bench: an Eppendorf 5420 and an Eppendorf 5424.
- Washes: Moose uses a Combitip repeater pipette. He opens the centrifuge, dispenses into one column with one hand, and turns the rotor 1/24 of a turn with the other hand. He does this 24 times. No tube leaves the rotor.
- Flow-through: Moose removes it with a vacuum line. A pipette tip, partly cut off to make it wider, is jammed in the end of the line. He lifts each column briefly out of its tube in the centrifuge and aspirates the flow-through by hand.
- The last step uses capped tubes. ("I think", Moose.)
- The other steps, volumes and times: ?

## Open questions

1. Who fills the lysis plate with 100 µL of lysis buffer, and when? Does the simulation show it?
2. Within one plate row, are the odd pass and the even pass timed separately? Or does the 2 min count from the first pass?
3. Is the reservoir a trough? What does it sit in on the ice?
4. Does each person have their own centrifuge? (The August photos show two. This matters after the MVP.)
5. Are the capless tubes 1.5 mL or 2 mL?
6. In August, one person took plate rows A, C, E and G (alternate rows), in rounds of 2 plate rows. The current decision is A–D and E–H. Does the simulation keep A–D and E–H?
7. Moose's bench labels say "round" ("Round 1", "on deck"). This file says "batch". Rename batch to round?
