# Claude Toolkit

Scripts, skills, and tools for Claude Code — shared across the Xeno engineering team.

## Quick Setup

### Token Usage Dashboard

See your 7-day and 30-day Claude Code token consumption (the `/stats` command only shows the current session).

```bash
curl -fsSL https://raw.githubusercontent.com/Deepti0512/claude-toolkit/main/scripts/token-usage-setup.sh | bash
```

After setup, type `tokens` in any terminal to refresh the dashboard.

## Repository Structure

```
claude-toolkit/
├── scripts/          # One-command setup scripts (curl | bash)
├── skills/           # Custom Claude Code skills (.md)
└── tools/            # Utilities and helpers
```

## Contributing

Add your scripts to the relevant folder and update this README with usage instructions.
