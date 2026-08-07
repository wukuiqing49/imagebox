---
name: blog-generator-skill
description: Generate evidence-based, localized blog strategy and publishable articles for Android apps from app-info.yaml. Use when creating product launch posts, feature education, tutorials, use-case articles, comparisons, release notes, editorial calendars, internal links, or multilingual blog content for utility, AI, B2B SaaS, image-processing, and productivity apps.
---

# Generate App Blog Content

Create useful editorial content that answers real user needs and supports product discovery without restating a store listing.

## Inputs

Require `app-info.yaml`. Accept a content goal, audience stage, target locales, article count, cadence, output format, and existing-site URL map. Default to one launch article, two evergreen use-case articles, and a 12-topic backlog.

## Workflow

1. Read `app-info.yaml` and separate verified facts from inferred positioning.
2. From the `app-launch-system` root, run `python scripts/launch.py validate-app-info <app-info.yaml>` and stop on errors.
3. Read [references/editorial-policy.md](references/editorial-policy.md).
4. Build topic clusters from target-user problems, supported features, and use cases. Assign one primary intent and one funnel stage to each topic.
5. Create `<output>/blog/content-plan.yaml` from `../../templates/blog-template/content-plan.yaml`.
6. Draft source-locale articles from `../../templates/blog-template/article.md`. Replace all placeholders and omit unsupported sections.
7. Add natural internal links to product, feature, support, and related article pages. Do not invent destination URLs.
8. Transcreate approved topics for each target locale. Adapt examples and query language while preserving product facts.
9. From the `app-launch-system` root, run `python scripts/launch.py validate-output <output>/blog` before reporting success.
10. Run the quality gates and return delivered paths, word counts, locales, source evidence, and items needing subject-matter or legal review.

## Article Requirements

- Answer the search or reader intent in the opening paragraph.
- Provide concrete steps, examples, limitations, and a proportionate call to action.
- Use screenshots only when their referenced screens match the article.
- Cite repository evidence in frontmatter `evidence`; do not expose internal paths in public prose.
- Label comparisons and benchmarks with method, date, and source. Omit them when proof is unavailable.
- Avoid generic AI filler, repetitive conclusions, fake quotations, fabricated statistics, and keyword stuffing.
- Never promise outcomes or imply platform endorsement.

## Localization

Keep one stable content ID across locales. Store articles at `<output>/blog/<locale>/<slug>.md`. Localize slugs, titles, metadata, examples, and calls to action, but preserve canonical product terminology. Mark unreviewed translations as `machine-draft` and never label them `published`.
