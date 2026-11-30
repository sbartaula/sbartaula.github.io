---
layout: default
title: Home
description: "Saroj Bartaula is an applied AI & product engineer building reliable backend systems, LLM workflows, and real-time computer vision products."
---

<section class="hero">
  <div class="hero-grid">
    <div>
      <p class="eyebrow">Applied AI &amp; Product Engineer · Founder, Tenslam Vision</p>
      <h1>I build AI systems that move from experiments to working products.</h1>
      <p class="lede">
        I’m an engineer based in Spain, working across Python backend systems, language models, AI agents, and computer vision.
        I enjoy turning difficult technical ideas into useful software, with an emphasis on reliability, evaluation, and product design.
      </p>

      <nav class="quick-links" aria-label="Primary links">
        <a class="button" href="{{ '/projects/' | relative_url }}">Explore work</a>
        <a href="{{ site.social.github }}" rel="me">GitHub</a>
        <a href="{{ site.social.email }}">Get in touch</a>
        <a href="{{ '/resume/' | relative_url }}">Résumé</a>
      </nav>
    </div>

    <aside class="hero-note panel" aria-label="Current focus">
      <p class="meta">Current focus</p>
      <h2>Systems that stay reliable after the demo.</h2>
      <p>
        I spend most of my time on LLM workflow automation, backend reliability patterns,
        and applied computer vision where model output must drive real product behavior.
      </p>
      <ul class="signal-chips" aria-label="System signal priorities">
        <li>Reliability</li>
        <li>Evaluation</li>
        <li>Product utility</li>
      </ul>
      <ul class="clean-list compact-list">
        <li>AI agent workflows with operational guardrails</li>
        <li>API and backend systems for model-enabled products</li>
        <li>Real-time CV pipelines under practical device constraints</li>
      </ul>

      <p class="meta">Evidence:</p>
      <p>
        <a href="{{ '/projects/#tenslam-minilm' | relative_url }}">Tenslam MiniLM</a>,
        <a href="{{ '/projects/#flowtrack' | relative_url }}">Flowtrack</a>,
        <a href="{{ '/projects/#tenslam-gym' | relative_url }}">Tenslam Gym</a>,
        <a href="{{ '/projects/#ai-agent-chat' | relative_url }}">AI Agent Chat</a>.
      </p>
    </aside>
  </div>
</section>

<section class="panel" id="work">
  <div class="section-heading">
    <p class="eyebrow">Work</p>
    <h2>Selected engineering work</h2>
  </div>

  <div class="project-grid home-project-grid">
    <article class="mini-card">
      <p class="meta">Language model engineering</p>
      <h3>Tenslam MiniLM</h3>
      <p>Two decoder-only Transformers trained from scratch (29.9M and 60.1M parameters), including tokenizer/data pipeline, PyTorch training, evaluation, and checkpointing.</p>
      <div class="project-links">
        <a class="text-link" href="{{ '/projects/#tenslam-minilm' | relative_url }}">See project</a>
        <a class="text-link" href="{{ '/writing/building-tenslam-minilm/' | relative_url }}">Read the training write-up</a>
      </div>
    </article>
    <article class="mini-card">
      <p class="meta">AI workflow engineering</p>
      <h3>AI Agent Chat</h3>
      <p>Slack + GitHub automation for PR intake, CI monitoring, merge gating, and guarded execution, with sanitized architecture documentation.</p>
      <a class="text-link" href="{{ '/projects/#ai-agent-chat' | relative_url }}">See project and architecture</a>
    </article>
    <article class="mini-card">
      <p class="meta">Real-time computer vision</p>
      <h3>Tenslam Gym</h3>
      <p>Published Android fitness app using real-time pose analysis for rep tracking and movement feedback under mobile constraints.</p>
      <div class="project-links">
        <a class="text-link" href="{{ '/projects/#tenslam-gym' | relative_url }}">See project</a>
        <a class="text-link" href="{{ site.projects.tenslam_gym }}">Visit live product</a>
      </div>
    </article>
    <article class="mini-card">
      <p class="meta">Local-first product</p>
      <h3>Flowtrack</h3>
      <p>Open-source productivity system with a browser dashboard and AI-assisted analysis/chat, designed to keep personal activity data local by default.</p>
      <div class="project-links">
        <a class="text-link" href="{{ '/projects/#flowtrack' | relative_url }}">See project</a>
        <a class="text-link" href="{{ site.projects.flowtrack }}">View source</a>
      </div>
    </article>
  </div>

  <p class="meta">Also: <a href="{{ '/projects/#personal-blog-ai-assistant' | relative_url }}">SaroAI</a> (live assistant on my writing site) and <a href="{{ '/projects/#tenslam-vision-motion-engine' | relative_url }}">Tenslam Vision</a> (company and ongoing motion-intelligence R&amp;D).</p>
</section>

<section class="panel" id="experience">
  <div class="section-heading">
    <p class="eyebrow">Experience</p>
    <h2>Career timeline</h2>
  </div>
  <div class="split-columns">
    <div>
      <p><strong>Sep 2025–Present · Tenslam Vision</strong><br>Founder & Applied AI / Product Engineer</p>
      <p><strong>Jun 2023–Mar 2025 · TenSlam</strong><br>Co-Founder & ML / Product Developer</p>
      <p><strong>2022–2023 · Box99 / TheHeCapp</strong><br>AI / Product Contributor</p>
      <p><strong>2022 · Demium</strong><br>Entrepreneur in Residence</p>
    </div>
    <div>
      <p><strong>2020–2022 · Independent Web & Data Projects</strong><br>Self-employed / Independent · Spain</p>
      <p><strong>2018–2020 · Eventti.net</strong><br>Backend Development Contributor</p>
      <p><strong>2013–2016 · Sky Infosys</strong><br>Computer Technician</p>
      <p class="meta">See the résumé for tools, scope, and selected work.</p>
    </div>
  </div>
</section>

<section class="panel">
  <div class="section-heading">
    <p class="eyebrow">Recognition</p>
    <h2>Selected external validation</h2>
  </div>
  <p><strong>March 2026 · <a href="{{ site.recognition.alia_2026 }}">Humans in the Loop ALIA Challenge</a></strong></p>
  <p>3rd place in the ALIA challenge, focused on model optimization, iterative refinement, and human-in-the-loop safe AI workflow design.</p>
</section>

<section class="panel">
  <div class="section-heading">
    <p class="eyebrow">Writing</p>
    <h2>Recent writing</h2>
  </div>
  <div class="post-list">
    {% for post in site.posts limit:3 %}
      <article class="post-item">
        <p class="meta"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time> · {{ post.tags | join: ", " }}</p>
        <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
        <p>{{ post.excerpt | strip_html }}</p>
      </article>
    {% endfor %}
  </div>
  <p class="section-link"><a href="{{ '/writing/' | relative_url }}">Browse all writing</a></p>
</section>
