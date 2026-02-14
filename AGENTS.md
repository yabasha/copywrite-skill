# AGENTS.md

This file provides guidance to AI code assistants when working with this repository.

## Overview

This repository contains a single AI assistant skill for B2B SaaS startup copywriting. The skill is defined in `SKILL.md` — a markdown file with YAML frontmatter (`name`, `description`) and an 8-step copywriting workflow in the body.

## Structure

```
copywrite-skill/
├── SKILL.md                                     # Main skill definition (8-step workflow)
├── CLAUDE.md                                    # Instructions for Claude-based assistants
├── AGENTS.md                                    # This file — instructions for all AI assistants
├── README.md                                    # Project documentation
└── references/                                  # Deep reference material linked from SKILL.md
    ├── intake-questions.md                      # 12-question intake interview template
    ├── schwartz-awareness-levels.md             # Schwartz's 5 awareness levels + market sophistication
    ├── hopkins-scientific-principles.md          # 7 scientific advertising principles (B2B SaaS)
    ├── platform-patterns.md                     # Platform rules for 8 channels
    └── campaign-playbooks.md                    # Launch playbook + content calendar framework
```

## How the Skill Works

When activated, the agent follows an 8-step sequential workflow:

1. **Intake Interview** — Ask the user 8-12 questions (from `references/intake-questions.md`) about product, audience, competitors, stage, voice, platform, and goals. Ask 3-4 at a time. Skip already-answered questions.
2. **Competitor Positioning** — Analyze competitor messaging, find gaps, name the user's unique mechanism.
3. **Awareness Diagnosis** — Classify audience using Schwartz's 5 awareness levels and market sophistication scale (1-5) from `references/schwartz-awareness-levels.md`.
4. **Hooks & Headlines** — Produce 2-3 variants (A, B, C) matched to awareness level. Apply Hopkins' specificity rules.
5. **Body Copy** — Write using long-form (hook→agitate→mechanism→proof→offer→CTA) or short-form (hook→value→proof→CTA) templates.
6. **CTA** — One CTA per piece, matched to awareness level, risk-free, imperative verbs.
7. **Platform & SEO** — Apply platform constraints from `references/platform-patterns.md`. Add SEO optimization for blog/landing page content. Suggest visual direction when relevant.
8. **Review & Tighten** — Run the checklist in SKILL.md Step 8. Cut 20%.

## Editing Guidelines

- This is a **content-only** package — no build, lint, or test commands.
- Edit `SKILL.md` directly for workflow changes.
- Edit files in `references/` for framework or platform detail changes.
- Keep `SKILL.md` under 3,000 words. Move detailed content to `references/`.
- Use imperative tone throughout — no "you should", "you can", "you might".
- Every claim or principle must include a concrete B2B SaaS example.
- Maintain the YAML frontmatter format: `name` and `description` fields are required.

## Key Conventions

- **Variants**: Always produce 2-3 options for headlines/hooks, never a single option.
- **Specificity**: Numbers, names, and concrete details replace adjectives everywhere.
- **One idea per piece**: Never split the reader's attention across multiple messages.
- **Platform-native**: Respect each platform's length limits, format rules, and CTA patterns.
- **Proof-backed**: Every claim needs a mechanism ("because..."), metric, or testimonial.
- **Interview first**: Never write copy without completing the intake interview.
