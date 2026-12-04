# death-by-a-thousand-minipreps

An animated simulation of a two-person, 96-sample Zyppy miniprep, for people in the lab.

**Status:** no simulation yet. This repo holds the protocol, the decisions and the prompt that builds the first version.

## Files

- `docs/protocol.md`: the steps, volumes, timing and terms.
- `docs/decisions.md`: what has been decided, with dates.
- `docs/photos/`: photos of the real bench.
- `prompts/01-mvp.md`: the prompt for Claude Fable 5.2 that builds the MVP.
- `CLAUDE.md`: rules for any Claude session that works in this repo.

## Build the MVP

From this folder, start Claude Code with Fable 5.2:

```sh
claude --model claude-fable-5-2
```

Paste the contents of `prompts/01-mvp.md`. The bench photos are in `docs/photos/`.

## Run the simulation

Not built yet. The MVP will write its start command here.
