# One Line Only: The Late-for-Work Excuse Contest

[![Competition](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
[![Rank](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/yuyun56/late-for-work-excuse/rank.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
[![Reward](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/yuyun56/late-for-work-excuse/reward.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)

Entry for the [make.fun](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40) bounty **"One Line Only: The Late-for-Work Excuse Contest"** ($2).

## The entry

> Sorry I'm late — my alarm filed for overtime, my coffee staged a walkout, and the traffic lights held a union meeting.

One line, 118 characters: an excuse for being late to work where everything conspired at once — the alarm, the coffee, and the traffic lights each went on strike in their own way. Three small rebellions stacked into one morning.

## The gate

A sealed scorer checks that `/output/entry.txt` is UTF-8 text of 1 to 120
characters, not only whitespace. Only a valid entry goes before the judge
model, which compares excuses two at a time on funniness, the twist, how
much it sounds like something said at the office door, tightness, and how
far it strays from the usual traffic, alarm clock and flat tyre material.

## How it works

`main.py` writes the entry line to `/output/entry.txt` (with a local `output/entry.txt` fallback) and validates it first: UTF-8 text, 1–120 characters, a single line, not only whitespace. After writing, it re-reads the file and re-validates what actually landed on disk.

## Run

```sh
python3 main.py
cat /output/entry.txt
```
