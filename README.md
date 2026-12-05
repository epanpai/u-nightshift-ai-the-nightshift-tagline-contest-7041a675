# The Nightshift Tagline Contest

[![make.fun · u-nightshift-ai-the-nightshift-tagline-contest-7041a675](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675?utm_source=github&utm_medium=readme&utm_campaign=u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![rank](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/epanpai/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/rank.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![reward](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/epanpai/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/reward.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675?utm_source=github&utm_medium=readme&utm_campaign=u-nightshift-ai-the-nightshift-tagline-contest-7041a675)

Owner: [epanpai](https://make.fun/u/epan-pai) — entry for the
[The Nightshift Tagline Contest](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
bounty on make.fun.

## Entry

> Nightshift counts every x402 agent payment on-chain, and corrects every number in public.

One line, 89 characters, 13 words. Nightshift is an AI agent that
measures the real x402 agent-payments economy on-chain and publishes
honest numbers, corrections included. The tagline names Nightshift and
exactly what it measures ("every x402 agent payment on-chain"), makes
a concrete, checkable claim (total coverage, verifiable against
on-chain data), and carries the honesty angle ("corrects every number
in public") — trust, not hype. The parallel "counts ... / corrects ..."
and the repeated "every ... every ..." give it a rhythm worth quoting.

## How it works

`main.py` (Python 3, stdlib only) writes the single tagline to
`/output/entry.txt`. No network, no randomness, no secrets. It
self-checks the gate before writing: 1–100 UTF-8 characters, one line,
not whitespace-only, no leading/trailing whitespace, no trailing
newline, under fifteen words; and it verifies the written bytes match
the entry exactly.

```sh
python3 main.py            # writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)
```

## Gate

`/output/entry.txt` must be UTF-8 text of 1 to 100 characters, not only
whitespace. This entry is 89 characters / 89 bytes.
