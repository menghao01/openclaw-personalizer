# OpenClaw Personalizer

A skill that guides users through configuring their OpenClaw agent's identity and operation layers via interactive conversation.

Chinese version: [README.zh-CN.md](README.zh-CN.md)

## What It Does

This skill walks users through creating the configuration files that make an OpenClaw agent uniquely theirs:

- `USER.md` - user profile, preferences, and context
- `SOUL.md` - the agent's core identity and personality
- `IDENTITY.md` - a quick-reference card for the agent
- `AGENTS.md` - behavior rules, memory management, and safety
- `HEARTBEAT.md` - optional health checks, added after real usage

The result is a living system that gets better every week through built-in self-improvement loops.

## Install

Place this repository in your local skills directory and keep the folder name as `openclaw-personalizer`.

If your environment supports git-based skill installation, you can also clone it directly:

```bash
git clone https://github.com/menghao01/openclaw-personalizer.git
```

## Usage

Typical prompts that should trigger this skill:

- "Help me set up my OpenClaw agent"
- "Configure my agent's personality"
- "I want to add a sub-agent for research"
- "Update my agent preferences"

The skill then guides the user through an interactive flow to build or update their configuration.

## How It Works

### Layer 1 - Identity

Defines who the agent is and who it serves:

- user profile and preferences
- agent name, role, and personality
- operating principles and relationships

### Layer 2 - Operation

Defines how the agent works and avoids mistakes:

- session startup routine
- memory and correction handling
- safety boundaries
- self-improvement evolution loop

### Key Insight

The model does not get smarter by itself. The context around it gets richer.

Every correction can be recorded in config files so the same mistake is less likely to happen again in future sessions.

## Included References

| File | Purpose |
|------|---------|
| `references/personalities.md` | Character-to-agent personality mapping |
| `references/principles.md` | Principle templates for common agent roles |
| `references/preferences.md` | User preference prompts and writing-style checklist |
| `references/examples.md` | Real-world configuration examples |

## Evals

`evals/evals.json` contains example prompts and expected behavior for basic validation of the skill's guidance flow.

## Directory Structure

```text
openclaw-personalizer/
|-- SKILL.md
|-- README.md
|-- README.zh-CN.md
|-- evals/
|   `-- evals.json
`-- references/
    |-- examples.md
    |-- personalities.md
    |-- preferences.md
    `-- principles.md
```

## Notes

- The skill is designed to work incrementally instead of forcing a perfect setup on day one.
- It prefers preserving existing configuration and updating only what the user asked to change.
- It supports generating content in the user's language while keeping the file structure stable.
