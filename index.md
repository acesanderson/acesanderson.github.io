---
layout: default
---

# Aces Anderson

I work in online education and technology. Fifteen years in online learning, three years deep in LLM tooling.

## Recent Posts
<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a> — {{ post.date | date: "%B %d, %Y" }}
    </li>
  {% endfor %}
</ul>
