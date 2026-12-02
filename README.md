# Eziclip skills

Agent skills for editing video with [Eziclip Studio](https://eziclip.com/ai) — a real multi-track
video editor that your AI agent drives over MCP. Rendering happens on your machine; your footage is
never uploaded.

## Where this lives

**This folder is published as a public repository: `github.com/Hello-ivan-c/eziclip-skills`** (MIT).
It is the only part of Eziclip that is open — the app, its source and the editing craft library stay
private. In the app's monorepo the source of truth is `packages/skills/`; it is mirrored to the
public repo with `scripts/publish-skills.sh` (see below). Do not edit the public repo directly.

## Install

```bash
npx skills add Hello-ivan-c/eziclip-skills
```

Pick the skills you want. Or install one by hand (Claude Code):

```bash
mkdir -p ~/.claude/skills/eziclip-video
curl -fsSL https://eziclip.com/skills/eziclip-video/SKILL.md -o ~/.claude/skills/eziclip-video/SKILL.md
```

## Skills

| Skill | |
|---|---|
| [`eziclip-video`](skills/eziclip-video/SKILL.md) | The editing workflow: watch, cut with a reason, preview, then export |
| [`eziclip-cli`](skills/eziclip-cli/SKILL.md) | Set up and script the `eziclip` CLI: sign-in, doctor, JSON output |
| [`eziclip-ad-creative`](skills/eziclip-ad-creative/SKILL.md) | Paid-social video ads that look like real branded creatives — points the agent at the studio's private `ad-creative` playbook |

## Connect the editor

The skills teach the workflow; the tools — and the craft library (editing, colour, sound, hook and ad-design knowledge from working professionals, served by `get_guide`) — come from Eziclip's MCP server:

- **Connector (Claude, ChatGPT, any remote-MCP client):** `https://mcp.eziclip.com/mcp`. Sign in
  to Eziclip when asked; the edits land in your open Studio (browser or desktop app).
- **CLI (headless, files by path):** `claude mcp add eziclip -- npx -y eziclip mcp` — see
  https://eziclip.com/ai/cli

This repo is also a Claude Code plugin (`.claude-plugin/plugin.json`, `.mcp.json` points at the
connector) and carries `server.json` for the official MCP Registry (`com.eziclip/studio`).

## Maintaining (monorepo side)

```bash
scripts/publish-skills.sh            # one snapshot commit of this folder → main of the public repo
```

`public/skills/*/SKILL.md` on eziclip.com are copies of `skills/*/SKILL.md` here; a test fails if
they drift.
