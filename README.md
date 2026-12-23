# se-article-writer

`se-article-writer` is an Agent Skill for drafting, outlining, rewriting, and auditing software engineering articles directly inside a project workspace or CMS repository.

Most AI-generated engineering blog posts fail in the same predictable ways: they open with dictionary definitions, pad paragraphs with buzzwords, invent fake benchmarks, break frontmatter schemas, ignore image hygiene, and miss technical SEO or Google AdSense quality requirements. This skill enforces a strict five-phase workflow so every draft matches your repository's existing conventions, reads like a practitioner sharing real work, handles attached and generated visuals safely, and passes automated anti-slop, word count, and build checks before anything is published.

## Repository Contents

```text
se-article-writer/
├── SKILL.md     # Five-phase writing, anti-slop, SEO/GEO, AdSense, and verification workflow
└── README.md    # Installation and usage documentation
```

## Prerequisites

1. An AI coding agent that supports Agent Skills and can inspect files, edit workspace documents, and run local verification commands (built for Google Antigravity IDE workflows).
2. A target blog repository, Markdown/MDX content directory, or CMS codebase (such as Payload CMS, Next.js MDX, Astro, or Hugo).
3. Real source material for technical claims: code snippets, debugging notes, production observations, logs, or screenshots. If real metrics are missing, the skill pauses to ask or inserts explicit `[REAL DATA]` placeholders instead of inventing numbers.
4. Optional: an image generation subagent if you want the skill to create a cover image (`16:9` / `1200x630`) or conceptual diagram when no real screenshot is attached.

## Installation

### Install via `skills` CLI

```bash
npx skills add husnizayyin/se-article-writer
```

### Manual Installation

Clone the repository into your global skills directory:

```bash
git clone https://github.com/husnizayyin/se-article-writer.git ~/.gemini/config/skills/se-article-writer
```

Verify that `~/.gemini/config/skills/se-article-writer/SKILL.md` is present.

## How to Trigger and Use

Trigger the skill whenever you want to outline, write, rewrite, or audit a technical blog post, tutorial, or engineering case study in your repository.

Drafting a new article from real debugging notes:

```text
Use se-article-writer to write a technical article in Indonesian about fixing Next.js App Router cache invalidation bugs with revalidateTag. Match our existing MDX frontmatter in content/posts/ and place the draft there.
```

Drafting with attached screenshots or logs:

```text
Use se-article-writer to turn these Postgres EXPLAIN ANALYZE logs and the two attached query-plan screenshots into an English troubleshooting post. Inspect the screenshots for any sensitive URLs or emails first.
```

Rewriting or auditing an existing draft for AI slop and SEO/AdSense compliance:

```text
Audit content/blog/redis-session-store.mdx using se-article-writer. Strip any AI clichés or em dashes, verify the word count is above 1200 words, check all TOC anchor links, and fill missing SEO and JSON-LD fields.
```

## Step-by-Step Workflow

`SKILL.md` divides every writing task into five phases.

### Phase 1: Inspect First (Repository and Context)

Before writing a single paragraph, the agent inspects the workspace to detect:

- The blog framework or CMS schema (for example, Payload CMS collections, MDX frontmatter fields, or Markdown directories).
- Static asset directories and image path conventions.
- One or two existing published articles, read in full so the new draft matches frontmatter keys, slug format, author metadata, and heading or Table of Contents conventions.
- Any user-attached screenshots, diagrams, logs, benchmarks, or production notes.

Hard factual rule: the agent never invents benchmarks, metrics, testimonials, dates, or production screenshots. When real numbers are missing, it asks you or inserts a clear `[REAL DATA]` marker.

### Phase 2: Voice and Anti-AI-Slop Rules

Every draft follows strict voice and formatting hygiene:

- Language matches your prompt (defaulting to natural Indonesian for Indonesian prompts while keeping canonical engineering terms in English where natural).
- Em dash and en dash characters are forbidden everywhere. Use commas, periods, colons, or parentheses instead.
- Banned AI buzzwords and clichés include *di era digital saat ini*, *mari kita bahas*, *menyelami lebih dalam*, *game-changer*, *seamless*, *revolusioner*, *cutting-edge*, *robust*, *deep-dive*, *sensibilities*, *bridged*, *ultimate*, *powerful*, *unlock*, and *elevate*.
- Articles open directly with the concrete problem or failure mode rather than dictionary definitions, chatbot openers, or hypothetical scenes (*"Bayangkan ini..."*).
- Sentence length varies naturally, without forced triads, staccato drama, self-answered rhetorical questions, dramatic closers, or summary echoes.
- Active actors replace vague passive voice ("Saya memindahkan cache ke Redis" instead of "Keputusan diambil untuk memindahkan cache").
- Arguments live in connected prose paragraphs; bullet lists are reserved for steps, specs, checklists, or comparisons.
- Every technical recommendation includes honest trade-offs showing where the approach works and where it breaks down.

### Phase 3: Title, Excerpt, and Image Standards

1. Title (`<h1>` and `<title>`): 50 to 65 characters so Google SERPs do not truncate it, stating a clear problem, solution, or comparison without clickbait or colon-reveal metaphors. The title's promise is answered within the first two paragraphs.
2. Excerpt: 120 to 160 characters (at most two short sentences), distinct from both the opening paragraph and the meta description, written for article list cards and previews.
3. Attached Images (Priority): user-supplied screenshots, diagrams, logs, and photos always take priority over generated visuals. Before referencing any attached file, the agent checks for exposed secrets (API keys, tokens, private emails, staging URLs, client data) and flags anything that needs redaction. Assets use lowercase hyphenated filenames (such as `nextjs-caching-flow-diagram.webp`), prefer `webp` or `avif` with explicit `width` and `height` (or `aspect-ratio`), sit directly after the paragraph discussing them, and include natural `alt` text without keyword stuffing.
4. Generated Images: generated only when no suitable real image is attached (for example, a `16:9` / `1200x630` cover image or clean conceptual diagram). The skill forbids generating fake terminal output, fabricated benchmark charts, unreadable code screenshots, fictional app UI framed as production proof, heavy text inside images, or cliché AI art (glowing brains, robots, neon orbs). Cover and hero images in templates use eager loading with `fetchpriority="high"` rather than `loading="lazy"`.

### Phase 4: SEO, GEO, and Google AdSense / Ads Readiness

#### SEO Checklist

Every required frontmatter or CMS field is populated:

- `title` / `seoTitle`: 50 to 65 characters containing the primary keyword naturally.
- `metaDescription`: 140 to 160 characters with clear reader value.
- `excerpt`: 120 to 160 characters, distinct from `metaDescription`.
- `slug`: short, lowercase, hyphen-separated.
- `canonicalUrl`: primary domain URL (important when syndicating later to Dev.to or Hashnode).
- `primaryKeyword` (1 main keyword) and `secondaryKeywords` (3 to 5 semantic keywords used naturally).
- `searchIntent`: `informasional`, `tutorial`, `komparatif`, or `troubleshooting`.
- `category` (1 primary category), `tags` (3 to 5 tags), and `readingTime` calculated from real word count.
- Headings: exactly one `<h1>`, sequential `<h2>` and `<h3>` headings, and no template headings (*"Pendahuluan"*, *"Ringkasan"*, *"Key Takeaways"*, *"Kesimpulan"*).
- Table of Contents (TOC): generated strictly from the article's own `<h2>` and `<h3>` headings using in-page anchor links (`#section-slug`), with no internal links to other pages or external hyperlinks inside the article body.
- Social meta (`og:title`, `og:description`, `og:image` at `1200x630`, `og:type: article`, `twitter:card: summary_large_image`) and valid `TechArticle` or `BlogPosting` JSON-LD (plus `FAQPage` only for genuine topic-specific Q&A).
- Indexing order reminder: verify original URL indexing in Google Search Console before syndicating externally.

#### GEO (Generative Engine Optimization)

- Place a direct 1 to 2 sentence factual answer immediately under each major `<h2>` before elaborating.
- Keep technical entity names consistent and specify versions only when compatibility or code behavior depends on them.
- Include citable structures such as concise comparison tables, numbered procedures, or troubleshooting Q&A.
- Reference official primary documentation by name and version without inserting external hyperlinks.

#### Google AdSense and Google Ads Readiness

- Deliver real Information Gain (debugging lessons, trade-offs, production gotchas, tested code) rather than thin documentation rewrites.
- Maintain a strict minimum length above 1,200 words (typically 1,200 to 2,000+ words for deep engineering topics) with zero filler.
- Include E-E-A-T signals (practitioner perspective, author profile reference, publish/updated dates, zero fabricated claims).
- Exclude unsafe exploitation guides, license bypasses, pirated software, or guaranteed performance promises.

### Phase 5: Write, Verify, and Human-in-the-Loop Pause

After creating or updating the article and placing verified assets in the project's asset folder, the agent runs automated workspace checks:

1. Scans the article for forbidden em dashes, en dashes, and banned AI clichés.
2. Verifies that the body exceeds 1,200 words, every Table of Contents anchor matches an actual `<h2>` or `<h3>` heading (with zero internal or external links), and every referenced image path exists on disk.
3. Runs `npx tsc --noEmit` and `npm run build` in TypeScript or Next.js repositories when appropriate and reports actual pass or fail output.

The agent then pauses for your approval before publishing directly to a live CMS or production site, posting syndicated copies to Dev.to, Hashnode, or Reddit, or performing external logins, 2FA, or Google Search Console submission.

## Deliverable Summary Format

Every completed run reports:

- Created or updated file paths.
- Complete SEO and CMS metadata overview (title, slug, excerpt, meta description, keywords, canonical URL, category, tags, reading time).
- Asset status (attached images inspected and placed, plus any generated cover image with alt text and filename).
- Verification results (anti-slop scan, word count check, TOC anchor and image check, typecheck/build output).
- Any blockers or human-in-the-loop actions waiting on you.

## Customizing the Skill

- Adjust the default language rule in Phase 2 if your blog publishes strictly in English or another language.
- Relax or modify the TOC-only link policy in Phase 4 if your editorial style requires external citations or internal cross-linking between series posts.
- Add your exact CMS field names (for example, Sanity, Strapi, Ghost, or custom Payload CMS blocks) directly to Phase 4 so the agent never has to infer custom fields.
