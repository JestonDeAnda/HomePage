---
layout: page
title: Publications
permalink: /publications/
---

# Publications

Below is a list of my academic publications. You can also view my profile on <a href="https://scholar.google.com/" target="_blank" rel="noopener">Google Scholar</a>.

{% assign pubs = site.data.publications | sort: 'year' | reverse %}

## Published

{% for pub in pubs %}
  {% if pub.type != 'preprint' %}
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
{% endfor %}

## Under Review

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
