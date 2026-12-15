---
layout: page
title: Publications
permalink: /publications/
---

{% assign visible_pubs = site.data.publications | where_exp: 'p', 'p.hidden != true' %}
{% assign all_pubs = visible_pubs | sort: 'year' | reverse %}
{% assign published_pubs = all_pubs | where: 'category', 'published' %}
{% assign preprint_pubs = all_pubs | where: 'category', 'preprint' %}
{% assign thesis_pubs = all_pubs | where: 'category', 'thesis' %}

# Publications

Below is a complete list of my academic publications, preprints, and thesis. You can also view my profile on <a href="{{ site.openreview }}" target="_blank" rel="noopener">OpenReview</a>{% if site.google_scholar and site.google_scholar != "" %} or <a href="{{ site.google_scholar }}" target="_blank" rel="noopener">Google Scholar</a>{% endif %}.

<div class="pub-filters" role="group" aria-label="Filter publications">
  <button class="pub-filter-btn active" data-filter="all">All Published ({{ published_pubs | size }})</button>
  <button class="pub-filter-btn" data-filter="lead">First / Corresponding</button>
  <button class="pub-filter-btn" data-filter="conference">Conferences</button>
  <button class="pub-filter-btn" data-filter="journal">Journals</button>
</div>

## Conference &amp; Journal Publications

<div class="pub-list" id="published-list">
{% for pub in published_pubs %}
  <article class="publication-item" data-type="{{ pub.type }}" data-lead="{% if pub.role %}true{% else %}false{% endif %}">
    <div class="publication-content">
      <div class="pub-badges">
        {% if pub.venue_short %}
        <span class="pub-badge pub-badge--venue">{{ pub.venue_short }}</span>
        {% endif %}
        {% if pub.award %}
        <span class="pub-badge pub-badge--award">{{ pub.award }}</span>
        {% endif %}
        {% if pub.role %}
        <span class="pub-badge pub-badge--role">{{ pub.role }}</span>
        {% endif %}
      </div>
      <h3 class="pub-title">{{ pub.title }}</h3>
      <div class="pub-authors">{{ pub.authors | replace: 'Junqi Wang', '<strong class="pub-author-self">Junqi Wang</strong>' }}</div>
      <div class="pub-venue"><em>{{ pub.venue }}</em>{% if pub.details %}, {{ pub.details }}{% endif %}, {{ pub.year }}</div>
      {% if pub.links %}
      <div class="pub-links">
        {% if pub.links.paper and pub.links.paper != "" %}
        <a href="{{ pub.links.paper }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Paper</a>
        {% endif %}
        {% if pub.links.arxiv and pub.links.arxiv != "" %}
        <a href="{{ pub.links.arxiv }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">arXiv</a>
        {% endif %}
        {% if pub.links.openreview and pub.links.openreview != "" %}
        <a href="{{ pub.links.openreview }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">OpenReview</a>
        {% endif %}
        {% if pub.links.code and pub.links.code != "" %}
        <a href="{{ pub.links.code }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Code</a>
        {% endif %}
        {% if pub.links.dataset and pub.links.dataset != "" %}
        <a href="{{ pub.links.dataset }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Dataset</a>
        {% endif %}
        {% if pub.links.project and pub.links.project != "" %}
        <a href="{{ pub.links.project }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Project</a>
        {% endif %}
      </div>
      {% endif %}
    </div>
  </article>
{% endfor %}
</div>

## Preprints &amp; Under Review

<div class="pub-list">
{% for pub in preprint_pubs %}
  <article class="publication-item publication-item--preprint">
    <div class="publication-content">
      <div class="pub-badges">
        {% if pub.venue_short %}
        <span class="pub-badge pub-badge--preprint">{{ pub.venue_short }}</span>
        {% endif %}
        {% if pub.role %}
        <span class="pub-badge pub-badge--role">{{ pub.role }}</span>
        {% endif %}
      </div>
      <h3 class="pub-title">{{ pub.title }}</h3>
      <div class="pub-authors">{{ pub.authors | replace: 'Junqi Wang', '<strong class="pub-author-self">Junqi Wang</strong>' }}</div>
      <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
      {% if pub.links %}
      <div class="pub-links">
        {% if pub.links.paper and pub.links.paper != "" %}
        <a href="{{ pub.links.paper }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Paper</a>
        {% endif %}
        {% if pub.links.arxiv and pub.links.arxiv != "" %}
        <a href="{{ pub.links.arxiv }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">arXiv</a>
        {% endif %}
        {% if pub.links.openreview and pub.links.openreview != "" %}
        <a href="{{ pub.links.openreview }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">OpenReview</a>
        {% endif %}
        {% if pub.links.code and pub.links.code != "" %}
        <a href="{{ pub.links.code }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Code</a>
        {% endif %}
      </div>
      {% endif %}
    </div>
  </article>
{% endfor %}
</div>

## Thesis

<div class="pub-list">
{% for pub in thesis_pubs %}
  <article class="publication-item publication-item--thesis">
    <div class="publication-content">
      <div class="pub-badges">
        <span class="pub-badge pub-badge--venue">{{ pub.venue_short }}</span>
      </div>
      <h3 class="pub-title">{{ pub.title }}</h3>
      <div class="pub-authors">{{ pub.authors | replace: 'Junqi Wang', '<strong class="pub-author-self">Junqi Wang</strong>' }}</div>
      <div class="pub-venue"><em>{{ pub.venue }}</em>{% if pub.details %} &middot; {{ pub.details }}{% endif %}, {{ pub.year }}</div>
      {% if pub.links %}
      <div class="pub-links">
        {% if pub.links.paper and pub.links.paper != "" %}
        <a href="{{ pub.links.paper }}" class="btn btn--small btn--outline" target="_blank" rel="noopener">Dissertation</a>
        {% endif %}
      </div>
      {% endif %}
    </div>
  </article>
{% endfor %}
</div>

<script>
(function() {
  var buttons = document.querySelectorAll('.pub-filter-btn');
  var items = document.querySelectorAll('#published-list .publication-item');
  buttons.forEach(function(btn) {
    btn.addEventListener('click', function() {
      buttons.forEach(function(b) { b.classList.remove('active'); });
      btn.classList.add('active');
      var filter = btn.getAttribute('data-filter');
      items.forEach(function(item) {
        var show =
          filter === 'all' ||
          (filter === 'lead' && item.getAttribute('data-lead') === 'true') ||
          item.getAttribute('data-type') === filter;
        item.style.display = show ? '' : 'none';
      });
    });
  });
})();
</script>
