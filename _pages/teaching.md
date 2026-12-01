---
layout: page
title: teaching
permalink: /teaching/
nav: true
nav_order: 6
description: University appointments, courses and learning resources.
---

{% for t in site.data.teaching %}<section class="academic-record"><span class="academic-tag">{{ t.start }} – {{ t.end }}</span><h2>{{ t.institution | escape }}</h2><p>{{ t.role }} · {{ t.location }}</p><div class="academic-grid">{% for course in t.courses %}<article class="academic-card"><h3>{{ course.name | escape }}</h3><div class="academic-actions">{% assign keys = 'syllabus,slides,video,github,assignments,website' | split: ',' %}{% for key in keys %}{% assign link = course[key] %}{% if link != blank %}<a href="{{ link | escape }}">{{ key | capitalize }} ↗</a>{% endif %}{% endfor %}</div></article>{% endfor %}</div></section>{% endfor %}

## Additional curriculum experience

Undergraduate: advanced programming (Java, Python, C/C++, OOP). Graduate: advanced data mining. See the individual appointment records above for institution-specific courses.
