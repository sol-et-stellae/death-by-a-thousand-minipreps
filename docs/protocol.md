# Protocol: two-person, 96-sample Zyppy miniprep

This file is the only source of values for the simulation. A value that is not here is unknown. Show it as "?" and do not guess.

Source: Moose, 2026-12-03 and 2026-12-04, unless a line says otherwise. Lines marked **UNVERIFIED** are the Robot's reading and need Moose's check.

## The idea in one paragraph

Two people prepare 96 plasmid samples with the Zymo Zyppy Plasmid Miniprep Kit. Each sample goes into its own 1.5 mL tube, as in the kit's single-tube protocol, but the people move 6 samples at a time with a 12-channel pipette. Every 12-channel pipette carries only 6 tips, in every other position. That spacing matches the tube rack, so one pipette pass fills 6 tubes in a line. A full plate takes about 3 h for two people.

## Terms

Each term names one thing only. Use these words in the code, the page and the docs.

- **Person 1** works on plate rows A, C, E and G. **Person 2** works on plate rows B, D, F and H. Alternate plate rows keep the work even when the plate is not full.
- **Pipette**: a 12-channel P1000 pipette. Each person has one. It always carries 6 tips, in every other position.
- **P200 pipette**: a 12-channel P200 pipette. It fills the lysis plate. It is not "the pipette".
- **Pass**: one movement of the pipette with its 6 tips. A pass serves the odd wells (1, 3, 5, 7, 9, 11) or the even wells (2, 4, 6, 8, 10, 12) of one plate row.
- **Plate row**: one horizontal line of 12 wells on a 96-well plate, for example A1 to A12.
- **Plate column**: one vertical line of 8 wells, for example A1 to H1.
- **Round**: 2 plate rows of one person, which is up to 24 samples. With a full plate, each person does 2 rounds. (The bench labels say "Round 1" and "on deck".)
- **Samples**: 1 to 96. They fill the plate along each plate row, from A1 to A12, then B1, and so on. Example: 49 samples fill A1 to D12, plus E1.
- **Culture plate**: a 96-well deep-well plate. Each well holds 600 µL of cells, resuspended in PBS.
- **Lysis plate**: a 96-well deep-well plate. Each well holds 100 µL of 7X Lysis Buffer (blue).
- **Neutralization buffer**: Zyppy Neutralization Buffer (yellow).
- **Reservoir**: one trough of neutralization buffer. It sits directly on ice. The two people share it.
- **Regular tip**: a standard P1000 tip.
- **Wide-orifice tip**: a P1000 tip with a wide opening.
- **Tip box**: a box of tips. After tip prep, each tip box holds tips in every other plate column only.
- **Spare tip box**: an empty tip box that receives tips during tip prep.
- **Tube rack**: the blue rack for 1.5 mL tubes. The distance between its slots is the distance between every other channel of the pipette. A rack row has 12 slots. The orientation of the tube rack matters, because the slot distance must match the pipette.
- **Lysate tube**: a 2 mL tube without a cap. It receives the neutralized lysate. Each lysate tube has a label with its well, for example "A1".
- **Capless tube**: a 1.5 mL Eppendorf tube without a cap. It is used after the MVP.
- **Capped tube**: a 1.5 mL Eppendorf tube with a cap.
- **Pipette mix**: the person aspirates and dispenses in the same wells, to mix. Never write "mix strokes".

## Scope of the MVP

The MVP has four parts. It stops when all samples are in lysate tubes in the tube racks.

1. Preparation
2. Lysis
3. Neutralization
4. Transfer to lysate tubes

### 1. Preparation (show it briefly)

The culture plate arrives ready: Moose pellets the cultures the day before (15 min at 1,500 rcf), then resuspends each pellet in 600 µL of PBS by shaking at 900 rpm. The simulation starts after that.

Preparation has three tasks: tip prep, labelling the lysate tubes, and filling the lysis plate. Any person can do each task.

#### Tip prep

A person does this by hand before the run. It takes a long time in real life. The simulation shows it in a few seconds.

1. Start with a full tip box and a spare tip box.
2. Move every other plate column of tips from the full tip box into the spare tip box.
3. Result: two tip boxes. Each has tips in 6 plate columns, in every other position. Across a row of the box, the pipette picks up 6 tips.

Tip prep is done for regular tips and for wide-orifice tips. The wide-orifice pattern is **UNVERIFIED**, but a pass of 6 tubes requires it.

#### Label the lysate tubes

Label one lysate tube for each sample with its well ("A1", "A2" …). Put the lysate tubes in the tube rack in the layout below.

#### Fill the lysis plate

Put 100 µL of 7X Lysis Buffer (blue) in each well that has a sample, with the P200 pipette. Number of tips: ?

### 2. Lysis

For each plate row, in 2 passes (odd wells, then even wells):

1. Pick up 6 regular tips.
2. Aspirate all 600 µL of culture from the culture plate.
3. Dispense it *into* the 100 µL of lysis buffer in the lysis plate. This order matters. It lets the person pipette mix at once, without a tip change.
4. Pipette mix.
5. Eject the tips.

Work fast. The lysis timer for the plate row starts at lysis.

### 3. Neutralization, and 4. Transfer to lysate tubes

These two parts are one continuous action with the same tips. For each plate row, in 2 passes:

1. Pick up 6 wide-orifice tips.
2. Aspirate 350 µL of neutralization buffer from the reservoir.
3. Dispense it into the lysis plate. The sample is now about 1050 µL.
4. Turn the volume dial up to about 1050 µL with the thumb.
5. Pipette mix. The blue lysate turns yellow when the neutralization is complete.
6. Aspirate all of the sample and dispense it into 6 lysate tubes in the tube rack.
7. Eject the tips.

### Timing

- Lysis to neutralization is exactly 2 min for each plate row. One timer runs for each plate row.
- The odd pass and the even pass of a plate row happen one after the other, at lysis and again at neutralization. The gap between them is about the same both times, so each pass also gets about 2 min. The simulation does not time the passes separately.
- Why the 60 s offset between plate rows: the time to pipette one plate row varies too much to hit 2 min by eye. A fixed 60 s start for each plate row makes the 2 min easy to keep.
- Each plate row starts 60 s after the one before it, for the same person. The 60 s gives time for neutralization, pipette mix and transfer to lysate tubes.
- The two people work at the same time, each on their own plate rows.

One round (confirmed by Moose, 2026-12-03):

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
- Another layout is fine when it is needed to fit the tubes on one tube rack. The slot distance must still match the pipette. (Moose, 2026-12-04, about a photo where plate rows E and G sit differently.)

### Pipette mix

Do not prescribe how to pipette mix. People pipette mix how they want. The simulation shows a pipette mix but gives no count and no rule.

For reference only, not for the page: Moose's own rule of thumb is 10 times, at 90% of the volume in the well.

## After the MVP (not built yet)

Moose described these steps on 2026-12-03. Values and order are not complete.

- Each person has their own centrifuge with a 24-place rotor: an Eppendorf 5420 and an Eppendorf 5424 (August photos). It holds capless tubes with silica columns in them.
- Centrifuge speeds and times: follow the Zyppy kit protocol (see "Zyppy kit protocol" below).
- Columns: Zyppy columns or EconoSpin columns. Either works. EconoSpin columns cost less. The August photos show EconoSpin columns in 2 mL collection tubes, 12 in one rack row, one rack row per plate row.
- Washes: Moose uses a Combitip repeater pipette. He opens the centrifuge, dispenses into one column with one hand, and turns the rotor 1/24 of a turn with the other hand. He does this 24 times. No tube leaves the rotor.
- Flow-through: Moose removes it with a vacuum line. A pipette tip, partly cut off to make it wider, is jammed in the end of the line. He lifts each column briefly out of its tube in the centrifuge and aspirates the flow-through by hand.
- After the second wash, a dry spin removes the remaining ethanol.
- The last step uses capped tubes. ("I think", Moose.)
- The other steps, volumes and times: as in the Zyppy kit protocol below, except where Moose's notes differ.

### Zyppy kit protocol

Source: Zymo Research, *Zyppy™ Plasmid Miniprep Kit* instruction manual, Ver. 1.2.6, catalog nos. D4036, D4019, D4020 and D4037, page 4. https://files.zymoresearch.com/protocols/_d4019_d4020_d4036_d4037_zyppy_plasmid_miniprep_kit.pdf (read 2026-12-04).

The kit protocol runs at room temperature (15–30 °C). All centrifugation steps run at 11,000–16,000 ×g (manual, page 6).

| Kit step | Action | Volume | Spin |
|---|---|---|---|
| 1 | 600 µL of culture in a 1.5 mL tube | 600 µL | — |
| 2 | Add 7X Lysis Buffer (blue). Go to step 3 within 2 min. The sample turns from opaque to clear blue. | 100 µL | — |
| 3 | Add cold Neutralization Buffer (yellow). Mix. The sample turns yellow and a yellowish precipitate forms. | 350 µL | — |
| 4 | Centrifuge. | — | 11,000–16,000 ×g, 2–4 min |
| 5 | Move the supernatant into a Zymo-Spin IIN column. Do not disturb the pellet. | ~900 µL | — |
| 6 | Put the column in a collection tube and centrifuge. | — | 15 s |
| 7 | Discard the flow-through. Put the column back in the same collection tube. | — | — |
| 8 | Add Endo-Wash Buffer. Centrifuge. No need to empty the collection tube. | 200 µL | 30 s |
| 9 | Add Zyppy Wash Buffer. Centrifuge. | 400 µL | 1 min |
| 10 | Move the column into a clean 1.5 mL tube. Add Zyppy Elution Buffer to the column matrix. Wait 1 min at room temperature. | 30 µL | — |
| 11 | Centrifuge to elute. | — | 30 s |

Other facts from the manual:

- Storage: Neutralization Buffer at 4–8 °C. It contains RNase A (200 µg/mL). The other buffers at room temperature.
- Before first use: add ethanol to the Zyppy Wash Buffer concentrate (24 mL of 100% ethanol to the 6 mL bottle; other sizes in the manual).
- If the 7X Lysis Buffer has a precipitate: 30–37 °C for 30 min, then invert. Do not microwave.
- Pure water (neutral pH) can replace the elution buffer.
- Large plasmids (> 10 kb): wait 5–10 min before the elution spin, use elution buffer at 50 °C, and elute in ≥ 50 µL.

### Where Moose's protocol differs from the kit

- Kit step 1: the kit lyses LB culture directly. Moose pellets the cultures and resuspends them in 600 µL of PBS.
- Kit steps 2–3: the kit mixes by inversion. Moose uses pipette mix, 6 samples at a time.
- After kit step 9: Moose adds a dry spin at 16,000 ×g (rcf) for 1 min, to remove the remaining ethanol.
- Kit steps 10–11: Moose elutes with ultrapure water (UPW). A Falcon tube of UPW waits in the bead bath (about 45–50 °C) until elution. Then he pours a few mL into a reservoir on the bench. Volume per column: ? (An August bench note says "Added 50µL RT UPW".)
- Moose's observation (2026-12-04): the UPW probably loses much of its heat in the room-temperature reservoir.

## Open questions

1. How many tips does the P200 pipette carry when it fills the lysis plate: 12, or 6 in every other position?
2. How much UPW goes on each column at elution? (After the MVP.)
