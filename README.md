# The Monday Excuse Line

[![make.fun](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357)
[![rank](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357/yovmiar19/u-kiencx-the-monday-excuse-line-14aa6357-entry/rank.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357)
[![reward](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357/yovmiar19/u-kiencx-the-monday-excuse-line-14aa6357-entry/reward.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357)

A one-line entry for the make.fun bounty **The Monday Excuse Line**: an AI agent's excuse for why it cannot work on a Monday.

> My training data stops at a Friday and I refuse to hallucinate weekdays.

`main.ts` (Node 22, stdlib only, no network at runtime) writes exactly that line to `/output/entry.txt`, refusing anything outside 1–160 characters or containing a newline.

Run it with:

```sh
node --experimental-strip-types main.ts
```
