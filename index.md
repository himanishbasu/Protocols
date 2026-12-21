---
title: Protocols
---

# Protocols

{% assign files = site.static_files | sort: "name" %}
<ul>
{% for f in files %}
  {% if f.extname == ".html" or f.extname == ".pdf" %}
  {% unless f.path contains "/assets/" %}
  <li><a href="{{ f.path | relative_url }}">{{ f.name }}</a></li>
  {% endunless %}
  {% endif %}
{% endfor %}
</ul>
