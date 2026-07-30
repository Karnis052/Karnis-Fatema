---
layout: archive
title: "Education"
permalink: /education/
author_profile: true
---

{% include base_path %}


{% assign sorted_academics = site.academics | sort: "weight" %}
{% for post in sorted_academics %}
  {% include archive-single.html %}
{% endfor %}