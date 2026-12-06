---
name: create-skill
description: A skill is set of instructions with relevant skills for agents. Use this skill when authoring a skill, restructuring one, adding references or scripts, or checking a skill against the authoring standard.
---

# Create Skill

## What

A skill is set of instructions with relevant skills for agents.

## Why

Skills have become inconsistent in quality.

## Where

Applies to every skill meant for agents.

## Mental Model

- **External Reference** — Files following the `external-references` skill, which
describe external information used to prevent web searches or lookups, or to hold
lessons learned from experimentation to prevent repeat behavior.
- **Progressive disclosure** — The main skill may reference additional markdown files
in the same skill for more specific situations than the general case.

## Requirements

**Required headings.** A SKILL.md MUST contain all the headings required by the spec-driven-design skill with a final heading of `## Agent Instructions`. Section meanings follow the spec-driven-design skill. A section with nothing to say says `None`. Additional headings are permitted within this structure, but `Agent Instructions` is always last.

**Direction, not script.** Agent Instructions explicitly gives the agent the general direction and the explicit commands to act. The agent instructions should be bounded and verifiable, with clear end conditions.

**Wording.** MUST apply the spec-precision skill; every sentence passes the removal test.

Structure:

```
./SKILL.md  # Entry point
./references/*.md  # Optional external information; uses external-references skill
./env/*.enc.yaml  # Optional environmental credentials or settings, encrypted with sops
./scripts/*  # Optional scripts for the agent using the skill
./README.md  # Optional description about the skill, not part of the skill itself

## Consequences

- All skills are guided actions.
- All skills collect necessary knowledge.

## Alternatives

- **Enumerated procedures.** Rejected: a procedure cannot list every failure,
  and an unlisted failure leaves the agent without the goal it was pursuing.
  In the accountmaker sweep, the failures — lint ratchet caps, a review state
  of APPROVED while its body listed complaints, a rejected merge style — each
  required a decision no procedure listed.
- **Topic-indexed references.** Rejected: an agent opens a reference only when
  it recognizes the trigger; a topic gives it nothing to recognize.

## Open Questions

None.

## Agent Instructions

When the user asks for skill work, create and reorganize skills to
this standard. When an existing skill violates the standard, change its
structure. NEVER delete rules, rationale, or examples.
