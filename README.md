# skills

Personal Agent Skills, installable via `npx skills`.

## Available Skills

| Skill | Description | Source |
| --- | --- | --- |
| `tech-writing` | Write, revise, review, or illustrate technical articles, blog posts, algorithm tutorials, and engineering deep-dives with forward-only dependency, plain language, formal LaTeX math, full-step diagrams, and a DRY pass. | [skills/tech-writing/SKILL.md](skills/tech-writing/SKILL.md) |

## Install

### In a Project / Workspace

Run inside your target project directory:

```bash
npx skills add debidong/skills --skill tech-writing
```

This installs `tech-writing` into `.agents/skills/tech-writing/` and updates `skills-lock.json` at the project root.

There are two ways to share it with collaborators in that repository:

1. **Zero-config onboarding**: commit `.agents/skills/` to git. After `git clone`, everyone gets the skill right away without running an extra command.
2. **Keep the repo lean**: commit `skills-lock.json` only (without committing the skill files). After `git clone`, collaborators run `npx skills install` to restore the locked version.

### Globally (All Projects)

```bash
npx skills add debidong/skills --skill tech-writing -g
```

## Update

Update skills installed in the current project:

```bash
npx skills update
```

Update globally installed skills:

```bash
npx skills update -g
```
