---
layout: default
title: Home
---

<div class="container">
  <section class="hero-grid">
    <div class="hero-main">
      <h1 class="hero-name">Skandan C Yalagach</h1>
      <p class="hero-lead">
        Systems and ML performance engineer building C++20 numerical software from first principles.
      </p>
      <p class="hero-desc">
        I focus on CPU-first machine learning infrastructure, cache-aware kernels, and roofline-driven benchmarking—using hardware measurement rather than guesswork to guide design.
      </p>

      <div class="hero-actions">
        <a href="{{ '/projects/' | relative_url }}" class="btn btn-primary">Explore Projects</a>
        <a href="{{ '/from_math_to_machines/' | relative_url }}" class="btn">Read Writing</a>
      </div>

      <nav class="hero-links" aria-label="External profiles">
        <a href="https://github.com/skandanyal" target="_blank" rel="noopener noreferrer">GitHub</a>
        <a href="https://linkedin.com/in/skandan-cy/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
        <a href="mailto:skandanyalagach@gmail.com">Email</a>
      </nav>
    </div>

    <aside class="hero-panel" aria-label="Profile overview">
      <div class="hero-panel-row">
        <span class="hero-panel-label">Location</span>
        <span class="hero-panel-value">Mysore, India</span>
      </div>
      <div class="hero-panel-row">
        <span class="hero-panel-label">Education</span>
        <span class="hero-panel-value">B.E. CSE (AI &amp; ML), 2023 – Present</span>
      </div>
      <div class="hero-panel-row">
        <span class="hero-panel-label">Focus</span>
        <span class="hero-panel-value">C++20, OpenMP, Roofline Analysis, Numerical Kernels</span>
      </div>
    </aside>
  </section>

  <section class="home-section">
    <div class="home-section-header">
      <h2 class="section-title">Selected Projects</h2>
      <a href="{{ '/projects/' | relative_url }}" class="section-more">All projects &amp; OSS</a>
    </div>

    <div class="home-projects-grid">
      <article class="home-project-card">
        <div class="home-project-top">
          <h3 class="project-name">Glacier.ML</h3>
          <a href="https://github.com/skandanyal/Glacier.ML" class="project-ext-link" target="_blank" rel="noopener noreferrer">GitHub</a>
        </div>
        <p class="project-desc">
          A C++20 numerical algorithms and machine learning library engineered for multi-core CPU performance and modular kernel design.
        </p>
        <div class="card-tech">
          <span class="tech-tag">C++20</span>
          <span class="tech-tag">OpenMP</span>
          <span class="tech-tag">OpenBLAS</span>
          <span class="tech-tag">Eigen</span>
        </div>
      </article>

      <article class="home-project-card">
        <div class="home-project-top">
          <h3 class="project-name">Glacier.HPC</h3>
          <a href="https://github.com/skandanyal/Glacier.HPC" class="project-ext-link" target="_blank" rel="noopener noreferrer">GitHub</a>
        </div>
        <p class="project-desc">
          Profiling, benchmarking, and roofline characterization of supervised ML numerical kernels on consumer-grade hardware.
        </p>
        <div class="card-tech">
          <span class="tech-tag">C</span>
          <span class="tech-tag">OpenMP</span>
          <span class="tech-tag">perf</span>
        </div>
      </article>
    </div>
  </section>

  <section class="home-section">
    <div class="home-section-header">
      <h2 class="section-title">Latest Writing</h2>
      <a href="{{ '/from_math_to_machines/' | relative_url }}" class="section-more">All posts</a>
    </div>

    <div class="home-post-list">
      {% for post in site.posts limit:3 %}
        <article class="home-post-item">
          <time class="home-post-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %d, %Y" }}</time>
          <div class="home-post-body">
            <h3 class="home-post-title">
              <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
            </h3>
            <p class="home-post-desc">{{ post.description }}</p>
          </div>
        </article>
      {% endfor %}
    </div>
  </section>
</div>
