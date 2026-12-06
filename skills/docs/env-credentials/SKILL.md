---
name: env-credentials
description: >
  Put credentials and environment settings under an `env/` directory. Use when adding, editing environmental secrets.
---

# Env Credentials

## What

An application keeps its per-environment settings and secrets in an
`env/` directory as sops-encrypted YAML. Each environment is one committed
`<name>.enc.yaml` file.

## Why

Previously, single root `.env` mixed environments and roles and many tools auto-loaded those files. Moving the secrets into thier own folder lowers risk.

## Where

Applies to any repo that stores environment secrets under
`env/`.

## Mental Model

**sops** - The common tool for managing encryption.
**plane** - banned word regarding environmental secrets. 

## Requirements

- **Directory per package.** e.g., `apps/<pkg>/env/`, `e2e/<pkg>/env/`.
- **One file per environment.** e.g. `<name>.enc.yaml` where name is `local`, `stable`, `release`, `prod`, etc.
- **Gitignored decrypted files** put a .gitignore in the `env/` folder that prevents any file that is not `*.enc.yaml` from being commited.

## Consequences

- Anyone relying on automated .env behavior needs to learn yaml.

## Alternatives

- **One root `.env.enc` for the whole repo.** Rejected: couples environments
  and roles, and one secret forces full-file decryption everywhere.
- **Committed plaintext `.env` per package.** Rejected: secrets in git.
- **Hand-maintained per-file age lists in docs.** Rejected: recipients belong in
  `.sops.yaml` creation rules; prose copies drift and mislead.

## Open Questions

None.

## Agent Instructions

When adding or editing environmental secret files, place them under a `env/` folder, one sops-encrypted `<name>.enc.yaml` per environment, committed.
