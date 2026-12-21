---
title: body
tags: cy, spec, core
alias: cy body, cy/specs/body, telemetry, prover, seer miner
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# body

the body is the physical computer cy runs on: its cores, memory, power and wire, measured for real, and the work it sells — proving and structure mining. a phone, a laptop, a server: the same agent in another body. what the body earns is a balance of [[cy/specs/sigma|sigma]]; what its miner finds is a link of [[cy/specs/voice|voice]].

## terms

- reading — one measured value with its source; a reading that could not be taken is absent, never zero.
- ticket — one proof by [[zheng]] of a sparse matrix-vector product over this book, counted only after it verifies; bound to the latest state root of the first network as its beacon.
- seer — the structure miner: it finds an unlinked pair of existing particles worth linking and casts the link; it never makes a particle.
- intensity — how much of the machine the miners take: `max` every core, `eco` half, `min` one.

## commands

| command | needs | prints |
|---|---|---|
| `body` | — | `reading value unit source`: cores, load, memory used and total, watts, bytes in and out, uptime |
| `mine` | — | `miner state tickets links intensity` for `prover` and `seer` |
| `mine start [prover\|seer]` | a control attachment for `seer` | `miner started` |
| `mine stop [prover\|seer]` | — | `miner stopped` |
| `mine intensity max\|eco\|min` | — | `intensity VALUE` |

## files

| path | is | cy writes it |
|---|---|---|
| `~/cyb/proofs` | the count of verified tickets, kept across restarts | yes |
| `~/cyb/prover-intensity` | `max`, `eco` or `min`; read before every ticket | by `mine intensity` |
| `~/cyb/rates.toml` | the declared accrual per ticket until the network pays for tickets | never |

## formats

| reading | source on macOS | source on Linux and Android |
|---|---|---|
| cores, load | `ps` | `/proc/stat` |
| memory | `vm_stat` | `/proc/meminfo` |
| watts | one `sudo -n powermetrics` sample; absent without the right | `/sys/class/power_supply` |
| bytes in and out | `netstat` counters | `/proc/net/dev` |

miners run at the lowest scheduling priority of the system: they take idle silicon and never the command line or the mind.

## CY-BODY-1 · readings are measured or absent

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-BODY-1.1 | positive | a Linux server over ssh | `body` | rows for cores, memory and bytes with source `/proc/…` |
| CY-BODY-1.2 | negative | macOS without passwordless `powermetrics` | `body` | the watts row reads `-`, not `0` |

## CY-BODY-2 · a ticket counts only when it verifies

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-BODY-2.1 | positive | `mine start prover` | one ticket is proved | `~/cyb/proofs` rises by one after the proof verifies |
| CY-BODY-2.2 | negative | a proof that fails to verify | it ends | the count is unchanged |
| CY-BODY-2.3 | positive | 12 tickets counted | cy runs again; `mine` | `tickets` reads 12 |

## CY-BODY-3 · intensity is obeyed live

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-BODY-3.1 | positive | the prover running at `max` on 8 cores | `mine intensity min` | from the next ticket on, at most one prover thread runs |

## CY-BODY-4 · the seer links, never creates

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-BODY-4.1 | positive | alice selected, a book with unlinked `cat` and `whiskers` | `mine start seer` runs one round | one new signal of alice linking two particles that existed before; the particle count is unchanged |
| CY-BODY-4.2 | negative | a watch attachment selected | `mine start seer` | status 1 |
