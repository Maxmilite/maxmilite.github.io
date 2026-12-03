---
layout: default
title: Home
---

<section class="hero" aria-label="Biography">
    <div class="hero-content">
        <h1 class="hero-name">Fei Yu</h1>

        <div class="hero-bio">
            <p>
                I am currently a first-year master's student co-supervised by
                <a href="https://wenzhengchen.github.io/" target="_blank" rel="noopener noreferrer">Prof. Wenzheng Chen</a>
                (Peking University) and
                <a href="https://haisenzhao.github.io/" target="_blank" rel="noopener noreferrer">Prof. Haisen Zhao</a>
                (Shandong University). I also work as a research intern at
                <a href="https://amap-cvlab.github.io/" target="_blank" rel="noopener noreferrer">AMAP (Alibaba Group)</a>
                and
                <a href="https://depthcore.cn/" target="_blank" rel="noopener noreferrer">DepthCore Intelligence</a>.
            </p>
            <p>
                My research interests lie in <strong>Computer Graphics</strong> and <strong>3D Vision</strong>,
                particularly in <strong>3D representations for deep learning</strong>&mdash;designing effective ways
                to represent 3D geometry and scenes as inputs and outputs for neural networks.
            </p>
        </div>

        <div class="hero-links">
            <a href="mailto:{{ site.email }}" class="social-btn">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <rect x="2" y="4" width="20" height="16" rx="2"></rect>
                    <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"></path>
                </svg>
                <span>Email</span>
            </a>
            <a href="https://github.com/{{ site.github_username }}" class="social-btn" target="_blank" rel="noopener noreferrer">
                <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                    <path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0 1 12 6.844a9.59 9.59 0 0 1 2.504.337c1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.02 10.02 0 0 0 22 12.017C22 6.484 17.522 2 12 2Z"></path>
                </svg>
                <span>GitHub</span>
            </a>
            <a href="{{ site.google_scholar_url }}" class="social-btn" target="_blank" rel="noopener noreferrer">
                <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                    <path d="M12 3 1 9l4 2.18v6L12 21l7-3.82v-6l2-1.09V17h2V9L12 3Zm6.82 6L12 12.72 5.18 9 12 5.28 18.82 9ZM17 15.99l-5 2.73-5-2.73v-3.72L12 15l5-2.73v3.72Z"></path>
                </svg>
                <span>Google Scholar</span>
            </a>
        </div>
    </div>

    <div class="portrait-frame">
        <img src="{{ '/assets/avatar.jpg' | relative_url }}" alt="Portrait of Fei Yu" class="portrait-img">
    </div>
</section>

<section id="news" class="content-section">
    <h2 class="section-heading">News</h2>
    <ul class="news-list">
        {% for item in site.data.news %}
        <li class="news-item">
            <span class="news-date">{{ item.date }}</span>
            <span class="news-text">{{ item.text }}</span>
        </li>
        {% endfor %}
    </ul>
</section>

<section id="publications" class="content-section">
    <h2 class="section-heading">Publications</h2>

    <div class="pub-list">
        {% for pub in site.data.publications %}
            {% include pub-item.html pub=pub %}
        {% endfor %}
    </div>
</section>
