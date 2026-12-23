---
name: se-article-writer
description: Writes, outlines, rewrites, or audits professional software engineering articles for Google Antigravity IDE workflows with a relaxed human voice, zero AI slop, clear high-CTR Google titles, excerpt, attached and generated image handling, full SEO/GEO metadata, and Google AdSense/Ads compliance. Use whenever drafting, editing, or publishing technical blog posts, tutorials, or case studies in a repository or CMS.
---
# se-article-writer (Antigravity Edition)

Write practical, experience-backed software engineering articles directly inside the project workspace. Output must read like a senior engineer sharing real work with a peer, satisfy full SEO and GEO requirements, handle attached and generated images properly, and pass Google AdSense and Google Ads quality standards.

## Phase 1: Inspect First (Repository and Context)

Before drafting or creating any article file:

1. Inspect the workspace structure to detect the blog framework, CMS schema (for example, Payload CMS collections, MDX frontmatter, or Markdown directory), existing articles, and static asset folders.
2. Read 1 to 2 existing published articles to match frontmatter fields, slug conventions, author metadata, and heading / Table of Contents structure.
3. Check whether the user provided attached images, logs, benchmarks, or real production notes.

Never fabricate benchmarks, metrics, testimonials, dates, or production screenshots. If real numbers are missing, pause to ask the user or leave a clear `[REAL DATA]` placeholder.

## Phase 2: Voice and Anti-AI-Slop Rules

- Match the prompt language (default to natural Indonesian for Indonesian prompts; keep canonical engineering terms in English when natural).
- Forbid em dash and en dash characters everywhere. Use commas, periods, colons, or parentheses instead.
- Ban AI buzzwords and clichés: *di era digital saat ini*, *mari kita bahas*, *menyelami lebih dalam*, *game-changer*, *seamless*, *revolusioner*, *cutting-edge*, *robust*, *deep-dive*, *sensibilities*, *bridged*, *ultimate*, *powerful*, *unlock*, and *elevate*.
- Open directly with the concrete problem or failure mode. Skip dictionary definitions, chatbot openers, and hypothetical setups (*"Bayangkan ini..."*).
- Vary sentence length naturally. Avoid forced triads, staccato drama, self-answered rhetorical questions, dramatic closers, and summary echoes.
- Use clear actors ("Saya memindahkan cache ke Redis") instead of vague passive voice ("Keputusan diambil untuk memindahkan cache").
- Present arguments in connected prose paragraphs. Use bullets only for steps, specs, checklists, or quick comparisons.
- Include honest trade-offs: explain where the chosen approach works and where it breaks down.

## Phase 3: Title, Excerpt, and Image Standards

### Title (`<h1>` and `<title>`)

- 50 to 65 characters so Google SERPs do not truncate it.
- Clear problem, solution, or comparison with zero clickbait.
- Avoid the AI colon-reveal metaphor format (for example, avoid *"Pembunuh Senyap: Mengapa Build Kamu Lambat"*).
- Answer the title's promise in the first two paragraphs.

### Excerpt

- 120 to 160 characters (maximum 2 short sentences).
- Distinct from both the opening paragraph and the meta description.
- Clearly state the problem and practical value for article list cards and previews.

### Attached Images (Priority)

- Always prioritize user-attached screenshots, diagrams, logs, or photos over generated visuals.
- Check for exposed secrets before referencing assets (API keys, tokens, private emails, staging URLs, client data). Flag any image that needs redaction before publishing.
- Place images directly after the paragraph discussing them.
- Save/reference assets using lowercase hyphenated filenames (for example, `nextjs-caching-flow-diagram.webp`) and prefer modern formats (`webp`/`avif`) with explicit `width`/`height` (or `aspect-ratio`).
- Provide natural, descriptive `alt` text (no keyword stuffing) and optional concise `caption`.
- Never claim an image shows metrics or UI states not actually visible in the file.

### Generated Images

- Generate visuals only when no suitable real image is attached (for example, a `16:9` / `1200x630` cover image or clean conceptual diagram).
- Never generate fake terminal output, fabricated benchmark charts, unreadable code screenshots, or fictional app UI framed as production proof.
- Avoid heavy text inside generated images and avoid generic AI visuals (glowing brains, robots, neon blue-purple orbs).
- For cover/hero images in templates, ensure eager loading with `fetchpriority="high"` (never `loading="lazy"`).

## Phase 4: Complete SEO, GEO, and AdSense/Ads Requirements

### SEO Checklist

Populate every required field in frontmatter or CMS draft:

- `title` / `seoTitle`: 50 to 65 characters with natural primary keyword.
- `metaDescription`: 140 to 160 characters with clear value.
- `excerpt`: 120 to 160 characters, distinct from `metaDescription`.
- `slug`: Short, lowercase, hyphen-separated.
- `canonicalUrl`: Primary domain URL (mandatory reminder for Dev.to/Hashnode syndication).
- `primaryKeyword`: 1 main keyword per article.
- `secondaryKeywords`: 3 to 5 semantic keywords used naturally.
- `searchIntent`: `informasional`, `tutorial`, `komparatif`, or `troubleshooting`.
- `category`: 1 primary category.
- `tags`: 3 to 5 relevant tags (keep tag archive pages `noindex` if the site strategy requires it).
- `readingTime`: Estimated from real word count.
- **Headings:** Exactly one `<h1>`, sequential `<h2>`/`<h3>`, no template names (*"Pendahuluan"*, *"Ringkasan"*, *"Key Takeaways"*, *"Kesimpulan"*).
- **Table of Contents (TOC):** Include a Table of Contents generated strictly from the article's own `<h2>` and `<h3>` headings (using in-page anchor links such as `#section-slug`). Do not use internal links to other pages or external links in the article body.
- **Social Meta:** `og:title`, `og:description`, `og:image` (`1200x630`), `og:type` (`article`), and `twitter:card` (`summary_large_image`).
- **JSON-LD:** Valid `TechArticle` or `BlogPosting` schema (`headline`, `description`, `image`, `author`, `datePublished`, `dateModified`, `mainEntityOfPage`), plus `FAQPage` only for genuine, topic-specific Q&A.
- **Indexing Order:** Verify original URL indexing in Google Search Console before syndicating externally.

### GEO (Generative Engine Optimization)

- Write a direct 1 to 2 sentence factual answer right under each major `<h2>` before elaborating.
- Use consistent technical entity names; specify versions only where compatibility or code correctness requires it.
- Include citeable structures (concise comparison tables, numbered steps, or real troubleshooting Q&A).
- Cite official primary documentation by name and version for API behavior, limits, or specifications without inserting external hyperlinks.

### Google AdSense and Google Ads Readiness

- Provide genuine Information Gain (real debugging lessons, trade-offs, production gotchas, or tested code), never a thin rewrite of documentation.
- Maintain a strict minimum article length of above 1200 words (typically 1200 to 2000+ words for deep engineering topics) with zero filler.
- Maintain E-E-A-T signals: clear practitioner perspective, real author profile reference, publish/updated dates, and zero invented claims.
- Avoid unsafe exploitation guides, license bypasses, pirated software, or guaranteed performance promises (*"dijamin 10x lebih cepat"*).

## Phase 5: Write, Verify, and Human-in-the-Loop Pause

1. Create or update the article file and place verified assets in the project's asset directory following existing repository conventions.
2. Run available automated checks in the workspace before reporting done:
   - Scan the article for forbidden em dashes, en dashes, and banned AI clichés.
   - Verify the article body exceeds 1200 words, all Table of Contents anchor links match actual `<h2>`/`<h3>` headings in the article (with no internal/external links), and all image paths exist.
   - If the repository is a TypeScript/Next.js project, run `npx tsc --noEmit` and `npm run build` (when appropriate for the change) and report actual pass/fail output.
3. Pause for human-in-the-loop review before:
   - Publishing directly to production CMS or live site.
   - Posting syndicated copies to Dev.to, Hashnode, or Reddit.
   - Performing external logins, 2FA, or Google Search Console submission.

## Deliverable Summary

After finishing, present a concise summary containing:

- Created or updated file paths.
- SEO & CMS Metadata overview (title, slug, excerpt, meta description, keywords, canonical, category, tags, reading time).
- Asset status (attached images inspected/placed + any generated cover image with alt text and filename).
- Verification results (anti-slop check, word count >1200, TOC anchor/image check, build/typecheck output).
- Any blockers or human-in-the-loop actions waiting on the user.
