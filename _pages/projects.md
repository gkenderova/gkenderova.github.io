---
layout: page
title: projects
permalink: /projects/
description: Research and case studies, most recent first.
nav: true
nav_order: 3
---

{% assign work = site.projects | where: "category", "work" | sort: "order_date" | reverse %}
<div class="project-list gallery">
{% for project in work %}
  {% include projects_list.liquid %}
{% endfor %}
</div>

<p class="project-archive-link">Looking for older class projects? See the <a href="{{ '/projects/archive/' | relative_url }}">archive</a>.</p>
