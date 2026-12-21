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

## what leaves the command line

the September code also answers `neuron watch-foreign`, `neuron devices`, `fund`, `finalize`, `earn`, `events`, `sense`, `bind`, `identity create`, `task submit|model|context|prepared` and the aliases `whoami`, `edges`, `deps`, `?`, `q`, `exit`. they leave the command line: `fund` and `finalize` seed and advance a local test ledger, `earn`, `events` and `sense` show reward mechanics that belong to the network, `bind` is a one-time migration, `identity create` is a second way to make a key, the two `neuron` verbs serve the application's screens, and the task verbs expose the engine's manifests. tests seed the book directly. the wire between two robots, `net` and `wire`, waits for its own page: [[cy/roadmap/wire|wire]].
