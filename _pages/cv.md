---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* PhD in Mathematics, LPSM, Sorbonne Université (ED 386), 2027 – 2029 (expected)
  * Advisors: Raphaël Pinot, Sylvain Le Corff
* Master MVA (Mathématiques, Vision, Apprentissage), 2025 – 2026
* École polytechnique, ingénieur polytechnicien (X2022)

Research experience
======
* 2026: Research intern, NYU Tandon School of Engineering (FRE Department)
  * A feudal partially-hierarchical POMDP for sustainable maritime fleet scheduling (MAPPO)
* Research intern, McGill University

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
