---
title: sigma roadmap
tags: cy, roadmap
alias: cy sigma roadmap, token registry, three measurements, cy rewards, cy referral
crystal-type: reference
crystal-domain: cyber
status: open
date: 2026-12-21
---
# sigma — after 0.1

the question: how cy measures what a neuron holds beyond its own book, and how it settles rewards. the assumption: rewards and their referral cut are computed by the network ([[tru]], [[foculus]]) and cy only shows and claims them. cy 0.1 has balance, payment and private notes: [[cy/specs/sigma|sigma]]. the September code holds the reward and referral mechanics as library functions behind `earn`, `finalize`, `events` and `sense`, which left the surface.

## the sum

sigma keeps the owner's registry of tokens. a token is any denomination the [[cybergraph]] carries in a link's box: a coin of [[tok]], a card, a foreign asset the owner tracks. each entry has three measurements, each answered by a method the owner chooses:

| measurement | question | signature |
|---|---|---|
| price | what one unit is worth in another token | `price(token, in, at) → amount` |
| balance | how much the neuron holds | `balance(token, neuron, at) → amount` |
| supply | how much exists | `supply(token, at) → amount` |

methods: `book` (the neuron's own book — the only provable balance), `chain` (a network's answer, through [[cy/roadmap/state|state]]), `market` (a named quote with its age), `formula` (a rule over other measurements), `conservation` (mints minus burns of tok), `fixed`, `hand` (typed by the owner). every number travels with its tier. from the three follow value, the sum `Σ balance × price`, share, capitalisation and cross prices. the numeraire defaults to cx, the [[century index]], born in every registry as a formula token.

sigma holds nothing and signs nothing, quotes nothing, and is no accountant of flows: what moved and when is the log's.

## rewards settle by Shapley and mature

`earn` links a → b and settles the neuron's reward, its Shapley share of the change of focus computed by [[tru]]; a settled reward matures after its depth of blocks; finalizing a block settles what is due. a settlement mints through local credit and is never minted twice.

| case | kind | given | when | then |
|---|---|---|---|---|
| 5.1 | positive | a link and a settle receipt | the reward settles | it mints from the Shapley share |
| 5.2 | positive | a settled reward | blocks pass its depth | it matures |
| 5.3 | positive | rewards due | a block is finalized | they settle without a further command |

## referral

a neuron bound to a referrer once gives the referrer a share of each settled reward: s(n) = max(1%, 10% · 150 / (150 + 9n)) for n active referees, so the referrer's income grows with every referee and the share meets the 1% floor at Dunbar's 150. a referee counts while its last settled reward is at most 30 epochs old; an unwitnessed referrer earns the floor. the share is credited through local credit and never by writing a balance directly. the contract of the curve is [[cyber/specs/referral|referral]].

| case | kind | given | when | then |
|---|---|---|---|---|
| 6.1 | positive | a referee with a witnessed referrer | a reward settles | the referrer's cut is credited and the referee gets the rest |
| 6.2 | positive | an unwitnessed referrer | a reward settles | the referrer earns the floor |
| 6.3 | positive | a referral cut | it is retried | it is credited once |

