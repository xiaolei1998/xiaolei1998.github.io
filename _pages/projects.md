---
layout: page
title: Portfolio
permalink: /projects/
nav: true
nav_order: 2
---

<div class="work-list">
  {% assign works = site.projects | where: "category", "work" | sort: "importance" %}
  {% for project in works %}
    <a class="work-item" href="{{ project.url | relative_url }}">
      <img src="{{ project.img | relative_url }}" alt="" loading="lazy">
      <div>
        <h2>{{ project.title }} <span aria-hidden="true">→</span></h2>
        <p>{{ project.description }}</p>
      </div>
    </a>
  {% endfor %}
</div>
