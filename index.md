---
layout: default
---
# Small apps that do one job well

<p class="lead">Mclean App Studio is Dave Hudson's home for apps about wildlife, field science and running a holiday let. Each app has its own privacy policy, support page and a way to delete your data.</p>

<div class="apps" id="apps">
{% for a in site.data.apps %}
<a class="card" href="{{ '/apps/' | append: a.path | append: '/' | relative_url }}">
  <img src="{{ '/assets/icons/' | append: a.path | append: '.png' | relative_url }}" alt="" width="64" height="64">
  <span><b>{{ a.name }}</b><small>{{ a.tagline }}</small><br><span class="tag">{{ a.status }}</span></span>
</a>
{% endfor %}
</div>
