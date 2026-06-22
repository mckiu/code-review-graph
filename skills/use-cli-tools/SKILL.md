---
name: use-cli-tools
description: Use code-review-graph tools through the local CLI instead of MCP in sandboxed or non-MCP environments.
argument-hint: "[task or tool name]"
---

# Use CLI Tools

Use the local `code-review-graph tool` command when MCP is unavailable or when an agent must execute graph tools through the shell.

## Local Invocation

- Prefer the local project entrypoint, not a global install:
  - `uv run code-review-graph tool ...`
  - Fallback: `python -m code_review_graph tool ...`
- Run from the repository root when possible.
- Pass `--repo .` unless the tool call already provides `repo_root`.

## Steps

1. List or inspect available tools when needed:
   - `uv run code-review-graph tool list`
   - `uv run code-review-graph tool describe query_graph`
2. Start with minimal context:
   - `uv run code-review-graph tool get_minimal_context --repo . --json '{"task":"review this change"}'`
3. For tools that support it, prefer `detail_level="minimal"` first and only escalate to `"standard"` if needed.
4. Run graph tools through JSON arguments:
   - `uv run code-review-graph tool query_graph --repo . --json '{"pattern":"callers_of","target":"foo","detail_level":"minimal"}'`
   - `uv run code-review-graph tool get_impact_radius --repo . --json '{"detail_level":"minimal"}'`
5. For build/update operations, use the same CLI tool path:
   - `uv run code-review-graph tool build_or_update_graph --repo . --json '{"full_rebuild":true}'`
   - `uv run code-review-graph tool build_or_update_graph --repo . --json '{"base":"HEAD~1"}'`

## Rules

- Use `code-review-graph tool <name>` instead of MCP tool calls.
- Use `--json` for arguments; use `--args-file` for large payloads.
- Keep outputs compact when possible; prefer tools that accept `detail_level="minimal"`.
- If the graph may be stale, run `build_or_update_graph` before deeper analysis.

## Examples

- Review changes:
  - `uv run code-review-graph tool detect_changes --repo . --json '{"base":"HEAD~1"}'`
- Explore architecture:
  - `uv run code-review-graph tool get_architecture_overview --repo . --json '{"detail_level":"minimal"}'`
- Trace tests:
  - `uv run code-review-graph tool query_graph --repo . --json '{"pattern":"tests_for","target":"pkg/module.py::func","detail_level":"minimal"}'`
