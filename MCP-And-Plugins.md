# MCP And Plugins

## OpenCode plugin configuration

The OpenCode config in `opencode/opencode.json` enables:

- `oh-my-openagent`

Additional plugin-specific settings are stored in:

- `opencode/oh-my-openagent.json`

## MCP configuration

The snapshot preserves three MCP entries:

- `pencil`
- `gitnexus`
- `paper`

### `pencil`

- type: `local`
- uses a local macOS Pencil app binary

### `gitnexus`

- type: `local`
- starts through a local Node-based GitNexus CLI path

### `paper`

- type: `remote`
- points to a local HTTP MCP endpoint

## Important caveat

These MCP definitions are preserved exactly as configured on the source machine. That means they may not work unchanged on another machine unless the same binaries, paths, and services exist.

## Related files

- `opencode/opencode.json`
- `opencode/OPENCODE.md`
- `shared-agents/AGENTS.md`
- `INVENTORY.md`
