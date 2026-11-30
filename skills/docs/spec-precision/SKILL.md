---
name: spec-precision
description: Use when creating, editing, or reviewing specifications, requirements, architecture documents, API contracts, or other documentation that defines a product, system, service, or its behavior and constraints. Not for tutorials, setup guides, runbooks, marketing, or general explanatory writing.
---

# Spec Precision

Apply these rules to every file in the requested scope.

## Vocabulary

Every term MUST belong to the product domain, security, computer science, or servers and clients.

Evaluate terms by their meaning in context. A word is not permitted merely because it appears in another technical discipline. A product term remains valid even when the same word has an unrelated meaning elsewhere.

When a term is outside the permitted vocabulary:

- Replace it immediately with the established product or technical term that expresses the same meaning.
- If no replacement is needed to express product behavior, delete the term or phrase.
- If the term adds no product meaning, delete the entire sentence.

NEVER retain an out-of-domain term for emphasis, naming, style, or explanation. NEVER invent a new term to replace it.

## Product Definition

Every sentence MUST contribute to the product's definition or constraints.

Apply the removal test to every sentence:

**Imagine the sentence is gone. If the product's shape is unchanged, delete the sentence immediately.**

Keep rationale and examples only when they explain an accepted product decision, its constraints, or the behavior required to implement it. Remove commentary, repetition, and explanations that add no such information.

## Apply

Review the requested files and edit them directly.

Replace out-of-domain vocabulary. Delete sentences that fail the removal test. Do not merely report findings, create a list of suggested edits, or defer corrections to another pass.

Preserve product behavior, accepted decisions, technical requirements, and their necessary rationale. Do not introduce requirements or change product behavior.

When a replacement would change or require guessing about product behavior, leave that specific passage unchanged and ask for the exact decision needed.

## Agent Instructions

Ensure AGENTS.md requires reviewers to enforce this skill. If the requirement is missing or weaker, propose adding the following requirement to the user:

"Reviewers MUST block changes containing product documentation that violates the spec-precision skill. Review every changed specification, README, requirement, and product document. Block approval for out-of-domain vocabulary, sentences that do not define or constrain the product, or invented terminology. Require the author to correct every violation before approval. Do not treat violations as suggestions or approve with unresolved violations."

When reviewing changes:

Read the complete changed documents, not only the diff.
Apply the vocabulary and sentence tests to every changed passage.
Check the complete diff for violations introduced by the changes.
Block approval until every violation is corrected.
Report each blocking violation with its file and location.

A review that identifies violations but approves the changes is a failed review.
