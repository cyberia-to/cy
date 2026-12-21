---
title: soma
tags: cy, spec, core, mind
alias: cy soma, the mind, cy mind, tasks, cy task
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# soma

soma answers questions with a model on the robot's own machine, as durable tasks: a task survives the process, is driven to an answer, and is owned by one neuron. the model runs through [[glia]]; the engine of tasks is [[soma]]'s kernel; cy and the [[cyb]] chat drive the same tasks in the same book.

## terms

- task — a question of one attachment, with the model, the workspace and the tools fixed when it is asked. it has a 64-hex id and a control revision, one up with every control.
- control — `cancel` or `steer`, naming the revision it acts on.
- workspace — the current directory of `cy task ask`, resolved to its canonical path.
- tool — a function the model may call, named with the hash of its schema: `workspace.read PATH` returns a file under the workspace; `text.hash TEXT` returns its hemera hash; `graph.query SCRIPT` runs an [[inf]] script over the book; `graph.link FROM TO` makes a link through [[cy/specs/voice|voice]] as an unasked act of [[cy/specs/ward|ward]]. a task calls only the tools of its list.

| parameter of `ask` | value |
|---|---|
| model | `SOMA_MODEL`, else the path in `~/cyb/model`, else glia's default |
| rounds | 32 model calls at most |
| budget | 100 000 instructions |
| session deadline | 600 s; the task stays when it passes |
| recall | at most 3 earlier exchanges of the same neuron |

## commands

| command | needs | prints |
|---|---|---|
| `task ask TEXT` | a control attachment and a model | stderr `task ID`, then the answer on stdout |
| `task list` | — | a JSON array of tasks |
| `task show TASK` | — | `{"task":…,"status":S,"observations":[…]}` |
| `task run TASK` | a control attachment | the answer |
| `task cancel TASK REV` · `steer TASK REV TEXT` | a control attachment | the control as JSON |
| `task recover` | a control attachment | the resumed admissions as JSON |
| `task submit FILE` | a control attachment | the task id; FILE is a full task input of [[soma]]'s kernel in JSON, at most 8 MiB |
| `task model TASK REV FILE` | a control attachment | the control as JSON; the model file for the rest of the task |
| `task context TASK REV FILE` | a control attachment | the control as JSON; FILE replaces the whole context manifest |
| `task prepared` | — | the admissions not yet placed, as JSON |

every `task` verb takes `--attachment ATTACHMENT` before it; the selected attachment is the default.

## CY-SOMA-1 · a task survives the process

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-1.1 | positive | `task ask` killed after its first model call | `task run ID` | the answer prints; `task show ID` has the same id and the same neuron |
| CY-SOMA-1.2 | positive | alice revoked after asking | `task list`, `task show ID` | both print; `task run ID` exits 1 |
| CY-SOMA-1.3 | positive | an empty home | `task list` | `[]`; no key file, no worker |

## CY-SOMA-2 · unknown work is not rerun

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-2.1 | negative | a tool call in flight when the process died | `task run ID` | stderr names the operation as unknown; status 1; the tool did not run again |
| CY-SOMA-2.2 | negative | a model that does not answer within 600 s | `task ask` | status 1; `task show` lists the task, not finished |

## CY-SOMA-3 · controls name their revision

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-3.1 | negative | a task at revision 2 | `task steer ID 1 "shorter"` | status 1, `stale control revision`; revision still 2 |
| CY-SOMA-3.2 | positive | a task at revision 2 | `task cancel ID 2` | status 0; `task show` status cancelled; revision 3 |

## CY-SOMA-4 · what is fixed at asking stays

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-4.1 | positive | a task asked by alice with model M | bob is selected and `SOMA_MODEL` set to N, then `task run ID` | the task runs as alice on M |

## CY-SOMA-5 · tools are a closed list

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-5.1 | positive | a file `note.txt` holding `42` in the workspace, a model that calls `workspace.read note.txt` | `task ask "what is in note.txt"` | the answer holds `42` |
| CY-SOMA-5.2 | negative | a model that calls `workspace.read ../secret` or a tool not on the list | the task runs | the call fails; nothing outside the workspace is read |

## CY-SOMA-6 · recall stays with its neuron

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-6.1 | positive | alice told the model "my cat is Tom" in an earlier task | alice asks "what is my cat's name" | the earlier exchange is in the model's context |
| CY-SOMA-6.2 | negative | bob said it | alice asks | it is not in the context |


## CY-SOMA-7 · the graph tools

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-7.1 | positive | a book with cat→dog, a model that calls `graph.query` for the links of cat | `task ask "what is linked from cat"` | the answer names dog |
| CY-SOMA-7.2 | positive | `signal = true` in `[unasked]`, a model that calls `graph.link question answer` | the task runs | a signal of the task's neuron holds the link |
| CY-SOMA-7.3 | negative | the default declaration | a model calls `graph.link` | the act is `pending`; nothing is linked until `neuron approve` |

## CY-SOMA-8 · manifests

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SOMA-8.1 | positive | the same input file | `task submit FILE` twice | one task |
| CY-SOMA-8.2 | negative | a context file of 8 MiB + 1 | `task context ID REV FILE` | status 1; the task is unchanged |

[[cy/specs/plan|plan]] schedules tasks · [[cy/specs/ward|ward]] admits their tool calls
