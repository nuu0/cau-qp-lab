---
title: News
nav:
  order: 4
  tooltip: Lab News and Updates
---

# {% include icon.html icon="fa-solid fa-newspaper" %}News

Stay up to date with our latest publications, conference presentations, and lab activities.

{% include section.html %}

## Latest News

{% for post in site.posts %}
{% unless post.url contains '/example-post-' %}

### [{{ post.title }}]({{ post.url | relative_url }})

{{ post.date | date: "%B %d, %Y" }}

{% endunless %}
{% endfor %}
