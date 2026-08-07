---
name: website-generator-skill
description: Generate a production-ready, responsive, localized official website for an Android app from a verified app-info.yaml and repository assets. Use when creating or refreshing an app product website, feature pages, privacy and support pages, localized web copy, app download calls to action, or a static launch site based on Android project facts.
---

# Generate an Android App Website

Build the actual product website from verified metadata and real app visuals. Do not create a marketing plan in place of working files.

## Inputs

Require `app-info.yaml`. Accept an Android project path, output directory, preferred framework, domain, and target locales. Default to a dependency-free static site based on `../../templates/website-template/`; reuse an existing project framework only when requested or already established.

## Workflow

1. Read all of `app-info.yaml`. Stop and report schema errors or a missing product name, description, source locale, and at least one verified feature.
2. Read [references/site-contract.md](references/site-contract.md).
3. Inspect every referenced logo and screenshot. Use actual app screens as primary visuals; do not invent UI or use unrelated stock images.
4. Copy the website template into `<output>/website`, replace every template token, and remove unused sections. Do not leave sample claims or broken assets.
5. Create source-locale pages first, then transcreate each requested locale under its BCP 47 path. Keep brand names, package names, URLs, and legal identifiers unchanged.
6. Add page metadata, canonical and alternate locale links, Open Graph data, JSON-LD, `robots.txt`, `sitemap.xml`, and a web manifest using confirmed URLs only.
7. Test keyboard navigation, contrast, responsive layouts, internal links, missing assets, structured data syntax, and text overflow at mobile and desktop widths.
8. Return the output path, locale list, validation results, and unresolved deployment values. Do not deploy unless explicitly requested.

## Content Rules

- Make the app name and actual interface visible in the first viewport.
- State a literal value proposition in the supporting copy and keep headings specific.
- Tie each feature claim to `features[].evidence`.
- Link the primary action to `googlePlayUrl`; render a non-clickable availability state when the URL is unknown.
- Include privacy and support pages. Include terms only when legal text or a policy owner is provided.
- Do not fabricate reviews, user counts, ratings, awards, certifications, customers, pricing, guarantees, or data practices.
- Use semantic HTML, visible focus states, descriptive alt text, and reduced-motion support.
- Avoid decorative gradients, nested cards, oversized empty hero areas, and visuals that obscure the app.

## Localization

Use the source locale as factual ground truth. Transcreate for local search intent and natural phrasing instead of literal translation. Preserve meaning and claim strength. Format dates, punctuation, numbers, and reading direction by locale. Mark every non-reviewed locale as `machine-draft` in `<output>/website/localization-status.yaml`.
