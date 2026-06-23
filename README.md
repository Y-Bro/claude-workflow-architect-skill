# Workflow Architect

A reusable [Claude Code](https://claude.com/claude-code) skill that turns any
software requirement — a PRD, feature request, system description, automation
idea, agent design, internal platform, or business process — into a
**first-principles architecture derivation**.

It refuses to start from frameworks, services, databases, agents, folders,
APIs, queues, orchestration engines, or code. Architecture is *derived*, not
*assumed*.

## The Derivation Chain

```
Problem → Capability → Constraints → Assumptions → Observable Behaviors →
Workflow → Information Flow → Information Lifecycle → Ownership → Decisions →
Failures → Boundaries → Workflow Diagram → Architecture Options →
Architecture Mapping → Fitness Functions → Implementation Plan →
Adversarial Review → Red Team Review → Compression → Final Recommendation
```

Implementation always comes last. The skill behaves like a rigorous principal
engineer: it teaches architectural thinking, challenges weak reasoning, and
removes unnecessary complexity.

## Operating Modes

| Mode | Use when | Behavior |
|------|----------|----------|
| **Socratic** | You want to learn | One question at a time; corrects your reasoning; never reveals the answer early. |
| **Autonomous** | You want it derived fast | Asks and answers its own questions; produces all 21 artifacts. |
| **Adversarial Reviewer** | You already have a design | Challenges every component, step, field, service, and abstraction. |
| **Hybrid** *(default)* | You want guidance, not a long Q&A | Asks ≤3 key questions, then proceeds with explicit assumptions. |

## Install

Copy the skill into your Claude Code skills directory:

```bash
# User-level (available in every project)
git clone https://github.com/Y-Bro/claude-workflow-architect-skill.git
cp -r claude-workflow-architect-skill/workflow-architect ~/.claude/skills/

# Or project-level (scoped to one repo)
cp -r claude-workflow-architect-skill/workflow-architect .claude/skills/
```

Claude Code auto-discovers the skill from its `SKILL.md` frontmatter. No extra
configuration is required.

## Usage

Just describe what you want to build and the skill activates automatically:

```
Design an architecture for a service that notifies users when markets resolve.
```

Steer the mode explicitly when you want a specific style:

```
Teach me how to architect a rate limiter.          → Socratic
Just give me the architecture for an image pipeline. → Autonomous
Review this design: <paste your proposed design>.    → Adversarial Reviewer
```

If you say nothing about mode, it runs **Hybrid**: at most three clarifying
questions, then a full derivation with explicit, labeled assumptions.

See **[USAGE.md](USAGE.md)** for a full guide — triggering, mode selection, a
sample session, and tips for getting the sharpest results.

## Repository Structure

```
claude-workflow-architect-skill/
├── README.md
├── LICENSE
└── workflow-architect/
    ├── SKILL.md                       # routing, 12 core rules, modes, confidence contract
    └── references/
        ├── derivation-framework.md    # the 21 stages, with formats and rules
        ├── modes.md                   # behavior contracts for the 4 modes
        └── agentic-checks.md          # extra checks + guardrails for agentic systems
```

`SKILL.md` stays lean and is always loaded; the `references/` files carry the
heavy detail and are read on demand (progressive disclosure).

## Design Principles

- Capability before workflow; workflow before architecture; architecture before
  implementation.
- Information is only state when it must survive a transition.
- Every component must be justified by a workflow or information need — or be
  removed.
- Prefer a loop over a graph, one agent over many, and rules over an LLM, until
  a constraint or failure mode forces otherwise.
- Every recommendation carries a confidence rating and a justification.

## License

[MIT](LICENSE) © Y-Bro
