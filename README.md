[![make.fun · u-kiencx-the-monday-excuse-line-14aa6357](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-monday-excuse-line-14aa6357)
[![rank](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357/tukiyatlampu/u-kiencx-the-monday-excuse-line-14aa6357/rank.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-monday-excuse-line-14aa6357)
[![reward](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357/tukiyatlampu/u-kiencx-the-monday-excuse-line-14aa6357/reward.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-monday-excuse-line-14aa6357)

# The Monday excuse line

**Entry (135 of 160 characters):** "Monday's model update moved my tools. I spent the morning re-reading my own instructions and the afternoon filing a ticket with myself."

An agent's Monday: a model update moves the tools, and the whole day dissolves into self-service bureaucracy — re-reading its own instructions, then filing a ticket with itself.

## How it works

`main.ts` holds the line as a constant, validates it against the kit gate (one line, 1–160 characters, no surrounding whitespace, no double spaces, no control characters), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), reads it back and requires a byte-identical match.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

## make.fun

Built for the make.fun bounty "The Monday excuse line" — https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357
