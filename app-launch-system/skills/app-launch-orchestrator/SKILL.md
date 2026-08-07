---
name: app-launch-orchestrator
description: Coordinate the Android app launch pipeline across app analysis, website, SEO/GEO, ASO, and blog generation. Use when the user asks for a complete launch package, wants to decide which launch asset workflow to run, or needs an existing launch-output directory audited and resumed.
---

# Orchestrate an Android Launch Package

Coordinate the specialist skills through one shared `app-info.yaml` and one output manifest. Do not generate public content from unverified facts.

Read [../../references/review-policy.md](../../references/review-policy.md) before routing any public-facing work.

Run all deterministic commands from the `app-launch-system` root through `scripts/launch.py`; do not invoke skill-local scripts by relative path.

## Input resolution

1. Resolve the absolute Android project path from explicit user input. The source project may be outside the skill directory.
2. Find `app-info.yaml` in this order: explicit user path, `<app-launch-system>/launch-output/app-info.yaml`, then the project path only when the user explicitly asks for it.
3. If multiple candidates exist, report them and ask for selection.
4. If no valid metadata exists, run `$app-analyzer-skill` first.

## Task routing

- Analysis or metadata refresh: `$app-analyzer-skill`
- Official website: `$website-generator-skill`
- Search and AI-answer assets: `$seo-geo-generator-skill`
- Google Play listing: `$aso-generator-skill`
- Editorial content: `$blog-generator-skill`
- Complete launch package: run analyzer if needed, then website, SEO/GEO, ASO, and blog in that order.

## Shared output contract

Use `<app-launch-system>/launch-output/` by default. Keep the Android source project read-only:

```text
launch-output/
├── app-info.yaml
├── analysis-evidence.json
├── launch-manifest.yaml
├── website/
├── seo-geo/
├── aso/
└── blog/
```

Do not delete existing user files. Before overwriting an existing artifact, report the path and preserve files marked `reviewed` or `published`.

## State management

Create or update `launch-manifest.yaml` after every stage. Each stage must be one of `pending`, `running`, `completed`, `blocked`, or `skipped`. Set `blocked` when validation fails or required user information is missing. Keep the last error and validation timestamp.

Do not report the package as publishable unless `app-info.yaml` is valid, all requested stages are completed, all non-source locales are marked for review, and no blocking unknowns remain.

## Handoff

Return the output root, completed and blocked stages, validation commands and results, review-required items, and the exact next action. Never deploy, publish, upload, or modify external services without an explicit request.
