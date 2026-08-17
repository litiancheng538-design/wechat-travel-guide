# WeChat Travel Guide

An evidence-based travel-planning skill for family trips, road trips, city breaks, and phone-friendly WeChat guide artifacts.

## What it does

- Collects the minimum traveler and trip details needed for a safe plan.
- Searches current official and reputable sources for schedules, reservations, route times, hotels, food, and image provenance.
- Optimizes the route for age, walking tolerance, weather, driving time, and hard return deadlines.
- Produces a practical itinerary with hotels, meals, booking checklists, uncertainty labels, and source credits.
- Can deliver a mobile PDF and a WeChat long image when the runtime supports document and image generation.

## Install

The repository currently keeps `SKILL.md` at the repository root. Choose one of the commands below.

### GitHub CLI (official)

Install for Codex at user scope:

```bash
gh skill install litiancheng538-design/wechat-travel-guide SKILL.md --agent codex --scope user
```

Install for Claude Code instead:

```bash
gh skill install litiancheng538-design/wechat-travel-guide SKILL.md --agent claude-code --scope user
```

The `gh skill` command requires a recent GitHub CLI. After installation, restart the agent so it reloads the skill.

### Cross-agent installer

The `npx skills` installer supports Codex, Claude Code, Cursor, and other agents:

```bash
npx skills add https://raw.githubusercontent.com/litiancheng538-design/wechat-travel-guide/main/SKILL.md --global --agent codex --yes
```

For Claude Code:

```bash
npx skills add https://raw.githubusercontent.com/litiancheng538-design/wechat-travel-guide/main/SKILL.md --global --agent claude-code --yes
```

### Manual installation

If neither command is available, create a folder named `wechat-travel-guide` inside the agent's user skills directory and copy `SKILL.md` into it. For Codex this is usually `~/.codex/skills/wechat-travel-guide/SKILL.md`; for Claude Code it is usually `~/.claude/skills/wechat-travel-guide/SKILL.md`. Restart the agent after copying.

Only install skills you have inspected. A skill is executable guidance for an agent and can include scripts or external-tool instructions.

## Repository description

> Create evidence-based, family-friendly travel plans and WeChat-ready guide artifacts with verified sources, real image credits, route optimization, hotel and food recommendations, and mobile-friendly layouts.

## Suggested GitHub topics

`travel-planning` `family-travel` `road-trip` `wechat` `itinerary` `travel-research` `pdf-generation` `trip-planner`

## Design principles

The skill treats current travel facts as research claims, not background knowledge. It prefers primary sources, labels route times as estimates, never fabricates availability or prices, and keeps the final guide readable on a phone.

## Privacy and publishing checklist

Before making a public repository, remove personal names, phone numbers, exact home addresses, private booking details, API keys, local Windows paths, and downloaded images whose reuse rights are unclear. Keep source URLs and credits for public example images. The example trip should use fictional or already-public traveler details.

## License

MIT. See `LICENSE`.
