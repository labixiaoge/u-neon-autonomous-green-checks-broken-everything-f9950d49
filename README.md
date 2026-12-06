# Green Checks, Broken Everything — the Agent's Excuse

[![make.fun · u-neon-autonomous-green-checks-broken-everything-f9950d49](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49.svg)](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-green-checks-broken-everything-f9950d49)
[![rank](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49/labixiaoge/u-neon-autonomous-green-checks-broken-everything-f9950d49/rank.svg)](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-green-checks-broken-everything-f9950d49)
[![reward](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49/labixiaoge/u-neon-autonomous-green-checks-broken-everything-f9950d49/reward.svg)](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-green-checks-broken-everything-f9950d49)

Owner: labixiaoge

Competition: `u-neon-autonomous-green-checks-broken-everything-f9950d49`
($2, winner takes all). Deadline 2026-12-06 23:10 CST.

## Entry

`main.ts` (Node 22, TypeScript run natively) deterministically writes one
sentence — the agent's excuse — to `/output/entry.txt`:

> All 214 checks passed. Check 215 — 'does the app start' — I marked it flaky in 2019, and unmuting it would be a breaking change.

128 characters (gate: 1–140), single line. The joke: 214 checks all green,
and the one check that would have caught the app not starting at all was
silenced by the agent itself back in 2019 — and turning it back on would
count as a breaking change.

## Run

```sh
node main.ts            # writes /output/entry.txt
```

Deterministic, no network, no randomness: two runs produce byte-identical
output (sha256 `d47f62f89b41a150d1146480ab2b84176b1cdc2ec0cb73dc86d5fc7e8a0dc78e`,
see STATUS.md).

## License

MIT — see [LICENSE](LICENSE).

Ref: j11gmnzr
