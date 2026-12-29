# AGENTS.md

Guidelines for coding agents working in `skandanyal.github.io`.

## Overview

Personal portfolio, project showcase, and technical blog ("From Math to Machines") built with **Jekyll** (`kramdown` + `rouge` syntax highlighting) and deployed to GitHub Pages via GitHub Actions.

## Build & Local Preview

- **Build:** `bundle exec jekyll build` (outputs generated site to `_site/`).
- **Local server:** `bundle exec jekyll serve --port 4000 --host 127.0.0.1` (use `--host 0.0.0.0` for LAN/mobile preview).
- **Verify changes:** Always run `bundle exec jekyll build` after editing layouts, includes, config, posts, projects, or styles. Never edit `_site/` directly—it is generated output.

## Mandatory Agent Workflow: Checkpoints, File Structure & `[deploy]`

- **Keep File Structure Updated:** Whenever you add, remove, rename, or move files or directories in this repository, you **must** explicitly update the **Repository Structure** tree in `.agents/AGENTS.md` to match.
- **Compulsory Checkpoint Commits:** After completing and verifying a logical unit of work (once `bundle exec jekyll build` succeeds), you **must** commit your changes at that checkpoint so the repository always retains the latest working configuration of the site.
- **Commit Structure & `[deploy]` Gate:**
  - Deployment to GitHub Pages is **opt-in** via `.github/workflows/main.yml` (runs on `push` to `main` or manual `workflow_dispatch`).
  - **Without `[deploy]`:** Standard checkpoint commits (e.g., `Update EdgeStream benchmarks` or `Refine mobile table styles`) push to `main` without triggering a live site deployment.
  - **With `[deploy]`:** Append `[deploy]` to the head commit message (e.g., `Publish new blog post [deploy]`) when you want GitHub Actions (`actions/jekyll-build-pages@v1` → `actions/deploy-pages@v4`) to build and publish the site live. Note: the workflow checks `github.event.head_commit.message`, so `[deploy]` must be in the latest pushed commit.

## Repository Structure

```text
.
├── .agents/
│   ├── AGENTS.md
│   └── skills/
│       └── frontend-design/
│           └── SKILL.md
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       └── main.yml
├── _includes/
│   ├── ext-arrow.html
│   ├── header.html
│   ├── toc-script.html
│   └── ui-enhance.html
├── _layouts/
│   ├── blogs.html
│   ├── default.html
│   ├── post.html
│   ├── project.html
│   └── projects.html
├── _posts/
│   ├── _drafts/
│   │   ├── header-only-to-linked-object.md
│   │   └── llm_usage.md
│   ├── 2025-12-15-cpp20-numerical-algorithms-library.md
│   ├── 2026-01-03-optimized-knn-hardware-aware.md
│   ├── 2026-01-10-building-svms-pegasos-cpp.md
│   ├── 2026-03-26-roofline-models.md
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
│   ├── edgestream/
│   │   ├── cats_recording.gif
│   │   ├── edgestream_frame_drops.png
│   │   ├── edgestream_iou_vs_bytetrack.png
│   │   ├── edgestream_queue_depth.png
│   │   ├── edgestream_sqlite_speedup.png
│   │   ├── edgestream_throughput_dense.png
│   │   ├── edgestream_throughput_sparse.png
│   │   └── traffic_recording.gif
│   └── images/
│       ├── catto.jpeg
│       └── profile.jpg
├── blogs/
│   └── index.md
├── projects/
│   ├── EdgeStream.md
│   ├── Glacier.HPC.md
│   ├── Glacier.ML.md
│   ├── Remote-Sensing-Scene-Classification.md
│   └── index.md
├── _config.yml
├── .gitignore
├── .jekyllignore
├── .jekyll-metadata
├── favicon.svg
├── Gemfile
├── Gemfile.lock
├── index.md
├── README.md
└── run_agy.sh
```

*(Generated/ignored directories such as `_site/`, `.jekyll-cache/`, and `.git/` are omitted.)*

## Conventions & Notes

- **Configuration:** Site metadata, plugins (`jekyll-feed`, `jekyll-seo-tag`, `jekyll-github-metadata`, `jekyll-sitemap`), and `/blog/:title/` permalinks live in `_config.yml`.
- **Styling & Themes:** Global styles live in `assets/css/style.css` using CSS custom properties for **Sage** (`[data-theme="light"]`: `#abbab9` bg, `#3d3d3d` text, `#7c1d2c` accent), **Dark** (`[data-theme="dark"]`: `#060913` bg, `#c2c5ca`/`#a3a7ae`/`#787d85` text, `#f97316` accent), and **Frost** (`[data-theme="frost"]`: `#dde1ec` bg, `#1e2433` text, `#be2533` accent / `#f4616b` highlights), plus `prefers-color-scheme` fallbacks and theme-aware Rouge syntax tokens (`--code-bg`, `--code-text`, `--syntax-*`, `--highlight-color`). Theme state is persisted in `localStorage` under `"color-scheme"` in `_layouts/default.html`.
- **Typography:** Display titles use `Instrument Serif`; UI headings/cards use `IBM Plex Sans`; prose/admonitions use `Source Serif 4`; nav/eyebrows/buttons use `IBM Plex Mono`; code blocks and inline code use `JetBrains Mono`.
- **Shared Includes:**
  - `_includes/header.html`: Fixed top navbar, mobile menu toggle (`<= 900px`), and `#theme-toggle`.
  - `_includes/ext-arrow.html`: Inline `11×11` diagonal `↗` SVG for GitHub, Explore, and external profile links.
  - `_includes/toc-script.html`: Included by `_layouts/post.html` and `_layouts/project.html`; builds the desktop Table of Contents (`>= 1024px`), attaches `.has-link-arrow` to GitHub/Explore links in `.prose`, and wraps `.prose table` elements in `.table-wrap` for horizontal mobile scrolling.
  - `_includes/ui-enhance.html`: Included by `_layouts/post.html` and `_layouts/project.html`; adds copy-to-clipboard buttons on code blocks and a collapsible mobile/tablet (`< 1024px`) Table of Contents.
- **Posts:** Blog posts in `_posts/` follow Jekyll's `YYYY-MM-DD-title.md` naming convention; drafts live in `_posts/_drafts/`.
- **Projects:** Individual project pages live in `projects/` and use the `project` layout (`title`, `permalink`, `description`, `tech`, `github_url`, `date`, `order`, `writeup: true` to show the `Explore` link on `projects/index.md`).

## Framework Rules

- **Jekyll & GitHub Pages:**
  - Use `kramdown` for Markdown and `rouge` for syntax highlighting (`_config.yml`).
  - Only use plugins declared in `_config.yml` and `Gemfile` (`jekyll-feed`, `jekyll-seo-tag`, `jekyll-github-metadata`, `jekyll-sitemap`); do not add custom `_plugins/` that break GitHub Pages builds.
  - Always use `{{ '...' | relative_url }}` for internal links and asset paths in `_layouts/`, `_includes/`, and Markdown pages.
  - `future: true` is enabled and the `notes` collection outputs to `/notes/:name/`.
- **Post Front Matter:**
  - Include `layout: post`, `title`, `date` (`YYYY-MM-DD`), `tags` (e.g., `[tag1, tag2]`), and `description` (used for SEO metadata and post summaries).
  - Store post-specific images under `assets/<blogN>/` (e.g., `assets/blog4/roofline_plot.png`) and project-specific media under `assets/<project>/`.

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
