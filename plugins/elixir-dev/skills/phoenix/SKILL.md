---
name: phoenix
description: Build and debug Phoenix web interfaces and HTTP endpoints. Use for LiveView lifecycle and data loading, components, forms, routes, controllers, Plug, channels, and PubSub. Use ecto for changesets, queries, and persistence behind those interfaces.
---

# Phoenix

Both `mount/3` and `handle_params/3` can run on disconnected and connected renders. Load patch-dependent data in `handle_params/3`. Moving a query there does not remove the initial double load.

`assign_new/3` can reuse connection or parent assigns. It cannot carry arbitrary computations across the connection. Async work starts when connected. Capture only required values outside the closure. Reusing a `start_async/3` name ignores older results. Use `cancel_async/3` to stop the previous work.

Pass the caller's scope to custom queries. Authorize events and subscriptions. For recipient-specific broadcasts, intercept the event and apply current permissions in `handle_out/3` using the current channel socket.

Use a surviving monitor for cleanup that cannot depend on `terminate/2`. For signed webhooks, capture the original bytes with a scoped `Plug.Parsers` body reader. Handle chunking, size limits and read failures.
