# Lantern Ledger at the Policy Desk

[![make.fun](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/makefun-rego-desk-p595/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/makefun-rego-desk-p595/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

An entry for the Friday 18 December 2026 round of the spec-rego desk on
[make.fun](https://make.fun/bounty/desk-spec-rego-20261218): Rego, the Open
Policy Agent's policy language, rebuilt in plain JavaScript one leaf of the
design at a time, checked against OPA v1.23.0's own outcomes.

The entry itself is one file, `DESK.json`, naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

The work lives on the desk, not in this entry: leaves of the design are
built and sent there while the round is open, and the first valid build of
each leaf takes its weight in points. What this round keeps teaching, in
one line: in Rego, a rule that never fires is not false but undefined —
absence is a value of its own, and a `default` is only where that absence
is finally given a name.