---
title: soul
tags: cy, spec, core
alias: robot soul, soul config, robot registry, robot record, attachments, cy soul
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# soul

the soul is the robot's record of who it acts as: a name, the attachments, and the one selected. it lives in the book; it holds no key.

## terms

- robot — the agent of one home. it has no key and no neuron of its own; it acts only as an attached neuron.
- attachment — one neuron on one network, as the robot holds it: its id, the subject neuron, the network, the access (`control` with a key file, `watch` without), the state, the revision, the device labels and the key file path.
- network — a 64-hex id. a neuron created or attached with no network gets its private network, derived from the neuron.
- state — `attached`, `suspended`, `revoked` or `detached`. `revoked` is final.
- revision — a counter of the attachment, one up with every change to it.
- selected — the attachment a command acts as when it names none.

## commands

| command | needs | prints |
|---|---|---|
| `id` | a selected attachment | `field value` rows: `neuron`, `pubkey` (`-` when watching), `address` |
| `neuron list` | — | `attachment subject network access state revision selected`; with `--json` the record |
| `neuron create NAME [NETWORK]` | — | `attachment ID`; a new key file, see [[cy/specs/vault\|vault]] |
| `neuron attach FILE [NETWORK]` | a key file | `attachment ID` |
| `neuron watch NEURON NETWORK` | — | `attachment ID` |
| `neuron watch-foreign DOMAIN ADDRESS NETWORK` | — | `attachment ID`: an account of another identity domain, watched |
| `neuron devices ATTACHMENT LABEL,…` | — | `ATTACHMENT devices LABEL,…` |
| `neuron use ATTACHMENT` | — | `selected ID` |
| `neuron suspend\|resume\|revoke\|detach ATTACHMENT` | — | `ATTACHMENT STATE` |
| `neuron name NAME` | — | `name NAME` |
| `soul` | — | the declaration in force, as TOML; `default` when there is no file |

a new attachment carries the device label `CYB_DEVICE`, `local-device` when unset.

## files

| path | is | cy writes it |
|---|---|---|
| `~/cyb/name` | the name of a robot older than the record; imported once | never |
| `~/cyb/soul.toml` | the declaration: the model, the dialects, what may be done unasked, what is always refused | never; the owner writes it |

## formats

one record per home, `cyb/robot-registry/1`, canonical JSON, at most 8 MiB:

| field | holds | bound |
|---|---|---|
| `name` | the robot's name | 128 bytes |
| `selected` | an attachment id, or none | — |
| `attachments` | sorted by id | 4096 |
| attachment `id` | H(domain, subject, network) | 32 bytes |
| attachment `key_ref` | the key file path; none when watching | 2048 bytes |
| attachment `devices` | labels | 256 of 128 bytes |
| `now` | the particle the robot stands on, or none; see [[cy/specs/now\|now]] | 32 bytes |
| `tokens` | the registry of [[cy/specs/sigma\|sigma]] | 256 tokens |

the declaration, `~/cyb/soul.toml`:

```toml
model = "~/models/qwen3-8b.gguf"     # what soma loads; SOMA_MODEL overrides
dialects = ["neural/core"]           # what the agent may say in the graph

[unasked]                            # acts a task, a schedule or a reflex may do without asking
signal = true
pay = { token = "CYB", max = 100, per = "day" }
tools = ["workspace.read", "text.hash"]

[refuse]                             # never, even when asked
pay_to = []                          # neurons never paid
```

with no file the declaration is `default`: every act typed by the owner is allowed, and nothing is allowed unasked. [[cy/specs/ward|ward]] reads the declaration on every act; a change takes effect on the next act.

## CY-SOUL-1 · the robot has no key

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-1.1 | positive | a home with two attachments, B selected | cy runs again | `cy neuron list` prints the same two rows, B selected; no key file was created by the restart |
| CY-SOUL-1.2 | negative | an empty home | `cy link a b` | status 1; `~/cyb/keys/` does not exist |

## CY-SOUL-2 · an attachment is one neuron on one network

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-2.1 | positive | an empty home | `neuron create alice` | status 0; prints `attachment ID`; `neuron list` shows one row: state `attached`, access `control`, selected `*` |
| CY-SOUL-2.2 | positive | an empty home | `neuron create alice`, `neuron create bob`, `neuron use` alice's id, `link a b` | two rows with different ids and subjects; the signal's neuron in `cy log` is alice's |
| CY-SOUL-2.3 | positive | `keys/alice.mnemonic` attached | `neuron attach ~/cyb/keys/alice.mnemonic` again | still one row for alice, its revision one higher |
| CY-SOUL-2.4 | positive | alice attached | `neuron attach ~/cyb/keys/alice.mnemonic N2` | a second row: alice on N2, its own id |

## CY-SOUL-3 · watching needs no key

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-3.1 | positive | a neuron N of another home | `neuron watch N NET`, then `id`, `balance` | access `watch`; `id` prints `pubkey -`; `balance` exits 0 |
| CY-SOUL-3.2 | negative | a watch attachment selected | `link a b`, `send N CYB 1` | each exits 1; the book is unchanged |

## CY-SOUL-4 · states move forward

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-4.1 | positive | alice attached and selected | `neuron suspend A`, `link a b`, `neuron resume A`, `link a b` | the first link exits 1, the second 0; the revision rose by two |
| CY-SOUL-4.2 | negative | alice revoked | `neuron resume A` | status 1; state stays `revoked` |
| CY-SOUL-4.3 | negative | alice revoked | `neuron attach ~/cyb/keys/alice.mnemonic` | status 1; state stays `revoked` |

## CY-SOUL-5 · the name

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-5.1 | positive | any home | `neuron name mars` | prints `name mars`; `neuron list --json` has `"name":"mars"` |
| CY-SOUL-5.2 | negative | any home | `neuron name` with 129 bytes | status 1; the name is unchanged |

## CY-SOUL-6 · the home of an older robot

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-6.1 | positive | a home with `~/cyb/mnemonic` and `~/cyb/name` holding `mars` | `cy neuron list` twice | one attachment whose subject is the neuron of the phrase, selected; name `mars`; the second run prints the same |
| CY-SOUL-6.2 | positive | an older home, and bob selected since | cy runs | bob stays selected |
| CY-SOUL-6.3 | negative | `~/cyb/mnemonic` holding no valid phrase | cy runs | a warning on stderr; no attachment from it; the file is byte for byte the same |

## CY-SOUL-7 · the declaration

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-7.1 | positive | no `~/cyb/soul.toml` | `soul` | `default` |
| CY-SOUL-7.2 | positive | `model = "/m/a.gguf"` in the file, `SOMA_MODEL` unset | `task ask hi` | the task's model is `/m/a.gguf` |
| CY-SOUL-7.3 | negative | a file that does not parse | `soul`, `link a b` | both exit 1 naming the line; nothing is done under a half-read declaration |

## CY-SOUL-8 · foreign accounts and devices

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-8.1 | positive | — | `neuron watch-foreign cosmos pussy1abc… N` | an attachment with access `watch`; `balance` exits 0 |
| CY-SOUL-8.2 | negative | a foreign attachment selected | `link a b` | status 1 |
| CY-SOUL-8.3 | positive | alice attached on device `laptop` | `neuron devices A laptop,phone` | `neuron list --json` lists both labels; acts from either device are allowed |

[[cy/specs/ward|ward]] decides what an attachment may do · [[cy/specs/vault|vault]] keeps its key
