---
layout: default
title: Blog
permalink: /blog/
sitemap: false
---

<header class="page-header">
    <h1 class="page-title">Blog</h1>
    <p class="page-subtitle">Notes and updates.</p>
</header>

<div class="pub-list">
    {% for post in site.posts %}
    <article class="news-item" style="grid-template-columns: 110px 1fr; padding: 0.9rem 0;">
        <span class="news-date">{{ post.date | date: "%Y-%m-%d" }}</span>
        <div>
            <h2 style="font-size: 1.08rem; margin-bottom: 0.35rem;">
                <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
            </h2>
            <div style="font-size: 0.92rem; color: var(--text-muted);">{{ post.excerpt }}</div>
        </div>
    </article>
    {% endfor %}
</div>
