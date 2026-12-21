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
| `neuron use ATTACHMENT` | — | `selected ID` |
| `neuron suspend\|resume\|revoke\|detach ATTACHMENT` | — | `ATTACHMENT STATE` |
| `neuron name NAME` | — | `name NAME` |

a new attachment carries the device label `CYB_DEVICE`, `local-device` when unset.

## files

| path | is | cy writes it |
|---|---|---|
| `~/cyb/name` | the name of a robot older than the record; imported once | never |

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

[[cy/specs/ward|ward]] decides what an attachment may do · [[cy/specs/vault|vault]] keeps its key
