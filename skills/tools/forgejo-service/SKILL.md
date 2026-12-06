---
name: forgejo-service
description: >
  Use when configuring or understanding a Forgejo instance — its REST API,
  Actions, Packages, webhooks, mirrors, or markdown/Mermaid rendering — or when
  asking what a Forgejo service can do. Not for driving the forgejo CLI binary
  (that is forgejo-cli).
---

# Forgejo Service

## What

Forgejo is a self-hosted Github replacement.

## Why

- More control over workflow actions.
- Mermaid support.

## Where

Any forgejo service.

## Mental Model

- **RESTful API** Forgejo serves the web UI, a REST API under
  `/api/v1` (Swagger at `/api/swagger`), and Git over SSH and HTTPS. All three
  front the same store.
- **Workflows** Forgejo runs its own CI (`.forgejo/workflows/`), largely
  GitHub-Actions-shaped.
- **Package Registry** Forgejo hosts container and package registries
  beside the Git store; push/pull through the package client, not git.
- **Mermaid** A diagram format available as a three-tick type.
- **Issues** Can be interacted with via a personal access token or a workflow token.
- **Mirror** Forgejo can automatically mirror other repositories, and can push to another host (for example GitHub), including commits, tags, and releases.

## Requirements

None.

## Consequences

None.

## Alternatives

None.

## Open Questions

None.

## Agent Instructions

None. This skill is a container for shared forgejo service related knowledge.
