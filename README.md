<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Evgeniy — Full-Stack Developer</title>
  <style>
    :root {
      --bg: #0b0f17;
      --surface: rgba(17, 24, 39, 0.72);
      --surface-hover: rgba(23, 33, 53, 0.88);
      --border: rgba(148, 163, 184, 0.16);
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #818cf8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: radial-gradient(circle at 50% 0%, #132238 0%, var(--bg) 65%);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      line-height: 1.65;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Настоящий снегопад на заднем плане за всем контентом */
    #snow-canvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      pointer-events: none;
      z-index: 0;
    }

    .page {
      position: relative;
      z-index: 1;
      max-width: 960px;
      margin: 0 auto;
      padding: 64px 24px 80px;
    }

    header.hero {
      text-align: center;
      padding: 36px 24px 48px;
      border-bottom: 1px solid var(--border);
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 0.4px;
      color: var(--accent);
      background: rgba(56, 189, 248, 0.1);
      border: 1px solid rgba(56, 189, 248, 0.28);
      border-radius: 999px;
      margin-bottom: 18px;
    }

    h1.hero-title {
      font-size: clamp(2.1rem, 5vw, 3.25rem);
      font-weight: 800;
      letter-spacing: -0.03em;
      margin-bottom: 14px;
    }

    .hero-sub {
      max-width: 680px;
      margin: 0 auto;
      color: var(--muted);
      font-size: 1.05rem;
    }

    section {
      margin-top: 52px;
    }

    h2 {
      font-size: 1.55rem;
      font-weight: 700;
      margin-bottom: 18px;
      letter-spacing: -0.02em;
    }

    .lead {
      color: var(--muted);
      margin-bottom: 20px;
    }

    .stack-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
      margin-bottom: 22px;
    }

    .card {
      background: var(--surface);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      transition: transform 0.2s ease, border-color 0.2s ease, background 0.2s ease;
    }

    .card:hover {
      transform: translateY(-2px);
      border-color: rgba(56, 189, 248, 0.4);
      background: var(--surface-hover);
    }

    .card h3 {
      font-size: 1.08rem;
      margin-bottom: 8px;
      color: #fff;
    }

    .card p {
      color: var(--muted);
      font-size: 0.94rem;
      margin-bottom: 10px;
    }

    .card p:last-child {
      margin-bottom: 0;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 12px;
    }

    .tag {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.78rem;
      padding: 4px 10px;
      border-radius: 8px;
      background: rgba(148, 163, 184, 0.1);
      border: 1px solid rgba(148, 163, 184, 0.18);
      color: #e2e8f0;
    }

    .stack-notes {
      background: var(--surface);
      backdrop-filter: blur(8px);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 18px 22px;
      list-style: none;
    }

    .stack-notes li {
      padding: 6px 0;
      color: var(--muted);
      font-size: 0.95rem;
    }

    .stack-notes strong {
      color: var(--text);
    }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 18px;
    }

    .project-wide {
      grid-column: 1 / -1;
    }

    .project-title {
      display: inline-block;
      color: var(--accent);
      text-decoration: none;
      font-weight: 700;
      font-size: 1.15rem;
      margin-bottom: 8px;
    }

    .project-title:hover {
      text-decoration: underline;
    }

    .project-note {
      font-style: italic;
      color: #cbd5e1 !important;
    }

    .connect-links {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 14px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 11px 18px;
      border-radius: 10px;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      color: #fff;
      background: rgba(30, 41, 59, 0.85);
      border: 1px solid rgba(148, 163, 184, 0.25);
      transition: border-color 0.2s ease, transform 0.2s ease;
    }

    .btn:hover {
      transform: translateY(-1px);
      border-color: var(--accent);
    }

    @media (max-width: 720px) {
      .projects-grid {
        grid-template-columns: 1fr;
      }
      .page {
        padding: 40px 16px 64px;
      }
    }
  </style>
</head>
<body>
  <canvas id="snow-canvas"></canvas>

  <div class="page">
    <header class="hero">
      <div class="badge">Full-Stack Developer • .NET &amp; TypeScript</div>
      <h1 class="hero-title">Hi there! I'm Evgeniy 👋</h1>
      <p class="hero-sub">
        I am a developer focused on creating high-performance server-side systems and designing responsive,
        visually appealing interfaces. I enjoy bridging the gap between robust backend logic and clean,
        semantic, and responsive frontend applications.
      </p>
    </header>

    <section id="stack">
      <h2>🛠 Tech Stack</h2>

      <div class="stack-grid">
        <div class="card">
          <h3>🌐 Frontend Development</h3>
          <p>Modern interfaces, component state, and fast build tooling.</p>
          <div class="tags">
            <span class="tag">JavaScript</span>
            <span class="tag">TypeScript</span>
            <span class="tag">React</span>
            <span class="tag">Vite</span>
            <span class="tag">HTML5</span>
            <span class="tag">CSS3</span>
            <span class="tag">Tailwind CSS</span>
            <span class="tag">Figma</span>
          </div>
        </div>

        <div class="card">
          <h3>⚙️ Backend &amp; Systems Development</h3>
          <p>Scalable APIs, server architecture, and native/desktop apps.</p>
          <div class="tags">
            <span class="tag">C#</span>
            <span class="tag">.NET</span>
            <span class="tag">ASP.NET Core</span>
            <span class="tag">EF Core</span>
            <span class="tag">Node.js</span>
            <span class="tag">C++</span>
            <span class="tag">Qt / QML</span>
          </div>
        </div>

        <div class="card">
          <h3>🗄 Databases &amp; Tools</h3>
          <p>Data persistence, containerization, reverse proxy, and version control.</p>
          <div class="tags">
            <span class="tag">PostgreSQL</span>
            <span class="tag">Docker</span>
            <span class="tag">Nginx</span>
            <span class="tag">Git</span>
          </div>
        </div>
      </div>

      <ul class="stack-notes">
        <li><strong>Layout &amp; Styling:</strong> HTML5 (Semantic markup), CSS3 (Flexbox, Grid, Tailwind CSS, Modern UI effects)</li>
        <li><strong>Design &amp; Prototyping:</strong> Figma for UI/UX wireframing and layouts</li>
        <li><strong>Backend Development:</strong> C#, .NET (ASP.NET Core, Entity Framework Core), Node.js, PostgreSQL, Docker &amp; Nginx</li>
        <li><strong>System &amp; Desktop Development:</strong> C++, Qt / QML</li>
      </ul>
    </section>

    <section id="projects">
      <h2>🚀 Highlight Projects (Pet Projects)</h2>
      <p class="lead">Each project represents a milestone in mastering new architecture patterns and user interfaces.</p>

      <div class="projects-grid">
        <article class="card">
          <a class="project-title" href="https://github.com/Nw1IE/Day-Night-Bar" target="_blank" rel="noreferrer">🍸 Day-Night-Bar</a>
          <p><strong>Description:</strong> A full-stack web application for a bar featuring an interactive menu, promotions, announcements, and a real-time admin panel.</p>
          <p><strong>Tech Stack:</strong> C#, ASP.NET Core, EF Core, PostgreSQL, JavaScript, Vite, Docker, Nginx</p>
          <p class="project-note">Built a containerized REST API with HttpOnly JWT cookie authentication, IP-based rate limiting, brute-force protection, and a responsive SEO-ready frontend.</p>
        </article>

        <article class="card">
          <a class="project-title" href="https://github.com/Nw1IE/Blog" target="_blank" rel="noreferrer">📝 Blog Platform</a>
          <p><strong>Description:</strong> A lightweight and high-performance web platform for publishing articles and microblogging.</p>
          <p><strong>Tech Stack:</strong> TypeScript, Vite, Tailwind CSS, HTML5/CSS3</p>
          <p class="project-note">Engineered a clean, strongly-typed vanilla TypeScript architecture without heavy framework overhead, focusing on semantic markup and readable layout.</p>
        </article>

        <article class="card project-wide">
          <a class="project-title" href="https://github.com/Nw1IE/Live-ToDo-Wallpaper" target="_blank" rel="noreferrer">🖼 Live ToDo Wallpaper</a>
          <p><strong>Description:</strong> A Windows desktop web application that combines looping live <code>.mp4</code> background videos with an interactive To-Do tracker.</p>
          <p><strong>Tech Stack:</strong> Node.js, JavaScript, HTML5/CSS3, PM2, Windows Batch</p>
          <p class="project-note">Built a lightweight local server delivering video backgrounds under a glassmorphic To-Do UI, with background process management via PM2 and automated Windows setup scripts.</p>
        </article>
      </div>
    </section>

    <section id="focus">
      <h2>📈 Core Focus Right Now</h2>
      <p class="lead">
        I am currently diving deeper into ASP.NET Core architecture, advanced PostgreSQL database optimization,
        and building full-stack scalable web applications powered by React / TypeScript + .NET. Additionally,
        I am passionate about workflow automation, Docker deployments, and system-level programming.
      </p>
    </section>

    <section id="connect">
      <h2>🤝 Let's Connect!</h2>
      <div class="connect-links">
        <a class="btn" href="https://github.com/Nw1IE" target="_blank" rel="noreferrer">GitHub (@Nw1IE)</a>
        <a class="btn" href="https://t.me/FutureDriver" target="_blank" rel="noreferrer">Telegram (@FutureDriver)</a>
      </div>
    </section>
  </div>

  <script>
    const canvas = document.getElementById("snow-canvas");
    const ctx = canvas.getContext("2d");

    let width = 0;
    let height = 0;
    let flakes = [];

    function createFlakes(count) {
      return Array.from({ length: count }, () => {
        const roll = Math.random();
        if (roll < 0.45) {
          return {
            x: Math.random() * width,
            y: Math.random() * height,
            r: 1.1 + Math.random() * 1.0,
            vy: 0.7 + Math.random() * 0.8,
            vx: -0.35 + Math.random() * 0.7,
            swing: 8 + Math.random() * 12,
            phase: Math.random() * Math.PI * 2,
            alpha: 0.25 + Math.random() * 0.25,
          };
        }
        if (roll < 0.8) {
          return {
            x: Math.random() * width,
            y: Math.random() * height,
            r: 2.0 + Math.random() * 1.2,
            vy: 1.3 + Math.random() * 1.1,
            vx: -0.5 + Math.random() * 1.0,
            swing: 14 + Math.random() * 16,
            phase: Math.random() * Math.PI * 2,
            alpha: 0.45 + Math.random() * 0.25,
          };
        }
        return {
          x: Math.random() * width,
          y: Math.random() * height,
          r: 3.1 + Math.random() * 1.6,
          vy: 2.1 + Math.random() * 1.4,
          vx: -0.6 + Math.random() * 1.2,
          swing: 20 + Math.random() * 22,
          phase: Math.random() * Math.PI * 2,
          alpha: 0.7 + Math.random() * 0.25,
        };
      });
    }

    function resize() {
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      width = window.innerWidth;
      height = window.innerHeight;
      canvas.width = Math.floor(width * dpr);
      canvas.height = Math.floor(height * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      const targetCount = Math.min(220, Math.max(85, Math.floor((width * height) / 7500)));
      flakes = createFlakes(targetCount);
    }

    let tick = 0;
    function render() {
      tick += 0.015;
      ctx.clearRect(0, 0, width, height);

      for (const f of flakes) {
        f.y += f.vy;
        const swayX = Math.sin(tick + f.phase) * 0.35 + f.vx * 0.25;
        f.x += swayX;

        if (f.y > height + 10) {
          f.y = -10;
          f.x = Math.random() * width;
        }
        if (f.x > width + 10) f.x = -10;
        if (f.x < -10) f.x = width + 10;

        ctx.beginPath();
        ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(226, 244, 255, ${f.alpha.toFixed(2)})`;
        ctx.fill();
      }

      requestAnimationFrame(render);
    }

    window.addEventListener("resize", resize);
    resize();
    render();
  </script>
</body>
</html>
