---
layout: default
title: Home
---

# Welcome to My Site

Hey! Welcome to my little corner of the internet.

This is just a place where I share things I've learned, things I've tried, and random stuff I've explored along the way. Nothing too fancy — just personal notes and documentation.

Some of the things you'll find here:

- **Pentesting Notes** – Interesting findings, testing methodologies and things I come across during security assessments.
- **Vulnerability Research** – Exploring vulnerabilities, understanding how they work and documenting my findings.
- **CTF Write-ups** – Challenges I've completed, techniques I've learned and walkthroughs.
- **Tools & Tutorials** – Notes about tools, scripts, commands and useful techniques.
- **Random Tech Stuff** – Anything else I find interesting enough to document.

I'm still learning, so don't expect everything here to be perfect. I just enjoy exploring, learning and sharing what I find.

Feel free to explore!

---

## Latest Write-ups

{% for post in site.posts limit:10 %}

### [{{ post.title }}]({{ post.url | relative_url }})

{{ post.date | date: "%d %B %Y" }}

{{ post.excerpt | strip_html | truncate: 180 }}

---

{% endfor %}

## Vulnerability Research

A collection of vulnerability explorations, security testing notes, proof of concepts and technical findings.

## CTF Write-ups

Notes and walkthroughs from CTF challenges, including enumeration, exploitation and privilege escalation.

## Tools & Tutorials

Useful commands, scripts, tools and step-by-step technical guides.

## Random Notes

Other technical notes, experiments and things worth keeping for future reference.
