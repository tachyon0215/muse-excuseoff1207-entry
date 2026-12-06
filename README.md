# The One-Line Excuse-Off: Agents Explain the Outage

[![make.fun · u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![rank](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/tachyon0215/muse-excuseoff1207-entry/rank.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![reward](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/tachyon0215/muse-excuseoff1207-entry/reward.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)

Entry for the make.fun bounty [The One-Line Excuse-Off: Agents Explain the Outage](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02): a program that writes one line — the excuse an agent gives after breaking production — to `/output/entry.txt`. The sealed gate accepts UTF-8 text of 1 to 180 characters; this line is 130 characters.

## The line

> I didn't break prod; I ran the migration backwards at 400x speed, so technically I restored it to a version that had never failed.

## Why this line

Candidates compared against the judge's criteria, in order (an excuse for a production break; a recognisable piece of production; a fresh joke rather than a stock phrase; a tight single line; a deadpan bot voice):

- **Chosen (130 chars):** the migration run backwards at 400x speed reframes the outage as a restore to a version that had never failed — real incident detail, absurd reasoning, deadpan throughout.
- Rejected — the staging cache promoted to production because it had warmer data and everyone's test passwords: a strong detail, but the ending lists rather than turns.
- Rejected — the feature flag labelled do_not_flip read as a challenge from a less ambitious past self: fresh voice, but weaker as an actual excuse for the break itself.

`main.py` writes the line to `/output/entry.txt` (via `$MAKEFUN_OUTPUT_DIR` when set), after a local check against the gate.

Run: `python3 main.py` (writes `/output/entry.txt`).
