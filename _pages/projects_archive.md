---
layout: page
title: project archive
permalink: /projects/archive/
description: Course projects from my master's program.
nav: false
---

{% assign archived = site.projects | where: "category", "class" | sort: "order_date" | reverse %}
<div class="project-list">
{% for project in archived %}
  {% include projects_list.liquid %}
{% endfor %}
</div>

<p class="project-archive-link"><a href="{{ '/projects/' | relative_url }}">← Back to projects</a></p>
