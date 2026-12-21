---
name: nails-cron-tasks
description: In Nails apps, keep abstract base classes out of Cron\Task, and group related scheduled jobs into one parameterised command and one cron task with per-item error isolation.
---

# nails-cron-tasks

Nails cron discovery instantiates every class under `Cron\Task\*`. **Never place an `abstract` base class in that directory**, because discovery cannot instantiate it and the scheduler breaks.

For closely related scheduled jobs, prefer one parameterised console command and one cron task over one class per job. Isolate each item in its own `try`/`catch`, so one failure does not stop the rest.

## When to use

Adding or changing a scheduled job in a Nails app: a cron task under `Cron\Task\`, its console command, or a base class shared by cron tasks.

## Steps

1. Put shared cron task behaviour in a trait, or in a base class outside `Cron\Task\`. Do not add an `abstract` class under `Cron\Task\`.
2. If several scheduled jobs do the same work for different items, write one console command that takes the item as a parameter, and one cron task that runs it.
3. In that task or command, loop over the items and wrap each item in its own `try`/`catch`. Log the failure and continue with the next item.
4. Report the failures at the end, so a partial run is visible.

## Stop

If a job is unrelated to the others, give it its own command and cron task. Do not force unrelated jobs into one parameterised command. If the scheduler fails to start after a change under `Cron\Task\`, check for an abstract class there before changing anything else.

**Source.** Recorded in the archive repository.
