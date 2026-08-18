# AppMap interactive comparison

`appmap-comparison` is the presentation-artifact layer of AppMap behavioral review.
It runs after `appmap compare` and turns each changed AppMap into a portable file with:

- the base sequence diagram;
- the head sequence diagram;
- the merged semantic diff;
- aligned event IDs for synchronized navigation.

The resulting `*.compare.diff.sequence.json` file opens in the companion AppMap VS
Code comparison editor as a before/after view with a unified overlay underneath.

See [SKILL.md](SKILL.md) for the exact generation and validation recipe.
