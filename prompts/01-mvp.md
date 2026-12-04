Build the first version (the MVP) of an animated simulation of a plasmid miniprep. The simulation shows people in the lab how two people prepare 96 samples together at one bench. It runs in a web browser, from this repo.

Read `docs/protocol.md` before you start. It gives the steps, the volumes, the timing and the terms. It is the only source of values. Then read `docs/decisions.md`.

## Scope

The MVP has four parts, in this order: tip prep, lysis, neutralization, and transfer to capless tubes. It stops when all 96 samples are in capless tubes in the tube racks. Do not build the later steps.

## What the page shows

- A top-down view of one bench. Person 1 and Person 2 work at the same time, each on their own half of the plate. Each person has a color.
- Tip prep plays first, in a few seconds. It shows the full tip box, the spare tip box, and tips that move to every other plate column.
- Each pipette carries 6 tips. Each pass is visible: pick up tips, aspirate, dispense, pipette mix, eject tips.
- At neutralization, the pipette shows its volume display. The person turns it up before the pipette mix.
- The liquid level and color in each well and each capless tube change as liquid moves. Blue lysate turns yellow when the neutralization is complete.
- Each plate row has a 2 min timer from lysis to neutralization. A timer turns red near its end.
- The tip boxes lose tips as the pipettes use them.
- A progress line for each person, for example: `Person 1 · Batch 1 of 2 · Neutralization · plate row B, even wells`.

The photos in `docs/photos/` show the real bench. Use them for the layout. `bench-older-setup.png` shows an older setup: the bench now has a reservoir, not a plate of neutralization buffer.

## Controls

- Play, pause, step forward and step back.
- Speed: 1×, 2×, 5× and 10×.
- Jump to a part: tip prep, lysis, neutralization or transfer.

## Code

- I will change this simulation by dictation, one request at a time, for a long time. Design the code so that a typical request touches few files. Examples: "add the centrifuge", "make the reservoir bigger", "change the lysis time to 3 min".
- Put the protocol, the timing and the bench layout in data. The animation reads the data.
- Keep the clock separate from the animation. Later, a live guide will run the same steps against a real-time clock. Do not build the live guide.
- Use no build step and no network. One command starts the page. Write that command in `README.md`.

## Checks

- Write a test that runs the schedule without a browser. It checks two rules: each plate row has exactly 2 min from lysis to neutralization, and each plate row starts 60 s after the one before it.
- Run the test. In your report, say what the test shows and what only a person in a browser can confirm.

## When you finish

1. Work on a branch named `mvp`. Commit when the test passes. Do not merge.
2. Report in this order: how to start the page; what you built; **Open questions** (each value or detail that `docs/protocol.md` and the photos do not give); **Assumptions** (each decision you made without a source, one line each). Add the open questions to `docs/protocol.md` too.

Finish the whole task before you stop.
