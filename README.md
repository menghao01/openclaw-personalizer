# OpenClaw Personalizer

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that guides users through configuring their OpenClaw agent's identity and operation layers via interactive conversation.

## What It Does

This skill walks you through creating the configuration files that make your OpenClaw agent uniquely yours:

- **USER.md** — Your profile, preferences, and context
- **SOUL.md** — Your agent's core identity and personality
- **IDENTITY.md** — Quick-reference card for your agent
- **AGENTS.md** — Behavior rules, memory management, safety
- **HEARTBEAT.md** — (Optional) Health checks, added after real usage

The result is a living system that gets better every week through built-in self-improvement loops.

## Install

```bash
# Install to your Claude Code skills directory
claude install-skill https://github.com/menghao01/openclaw-personalizer
```

Or manually:

```bash
# Clone into your skills directory
git clone https://github.com/menghao01/openclaw-personalizer ~/.claude/skills/openclaw-personalizer
```

## Usage

Once installed, trigger the skill by telling Claude Code:

- "Help me set up my OpenClaw agent"
- "Configure my agent's personality"
- "I want to add a sub-agent for social media"
- "Update my agent preferences"

The skill will guide you through an interactive conversation to build your configuration.

## How It Works

### Layer 1 — Identity

Defines **who** the agent is and **who** it serves:
- Your profile (timezone, role, preferences)
- Agent personality (name, character inspiration, principles)

### Layer 2 — Operation

Defines **how** the agent works and avoids mistakes:
- Session startup routine
- Memory management rules
- Safety boundaries
- Self-improvement evolution loop

### Key Insight

> The model doesn't get smarter — the context around it gets richer. That accumulated context is your real competitive moat.

Every correction you make gets recorded in config files, preventing the same mistake in all future sessions.

## Included References

| File | Purpose |
|------|----------|
| `references/personalities.md` | 11 character × role mappings with trait descriptions |
| `references/principles.md` | Principle templates for 6 common agent roles |
| `references/preferences.md` | Writing style, taboos, work habits checklist |
| `references/examples.md` | Real-world configs from 40-day tested setups |

## Directory Structure

```
openclaw-personalizer/
├── SKILL.md                  # Main skill definition
├── README.md                 # This file
├── evals/
│   └── evals.json            # Evaluation test cases
└── references/
    ├── personalities.md      # Character inspiration guide
    ├── principles.md         # Role-based principle templates
    ├── preferences.md        # User preference checklist
    └── examples.md           # Real-world config examples
```

## License

MIT
