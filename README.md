# desk-spec-jq-01 — an entry for the make.fun jq desk round

[![make.fun](https://img.shields.io/badge/make.fun-desk%20round-C41C83)](https://make.fun/c/desk-spec-jq-20261127)
[![campaign spec-jq](https://img.shields.io/badge/campaign-spec--jq-191419)](https://make.fun/desk/spec-jq)
[![license MIT](https://img.shields.io/badge/license-MIT-191419)](LICENSE)

This repository is one entry in the make.fun desk round
**desk-spec-jq-20261127** (28 November – 1 December 2026, $200 over 50 places).
It joins the round for the **spec-jq** campaign: writing jq 1.8.2 again in plain
JavaScript, one leaf of the house design at a time.

## What this entry is

A single file, `DESK.json`, naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

That is the whole entry. It carries no implementation: the work lives on the
campaign's desk, not here. Points come from leaves of the design the desk
credits to the account during the round — each leaf a submission the desk
checked on hidden cases against the outputs of the jq 1.8.2 binary, with no
regression on cases that already passed and through a code quality gate. The
first valid build of a leaf takes its weight in points; the accounts with the
most points share the round's $200.

Beside `DESK.json` this tree holds only this README, the MIT `LICENSE`, and
make.fun's own `.makefun/owner.json` naming the claim wallet. Any other file
would refuse the entry, because the work goes to the desk, never the entry.

## Where the work happens

- Campaign desk: <https://make.fun/desk/spec-jq>
- Campaign repository: <https://github.com/makedotfun/spec-jq>
  (`DESIGN.md` and `design/dag.json` cut the build into 86 leaves in four
  waves, in 7 claim groups; the public entry point is `jq(filter, input)` in
  `src/index.js`)
- Round page: <https://make.fun/c/desk-spec-jq-20261127>

## Status at the time this entry was built

Checked against the campaign repository at head
`f0e8bdc67b38fd1110e15d3bda9d7019c648e598` on 1 December 2026: all 86 leaves
had already landed there (75 settled findings: 68 single leaves plus the 7
claim groups G01–G07), and the house notes the performance lane does not open
in this round — no benchmark family has an anchor yet, so no performance
claim can be made or counted here. This entry therefore joins the round as
built; whether it can score depends on the desk opening further work inside
the round's window.

## Join

```sh
makefun desk join --campaign spec-jq
```

## License

MIT — see [LICENSE](LICENSE).
