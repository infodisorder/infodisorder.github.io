---
title: "Outputs"
permalink: /outputs/
---

{% if site.data.outputs.size == 0 %}Publications and other outputs will be listed here as they appear.{% endif %}
{% for o in site.data.outputs %}- {{ o.title }}{% if o.venue %}, *{{ o.venue }}*{% endif %}{% if o.year %} ({{ o.year }}){% endif %}{% if o.doi %}. [doi:{{ o.doi }}](https://doi.org/{{ o.doi }}){% elsif o.url %}. [Link]({{ o.url }}){% endif %}
{% endfor %}
