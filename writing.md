---
layout: default
title: Writing
permalink: /writing/
description: "Technical writing on applied AI, LLM systems, computer vision, backend reliability, local models, and product engineering."
---

<section class="page-header">
  <h1>Writing</h1>
  <p>Engineering notes, technical essays, and working ideas across AI, software, and science.</p>
</section>

<section class="panel writing-callout">
  <h2>What I write about</h2>
  <p>
    This section is for applied technical writing, not content for content's sake. Expect notes on computer vision,
    local models, backend systems, AI tooling, product lessons, and occasional science-heavy curiosity.
  </p>
  <p>
    If you want to follow new posts, the site has an RSS feed at <a href="{{ '/feed.xml' | relative_url }}">/feed.xml</a>.
  </p>
</section>

<section class="panel writing-featured" aria-labelledby="featured-writing">
  <div class="section-heading">
    <p class="eyebrow">Highlights</p>
    <h2 id="featured-writing">Featured technical posts</h2>
  </div>
  <div class="writing-feature-grid">
    <article class="writing-card">
      <p class="meta">LLMs · PyTorch · Training</p>
      <h3><a href="{{ '/writing/building-tenslam-minilm/' | relative_url }}">Building Tenslam MiniLM</a></h3>
      <p>Training two decoder-only Transformers from scratch, plus the evaluation bug that made a metric look better than it was.</p>
    </article>
    <article class="writing-card">
      <p class="meta">Computer Vision · Android</p>
      <h3><a href="{{ '/writing/building-real-time-ai-gym-trainer/' | relative_url }}">Building a Real-Time AI Gym Trainer</a></h3>
      <p>What it takes to make a camera-to-feedback loop feel usable on-device: filtering, state machines, latency, and failure modes.</p>
    </article>
    <article class="writing-card">
      <p class="meta">Local Models · Practical notes</p>
      <h3><a href="{{ '/writing/running-small-llms-locally/' | relative_url }}">Running Small LLMs Locally</a></h3>
      <p>Field notes on smaller models, where they help, and how to keep expectations grounded.</p>
    </article>
    <article class="writing-card">
      <p class="meta">Motion · Physical AI</p>
      <h3><a href="{{ '/writing/why-i-am-building-motion-intelligence/' | relative_url }}">Why I’m Building Motion Intelligence</a></h3>
      <p>Motivation and technical framing for turning video into structured movement information.</p>
    </article>
  </div>
</section>

<section class="panel">
  <div class="post-list">
    {% for post in site.posts %}
      {% assign category = post.tags | first %}
      <article class="post-item">
        <p class="meta"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>{% if category %} · {{ category }}{% endif %}</p>
        <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
        <p>{{ post.excerpt | strip_html }}</p>
      </article>
    {% endfor %}
  </div>
</section>
