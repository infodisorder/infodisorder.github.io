---
title: "Information disorder, trust and voting"
permalink: /
---

{{ site.data.project.summary }}

**Project:** {{ site.data.project.id }}, {{ site.data.project.title }} ({{ site.data.project.start | slice: 0, 4 }}–{{ site.data.project.end | slice: 0, 4 }}).

## Milestones

{% for m in site.data.milestones %}- **{{ m.due }}**: {{ m.title }}{% if m.status == "done" %} ✓{% endif %}
{% endfor %}

---

<small>{{ site.data.project.acknowledgement }}</small>
