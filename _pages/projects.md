---
layout: archive
title: "Projects"
permalink: /projects/
---

{% include base_path %}


{% assign sorted_projects = site.projects | sort: "weight" %}
{% for post in sorted_projects %}
  {% include archive-single.html %}
{% endfor %}