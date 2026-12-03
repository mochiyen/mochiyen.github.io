---
layout: default
title: Home
---

<h1>Welcome to My Cybersecurity Blog</h1>

<p class="intro-text">
  Welcome to my personal cybersecurity research platform.
</p>

<p class="intro-text">
  Here, I document my penetration testing experiences,
  vulnerability research, CTF challenges and technical tutorials.
</p>

<hr>

<h2>Latest Write-ups</h2>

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
