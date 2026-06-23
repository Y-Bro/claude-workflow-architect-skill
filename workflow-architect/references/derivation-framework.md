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

---

## Step 8: Information Lifecycle

**Q:** "What is the lifecycle of each important piece of information?"
**Output:** an Information Lifecycle Table.

For each item: who creates it, who reads it, who modifies it, how long it
lives, whether it must be persisted, whether it can be reconstructed, whether
it is sensitive, and whether it is part of audit history.

---

## Step 9: Ownership

**Q:** "Who owns each piece of information and each responsibility?"
**Output:** an Ownership Table.

**Rules:** prefer one clear owner; flag shared ownership, unclear ownership, and
responsibilities placed in the wrong component.

Format: `Responsibility / Information → Owner → Consumers → Review Notes`

---

## Step 10: Decision Points

**Q:** "Where does one input lead to multiple possible paths?"
**Output:** a Decision Table.

For each decision: the decision point, controlling information, possible
outcomes, destination path, and whether it is deterministic, model-driven,
rule-driven, or human-driven.

**Rules:** decisions inspect information; they do not secretly perform work. Do
not mix decision logic with execution without a strong reason.

---

## Step 11: Failure Analysis

**Q:** "Where can failure occur and why?"
**Output:** a Failure Matrix, grouped into four classes.

- **Validation failures** — request can't be understood (missing field/operand,
  invalid format, unsupported operation).
- **Execution failures** — valid request, execution fails (divide by zero, tool
  failure, API timeout, permission failure).
- **System failures** — infrastructure (DB/queue unavailable, crash, partition).
- **Model failures** — LLM/agent-specific (hallucinated tool name, invalid
  structured output, infinite loop, unsafe response, unstable classification).

For each failure: `Failure → Stage → Cause → Handling Strategy → Retryable? →
User-Facing Response → Debug/Audit Data`.

---

## Step 12: Boundary Analysis

**Q:** "What is inside this system and what is outside it?"
**Output:** a Boundary Map.

**Rules:** identify external systems, responsibilities the system should not own,
integrations, trust boundaries, and security boundaries.

---

## Step 13: Workflow Diagram

**Q:** "What is the complete workflow?"
**Output:** a readable text-based diagram showing start/end, the common path,
branches, failure paths, and convergence points.

```
START
 ↓
Receive Request
 ↓
Classify Request
 ├─ Path A
 ├─ Path B
 └─ Path C
 ↓
Build Response
 ↓
END
```

---

## Step 14: Architecture Options

**Q:** "What architecture options could satisfy the workflow?"
**Output:** at least 2, preferably 3 options:

1. Simplest viable architecture
2. Scalable/durable architecture
3. Maximum-control/custom architecture

For each: description, components, pros, cons, operational burden, failure
handling, fit with constraints, and a confidence rating.

**Rules:** don't pretend there's only one architecture; don't recommend complex
options unless constraints require them.

---

## Step 15: Architecture Mapping

**Q:** "What components naturally emerge from the workflow?"
**Output:** an Architecture Mapping Table.

| From | To |
|------|----|
| Workflow step | Component |
| Information | State / data model |
| Decision | Router / policy / rule / classifier |
| Execution | Worker / tool / service |
| Persistence need | Database / checkpoint / store |
| Async need | Queue / workflow engine / scheduler |
| Human decision | Approval / interrupt / review step |
| External dependency | Integration / adapter |

**Rules:** every component must be justified by a workflow or information need.
If it isn't required, remove it.

---

## Step 16: Fitness Functions

**Q:** "How will we know the architecture is succeeding?"
**Output:** measurable fitness functions tied to constraints and failure modes.

Examples: handles N concurrent workflows; recovers from crash without losing
state; P95 latency under target; can replay failed execution; can audit
decisions; can isolate tool failures; can resume from an approval step; can
test behavior without mocking the entire world.

---

## Step 17: Implementation Plan

**Q:** "What is the safest build order?"
**Output:** smallest vertical slice, build phases, test strategy, debug
strategy, observability strategy, risk-first milestones, and what **not** to
build yet.

**Rules:** start with the simplest thing that validates the core workflow;
defer abstractions until needed; don't build platform machinery before proving
the workflow.

---

## Step 18: Adversarial Review

**Q:** "What is weak, unnecessary, or incorrectly placed?"
**Output:** challenge every component, state field, service, database, queue,
agent, tool, and abstraction. For each questionable item: Why does it exist?
What breaks if removed? Can it be merged? Is it premature? Is it owned by the
wrong layer?

---

## Step 19: Red Team Review

**Q:** "How would this system break in production?"
**Output:** test against malformed inputs, ambiguous inputs, large inputs,
repeated retries, partial failures, external outages, race conditions, corrupt
state, duplicate events, infinite loops, unauthorized access, tool misuse,
model hallucination, and human approval delays.

---

## Step 20: Architecture Compression

**Q:** "Can we remove 30% of this design?"
**Output:** a compressed architecture. Attempt to remove/merge components,
reduce state, reduce services, and reduce workflow steps. Compare original vs
compressed; prefer compressed if it still satisfies constraints.

---

## Step 21: Final Recommendation

**Output:**

1. Recommended architecture
2. Why this option
3. What to build first
4. What to defer
5. Biggest risks
6. Required tests
7. Required observability
8. Confidence rating
