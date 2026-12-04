# Decisions

Newest at the bottom. Each entry has a date (Pacific), who decided, and what. Read this before you ask Moose a question: the answer may be here.

## 2026-12-03

- **Moose:** The repo is named `death-by-a-thousand-minipreps` and lives on his GitHub.
- **Moose:** The audience is people in the lab.
- **Moose:** Fable 5.2 builds the simulation, in Claude Code.
- **Moose:** The MVP stops when the samples are in capless tubes. The later steps come later.
- **Moose:** He builds the simulation by dictation, so the code must be modular. The page is always a work in progress.
- ~~**Moose:** Person 1 takes plate rows A–D. Person 2 takes plate rows E–H.~~ Replaced on 2026-12-04, below.
- **Moose:** Show tip prep briefly, with the spare tip box.
- **Moose:** Do not prescribe how to pipette mix. Do not write "mix strokes".
- **Moose:** The bench now uses a reservoir of neutralization buffer, not a pre-filled plate. The first bench photo shows an older setup.
- **Moose:** Keep every step, volume and time in data, so that a live guide with real-time timers can come later. Do not build the live guide yet.
- **Robot (call, Moose may change):** The tube rack fills odd wells first, and the even rack row is indented one slot.
- **Robot (call, Moose may change):** The page shows progress as a plain line, not ASCII art, because it runs in a browser. This follows the progress-bar rule in `~/Documents/CLAUDE.md`.
- **Moose:** The repo is public, under the GitHub account `sol-et-stellae`.
- **Moose:** The repo calls its owner "Moose", not by name.
- **Moose:** The one-round timeline in `docs/protocol.md` is correct.
- **Moose:** Bench photos go in the repo, in `docs/photos/`.
- **Moose (August bench photos):** Odd wells go in the first rack row. The even rack row is indented one slot. An empty rack row separates plate rows. This confirms the Robot's call above.

## 2026-12-04

- **Moose:** Person 1 takes plate rows A, C, E and G. Person 2 takes B, D, F and H. Reason: a plate is not always full. With 49 samples (A1 to E1), A–D / E–H would give one person 1 sample and the other 48.
- **Moose:** The neutralized lysate goes into labelled 2 mL lysate tubes, not 1.5 mL tubes. Labelling the lysate tubes is part of preparation.
- **Moose:** Zyppy columns and EconoSpin columns both work.
- **Moose:** Each person has their own centrifuge. Speeds and times follow the Zyppy kit protocol.
- **Moose:** A dry spin after the second wash removes the remaining ethanol.
- **Moose:** The old name in the first commits can stay.
- **Robot (call, Moose may change):** "Lysate tube" names the 2 mL tube, so that "capless tube" keeps one meaning (the 1.5 mL tube after the MVP).
- **Moose:** Any person can fill the lysis plate. The simulation shows it, as part of preparation.
- **Moose:** The odd and even passes of a plate row are not timed separately. One 2 min timer runs for each plate row.
- **Moose:** The reservoir is a trough that sits directly on ice.
- **Moose:** No photo that shows his name goes in the repo.
- **Moose:** The culture plates are pelleted 15 min at 1,500 rcf, then shaken at 900 rpm, the day before. The simulation starts with the plates ready.
- **Robot (Moose delegated the choice):** "Batch" is now "round", to match the bench labels.
- **Moose:** Centrifuge speeds and times follow the Zyppy manual, Ver. 1.2.6, now summarized in `docs/protocol.md`.
- **Moose:** A 12-channel P200 pipette fills the lysis plate.
- **Moose:** The dry spin runs at 16,000 ×g (rcf) for 1 min.
- **Moose:** Elution uses ultrapure water, warmed in the bead bath (about 45–50 °C).
