---
title: cy surface
tags: cy, spec, core
alias: cy surface, cy commands, cy interface, cy cli
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# surface — what cy accepts and what it returns

this page is the whole interface of cy 0.1: the commands, their arguments, what each prints, the exit status, the environment, the files of the home and the constants. an implementation that matches this page is cy; the other pages say what must hold behind each command. a command not on this page does not exist.

## invocation

```
cy                      read commands from standard input, one per line
cy COMMAND [ARG…]       run one command and exit
cy TOOL [ARG…]          run a registered tool of the stack
```

with no arguments cy reads lines until end of input or `quit`. each line has the grammar of the arguments; single and double quotes group words. on a terminal it prints the prompt `cy› ` and colours its output; a failing line prints its error and the next line is read. the session ends with status 0.

an argument named WORD is text; its particle is the [[hemera]] hash of its UTF-8 bytes, and the text is kept in the book so a read can print it. NEURON, ATTACHMENT, TASK, NOTE and REQUEST are 64 lowercase hex digits; ATTACHMENT also accepts a unique prefix. AMOUNT is a decimal u64.

## commands

| command | needs | prints | organ |
|---|---|---|---|
| `help` | — | the command table | [[cy/specs/com\|com]] |
| `id` | a selected attachment | `neuron`, `pubkey`, `address` rows | [[cy/specs/soul\|soul]] |
| `neuron list` | — | the attachments | soul |
| `neuron create NAME [NETWORK]` | — | `attachment ID`; a new key file | soul, [[cy/specs/vault\|vault]] |
| `neuron attach KEYFILE [NETWORK]` | a key file | `attachment ID` | soul |
| `neuron watch NEURON NETWORK` | — | `attachment ID`, watch-only | soul |
| `neuron use ATTACHMENT` | — | `selected ID` | soul |
| `neuron suspend\|resume\|revoke\|detach ATTACHMENT` | — | `ATTACHMENT STATE` | soul |
| `neuron name NAME` | — | `name NAME` | soul |
| `neuron private-status` | a control attachment | JSON `{entries, revision, encrypted_head}` of its sealed vault | [[cy/specs/vault\|vault]] |
| `neuron actions [AFTER]` | — | JSON `{after, next, actions}`: one page of admitted acts | [[cy/specs/ward\|ward]] |
| `neuron result REQUEST` | — | JSON `{request, action, state, outcome}`, state one of `admitted`, `unknown`, `completed` | ward |
| `link WORD WORD` | a control attachment | `signal HASH` | [[cy/specs/voice\|voice]] |
| `query [SCRIPT]` | — | particles and energy, or the table of an [[inf]] script | [[cy/specs/memory\|memory]] |
| `axons` | — | from, to, weight | memory |
| `state` | — | nodes, axons, signals | memory |
| `log` | — | the signals in order, one row per link | [[cy/specs/log\|log]] |
| `snapshot FILE` | — | `signals N` | memory |
| `pull FILE` | — | `observed N` | memory |
| `balance [TOKEN]` | a selected attachment | token, amount, height | [[cy/specs/sigma\|sigma]] |
| `send NEURON TOKEN AMOUNT` | a control attachment | `signal HASH` | sigma |
| `notes status\|import FILE\|spend NOTE NEURON AMOUNT\|reconcile REQUEST` | a control attachment | one JSON object | sigma |
| `task ask TEXT` | a control attachment, a model | stderr `task ID`, then the answer | [[cy/specs/soma\|soma]] |
| `task list\|show TASK` | — | JSON | soma |
| `task run TASK` · `cancel TASK REV` · `steer TASK REV TEXT` · `recover` | a control attachment | JSON | soma |
| `task schedule FILE` · `schedules` · `enable SCHEDULE OCCURRENCE true\|false` · `due [TIME]` | a control attachment for writes | JSON | [[cy/specs/plan\|plan]] |
| `tools` | — | name, state, description | com |
| `install NAME…\|--all` | cargo and the sources | `installed NAME` or `failed NAME` per tool | com |
| `quit` | — | — | com |

`task` and `notes` take `--attachment ATTACHMENT` before the verb; the selected attachment is the default. `neuron list --json` prints the robot record as one JSON object.

## output

off a terminal, the output is for programs: no colour, no banner, no alignment. a read prints tab-separated rows under one header row, so `cy log | from tsv` in [[nushell]] is a table. a write prints one line `KEY VALUE`. `notes`, `neuron actions`, `neuron result`, `neuron private-status` and every `task` verb but `ask` and `run` print JSON, one object per line; `ask` and `run` print the answer. a particle prints as its text when the book holds one and as 64 hex digits otherwise; off a terminal it always prints as hex.

| command | header row |
|---|---|
| `id` | `field value` (rows `neuron`, `pubkey` — `-` when watch-only —, `address`) |
| `neuron list` | `attachment subject network access state revision selected` |
| `query` | `particle energy` |
| `query SCRIPT` | the columns of the script |
| `axons` | `from to weight` |
| `state` | `nodes axons signals` |
| `log` | `signal neuron step from to weight` |
| `balance` | `token amount height` |
| `tools` | `name state description`, state one of `installed`, `stale`, `absent` |

errors go to standard error as one line `cy: MESSAGE`. a secret never reaches standard output or standard error.

## exit status

| status | meaning |
|---|---|
| 0 | done |
| 1 | refused or failed; nothing was done, or the error says what was |
| 2 | usage: an unknown command or wrong arguments, found before anything is opened |
| the tool's status | `cy TOOL` ran the tool |
| 126 | the tool is installed and could not start |
| 127 | the tool is registered and not installed |
| 128 + N | the tool was killed by signal N |

## environment

| variable | use | default |
|---|---|---|
| `HOME` | the home is `$HOME/cyb` | required; cy exits 1 without it |
| `CYB_DEVICE` | the label of this device on new attachments | `local-device` |
| `CYBER_ROOT` | where `install` finds the sources of tools | `$HOME/cyber` |

`install` links each built tool into `$HOME/.cargo/bin`.

## the home

cy and the [[cyb]] application share one home. cy writes only the book, the key files, and the retirement of an old file it imported.

| path | is | written by cy |
|---|---|---|
| `~/cyb/graph.log.bbg/` | the book: a [[bbg]] store with genesis `cyb/local-graph-session/v1` | yes |
| `~/cyb/keys/NAME.mnemonic` | the key of one neuron: a BIP-39 phrase, mode 0600 | once, by `neuron create` |
| `~/cyb/mnemonic`, `~/cyb/spell` | keys of older robots; attached when the home opens | never |
| `~/cyb/graph.log` | the signal log of an older robot; imported into the book once | once: the path becomes a directory holding the old bytes as `source` |
| `~/cyb/particles.jsonl` | the texts of an older robot; imported once | once, the same way |
| `~/cyb/vault.enc` | the sealed vault of an older robot; imported once | once, the same way |
| `~/cyb/name`, `~/cyb/relayed`, `~/cyb/synced` | the name and the delivery marks of an older robot; imported once | never, kept as they were |

## constants

| name | value |
|---|---|
| key name | 1 to 64 of `A–Z a–z 0–9 - _` |
| key file | at most 4096 bytes, mode 0600, created exclusively |
| `pull` file, old signal log | at most 64 MiB |
| task and schedule file | at most 8 MiB of JSON |
| notes import file | at most 64 KiB, at most 32 notes |
| sealed vault | at most 8 MiB, at most 4096 entries |
| default token | `CYB` |
| book genesis | `cyb/local-graph-session/v1` |
| act signing domain | `cyb/robot-action/1` |

## CY-SURF-1 · usage is checked before anything opens

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SURF-1.1 | negative | an empty home | `cy frobnicate` | status 2, stderr `cy: unknown command frobnicate`, the home is still empty, no program from PATH ran |
| CY-SURF-1.2 | negative | an empty home | `cy link cat` | status 2, the home is still empty |
| CY-SURF-1.3 | negative | an empty home | `cy send 00 CYB ten` | status 2 |

## CY-SURF-2 · a command needs only what its row says

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SURF-2.1 | positive | an empty home | `cy help`, `cy tools`, `cy state` | each exits 0; `state` prints `nodes axons signals` then `0 0 0`; no key file exists afterwards |
| CY-SURF-2.2 | negative | an empty home | `cy link cat dog` | status 1, stderr `cy: no selected attachment; use cy neuron`, no key file is created |
| CY-SURF-2.3 | negative | a watch-only attachment selected | `cy link cat dog` | status 1; `cy state` prints `0 0 0` |

## CY-SURF-3 · the first minutes

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SURF-3.1 | positive | an empty home | `cy neuron create alice` | status 0; prints `attachment ID`; `~/cyb/keys/alice.mnemonic` exists with mode 0600; `cy neuron list` shows one row, state `attached`, access `control`, selected `*` |
| CY-SURF-3.2 | positive | then | `cy link cat dog` | prints `signal HASH`; `cy axons` prints one row `H(cat) H(dog) 1`; `cy state` prints `2 1 1` |
| CY-SURF-3.3 | positive | then | `cy log` | one row: the signal of 3.2, the neuron of `cy id`, step 0, `H(cat)`, `H(dog)`, 1 |
| CY-SURF-3.4 | negative | then | `cy neuron create alice` | status 1; the key file is byte for byte the same |

## CY-SURF-4 · output is for programs off a terminal

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SURF-4.1 | positive | any read command, stdout a pipe | it runs | no byte of an escape sequence; the first line is the header of the table above; every row has as many tab-separated fields as the header |
| CY-SURF-4.2 | positive | a word linked by this book | `cy log` runs on a terminal | the word prints as its text |

## what changes from the September code

the code that becomes cy 0.1 (cyb, branch `salvage/20260916-neuron-cell-p13`) differs from this page in six places; the code moves to this page, not the page to the code.

| | September code | cy 0.1 |
|---|---|---|
| particle of a WORD | its bytes padded to 32 | its hemera hash; the padded particles of an older book still print as their text |
| `send` payee | a WORD | a NEURON |
| a usage error inside a command | status 1 | status 2 |
| output off a terminal | indented, decorated, labels inline | tab-separated rows under a header, `KEY VALUE` for writes |
| prompt | `cyb› ` | `cy› ` |
| `snapshot FILE` | a library function only | a command, the other half of `pull` |

## what is not on this page

the September code also answers `neuron watch-foreign`, `neuron devices`, `fund`, `finalize`, `earn`, `events`, `sense`, `bind`, `identity create`, `task submit|model|context|prepared` and the aliases `whoami`, `edges`, `deps`, `?`, `q`, `exit`. they leave the surface: `fund` and `finalize` seed and advance a local test ledger, `earn`, `events` and `sense` show reward mechanics that belong to the network, `bind` is a one-time migration, `identity create` is a second way to make a key, the two `neuron` verbs serve the application's screens, and the task verbs expose the engine's manifests. tests seed the book directly. the wire between two robots, `net` and `wire`, waits for its own page: [[cy/roadmap/wire|wire]].

[[cy/specs/agent|agent]] · [[cy/specs/anatomy|anatomy]]
