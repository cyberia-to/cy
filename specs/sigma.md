---
title: sigma
tags: cy, spec, core
alias: cy sigma, the sum, sigma spec, cy/chroma/sigma, sigma/specs/sigma, cy/specs/chroma/sigma
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# sigma

sigma is what a neuron holds, what it is worth, how it pays and what it earns. a balance of the native token comes from the book; a balance on another network comes through [[cy/specs/state|state]] with its tier; a price comes from the method the owner chose for that token. a payment is an act of [[cy/specs/ward|ward]], kind `native/pay`.

## terms

- token — named by its ticker (`CYB` by default); its particle is H(ticker).
- balance — the amount of one token the book proves for one neuron at the book's tip height.
- payment — one signal of the payer that moves an amount of one token to one or more neurons, with a proof the payee checks and a nullifier spent once.
- registry — the tokens the owner tracks, one row each, kept in the soul's record: ticker, the network it lives on, and the method of each of its three measurements.
- measurement — `price(token, in, at)`, `balance(token, neuron, at)`, `supply(token, at)`; each answered by one method: `book` (this book, the only provable balance), `chain` (another network, through state), `market` (a named quote with its age), `formula` (an expression over other measurements), `fixed`, `hand` (typed by the owner). every number carries its tier.
- numeraire — the token every value is shown in; `cx`, the [[century index]], by default, born in every registry as a formula token.
- reward — the neuron's share of the change of focus its links caused, its Shapley share as computed by [[tru]], settled by the network for an epoch and matured after its depth of blocks.
- referral — a neuron bound once to a referrer gives it a cut of each settled reward: s(n) = max(1 %, 10 % · 150 / (150 + 9n)) for n active referees; a referee is active while its last settled reward is at most 30 epochs old; an unwitnessed referrer earns the 1 % floor. the curve is [[cyber/specs/referral|referral]].
- private note — a note of [[foculus]]'s private pool held encrypted in the neuron's sealed vault. at most 32 notes and 64 receipts; an import file is a JSON array of notes, at most 64 KiB.

## commands

| command | needs | prints |
|---|---|---|
| `balance [TOKEN]` | a selected attachment | `token amount height` |
| `send NEURON TOKEN AMOUNT` | a control attachment | `signal HASH` |
| `earn WORD WORD [STAKE]` | a control attachment | `signal HASH reward AMOUNT`: a link with stake and the reward it settled |
| `rewards` | a selected attachment | `epoch amount state referrer_cut`, state `settled` or `mature` |
| `refer NEURON` | a control attachment, once per neuron | `signal HASH`: NEURON becomes the referrer |
| `sum` | — | `token balance price value tier`, then `total VALUE NUMERAIRE` |
| `token list` | — | `token network price balance supply`: the method of each measurement |
| `token add TICKER [NETWORK]` · `token rm TICKER` | — | `token TICKER` |
| `token method TICKER price\|balance\|supply METHOD [ARG…]` | — | `token TICKER MEASUREMENT METHOD` |
| `notes status` | a control attachment | `{"available":[NOTE…],"receipts":[…]}` |
| `notes import FILE` | a control attachment | `{"request":R,"status":"imported"}` |
| `notes spend NOTE NEURON AMOUNT` | a control attachment | stderr `private request R` first, then `{"request":R,"signal":HASH,"status":"locally committed"}` |
| `notes reconcile R` | a control attachment | `{"request":R,"status":S}`, S one of `Imported`, `Pending`, `Committed`, `NotCommitted` |

every `notes` verb takes `--attachment ATTACHMENT` before it; the selected attachment is the default.

## CY-SIGMA-1 · a balance is what the book proves

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-1.1 | positive | a book where alice received 10 CYB | `balance` as alice | `CYB 10 H`, H the tip height |
| CY-SIGMA-1.2 | positive | an empty home, a watch attachment of N | `balance` | `CYB 0 0`, status 0 |
| CY-SIGMA-1.3 | negative | a tip below finality grade 4 | a balance is opened | refused, status 1 |

## CY-SIGMA-2 · a payment is the selected neuron's and spends once

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-2.1 | positive | alice holds 10 CYB | `send B CYB 3` | `signal HASH`; alice's balance 7; in a book that pulled alice's signals, B's balance 3 |
| CY-SIGMA-2.2 | positive | that payment | B checks its proof | the proof verifies |
| CY-SIGMA-2.3 | negative | alice holds 2 CYB | `send B CYB 3` | status 1; balances unchanged |
| CY-SIGMA-2.4 | negative | a payment's nullifier | it is spent again | refused |
| CY-SIGMA-2.5 | negative | a watch attachment selected | `send B CYB 1` | status 1; nothing moves |

## CY-SIGMA-3 · a note is spent at most once

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-3.1 | positive | a note of 10 | `notes spend NOTE B 4` and cy runs again | `notes status` shows the change of 6 available and the same receipt |
| CY-SIGMA-3.2 | negative | the process killed before, during or after the payment | `notes reconcile R` | the note is spent at most once; a second `reconcile R` prints the same status |
| CY-SIGMA-3.3 | negative | a malformed, duplicate or 33rd note, or a file of 64 KiB + 1 | `notes import FILE` | status 1; `notes status` unchanged |
| CY-SIGMA-3.4 | negative | alice selected, then revoked | `notes status` | status 1; the notes stay in the vault |

## CY-SIGMA-4 · the balance survives a restart

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-4.1 | positive | payments in and out | cy runs again | `balance` prints the same amount; nothing is credited twice |


## CY-SIGMA-5 · a reward settles once and matures

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-5.1 | positive | alice with stake, an epoch whose settlement credits her link | `earn cat dog 10` and the epoch closes | `rewards` shows the epoch with her Shapley share, state `settled` |
| CY-SIGMA-5.2 | positive | a settled reward of depth D | D blocks pass | its state is `mature` and `balance` includes it |
| CY-SIGMA-5.3 | negative | the same settlement received twice | both are applied | the reward is credited once |
| CY-SIGMA-5.4 | positive | settled rewards | cy runs again | `rewards` and `balance` are the same; nothing is credited twice |

## CY-SIGMA-6 · referral

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-6.1 | positive | alice ran `refer R`, R witnessed, R has 0 other active referees | alice settles a reward of 1000 | R is credited 100, alice 900 |
| CY-SIGMA-6.2 | positive | R with 150 active referees | a referee settles 1000 | R is credited 10, the floor |
| CY-SIGMA-6.3 | positive | an unwitnessed referrer | a referee settles 1000 | the referrer gets 10 |
| CY-SIGMA-6.4 | negative | alice already referred | `refer S` | status 1; the referrer is unchanged |
| CY-SIGMA-6.5 | negative | a referral cut | it is applied twice | it is credited once |

## CY-SIGMA-7 · the sum

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-7.1 | positive | a fresh home | `token list` | one row `cx` with method `formula`; `CYB` with balance `book` |
| CY-SIGMA-7.2 | positive | alice holds 10 CYB, `token method CYB price fixed 2 cx` | `sum` | `CYB 10 2 20 T0`, then `total 20 cx` |
| CY-SIGMA-7.3 | positive | a token whose balance method is `chain` on an `rpc` family | `sum` | its row has tier `T3`; the total says it includes T3 |
| CY-SIGMA-7.4 | negative | a `market` price older than its maximum age | `sum` | the row shows the price with its age and tier `T3`, never as fresh |

[[cy/specs/vault|vault]] holds the keys · [[cy/specs/log|log]] shows what moved · [[cy/specs/state|state]] sees other networks
