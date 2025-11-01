# Sitemap-to-NotebookLM Agent

TLDR: This project runs a daily, sitemap-driven crawl of target company sites, diffs against previous runs, extracts only blog/news/press/product-update pages, converts them to markdown with metadata, and produces per-vertical bundles ready to upload to NotebookLM Pro.

## 1. Overview

This project solves one problem: “What changed on the sites I care about today, in a form I can actually analyse in NotebookLM?”

Core ideas:

* Treat each site (including subdomains like `blog.vendor1.com`) as a source.
* Always start from the sitemap (or sitemap index) when available.
* Store every day’s flattened sitemap as a manifest so you can diff over time.
* Fetch/render only the pages that match your content policy (blog posts, news, press, product updates).
* Output a single markdown bundle per vertical per day so NotebookLM ingests cleanly.

The agent does collection, cleaning, and packaging. NotebookLM does analysis and presentation.

## 2. Project layout

```text
.
├── config/
│   └── domains.yaml
├── sitemap_agent.py
├── runs/
│   └── YYYY-MM-DD/
│       ├── raw_sitemaps/
│       ├── manifests/
│       ├── deltas/
│       ├── pages/
│       └── bundles/
└── README.md
```

### 2.1 `config/`

* **`domains.yaml`** is the single source of truth.
* You define every site you want crawled, the vertical it belongs to, and the path rules that decide what gets fetched.
* Subdomains are defined explicitly so blog-only hosts are not missed.

Example:

```yaml
domains:
  - domain: vendor1.com
    base_url: https://www.vendor1.com/
    vertical: ai_vendors
    include_paths:
      - /blog/
      - /news/
      - /press/
      - /announcements/
    keyword_paths:
      - /product/
      - /products/
      - /solutions/
    keywords:
      - release
      - update
      - version
      - launch
      - integration
      - ai
      - agent
    exclude_paths:
      - /tag/
      - /tags/
      - /category/
      - /author/
      - /wp-json/
      - /feed/
      - /amp/
    max_pages_per_run: 60

  - domain: blog.vendor1.com
    base_url: https://blog.vendor1.com/
    vertical: ai_vendors
    include_paths:
      - /            # whole host is content
      - /blog/
    exclude_paths:
      - /wp-json/
      - /feed/
      - /amp/
    max_pages_per_run: 80
```

**Fields**

* `domain`: identifier used for filenames (`blog.vendor1.com.json`, etc.)
* `base_url` (optional but recommended): exact root to probe for sitemaps
* `vertical`: logical bucket; bundles are generated per vertical per day
* `include_paths`: URL path prefixes that are always fetched
* `keyword_paths`: URL path prefixes that are fetched only if a keyword is present
* `keywords`: keywords used alongside `keyword_paths` to capture product/release notes
* `exclude_paths`: URL path prefixes to ignore even if they appear in include lists
* `max_pages_per_run`: hard cap; protects you from huge sitemaps

## 3. Daily run output (`runs/YYYY-MM-DD/`)

Every run is dated. This gives you a time series of site structure and content changes.

Inside a run directory:

```text
runs/2025-10-31/
├── raw_sitemaps/
├── manifests/
├── deltas/
├── pages/
└── bundles/
```

### 3.1 `raw_sitemaps/`

Purpose: retain what the remote site actually exposed.

Contents:

* One or more XML files per domain:

  * `vendor1.com_0.xml`
  * `vendor1.com_1.xml`
  * `blog.vendor1.com_0.xml`
* These are unmodified responses from:

  * `https://www.domain.tld/sitemap.xml`
  * `https://blog.domain.tld/sitemap.xml`
  * or other tried variants

Why store:

* Auditing: see what the site claimed at that date.
* Debugging: if a later run misses URLs, compare raw sitemaps.

### 3.2 `manifests/`

Purpose: single, flattened view of all URLs from all sitemaps for that domain on that day.

Contents:

* JSON files like `vendor1.com.json`, `blog.vendor1.com.json`

Structure:

```json
{
  "domain": "blog.vendor1.com",
  "generated_at": "2025-10-31T07:00:00Z",
  "urls": [
    {
      "loc": "https://blog.vendor1.com/ai-agents-for-analytics",
      "lastmod": "2025-10-30",
      "sitemap_src": "https://blog.vendor1.com/sitemap.xml"
    },
    {
      "loc": "https://blog.vendor1.com/2025/10/new-partner-program",
      "lastmod": null,
      "sitemap_src": "https://blog.vendor1.com/sitemap.xml"
    }
  ]
}
```

Notes:

* Every `<url>` entry from the sitemap is here.
* `lastmod` may be missing if the site didn’t provide it.
* This is the file used for diffing.

### 3.3 `deltas/`

Purpose: identify what changed since the previous run.

Contents:

* JSON files like `vendor1.com.json`, `blog.vendor1.com.json`

Structure:

```json
{
  "domain": "blog.vendor1.com",
  "date": "2025-10-31",
  "new": [
    {
      "loc": "https://blog.vendor1.com/new-partner-program",
      "lastmod": "2025-10-30",
      "sitemap_src": "https://blog.vendor1.com/sitemap.xml"
    }
  ],
  "updated": [],
  "removed": []
}
```

Logic:

* `new`: URLs present today but not yesterday
* `updated`: URLs present both days but with different `lastmod`
* `removed`: URLs in yesterday’s manifest but not today’s

Deltas are the main driver for fetch; you only download pages from `new + updated`, not the entire sitemap.

### 3.4 `pages/`

Purpose: store the actual page content we decided was relevant, already cleaned and normalized to markdown.

Layout:

```text
runs/2025-10-31/pages/
├── vendor1.com/
│   ├── product-updates_8e21d0a1.md
│   └── new-agent-platform_61c7aa42.md
└── blog.vendor1.com/
    └── ai-agents-for-analytics_c3c9f8ad.md
```

Each file:

* Filename is a slug derived from the URL plus an 8-char hash → stable, unique
* Content format:

```markdown
---
{
  "source_url": "https://blog.vendor1.com/ai-agents-for-analytics",
  "domain": "blog.vendor1.com",
  "lastmod": "2025-10-30",
  "sitemap_src": "https://blog.vendor1.com/sitemap.xml",
  "pull_date": "2025-10-31",
  "category": "blog",
  "title": "AI Agents for Analytics"
}
---

# AI Agents for Analytics

[cleaned article body...]
```

Notes:

* This is the canonical, cleaned copy.
* Frontmatter keeps provenance (URL, date, sitemap, domain, category, title).
* Body is markdown so NotebookLM will digest it predictably.

### 3.5 `bundles/`

Purpose: assemble all relevant pages for the day into the minimum number of NotebookLM-friendly files.

Contents:

* One markdown file per vertical, e.g.:

  * `ai_vendors.md`
  * `data_platforms.md`
  * `martech.md`
    (Names come from `vertical` in `domains.yaml`.)

Example (`ai_vendors.md`):

```markdown
# ai_vendors — 2025-10-31

## vendor1.com

- Source: https://www.vendor1.com/press/new-agent-platform (2025-10-30)
- Category: press
- Title: Dataiku Announces New Agent Platform

### Full Text

# Dataiku Announces New Agent Platform
...

---

## blog.vendor1.com

- Source: https://blog.vendor1.com/ai-agents-for-analytics (2025-10-30)
- Category: blog
- Title: AI Agents for Analytics

### Full Text

# AI Agents for Analytics
...

---
```

Properties:

* Grouped by domain for readability.
* Each entry restates URL, date, and type.
* Full text included.
* Delimited with `---` so downstream tools can split.

This is the folder you upload to NotebookLM Pro.

## 4. Code overview (`sitemap_agent.py`)

Main responsibilities:

1. Load config.
2. For each domain:

   * Discover sitemaps (using `base_url` if present).
   * Save raw sitemaps.
   * Expand to manifest (flattened URL list).
   * Diff vs previous day.
   * Filter `new + updated` through include/keyword/exclude rules.
   * Fetch + clean matching pages → markdown in `pages/`.
3. After all domains:

   * Build one bundle per vertical from `pages/`.

Typical entrypoint:

```python
if __name__ == "__main__":
    run_daily(base_runs_dir="./runs", config_path="./config/domains.yaml")
```

Key functions (as supplied earlier):

* `discover_sitemap_urls(domain, base_url=None)`
* `expand_sitemap(domain, sitemap_entries)`
* `load_previous_manifest(...)`
* `diff_manifests(...)`
* `filter_delta_urls(...)`
* `fetch_and_save_pages(...)`
* `make_daily_bundle(...)`

## 5. Config file structure (detailed)

```yaml
domains:
  - domain: string (required)
    base_url: string (optional)
    vertical: string (required)
    include_paths: [string, ...] (optional)
    keyword_paths: [string, ...] (optional)
    keywords: [string, ...] (optional)
    exclude_paths: [string, ...] (optional)
    max_pages_per_run: int (optional)
```

Semantics:

* `include_paths`: absolute path prefixes; if page path starts with any of these, it’s fetched regardless of keywords.
* `keyword_paths`: path prefixes that become active only if one of the `keywords` appears in the URL; useful for `/product/` where you only want “/product/foo-release-oct-2025”.
* `exclude_paths`: hard “no”; applied first; useful for `/tag/`, `/category/`, feeds, and WP JSON.
* `vertical`: arbitrary string for grouping; use it to match your NotebookLM notebooks.
* `base_url`: needed if the content lives on a subdomain (e.g. `https://blog.vendor1.com/`).

## 6. How NotebookLM fits

* You do not upload raw sitemaps, manifests, or deltas.
* You upload only the markdown bundles from `runs/YYYY-MM-DD/bundles/`.
* You create one NotebookLM notebook per vertical.
* NotebookLM then:

  * summarizes daily changes
  * lets you ask “what changed this week?”
  * lets you generate Audio Overview from the bundle
  * gives you a stable, grounded knowledge base for GPT/Gemini to draft content from

## 7. Extending for edge cases

1. **Sites without sitemaps**

   * Add a fallback crawler in code (fetch `/blog/`, `/news/`, `/press/` directly).
   * Mark in manifest: `"sitemap_missing": true`.

2. **Very large sitemaps**

   * Increase `max_pages_per_run` per domain.
   * Or add a recency filter (sort by `lastmod`, take top N).

3. **Non-standard blog paths**

   * Add `/articles/`, `/stories/`, `/resources/` to `include_paths`.
   * Or define the blog subdomain as a separate domain with `include_paths: ["/"]`.

## 8. Daily workflow

1. Agent runs `sitemap_agent.py`.
2. New dated folder is created under `runs/`.
3. Operator (or separate automation) takes `runs/DATE/bundles/*.md` and uploads into NotebookLM notebooks.
4. Operator queries NotebookLM or exports summaries for publishing.

## 9. Guarantees

* Every day’s “full sitemap view” is preserved (`manifests/`).
* Every fetched page is preserved (`pages/`).
* Bundles are reproducible from pages.
* Config drives everything; no hardcoded domains in code.
