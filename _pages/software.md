---
title: "Software"
layout: page
permalink: /software/
math: true
---

# Software

{% comment %}Software comes from myCV's data/software.yml (see scripts/sync_cv.py), grouped by role as on the CV.{% endcomment %}
{% assign software = site.data.software | where_exp: "s", "s.website != false" %}
{% assign groups = "author:Author|contributor:Contributor" | split: "|" %}

{% for group in groups %}
{% assign role = group | split: ":" | first %}
{% assign projects = software | where: "role", role %}
{% if projects.size > 0 %}
<h2>{{ group | split: ":" | last }}</h2>
{% for project in projects %}
<div class="section-card" markdown="0">
<h3>{{ project.name }}</h3>
{% if project.homepage or project.repo or project.docs or project.paper %}
<div class="pub-actions" style="margin-bottom: var(--space-3);">
{% if project.homepage %}<a href="{{ project.homepage }}" target="_blank" class="btn-pill btn-website">Website</a>{% endif %}
{% if project.repo %}<a href="{{ project.repo }}" target="_blank" class="btn-pill btn-git">Code</a>{% endif %}
{% if project.docs %}<a href="{{ project.docs }}" target="_blank" class="btn-pill btn-link">Docs</a>{% endif %}
{% if project.paper %}<a href="{{ project.paper }}" target="_blank" class="btn-pill btn-link">Paper</a>{% endif %}
</div>
{% endif %}
{% if project.authors %}<p><strong>Authors:</strong> <em>{{ project.authors }}</em></p>{% endif %}
<div class="text-justify">{{ project.description | default: project.summary | markdownify }}</div>
</div>
{% endfor %}
{% endif %}
{% endfor %}

{% unless software.size > 0 %}
<p class="text-muted">No software listed yet. Add entries to <code>data/software.yml</code> in the myCV repository.</p>
{% endunless %}
