---
title: plan
tags: cy, spec, core
alias: cy plan, the plan, standing orders, cy/chroma/plan, cy/specs/chroma/plan
crystal-type: spec
crystal-domain: cyber
status: draft
---
# plan — the future

the plan is what the agent will do without being asked: schedules of [[cy/specs/soma|soma]] tasks. a schedule is a task input with the times it falls due; each time it falls due, one task is admitted under the attachment the schedule was made with. commands: `task schedule`, `task schedules`, `task enable` and `task due` of [[cy/specs/surface|surface]].

| command | prints |
|---|---|
| `task schedule FILE` | the schedule id; FILE is a schedule of [[soma]]'s kernel in JSON, at most 8 MiB |
| `task schedules` | a JSON array of schedules with their occurrences |
| `task enable SCHEDULE OCCURRENCE true\|false` | the occurrence as JSON |
| `task due [TIME]` | the tasks admitted for occurrences due at TIME, as JSON |

cy 0.1 has no daemon: occurrences are admitted when `cy task due [TIME]` runs — by hand, from cron or launchd — or while the [[cyb]] application is open. TIME is unix seconds, now by default.

its other half is [[cy/specs/log|log]]; the one view of both is [[cyb/parts/time|time]] in [[cyb]].

## CY-PLAN-1 · an occurrence runs once

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-PLAN-1.1 | positive | a schedule by alice with an occurrence due at T | `task due T` runs, is killed, runs again | `task list` holds exactly one task of that occurrence, alice's |
| CY-PLAN-1.2 | negative | the occurrence disabled with `task enable S 0 false` | `task due T` | no task is admitted for it |
| CY-PLAN-1.3 | negative | alice revoked | `task due T` | no task runs; `task schedules` still lists it |
