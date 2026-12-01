---
layout: page
title: experience
permalink: /cv/
nav: true
nav_order: 8
description: Academic appointments, education, industry experience and academic service.
---

## Professional experience

{% for e in site.data.experience %}<article class="academic-record"><span class="academic-tag">{{ e.period }}</span><h3>{{ e.role | escape }}</h3><p><strong>{{ e.organization | escape }}</strong></p><p>{{ e.description | escape }}</p></article>{% endfor %}

## Education

- **PhD, Computer Engineering (Computer Architecture), 2017–2020** — Azad University, Tehran. Autonomous network performance improvement in SDN.
- **MSc, Network Engineering, 2012–2014** — Amirkabir University of Technology. Video streaming over VANET with QoS improvement.
- **BSc, Computer Engineering (Hardware), 2003–2009** — Shahed University. AVR-based audio processing.

## Honors

National merit-based tuition waivers for bachelor's and master's studies; ranked first among MSc graduates; doctoral high distinction.

## Academic service

Peer review for journals including Computer Networks, Journal of Cloud Computing, IEEE TNSM and The Journal of Supercomputing; conference reviewing for NOMS, NetSoft and SBRC. Invited research presentations at P4 Developer Days, UNICAMP, IFPB and SMARTNESS Hour.

## Professional development

6G Vision and 6G Evolution (University of Glasgow / Coursera, 2026); blockchain development (2023); Kubernetes (2023).

## Academic profiles and contact

[Google Scholar](https://scholar.google.com/citations?user=zatA3BwAAAAJ) · [LinkedIn](https://www.linkedin.com/in/alirezashirmarz/) · [ORCID](https://orcid.org/0000-0003-4296-0002) · [GitHub](https://github.com/alirezashirmarz) · [Email](mailto:ashirmarz@ufscar.br)
