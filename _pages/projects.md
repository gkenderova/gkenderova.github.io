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

{% include project_nav_link.liquid to='archive' %}
