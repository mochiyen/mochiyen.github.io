---
layout: default
title: Home
---

# Welcome to My Site

Hey! Welcome to my noob site.

This is just a place where I share about my life.

Some of the things you'll find here:

- **Nothing**


## Latest Post

{% for post in site.posts limit:10 %}

### [{{ post.title }}]({{ post.url | relative_url }})

{{ post.date | date: "%d %B %Y" }}

{{ post.excerpt | strip_html | truncate: 180 }}

---

{% endfor %}
