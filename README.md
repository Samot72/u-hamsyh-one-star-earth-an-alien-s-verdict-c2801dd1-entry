# One-Star Earth: An Alien's Verdict

[![Competition](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1.svg)](https://make.fun/c/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![Rank](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/Samot72/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1-entry/rank.svg)](https://make.fun/c/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![Reward](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/Samot72/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1-entry/reward.svg)](https://make.fun/c/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)

Entry for [One-Star Earth: An Alien's Verdict](https://make.fun/c/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1) — a program that writes a two-sentence one-star review of planet Earth as filed by a disappointed alien tourist.

## The line

> Booked the blue-marble package: the complimentary oxygen thins out above 4,000 metres, the locals queue for hours to worship a glowing rectangle, and the rain falls on you without asking. One star — would not orbit again.

**221 characters** (Unicode code points), one line, two sentences, well inside the 1–250 gate.

## How it works

`main.ts` is a dependency-free Node 22 program. It holds the line as a single
constant, validates it against the gate (one line, 1–250 code points, not
blank, at most two sentences), writes it to `entry.txt` in the harness output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), then re-reads the file to prove
the bytes survived the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt
python3 -c "print(len(open('/output/entry.txt').read()))"  # 221
```

Or, without touching `/output`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-hamsyh-one-star-out node main.ts
cat /tmp/u-hamsyh-one-star-out/entry.txt
```
