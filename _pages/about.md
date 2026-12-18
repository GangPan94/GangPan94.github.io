---
permalink: /
title: "Gang (Ernest) Pan"
author_profile: true
---

I am Gang (Ernest) Pan (潘刚), an Assistant Professor of Accounting at the University of Akron, with a Ph.D. in Accounting from the Olin Business School at Washington University in St. Louis.

Grounded in neoclassical economics, my [research](/publications/) examines the efficiency implications of corporate taxation and accounting practices, as well as accounting labor and firm strategy. Alongside my main research agenda, I also explore how agentic AI can be used in accounting practice, research, and teaching.

I invite colleagues to try my [interactive teaching tools](/teaching/), explore innovative ideas in teaching, and examine the effects of teaching innovations.

{% assign recent_news = site.news | sort: "date" | reverse %}
## News
{% if recent_news.size > 0 %}
{% for item in recent_news %}
* **{{ item.date | date: '%b %Y' }}** — {{ item.content | replace: '<p>', '' | replace: '</p>', '' | strip_newlines | strip }}
{% endfor %}
{% else %}
*No recent news.*
{% endif %}
