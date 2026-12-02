---
layout: page
title: projects
permalink: /projects/
nav: true
nav_order: 4
description: Academic research, industrial R&D and engineering projects.
---

<div class="academic-grid">{% for p in site.data.projects %}<article class="academic-card"><span class="academic-tag">{{ p.category }} {% if p.period != blank %} · {{ p.period }}{% endif %}</span><h3>{{ p.name | escape }}</h3><p><strong>{{ p.organization | escape }}</strong></p><p>{{ p.description | escape }}</p><div class="academic-actions">{% if p.link != blank %}<a href="{{ p.link }}">Details ↗</a>{% endif %}{% if p.video != blank %}<a href="{{ p.video }}">Video ↗</a>{% endif %}{% if p.github != blank %}<a href="{{ p.github }}">GitHub ↗</a>{% endif %}</div></article>{% endfor %}</div>
