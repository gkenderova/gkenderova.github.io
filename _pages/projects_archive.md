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

{% include project_nav_link.liquid to='projects' %}
