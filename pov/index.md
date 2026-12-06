---
layout: default
title: POV
permalink: /pov/
description: "Considered positions developed from my reading archive—separating durable, topic-grounded stances from sharper cross-domain bets."
pov: true
---

{% assign topics = site.pov_topics | sort: "order" %}
{% assign living_all = site.pov_living | where_exp: "item", "item.status != 'withdrawn'" %}
{% assign spiky_all = site.pov_spiky | where_exp: "item", "item.status != 'withdrawn'" | sort: "updated_at" | reverse %}

<div class="portfolio-hero">
  <div class="portfolio-breadcrumb">HOME / POV</div>
  <h1 class="portfolio-title">Point of View</h1>
  <div class="pov-meta-bar">
    {% if site.data.pov_meta.last_refreshed_at %}
    <span>Last refreshed {{ site.data.pov_meta.last_refreshed_at | date: "%b %-d, %Y" }}</span>
    <span>&middot;</span>
    {% endif %}
    <span>{{ topics | size }} topics</span>
    <span>&middot;</span>
    <span>{{ living_all | size }} living positions</span>
    <span>&middot;</span>
    <span>{{ spiky_all | size }} spiky takes</span>
  </div>
  <p class="portfolio-lede">
    Considered positions developed from my reading archive&mdash;separating durable, topic-grounded stances from sharper cross-domain bets.
  </p>
</div>

<section class="pov-section pov-section-first" aria-labelledby="living-pov-heading">
  <h2 id="living-pov-heading" class="portfolio-section-title pov-section-heading">Living Point of View</h2>
  <p class="pov-section-subtitle">
    Durable questions grounded in single-topic evidence, revised as new material arrives.
  </p>

  {% for topic in topics %}
    {% assign topic_items = site.pov_living | where: "topic", topic.slug | sort: "updated_at" | reverse %}
    {% if topic_items.size > 0 %}
    <div class="pov-topic-group">
      <div class="pov-topic-group-header">
        <h3 class="pov-topic-group-name">{{ topic.title }}</h3>
        <a class="pov-topic-group-link" href="{{ topic.url | relative_url }}">View topic &rarr;</a>
      </div>
      {% for item in topic_items %}
        {% include pov-living-row.html item=item %}
      {% endfor %}
    </div>
    {% endif %}
  {% endfor %}
</section>

<section class="pov-section" aria-labelledby="spiky-pov-heading">
  <h2 id="spiky-pov-heading" class="portfolio-section-title pov-section-heading">Spiky POV</h2>
  <p class="pov-section-subtitle">
    Original, testable arguments connecting ideas across distinct domains.
  </p>

  <div class="pov-spiky-grid">
    {% for take in spiky_all %}
      {% include pov-spiky-card.html item=take %}
    {% endfor %}
  </div>
</section>
