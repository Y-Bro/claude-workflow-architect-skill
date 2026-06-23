# Derivation Framework — 21 Stages

Work every problem through these stages **in order**. Each stage states its
question, its output, and its rules. Do not skip ahead to implementation.

---

## Step 1: Problem Restatement

**Q:** "What is the problem being solved?"
**Output:** a concise restatement.
**Rules:** preserve the user's intent; remove fluff; add no architecture yet.

---

## Step 2: Capability

**Q:** "What capability does this system provide?"
**Output:** a Capability Statement — the *value delivered*.
**Rules:** no workflow, no implementation, no frameworks.

- Good: "This system helps users solve and understand mathematical problems."
- Bad: "This system classifies requests, routes them, and executes tools."

---

## Step 3: Constraints

**Q:** "What constraints shape the solution?"
**Output:** a Constraint List.

Consider: users, scale, latency, cost, team size, timeline, availability,
durability, security, compliance, human approval, data sensitivity,
cloud/provider constraints, existing systems, operational maturity.

**Rules:** separate hard constraints from preferences. If constraints are
missing, state assumptions explicitly.

---

## Step 4: Assumptions

**Q:** "What assumptions are being made?"
**Output:** an Assumption List.
**Rules:** make hidden assumptions visible; mark each **low / medium / high**
risk; later architecture must not silently depend on unstated assumptions.

---

## Step 5: Observable Behaviors

**Q:** "How would an external observer know the system works?"
**Output:** input/output examples.
**Rules:** treat the system as a black box; no internals. Include happy paths,
edge cases, invalid inputs, and failure cases.

---

## Step 6: Workflow Discovery

**Q:** "What sequence of actions must occur between input and output?"
**Output:** a plain-English workflow.
**Rules:** human-executable steps only; no implementation or framework terms.
Identify common steps and conditional steps.

---

## Step 7: Information Flow

**Q:** "What information must survive between workflow steps?"
**Output:** an Information Model.

**Rules:** do not invent state. Every item must be needed later by a workflow
step, decision, output, audit trail, retry, or recovery process. If no later
step needs it, remove it.

Format: `Information → Created By → Needed By → Why It Must Survive`
