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

the soul is who the robot is and what it holds: its name, the neurons it attaches, which one it acts as by default, and the policy under which it may act. it is data in the robot's own book, never a key. [[cy/specs/ward|ward]] enforces what the soul permits; [[cy/specs/vault|vault]] keeps the keys the soul points at.

the soul is one of the four things a robot is carried by — the name and the soul, the vault's keys, the book — copy them to any machine and the robot wakes up whole.

## the record

the soul is one hash-chained record, `cyb/robot-registry/1`, in an application namespace of the book:

| field | holds |
|---|---|
| name | the robot's name, at most 128 bytes |
| selected | the attachment acted as by default, or none |
| attachments | at most 4096, sorted by their id |

an attachment is one binding plus what the robot keeps about it locally:

| field | holds |
|---|---|
| id | H(domain, subject, network) — a lookup key, never a subject |
| binding | subject, network, revision, access (observe or control), state, policy, evidence |
| key_ref | the locator of the key in vault, at most 2048 bytes; none for observation |
| devices | at most 256 labels of at most 128 bytes each |
| proof | for control: the signed statement of key possession |

every change of the record is a command — rename, select, attach, state, admit, dispatch, outcome — that names its predecessor, its request and the revision it expects. the encoding is canonical JSON; a record is at most 8 MiB.

## CY-SOUL-1 · the robot has no key

the name, the configuration and the attachments are data. the record carries no signing identity and creates no root neuron; the robot acts only as one of its attached neurons.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-1.1 | positive | a robot with attachments and a selection | it restarts | attachments, selection and history are back, and no key was made for the robot |
| CY-SOUL-1.2 | negative | a fresh robot with no attachment | an authored command is run | it fails visibly; no key is invented |

## CY-SOUL-2 · an attachment binds one subject on one network

the binding key is the pair (subject, network). a native identifier and a foreign address keep their original bytes and profile; a foreign account is never padded or rehashed into a native neuron. one native subject may be bound on several compatible networks; two devices may hold the same subject without becoming two accounts.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-2.1 | positive | one robot | two keys on two networks, a watch-only account and two devices are attached | each is a distinct attachment, each authors only as itself |
| CY-SOUL-2.2 | negative | a foreign address | it is attached for control | it fails; the address may still be observed |

## CY-SOUL-3 · control is proven, observation needs nothing

a control attachment carries proof that its key signs the statement `cyb/robot-control/1` over subject, network, policy, key locator and devices; the proof is verified with the native identity of [[mudra]] on every read of the record. an observing attachment needs no key and no running program.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-3.1 | positive | a watch-only attachment | the book and balances of its subject are read | they are shown; no key is required |
| CY-SOUL-3.2 | negative | a forged or foreign control proof | the record is read or the attachment used | it is refused before any act |

## CY-SOUL-4 · states move forward, history stays

a binding is attached, suspended, detached or revoked; every change names the revision it expects and fails on another. suspend and resume are reversible; a detached or revoked binding is never reattached — that is a new binding. detaching erases no authorship, balance, prog or task history. changing the key of an H(pubkey) identity attaches a new subject and cannot relabel the old one's acts.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-4.1 | positive | an attached binding | it is suspended and resumed | it acts again under the next revision |
| CY-SOUL-4.2 | negative | a revoked binding | it is attached again | the change is refused |
| CY-SOUL-4.3 | negative | a stale revision | a change is submitted | it fails and the record is unchanged |

## CY-SOUL-5 · selection is a default for what comes next

selecting an attachment chooses the author of future acts only. a command, a task or a queued answer keeps the attachment it captured when it was submitted; selecting another, changing the model or detaching a different subject never retargets it.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-5.1 | positive | a pending act of neuron A | B is selected | the act completes as A, on A's network |
| CY-SOUL-5.2 | negative | a command submitted with no attachment | a key is chosen afterwards | the old command stays without an author |

## CY-SOUL-6 · the record reads only canonical bytes

a reader re-encodes every record and refuses one whose bytes differ, whose chain of predecessors breaks, whose revisions do not follow, or whose bounds are exceeded. a refused record is an error, never an empty robot.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-6.1 | negative | a record with a non-canonical encoding | it is read | the read fails |
| CY-SOUL-6.2 | negative | a record over a bound | it is written | the write fails before anything is published |

## CY-SOUL-7 · the old home is imported once

the old `~/cyb/name` is imported once as configuration; its bytes stay, its writer path is retired, a later rename does not rewrite it. an existing key file (`~/cyb/spell`, or `~/cyb/mnemonic` of older robots) becomes the custody of the identity it always derived, bound on its private network, and is selected only when the robot had no attachment. an unreadable or invalid key is reported and kept; it never triggers a replacement.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOUL-7.1 | positive | an old home with a name and a key | it is opened twice | the name is imported once; the neuron is the one the key always made |
| CY-SOUL-7.2 | positive | an old home and a robot that already selected another attachment | it is opened | the earlier selection stays |
| CY-SOUL-7.3 | negative | an invalid key file | the home is opened | no key is created and the file is untouched |

## CY-SOUL-8 · the declaration

placeholder. the soul as a file — which model [[cy/specs/soma|soma]] loads, which dialects it speaks, what it may do unasked, what it must always refuse — read by ward on every act. in the first release the policy is one fixed local grant, `cyb/local-ui-grant/1`, held by every attachment the owner creates.
