---
name: elixir
description: Write and refactor idiomatic Elixir functions, modules, and data structures. Use for pattern matching, control flow, error handling, protocols, behaviours, and deciding whether a process is needed. Use otp for process design and supervision.
---

# Elixir

Check the locked dependency version in `mix.lock`. Read the relevant `usage-rules.md`, `usage-rules/` or source documentation under `deps/<package>/` when behavior depends on the version.

Use modules to organize functions. Introduce a process for concurrent work, state across calls or independent failure recovery.

Preserve each caller's return values and exceptions during refactoring. A failed `with` match returns the unmatched value unless an `else` clause handles it. A present `nil` bypasses the default in `Keyword.get/3`.

Test observable behavior with meaningful values and patterns. Isolate state per test where possible.

## Verification

Prefix every Mix command in a coding agent with `unbuffer`. If it is missing, report the prerequisite.

Use the project's pinned Elixir and OTP versions. Follow its contribution guide. Prefer existing check aliases and run any checks they omit.

1. Format changed files with `unbuffer mix format` and their paths.
2. Run `unbuffer mix compile --warnings-as-errors`.
3. Run affected tests with `unbuffer mix test`. Run broader tests for shared behavior or when the project requires them.
4. Run `unbuffer mix credo` with project flags when configured.

Fix failures you introduced. Rerun affected checks. Report commands, results and reasons for skipped or blocked checks.
