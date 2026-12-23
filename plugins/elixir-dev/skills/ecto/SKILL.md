---
name: ecto
description: Design and debug Elixir persistence with Ecto. Use for schemas, changesets, queries, preloads, transactions, migrations, multi-tenancy, and data access through application contexts. Covers database query performance and connection pools.
---

# Ecto

Keep data access inside the owning context. Limit each changeset to fields the operation can change. Scope custom queries to the caller. Use database constraints to prevent cross-tenant references.

Check the locked Ecto version before changing transactions. In Ecto 3.13 and later, a `Repo.transact/1` function must return `{:ok, value}` or `{:error, reason}`. The error tuple rolls back the transaction. With `Repo.transaction/1`, returning that tuple alone commits. Use `Repo.rollback/1` to abort.

For concurrent SQL Sandbox tests, give each test its own collaborators. Use `Ecto.Adapters.SQL.Sandbox.allow/3` before another process queries through the owner's connection. Stop collaborators before the owner exits. Shared mode prevents concurrent tests.

Measure queue time before tuning pools. Each pool has `pool_size` connections. Random routing can queue a request while another pool has capacity.
