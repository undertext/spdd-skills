# Agent Skills: SPDD

Structured Prompt-Driven Development (SPDD) skills, packaged as a spec-compliant [Agent Skills](https://agentskills.io) catalog — installable into any repo without building or running a Go binary.

This repository builds on the original command content from [`gszhangwei/open-spdd`](https://github.com/gszhangwei/open-spdd), substantially reworked and restructured into a `core`/`optional` catalog of `SKILL.md` files, so any Agent-Skills-compatible tool can install the SPDD skills directly via [`npx skills`](https://github.com/vercel-labs/skills) — no `openspdd` CLI install/build step required.

## Installation

Install with [`npx skills add`](https://github.com/vercel-labs/skills):

```bash
# Install everything (core + optional)
npx skills add undertext/spdd-skills --all

# Install only the core pipeline
npx skills add undertext/spdd-skills --skill spdd-analysis spdd-reasons-canvas spdd-generate spdd-prompt-update spdd-sync

# Install only the optional skills
npx skills add undertext/spdd-skills --skill spdd-story spdd-code-review spdd-api-test spdd-reverse
```

Target a specific agent with `-a`:

```bash
npx skills add undertext/spdd-skills --all -a claude-code
```

To install a single skill, select it explicitly with `--skill <name>`:

```bash
npx skills add undertext/spdd-skills --skill spdd-analysis
```

## Core Skills

The core skills form a strict sequential pipeline: `spdd-analysis` → `spdd-reasons-canvas` → `spdd-generate` → `spdd-sync`. Each core `SKILL.md` states its predecessor/successor in the pipeline.

| Skill                 | Description                                       |
| --------------------- | -------------------------------------------------- |
| `spdd-analysis`       | Strategic analysis of requirements                 |
| `spdd-reasons-canvas` | Generate REASONS-Canvas structured prompts         |
| `spdd-generate`       | Generate code from structured SPDD prompt files    |
| `spdd-prompt-update`  | Update existing SPDD prompt with new requirements  |
| `spdd-sync`           | Sync code changes back to SPDD prompt files        |

## Optional Skills

The following skills are available as optional — not required for the core pipeline, but installable individually:

| Skill              | Description                                                                           |
| ------------------- | -------------------------------------------------------------------------------------- |
| `spdd-story`       | Decompose feature requirements into INVEST-compliant stories with acceptance criteria  |
| `spdd-code-review` | Review code against REASONS-Canvas, detecting intent drift and violations              |
| `spdd-api-test`    | Generate self-contained shell scripts with cURL commands for API testing               |
| `spdd-reverse`     | Reverse-engineer existing code into a REASONS-Canvas prompt for legacy onboarding      |

See [Installation](#installation) for the command to install all optional skills, or a single one, at once.

## Attribution

Originally based on command content from [`gszhangwei/open-spdd`](https://github.com/gszhangwei/open-spdd) (MIT License).

## License

MIT — see [LICENSE](LICENSE).
