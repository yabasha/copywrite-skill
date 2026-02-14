# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains a single Claude Code skill defined in `SKILL.md`. A skill is a markdown file with YAML frontmatter (`name`, `description`) followed by instructions that Claude Code follows when the skill is invoked.

## Structure

- `SKILL.md` — The skill definition file. Contains YAML frontmatter for metadata and markdown body with the 8-step copywriting workflow.
- `references/` — Supporting reference files linked from SKILL.md:
  - `intake-questions.md` — Comprehensive 12-question intake interview template
  - `schwartz-awareness-levels.md` — Schwartz's 5 awareness levels + market sophistication scale
  - `hopkins-scientific-principles.md` — 7 scientific advertising principles with B2B SaaS examples
  - `platform-patterns.md` — Platform-specific patterns for LinkedIn, X, Instagram, YouTube, TikTok, Email, Blog/SEO, Landing Pages
  - `campaign-playbooks.md` — Launch campaign playbook + content calendar framework

## Skill File Format

```yaml
---
name: skill-name
description: Short description shown in skill listings
---

# Skill Title

Markdown instructions the agent follows when this skill is activated.
```

## Development

No build, lint, or test commands — this is a content-only skill package. Edit `SKILL.md` directly.
