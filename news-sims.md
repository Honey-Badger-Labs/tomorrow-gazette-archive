---
title: News Sims
description: Five real-time simulations of a week's space and physics news, made by Tomorrow Gazette, each with its sources and a label saying what is data and what is illustration.
permalink: /news-sims/
wide: true
---

# News Sims

<p class="section-intro">Five stories from one week of space and physics news, December 2026, each turned into a simulation you can watch. They sit outside the numbered run: no prediction and no verdict, just the news, the sources, and an honest label on what is measured and what is drawn. Made with AI tools, like the rest of the show.</p>

<ul class="special-list">
{% for s in site.data.news_sims %}
  <li class="special-card" id="{{ s.id }}">
    <div class="special-card-head">
      <span class="case-meta">News Sim · <time datetime="{{ s.aired | date: '%Y-%m-%d' }}">{{ s.aired | date: '%-d %b %Y' }}</time></span>
      <h2 class="special-title">{{ s.title }}</h2>
    </div>
    <p>{{ s.story }}</p>
    <p><strong>Data or illustration?</strong> {{ s.label }}</p>
    {% assign has_link = false %}{% for l in s.links %}{% assign u = l[1] | strip %}{% if u contains 'https://' %}{% assign has_link = true %}{% endif %}{% endfor %}
    {% if has_link %}<p class="special-links">{% assign first = true %}{% for l in s.links %}{% assign u = l[1] | strip %}{% if u contains 'https://' %}{% unless first %} · {% endunless %}<a href="{{ u }}">{% case l[0] %}{% when 'play' %}Play in your browser{% when 'youtube' %}YouTube{% when 'tiktok' %}TikTok{% else %}{{ l[0] | capitalize }}{% endcase %}</a>{% assign first = false %}{% endif %}{% endfor %}</p>{% endif %}
    <details class="special-sources"><summary>Sources ({{ s.sources.size }})</summary>
      <ol>{% for src in s.sources %}<li><a href="{{ src.url }}">{{ src.title }}</a> · {{ src.publisher }}</li>{% endfor %}</ol>
    </details>
  </li>
{% endfor %}
</ul>
