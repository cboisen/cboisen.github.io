---
layout: default
title: Home
---

## Posts

<ul class="post-list">
{% for post in site.posts %}
  <li class="post-list-item">
    <span class="post-date">{{ post.date | date: "%Y-%m-%d" }}</span>
    <h3 class="post-title"><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
    {% if post.excerpt %}
      <p class="post-excerpt">{{ post.excerpt | strip_html }}</p>
    {% endif %}
  </li>
{% endfor %}
</ul>
