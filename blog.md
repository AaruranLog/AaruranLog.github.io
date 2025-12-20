<!-- filepath: c:\Users\aarur\Documents\AaruranLog.github.io\blog.md -->
---
layout: default
title: Blog
---

# My Blog

Welcome to my blog! Here, I share thoughts on tech, and life.

{% for post in site.posts %}
<article>
  <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
  <p>{{ post.excerpt }}</p>
  <time>{{ post.date | date: "%B %d, %Y" }}</time>
</article>
{% endfor %}