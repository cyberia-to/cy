---
title: soma
tags: cy, spec, core
alias: cy soma, the mind, tasks, cy task
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# soma

soma is the mind of the agent: durable tasks a model works through with tools, over the book, on the robot's own silicon. nobody reads the questions: the weights are the robot's and the compute is the robot's. soma calls the model through [[glia]]; the execution, budgets and recovery of a task are the engine of [[neuron]]; soma composes them for cy, and both faces — `cy task` and the application's chat — drive the same body.

## the task

a task belongs to one neuron: it is admitted under the attachment and revision captured when it was asked, and it carries its model, its context, its tools and its budget. it has an id and a revision; it is data and never a new subject. a task is driven to an answer, may spawn child operations (model calls, tool calls), and ends in a terminal application result together with a terminal engine record.

| command | what it does | needs a key |
|---|---|---|
| `cy task ask TEXT` | pin the configured model and workspace, admit a task, drive it | yes |
| `cy task submit INPUT.json` | admit a task from a full input manifest | yes |
| `cy task run TASK` | resume known runnable work | yes |
| `cy task cancel TASK REV` | cancel at the exact control revision | yes |
| `cy task steer TASK REV TEXT` | add guidance at the exact revision | yes |
| `cy task model TASK REV PATH` | change the model of a task | yes |
| `cy task context TASK REV FILE` | replace the full context manifest | yes |
| `cy task schedule FILE` · `due TIME` · `enable SCHEDULE OCCURRENCE true\|false` | standing orders | yes |
| `cy task recover` | resume durable admissions after a crash | yes |
| `cy task list` · `show TASK` · `schedules` · `prepared` | read | no |

every command takes `--attachment ID`; the selected attachment is the default.

## CY-SOMA-1 · a task survives the process

a task, its charges and its unknown attempts survive restart. reopening places a fresh worker generation and fences the previous one; it keeps the budget already spent and never raises it. merely reading tasks creates no key, places no worker and spends no budget.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-1.1 | positive | a task half done | the process restarts and runs it | it completes with the same id and the same subject |
| CY-SOMA-1.2 | negative | a reopened task | a larger instruction budget is asked | the budget stays as it was |
| CY-SOMA-1.3 | positive | the attachment revoked | tasks are listed and shown | they are readable; none can run |

## CY-SOMA-2 · unknown work is never rerun

`run` and `recover` never re-enqueue a model or tool attempt left unknown by an earlier process. an unresolved operation, or the end of the session deadline, exits with a non-zero status and keeps the task for inspection and reconciliation.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-2.1 | negative | a tool call in flight when the process died | the task is run again | the call is reported unknown and not repeated |

## CY-SOMA-3 · controls are exact

cancel, steer, model and context name the control revision they act on and fail on any other. a task with a terminal result is not steered; a follow-up task is asked instead. an input file is at most 8 MiB and decoded with the owner schemas; syntax is checked before any effect.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-3.1 | negative | a stale revision | the task is steered | it fails and the task is unchanged |
| CY-SOMA-3.2 | positive | the same submit sent twice | it is admitted | one task exists |

## CY-SOMA-4 · what is pinned at admission stays

the model, the context, the workspace and the attachment are fixed when a task is admitted. selecting another neuron, choosing another model or changing the workspace afterwards does not retarget queued work. the model chosen for new tasks is `SOMA_MODEL`, else the file named in `~/cyb/model`, else the default model of glia. the workspace of `ask` is pinned by H(canonical root path); its files are read as observed input, with an optional exact hash check.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-4.1 | positive | a queued task of neuron A on model M | B is selected and model N chosen | the task runs as A on M |

## CY-SOMA-5 · tools are a closed list

a task calls only the tools of its list, each named with its schema hash; any other name or schema fails the call. the first release has two: `workspace.read` reads a file under the pinned workspace root, and `text.hash` hashes a text. a console grant never becomes a tool grant.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-5.1 | positive | a model that calls `workspace.read` on a file | the task runs | the answer contains the file's content |
| CY-SOMA-5.2 | negative | a model that calls an unlisted tool | the task runs | the call fails and nothing outside the list runs |

## CY-SOMA-6 · bounds

a headless driving session lasts at most ten minutes; a model call has its own pinned deadline and token and output bounds; the inference deadline is cooperative and does not preempt the GPU. a body of the application holds at most 64 active owners, 32 queued commands and 64 presentation events.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-6.1 | negative | a task that outruns the session | the deadline passes | the command exits non-zero and the task is kept |

## CY-SOMA-7 · an answer is final only when both records say so

streaming text is provisional. an answer is complete when the application result and the engine's terminal record both exist; an observed answer alone is not reported as a finished invocation.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-7.1 | negative | text streamed, engine record missing | the task is shown | it is not shown as complete |

## CY-SOMA-8 · recall is pinned to its subject

before asking the model, soma recalls past exchanges by concept overlap with the question, at most three, from the captured subject and network or from legacy local observations labelled as such. a completed task stays recallable even when its question-and-answer links were not projected into the graph.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-8.1 | positive | a fact said only in an earlier exchange of the same neuron | a question needs it | the fact is in the model's context |
| CY-SOMA-8.2 | negative | the fact said by another neuron | the question is asked | it is not recalled |

## CY-SOMA-9 · the answer enters the graph as an act of its own

linking question, answer and concepts into the book is a separate act of [[cy/specs/chroma/voice|voice]], admitted by ward under the captured attachment; it is not the receipt of the task's completion. a denied or interrupted projection leaves the task complete.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-9.1 | positive | a completed task | its projection is denied | the task stays complete and recallable |

## open

- tools beyond the two: the graph through inf, links through voice, other runtimes through ward.
- the four loops of soma (perception-action, homeostasis, attention, market) as rune programs.
- the soul as the file that names the model and what may be done unasked.
