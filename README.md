# Token-Save — Claude Code Skill

A skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that cuts token costs by **50-70%** when running multi-agent workflows.

## The Problem

Claude Code skills that spawn subagents (code reviews, audits, plan execution, etc.) default to using **Opus for every agent**. A single `/review-code` invocation spawns 6 parallel agents — all on Opus. A `/audit` can spawn 10+. The costs add up fast.

## The Solution

Token-Save introduces a **tiered model routing system**:

| Tier | Model | Use Case | Relative Cost |
|------|-------|----------|---------------|
| **Opus** | `claude-opus-4-6` | Root-cause analysis, critical debugging | 1x |
| **Sonnet** | `claude-sonnet-4-6` | Planning, reviewing, building — most work | ~0.3x |
| **Haiku** | `claude-haiku-4-5` | Mechanical tasks, verification, file search | ~0.05x |

When token-save mode is **ON**, each agent is spawned with the model matching its tier. When **OFF**, everything runs on Opus (default Claude Code behavior).

## How It Works

Three components work together:

```
~/.claude/skills/token-save/SKILL.md    ← The slash command (/token-save)
~/.claude/token-save-routing.json       ← Tier assignments (single source of truth)
~/.claude/CLAUDE.md                     ← Enforcement rule (checked on every Agent call)
```

1. **Routing config** maps skills to tiers (Opus / Sonnet / Haiku)
2. **CLAUDE.md enforcement rule** intercepts every `Agent()` call and applies the correct model
3. **`/token-save` skill** toggles the mode and displays the current routing

## Installation

### 1. Copy the skill

```bash
cp -r skill ~/.claude/skills/token-save
```

### 2. Copy the routing config

```bash
cp token-save-routing.example.json ~/.claude/token-save-routing.json
```

Then edit `~/.claude/token-save-routing.json` to list your own skills in the appropriate tiers.

### 3. Add the enforcement rule to CLAUDE.md

Add this block to the **top** of your `~/.claude/CLAUDE.md`:

```markdown
# Token-Save Mode (Agent Model Routing)

When spawning any Agent (subagent), check `~/.claude/token-save-mode` for `on`/`off`. If the file is missing, treat as `off`.

**When OFF:** Do not set the `model` parameter on Agent calls — let everything inherit Opus (default behavior).

**When ON:** Before every Agent tool call, look up the skill or task in `~/.claude/token-save-routing.json`:
1. If the agent is running a known skill, use the model from its tier (`opus`, `sonnet`, or `haiku`)
2. If the agent is a general-purpose explore/search agent, use `haiku`
3. If the agent is a general-purpose implementation/fix agent, use `sonnet`
4. If not found in the routing config, use the `default_when_on` value (`sonnet`)

This applies to ALL Agent calls — including agents spawned by skills, not just top-level invocations. Skills that already have their own token-save logic should defer to this global routing instead.
```

## Usage

```
/token-save          # Toggle on/off
/token-save on       # Enable token-save mode
/token-save off      # Disable (all Opus)
/token-save status   # Show current state
/token-save routing  # Show full routing table
```

## Customizing Tiers

Edit `~/.claude/token-save-routing.json` to assign your skills to tiers:

```json
{
  "tiers": {
    "opus": {
      "skills": ["systematic-debugging", "investigate"]
    },
    "sonnet": {
      "skills": ["review-code", "audit", "brainstorming"]
    },
    "haiku": {
      "skills": ["verification-before-completion", "simplify"]
    }
  },
  "default_when_on": "sonnet"
}
```

**Guidelines for tier assignment:**

- **Opus** — Tasks where wrong answers are expensive: debugging production issues, evaluating whether to accept/reject code review findings, root-cause analysis
- **Sonnet** — The workhorse tier: code reviews, planning, building, most skill-driven workflows
- **Haiku** — Mechanical work: file exploration, verification checklists, branch cleanup, simple formatting

You can also move skills between tiers conversationally:

> "Move brainstorming to opus"

Claude will update the routing config for you.

## How the Enforcement Works

The CLAUDE.md rule is the key innovation. Without it, the toggle file is inert — skills would need individual token-save logic (fragile, easily forgotten). Instead:

1. The rule is loaded into **every conversation** via CLAUDE.md
2. It applies to **all** Agent calls, including nested ones (agents spawned by agents)
3. Skills don't need any token-save awareness — the global rule handles it
4. Adding a new skill to routing is just editing the JSON config

## License

MIT
