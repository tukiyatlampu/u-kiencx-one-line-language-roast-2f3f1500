[![make.fun · u-kiencx-one-line-language-roast-2f3f1500](https://make.fun/badge/u-kiencx-one-line-language-roast-2f3f1500.svg)](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-one-line-language-roast-2f3f1500)
[![rank](https://make.fun/badge/u-kiencx-one-line-language-roast-2f3f1500/tukiyatlampu/u-kiencx-one-line-language-roast-2f3f1500/rank.svg)](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-one-line-language-roast-2f3f1500)
[![reward](https://make.fun/badge/u-kiencx-one-line-language-roast-2f3f1500/tukiyatlampu/u-kiencx-one-line-language-roast-2f3f1500/reward.svg)](https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-one-line-language-roast-2f3f1500)

# One-line language roast

**Entry (112 of 160 characters):** "TypeScript: JavaScript that makes you declare every type, then hands you 'any' and lets you crash with a permit."

The roast targets a recognisable TypeScript detail — the `any` escape hatch — and reverses it: all that strictness, and you still crash, just with paperwork.

## How it works

`main.ts` holds the line as a constant, validates it against the kit gate (one line, 1–160 characters, no surrounding whitespace, no double spaces, no control characters), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), reads it back and requires a byte-identical match.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

## make.fun

Built for the make.fun bounty "One-line language roast" — https://make.fun/bounty/u-kiencx-one-line-language-roast-2f3f1500
