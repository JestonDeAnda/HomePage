---
layout: page
title: Publications
permalink: /publications/
---

# Publications

Below is a list of my academic publications. You can also view my full profile on [Google Scholar](https://scholar.google.com/) or [DBLP](https://dblp.org/).

{% assign pubs = site.data.publications | sort: 'year' | reverse %}

## CCF-A类工作 (First Author/Corresponding Author)

{% for pub in pubs %}
  {% if pub.type == 'conference' and pub.venue contains 'ICLR' or pub.venue contains 'NeurIPS' or pub.venue contains 'ICML' or pub.venue contains 'ACL' or pub.venue contains 'ICML' or pub.venue contains 'SOCC' %}
    {% if pub.author_type contains '一作' or pub.author_type contains '通讯' %}
<div class="publication-item">
  <div class="publication-content">
    <h3 class="pub-title">{{ pub.title }}</h3>
    <div class="pub-authors">{{ pub.authors }}</div>
    <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
    {% if pub.author_type %}
    <div class="pub-author-type"><strong>{{ pub.author_type }}</strong></div>
    {% endif %}
    
    <div class="pub-links">
      {% if pub.links.paper != "" %}
      <a href="{{ pub.links.paper }}" class="btn btn--small">Paper</a>
      {% endif %}
      {% if pub.links.code != "" %}
      <a href="{{ pub.links.code }}" class="btn btn--small">Code</a>
      {% endif %}
      {% if pub.links.dataset != "" %}
      <a href="{{ pub.links.dataset }}" class="btn btn--small">Dataset</a>
      {% endif %}
      {% if pub.links.poster != "" %}
      <a href="{{ pub.links.poster }}" class="btn btn--small">Poster</a>
      {% endif %}
      {% if pub.links.video != "" %}
      <a href="{{ pub.links.video }}" class="btn btn--small">Video</a>
      {% endif %}
    </div>
    
    {% if pub.description != "" %}
    <div class="pub-description">{{ pub.description }}</div>
    {% endif %}
  </div>
</div>
    {% endif %}
  {% endif %}
{% endfor %}

## CCF-A类工作 (Co-author/Corresponding Author)

{% for pub in pubs %}
  {% if pub.type == 'conference' and pub.venue contains 'ICLR' or pub.venue contains 'NeurIPS' or pub.venue contains 'ICML' or pub.venue contains 'ACL' or pub.venue contains 'ICML' or pub.venue contains 'SOCC' %}
    {% unless pub.author_type contains '一作' or pub.author_type contains '通讯' %}
<div class="publication-item">
  <div class="publication-content">
    <h3 class="pub-title">{{ pub.title }}</h3>
    <div class="pub-authors">{{ pub.authors }}</div>
    <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
    {% if pub.author_type %}
    <div class="pub-author-type"><strong>{{ pub.author_type }}</strong></div>
    {% endif %}
    
    <div class="pub-links">
      {% if pub.links.paper != "" %}
      <a href="{{ pub.links.paper }}" class="btn btn--small">Paper</a>
      {% endif %}
      {% if pub.links.code != "" %}
      <a href="{{ pub.links.code }}" class="btn btn--small">Code</a>
      {% endif %}
      {% if pub.links.dataset != "" %}
      <a href="{{ pub.links.dataset }}" class="btn btn--small">Dataset</a>
      {% endif %}
      {% if pub.links.poster != "" %}
      <a href="{{ pub.links.poster }}" class="btn btn--small">Poster</a>
      {% endif %}
      {% if pub.links.video != "" %}
      <a href="{{ pub.links.video }}" class="btn btn--small">Video</a>
      {% endif %}
    </div>
    
    {% if pub.description != "" %}
    <div class="pub-description">{{ pub.description }}</div>
    {% endif %}
  </div>
</div>
    {% endunless %}
  {% endif %}
{% endfor %}

## Journal Publications

{% for pub in pubs %}
  {% if pub.type == 'journal' %}
<div class="publication-item">
  <div class="publication-content">
    <h3 class="pub-title">{{ pub.title }}</h3>
    <div class="pub-authors">{{ pub.authors }}</div>
    <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
    
    <div class="pub-links">
      {% if pub.links.paper != "" %}
      <a href="{{ pub.links.paper }}" class="btn btn--small">Paper</a>
      {% endif %}
      {% if pub.links.code != "" %}
      <a href="{{ pub.links.code }}" class="btn btn--small">Code</a>
      {% endif %}
      {% if pub.links.dataset != "" %}
      <a href="{{ pub.links.dataset }}" class="btn btn--small">Dataset</a>
      {% endif %}
    </div>
    
    {% if pub.description != "" %}
    <div class="pub-description">{{ pub.description }}</div>
    {% endif %}
  </div>
</div>
  {% endif %}
{% endfor %}

## Workshop & Conference Posters

{% for pub in pubs %}
  {% if pub.type == 'workshop' or pub.type == 'poster' %}
<div class="publication-item">
  <div class="publication-content">
    <h3 class="pub-title">{{ pub.title }}</h3>
    <div class="pub-authors">{{ pub.authors }}</div>
    <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
    
    <div class="pub-links">
      {% if pub.links.paper != "" %}
      <a href="{{ pub.links.paper }}" class="btn btn--small">Paper</a>
      {% endif %}
      {% if pub.links.poster != "" %}
      <a href="{{ pub.links.poster }}" class="btn btn--small">Poster</a>
      {% endif %}
    </div>
  </div>
</div>
  {% endif %}
{% endfor %}

## Preprints & Under Review

{% for pub in pubs %}
  {% if pub.type == 'preprint' %}
<div class="publication-item">
  <div class="publication-content">
    <h3 class="pub-title">{{ pub.title }}</h3>
    <div class="pub-authors">{{ pub.authors }}</div>
    <div class="pub-venue">{{ pub.venue }}, {{ pub.year }}</div>
    
    <div class="pub-links">
      {% if pub.links.paper != "" %}
      <a href="{{ pub.links.paper }}" class="btn btn--small">Paper</a>
      {% endif %}
      {% if pub.links.code != "" %}
      <a href="{{ pub.links.code }}" class="btn btn--small">Code</a>
      {% endif %}
    </div>
  </div>
</div>
  {% endif %}
{% endfor %}

<style>
.publication-item {
  margin-bottom: 2rem;
  padding: 1rem;
  border-radius: 8px;
  background-color: #f8f9fa;
}
.pub-title {
  margin-top: 0;
  color: #2a7ae2;
}
.pub-authors {
  font-size: 0.95rem;
  margin: 0.5rem 0;
}
.pub-venue {
  font-size: 0.9rem;
  color: #666;
  margin: 0.5rem 0;
}
.pub-author-type {
  color: #008000;
  font-weight: bold;
  margin: 0.5rem 0;
}
.pub-links {
  margin: 0.75rem 0;
}
.btn--small {
  padding: 0.25rem 0.75rem;
  font-size: 0.8rem;
  margin-right: 0.5rem;
  margin-bottom: 0.5rem;
  display: inline-block;
}
.pub-description {
  margin-top: 0.75rem;
  font-size: 0.9rem;
  line-height: 1.5;
  color: #333;
}
</style>
