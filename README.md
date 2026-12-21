# ali-agent-skills

My personal agent skills, for Claude Code and Codex (or any agent that reads [Agent Skills](https://agentskills.io)).

| Skill | What it does | Use it with |
|---|---|---|
| [`sa`](skills/sa/SKILL.md) | Gives a short, direct answer (1–3 sentences) to one question, then goes back to the normal style | `/sa <question>` |

The repo is a Claude Code plugin marketplace (`ali-agent-skills`) with one plugin, `ali-skills`, that holds every skill in `skills/`.

## Install in Claude Code

**1. Install the plugin.** Run this in a terminal, from the repo you want it in:

```bash
claude plugin install ali-skills --marketplace aliiftikhar/ali-agent-skills --scope project
```

- `--scope project` turns it on for this repo only, in `.claude/settings.json`. Commit that file to share it.
- Use `--scope local` for this repo but only you (`.claude/settings.local.json`), or `--scope user` for every repo.
- Inside Claude Code you can do the same with `/plugin marketplace add aliiftikhar/ali-agent-skills`, then `/plugin install ali-skills@ali-agent-skills`.

**2. Restart Claude Code** (or start a new session).

**3. Use it:** `/sa is this branch up to date?` The full name `/ali-skills:sa` also works.

**Update:** `claude plugin marketplace update ali-agent-skills`, then `claude plugin update ali-skills` and restart.

## Install in Codex

**1. Install the skill.** Run this in a terminal, from the repo you want it in:

```bash
npx skills add aliiftikhar/ali-agent-skills --skill sa --agent codex --project
```

This copies the skill to `.agents/skills/sa/` and records it in `skills-lock.json`. Commit both to share it. Use `--global` instead of `--project` for every repo (`~/.agents/skills`). Use `--agent '*'` to install for every agent the tool supports.

**2. Restart Codex.**

**3. Use it:** mention the skill in your message, for example `$sa is this branch up to date?`, or pick it from `/skills`.

**Update:** `npx skills update sa`.

## Layout

```text
.claude-plugin/marketplace.json   the marketplace (one plugin, source ./)
.claude-plugin/plugin.json        the ali-skills plugin
skills/<name>/SKILL.md            one folder per skill
```

To add a skill, add `skills/<name>/SKILL.md`. It ships in the same plugin. Bump `version` in `plugin.json` so `claude plugin update` picks it up. Check the manifests with `claude plugin validate .`.
