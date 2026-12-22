---
title: cy 0.1 and the September code
tags: cy, audit
crystal-type: reference
crystal-domain: cyber
date: 2026-12-21
---
# cy 0.1 and the September code

the code that becomes cy 0.1 sits in cyb, branch `salvage/20260916-neuron-cell-p13` (commit `bd9421ca`). this page records where the specs differ from it; the code moves to the specs, not the specs to the code.

## what changes

| | September code | cy 0.1 |
|---|---|---|
| particle of a WORD | its bytes padded to 32 | its hemera hash; the padded particles of an older book still print as their text |
| `send` payee | a WORD | a NEURON |
| a usage error inside a command | status 1 | status 2 |
| output off a terminal | indented, decorated, labels inline | tab-separated rows under a header, `KEY VALUE` for writes |
| prompt | `cyb› ` | `cy› ` |
| `snapshot FILE` | a library function only | a command, the other half of `pull` |

## what the specs add and drop

most of the specs are not in the September code yet: now, name, body, state, networks and radio, notices and messages, rewards with referral, the sum, vault entries and one-time codes, the declaration, asking the owner, the graph tools of soma, files, reflexes. the map marks each such case with `—` in its test column.

dropped: `fund` and `finalize` (they seed and advance a local test ledger; tests seed the book directly), `identity create` (a second way to make a key; `neuron create` is the one), and the aliases `whoami`, `edges`, `deps`, `?`, `q`, `exit` (one name per command). `events` and `sense` of the September code become `sense` of the sense organ, the notices of every attached neuron.
