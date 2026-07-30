---
layout: single
title: "Education"
permalink: /education/
author_profile: true
---

{% include base_path %}


{% assign sorted_education  = site.education  | sort: "weight" %}
{% for post in sorted_education  %}
  {% include archive-single.html %}
{% endfor %}