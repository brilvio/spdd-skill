# SPDD Skills

Agent skills for **Structured Prompt-Driven Development (SPDD)** using the REASONS Canvas methodology.

Skills follow the [Agent Skills](https://agentskills.io/) format and are installable via [skills.sh](https://skills.sh/).

## Install

Install all skills:

```bash
npx skills add brilvio/spdd-skill -y
```

Install a specific skill:

```bash
npx skills add brilvio/spdd-skill@spdd-reasons-canvas -y
```

Install globally (available in all projects):

```bash
npx skills add brilvio/spdd-skill -g -y
```

List available skills without installing:

```bash
npx skills add brilvio/spdd-skill --list
```

## Available Skills

| Skill | Description |
| ----- | ----------- |
| `spdd-story` | Decompose features into INVEST-compliant user stories |
| `spdd-analysis` | Analyze business requirements against codebase context |
| `spdd-reasons-canvas` | Generate REASONS-Canvas structured prompts |
| `spdd-generate` | Generate code from SPDD prompt files |
| `spdd-sync` | Sync code changes back to SPDD prompt files |
| `spdd-prompt-update` | Update existing SPDD prompts with new requirements |
| `spdd-api-test` | Generate cURL-based API test scripts |

## Workflow

```
spdd-story → spdd-analysis → spdd-reasons-canvas → spdd-generate → spdd-sync
                                                      ↓
                                               spdd-api-test
```

1. **spdd-story** — Break down a feature into scoped user stories
2. **spdd-analysis** — Enrich stories with domain context and strategic direction
3. **spdd-reasons-canvas** — Produce an implementation-ready structured prompt
4. **spdd-generate** — Generate code from the prompt
5. **spdd-sync** — Keep the prompt in sync after refactors
6. **spdd-prompt-update** — Evolve prompts when requirements change
7. **spdd-api-test** — Generate test scripts for API endpoints
