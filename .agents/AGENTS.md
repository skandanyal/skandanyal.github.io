# AGENTS.md

Guidelines for coding agents working in `skandanyal.github.io`.

## Overview

Personal portfolio, project showcase, and technical blog ("From Math to Machines") built with **Jekyll** (`kramdown` + `rouge` syntax highlighting) and deployed on GitHub Pages.

## Build & Local Preview

- **Build:** `bundle exec jekyll build` (outputs generated site to `_site/`).
- **Local server:** `bundle exec jekyll serve --port 4000 --host 127.0.0.1`
- **Verify changes:** Always run `bundle exec jekyll build` after editing layouts, includes, config, posts, or styles. Never edit `_site/` directly—it is generated output.

## Repository Structure

```text
.
├── .github/
│   └── dependabot.yml
├── _includes/
│   ├── footer.html
│   └── header.html
├── _layouts/
│   ├── blogs.html
│   ├── default.html
│   ├── page.html
│   ├── post.html
│   ├── project.html
│   └── projects.html
├── _posts/
│   ├── _drafts/
│   │   └── header-only-to-linked-object.md
│   ├── 2025-12-15-gb1.md
│   ├── 2026-01-03-gb2.md
│   ├── 2026-01-10-gb3.md
│   ├── 2026-03-26-gb4.md
│   └── site-writing-reference.md
├── assets/
│   ├── blog1/
│   │   └── glacier_vs_scikitlearn.png
│   ├── blog2/
│   │   └── benchmarking_result_knnc.jpeg
│   ├── blog3/
│   │   └── benchmark_result.png
│   ├── blog4/
│   │   └── roofline_plot.png
│   ├── css/
│   │   └── style.css
│   └── images/
│       ├── catto.jpeg
│       └── profile.jpg
├── blogs/
│   └── index.md
├── projects/
│   ├── Glacier.HPC.md
│   ├── Glacier.ML.md
│   └── index.md
├── _config.yml
├── .gitignore
├── .jekyllignore
├── AGENTS.md
├── favicon.svg
├── Gemfile
├── Gemfile.lock
├── index.md
├── README.md
└── TODO.md
```

*(Generated/ignored directories such as `_site/`, `.jekyll-cache/`, and `.git/` are omitted.)*

## Conventions & Notes

- **Configuration:** Site metadata, plugins (`jekyll-feed`, `jekyll-seo-tag`, `jekyll-github-metadata`), and `/blog/:title/` permalinks live in `_config.yml`.
- **Styling & Themes:** Global styles live in `assets/css/style.css` using CSS custom properties for both light (`[data-theme="light"]`) and dark (`[data-theme="dark"]`) themes, plus `prefers-color-scheme` fallbacks. Preserve both theme blocks and use the existing variables (`--bg-color`, `--text-color`, `--text-body`, `--text-muted`, `--accent-color`, etc.).
- **Typography:** Headings and UI copy use `IBM Plex Sans`; nav/eyebrow/buttons use `IBM Plex Mono`.
- **Posts:** Blog posts in `_posts/` follow Jekyll's `YYYY-MM-DD-title.md` naming convention; drafts live in `_posts/_drafts/`.
- **Projects:** Individual project pages live in `projects/` and use the `project` layout; `projects/index.md` lists them.

## Framework Rules

- **Jekyll & GitHub Pages:**
  - Use `kramdown` for Markdown and `rouge` for syntax highlighting (`_config.yml`).
  - Only use plugins declared in `_config.yml` and `Gemfile` (`jekyll-feed`, `jekyll-seo-tag`, `jekyll-github-metadata`); do not add custom `_plugins/` that break GitHub Pages builds.
  - Always use `{{ '...' | relative_url }}` for internal links and asset paths in `_layouts/` and `_includes/`.
  - `future: true` is enabled and the `notes` collection outputs to `/notes/:name/`.
- **Post Front Matter:**
  - Include `layout: post`, `title`, `date` (`YYYY-MM-DD`), `tags` (e.g., `[tag1, tag2]`), and `description` (used for SEO metadata and post summaries).
  - Store post-specific images under `assets/<blogN>/` (e.g., `assets/blog4/roofline_plot.png`).

## Post Formatting Rules (per `_posts/site-writing-reference.md`)

- **Admonitions:** Use raw HTML `<div class="admonition <type>">...</div>` where `<type>` is one of `note`, `tip`, `warning`, or `danger`. CSS injects the callout label automatically.
- **LaTeX (KaTeX):** Rendered client-side via KaTeX `auto-render` in `_layouts/default.html`:
  - Inline math: `$...$` (or `\(...\)`).
  - Display math: `$$...$$` (or `\[...\]`) on separate lines.
- **Code Blocks:** Use fenced code blocks with explicit Rouge language tags (`cpp`, `c`, `python`, `bash`, `html`, etc.).
- **Tables:** Use standard Markdown pipe tables with explicit column alignment (e.g., `:---`).
- **Footnotes:** Use `kramdown` footnote syntax (`[^label]` inline and `[^label]: ...` definitions).
- **Standard Markdown:** Use `---` for horizontal dividers, `>` for single/multi-paragraph blockquotes, and standard `kramdown` inline formatting (`**bold**`, `*italic*` / `_italic_`, `**_bold italic_**`, `` `code` ``, `~~strikethrough~~`).

## Skills

- Project-specific agent skills live under `.agents/skills/` (e.g., `.agents/skills/frontend-design/SKILL.md`).
- When a task matches a skill in `.agents/skills/` (such as UI, layout, or styling work), read and follow that skill's `SKILL.md` instructions alongside the theme, typography, and Jekyll rules in this file.

## Plot & Figure Guidelines

Because `.prose` columns are constrained to `65ch` (~650 px on desktop), multi-subplot figures shrink text below legible sizes. Standardize all generated plots as follows:

- **One chart per image:** Never pack side-by-side subplots into a single PNG; split multi-panel comparisons into separate single-panel figures.
- **Standard dimensions & resolution:** `figsize=(8.5, 4.8)` for compact comparison charts (up to ~6 categories) or `figsize=(8.5, 6.0)`–`(8.5, 6.2)` for 10–12 row horizontal bar charts, saved at `dpi=200` (~1700 px wide).
- **Minimum font sizes (matplotlib):** Title `13.5 pt` bold, axis labels `11.5 pt`, tick/legend labels `10.5 pt`, and bar value annotations `>= 9.5–10 pt`.
- **Visual check:** Always inspect generated PNGs with `read_file` before embedding to verify zero overlapping labels or clipped text.
