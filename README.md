# Tunee AI Music Generation Skill

Packages [Tunee AI](https://www.tunee.ai) text-to-music capability as an Agent Skill for Cursor, Codex, Claude Code, and 40+ other AI development tools.

## Features

- **Songs with lyrics**: Input lyrics + style description to generate full songs
- **Instrumental music**: Input style/scene description to generate instrumental/BGM
- **Lyrics writing guide**: Built-in guidance to help AI produce better lyrics

## Requirements

- **Python** 3.12+ (see [pyproject.toml](pyproject.toml))

## Installation

### Recommended: npx skills

```bash
# Project-level (default)
npx skills add https://github.com/tuneeai/skills

# Global
npx skills add https://github.com/tuneeai/skills -g

# Cursor only
npx skills add https://github.com/tuneeai/skills -a cursor

# Specify skill name (multi-skill repos)
npx skills add https://github.com/tuneeai/skills --skill free-music-generator
```

If you use a fork, replace `tuneeai` with your GitHub username or org.

### Manual Installation

```bash
git clone https://github.com/tuneeai/skills.git
# Copy skills/free-music-generator to one of:
# - ~/.cursor/skills/        (Cursor global)
# - ./.agents/skills/        (project-level)
```

## Configuration

1. Sign up at [tunee.ai](https://www.tunee.ai) and generate an API Key
2. Configure via one of (priority: CLI argument > env var):
   - **CLI argument**: `--api-key "your-access-key"` (for temporary use)
   - **Environment variable**: `TUNEE_API_KEY`

```bash
export TUNEE_API_KEY="your-access-key"
```

**Do not commit your API Key** to version control.

Optional: set **`TUNEE_API_BASE`** if Tunee documentation directs you to a specific API host (defaults match the bundled client).

## OpenClaw

OpenClaw loads [Agent Skills](https://docs.openclaw.ai/tools/skills)-compatible folders and can inject secrets per agent run via `~/.openclaw/openclaw.json`. Install this skill into your agent workspace `skills/` directory (e.g. `openclaw skills install …`), under `~/.openclaw/skills`, or add a path with `skills.load.extraDirs`—see [Skills](https://docs.openclaw.ai/tools/skills) and [Skills config](https://docs.openclaw.ai/tools/skills-config).

The `free-music-generator` skill declares `metadata.openclaw.primaryEnv` as `TUNEE_API_KEY`. Configure it under `skills.entries` (key matches the skill name `free-music-generator` unless you override with `metadata.openclaw.skillKey`):

```json5
{
  skills: {
    entries: {
      "free-music-generator": {
        enabled: true,
        // Prefer SecretRef or host env; plain string only for local testing
        apiKey: { source: "env", provider: "default", id: "TUNEE_API_KEY" },
        // Optional: set value if not already in process.env (only applied when unset)
        env: {
          // TUNEE_API_KEY: "paste-key-here",
        },
      },
    },
  },
}
```

**Docker sandbox**: Sandboxed runs do not inherit the host environment. If you use the agent sandbox, also define `TUNEE_API_KEY` in `agents.defaults.sandbox.docker.env` (or per-agent `agents.list[].sandbox.docker.env`). See [Sandboxing](https://docs.openclaw.ai/gateway/sandboxing).

## Quick Start

1. Install the skill and configure your API Key (env var or `--api-key`)
2. Describe your needs in chat (e.g. "Write a song about summer")
3. The AI runs the generation script and presents the result (share URL)

## Script Usage

Run from the repository root (or use paths relative to your skill install). Replace `<modelID>` with an id from `list_models.py`.

```bash
# Instrumental
python skills/free-music-generator/scripts/generate.py --title "Cafe Jazz" --prompt "Relaxing jazz piano" --model <modelID>

# With lyrics
python skills/free-music-generator/scripts/generate.py --title "Summer Song" --prompt "Upbeat pop" --lyrics "lyrics here" --model <modelID>

# With API Key (run list_models.py for available model IDs)
python skills/free-music-generator/scripts/generate.py --title "My Track" --prompt "..." --model <modelID> --api-key "your-key"

# Remaining Tunee credits (points balance)
python skills/free-music-generator/scripts/credits.py
```

| Parameter | Description |
|-----------|-------------|
| `--prompt` | Style, mood, or scene description (required) |
| `--lyrics` | Full lyrics (required for lyric mode) |
| `--model` | Model ID, required (run `list_models.py` for available IDs) |
| `--api-key` | API Key; falls back to env var if omitted |

Run `credits.py` to query remaining credits; it prints YAML to stdout (`credits:` contains the API `data` payload).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Supported Platforms

Cursor, OpenAI Codex, Claude Code, Antigravity, OpenClaw, Windsurf, and 40+ agents supported by [vercel-labs/skills](https://github.com/vercel-labs/skills).

## Links

- [Tunee](https://www.tunee.ai)

## License

MIT — see [LICENSE](LICENSE).
