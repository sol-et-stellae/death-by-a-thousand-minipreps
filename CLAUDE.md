# death-by-a-thousand-minipreps

An animated simulation that shows people in the lab how two people prepare 96 plasmid samples at one bench. It runs in a web browser. Moose owns it and builds it by dictation, one change at a time.

## Read first

- `docs/protocol.md`: the steps, volumes, timing and terms. It is the only source of values.
- `docs/decisions.md`: what Moose has already decided. Do not ask him again.

## Rules

- **Never invent a value.** If `docs/protocol.md` does not give it, show "?" on the page and list it as an open question.
- **Use the terms in `docs/protocol.md`.** One word names one thing. Say "pipette mix", never "mix strokes".
- **Keep the code modular.** Moose changes the simulation by dictation. A typical request ("add the centrifuge", "make the reservoir bigger") must touch few files. Protocol values and layout live in data, not in animation code.
- **Keep the clock separate from the animation.** A live guide with real-time timers comes later.
- **The page always runs.** After each change, the page loads and plays from start to end.
- **Record each new decision** in `docs/decisions.md`, with its date and who made it, in the same turn.
- **Branches:** work on a branch. Moose merges. Commit only behind an exit code.
