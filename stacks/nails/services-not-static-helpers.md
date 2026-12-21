---
name: nails-services-not-static-helpers
description: In Nails apps, put anything that orchestrates models, database queries, or other Nails services in a registered service. Keep Helpers for pure utilities and small value objects.
---

# nails-services-not-static-helpers

Anything that orchestrates Nails models, database queries, or other Nails services (`Input`, `View`, `Asset`, `Database`, and the rest) is a registered service. Register it in `application/services/services.php` and load it with `Factory::service()`. **Do not put that orchestration in a static `Helpers\*` class that calls `Factory::service()` or `Factory::model()` internally.**

A static helper that reaches into Factory hides its dependencies, and tests cannot swap them. A registered service is loaded the same way as every other Nails-managed class ([factory-not-new.md](factory-not-new.md)).

Keep `Helpers\*` for pure, stateless utilities and small value objects: string, date, or array handling, and objects that only hold data.

## When to use

Adding or changing application logic in a Nails app that reads or writes through models, runs database queries, or calls other Nails services, and choosing where that logic lives.

## Steps

1. Decide whether the logic is pure. If it only transforms its arguments and touches no model, query, or service, it may be a static method or a value object under `Helpers\*`.
2. If it orchestrates models, database queries, or other Nails services, create a service class and register it in `application/services/services.php`, copying the nearest existing registration.
3. Load the service with `Factory::service()`, not `new` ([factory-not-new.md](factory-not-new.md)).
4. If an existing static `Helpers\*` class calls `Factory::service()` or `Factory::model()` internally and this change touches it, move the orchestrating methods into a registered service.

## Stop

If the code is a pure utility or a small value object with no model, query, or service dependency, keep it in `Helpers\*`. Do not register a service that only wraps a pure function.

**Source.** Recorded in the archive repository.
