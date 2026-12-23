---
name: create-skill
description: Use this skill when authoring, restructuring, or checking a skill.
---

# Create Skill

## What

A skill is set of instructions with relevant skills for agents.

## Why

To raise skill definition quality.

## Where

Applies to every skill meant for agents.

## Mental Model

**External Reference** — Files following the `external-references` skill, which
describe external information used to prevent web searches or lookups, or to hold
lessons learned from experimentation to prevent repeat behavior.

**Progressive disclosure** — The main skill may reference additional markdown files
in the same skill for more specific situations than the general case.

## Requirements

A SKILL.md MUST contain all the headings required by the spec-driven-design skill with a final heading of `## Agent Instructions`. Section meanings MUST follow the `spec-driven-design` skill. A section with nothing to say says `None`. Additional headings are permitted within this structure, but `Agent Instructions` is always last.

Agent Instructions explicitly gives the agent the general direction and the explicit commands to act. The agent instructions should be bounded and verifiable, with clear end conditions.

MUST apply the spec-precision skill; every sentence passes the removal test.

Structure:

```
./SKILL.md  # Entry point
./*.md  # Optional sibling markdown files links from SKILL.md as progressive disclosure.
./references/*.md  # Optional external information; uses external-references skill
./env/*.enc.yaml  # Optional environmental credentials or settings, encrypted with sops
./scripts/*  # Optional scripts for the agent using the skill
./assets/*  # Optional assets used by other parts of the skill
./README.md  # Optional description about the skill, not part of the skill itself

## Consequences

All skills are guided actions. All skills collect necessary knowledge.

## Alternatives

None.

## Open Questions

None.

## Agent Instructions

When the user asks for skill work, create and reorganize skills to
this standard. When an existing skill violates the standard, change its
structure. NEVER delete rules, rationale, or examples.
