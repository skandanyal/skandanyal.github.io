# Site Improvement Backlog

Notes from auditing `/from_math_to_machines/` and `/projects/` to tackle later.

## `/from_math_to_machines/` (`_layouts/blogs.html`, `_layouts/post.html`, `_posts/`)

- **Fix broken image links & Medium artifacts in `_posts/`:**
  - `_posts/2025-12-15-gb1.md`: Remove/replace missing `Pasted_image_2.png` and `Pasted_image_3.png`, and clean up leftover Medium copy-paste text (`"Press enter or click to view image in full size"`, etc.).
  - `_posts/2026-01-10-gb3.md`: Remove/replace missing `sklearn_matrix.jpeg` and `glacier_matrix.jpeg`, and fix `relative-url` (hyphen) → `relative_url` (underscore).
  - `_posts/2026-03-26-gb4.md`: Use `{{ '/assets/blog4/roofline_plot.png' | relative_url }}` consistently.
- **Fix post-page layout & TOC anchor scrolling (`_layouts/post.html`, `assets/css/style.css`):**
  - Add `scroll-margin-top: 5.5rem;` to `.prose h2, .prose h3, .prose h4` so TOC anchor jumps clear the fixed `64px` header.
  - Left-align `.post-header` (instead of centered) to match `.back-link` and `.prose`, and add a subtle bottom divider.
  - Add `max-width: 65ch; margin: 0 auto; width: 100%;` to `.prose-content` for tablet widths (`768px–1023px`).
  - Wrap post tags in `.blog-item-tags` with `flex-wrap: wrap` and unify `.blog-tag` padding with `.tech-tag`.
- **Align blog index with the landing page (`_layouts/blogs.html`, `_includes/header.html`):**
  - Match `.blog-item` to `.home-post-item` (`IBM Plex Mono` dates, `--text-color` titles turning `--accent-color` on hover, `IBM Plex Sans` descriptions).
  - Update `_includes/header.html` so `Blogs` stays `.active` when `page.layout == 'post'`.
- **Metadata & slugs:**
  - Fix `"Implementated"` / `100x` vs `250x` in `_posts/2026-01-03-gb2.md`, and `data:` → `date:` in `_posts/_drafts/header-only-to-linked-object.md`.
  - Add descriptive `slug:` / `permalink:` front matter instead of `/blog/gb1/`–`/blog/gb4/`.

## `/projects/` (`_layouts/projects.html`, `_layouts/project.html`, `projects/`)

- **Remove `.page-centered` constraint in `_layouts/projects.html`:**
  - Use the full `1000px` `.container` (matching `index.md`) so the 2-column `.grid` cards and Open Source table aren't squeezed into `65ch`.
- **Add `EdgeStream` and `Remote-Sensing-Scene-Classification`:**
  - Create `projects/EdgeStream.md` and `projects/Remote-Sensing-Scene-Classification.md`, add them to Selected Projects on `index.md` (forming a 2×2 grid), and broaden the `/projects/` subtitle.
  - Replace `"Coming soon"` placeholders in `projects/Glacier.ML.md` and `projects/Glacier.HPC.md` when ready.
- **Unify cards & section headers (`_layouts/projects.html`, `assets/css/style.css`):**
  - Match `.card` styling to `.home-project-card` (`--text-body` descriptions, subtle orange hover tint) and use the `3px` orange left-bar `.section-title` for `Open Source Contributions`.
  - Wrap the OSS table in `.table-wrap { overflow-x: auto; }` or switch to a compact list layout like `.home-post-list`.
- **Polish `_layouts/project.html`:**
  - Render `page.github_url` on project detail pages, use `.tech-tag` instead of `.blog-tag`, and hide `#toc-container` when empty.
