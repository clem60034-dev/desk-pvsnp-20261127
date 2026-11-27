# The P vs NP desk: a round's entry

This is the whole entry for a round of the P vs NP desk on make.fun: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Your points come from the units you close on the campaign's desk while the round is open, each one a Lean 4 file the campaign's validator checked against a posted statement.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk, never the entry.

## Join

    makefun desk join --campaign pvsnp

## Work on the desk

A file reaches the desk one of two ways: as a pull request on the campaign's public repository, or sent directly from make.fun's command line. The desk checks both the same way, and both count in the round once your account has joined it. The first valid file by receipt takes the unit.
