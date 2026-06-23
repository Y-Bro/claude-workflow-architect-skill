# Usage Guide

How to drive the **Workflow Architect** skill day to day.

## 1. Install

```bash
git clone https://github.com/Y-Bro/claude-workflow-architect-skill.git

# User-level — available in every project
cp -r claude-workflow-architect-skill/workflow-architect ~/.claude/skills/

# Project-level — scoped to one repo
cp -r claude-workflow-architect-skill/workflow-architect .claude/skills/
```

Claude Code auto-discovers the skill from `workflow-architect/SKILL.md`. Confirm
it loaded by asking Claude to list available skills, or just start an
architecture request — it activates on its own.

## 2. Triggering it

The skill activates automatically when a request is architecture-shaped. You do
not need a slash command. Triggering phrases include:

- "Design an architecture for…"
- "How should I structure / build…"
- "What's the right design for…"
- "Should this be one agent or many? / Do I need a queue / vector DB / workflow engine?"
- "Review this design: …"

If it does not activate, prompt it explicitly: *"Use the workflow-architect
skill to design this."*

## 3. Choosing a mode

The skill defaults to **Hybrid**. Steer it by how you phrase the request.

| You want | Say something like | Mode |
|----------|--------------------|------|
| To learn the reasoning | "Teach me how to architect a rate limiter." | Socratic |
| A fast, complete derivation | "Just give me the architecture for an image pipeline." | Autonomous |
| A critique of your own design | "Review this design: <paste your design>." | Adversarial Reviewer |
| Guidance with minimal back-and-forth | (say nothing about mode) | Hybrid (default) |

You can switch mid-conversation: *"Switch to Socratic mode and walk me through
the information flow step."*

## 4. What each mode does

- **Socratic** — asks one question at a time, reviews your answer, corrects weak
  reasoning, and never reveals the full solution early. Best for learning.
- **Autonomous** — asks *and answers* its own questions and produces all 21
  artifacts in order. Best when you want the derivation handed to you.
- **Adversarial Reviewer** — challenges every component, step, state field,
  service, and abstraction in a design you already have. Best for trimming
  overengineering.
- **Hybrid** — asks at most three clarifying questions, then proceeds
  autonomously with explicit, labeled assumptions. Best default.

## 5. A typical session (Hybrid)

```
You:    Design a system that emails users a weekly digest of their activity.

Skill:  (asks up to 3 clarifying questions — e.g. scale, latency tolerance,
        existing email provider — or states assumptions if you skip them)

Skill:  Problem Restatement → Capability → Constraints → Assumptions →
        Observable Behaviors → Workflow → Information Flow → … →
        Architecture Options → … → Final Recommendation [confidence: …]
```

Every recommendation ends with a confidence rating
(`low` / `medium` / `high` / `very high`) and a one-line justification.

## 6. Getting the most out of it

- **Give real constraints.** Scale, latency, team size, cost, and compliance
  change the answer more than anything else. If you omit them, the skill assumes
  and labels them — but real numbers produce a sharper design.
- **Let it finish the chain.** The value is in deriving architecture *from*
  workflow and information. Asking it to "just pick a framework" defeats the
  purpose.
- **Use Adversarial mode on your own designs.** Paste an existing architecture
  and ask it to find what's unnecessary or misplaced.
- **For agentic systems**, it runs extra checks before recommending agents,
  graphs, vector DBs, durable engines, or memory — expect it to push back on
  "we need multi-agent" unless the failure boundaries justify it.

## 7. Reference files

| File | Read it when |
|------|--------------|
| `workflow-architect/SKILL.md` | The entry point — routing, core rules, modes. |
| `workflow-architect/references/derivation-framework.md` | You want the full 21 stages with formats. |
| `workflow-architect/references/modes.md` | You want the exact behavior of each mode. |
| `workflow-architect/references/agentic-checks.md` | Your problem involves agents, LLMs, or tools. |
