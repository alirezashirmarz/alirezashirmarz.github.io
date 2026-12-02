---
layout: page
title: publications
permalink: /publications/
nav: true
nav_order: 2
description: Published journal articles, conference papers, books and translations.
---

<div class="academic-actions"><a href="https://scholar.google.com/citations?user=zatA3BwAAAAJ">Google Scholar ↗</a><a href="https://orcid.org/0000-0003-4296-0002">ORCID ↗</a></div>
<div class="academic-filters"><input id="paper-search" type="search" placeholder="Search title, author or venue" aria-label="Search publications"><select id="paper-category" aria-label="Publication type"><option value="">All types</option><option>Journal</option><option>Conference</option><option>Book</option></select><select id="paper-year" aria-label="Publication year"><option value="">All years</option>{% assign years = site.data.publication_list | map: 'year' | compact | uniq | sort | reverse %}{% for year in years %}<option>{{ year }}</option>{% endfor %}</select></div>
<p id="paper-count" aria-live="polite"></p>
{% assign groups = site.data.publication_list | group_by: 'category' %}
{% for group in groups %}
<section class="paper-group"><h2>{{ group.name }}</h2>{% assign papers = group.items | sort: 'year' | reverse %}{% for paper in papers %}<article class="academic-record paper-record" data-category="{{ paper.category }}" data-year="{{ paper.year }}"><span class="academic-tag">{{ paper.category }} {% if paper.year %} · {{ paper.year }}{% endif %}</span><h3>{{ paper.title | escape }}</h3><p>{{ paper.authors | escape }}</p><p><em>{{ paper.venue | escape }}</em></p><p>{% if paper.doi != blank %}<a href="https://doi.org/{{ paper.doi }}">DOI ↗</a> · {% endif %}{% if paper.url != blank %}<a href="{{ paper.url | escape }}">Publisher ↗</a> · {% endif %}<a href="https://scholar.google.com/scholar?q={{ paper.title | url_encode }}">Find on Scholar ↗</a></p></article>{% endfor %}</section>
{% endfor %}
<script>
(function(){const q=document.getElementById('paper-search'),c=document.getElementById('paper-category'),y=document.getElementById('paper-year'),count=document.getElementById('paper-count'),rows=[...document.querySelectorAll('.paper-record')];function filter(){let n=0;for(const row of rows){const show=row.textContent.toLowerCase().includes(q.value.toLowerCase())&&(!c.value||row.dataset.category===c.value)&&(!y.value||row.dataset.year===y.value);row.hidden=!show;if(show)n++;}for(const g of document.querySelectorAll('.paper-group'))g.hidden=![...g.querySelectorAll('.paper-record')].some(r=>!r.hidden);count.textContent=n+' publications';}q.addEventListener('input',filter);c.addEventListener('change',filter);y.addEventListener('change',filter);filter();})();
</script>
