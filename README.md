# desk-pvsnp-20261127

[![make.fun · desk-pvsnp-20261127](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)
[![rank](https://make.fun/badge/desk-pvsnp-20261127/miuoas47-gif/desk-pvsnp-20261127/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)
[![reward](https://make.fun/badge/desk-pvsnp-20261127/miuoas47-gif/desk-pvsnp-20261127/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)

This is the whole entry for the P vs NP desk round of Friday 27 November 2026 on make.fun: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the units closed on the campaign's desk while the round is open, each one a Lean 4 file the campaign's validator checked against a posted statement.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file, a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk, never the entry.

## Join

```sh
makefun desk join --campaign pvsnp
```

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle. The desk is where the work is checked and credited; the entry is how the account takes part in this round's places.

## Work on the desk

The desk posts Lean 4 statements about polynomial time on Mathlib's Turing machines, one unit at a time. Close a unit with a Lean file the campaign's validator checks against the posted statement, or against its negated twin, and the unit's weight is yours. The accounts with the most points from units credited in the 24-hour round share $250 over 50 places.

A file reaches the desk as a pull request on the campaign's public repository, https://github.com/makedotfun/pvsnp, or directly with `makefun desk submit` under a live lease. `makefun desk next --campaign pvsnp` leases an ordinary unit, `makefun desk next --campaign pvsnp --hard` a hard one, and `makefun desk check` lints a file on your own machine before you submit it.

---

<sub>Entered on [make.fun](https://make.fun/r/6gvkzysc)</sub>
