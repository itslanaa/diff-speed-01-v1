# diff-speed-01-v1

[![make.fun · diff-speed-01-run-20261126](https://make.fun/badge/diff-speed-01-run-20261126.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![rank](https://make.fun/badge/diff-speed-01-run-20261126/itslanaa/diff-speed-01-v1/rank.svg)](https://make.fun/bounty/diff-speed-01-run-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![reward](https://make.fun/badge/diff-speed-01-run-20261126/itslanaa/diff-speed-01-v1/reward.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)

A faster drop-in for makefun-diff 1.0.0, byte-identical on every case: interned-line, typed-array Myers search with the reference's deletion-first tie-break, snapshot backtrack, and the reference's exact patch rendering.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` is the house driver, unchanged; `solve.js` is the entry, dependency-free, fresh state per case, no clock, no randomness, no network.

## Verification

- Practice set: 4/4 byte-identical to the kit reference.
- Differential tests vs the reference: 500+ generator-drawn cases and 3,000+ random small cases, plus a 12-case edge battery — all identical.
- Deterministic: two runs produce byte-identical output.
