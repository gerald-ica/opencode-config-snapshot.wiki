# Clone And Configure

This repository can be reused on another computer, but it is not plug-and-play. The published files preserve the source machine's paths and local service assumptions.

## 1. Clone the repository

```bash
git clone https://github.com/gerald-ica/opencode-config-snapshot.git
cd opencode-config-snapshot
```

## 2. Copy the published config into your local OpenCode paths

The snapshot was exported from:

- `~/.config/opencode`
- `~/.agents/AGENTS.md`

A typical setup on a new machine looks like:

```bash
mkdir -p ~/.config/opencode
mkdir -p ~/.agents
rsync -a opencode/ ~/.config/opencode/
cp shared-agents/AGENTS.md ~/.agents/AGENTS.md
```

## 3. Install the local dependencies you actually need

Depending on your use case, install or provide:

- OpenCode
- Node.js and `npx`
- Git
- LM Studio or another OpenAI-compatible local model endpoint
- Pencil desktop app if you want the `pencil` MCP
- GitNexus checkout if you want the `gitnexus` MCP
- the service behind the `paper` MCP URL

## 4. Edit machine-specific paths and URLs

Inspect `opencode/opencode.json` and change any references that still point at the source machine.

Typical examples:

- `/Users/wendyly/.agents/AGENTS.md`
- `/Users/wendyly/.config/opencode/OPENCODE.md`
- `/Applications/Pencil.app/...`
- `/Users/wendyly/.local/share/agent-skills/...`
- `http://127.0.0.1:1234/v1`
- `http://127.0.0.1:29979/mcp`

## 5. Verify before relying on the config

Useful checks:

```bash
test -f ~/.agents/AGENTS.md && echo "shared instructions installed"
test -f ~/.config/opencode/opencode.json && echo "OpenCode config installed"
curl http://127.0.0.1:1234/v1/models
curl http://127.0.0.1:29979/mcp
```

If your replacement services run elsewhere, use your own URLs instead.

## 6. Start small if needed

If you do not want to replicate the entire source environment, start with:

- `shared-agents/AGENTS.md`
- `opencode/OPENCODE.md`
- `opencode/opencode.json`

Then enable individual agents, commands, MCP entries, and skills one layer at a time.
