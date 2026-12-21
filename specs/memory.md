---
title: memory
tags: cy, spec, core
alias: cy memory, the book, graph session, cy/chroma/memory, cy/specs/chroma/memory
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# memory

memory is the book: one durable [[cybergraph]] per home, holding the signals of every neuron the robot attaches or has received, and the texts of the words linked. everything else cy keeps — the soul's record, tasks, sealed vaults, the outcomes of acts — lives in the same [[bbg]] store.

## terms

- signal — the cyberlinks one neuron commits in one step, with its neuron, its step (0, 1, 2… per neuron) and its hash; see [[cybergraph/specs/signal|signal]].
- axon — all links from one particle to another, with their summed weight.
- energy — the total weight of links that touch a particle.
- blob — the bytes of a file, kept in the book under its particle and served to peers over [[radio]] with a BAO proof; a particle whose bytes the book does not hold is still a particle, with its links.
- snapshot — every signal of the book, encoded as concatenated signal frames of [[foculus]]; what `snapshot FILE` writes and `pull FILE` reads.

## commands

| command | needs | prints |
|---|---|---|
| `query` | — | `particle energy`, one row per particle |
| `query SCRIPT` | — | the table an [[inf]] script returns |
| `axons` | — | `from to weight` |
| `state` | — | `nodes axons signals` |
| `snapshot FILE` | — | `signals N`; FILE is created and must not exist |
| `pull FILE` | — | `observed N`, N the signals that were new; FILE at most 64 MiB |
| `put FILE` | — | `particle HASH`: the hemera hash of the bytes; the bytes are kept in the book as a blob |
| `get PARTICLE [FILE]` | the blob in this book | the bytes, to FILE or to standard output; status 1 when the book holds only the particle |

## files

| path | is | cy writes it |
|---|---|---|
| `~/cyb/graph.log.bbg/` | the book: a [[bbg]] store with genesis `cyb/local-graph-session/v1`, shared with the [[cyb]] application | yes |
| `~/cyb/graph.log` | the signal log of an older robot, at most 64 MiB; imported once | once: the path becomes a directory holding the old bytes as `source` |
| `~/cyb/particles.jsonl` | the texts of an older robot; imported once | once, the same way |

## CY-MEM-1 · one book for every neuron

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-1.1 | positive | alice and bob attached | alice links `a b`, bob links `c d` | `cy state` prints `4 2 2`; `cy log` shows one signal of each |
| CY-MEM-1.2 | negative | two cy processes write the book at once | both link | both signals are in the book, or one exits 1 and nothing is lost |

## CY-MEM-2 · durable, or failing loudly

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-2.1 | positive | three links made | cy runs again | `cy state` prints the same three numbers |
| CY-MEM-2.2 | negative | `~/cyb/graph.log.bbg` unreadable | `cy state` | status 1; no empty book is created in its place |

## CY-MEM-3 · the old log is imported once

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-3.1 | positive | `~/cyb/graph.log` of two neurons from cyb 0.16 | `cy log` | every old signal is listed; `~/cyb/graph.log/source` holds the old bytes |
| CY-MEM-3.2 | negative | a truncated `graph.log` | `cy state` | status 1; `graph.log` is byte for byte the same; no book is created |
| CY-MEM-3.3 | negative | an imported log | cyb 0.16 opens the home | it cannot append to `graph.log` |
| CY-MEM-3.4 | positive | `~/cyb/particles.jsonl` mapping `cat` | `cy log` on a terminal | `cat` prints as its text; `~/cyb/particles.jsonl/source` holds the old bytes |

## CY-MEM-4 · pull converges two books

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-4.1 | positive | home A with 3 signals, `cy snapshot s` in A | `cy pull s` in empty home B, twice | first `observed 3`, then `observed 0`; `cy state` in B equals A's |
| CY-MEM-4.2 | negative | a snapshot whose 5th signal differs from the book's signal at the same neuron and step | `cy pull` | status 1; the error says 4 were applied; those 4 stay, the 5th is refused |
| CY-MEM-4.3 | negative | a snapshot cut in the middle of a frame | `cy pull` | status 1; nothing is applied |
| CY-MEM-4.4 | negative | a file of 64 MiB + 1 | `cy pull` | status 1; the book is unchanged |


## CY-MEM-5 · files are particles

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-5.1 | positive | a file `a.png` | `put a.png`, then `get H out.png` | `particle H`, H the hemera hash of the file; `out.png` equals `a.png` byte for byte |
| CY-MEM-5.2 | positive | the same file twice | `put` twice | the same particle; the book holds the bytes once |
| CY-MEM-5.3 | negative | a particle known only from a pulled link | `get H` | status 1; stderr says the bytes are not here |

[[cy/specs/voice|voice]] writes signals · [[cy/specs/log|log]] reads them in order
