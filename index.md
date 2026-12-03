---
layout: default
title: Home
---

# Welcome to My Cybersecurity Blog

**Welcome to my personal cybersecurity research platform.**

**Here, I document my penetration testing experiences, vulnerability research, CTF challenges and technical tutorials.**

---

## Latest Write-ups

<section id="writeups"></section>

{% for post in site.posts limit:10 %}

### [{{ post.title }}]({{ post.url | relative_url }})

{{ post.date | date: "%d %B %Y" }}

{{ post.excerpt | strip_html | truncate: 180 }}

---

{% endfor %}

## Vulnerability Research

<section id="vulnerability"></section>

Explore my web application and API security research, vulnerability analysis and penetration testing findings.

## CTF Write-ups

<section id="ctf"></section>

Capture The Flag challenges, exploitation techniques and walkthroughs.

## Tools & Tutorials

<section id="tools"></section>

Technical guides, security tools and penetration testing tutorials.
