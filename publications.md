---
layout: page
title: Publications
permalink: /publications/
---

# Publications

Below is a list of my academic publications. You can also view my profile on <a href="https://scholar.google.com/" target="_blank" rel="noopener">Google Scholar</a>.

{% assign pubs = site.data.publications | sort: 'year' | reverse %}

## Selected Papers (First / Corresponding Author)

{% for pub in pubs %}
  {% if pub.author_type == '一作' or pub.author_type == '通讯' or pub.author_type == '共同一作' %}
    {% if pub.venue contains 'ICLR' or pub.venue contains 'NeurIPS' or pub.venue contains 'ICML' or pub.venue contains 'ACL' or pub.venue contains 'CogSci' or pub.venue contains 'Entropy' or pub.venue contains 'SOCC' or pub.venue contains 'IEEE Transactions' %}
<div class="publication-item">
  <div class="publication-content">
    <h3 class="pub-title">{{ pub.title }}</h3>
    <div class="pub-authors">{{ pub.authors }}</div>
    <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
    {% if pub.author_type %}
    <span class="pub-author-type">{{ pub.author_type }}</span>
    {% endif %}
    
    <div class="pub-links">
      {% if pub.links.paper != "" %}
      <a href="{{ pub.links.paper }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Paper</a>
      {% endif %}
      {% if pub.links.code != "" %}
      <a href="{{ pub.links.code }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Code</a>
      {% endif %}
      {% if pub.links.dataset != "" %}
      <a href="{{ pub.links.dataset }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Dataset</a>
      {% endif %}
    </div>
  </div>
</div>
    {% endif %}
  {% endif %}
{% endfor %}

## Other Publications

{% for pub in pubs %}
  {% unless pub.author_type == '一作' or pub.author_type == '通讯' or pub.author_type == '共同一作' %}
    {% if pub.type != 'thesis' and pub.type != 'preprint' %}
<div class="publication-item">
  <div class="publication-content">
    <h3 class="pub-title">{{ pub.title }}</h3>
    <div class="pub-authors">{{ pub.authors }}</div>
    <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
    {% if pub.author_type %}
    <span class="pub-author-type">{{ pub.author_type }}</span>
    {% endif %}
    
    <div class="pub-links">
      {% if pub.links.paper != "" %}
      <a href="{{ pub.links.paper }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Paper</a>
      {% endif %}
      {% if pub.links.code != "" %}
      <a href="{{ pub.links.code }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Code</a>
      {% endif %}
    </div>
  </div>
</div>
    {% endif %}
  {% endunless %}
{% endfor %}

## Preprints & Under Review

{% for pub in pubs %}
  {% if pub.type == 'preprint' %}
<div class="publication-item">
  <div class="publication-content">
    <h3 class="pub-title">{{ pub.title }}</h3>
    <div class="pub-authors">{{ pub.authors }}</div>
    <div class="pub-venue">{{ pub.venue }}, {{ pub.year }}</div>
    {% if pub.author_type %}
    <span class="pub-author-type">{{ pub.author_type }}</span>
    {% endif %}
    
    <div class="pub-links">
      {% if pub.links.paper != "" %}
      <a href="{{ pub.links.paper }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Paper</a>
      {% endif %}
      {% if pub.links.code != "" %}
      <a href="{{ pub.links.code }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Code</a>
      {% endif %}
    </div>
  </div>
</div>
  {% endif %}
{% endfor %}

## Thesis

{% for pub in pubs %}
  {% if pub.type == 'thesis' %}
<div class="publication-item">
  <div class="publication-content">
    <h3 class="pub-title">{{ pub.title }}</h3>
    <div class="pub-authors">{{ pub.authors }}</div>
    <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
    {% if pub.advisor %}
    <div style="margin-top: 0.5rem; color: var(--color-text-light);">Advisor: {{ pub.advisor }}</div>
    {% endif %}
    
    <div class="pub-links">
      {% if pub.links.paper != "" %}
      <a href="{{ pub.links.paper }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">PDF</a>
      {% endif %}
    </div>
  </div>
</div>
  {% endif %}
{% endfor %}
