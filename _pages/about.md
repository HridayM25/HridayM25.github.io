---
permalink: /
title: #
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am an MSc student supervised by Matthew Taylor. I am interested in continual learning, partial observability and memory in RL agents.

## Presentations

{% for talk in site.talks reversed %}
- **{{ talk.title }}**, {{ talk.venue }}, {{ talk.date | date: "%B %Y" }}{% if talk.slidesurl %} · [Slides]({{ talk.slidesurl | relative_url }}){% endif %}
{% endfor %}
