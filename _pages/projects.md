---
layout: page
title: Portfolio
permalink: /projects/
nav: true
nav_order: 2
---

<div>
{% assign entries = site.pages | where_exp: "item", "item.portfolio_order != nil" | sort: "portfolio_order" %}
{% for item in entries %}
<a class="portfolio-entry" href="{{ item.url | relative_url }}">
<img src="{{ item.thumbnail | relative_url }}" alt="">

  <div>
    <h2>{{ item.title }} <span aria-hidden="true">→</span></h2>
    <p>{{ item.summary }}</p>
    <small>{{ item.venue }}</small>
  </div>
</a>
{% endfor %}
</div>
