---
layout: page
title: Home
permalink: /
---

<div class="hero">
  <div class="hero-content">
    <div class="hero-text">
      <h1>Junqi Wang</h1>
      <p class="subtitle">Machine Learning Researcher | Cognitive Science | AI Alignment</p>
      <p class="hero-contact">
        <a href="mailto:junqi_wang_j@126.com" style="color: white; text-decoration: underline;">junqi_wang_j@126.com</a>
      </p>
      <div class="hero-links">
        <a href="{{ '/publications/' | relative_url }}" class="btn btn--primary">Publications</a>
        <a href="{{ '/research/' | relative_url }}" class="btn btn--secondary">Research</a>
        <a href="{{ '/cv/' | relative_url }}" class="btn btn--secondary">CV</a>
      </div>
    </div>
    <div class="hero-avatar">
      JW
    </div>
  </div>
</div>

<div class="card">
  <h2 style="border-bottom: none; margin-top: 0; padding-bottom: 0;">About Me</h2>
  <p>I am a <span class="highlight">Researcher</span> at <strong>Beijing Institute for General Artificial Intelligence (BIGAI)</strong>, focusing on value learning and agent-driven projects. My research interests span machine learning, cognitive science, and artificial intelligence alignment.</p>
  <p>Previously, I was a research fellow at <strong>Rutgers University's CoDaS Lab</strong>, where I worked on cooperative communication, explainable AI, and social intelligence. I hold a <strong>PhD in Pure Mathematics</strong> from Rutgers University and a <strong>Bachelor's in Physics</strong> from Zhejiang University.</p>
</div>

{% assign visible_pubs = site.data.publications | where_exp: 'p', 'p.hidden != true' %}
{% assign published_pubs = visible_pubs | where: 'category', 'published' %}
{% assign lead_pubs = published_pubs | where_exp: 'p', 'p.role != nil' %}
<div class="stats-grid">
  <div class="stat-card">
    <div class="stat-number">{{ published_pubs | size }}</div>
    <div class="stat-label">Published Papers</div>
  </div>
  <div class="stat-card">
    <div class="stat-number">{{ lead_pubs | size }}</div>
    <div class="stat-label">First / Corresponding</div>
  </div>
  <div class="stat-card">
    <div class="stat-number">7+</div>
    <div class="stat-label">Years in ML Research</div>
  </div>
  <div class="stat-card">
    <div class="stat-number">3</div>
    <div class="stat-label">Core Research Fields</div>
  </div>
</div>

<h2>Research Interests</h2>
<div class="tags">
  <span class="tag">Machine Learning</span>
  <span class="tag">Theory of Mind</span>
  <span class="tag">Cooperative Communication</span>
  <span class="tag">Reinforcement Learning</span>
  <span class="tag">LLM & Agent Alignment</span>
  <span class="tag">Optimal Transport</span>
  <span class="tag">Human Value Modeling</span>
  <span class="tag">Cognitive Science</span>
  <span class="tag">Algebraic Geometry</span>
  <span class="tag">Neural Representation</span>
</div>

<h2>Recent Highlights</h2>
<div class="timeline">
  <div class="timeline-item">
    <div class="timeline-date">2026</div>
    <div class="timeline-title">ACL 2026 Findings &amp; IPM Publications</div>
    <div class="timeline-subtitle">Safety Alignment &amp; Vision-Language Models</div>
    <div class="timeline-content">Published "Simple Role Assignment is Extraordinarily Effective for Safety Alignment" in ACL 2026 Findings (Corresponding Author) and hybrid CLIP fine-tuning work in Information Processing &amp; Management.</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">2025</div>
    <div class="timeline-title">ACL 2025 Findings Publication</div>
    <div class="timeline-subtitle">LLM Value Alignment</div>
    <div class="timeline-content">Published "Are the Values of LLMs Structurally Aligned with Humans? A Causal Perspective" in ACL 2025 Findings (Corresponding Author).</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">2024</div>
    <div class="timeline-title">ICLR 2024 Spotlight &amp; CogSci 2024</div>
    <div class="timeline-subtitle">Decision-Making Agents &amp; Social Intelligence</div>
    <div class="timeline-content">Published "CivRealm" at ICLR 2024 (Spotlight, Co-first Author) and "Evaluating and Modeling Social Intelligence" at CogSci 2024 (First Author).</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">2023</div>
    <div class="timeline-title">NeurIPS 2023 Publication</div>
    <div class="timeline-subtitle">Advances in Neural Information Processing Systems</div>
    <div class="timeline-content">Published "Generalized Belief Transport" at NeurIPS 2023 (First Author).</div>
  </div>
</div>

<h2>Connect</h2>
<div class="social-links">
  <a href="mailto:{{ site.author.email }}" class="social-link">
    <span>Email</span>
  </a>
  <a href="{{ site.openreview }}" class="social-link" target="_blank" rel="noopener">
    <span>OpenReview</span>
  </a>
  <a href="https://github.com/{{ site.github_username }}" class="social-link" target="_blank" rel="noopener">
    <span>GitHub</span>
  </a>
  {% if site.google_scholar and site.google_scholar != "" %}
  <a href="{{ site.google_scholar }}" class="social-link" target="_blank" rel="noopener">
    <span>Google Scholar</span>
  </a>
  {% endif %}
  {% if site.linkedin and site.linkedin != "" %}
  <a href="{{ site.linkedin }}" class="social-link" target="_blank" rel="noopener">
    <span>LinkedIn</span>
  </a>
  {% endif %}
</div>
