---
name: nails-cron-tasks
description: In Nails apps, group closely related scheduled jobs into one parameterised console command and one cron task, with per-item error isolation.
---

# nails-cron-tasks

For closely related scheduled jobs, prefer one parameterised console command and one cron task over one class per job. Isolate each item in its own `try`/`catch`, so one failure does not stop the rest.

## When to use

Adding or changing a scheduled job in a Nails app: a cron task under `Cron\Task\`, or its console command.

## Steps

1. If several scheduled jobs do the same work for different items, write one console command that takes the item as a parameter, and one cron task that runs it.
2. In that task or command, loop over the items and wrap each item in its own `try`/`catch`. Log the failure and continue with the next item.
3. Report the failures at the end, so a partial run is visible.

## Stop

If a job is unrelated to the others, give it its own command and cron task. Do not force unrelated jobs into one parameterised command.
