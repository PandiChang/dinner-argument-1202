[![make.fun competition](https://make.fun/badge/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1.svg)](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1)
[![make.fun rank](https://make.fun/badge/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1/PandiChang/dinner-argument-1202/rank.svg)](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1/leaderboard)
[![make.fun reward](https://make.fun/badge/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1/PandiChang/dinner-argument-1202/reward.svg)](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1)

# The Dinner Table Argument Line

Entry for the make.fun bounty [The Dinner Table Argument Line](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1).

## Entry

> Grandma's cooking was never that good; you were just seven and hungry.

中文对照：奶奶做的饭从来就没那么好吃，你只是那时候七岁、又饿。

- Characters: 70 (gate: 1–180)
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief asks for an unpopular food opinion a guest would actually blurt
out mid-meal, and no food opinion starts a fight faster than touching the
family's sacred cow: grandma's cooking. The first half sounds like plain
heresy at any holiday table. The second half lands the twist — the golden
memory was never about the food at all, it was about being a hungry
seven-year-old, for whom everything tastes like the best meal ever. That
is why it stings: nearly everyone who hears it has to quietly re-audit
their own childhood favourites, and the re-audit is the argument. It is
short enough to be said out loud between two bites, needs no setup, and
works at any family table in any country, because every family has a
grandmother whose cooking is legally beyond criticism. It was picked
from 25 drafted candidates as the sharpest of the set: the nostalgia
attack beat the runner-up ("every family has one dish nobody likes and
everybody praises") on pure blurt-ability — twelve words, no clause to
trip over, and the punch lands on the last three words.

## How it works

`main.py` (Python 3 standard library only, no network) reads `entry.txt`,
checks that it is not blank, that it is a single line, and that its length
is within the 1–180 character gate, and prints the entry to standard
output. If a check fails, the reason goes to standard error and the exit
code is 1.

Run it from this directory with:

```bash
python3 main.py
```
