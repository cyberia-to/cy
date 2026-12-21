---
title: sigma
tags: cy, spec, core
alias: cy sigma, the sum, sigma spec, token registry, three measurements, cy/chroma/sigma, sigma/specs/sigma, cy/specs/chroma/sigma
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# sigma — the sum

sigma shows the total of what a neuron holds, valued in one token, and moves it: balance, payment, settlement of rewards, referral, private notes. sigma spends; [[cy/specs/vault|vault]] holds and signs; every payment is an act [[cy/specs/ward|ward]] admits.

## the sum

sigma keeps the owner's registry of tokens. a token is any denomination the [[cybergraph]] carries in a link's box: a coin of [[tok]], a card, a foreign asset the owner tracks. each entry has three measurements, each answered by a method the owner chooses:

| measurement | question | signature |
|---|---|---|
| price | what one unit is worth in another token | `price(token, in, at) → amount` |
| balance | how much the neuron holds | `balance(token, neuron, at) → amount` |
| supply | how much exists | `supply(token, at) → amount` |

methods: `book` (the neuron's own book — the only provable balance), `chain` (a network's answer, through [[cy/specs/state|state]]), `market` (a named quote with its age), `formula` (a rule over other measurements), `conservation` (mints minus burns of tok), `fixed`, `hand` (typed by the owner). every number travels with its tier. from the three follow value, the sum `Σ balance × price`, share, capitalisation and cross prices. the numeraire defaults to cx, the [[century index]], born in every registry as a formula token.

sigma holds nothing and signs nothing, quotes nothing, and is no accountant of flows: what moved and when is the log's.

## CY-SIGMA-1 · the registry and its methods

placeholder. the registry as cyberlinks of the sigma dialect from the neuron's name, the methods above, the sum in a chosen numeraire. in the first release sigma measures only `book` balances of the local book.

## CY-SIGMA-2 · a payment carries its proof

a payment from the local book may pay several payees in one signal, carries a proof the payee verifies, and spends a nullifier that can never be spent twice. a payment is final when its block is final.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-2.1 | positive | a funded neuron | it pays two payees | both receive, the payer's balance drops by the sum |
| CY-SIGMA-2.2 | positive | a payment | the payee verifies it | its proof verifies |
| CY-SIGMA-2.3 | negative | a spent nullifier | it is spent again | it is refused |

## CY-SIGMA-3 · a payment is an act of the selected neuron

`fund`, `send`, `earn` and `finalize` are admitted and dispatched through ward under the attachment captured with the command, on that attachment's network. a watch-only attachment cannot pay. a payment to another network is delivered by [[cy/specs/sense|sense]] as a signed action.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-3.1 | positive | neuron A on network N selected | `send` is run | the payment is A's on N |
| CY-SIGMA-3.2 | negative | a watch-only attachment selected | `send` is run | it fails non-zero and nothing moves |

## CY-SIGMA-4 · a balance is opened against a trusted tip

a public balance is read with a proof opened against a tip root of grade 4 or better; verification pins the root, the owner, the token and both limbs of the u64 amount. an observation with bad finality evidence is refused. an opening proves membership under that root, not consensus; the trust of the tip is [[foculus]]'s. private records are never disclosed.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-4.1 | positive | a tip of grade 4 | a balance is opened and the tip advances | the balance verifies at each tip |
| CY-SIGMA-4.2 | negative | a tip below grade 4 | a balance is opened | it is refused |
| CY-SIGMA-4.3 | negative | bad finality evidence | it is observed | it is refused |

## CY-SIGMA-5 · rewards settle by Shapley and mature

`earn` links a → b and settles the neuron's reward, its Shapley share of the change of focus computed by [[tru]]; a settled reward matures after its depth of blocks; finalizing a block settles what is due. a settlement mints through local credit (memory CY-MEM-6) and is never minted twice.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-5.1 | positive | a link and a settle receipt | the reward settles | it mints from the Shapley share |
| CY-SIGMA-5.2 | positive | a settled reward | blocks pass its depth | it matures |
| CY-SIGMA-5.3 | positive | rewards due | a block is finalized | they settle without a further command |

## CY-SIGMA-6 · referral

a neuron bound to a referrer once gives the referrer a share of each settled reward: s(n) = max(1%, 10% · 150 / (150 + 9n)) for n active referees, so the referrer's income grows with every referee and the share meets the 1% floor at Dunbar's 150. a referee counts while its last settled reward is at most 30 epochs old; an unwitnessed referrer earns the floor. the share is credited through local credit and never by writing a balance directly. the contract of the curve is [[cyber/specs/referral|referral]].

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-6.1 | positive | a referee with a witnessed referrer | a reward settles | the referrer's cut is credited and the referee gets the rest |
| CY-SIGMA-6.2 | positive | an unwitnessed referrer | a reward settles | the referrer earns the floor |
| CY-SIGMA-6.3 | positive | a referral cut | it is retried | it is credited once |

## CY-SIGMA-7 · private notes are spent in two phases

private notes are encrypted under H(`cyb/private-wallet/1` ‖ subject ‖ network) in the neuron's vault: at most 32 notes, 64 kept receipts, 64 KiB. a spend first stores the exact signal id, nullifier, note and change as pending, then pays; the note is unavailable while pending and is replaced by its change only when that exact signal is in the book. after a crash, `notes reconcile` finishes a committed spend exactly once or releases a note that provably never committed; an unknown spend is never repeated. a failed payment keeps the note and mints no change.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-7.1 | positive | a note | it is spent and the book reopened | the change is there and the receipt is the same |
| CY-SIGMA-7.2 | negative | a crash before, during or after the payment | the spend is reconciled | the note is spent at most once |
| CY-SIGMA-7.3 | negative | a malformed, duplicate or excess note, or a stale snapshot | it is imported | the catalog is unchanged |
| CY-SIGMA-7.4 | negative | the binding revoked | the notes are opened | access is refused and the original custody kept |

## CY-SIGMA-8 · the wallet restores from the book

on open the wallet rebuilds from the book: settlement reasons already credited, the heights of original mints, the projection of the tok mint ledger. a publication that failed never advances the wallet.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SIGMA-8.1 | positive | settled rewards | the robot restarts | the same balance, no reward credited twice |
