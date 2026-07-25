---
layout: archive
title: "Experience"
permalink: /experience/
author_profile: true
---

{% include base_path %}


{% assign sorted_experience = site.experience | sort: "weight" %}
{% for post in sorted_experience %}
  {% include archive-single.html %}
{% endfor %}