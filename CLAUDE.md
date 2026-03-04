# Retail & Product Showcase

A product-focused website for shops, brands, and makers to showcase and sell their products.

## Build Method

This blueprint supports two build paths:

| Path | Tool | How |
|------|------|-----|
| **IDE** | Claude Code, Cursor, Codex | Clone the template, follow the build prompt, deploy via `waymaker push` or Host |
| **Conversational** | Claude Desktop, Host Direct | Describe your business, AI builds + deploys via MCP `host_app_upload` |

Both paths produce the same output. The build prompt detects your environment and guides you accordingly.

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — sections, design spec, content requirements |
| `docs/02-working/prompts/active/` | Build prompt with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Build Website | `docs/02-working/prompts/active/phase-1-build-website.md` | todo |

## Sections Quick Reference

| ID | Name | Purpose |
|----|------|---------|
| hero | Hero Banner | Brand showcase with hero product and tagline |
| featured | Featured Products | 3-6 hero products with photos, names, and prices |
| categories | Product Categories | Browse by category with image tiles |
| story | Brand Story | The founder, origins, and what makes the brand unique |
| newsletter | Newsletter/Mailing List | Email capture with incentive (discount or early access) |
| contact | Contact & Social | Store location, hours, and social media links |

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | Black / dark text |
| Background | White / off-white / light grey |
| Accent | Brand accent colour |
| Headings | DM Sans / Manrope |
| Body | DM Sans / Manrope |
| Mood | Aspirational, clean, product-first |

## Critical Rules

- Mobile-first responsive design
- Semantic HTML (`nav`, `main`, `section`, `footer`)
- Performance: compress images, lazy load, minimal JS
- Accessibility: proper heading hierarchy, alt text, colour contrast
- SEO: meta tags, structured data, semantic markup
- Single-page layout with smooth scroll navigation
- Products are the stars — neutral backgrounds, consistent image sizing
- Link to external store (Shopify, Etsy, etc.) if available

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/website-retail-prd.md`
2. Open the build prompt: `docs/02-working/prompts/active/phase-1-build-website.md`
3. Follow the instructions for your build path (IDE or Conversational)
4. Update the YAML `status` field as you go: `todo` -> `in-progress` -> `review` -> `done`

## Quick Reference

| What | How |
|------|-----|
| Dev server | Open `index.html` in browser (IDE path) |
| Deploy | `waymaker push` or MCP `host_app_upload` |
| Design spec | See PRD — Design Specification section |
| Content needed | See PRD — Content Requirements section |
