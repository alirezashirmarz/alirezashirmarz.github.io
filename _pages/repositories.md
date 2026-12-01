---
layout: page
title: software
permalink: /repositories/
nav: true
nav_order: 5
description: Selected GitHub repositories from research collaborations.
---

<div class="academic-actions"><a href="https://github.com/alirezashirmarz">Personal GitHub ↗</a><a href="https://github.com/dcomp-leris">LERIS GitHub ↗</a></div><div class="academic-grid">{% for r in site.data.software %}<article class="academic-card"><span class="academic-tag">{{ r.category }}</span><h3>{{ r.name | escape }}</h3><p>{{ r.description | escape }}</p><p><small>{{ r.repo | escape }}</small></p><a href="https://github.com/{{ r.repo }}">View source code ↗</a></article>{% endfor %}</div>
