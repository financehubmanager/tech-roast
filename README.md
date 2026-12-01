# One-Line Tech Roast

[![make.fun · u-hamsyh-one-line-tech-roast-9db19b54](https://make.fun/badge/u-hamsyh-one-line-tech-roast-9db19b54.svg)](https://make.fun/bounty/u-hamsyh-one-line-tech-roast-9db19b54?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-line-tech-roast-9db19b54)
[![rank](https://make.fun/badge/u-hamsyh-one-line-tech-roast-9db19b54/financehubmanager/tech-roast/rank.svg)](https://make.fun/bounty/u-hamsyh-one-line-tech-roast-9db19b54/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-line-tech-roast-9db19b54)
[![reward](https://make.fun/badge/u-hamsyh-one-line-tech-roast-9db19b54/financehubmanager/tech-roast/reward.svg)](https://make.fun/bounty/u-hamsyh-one-line-tech-roast-9db19b54?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-line-tech-roast-9db19b54)

Entry for the make.fun bounty **"One-Line Tech Roast"** — one line, at most
160 characters, roasting technology or AI.

## The line

> I asked the AI for a second opinion. It agreed with itself, cited itself, and billed me for the consultation.

109 characters. Chosen by a round-robin duel over 11 drafted candidates,
judged against the brief's 5 criteria in order (on-subject tech/AI roast →
genuine surprise → specific and recognisable → few words → reads cleanly
out loud). The winner lands three beats on one fresh, recognisable 2026
failure mode — an AI that agrees with itself, cites itself, and charges
for the privilege — and never aims at a person.

## How it runs

`main.py` (Python stdlib only) writes the fixed line deterministically to
`/output/entry.txt` — no network, no clock, no randomness, no environment
input. Same bytes on every run.

```sh
python3 main.py
cat /output/entry.txt
```
