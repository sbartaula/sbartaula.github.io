---
layout: default
title: Work
permalink: /projects/
description: "Selected LLM, computer vision, backend, and product engineering work with direct links to public products and source code."
---

<section class="page-header" id="projects-top">
  <h1>Work</h1>
  <p>Selected applied AI and product-engineering work, led by projects that can be opened, tested, or inspected.</p>
</section>

<section class="panel work-intro">
  <p class="eyebrow">A note on evidence</p>
  <h2>Public work first. Private work labeled.</h2>
  <p>
    Live products and source code are linked directly. For private systems, I show the problem,
    implemented controls, and a sanitized architecture without presenting internal claims as independent proof.
  </p>
</section>

<nav class="panel project-index" aria-label="Jump to a project">
  <h2>Featured projects</h2>
  <ol>
    <li><a href="#tenslam-minilm">Tenslam MiniLM</a></li>
    <li><a href="#ai-agent-chat">AI Agent Chat</a></li>
    <li><a href="#tenslam-gym">Tenslam Gym</a></li>
    <li><a href="#flowtrack">Flowtrack</a></li>
  </ol>
  <p class="meta">Also: <a href="#personal-blog-ai-assistant">SaroAI</a> · <a href="#tenslam-vision-motion-engine">Tenslam Vision Motion Engine</a></p>
  <a class="text-link" href="#engineering-explorations">Additional engineering explorations</a>
</nav>

<section class="project-grid" aria-label="Featured project case studies">
  <article class="panel project-card" id="tenslam-minilm">
    <div class="project-card-header">
      <div>
        <p class="meta">Open source · Completed training study</p>
        <h2>Tenslam MiniLM</h2>
      </div>
      <a class="button button-compact" href="{{ site.projects.tenslam_minilm }}">View source on GitHub</a>
    </div>
    <p class="project-lede">Two decoder-only Transformer experiments trained from scratch, covering architecture, data preparation, GPU training, evaluation, checkpointing, export, and local inference.</p>

    <h3>Role</h3>
    <p>Solo implementation: pipeline, model code, training/eval, and the engineering write-up.</p>

    <h3>What I built</h3>
    <p>Two PyTorch decoder-only Transformers trained from random initialization: a 29.9M-parameter stage on TinyStories, and a 60.1M-parameter stage that processed ~791M training tokens from a six-source corpus.</p>

    <figure class="project-figure" id="minilm-pipeline">
      <a class="project-diagram-link" href="{{ '/assets/img/minilm-pipeline.svg' | relative_url }}" aria-label="Open the Tenslam MiniLM pipeline diagram at full size">
        <img src="{{ '/assets/img/minilm-pipeline.svg' | relative_url }}" width="1200" height="720" loading="lazy" decoding="async" alt="Pipeline from raw text sources to dataset preparation, tokenizer training, PyTorch training, evaluation, and local inference">
      </a>
      <figcaption>High-level pipeline. Detailed numbers and lessons are documented in the write-up.</figcaption>
    </figure>

    <h3>Engineering lessons</h3>
    <ul class="clean-list compact-list signal-list">
      <li>Built a reproducible mixed-corpus pipeline with revision pinning, deduplication, and overlap checks</li>
      <li>Implemented RMSNorm, RoPE, causal attention, SwiGLU, and tied embeddings</li>
      <li>Added GPU training, atomic checkpoints, source-aware validation, export recovery, and CPU inference</li>
      <li>Diagnosed and corrected a validation-sampling bug that made a TinyStories slice look like an aggregate score</li>
    </ul>

    <h3>Status</h3>
    <p>Training study complete. Source code is public; Stage 2 weights remain private while data redistribution terms are reviewed.</p>

    <h3>Tech stack</h3>
    <p>Python, PyTorch, CUDA, byte-level BPE, safetensors, memory-mapped datasets</p>

    <div class="project-proof">
      <span>Public artifacts</span>
      <p><a href="{{ site.projects.tenslam_minilm }}">Source code</a> · <a href="{{ '/writing/building-tenslam-minilm/' | relative_url }}">Engineering write-up</a></p>
    </div>
    <p class="project-nav"><a href="#projects-top">Back to top</a></p>
  </article>

  <article class="panel project-card" id="ai-agent-chat">
    <div class="project-card-header">
      <div>
        <p class="meta">Private deployment · Sanitized architecture available</p>
        <h2>AI Agent Chat</h2>
      </div>
      <a class="button button-secondary button-compact" href="{{ '/assets/img/ai-agent-workflow.svg' | relative_url }}">Open architecture</a>
    </div>
    <p class="project-lede">A Slack-first engineering assistant for task intake, GitHub pull-request workflows, CI monitoring, failure summaries, and guarded automation.</p>

    <h3>Role</h3>
    <p>I owned the architecture and implementation end to end, from API design and workflow orchestration to deployment and security hardening.</p>

    <h3>What I built</h3>
    <p>A Slack assistant that captures ideas and tasks, opens GitHub draft pull requests, monitors CI, gates merges behind passing checks, summarizes failures with an LLM, and supports freeform conversations.</p>

    <figure class="project-figure" id="ai-agent-architecture">
      <a class="project-diagram-link" href="{{ '/assets/img/ai-agent-workflow.svg' | relative_url }}" aria-label="Open the AI Agent Chat architecture diagram at full size">
        <picture>
          <source media="(max-width: 720px)" srcset="{{ '/assets/img/ai-agent-workflow-mobile.svg' | relative_url }}" width="720" height="1120">
          <img src="{{ '/assets/img/ai-agent-workflow.svg' | relative_url }}" width="1200" height="720" loading="lazy" decoding="async" alt="Architecture flow from Slack through webhook verification, deduplication, routing, guarded execution, GitHub, and LLM summaries">
        </picture>
      </a>
      <figcaption>Sanitized system architecture. Deterministic controls surround the model call; private deployment details are omitted.</figcaption>
    </figure>

    <h3>Reliability and security controls</h3>
    <ul class="clean-list compact-list signal-list">
      <li>HMAC-SHA256 verification on Slack and GitHub webhook endpoints</li>
      <li>Timestamp validation and event deduplication to limit replay and retry behavior</li>
      <li>Separate deterministic command routing from freeform LLM conversations</li>
      <li>Staged execution modes and per-task spend caps for controlled automation</li>
    </ul>

    <h3>Status</h3>
    <p>Private system in active use. The architecture diagram is the public artifact; deeper implementation details are available in conversation.</p>

    <h3>Tech stack</h3>
    <p>Python 3.12, FastAPI, SQLite, GitHub REST API, Slack APIs, LLM provider abstraction, deployment automation</p>

    <div class="project-proof project-proof-private">
      <span>Evidence boundary</span>
      <p>The deployment is private. The sanitized architecture is the public artifact; proprietary source and credentials are not published.</p>
    </div>
    <p class="project-nav"><a href="#projects-top">Back to top</a></p>
  </article>

  <article class="panel project-card" id="tenslam-gym">
    <div class="project-card-header">
      <div>
        <p class="meta">Published Android app · Actively developed</p>
        <h2>Tenslam Gym</h2>
      </div>
      <a class="button button-compact" href="{{ site.projects.tenslam_gym }}">Visit product</a>
    </div>
    <p class="project-lede">An Android fitness application using real-time pose analysis for rep tracking and movement feedback during gym and home workouts.</p>

    <h3>Role</h3>
    <p>I own the computer-vision logic, exercise-state tracking, and the product iteration loop.</p>

    <h3>What I built</h3>
    <p>A camera-to-feedback system: pose landmarks → filtered signals → exercise state machine → rep counting and posture cues → in-session UI feedback.</p>

    <figure class="project-figure" id="tenslam-gym-loop">
      <a class="project-diagram-link" href="{{ '/assets/img/tenslam-gym-loop.svg' | relative_url }}" aria-label="Open the Tenslam Gym feedback loop diagram at full size">
        <img src="{{ '/assets/img/tenslam-gym-loop.svg' | relative_url }}" width="1200" height="720" loading="lazy" decoding="async" alt="Diagram showing camera frames flowing into on-device pose estimation, temporal filtering, an exercise state machine, feedback UI, and optional logging">
      </a>
      <figcaption>Real-time fitness AI is a systems reliability problem: timing, filtering, state transitions, and UX all matter.</figcaption>
    </figure>

    <h3>Engineering constraints</h3>
    <ul class="clean-list compact-list signal-list">
      <li>Stable feedback when joints are occluded or the camera angle changes</li>
      <li>Separating valid repetitions from noisy or incomplete pose transitions</li>
      <li>Keeping the camera-to-feedback loop responsive under mobile device constraints</li>
    </ul>

    <h3>Status</h3>
    <p>Published and iterating. Reliability measurement and failure-mode mitigation is ongoing; I avoid publishing user metrics without verified public evidence.</p>

    <h3>Tech stack</h3>
    <p>Android, Kotlin/Java, MediaPipe, Firebase, computer vision, pose estimation</p>

    <div class="project-proof">
      <span>Public product</span>
      <a href="{{ site.projects.tenslam_gym }}">tenslam.com</a>
    </div>
    <p class="project-nav"><a href="#projects-top">Back to top</a></p>
  </article>

  <article class="panel project-card" id="flowtrack">
    <div class="project-card-header">
      <div>
        <p class="meta">Open source · Active build</p>
        <h2>Flowtrack</h2>
      </div>
      <a class="button button-compact" href="{{ site.projects.flowtrack }}">View source on GitHub</a>
    </div>
    <p class="project-lede">A local-first productivity system with a browser dashboard and AI-assisted analysis, designed around user control rather than mandatory cloud accounts.</p>

    <h3>Role</h3>
    <p>Solo build across tracking, local storage, dashboard UX, and AI integrations.</p>

    <h3>What I built</h3>
    <ul class="clean-list compact-list signal-list">
      <li>A background tracker for active windows, timestamps, context switches, and optional screenshots</li>
      <li>A localhost browser dashboard for live logs, review, storage controls, AI analysis, and chat</li>
      <li>Support for local models plus opt-in hosted providers and explicit backup workflows</li>
    </ul>

    <figure class="project-figure" id="flowtrack-architecture">
      <a class="project-diagram-link" href="{{ '/assets/img/flowtrack-architecture.svg' | relative_url }}" aria-label="Open the Flowtrack architecture diagram at full size">
        <img src="{{ '/assets/img/flowtrack-architecture.svg' | relative_url }}" width="1200" height="720" loading="lazy" decoding="async" alt="Architecture diagram showing a local tracker writing to local storage, a localhost dashboard, and optional AI providers invoked explicitly">
      </a>
      <figcaption>Privacy-by-default architecture. Data stays local unless the user explicitly triggers an external provider or backup.</figcaption>
    </figure>

    <h3>Key engineering decisions</h3>
    <ul class="clean-list compact-list signal-list">
      <li>Binds the dashboard to <code>127.0.0.1</code> so it is not exposed to the network by default</li>
      <li>Keeps activity data on the user's machine unless an external provider or backup is explicitly invoked</li>
      <li>Applies screenshot retention and storage limits so passive capture stays controllable</li>
    </ul>

    <h3>Status</h3>
    <p>Active open-source build with ongoing UX and reliability improvements.</p>

    <h3>Tech stack</h3>
    <p>Python, browser dashboard, JSONL, systemd, local and hosted LLM integrations</p>

    <div class="project-proof">
      <span>Source code</span>
      <a href="{{ site.projects.flowtrack }}">github.com/sbartaula/Flowtrack</a>
    </div>
    <p class="project-nav"><a href="#projects-top">Back to top</a></p>
  </article>

  <article class="panel project-card project-card-featured" id="personal-blog-ai-assistant">
    <div class="project-card-header">
      <div>
        <p class="meta">Personal project · Live</p>
        <h2>SaroAI — Site-Grounded Blog Assistant</h2>
      </div>
      <a class="button button-compact" href="{{ site.projects.blog_assistant }}">Try SaroAI</a>
    </div>
    <p class="project-lede">An LLM-powered Q&amp;A layer for my personal blog that lets visitors ask across published articles and receive concise, context-grounded answers.</p>

    <h3>Problem</h3>
    <p>A growing writing archive is difficult to explore one post at a time, especially when a visitor arrives with a specific question rather than a title or keyword.</p>

    <h3>What I built</h3>
    <p>A site-grounded assistant embedded on sarojbartaula.com that answers questions across the published archive instead of behaving like a generic chatbot.</p>

    <h3>Status</h3>
    <p>Live and publicly testable.</p>

    <h3>Tech stack</h3>
    <p>LLM integration, retrieval and grounding, conversational UI, web product engineering</p>

    <div class="project-proof">
      <span>Public artifact</span>
      <a href="{{ site.projects.blog_assistant }}">sarojbartaula.com</a>
    </div>
    <p class="project-nav"><a href="#projects-top">Back to top</a></p>
  </article>

  <article class="panel project-card" id="tenslam-vision-motion-engine">
    <div class="project-card-header">
      <div>
        <p class="meta">Company and research · Engine in active development</p>
        <h2>Tenslam Vision Motion Engine</h2>
      </div>
      <a class="button button-compact" href="{{ site.projects.tenslam_vision }}">Visit Tenslam Vision</a>
    </div>
    <p class="project-lede">Ongoing work on turning video into structured human-movement information for sports, fitness, and physical-AI workflows.</p>

    <h3>Role</h3>
    <p>Founder and hands-on engineer responsible for the technical direction and implementation.</p>

    <h3>What I build</h3>
    <p>Workflows that extract human movement signals from video and transform them into structured skeletal and motion features that downstream systems can query and compare.</p>

    <h3>Engineering focus</h3>
    <ul class="clean-list compact-list signal-list">
      <li>Improving landmark stability under camera, lighting, and movement variation</li>
      <li>Normalizing motion representations so repeated clips can be compared consistently</li>
      <li>Designing outputs that support analytics, feedback products, and later physical-AI use cases</li>
    </ul>

    <h3>Status</h3>
    <p>Active R&amp;D and product experimentation; I publish what is externally auditable and keep private work clearly labeled.</p>

    <h3>Tech stack</h3>
    <p>Python, OpenCV, pose estimation, skeletal representations, motion analysis</p>

    <div class="project-proof">
      <span>Public product site</span>
      <a href="{{ site.projects.tenslam_vision }}">tenslamvision.com</a>
    </div>
    <p class="project-nav"><a href="#projects-top">Back to top</a></p>
  </article>
</section>

<section class="panel explorations" id="engineering-explorations" aria-labelledby="explorations-title">
  <div class="section-heading">
    <p class="eyebrow">Additional work</p>
    <h2 id="explorations-title">Engineering explorations</h2>
    <p>Smaller experiments that show technical range without presenting them as finished public products.</p>
  </div>

  <div class="exploration-grid">
    <article id="model-training-and-adaptation">
      <h3>Model Training &amp; Adaptation</h3>
      <p>Earlier small-model experiments (before Tenslam MiniLM), including a 423K-parameter TinyGPT trained from scratch on custom text for 3,000 CPU steps, plus Hugging Face Qwen tests and PEFT/LoRA adaptation workflows.</p>
      <p class="meta">Python · PyTorch · Hugging Face · PEFT/LoRA · Qwen · Linux</p>
      <a class="text-link" href="{{ '/writing/running-small-llms-locally/' | relative_url }}">Read the field notes</a>
    </article>

    <article id="django-nextjs-product-systems">
      <h3>Django + Next.js Product Systems</h3>
      <p>Full-stack prototypes spanning REST APIs, authentication, dashboards, frontend integration, and MVP deployment.</p>
      <p class="meta">Python · Django REST Framework · Next.js · React · PostgreSQL</p>
    </article>

    <article id="ai-research-platform-experiments">
      <h3>AI Research Platform Experiments</h3>
      <p>Workflow-orchestration experiments centered on retries, structured logging, observability, token control, and predictable failure handling.</p>
      <p class="meta">Python · FastAPI · workflow graphs · logging · APIs</p>
    </article>
  </div>

  <p class="project-nav"><a href="#projects-top">Back to top</a></p>
</section>

