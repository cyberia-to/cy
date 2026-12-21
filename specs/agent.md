---
title: cy agent
tags: cy, spec, core
alias: the agent contract, minimum agent, cy contract
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# the agent

cy is the mind over a [[neuron]]'s book. it reads the [[cybergraph]], decides, proposes the next [[cyberlink]], speaks it as a [[signal]], holds what the neuron owns and keeps secret what must stay secret. it is one library and one command, and it runs anywhere a terminal opens. [[cyb]] is cy whose terminal interface is extended to a graphical one: the application is built on cy as its core and adds the window and the worlds.

## the eight functions

the agent does eight things. each belongs to one component of the [[cy/specs/anatomy|anatomy]] and is specified on that component's page; together they are the whole public surface of cy.

| function | what it does | component |
|---|---|---|
| neurons | the robot holds several neurons: create, attach, observe, select, suspend, revoke | [[cy/specs/soul\|soul]] |
| the book | one durable graph for every neuron: link, query, history, snapshot | [[cy/specs/chroma/memory\|memory]] |
| authority | every act is admitted, performed once under a current grant, and answered | [[cy/specs/ward\|ward]] |
| value | balance, payment, settlement, referral, private notes | [[cy/specs/chroma/sigma\|sigma]] |
| secrets | key custody and a sealed vault kept in the graph | [[cy/specs/vault\|vault]] |
| the mind | durable tasks of a model with tools, schedules, recovery | [[cy/specs/soma\|soma]] |
| the wire | networks, signed delivery with receipts, mirrored history, peers | [[cy/specs/chroma/sense\|sense]], [[cy/specs/chroma/voice\|voice]] |
| the command | one input line and the door to the rest of the stack | [[cy/specs/chroma/com\|com]] |

a clause on these pages is the contract of cy; changing one is the wide lane and passes the owner's hand. what a clause promises is closed by its cases; which test closes which case is the map in `audit/map.md`.

## robot, neuron, prog

a robot is a named composition: its configuration, its cognition, its abilities and the neurons it attaches. it has no key of its own and is never an author.

a neuron is the protocol subject: it has its own identity, authors signals, carries rights and protocol-accounted resources, and executes programs. one robot may attach several neurons from different identity domains, with different keys, networks and devices; one neuron may be attached by several devices.

a prog is installed behaviour belonging to a neuron: code, state, revision and lifecycle, with no key. a task, an invocation, a tab or a tool call is data of a neuron and never a second subject. a different authority or attribution is what justifies another neuron. the execution of progs is the contract of [[neuron/specs/README|neuron]]; cy composes it.

## CY-AGENT-1 · cy works with no display

the library and the command build and run with no window system, renderer or GUI toolkit in their dependency closure. an organ that needs a screen, a camera or a speaker belongs to cyb.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-AGENT-1.1 | positive | a machine reached over ssh, no display | every command of [[cy/specs/chroma/com\|com]] is run | each completes or fails on its own terms, none on a missing display |
| CY-AGENT-1.2 | negative | the normal dependency closure of the cy command | it is listed | it holds none of bevy, winit, wry, mir, prysm |

## CY-AGENT-2 · cy depends on nothing above it

cy depends on the book (cybergraph, bbg, foculus), the keys (mudra), the execution of neurons (neuron), the languages (rune, neural) and the model runtime (glia, through soma). it depends on nothing of cyb; cyb depends on cy.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-AGENT-2.1 | negative | the dependency closure of cy | it is listed | it holds no package built from the cyb repository |
| CY-AGENT-2.2 | positive | the dependency closure of cyb | it is listed | it holds cy, and no second implementation of any of the eight functions |

## CY-AGENT-3 · the wire is optional, the book is not

no component of cy requires a network to start. with every network unreachable the agent opens its book, authors, queries and asks its mind; delivery waits and is retried by [[cy/specs/chroma/sense|sense]].

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-AGENT-3.1 | positive | no network configured | a neuron is created, a link authored, the graph queried | every command succeeds locally |
| CY-AGENT-3.2 | positive | a network configured and unreachable | a link is authored | the link is in the book; its delivery stays pending, never lost |

## CY-AGENT-4 · one home for the command and the application

the command and the application keep one robot home (`~/cyb`) through one library. nothing either writes is invisible to the other, and neither keeps a second copy of the book, the robot record or the vault.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-AGENT-4.1 | positive | one home | a link is authored by `cy` | the application shows it after reopening the book |
| CY-AGENT-4.2 | positive | one home | a question is asked in the application | `cy task list` shows the task with its state |

## CY-AGENT-5 · the home of an older robot opens

a home written by an older robot opens without loss. each old file is imported once, its original bytes are retained, and its old writing path is closed: the log of the graph ([[cy/specs/chroma/memory|memory]]), the text sidecar (memory), the name and the key ([[cy/specs/soul|soul]]), the vault file ([[cy/specs/vault|vault]]), the relay and sync marks ([[cy/specs/chroma/sense|sense]]). a host stops old writers before the import; once imported, a home is not opened by a robot older than the import.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-AGENT-5.1 | positive | a home with every old file | it is opened | every old fact is readable and each source is kept byte for byte |
| CY-AGENT-5.2 | negative | a damaged old file | it is opened | the open fails before anything is activated, and the file is untouched |

## the minimum agent

the smallest cy that is an agent and not a wallet or a database, in the order it comes alive, and where each step stands in the first release:

| step | what | first release |
|---|---|---|
| 1 | a key and a name: a neuron with its vault | yes — soul, vault |
| 2 | a declaration: which model, which dialects, what may be done unasked; ward enforces it | the enforcement yes, the declaration as a file no — a fixed local grant |
| 3 | an input: com, one line with completion | yes |
| 4 | a mind: soma answers over the book through a model and links the answer | yes |
| 5 | a signal out: voice forms it, sense sends it | yes |
| 6 | a balance and a history: sigma shows what is held, log what was done | yes |
| 7 | a next move: seer proposes the link worth making, plan holds standing orders | schedules of soma yes; seer runs in the cyb application |

## the standard reflexes

an agent that must be programmed before its first useful day is not an agent. cy will ship reflexes as [[rune]] programs the owner may replace: a new file arrives — classify it and link it to the words it means; a question is asked — read the soul, ask soma, link the answer; an epoch closes — settle what the body mined; a follow arrives — answer with the address record. the set is not built; its shape is a contract the [[neural]] dialects must be able to express.

## open

- soma may become a product of its own when it can run over a book that has no cy in it.
- whether "what may be done" is itself a dialect of neural.
- the soul as a file: its format and how ward reads it.
