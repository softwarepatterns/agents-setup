# agents-setup

Catalog of agent skills, OpenCode agents, and reference documents.

### How to install skills

```bash
# Installs specific tagged skill
npx skills add 'softwarepatterns/agents-setup#external-references/v0.2.0' \
  -s external-references -y

# Installs latest skill
npx skills add softwarepatterns/agents-setup -s "external-references" -y
```

### How to list latest

```bash
# Via GitHub mirror (shorthand)
npx skills add softwarepatterns/agents-setup -l

# Via primary Forgejo (git URL)
npx skills add \
  ssh://git@forgejo.softwarepatterns.com:2222/softwarepatterns/agents-setup.git -l
```

### Update

```bash
# specific
npx skills update forgejo -y
# or all
npx skills update -p -y
```

## Using `gh skill` (GitHub CLI)

[`gh skill`](https://cli.github.com/) (preview) installs from **GitHub**
repositories. Use the **mirror**:

```bash
# List
gh skill install softwarepatterns/agents-setup

# Or skill@version form
gh skill install softwarepatterns/agents-setup forgejo@forgejo/v0.2.2 \
  --agent opencode \
  --scope project
```

## Mirrored

| Role | URL |
|---|---|
| Primary | https://forgejo.softwarepatterns.com/softwarepatterns/agents-setup |
| Mirror | https://github.com/softwarepatterns/agents-setup |

GitHub mirrors only the `main` branch. Use Github addresses for shorthand installs when using `npx skills` / `gh skill`.
