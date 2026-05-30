<!--Banner-->
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Arra Mohit — Data Scientist & AI Engineer</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Mono:wght@300;400;500&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #12121a;
    --surface2: #1a1a26;
    --border: rgba(130,110,255,0.12);
    --border2: rgba(130,110,255,0.22);
    --accent: #826eff;
    --accent2: #b8acff;
    --teal: #2dd4bf;
    --amber: #fbbf24;
    --text: #eeeaf8;
    --muted: #8b859e;
    --dim: #504a63;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Outfit', sans-serif;
    font-weight: 300;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* Grid noise bg */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(130,110,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(130,110,255,0.03) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
  }

  .glow-orb {
    position: fixed;
    width: 600px;
    height: 600px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(130,110,255,0.07) 0%, transparent 70%);
    top: -200px;
    right: -200px;
    pointer-events: none;
    z-index: 0;
  }

  .container {
    max-width: 860px;
    margin: 0 auto;
    padding: 0 24px 80px;
    position: relative;
    z-index: 1;
  }

  /* Header / Hero */
  .hero {
    padding: 64px 0 48px;
    border-bottom: 1px solid var(--border);
    animation: fadeUp 0.7s ease both;
  }

  .hero-top {
    display: flex;
    align-items: flex-start;
    gap: 32px;
    margin-bottom: 28px;
  }

  .avatar {
    width: 88px;
    height: 88px;
    border-radius: 50%;
    background: linear-gradient(135deg, #826eff 0%, #2dd4bf 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'DM Serif Display', serif;
    font-size: 32px;
    color: #fff;
    flex-shrink: 0;
    position: relative;
  }

  .avatar::after {
    content: '';
    position: absolute;
    inset: -3px;
    border-radius: 50%;
    border: 1px solid rgba(130,110,255,0.4);
  }

  .hero-info { flex: 1; }

  .hero-name {
    font-family: 'DM Serif Display', serif;
    font-size: 36px;
    font-weight: 400;
    line-height: 1.1;
    color: var(--text);
    margin-bottom: 6px;
  }

  .hero-title {
    font-family: 'DM Mono', monospace;
    font-size: 13px;
    font-weight: 300;
    color: var(--accent2);
    letter-spacing: 0.08em;
    margin-bottom: 12px;
  }

  .hero-location {
    font-size: 13px;
    color: var(--muted);
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .hero-location svg { opacity: 0.5; }

  .hero-bio {
    font-size: 15px;
    line-height: 1.75;
    color: #c4bed8;
    max-width: 620px;
    margin-bottom: 24px;
  }

  .hero-bio strong {
    color: var(--accent2);
    font-weight: 500;
  }

  .hero-links {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }

  .link-btn {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    font-size: 13px;
    font-family: 'DM Mono', monospace;
    font-weight: 400;
    padding: 7px 16px;
    border-radius: 6px;
    border: 1px solid var(--border2);
    background: var(--surface);
    color: var(--accent2);
    text-decoration: none;
    transition: all 0.2s;
  }

  .link-btn:hover {
    background: rgba(130,110,255,0.1);
    border-color: var(--accent);
    color: var(--text);
  }

  .link-btn.primary {
    background: var(--accent);
    color: #fff;
    border-color: var(--accent);
  }

  .link-btn.primary:hover {
    background: #9580ff;
  }

  /* Sections */
  section {
    padding: 40px 0;
    border-bottom: 1px solid var(--border);
    animation: fadeUp 0.7s ease both;
  }

  .section-label {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--dim);
    margin-bottom: 20px;
  }

  .section-title {
    font-family: 'DM Serif Display', serif;
    font-size: 22px;
    font-weight: 400;
    color: var(--text);
    margin-bottom: 6px;
  }

  /* About */
  .about-text {
    font-size: 15px;
    line-height: 1.8;
    color: #c4bed8;
  }

  .about-text p { margin-bottom: 14px; }
  .about-text p:last-child { margin-bottom: 0; }

  .about-text strong {
    color: var(--accent2);
    font-weight: 500;
  }

  .currently {
    margin-top: 20px;
    padding: 16px 20px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-left: 3px solid var(--teal);
    border-radius: 6px;
    font-size: 13px;
    color: var(--muted);
    font-family: 'DM Mono', monospace;
  }

  .currently span { color: var(--teal); }

  /* Skills grid */
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 12px;
  }

  .skill-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 16px 18px;
    transition: border-color 0.2s, background 0.2s;
  }

  .skill-card:hover {
    border-color: var(--border2);
    background: var(--surface2);
  }

  .skill-card-label {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-bottom: 10px;
    font-weight: 500;
  }

  .skill-card-label.purple { color: var(--accent); }
  .skill-card-label.teal { color: var(--teal); }
  .skill-card-label.amber { color: var(--amber); }
  .skill-card-label.pink { color: #f472b6; }

  .skill-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
  }

  .tag {
    font-size: 11px;
    padding: 3px 9px;
    border-radius: 4px;
    background: rgba(130,110,255,0.08);
    color: var(--muted);
    border: 1px solid rgba(130,110,255,0.1);
    font-family: 'DM Mono', monospace;
  }

  /* Projects */
  .projects-list { display: flex; flex-direction: column; gap: 16px; }

  .project-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px 22px;
    transition: border-color 0.2s;
    position: relative;
    overflow: hidden;
  }

  .project-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 3px;
    height: 100%;
    background: var(--accent);
    border-radius: 3px 0 0 3px;
  }

  .project-card.teal-accent::before { background: var(--teal); }
  .project-card.amber-accent::before { background: var(--amber); }

  .project-card:hover { border-color: var(--border2); }

  .project-title {
    font-size: 15px;
    font-weight: 500;
    color: var(--text);
    margin-bottom: 6px;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .project-title a {
    color: var(--accent2);
    text-decoration: none;
    font-size: 11px;
    font-family: 'DM Mono', monospace;
  }

  .project-title a:hover { color: var(--accent); }

  .project-desc {
    font-size: 13.5px;
    color: var(--muted);
    line-height: 1.65;
    margin-bottom: 12px;
  }

  .project-stack { display: flex; flex-wrap: wrap; gap: 5px; }

  .stack-tag {
    font-size: 10px;
    font-family: 'DM Mono', monospace;
    padding: 2px 8px;
    border-radius: 4px;
    background: rgba(45,212,191,0.07);
    color: var(--teal);
    border: 1px solid rgba(45,212,191,0.15);
  }

  /* Blog */
  .blog-list { display: flex; flex-direction: column; gap: 12px; }

  .blog-item {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 14px 18px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    text-decoration: none;
    transition: border-color 0.2s, background 0.2s;
  }

  .blog-item:hover {
    border-color: var(--border2);
    background: var(--surface2);
  }

  .blog-num {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--dim);
    flex-shrink: 0;
    margin-top: 2px;
    min-width: 20px;
  }

  .blog-title {
    font-size: 14px;
    color: var(--text);
    font-weight: 400;
    line-height: 1.5;
  }

  .blog-arrow {
    margin-left: auto;
    color: var(--dim);
    flex-shrink: 0;
    font-size: 16px;
    align-self: center;
    transition: color 0.2s, transform 0.2s;
  }

  .blog-item:hover .blog-arrow {
    color: var(--accent2);
    transform: translateX(3px);
  }

  /* Community */
  .community-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 12px;
  }

  .community-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 18px 20px;
    text-align: center;
    transition: border-color 0.2s;
  }

  .community-card:hover { border-color: var(--border2); }

  .community-role {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: var(--teal);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-bottom: 6px;
  }

  .community-name {
    font-size: 15px;
    font-weight: 500;
    color: var(--text);
    margin-bottom: 4px;
  }

  .community-desc {
    font-size: 12px;
    color: var(--muted);
  }

  /* Contact */
  .contact-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 12px;
    margin-top: 20px;
  }

  .contact-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 14px 16px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    text-decoration: none;
    transition: border-color 0.2s;
  }

  .contact-item:hover { border-color: var(--border2); }

  .contact-icon {
    width: 34px;
    height: 34px;
    border-radius: 8px;
    background: rgba(130,110,255,0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 16px;
    flex-shrink: 0;
  }

  .contact-label { font-size: 11px; color: var(--dim); }
  .contact-value { font-size: 13px; color: var(--accent2); font-family: 'DM Mono', monospace; }

  /* Animations */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(18px); }
    to { opacity: 1; transform: translateY(0); }
  }

  section:nth-child(2) { animation-delay: 0.1s; }
  section:nth-child(3) { animation-delay: 0.2s; }
  section:nth-child(4) { animation-delay: 0.3s; }
  section:nth-child(5) { animation-delay: 0.4s; }
  section:nth-child(6) { animation-delay: 0.5s; }
  section:nth-child(7) { animation-delay: 0.6s; }

  /* Footer */
  .footer {
    padding: 40px 0 0;
    text-align: center;
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    color: var(--dim);
  }

  @media (max-width: 600px) {
    .hero-name { font-size: 26px; }
    .hero-top { flex-direction: column; gap: 16px; }
    .skills-grid { grid-template-columns: 1fr; }
    .community-grid { grid-template-columns: 1fr 1fr; }
  }
</style>
</head>
<body>
<div class="glow-orb"></div>

<div class="container">

  <!-- HERO -->
  <div class="hero">
    <div class="hero-top">
      <div class="avatar">AM</div>
      <div class="hero-info">
        <h1 class="hero-name">Arra Mohit</h1>
        <p class="hero-title">DATA SCIENTIST &amp; AI ENGINEER</p>
        <p class="hero-location">
          <svg width="13" height="13" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
          India · Open to remote
        </p>
      </div>
    </div>

    <p class="hero-bio">
      Building <strong>intelligent systems</strong> that bridge data and real-world impact.
      Passionate about <strong>Agentic AI pipelines</strong>, LLM applications, and turning
      complex research into production-ready tools. Moderator at DEV Community,
      mentor at Exercism, and a student of life.
    </p>

    <div class="hero-links">
      <a href="mailto:arramohit99@gmail.com" class="link-btn primary">
        <svg width="14" height="14" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
        arramohit99@gmail.com
      </a>
      <a href="https://www.linkedin.com/in/kiran-a-n/" class="link-btn" target="_blank">
        <svg width="14" height="14" fill="currentColor" viewBox="0 0 24 24"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
        LinkedIn
      </a>
      <a href="https://www.github.com/Kiran1689" class="link-btn" target="_blank">
        <svg width="14" height="14" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
        GitHub
      </a>
      <a href="https://kirannaragund.com" class="link-btn" target="_blank">
        <svg width="14" height="14" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9"/></svg>
        Portfolio
      </a>
      <a href="https://dev.to/dev_kiran" class="link-btn" target="_blank">
        <svg width="14" height="14" fill="currentColor" viewBox="0 0 24 24"><path d="M7.42 10.05c-.18-.16-.46-.23-.84-.23H6l.02 2.44.04 2.45.56-.02c.41 0 .63-.07.83-.26.24-.24.26-.36.26-2.2 0-1.91-.02-1.96-.29-2.18zM0 4.94v14.12h24V4.94H0zM8.56 15.3c-.44.58-1.06.77-2.53.77H4.71V8.53h1.4c1.67 0 2.16.18 2.6.9.27.43.29.6.32 2.57.05 2.23-.02 2.73-.47 3.3zm5.09-5.47h-2.47v1.77h1.52v1.28l-.72.04-.75.03v1.77l1.22.03 1.2.04v1.28h-1.6c-1.53 0-1.6-.01-1.87-.3l-.3-.28v-3.16c0-3.02.01-3.18.25-3.48.23-.31.25-.31 1.88-.31h1.64v1.3zm4.68 5.45c-.17.43-.64.79-1 .79-.18 0-.45-.15-.67-.39-.32-.32-.45-.63-.82-2.08l-.9-3.39-.45-1.67h.76c.4 0 .75.02.75.05 0 .06 1.16 4.54 1.26 4.83.04.15.32-.7.73-2.3l.66-2.52.74-.04c.4-.02.73 0 .73.04 0 .14-1.67 6.38-1.8 6.68z"/></svg>
        DEV Blog
      </a>
    </div>
  </div>

  <!-- ABOUT -->
  <section>
    <p class="section-label">01 — About</p>
    <div class="about-text">
      <p>
        I'm a <strong>Data Scientist and AI Engineer</strong> with a deep passion for building
        intelligent systems, Agentic AI pipelines, and data-driven applications. My work sits
        at the intersection of machine learning, large language models, and software engineering.
      </p>
      <p>
        I specialize in <strong>Agentic AI</strong> — designing and deploying multi-agent systems
        using LangChain, LangGraph, and CrewAI — and in building <strong>RAG pipelines</strong>
        and LLM-powered applications with the OpenAI and Anthropic APIs.
        I believe every day is a learning opportunity and I'm always exploring the next frontier.
      </p>
      <p>
        Beyond building, I write technical content at <strong>DEV Community</strong> and mentor
        developers at <strong>Exercism</strong>, contributing to open source wherever I can.
      </p>
    </div>
    <div class="currently">
      <span>// Currently learning →</span> LLM fine-tuning · multi-agent collaboration frameworks · MLOps on AWS &amp; Azure
    </div>
  </section>

  <!-- SKILLS -->
  <section>
    <p class="section-label">02 — Skills</p>
    <div class="skills-grid">
      <div class="skill-card">
        <div class="skill-card-label purple">Data Science</div>
        <div class="skill-tags">
          <span class="tag">Python</span>
          <span class="tag">Pandas</span>
          <span class="tag">NumPy</span>
          <span class="tag">Scikit-learn</span>
          <span class="tag">Matplotlib</span>
          <span class="tag">Plotly</span>
          <span class="tag">EDA</span>
          <span class="tag">Feature Eng.</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-card-label teal">Agentic AI</div>
        <div class="skill-tags">
          <span class="tag">LangChain</span>
          <span class="tag">LangGraph</span>
          <span class="tag">CrewAI</span>
          <span class="tag">AutoGen</span>
          <span class="tag">LlamaIndex</span>
          <span class="tag">MCP Protocol</span>
          <span class="tag">RAG Pipelines</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-card-label amber">LLMs & GenAI</div>
        <div class="skill-tags">
          <span class="tag">OpenAI API</span>
          <span class="tag">Claude API</span>
          <span class="tag">Hugging Face</span>
          <span class="tag">Prompt Eng.</span>
          <span class="tag">Fine-tuning</span>
          <span class="tag">Pinecone</span>
          <span class="tag">FAISS</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-card-label pink">ML / Deep Learning</div>
        <div class="skill-tags">
          <span class="tag">PyTorch</span>
          <span class="tag">TensorFlow</span>
          <span class="tag">Transformers</span>
          <span class="tag">CNNs</span>
          <span class="tag">RNNs</span>
          <span class="tag">Keras</span>
          <span class="tag">MLflow</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-card-label purple">MLOps & Deploy</div>
        <div class="skill-tags">
          <span class="tag">FastAPI</span>
          <span class="tag">Docker</span>
          <span class="tag">Streamlit</span>
          <span class="tag">Gradio</span>
          <span class="tag">AWS SageMaker</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-card-label teal">Full Stack</div>
        <div class="skill-tags">
          <span class="tag">React.js</span>
          <span class="tag">Node.js</span>
          <span class="tag">Django</span>
          <span class="tag">REST APIs</span>
          <span class="tag">PostgreSQL</span>
          <span class="tag">MongoDB</span>
        </div>
      </div>
    </div>
  </section>

  <!-- PROJECTS -->
  <section>
    <p class="section-label">03 — Projects</p>
    <div class="projects-list">
      <div class="project-card">
        <div class="project-title">
          Storyblok MCP Server
          <a href="https://github.com/Kiran1689/storyblok-mcp-server" target="_blank">↗ github</a>
        </div>
        <p class="project-desc">
          An MCP (Model Context Protocol) server that enables AI agents to manage Storyblok CMS content
          autonomously — create, read, update, and publish content entries via natural language instructions.
          Bridges the gap between LLM agents and headless CMS workflows.
        </p>
        <div class="project-stack">
          <span class="stack-tag">MCP Protocol</span>
          <span class="stack-tag">Python</span>
          <span class="stack-tag">Storyblok API</span>
          <span class="stack-tag">Agentic AI</span>
        </div>
      </div>

      <div class="project-card teal-accent">
        <div class="project-title">
          Pulstack — Static Site Deployer
          <a href="https://dev.to/dev_kiran/pulstack-deploy-your-static-site-to-s3-or-github-in-1-min-5cin" target="_blank">↗ blog</a>
        </div>
        <p class="project-desc">
          A CLI tool to deploy static sites to AWS S3 or GitHub Pages in under one minute.
          Simplifies the DevOps overhead for developers shipping fast — zero config by design.
        </p>
        <div class="project-stack">
          <span class="stack-tag">Python</span>
          <span class="stack-tag">AWS S3</span>
          <span class="stack-tag">GitHub API</span>
          <span class="stack-tag">CLI</span>
        </div>
      </div>

      <div class="project-card amber-accent">
        <div class="project-title">
          Qodo Embed-1 Evaluation
          <a href="https://dev.to/dev_kiran/i-tried-out-qodos-new-embed-model-qodo-embed-1-40h5" target="_blank">↗ blog</a>
        </div>
        <p class="project-desc">
          Hands-on evaluation of Qodo's new code embedding model — tested retrieval accuracy, latency,
          and practical utility for code search and RAG pipelines across real codebases.
        </p>
        <div class="project-stack">
          <span class="stack-tag">Embeddings</span>
          <span class="stack-tag">RAG</span>
          <span class="stack-tag">Vector Search</span>
          <span class="stack-tag">Python</span>
        </div>
      </div>
    </div>
  </section>

  <!-- BLOG -->
  <section>
    <p class="section-label">04 — Writing</p>
    <div class="blog-list">
      <a href="https://dev.to/dev_kiran/storyblok-mcp-server-let-ai-agents-manage-your-content-3jaa" class="blog-item" target="_blank">
        <span class="blog-num">01</span>
        <span class="blog-title">Storyblok MCP Server: Let AI Agents Manage Your Content</span>
        <span class="blog-arrow">›</span>
      </a>
      <a href="https://dev.to/dev_kiran/pulstack-deploy-your-static-site-to-s3-or-github-in-1-min-5cin" class="blog-item" target="_blank">
        <span class="blog-num">02</span>
        <span class="blog-title">Pulstack: Deploy your static site to S3 or GitHub in &lt;1 min</span>
        <span class="blog-arrow">›</span>
      </a>
      <a href="https://dev.to/dev_kiran/i-tried-out-qodos-new-embed-model-qodo-embed-1-40h5" class="blog-item" target="_blank">
        <span class="blog-num">03</span>
        <span class="blog-title">I Tried Out Qodo's New Embed Model: Qodo-Embed-1</span>
        <span class="blog-arrow">›</span>
      </a>
    </div>
  </section>

  <!-- COMMUNITY -->
  <section>
    <p class="section-label">05 — Community</p>
    <div class="community-grid">
      <div class="community-card">
        <div class="community-role">Moderator &amp; Trusted Member</div>
        <div class="community-name">DEV Community</div>
        <div class="community-desc">Technical writer &amp; active contributor</div>
      </div>
      <div class="community-card">
        <div class="community-role">Lifetime Mentor</div>
        <div class="community-name">Exercism</div>
        <div class="community-desc">Guiding developers in practice</div>
      </div>
      <div class="community-card">
        <div class="community-role">Contributor</div>
        <div class="community-name">Open Source</div>
        <div class="community-desc">GitHub: Kiran1689</div>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section style="border-bottom: none;">
    <p class="section-label">06 — Contact</p>
    <p style="font-size:14px;color:var(--muted);margin-bottom:4px;">Open to opportunities, collaborations, and interesting AI projects.</p>
    <div class="contact-grid">
      <a href="mailto:arramohit99@gmail.com" class="contact-item">
        <div class="contact-icon">✉</div>
        <div>
          <div class="contact-label">Email</div>
          <div class="contact-value">arramohit99</div>
        </div>
      </a>
      <a href="https://www.linkedin.com/in/kiran-a-n/" class="contact-item" target="_blank">
        <div class="contact-icon">in</div>
        <div>
          <div class="contact-label">LinkedIn</div>
          <div class="contact-value">kiran-a-n</div>
        </div>
      </a>
      <a href="https://www.github.com/Kiran1689" class="contact-item" target="_blank">
        <div class="contact-icon">
          <svg width="16" height="16" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
        </div>
        <div>
          <div class="contact-label">GitHub</div>
          <div class="contact-value">Kiran1689</div>
        </div>
      </a>
      <a href="https://www.instagram.com/kiran_a_n" class="contact-item" target="_blank">
        <div class="contact-icon">📸</div>
        <div>
          <div class="contact-label">Instagram</div>
          <div class="contact-value">kiran_a_n</div>
        </div>
      </a>
    </div>
  </section>

  <div class="footer">
    <p>arra mohit · data scientist &amp; ai engineer · built with care</p>
  </div>

</div>
</body>
</html>
