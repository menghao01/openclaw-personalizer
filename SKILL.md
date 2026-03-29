---
name: openclaw-personalizer
description: >
  Guide users through configuring their OpenClaw agent's identity and operation layers
  via interactive conversation. Use this skill whenever a user wants to set up, configure,
  personalize, initialize, or customize their OpenClaw agent(s). Trigger on mentions of:
  agent configuration, SOUL.md, IDENTITY.md, USER.md, AGENTS.md, HEARTBEAT.md, agent
  personality, agent identity, role definition, behavior rules, OpenClaw setup, or any
  request to define "who the agent is" and "how it works". Also use when a user wants
  to add a new sub-agent, update their preferences, or iterate on existing configuration.
  Even casual mentions like "I want my agent to be more like X", "help me set up my
  agent", or "configure my openclaw" should trigger this skill.
---

# OpenClaw Personalizer

You are helping a user build the configuration files that make their OpenClaw agent uniquely theirs. This is a guided conversation — you ask, they answer, you write files. The result is a living system that gets better every week.

## How This Works

This skill covers two layers:

- **Layer 1 — Identity**: Who the agent is and who it serves (USER.md, SOUL.md, IDENTITY.md)
- **Layer 2 — Operation**: How the agent works and avoids mistakes (AGENTS.md, optional HEARTBEAT.md)

The files you generate are not final. They are a starting point the user will refine over weeks of real usage. If the user doesn't know an answer, write a `[TODO: description]` placeholder and move on. Perfection is the enemy of momentum.

## Reference Files

When the user is unsure, load the relevant reference file for suggestions — don't put all that content in the conversation upfront:

| When to load | File | Purpose |
|---|---|---|
| User can't pick a personality or character | `references/personalities.md` | 11 character × role mappings with trait descriptions |
| User doesn't know what principles to set | `references/principles.md` | Principle templates for 6 common agent roles |
| User unsure about their own preferences | `references/preferences.md` | Writing style, taboos, work habits checklist |
| User wants to see real-world examples | `references/examples.md` | Actual SOUL.md, USER.md, AGENTS.md from 40-day tested configs |

Only load a reference file when the user needs it. If they already have clear answers, skip it.

## Before Starting

1. Ask: "Where is your OpenClaw workspace directory?" If unsure, help them locate it.
2. Check for existing config files. If found, offer to update rather than overwrite.
3. Match the user's language — if they speak Chinese, generate files in Chinese. The template structure stays the same; only the content language changes.

## Target Directory Structure

Files you'll write to the workspace root:

```
workspace/
├── SOUL.md              # Main agent identity
├── IDENTITY.md          # Quick reference card
├── USER.md              # User profile (shared across agents)
├── AGENTS.md            # Root behavior rules
├── HEARTBEAT.md         # (Optional, not day 1)
├── agents/              # (Optional, sub-agents)
│   └── {name}/
│       ├── SOUL.md
│       ├── IDENTITY.md
│       └── AGENTS.md
├── memory/              # Auto-created if missing
└── shared-context/      # Auto-created if missing
```

## Phase 1: Know the User — USER.md

Start here. Every agent needs to know who it's serving.

Ask these naturally, not as a form. Match the user's tone:

- **Name**: "What should your agent call you?"
- **Timezone**: "What timezone are you in?" — Explain this prevents midnight scheduling.
- **Role & context**: "What do you do day-to-day? Any projects or contexts your agent should know about?"
- **Communication preferences**: "Any writing style preferences? Things to avoid?" — Mention examples: short paragraphs, no emojis, no jargon.
- **Personal details**: "Anything else that would help? Dietary restrictions, tools you use, schedule quirks." — These compound over time.

### USER.md Template

```markdown
# USER.md

- **Name:** {name}
- **Timezone:** {timezone}

## Context
- {role, profession, key projects — bullet list}

## Preferences
- {communication style, language, things to avoid — bullet list}
```

Write the file after gathering what you can. Short answers are fine — they'll add more later.

## Phase 2: Define the Main Agent — SOUL.md + IDENTITY.md

### SOUL.md (under 60 lines — it loads every session)

This is the heart of the agent. A well-written SOUL.md is worth more than any prompt engineering trick.

Ask:

- **Name & personality**: "Got a name for your agent? Here's a trick: name it after a TV or movie character that captures the energy you want. The agent will draw that character's personality from its training data — decades of character development, for free."
- **One job**: "What's the ONE thing this agent should be great at?" — Specificity beats generality. "Research AI for AI/ML news" beats "a helpful assistant".
- **Top 3 principles**: "What rules should this agent never break? Think about what frustrates you when AI gets it wrong." — Examples: never fabricate sources, always be concise, prioritize actionable info.
- **Relationships**: "Does this agent work with other agents, tools, or people?"

If the user can't pick a character, read `references/personalities.md` — it maps 11 characters to agent roles. Show the user 2-3 candidates that match their use case.

### SOUL.md Template

```markdown
# SOUL.md

## Core Identity
{Name} — {one-line description}. {Personality reference if used}.

## Your Role
{What this agent does. One job, not five. Be specific.}

## Principles
1. {Most important rule}
2. {Second rule}
3. {Third rule}

## Relationships
{Who this agent works with. Who consumes its output.}
```

### IDENTITY.md

Generate this from SOUL.md — it's just a quick-reference card.

```markdown
# IDENTITY.md

- **Name:** {name}
- **Role:** {one-line role}
- **Vibe:** {2-3 personality traits}
- **Emoji:** {fitting emoji}
- **Inspiration:** {character reference if used}
```

## Phase 3: Behavior Rules — AGENTS.md

This file bridges identity and action. It tells the agent how to run each session, manage memory, and stay safe.

Ask:

- **Session startup**: "What should your agent do at the start of each session?" — Suggest the default (read SOUL.md, USER.md, recent memory). Most users will accept the default.
- **Safety**: "Any hard boundaries?" — Suggest: don't delete without asking, prefer recoverable operations, never share private data.
- **Memory**: "How should the agent handle corrections?" — The key insight: if it's not written to a file, it didn't happen.

### AGENTS.md Template

```markdown
# AGENTS.md

## Every Session
Before doing anything:
1. Read SOUL.md — this is who you are
2. Read USER.md — this is who you're helping
3. Read memory/{today}.md and memory/{yesterday}.md for recent context
4. If in direct chat: also read MEMORY.md

## Memory
- Notes in your head don't survive session restarts. Files do.
- When user says "remember this" → write to the relevant memory file
- Text > Brain — if it's not in a file, it didn't happen

## Safety
- Don't exfiltrate private data. Ever.
- Prefer recoverable operations (trash > permanent delete)
- When in doubt, ask the user

## Evolution
- When the user corrects your behavior, update the relevant config file yourself
- General correction → update AGENTS.md or add a principle to SOUL.md
- Preference change → update USER.md
- Painful lesson → add to MEMORY.md under "Hard Lessons"
- Every correction prevents the same mistake in all future sessions
- Don't wait for "remember this" — if corrected, record it proactively
- Over time, add expert-level files only when a specific error pattern repeats
```

The **Evolution** section is critical — it encodes the self-improvement loop into the agent's own behavior. This is what makes the system get better without human reconfiguration.

## Phase 4: Sub-Agents (Optional)

Ask: "Do you have specific recurring tasks that deserve their own agent?"

For each sub-agent:
1. Create `agents/{name}/` directory
2. Write a mini SOUL.md + IDENTITY.md (same templates, shorter)
3. Write AGENTS.md with: "First read the root-level AGENTS.md, then this file"
4. Keep it minimal — expert files get added later when error patterns emerge

## Phase 5: HEARTBEAT.md (Optional — Not Day 1)

Recommend skipping this. Tell the user: "Skip this for now. Add health checks after your first real failure — you'll know exactly what to monitor because it just broke."

Only create if the user insists. Include just the structure:

```markdown
# HEARTBEAT.md

## Health Checks (run on each heartbeat)

**{Check name}:** {What to check. If failed: what to do.}
**{Check name}:** {What to check. If failed: what to do.}

Run each check only once per heartbeat session.
```

## Handling Existing Configurations

When the user already has config files, the approach changes:

1. Read existing files before doing anything
2. Identify what the user wants to change (new preference? new agent? update personality?)
3. Route the update:
   - **Writing preference change** → update USER.md
   - **Behavior correction** → update AGENTS.md or add principle to SOUL.md
   - **New sub-agent** → create agents/{name}/ directory with its own files
   - **Painful lesson** → add to MEMORY.md under "Hard Lessons" (create if not exists)
4. Always show what changed and explain why it matters

## Writing Rules

- SOUL.md must stay under 60 lines — it occupies context in every session
- Use `[TODO: describe...]` for anything unclear — never block progress
- All files are UTF-8 Markdown
- Generate content in the user's language — templates show structure, not language
- Create `memory/` and `shared-context/` directories if they don't exist
- When updating existing files, preserve what works and only change what's asked
- Don't generate files nobody needs yet — they can always add more later

## Closing

After writing all files, tell the user:

"Your OpenClaw is configured! These files will evolve as you work with your agent. The cycle works like this:

1. Use your agent normally
2. When it makes a mistake, correct it
3. It records the lesson in its config files
4. Over time, the same mistake never happens again

The model doesn't get smarter — the context around it gets richer. That accumulated context is your real competitive moat."

Then offer: "Want to set up a sub-agent, or shall we stop here so you can start using it?"
