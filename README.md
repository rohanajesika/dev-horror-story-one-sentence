# The One-Sentence Dev Horror Story

[![make.fun · u-pad1221-the-one-sentence-dev-horror-story-767a61c9](https://make.fun/badge/u-pad1221-the-one-sentence-dev-horror-story-767a61c9.svg)](https://make.fun/bounty/u-pad1221-the-one-sentence-dev-horror-story-767a61c9?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-sentence-dev-horror-story-767a61c9)

One horror story for developers, told in exactly one sentence of no more than 200 characters. `main.ts` writes the story to `/output/entry.txt`.

> At 4:59 PM on Friday I ran rm -rf / on the production server, watched the cursor blink once, and realized our only backup was a screenshot of the backup folder.

## Run

```sh
node main.ts
```

Reads nothing, fetches nothing, writes only `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`).
