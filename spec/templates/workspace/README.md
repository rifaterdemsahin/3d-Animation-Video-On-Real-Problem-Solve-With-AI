# What Will You Do in the Future with AI? · 3D animation video on a real problem, solved with AI

**Live workspace:** https://{{APP_NAME}}.fly.dev · [🧭 Framework](https://{{APP_NAME}}.fly.dev/framework) · [🔎 Research](https://{{APP_NAME}}.fly.dev/research) · [✍️ Script](https://{{APP_NAME}}.fly.dev/script)

## The problem

> *"What are you going to do in the future with AI?"*

We ask the AI this question. It interviews you, collects your **personal skills**, your **personal traits** and **what else you need** to survive and thrive in the AI age (capital, context, direction), reads the labour-market evidence, proposes kinds of work an *individual* can win, attacks its own proposals, and hands back an odds score plus a 90-day plan.

**Test case:** {{AUTHOR}}, who has changed roles several times in his career and loves building and fixing it: **Build → Fix → Adapt**.

## Format

Follows the *real problem solved with AI* format reverse-engineered from [Fatih Demirel's Trafiksiz İstanbul]({{SOURCE_URL}}): result first → brief → agents → diagnosis → competing options → artifact reveal → stress test → decision question. Full analysis: [`spec/reference/FORMAT_ANALYSIS.md`](spec/reference/FORMAT_ANALYSIS.md).

## What's here

| Path | What |
|---|---|
| [`spec/FRAMEWORK.md`](spec/FRAMEWORK.md) | The Survive & Thrive framework: 5-layer inventory, 6 archetypes, odds score, 10 odds-improvers, agent roles |
| [`public/framework.html`](public/framework.html) → `/framework` | Interactive self-assessment + AI interview prompt (browser-only, `localStorage`) |
| [`public/research.html`](public/research.html) → `/research` | Detailed research: WEF, ILO, Stanford, Yale/Brookings, PwC, McKinsey, Anthropic, Microsoft, LinkedIn, with labels and disagreements |
| [`spec/skills/{{SKILL_DIR}}/example/script-ours.json`](spec/skills/{{SKILL_DIR}}/example/script-ours.json) → `/script` | Script v1: 10 scenes, ~9:00 |
| `spec/skills/{{SKILL_DIR}}/example/script-competitor.json` → `/competitor` | Reference beat sheet (structure only) |
| `spec/` | Reusable video kit from [`{{GITHUB_OWNER}}/claude-duet`](https://github.com/{{GITHUB_OWNER}}/claude-duet/tree/main/spec) (`MASTER_SPEC.md`, workflow, templates) |
| `TODO-new-video.md` | Lines inherited from the kit that still describe the previous video |

## Quick start

```bash
npm start            # http://localhost:8080
npm run check        # syntax, seed JSON, templates, evals
fly deploy -a {{APP_NAME}}
```

## Honesty rules

Every number is labelled **SOURCED / ESTIMATED / DESCRIPTIVE / SELF-REPORTED**. The odds score is a self-assessment, not a prediction, and promises no job or income. Personal facts about Rifat stay `[CONFIRM]` until he signs them off.
