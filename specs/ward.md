---
title: ward
tags: cy, spec, core, security, permissions
alias: ward, the ward, permissions, capabilities, caps, cyb permissions, cyb-ward, authority, cy ward
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# ward

ward decides whether one act may happen, and makes it happen at most once. every effect cy has on the world goes through it.

## terms

- act — one effect for one attachment. cy 0.1 has four kinds:

| kind | made by | effect |
|---|---|---|
| `native/signal` | `link` | a signal of the neuron in the book |
| `native/pay` | `send`, `notes spend` | a payment of the neuron |
| `vault/access` | `notes`, `neuron private-status` | the sealed vault opened for one operation |
| `host/tool` | a tool call of a task | one tool of [[cy/specs/soma\|soma]] run |

- request — the 32-byte id of an act, chosen once when the act is asked.
- state of an act — `admitted` (recorded, not tried), `unknown` (tried, outcome not recorded), `completed` (outcome recorded, success or refusal).
- the act is signed over H(`cyb/robot-action/1`, act) by the key of its attachment.

an act is admitted with its attachment, the attachment's revision and its exact arguments; when it runs, the attachment must still be `attached` at that revision, with access `control`.

## commands

| command | needs | prints |
|---|---|---|
| `neuron actions [AFTER]` | — | JSON `{after, next, actions}`: one page of admitted acts after AFTER |
| `neuron result REQUEST` | — | JSON `{request, action, state, outcome}`, state `admitted`, `unknown` or `completed` |

## CY-WARD-1 · one request, one act

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-1.1 | positive | `notes spend` printed `private request R` | it is asked again with the same R | the first result comes back; one payment exists |
| CY-WARD-1.2 | negative | request R admitted with amount 5 | R arrives with amount 6 | refused; `neuron result R` shows amount 5 |
| CY-WARD-1.3 | positive | two processes run the same admitted act | they race | exactly one performs it; both report its one outcome |

## CY-WARD-2 · unknown is reported, never repeated

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-2.1 | negative | a process killed after it tried act R | cy runs again and `task recover` runs | `neuron result R` says `unknown`; the act is not performed again |
| CY-WARD-2.2 | positive | R unknown and its signal in the book | `neuron result R` | `completed`, with that signal |

## CY-WARD-3 · revocation stops the future and keeps the past

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-3.1 | negative | alice selected, then `neuron revoke A` | `link a b` | status 1; `cy state` unchanged |
| CY-WARD-3.2 | positive | a link by alice, then `neuron revoke A` | `cy log` and `neuron result` of that link | the signal is listed; the result is `completed` |
| CY-WARD-3.3 | negative | `neuron revoke A` races an act of alice | both run | the act either completes before the revocation or is refused after it, never half |

## CY-WARD-4 · an act stays with its attachment

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-4.1 | positive | a task asked by alice, then `neuron use` bob | the task runs | its acts are alice's; `cy log` shows alice's neuron |
| CY-WARD-4.2 | negative | an attachment whose devices do not list `CYB_DEVICE` | it acts | refused |

## CY-WARD-5 · a key is not a grant

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-5.1 | negative | a key file readable by a task's tool | the tool tries to publish | nothing is published; the only way to an act is an admitted request |

[[cy/specs/soul|soul]] holds the attachments · [[cy/specs/vault|vault]] holds the keys
