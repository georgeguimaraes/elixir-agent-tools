---
name: otp
description: Design and debug Elixir runtime concurrency, process state, and supervision. Use for GenServer, Supervisor, Task, Registry, ETS, process bottlenecks, and Broadway pipelines. Use oban for durable background jobs, retries, and scheduling.
---

# OTP

A GenServer serializes callbacks. Moving slow work to `handle_continue/2` still delays requests. Offload work when callers need a responsive server. Bound concurrency and decide what happens when capacity runs out.

`Task.Supervisor.async/2` links the caller. With `async_nolink/2`, `Task.await/2` can still exit on failure or timeout. In a GenServer, match results and `:DOWN` by reference. Clear monitors, reply to waiting callers and release capacity on each path.

Choose restart strategies from child dependencies. Identify how processes recover state, including ETS tables. A restart cannot undo completed side effects. A timeout can leave work running. Check completion before retrying.

Use Registry for dynamic local names. Avoid creating atoms from identifiers. In Broadway, distinguish failed messages from process crashes when choosing retry behavior.
