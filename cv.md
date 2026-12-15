---
layout: page
title: CV
permalink: /cv/
---

# Curriculum Vitae

<div style="margin-bottom: 2rem;">
  <button type="button" onclick="window.print()" class="btn btn--primary" style="background-color: var(--color-primary); color: white;">
    Print / Save CV as PDF
  </button>
</div>

## Contact Information

<div class="card">
  <div class="social-links">
    <a href="mailto:{{ site.author.email }}" class="social-link">
      <span>{{ site.author.email }}</span>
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
  <p style="margin-top: 1rem; color: var(--color-text-light);">Location: Beijing, China</p>
</div>

## Education

<div class="cv-section">
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">PhD in Pure Mathematics</div>
      <div class="cv-date">2010.9 - 2018.1</div>
    </div>
    <div class="cv-org">Rutgers University, Newark, NJ</div>
    <div class="cv-description">
      <p><strong>Advisor:</strong> Prof. Yiannis Sakellaridis</p>
      <p><strong>Thesis:</strong> Forms of homogeneous spherical varieties</p>
    </div>
  </div>
  
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">Bachelor of Science in Physics</div>
      <div class="cv-date">2006.9 - 2010.6</div>
    </div>
    <div class="cv-org">Zhejiang University, Hangzhou, China</div>
    <div class="cv-description">
      <p>College of Science & Chu Kochen Honors College</p>
    </div>
  </div>
</div>

## Professional Experience

<div class="cv-section">
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">Researcher</div>
      <div class="cv-date">2023.2 - Present</div>
    </div>
    <div class="cv-org">Beijing Institute for General Artificial Intelligence (BIGAI)</div>
    <div class="cv-description">
      <ul>
        <li>Leading value learning and driver project, one of three core research tasks in the General Agent Center</li>
        <li>Developing value-aligned autonomous agents and human-AI cooperative systems</li>
      </ul>
    </div>
  </div>
  
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">Data Mining Researcher</div>
      <div class="cv-date">2021.9 - 2022.2</div>
    </div>
    <div class="cv-org">NetEase Interactive Entertainment</div>
    <div class="cv-description">
      <ul>
        <li>Worked on game AI and player behavior analysis for SLG games</li>
        <li>Optimized matching algorithms for battle royale game modes</li>
      </ul>
    </div>
  </div>
  
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">Postdoctoral Researcher</div>
      <div class="cv-date">2019.2 - 2021.8</div>
    </div>
    <div class="cv-org">Rutgers University, Department of Mathematics</div>
    <div class="cv-description">
      <ul>
        <li>CoDaS Lab, Machine Learning Direction</li>
        <li>Focused on statistical cooperation theory and reinforcement learning</li>
      </ul>
    </div>
  </div>
  
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">Part-Time Lecturer</div>
      <div class="cv-date">2018 - 2019</div>
    </div>
    <div class="cv-org">Rutgers University - Newark</div>
    <div class="cv-description">
      <ul>
        <li>Taught undergraduate mathematics courses</li>
      </ul>
    </div>
  </div>
  
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">Teaching Assistant</div>
      <div class="cv-date">2010 - 2018</div>
    </div>
    <div class="cv-org">Rutgers University, Department of Mathematics</div>
    <div class="cv-description">
      <ul>
        <li>Supported courses in calculus, linear algebra, and mathematical analysis</li>
      </ul>
    </div>
  </div>
</div>

## Selected Research Projects

<div class="card">
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">ASIST: Artificial Social Intelligence for Successful Teams</div>
      <div class="cv-date">2019.12 - 2021.4</div>
    </div>
    <div class="cv-org">DARPA Funded Project</div>
    <div class="cv-description">
      <ul>
        <li>Mathematical lead for Rutgers research group</li>
        <li>Focused on modeling cooperative behavior and theory of mind in human teams</li>
      </ul>
    </div>
  </div>
</div>

<div class="card">
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">XAI: Explainable AI</div>
      <div class="cv-date">2019.1 - 2021.4</div>
    </div>
    <div class="cv-org">DARPA Funded Project</div>
    <div class="cv-description">
      <ul>
        <li>Developed framework for cooperative communication in explainable AI systems</li>
        <li>Applied optimal transport theory to unify existing models</li>
      </ul>
    </div>
  </div>
</div>

<div class="card">
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">Natural Human Value System Construction & Verification</div>
      <div class="cv-date">2023.8 - Present</div>
    </div>
    <div class="cv-org">Wuhan National High-Tech Zone Open Project</div>
    <div class="cv-description">
      <ul>
        <li>Primary researcher responsible for value function modeling and validation</li>
      </ul>
    </div>
  </div>
</div>

<div class="card">
  <div class="cv-item">
    <div class="cv-header">
      <div class="cv-title">Visual Pathway Feature Coding Research</div>
      <div class="cv-date">2024.8 - Present</div>
    </div>
    <div class="cv-org">National Natural Science Foundation Project</div>
    <div class="cv-description">
      <ul>
        <li>Studying feature integration in human face recognition</li>
        <li>Using reverse engineering approaches to model dynamic neural mechanisms</li>
      </ul>
    </div>
  </div>
</div>

## Skills

<div class="skills-grid">
  <div class="skill-category">
    <h4 class="skill-category-title">Programming</h4>
    <ul class="skill-list">
      <li>Python</li>
      <li>PyTorch</li>
      <li>TensorFlow</li>
      <li>NumPy</li>
      <li>MATLAB</li>
      <li>C++</li>
    </ul>
  </div>
  <div class="skill-category">
    <h4 class="skill-category-title">Machine Learning</h4>
    <ul class="skill-list">
      <li>Reinforcement Learning</li>
      <li>LLMs</li>
      <li>Bayesian Methods</li>
      <li>Optimization</li>
    </ul>
  </div>
  <div class="skill-category">
    <h4 class="skill-category-title">Mathematics</h4>
    <ul class="skill-list">
      <li>Optimal Transport</li>
      <li>Algebraic Geometry</li>
      <li>Statistical Inference</li>
    </ul>
  </div>
  <div class="skill-category">
    <h4 class="skill-category-title">Tools</h4>
    <ul class="skill-list">
      <li>Git</li>
      <li>Docker</li>
      <li>Jupyter</li>
      <li>LaTeX</li>
      <li>HPC Clusters</li>
    </ul>
  </div>
</div>

## Languages

<div class="card">
  <ul>
    <li><strong>Chinese:</strong> Native</li>
    <li><strong>English:</strong> Fluent</li>
  </ul>
</div>
