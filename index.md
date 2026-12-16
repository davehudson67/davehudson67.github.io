---
layout: default
---
# Small apps that do one job well

<p class="lead">Mclean App Studio is Dave Hudson's home for apps about wildlife, field science and running a holiday let. Each app has its own privacy policy, support page and a way to delete your data.</p>

<div class="apps" id="apps">
{% assign studio = site.data.apps | where: "group", "studio" %}{% for a in studio %}
<a class="card" href="{{ '/apps/' | append: a.path | append: '/' | relative_url }}">
  <img src="{{ '/assets/icons/' | append: a.path | append: '.png' | relative_url }}" alt="" width="64" height="64">
  <span><b>{{ a.name }}</b><small>{{ a.tagline }}</small><br><span class="tag">{{ a.status }}</span></span>
</a>
{% endfor %}
</div>

## Research apps
<p>Built by Dave Hudson for research projects at the University of Exeter. These have their own privacy terms and research contacts.</p>

<div class="apps">
{% assign research = site.data.apps | where: "group", "research" %}{% for a in research %}
<a class="card" href="{{ '/apps/' | append: a.path | append: '/' | relative_url }}">
  <img src="{{ '/assets/icons/' | append: a.path | append: '.png' | relative_url }}" alt="" width="64" height="64">
  <span><b>{{ a.name }}</b><small>{{ a.tagline }}</small><br><span class="tag">{{ a.status }}</span></span>
</a>
{% endfor %}
</div>
