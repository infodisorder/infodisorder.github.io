---
title: "Team"
permalink: /team/
---

{% for p in site.data.people %}- **{{ p.name }}**, {{ p.role }}, {{ p.institution }}
{% endfor %}
