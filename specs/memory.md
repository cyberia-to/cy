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

memory is the robot's book: one durable [[cybergraph]] holding the chains of every neuron the robot knows, and the file manager over it — files with links, as a table, tiles or a tree, over a terminal or a screen. a tap stands [[cy/specs/now|now]] on a file. [[cyb]] draws memory as the brain.

## the session

the book is one graph session over one [[bbg]] database, `~/cyb/graph.log.bbg`. the session holds a local view of many neuron chains and has no key and no identity of its own. one coordinator owns the database; every caller shares it; every mutation crosses its one atomic publication boundary. the application namespaces of cy — the robot record of soul, the sealed vault, the receipts of sense, the tasks of soma — live in the same database.

the session gives read access to the graph:

| read | answers |
|---|---|
| nodes | content particles with their energy, including pure sources |
| axons | links from → to, with weight |
| signals | the signals in order, with author, network, step |
| query | a raw [[inf]] program over the graph |
| state | counts of nodes, axons, signals |

## CY-MEM-1 · one book, many neurons

signals of several neurons and the namespaces of cy publish into one database without clobbering each other; a stale coordinator fails its compare-and-swap. closing a view or removing a prog erases no other subject's history.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-1.1 | positive | the engine of neuron and the session on one database | both publish | both records are there |
| CY-MEM-1.2 | negative | a second, stale coordinator | it publishes | its write fails and nothing is lost |

## CY-MEM-2 · durable or failing

a storage failure propagates to the caller. opening never falls back to an in-memory book; an in-memory book is asked for explicitly and runs the same publication code. a link authored before a restart is in the book after it.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-2.1 | positive | links authored | the book is reopened | they are served |
| CY-MEM-2.2 | negative | a database that cannot be opened | the robot starts | it fails visibly, with no empty book |

## CY-MEM-3 · the old log is imported once, strictly

opening the path of an old signal log (`~/cyb/graph.log`, `cyb/signal-log/1`) imports it into `<path>.bbg` and retires the path: it becomes a directory holding the byte-identical `source` and a manifest. later opens check the digest and use the database. a malformed, truncated or non-contiguous log fails before anything is activated. an interrupted import resumes only from the identical source. a retired path with a missing database needs explicit recovery. after the import, appending to the old path fails; a host stops old writers before importing.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-3.1 | positive | an old log of several neurons | it is opened | every signal is in the book and the source is kept byte for byte |
| CY-MEM-3.2 | negative | a damaged log | it is opened | the open fails and no database is created |
| CY-MEM-3.3 | negative | an imported log | an old writer appends to its path | the append fails |

## CY-MEM-4 · a received signal is one of four things

a received signal is new, an exact duplicate, malformed, a gap, or an equivocation, and each is told apart. a duplicate changes nothing; a gap or an equivocation is refused; a double spend of a nullifier is refused. a batch is decoded whole before any signal of it applies; each committed prefix is durable; an error reports how many applied, and a retry does not apply twice.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-4.1 | positive | the same signals received twice | both are absorbed | the book is the same as after one |
| CY-MEM-4.2 | negative | an equivocating signal | it is received | it is refused |
| CY-MEM-4.3 | negative | a truncated batch | it is absorbed | the error names the applied prefix |

## CY-MEM-5 · the snapshot

a snapshot is a bounded view, `CGVIEW\x01`: repeated u32 little-endian lengths, each followed by a canonical batch of at most 64 signals; it keeps each signal's network and proof bytes. absorbing accepts this view or a strict old tape. a view never carries local credit or intents: funding cannot arrive by gossip. `~/cyb/snapshot.graph` exports the graph as 128-byte records for [[tru]].

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-5.1 | positive | a snapshot of one book | it is absorbed by another | the link is served there with its network and proof |
| CY-MEM-5.2 | negative | a view carrying a local credit | it is absorbed | it is refused |

## CY-MEM-6 · local credit is a host act

bootstrap funding and verified settlement enter the book as typed local credit events, each with a bound reason; a retry of the same reason never mints twice; an overflow fails atomically. they never arrive from the wire. they assert no network issuance and no consensus.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-6.1 | positive | a credit | it is retried with the same reason | the balance rises once |
| CY-MEM-6.2 | negative | a credit that would overflow | it is applied | nothing changes |

## CY-MEM-7 · texts live in the book

the text of a particle is kept in the text archive `cyb/text-archive/1` of the same database. the old sidecar `~/cyb/particles.jsonl` is checked and imported once and its writer path retired; a retired sidecar never fills a missing archive. a failure to store a text fails the act that needs it before it is reported done.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-MEM-7.1 | positive | an old sidecar | the home is opened | every text resolves from the book, the sidecar is kept and closed |

## CY-MEM-8 · the file manager

placeholder. memory as a face: files with links as a table, tiles or a tree, over a terminal or a screen; a tap stands now on the file; the doctrine of the graph as a file system is [[cyb/parts/fs|fs]].
