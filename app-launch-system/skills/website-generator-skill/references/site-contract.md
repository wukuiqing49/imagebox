# Website Output Contract

## Required files

- `index.html`: Product overview with a real screenshot, value proposition, features, use cases, and Google Play action.
- `privacy.html`: Confirmed privacy policy or a clearly labeled draft with unresolved fields.
- `support.html`: Confirmed support route, common questions, app version, and contact details.
- `styles.css`: Responsive, accessible styling with no external runtime dependency by default.
- `app.js`: Progressive enhancement only; core content must work without JavaScript.
- `robots.txt`, `sitemap.xml`, and `site.webmanifest`.
- `localization-status.yaml`: Locale, source, generation status, reviewer, and review date.

Create optional feature, use-case, pricing, terms, or blog pages only when supported by product data.

## URL model

Use the source locale at the root when only one locale exists. For multiple locales, use stable BCP 47 subdirectories such as `/en-US/` and `/ja-JP/`, include a language switcher, set matching `lang` and `dir` attributes, and emit reciprocal `hreflang` links plus `x-default`.

## Structured data

Use `SoftwareApplication` for the product and `Organization` only when the developer identity is verified. Add `FAQPage` only when the questions and visible answers are present on the page. Never add rating, price, offer, or review properties without matching verified content.

## Validation gates

- No unresolved template tokens.
- No broken local links or missing local media.
- Exactly one descriptive `h1` per page.
- Unique title and meta description per indexable page.
- Valid JSON-LD and manifest JSON.
- No horizontal scrolling at 320 CSS pixels.
- Interactive elements work by keyboard and expose accessible names.
