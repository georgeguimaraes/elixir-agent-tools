---
name: oban
description: Build and debug durable background jobs with Oban and Oban Pro. Use for workers, job argument serialization, retries, scheduled or recurring jobs, uniqueness, batches, and workflows. Use otp for in-memory tasks and process supervision.
---

# Oban

Check the locked Oban version and configured engine. Ordinary jobs persist JSON args with string keys. Implement `perform/1` for `Oban.Worker` and `process/1` for `Oban.Pro.Worker`. A Pro `args_schema` casts persisted args to the worker struct.

Propagate required enqueue failures. If a write and its follow-up job must succeed together, use one database transaction and roll back on either failure. Make side effects safe to retry. Insert uniqueness cannot guarantee exactly-once execution.

Bound polling with a deadline. Oban 2.24 rolls back the attempt on snooze and increments `meta["snoozed"]`. Check earlier versions and other engines before relying on attempt counts.

## Pro workflows

Use `add_workflow` for known subworkflows. Dependents can wait for them. Use a graft to construct work at execution time. Supply the context it reads. Check recording settings and successful return values before consuming earlier results.

Run workflow integration tests in manual mode with the installed version's workflow helpers.
