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

sigma is what a neuron holds and how it pays. in cy 0.1 every amount comes from the book: what the neuron received and paid, as signals the book holds. a payment is an act of [[cy/specs/ward|ward]], kind `native/pay`.

## terms

- token — named by its ticker (`CYB` by default); its particle is H(ticker).
- balance — the amount of one token the book proves for one neuron at the book's tip height.
- payment — one signal of the payer that moves an amount of one token to one or more neurons, with a proof the payee checks and a nullifier spent once.
- private note — a note of [[foculus]]'s private pool held encrypted in the neuron's sealed vault. at most 32 notes and 64 receipts; an import file is a JSON array of notes, at most 64 KiB.

## commands

| command | needs | prints |
|---|---|---|
| `balance [TOKEN]` | a selected attachment | `token amount height` |
| `send NEURON TOKEN AMOUNT` | a control attachment | `signal HASH` |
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

the token registry with price, supply and the sum in one numeraire, and rewards with their referral cut, are not in cy 0.1: [[cy/roadmap/sigma|sigma roadmap]].

[[cy/specs/vault|vault]] holds the keys · [[cy/specs/log|log]] shows what moved
