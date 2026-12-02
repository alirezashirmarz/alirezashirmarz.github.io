---
layout: page
title: supervision
permalink: /people/
nav: true
nav_order: 7
description: Thesis supervision, co-advising and examination.
---

<p>Supervision and co-advising records cover undergraduate and master's research in computer networks, intelligent systems and real-time applications.</p><h2>Expected in 2027</h2><div class="academic-grid">{% for s in site.data.students %}{% if s.status == 'Expected' %}<article class="academic-card"><span class="academic-tag">{{ s.degree }} · Expected {{ s.year }}</span><h3>{{ s.name | escape }}</h3><p>{{ s.title | escape }}</p></article>{% endif %}{% endfor %}</div><h2>Earlier supervision and advising records</h2><div class="academic-grid">{% for s in site.data.students %}{% unless s.status == 'Expected' %}<article class="academic-card"><span class="academic-tag">{{ s.degree }} · {{ s.year }}</span><h3>{% if s.name != blank %}{{ s.name | escape }}{% else %}Thesis advising record{% endif %}</h3><p>{{ s.title | escape }}</p>{% if s.link != blank %}<a href="{{ s.link }}">Thesis ↗</a>{% endif %}</article>{% endunless %}{% endfor %}</div><p>Academic examination: more than 15 MSc dissertation jury memberships.</p>
