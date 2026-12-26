---
layout: default
title: Home
description: Senior-year CSE (AI & ML) undergraduate focused on building high-performance numerical and computer vision infrastructure in C++20 and PyTorch.
---

<div class="container">
  <section class="hero">
    <div class="hero-main">
      <h1 class="hero-name">Skandan C Yalagach</h1>
      <p class="hero-lead">
        Senior-year CSE (AI &amp; ML) undergraduate focused on building high-performance numerical and computer vision infrastructure in C++20 and PyTorch.
      </p>
      <p class="hero-desc">
        I work across CPU-first numerical kernels, GPU-accelerated inference pipelines (TensorRT, ONNX Runtime), and computer vision using PyTorch and OpenCV for video analytics. <br>
        Still perfecting my cup of tea. 🫖
      </p>

      <dl class="hero-meta" aria-label="Profile overview">
        <div class="hero-meta-item">
          <dt>Location</dt>
          <dd>Mysore, India</dd>
        </div>
        <div class="hero-meta-item">
          <dt>Education</dt>
          <dd>B.E. CSE (AI &amp; ML), 2023 – Present</dd>
        </div>
        <div class="hero-meta-item">
          <dt>Focus</dt>
          <dd>C++20 <span class="hero-meta-sep" aria-hidden="true">&middot;</span> Systems Programming <span class="hero-meta-sep" aria-hidden="true">&middot;</span> PyTorch <span class="hero-meta-sep" aria-hidden="true">&middot;</span> Computer Vision</dd>
        </div>
      </dl>

      <div class="hero-actions">
        <a href="{{ '/projects/' | relative_url }}" class="btn btn-primary">Explore Projects</a>
        <a href="{{ '/from_math_to_machines/' | relative_url }}" class="btn">Read Writing</a>
      </div>

      <nav class="hero-links" aria-label="External profiles">
        <a href="https://github.com/skandanyal" target="_blank" rel="noopener noreferrer">GitHub{% include ext-arrow.html %}</a>
        <a href="https://linkedin.com/in/skandan-cy/" target="_blank" rel="noopener noreferrer">LinkedIn{% include ext-arrow.html %}</a>
        <a href="mailto:skandan.cyal@gmail.com">Email{% include ext-arrow.html %}</a>
      </nav>
    </div>

    <div class="hero-photo-wrap">
      <img src="{{ '/assets/images/profile.jpg' | relative_url }}" alt="Skandan C Yalagach" class="hero-avatar" width="400" height="400">
    </div>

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
          <a href="https://github.com/skandanyal/Glacier.ML" class="project-ext-link" target="_blank" rel="noopener noreferrer">GitHub{% include ext-arrow.html %}</a>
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
          <a href="https://github.com/skandanyal/Glacier.HPC" class="project-ext-link" target="_blank" rel="noopener noreferrer">GitHub{% include ext-arrow.html %}</a>
        </div>
        <p class="project-desc">
          Profiling, benchmarking, and roofline characterization of supervised ML numerical kernels on consumer-grade hardware.
        </p>
        <div class="card-tech">
          <span class="tech-tag">C</span>
          <span class="tech-tag">OpenMP</span>
          <span class="tech-tag">perf</span>
          <span class="tech-tag">Roofline modelling</span>
        </div>
      </article>

      <article class="home-project-card">
        <div class="home-project-top">
          <h3 class="project-name">
            <a href="{{ '/projects/EdgeStream/' | relative_url }}">EdgeStream</a>
          </h3>
          <div class="home-project-links">
            <a href="{{ '/projects/EdgeStream/' | relative_url }}" class="project-ext-link">Explore{% include ext-arrow.html %}</a>
            <a href="https://github.com/skandanyal/EdgeStream" class="project-ext-link" target="_blank" rel="noopener noreferrer">GitHub{% include ext-arrow.html %}</a>
          </div>
        </div>
        <p class="project-desc">
          Asynchronous C++20 edge video analytics engine with a bounded drop-oldest ring buffer, 3-tier TensorRT/CUDA/CPU fallback inference (YOLOv8 &amp; RT-DETR-l), ByteTrack + Kalman Filter tracking, and async SQLite3 WAL telemetry.
        </p>
        <div class="card-tech">
          <span class="tech-tag">C++20</span>
          <span class="tech-tag">YOLO</span>
          <span class="tech-tag">RT-DETR</span>
          <span class="tech-tag">ByteTrack</span>
          <span class="tech-tag">OpenCV</span>
          <span class="tech-tag">ONNXRuntime</span>
          <span class="tech-tag">TensorRT</span>
          <span class="tech-tag">SQLite3</span>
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
