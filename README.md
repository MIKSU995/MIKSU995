<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Fahmi Hartanto — GitHub Profile Preview</title>
  <script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>
  <style>
    @keyframes blink {
      0%, 50% { opacity: 1; }
      51%, 100% { opacity: 0; }
    }
    .cursor-blink {
      animation: blink 1s infinite;
    }
  </style>
</head>
<body class="bg-[var(--background)] text-[var(--foreground)] antialiased m-0 p-4 sm:p-6 lg:p-8">
  <div class="max-w-5xl mx-auto space-y-6 min-w-0">

    <!-- Top Bar -->
    <div class="flex flex-wrap items-center justify-between gap-3 pb-3 border-b border-[var(--border)]">
      <div class="flex items-center gap-2 text-xs text-[var(--muted-foreground)]">
        <span class="inline-block w-2.5 h-2.5 rounded-full bg-[var(--success)]"></span>
        <span class="font-mono font-medium text-[var(--foreground)]">MIKSU995 / README.md</span>
        <span>·</span>
        <span>Interactive Profile Preview</span>
      </div>
      <div class="flex items-center gap-2 text-xs">
        <span class="px-2.5 py-1 rounded-full bg-[var(--card)] border border-[var(--border)] text-[var(--muted-foreground)] font-mono">
          Open for Internship · Feb 2027
        </span>
      </div>
    </div>

    <!-- Hero Banner -->
    <section class="bg-[var(--card)] border border-[var(--border)] rounded-2xl p-5 sm:p-7">
      <div class="flex flex-col sm:flex-row items-center sm:items-start gap-6">
        <div class="shrink-0 flex flex-col items-center gap-2">
          <div class="p-1 rounded-2xl border border-[var(--border)] bg-[var(--background)]">
            <img
              src="./profile.jpg"
              alt="Fahmi Hartanto"
              class="w-36 h-44 sm:w-40 sm:h-48 object-cover rounded-xl"
            />
          </div>
          <span class="text-xs font-mono text-[var(--muted-foreground)]">@MIKSU995</span>
        </div>

        <div class="flex-1 min-w-0 text-center sm:text-left space-y-3">
          <div>
            <h1 class="text-2xl sm:text-3xl font-bold tracking-tight text-[var(--foreground)]">
              Hi, I'm Fahmi Hartanto 👋
            </h1>
            <p class="text-sm sm:text-base text-[var(--muted-foreground)] mt-1">
              <strong class="text-[var(--foreground)]">Full-Stack Web &amp; Mobile Developer</strong> · Informatics Engineering at
              <strong class="text-[var(--foreground)]">Universitas Esa Unggul</strong>
            </p>
          </div>

          <!-- Typing SVG Simulation -->
          <div class="py-1.5 px-3 rounded-lg bg-[var(--background)] border border-[var(--border)] inline-flex items-center max-w-full overflow-x-auto">
            <span class="font-mono text-xs sm:text-sm font-semibold text-[var(--primary)] whitespace-nowrap">
              <span id="typing-text"></span><span class="cursor-blink">|</span>
            </span>
          </div>

          <!-- Action Badges -->
          <div class="flex flex-wrap items-center justify-center sm:justify-start gap-2 pt-1">
            <a
              href="https://miksu995.github.io/portofolio-/"
              target="_blank"
              rel="noopener noreferrer"
              class="px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-[var(--primary)] text-[var(--primary-foreground)] hover:opacity-90 transition"
            >
              🌐 Portfolio
            </a>
            <a
              href="mailto:fahmihartanto6@gmail.com"
              class="px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-[var(--secondary)] text-[var(--secondary-foreground)] border border-[var(--border)] hover:opacity-90 transition"
            >
              ✉️ Email Me
            </a>
            <a
              href="https://github.com/MIKSU995?tab=repositories"
              target="_blank"
              rel="noopener noreferrer"
              class="px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-[var(--secondary)] text-[var(--secondary-foreground)] border border-[var(--border)] hover:opacity-90 transition"
            >
              📦 Repositories
            </a>
            <span class="px-3 py-1.5 rounded-lg text-xs font-mono bg-[var(--background)] border border-[var(--border)] text-[var(--muted-foreground)]">
              👁️ Views: <strong class="text-[var(--foreground)]">24+</strong>
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- 2-Column Bento: About Me & Developer Snapshot -->
    <section class="grid grid-cols-1 lg:grid-cols-12 gap-4">
      <div class="lg:col-span-7 bg-[var(--card)] border border-[var(--border)] rounded-2xl p-5 space-y-3 min-w-0">
        <h2 class="text-base font-bold text-[var(--foreground)] flex items-center gap-2">
          <span>👨‍💻</span> About Me
        </h2>
        <p class="text-sm text-[var(--muted-foreground)] leading-relaxed">
          I am an <strong class="text-[var(--foreground)]">Informatics Engineering undergraduate</strong> at
          <strong class="text-[var(--foreground)]">Universitas Esa Unggul</strong> focused on building clean, scalable web platforms,
          cross-platform mobile apps, and quantitative data pipelines.
        </p>
        <ul class="space-y-2 text-sm text-[var(--muted-foreground)]">
          <li class="flex items-start gap-2">
            <span>🔭</span>
            <span><strong class="text-[var(--foreground)]">Engineering Focus:</strong> Full-stack web (<code class="text-xs px-1 py-0.5 rounded bg-[var(--background)] border border-[var(--border)] text-[var(--code-foreground)]">Laravel</code>, <code class="text-xs px-1 py-0.5 rounded bg-[var(--background)] border border-[var(--border)] text-[var(--code-foreground)]">Next.js</code>, <code class="text-xs px-1 py-0.5 rounded bg-[var(--background)] border border-[var(--border)] text-[var(--code-foreground)]">Vite</code>) &amp; mobile (<code class="text-xs px-1 py-0.5 rounded bg-[var(--background)] border border-[var(--border)] text-[var(--code-foreground)]">Flutter</code>).</span>
          </li>
          <li class="flex items-start gap-2">
            <span>🧬</span>
            <span><strong class="text-[var(--foreground)]">TBC Clinical Research:</strong> Student researcher handling field data collection &amp; dataset aggregation across <strong class="text-[var(--foreground)]">7 hospitals</strong>.</span>
          </li>
          <li class="flex items-start gap-2">
            <span>🎮</span>
            <span><strong class="text-[var(--foreground)]">Esports Analytics:</strong> Curating primary VOD match telemetry from <strong class="text-[var(--foreground)]">MPL Indonesia</strong> for MLBB predictive modeling.</span>
          </li>
          <li class="flex items-start gap-2">
            <span>⚡</span>
            <span><strong class="text-[var(--foreground)]">Core Interests:</strong> Web Architecture, RESTful APIs, Data Mining &amp; Network Infrastructure.</span>
          </li>
        </ul>
      </div>

      <div class="lg:col-span-5 bg-[var(--card)] border border-[var(--border)] rounded-2xl p-5 flex flex-col justify-between min-w-0">
        <div class="flex items-center justify-between gap-2 mb-3">
          <h2 class="text-base font-bold text-[var(--foreground)] flex items-center gap-2">
            <span>⚡</span> Developer Snapshot
          </h2>
          <button
            id="copy-ts-btn"
            type="button"
            class="text-xs px-2.5 py-1 rounded-md bg-[var(--background)] border border-[var(--border)] text-[var(--muted-foreground)] hover:text-[var(--foreground)] transition cursor-pointer"
          >
            Copy TS
          </button>
        </div>
        <pre id="ts-snippet" class="text-xs font-mono leading-relaxed p-3.5 rounded-xl bg-[var(--background)] border border-[var(--border)] text-[var(--code-foreground)] overflow-x-auto">const fahmi = {
  role: "Full-Stack &amp; Mobile Dev",
  education: "Universitas Esa Unggul",
  major: "Informatics Engineering",
  availability: {
    status: "Open for Internship",
    target: "Software Eng / Full-Stack",
    starting: "February 2027",
  },
  currentlyBuilding: [
    "Web Platforms (Next.js / Laravel)",
    "Mobile Apps (Flutter + Supabase)",
    "Data Mining Pipelines (Python)",
  ],
};</pre>
      </div>
    </section>

    <!-- Tech Stack & Ecosystem -->
    <section class="bg-[var(--card)] border border-[var(--border)] rounded-2xl p-5 space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <h2 class="text-base font-bold text-[var(--foreground)]">🛠️ Tech Stack &amp; Ecosystem</h2>
        <div id="stack-filters" class="flex items-center gap-1.5 overflow-x-auto whitespace-nowrap">
          <button data-stack="all" class="stack-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--primary)] text-[var(--primary-foreground)] cursor-pointer">All (20)</button>
          <button data-stack="frontend" class="stack-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--background)] border border-[var(--border)] text-[var(--muted-foreground)] cursor-pointer">Web &amp; Frontend</button>
          <button data-stack="backend" class="stack-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--background)] border border-[var(--border)] text-[var(--muted-foreground)] cursor-pointer">Backend &amp; DB</button>
          <button data-stack="mobile" class="stack-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--background)] border border-[var(--border)] text-[var(--muted-foreground)] cursor-pointer">Mobile &amp; Tools</button>
        </div>
      </div>

      <div id="stack-grid" class="flex flex-wrap gap-2"></div>
    </section>

    <!-- Featured Projects -->
    <section class="space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <h2 class="text-base font-bold text-[var(--foreground)]">🚀 Featured Projects</h2>
        <div id="project-filters" class="flex items-center gap-1.5 overflow-x-auto whitespace-nowrap">
          <button data-proj="all" class="proj-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--primary)] text-[var(--primary-foreground)] cursor-pointer">All (5)</button>
          <button data-proj="web" class="proj-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--card)] border border-[var(--border)] text-[var(--muted-foreground)] cursor-pointer">Web</button>
          <button data-proj="mobile" class="proj-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--card)] border border-[var(--border)] text-[var(--muted-foreground)] cursor-pointer">Mobile</button>
          <button data-proj="data" class="proj-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--card)] border border-[var(--border)] text-[var(--muted-foreground)] cursor-pointer">Data Mining</button>
        </div>
      </div>

      <div id="projects-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- GitHub Analytics Visual Preview -->
    <section class="bg-[var(--card)] border border-[var(--border)] rounded-2xl p-5 space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <h2 class="text-base font-bold text-[var(--foreground)]">📈 GitHub Analytics Preview</h2>
        <span class="text-xs text-[var(--muted-foreground)]">Simulated layout preview (live stats load on GitHub)</span>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div class="p-4 rounded-xl bg-[var(--background)] border border-[var(--border)] space-y-1">
          <div class="text-xs text-[var(--muted-foreground)]">Primary Focus</div>
          <div class="text-lg font-bold text-[var(--primary)]">Full-Stack &amp; Mobile</div>
          <div class="text-xs text-[var(--muted-foreground)]">Laravel · Next.js · Flutter</div>
        </div>
        <div class="p-4 rounded-xl bg-[var(--background)] border border-[var(--border)] space-y-1">
          <div class="text-xs text-[var(--muted-foreground)]">Featured Stack Mix</div>
          <div class="w-full h-2.5 rounded-full overflow-hidden flex bg-[var(--card)] mt-2">
            <div style="width: 34%; background: var(--chart-1);" title="TypeScript / JS"></div>
            <div style="width: 26%; background: var(--chart-2);" title="Dart / Flutter"></div>
            <div style="width: 22%; background: var(--chart-3);" title="PHP / Laravel"></div>
            <div style="width: 18%; background: var(--chart-4);" title="Python"></div>
          </div>
          <div class="flex flex-wrap gap-x-3 gap-y-1 pt-1 text-xs text-[var(--muted-foreground)]">
            <span>TS/JS 34%</span>
            <span>Dart 26%</span>
            <span>PHP 22%</span>
            <span>Python 18%</span>
          </div>
        </div>
        <div class="p-4 rounded-xl bg-[var(--background)] border border-[var(--border)] space-y-1">
          <div class="text-xs text-[var(--muted-foreground)]">Internship Target</div>
          <div class="text-lg font-bold text-[var(--foreground)]">February 2027</div>
          <div class="text-xs text-[var(--muted-foreground)]">SWE / Full-Stack Web Developer</div>
        </div>
      </div>

      <!-- Interactive Activity Graph SVG -->
      <div class="p-4 rounded-xl bg-[var(--background)] border border-[var(--border)] space-y-2">
        <div class="flex items-center justify-between text-xs">
          <span class="font-medium text-[var(--foreground)]">Contribution Activity Trend</span>
          <span id="graph-tooltip" class="font-mono text-[var(--primary)]">Hover a point to inspect</span>
        </div>
        <div class="w-full overflow-x-auto">
          <svg id="activity-svg" viewBox="0 0 640 130" class="w-full min-w-[420px] h-32"></svg>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="pt-2 pb-4 border-t border-[var(--border)] text-center text-xs text-[var(--muted-foreground)]">
      Engineered with 💙 by <a href="https://miksu995.github.io/portofolio-/" target="_blank" rel="noopener noreferrer" class="text-[var(--link)] hover:underline">Fahmi Hartanto</a> · Open for SWE / Full-Stack Internships starting Feb 2027
    </footer>

  </div>

  <script>
    // 1. Typing Animation
    const lines = [
      "Building Scalable Web & Mobile Apps",
      "Clinical & Esports Data Analytics",
      "Open for Internship (February 2027)"
    ];
    let lineIdx = 0;
    let charIdx = 0;
    let isDeleting = false;
    const typingEl = document.getElementById("typing-text");

    function typeLoop() {
      const current = lines[lineIdx];
      if (!isDeleting) {
        typingEl.textContent = current.slice(0, charIdx + 1);
        charIdx++;
        if (charIdx === current.length) {
          isDeleting = true;
          setTimeout(typeLoop, 1400);
          return;
        }
        setTimeout(typeLoop, 55);
      } else {
        typingEl.textContent = current.slice(0, charIdx - 1);
        charIdx--;
        if (charIdx === 0) {
          isDeleting = false;
          lineIdx = (lineIdx + 1) % lines.length;
          setTimeout(typeLoop, 300);
          return;
        }
        setTimeout(typeLoop, 30);
      }
    }
    typeLoop();

    // 2. Copy TS Snippet
    const copyBtn = document.getElementById("copy-ts-btn");
    const tsSnippet = document.getElementById("ts-snippet");
    copyBtn.addEventListener("click", async () => {
      try {
        await navigator.clipboard.writeText(tsSnippet.textContent);
        copyBtn.textContent = "Copied!";
        setTimeout(() => { copyBtn.textContent = "Copy TS"; }, 1500);
      } catch {
        copyBtn.textContent = "Copy ready";
      }
    });

    // 3. Tech Stack Filter
    const stackItems = [
      { name: "Laravel", cat: "frontend" },
      { name: "Next.js", cat: "frontend" },
      { name: "React", cat: "frontend" },
      { name: "TypeScript", cat: "frontend" },
      { name: "JavaScript", cat: "frontend" },
      { name: "PHP", cat: "frontend" },
      { name: "Tailwind CSS", cat: "frontend" },
      { name: "Vite", cat: "frontend" },
      { name: "HTML5", cat: "frontend" },
      { name: "CSS3", cat: "frontend" },
      { name: "Node.js", cat: "backend" },
      { name: "Python", cat: "backend" },
      { name: "PostgreSQL", cat: "backend" },
      { name: "MySQL", cat: "backend" },
      { name: "Supabase", cat: "backend" },
      { name: "Firebase", cat: "backend" },
      { name: "Flutter", cat: "mobile" },
      { name: "Dart", cat: "mobile" },
      { name: "Git", cat: "mobile" },
      { name: "GitHub", cat: "mobile" }
    ];

    const stackGrid = document.getElementById("stack-grid");
    function renderStack(filter) {
      stackGrid.innerHTML = "";
      stackItems
        .filter(item => filter === "all" || item.cat === filter)
        .forEach(item => {
          const pill = document.createElement("span");
          pill.className = "px-3 py-1.5 rounded-lg text-xs font-mono font-medium bg-[var(--background)] border border-[var(--border)] text-[var(--foreground)]";
          pill.textContent = item.name;
          stackGrid.appendChild(pill);
        });
    }
    renderStack("all");

    document.querySelectorAll(".stack-tab").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".stack-tab").forEach(b => {
          b.className = "stack-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--background)] border border-[var(--border)] text-[var(--muted-foreground)] cursor-pointer";
        });
        btn.className = "stack-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--primary)] text-[var(--primary-foreground)] cursor-pointer";
        renderStack(btn.dataset.stack);
      });
    });

    // 4. Projects Grid & Filter
    const projects = [
      {
        icon: "📱",
        title: "PARVE — Valet Parking App",
        cat: "mobile",
        url: "https://github.com/MIKSU995",
        desc: "Multi-role mobile app (Admin, Attendant, User) streamlining real-time valet parking operations and digital ticket tracking.",
        tags: ["Flutter", "Dart", "Supabase"]
      },
      {
        icon: "🌐",
        title: "KesempatanKita",
        cat: "web",
        url: "https://github.com/MIKSU995",
        desc: "Web aggregator curating student internships, scholarships, MBKM programs, and competitions with smart filtering and bookmarks.",
        tags: ["Next.js", "TypeScript", "Tailwind CSS"]
      },
      {
        icon: "🔐",
        title: "Secure Auth Web System",
        cat: "web",
        url: "https://github.com/MIKSU995",
        desc: "Cryptography authentication web application implementing secure user registration, password hashing, and session handling.",
        tags: ["Python", "JavaScript", "MySQL"]
      },
      {
        icon: "📊",
        title: "Thesis Readiness Data Mining",
        cat: "data",
        url: "https://github.com/MIKSU995",
        desc: "Quantitative analysis pipeline evaluating student thesis readiness using Simple Matching Coefficient (SMC) and Jaccard similarity metrics.",
        tags: ["Python", "Google Colab", "Data Mining"]
      },
      {
        icon: "✨",
        title: "Interactive 3D Portfolio",
        cat: "web",
        url: "https://miksu995.github.io/portofolio-/",
        desc: "Custom 3D-perspective personal portfolio website engineered from scratch without heavy external UI frameworks.",
        tags: ["HTML5", "CSS 3D", "Vanilla JS"],
        fullWidth: true
      }
    ];

    const projectsGrid = document.getElementById("projects-grid");
    function renderProjects(filter) {
      projectsGrid.innerHTML = "";
      projects
        .filter(p => filter === "all" || p.cat === filter)
        .forEach(p => {
          const card = document.createElement("a");
          card.href = p.url;
          card.target = "_blank";
          card.rel = "noopener noreferrer";
          const spanClass = p.fullWidth && filter === "all" ? "md:col-span-2" : "";
          card.className = `block p-5 rounded-2xl bg-[var(--card)] border border-[var(--border)] hover:border-[var(--primary)] transition space-y-3 ${spanClass}`;
          card.innerHTML = `
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-sm sm:text-base font-bold text-[var(--foreground)]">${p.icon} ${p.title}</h3>
              <span class="text-xs text-[var(--primary)] font-mono">↗</span>
            </div>
            <p class="text-xs sm:text-sm text-[var(--muted-foreground)] leading-relaxed">${p.desc}</p>
            <div class="flex flex-wrap gap-1.5">
              ${p.tags.map(t => `<span class="px-2.5 py-0.5 rounded-md text-xs font-mono bg-[var(--background)] border border-[var(--border)] text-[var(--muted-foreground)]">${t}</span>`).join("")}
            </div>
          `;
          projectsGrid.appendChild(card);
        });
    }
    renderProjects("all");

    document.querySelectorAll(".proj-tab").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".proj-tab").forEach(b => {
          b.className = "proj-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--card)] border border-[var(--border)] text-[var(--muted-foreground)] cursor-pointer";
        });
        btn.className = "proj-tab px-3 py-1 rounded-lg text-xs font-medium bg-[var(--primary)] text-[var(--primary-foreground)] cursor-pointer";
        renderProjects(btn.dataset.proj);
      });
    });

    // 5. Activity Graph SVG
    const points = [
      { label: "W1", val: 6 },
      { label: "W2", val: 11 },
      { label: "W3", val: 8 },
      { label: "W4", val: 15 },
      { label: "W5", val: 12 },
      { label: "W6", val: 19 },
      { label: "W7", val: 14 },
      { label: "W8", val: 22 },
      { label: "W9", val: 17 },
      { label: "W10", val: 25 },
      { label: "W11", val: 21 },
      { label: "W12", val: 28 }
    ];
    const svg = document.getElementById("activity-svg");
    const tooltip = document.getElementById("graph-tooltip");
    const w = 640, h = 130, padX = 24, padY = 18;
    const maxVal = Math.max(...points.map(p => p.val));
    const coords = points.map((p, i) => {
      const x = padX + (i * (w - padX * 2)) / (points.length - 1);
      const y = h - padY - (p.val / maxVal) * (h - padY * 2);
      return { x, y, ...p };
    });

    const linePath = coords.map((c, i) => `${i === 0 ? "M" : "L"} ${c.x} ${c.y}`).join(" ");
    const areaPath = `${linePath} L ${coords[coords.length - 1].x} ${h - padY} L ${coords[0].x} ${h - padY} Z`;

    svg.innerHTML = `
      <defs>
        <linearGradient id="areaGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="var(--primary)" stop-opacity="0.35" />
          <stop offset="100%" stop-color="var(--primary)" stop-opacity="0.02" />
        </linearGradient>
      </defs>
      <path d="${areaPath}" fill="url(#areaGrad)" />
      <path d="${linePath}" fill="none" stroke="var(--primary)" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />
      ${coords.map(c => `
        <circle cx="${c.x}" cy="${c.y}" r="4.5" fill="var(--card)" stroke="var(--primary)" stroke-width="2" class="cursor-pointer" data-label="${c.label}" data-val="${c.val}" />
        <text x="${c.x}" y="${h - 2}" text-anchor="middle" fill="var(--muted-foreground)" font-size="12">${c.label}</text>
      `).join("")}
    `;

    svg.querySelectorAll("circle").forEach(circle => {
      circle.addEventListener("mouseenter", () => {
        tooltip.textContent = `${circle.dataset.label}: ${circle.dataset.val} contributions (preview)`;
        circle.setAttribute("r", "6");
      });
      circle.addEventListener("mouseleave", () => {
        circle.setAttribute("r", "4.5");
      });
    });
  </script>
</body>
</html>
