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

- act — one effect for one attachment, of one of these kinds:

| kind | made by | effect |
|---|---|---|
| `native/signal` | `link`, `tell`, `name`, `earn`, `refer`, `bind`, the seer | a signal of the neuron in the book |
| `native/pay` | `send`, `notes spend` | a payment of the neuron |
| `vault/access` | `notes`, `vault`, `neuron private-status` | the sealed vault opened for one operation |
| `host/tool` | a tool call of a task | one tool of [[cy/specs/soma\|soma]] run |
| `shell/eval` | a line of the host shell (nushell in [[cyb]]) | the line run by the interpreter |

- request — the 32-byte id of an act, chosen once when the act is asked.
- asked — an act typed by the owner; unasked — an act made by a task, a schedule, a reflex or the seer.
- state of an act — `pending` (unasked and not covered by the declaration: waits for the owner), `admitted` (recorded, not tried), `unknown` (tried, outcome not recorded), `completed` (outcome recorded, success or refusal).
- the act is signed over H(`cyb/robot-action/1`, act) by the key of its attachment.

an act is admitted with its attachment, the attachment's revision and its exact arguments; when it runs, the attachment must still be `attached` at that revision, with access `control`.

## commands

| command | needs | prints |
|---|---|---|
| `neuron actions [AFTER]` | — | JSON `{after, next, actions}`: one page of admitted acts after AFTER |
| `neuron result REQUEST` | — | JSON `{request, action, state, outcome}`, state `pending`, `admitted`, `unknown` or `completed` |
| `neuron pending` | — | `request kind attachment asked_by summary`: the acts waiting for the owner |
| `neuron approve REQUEST` · `neuron deny REQUEST` | the owner at the command line | `REQUEST admitted` or `REQUEST denied` |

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


## CY-WARD-6 · an unasked act stays within the declaration or waits

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-6.1 | positive | `pay = { token = "CYB", max = 100, per = "day" }`, a task that pays 60 then 30 | the task runs | both payments are made |
| CY-WARD-6.2 | negative | the same, a third payment of 20 that day | the task asks it | state `pending`; nothing is paid; `neuron pending` lists it |
| CY-WARD-6.3 | positive | that pending act | `neuron approve R` | it is admitted and paid once |
| CY-WARD-6.4 | negative | that pending act | `neuron deny R` | `neuron result R` is `completed` with a refusal; the task sees the refusal |
| CY-WARD-6.5 | negative | `pay_to = [B]` in `[refuse]` | the owner types `send B CYB 1` | status 1; refused even when asked |

## CY-WARD-7 · a shell line is admitted before it runs

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-7.1 | positive | a line admitted as `shell/eval` | it runs | its result is recorded with the line: whole frames up to 256 KiB, the total size, what was left out |
| CY-WARD-7.2 | negative | one line admitted, a different line launched under its request | the launch | refused |
| CY-WARD-7.3 | negative | a line whose result was lost in a crash | cy runs again | `unknown`; the line is not run again |

[[cy/specs/soul|soul]] holds the attachments and the declaration · [[cy/specs/vault|vault]] holds the keys
