# Snapshot Overview

## Source and transformation

The repository snapshot was built from:

- `~/.config/opencode`
- `~/.agents/AGENTS.md`

The original OpenCode setup used local symlinks for much of the skill and command tree. For publication, those symlinks were resolved so GitHub contains the real files instead of machine-only links.

## What the repository is

This is a source snapshot of a configured OpenCode environment. It is useful for:

- reviewing installed skills and local conventions
- auditing agents, commands, MCP definitions, and plugins
- reusing the published content as a baseline for another environment
- documenting the exact asset mix used on the source machine

If you want to reuse it on another computer, see [[Clone And Configure]].

## What the repository is not

This is not a fully portable install bundle. Some files still reference:

- absolute local filesystem paths
- local binaries
- local HTTP endpoints
- machine-specific services

Those references are preserved intentionally because this repo is a faithful snapshot.

## Key directories

- `opencode/agents/`: current first-party local OpenCode agents
- `opencode/agents-legacy-20260409-004339/`: imported legacy markdown agents
- `opencode/commands/`: command markdown files
- `opencode/skills/`: full installed skill tree
- `opencode/tools/`: tool registry and integration references
- `shared-agents/`: shared machine-level guidance
