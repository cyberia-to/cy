---
title: plan
tags: cy, spec, core
alias: cy plan, cy/chroma/plan
crystal-type: spec
crystal-domain: cyber
status: draft
---
# plan

the schedule: standing orders and deferred intents — the agent acting at three in the morning so the owner does not have to. in the first release plan is the schedules of [[cy/specs/soma|soma]] (`cy task schedule`, `due`, `enable`): each occurrence is admitted durably and run under the attachment it was scheduled with. the standing mining order of the [[cy/specs/body|body]] is the other seed. [[cy/specs/chroma/time|time]] reads plan forward as the future half of its screen.

## CY-PLAN-1 · a scheduled occurrence runs once

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-PLAN-1.1 | positive | an enabled schedule with a due occurrence | the robot runs | the occurrence is admitted once, even across a restart |
| CY-PLAN-1.2 | negative | a disabled occurrence | it falls due | nothing runs |
