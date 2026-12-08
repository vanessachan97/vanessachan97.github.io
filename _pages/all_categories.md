---
title: All Categories
layout: post
categories: category_page
---

<h2>{{ page.title | default: "Guides" }}</h2>
<div>
  <ul>
    {% assign page_category = page.categories | first %}
    {% for c in site.categories %}
      {% if c.categories contains page_category %}
      <li>
        <strong>
          <a href="{{ c.url | relative_url }}">
            {{ c.title | escape }}
          </a>
      </li>
      {% endif %}
    {% endfor %}
  </ul>
</div>
