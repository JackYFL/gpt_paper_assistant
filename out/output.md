

<style>
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800;900&family=Newsreader:ital,opsz,wght@0,6..72,400..700;1,6..72,400..700&display=swap");

:root {
  color-scheme: light dark;
  --paper-bg: #f6f7f4;
  --ink: #1f2a2e;
  --muted: #647071;
  --line: #d9dfda;
  --panel: #ffffff;
  --accent: #276e6a;
  --accent-2: #a63d40;
  --soft: #e6efe8;
  --soft-2: #f4e8df;
  --tint: #f8fbf9;
  --cream: #fbfaf7;
  --shadow: 0 10px 24px rgba(31, 42, 46, 0.08);
  --serif: Newsreader, "Iowan Old Style", Georgia, serif;
}

@media (prefers-color-scheme: dark) {
  :root {
    --paper-bg: #14181a;
    --ink: #e7ecea;
    --muted: #9aa7a5;
    --line: #2c3537;
    --panel: #1c2225;
    --accent: #7cc7c0;
    --accent-2: #e29a9c;
    --soft: #21302e;
    --soft-2: #34272a;
    --tint: #1e2629;
    --cream: #20262a;
    --shadow: 0 10px 24px rgba(0, 0, 0, 0.35);
  }
}

html {
  scroll-behavior: smooth;
}

::selection {
  background: var(--soft);
}

body {
  margin: 0;
  background: var(--paper-bg);
  color: var(--ink);
  font: 16px/1.6 Inter, ui-sans-serif, system-ui, -apple-system,
    BlinkMacSystemFont, "Segoe UI", sans-serif;
}

a {
  color: inherit;
  text-decoration-color: color-mix(in srgb, var(--accent) 45%, transparent);
  text-underline-offset: 0.18em;
}

.daily-arxiv {
  max-width: 1180px;
  margin: 0 auto;
  padding: 40px 20px 72px;
}

.daily-arxiv::before {
  content: "";
  display: block;
  height: 4px;
  border-radius: 999px;
  background: linear-gradient(90deg, var(--accent), var(--accent-2) 60%, transparent);
}

.hero {
  display: grid;
  grid-template-columns: minmax(0, 1.45fr) minmax(260px, 0.55fr);
  gap: 28px;
  align-items: end;
  padding: 42px 0 30px;
  border-bottom: 1px solid var(--line);
}

.eyebrow, .paper-kicker {
  margin: 0 0 10px;
  color: var(--accent);
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0;
  text-transform: uppercase;
}

.hero h1 {
  max-width: 820px;
  margin: 0;
  font-family: var(--serif);
  font-size: clamp(2.2rem, 7vw, 5.8rem);
  font-weight: 600;
  line-height: 1;
  letter-spacing: -0.015em;
}

.hero-copy {
  max-width: 760px;
  margin: 18px 0 0;
  color: var(--muted);
  font-size: 1.06rem;
}

.metrics {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px;
}

.archive-hero .metrics {
  grid-template-columns: minmax(220px, 1fr);
  min-width: 220px;
}

.metric {
  min-height: 88px;
  padding: 16px;
  border: 1px solid var(--line);
  border-radius: 8px;
  background: var(--panel);
}

.metric span {
  display: block;
  color: var(--muted);
  font-size: 0.8rem;
  font-weight: 700;
}

.metric strong {
  display: block;
  margin-top: 8px;
  font-family: var(--serif);
  font-size: 1.8rem;
  line-height: 1;
  overflow-wrap: anywhere;
}

.section-title {
  margin: 34px 0 14px;
  font-family: var(--serif);
  font-size: 1.6rem;
  font-weight: 600;
}

.category-groups {
  display: grid;
  gap: 24px;
}

.category-section,
.topic-section {
  scroll-margin-top: 18px;
}

.category-heading,
.topic-heading {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin: 0 0 10px;
  cursor: pointer;
  list-style: none;
  user-select: none;
}

.category-heading::-webkit-details-marker,
.topic-heading::-webkit-details-marker {
  display: none;
}

.category-heading::before,
.topic-heading::before {
  content: "▾";
  color: var(--accent);
  font-size: 0.9rem;
  line-height: 1;
  transform: rotate(0deg);
  transition: transform 140ms ease;
}

details:not([open]) > .category-heading::before,
details:not([open]) > .topic-heading::before {
  transform: rotate(-90deg);
}

.category-heading h3 {
  color: var(--ink);
  font-size: 1rem;
  margin: 0;
}

.category-heading span {
  color: var(--muted);
  font-size: 0.86rem;
  font-weight: 700;
}

.topic-section {
  display: grid;
  gap: 10px;
  margin-top: 14px;
}

.topic-section h4 {
  margin: 0;
  color: var(--accent-2);
  font-size: 0.9rem;
  font-weight: 900;
}

.topic-heading {
  color: var(--accent-2);
  font-size: 0.9rem;
  font-weight: 900;
}

.topic-heading::before {
  color: var(--accent-2);
}

.queue {
  display: grid;
  gap: 10px;
}

.paper-row {
  border: 1px solid var(--line);
  border-radius: 8px;
  background: var(--panel);
  overflow: hidden;
  transition: border-color 150ms ease, box-shadow 150ms ease;
}

.paper-row:hover {
  border-color: color-mix(in srgb, var(--accent) 55%, var(--line));
  box-shadow: var(--shadow);
}

.paper-row[open] {
  border-color: color-mix(in srgb, var(--accent) 45%, var(--line));
  box-shadow: inset 3px 0 0 var(--accent), var(--shadow);
}

.paper-row-summary {
  display: grid;
  grid-template-columns: 36px minmax(0, 1fr) auto 14px;
  gap: 12px;
  align-items: start;
  min-height: 74px;
  padding: 14px;
  cursor: pointer;
  list-style: none;
  user-select: none;
  transition: background 140ms ease;
}

.paper-row-summary:hover {
  background: var(--tint);
}

.paper-row-summary:focus-visible,
.category-heading:focus-visible,
.topic-heading:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.paper-row-summary::-webkit-details-marker {
  display: none;
}

.paper-row-summary::after {
  content: "▾";
  grid-column: 4;
  grid-row: 1;
  justify-self: end;
  margin-top: 5px;
  color: var(--muted);
  font-size: 0.85rem;
  line-height: 1;
  transform: rotate(0deg);
  transition: transform 140ms ease;
}

.paper-row:not([open]) > .paper-row-summary::after {
  transform: rotate(-90deg);
}

.queue-index {
  display: grid;
  width: 36px;
  height: 36px;
  place-items: center;
  border-radius: 50%;
  background: var(--soft);
  color: var(--accent);
  font-weight: 800;
  transition: background 140ms ease, color 140ms ease;
}

.paper-row[open] .queue-index {
  background: var(--accent);
  color: var(--panel);
}

.paper-row-copy strong {
  display: block;
  line-height: 1.28;
}

.paper-row-copy small {
  display: block;
  margin-top: 7px;
  color: var(--muted);
  line-height: 1.35;
}

.paper-row-detail {
  padding: 0 18px 18px 62px;
  border-top: 1px solid var(--line);
}

.paper-row[open] .paper-row-detail {
  animation: detail-reveal 200ms ease;
}

@keyframes detail-reveal {
  from {
    opacity: 0;
    transform: translateY(-4px);
  }
  to {
    opacity: 1;
    transform: none;
  }
}

.paper-row-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  align-items: center;
  justify-content: space-between;
  padding-top: 16px;
  color: var(--muted);
  font-size: 0.82rem;
  font-weight: 800;
  text-transform: uppercase;
}

.category-tags,
.topic-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: 10px;
}

.category-tag {
  padding: 4px 8px;
  border: 1px solid color-mix(in srgb, var(--accent) 25%, transparent);
  border-radius: 999px;
  background: var(--tint);
  color: var(--accent);
  font-size: 0.76rem;
  font-weight: 800;
  line-height: 1;
}

.topic-tag {
  padding: 4px 8px;
  border-radius: 999px;
  background: var(--soft-2);
  color: var(--accent-2);
  font-size: 0.76rem;
  font-weight: 800;
  line-height: 1;
}

.score-pill {
  min-width: 38px;
  padding: 5px 8px;
  border-radius: 999px;
  background: var(--soft-2);
  color: var(--accent-2);
  font-size: 0.84rem;
  font-weight: 800;
  text-align: center;
}

.score-pill.score-high {
  background: var(--accent);
  color: var(--panel);
}

.score-pill.score-low {
  border: 1px solid var(--line);
  background: transparent;
  color: var(--muted);
}

.paper-action {
  flex: 0 0 auto;
  align-self: start;
  padding: 8px 12px;
  border: 1px solid var(--accent);
  border-radius: 999px;
  color: var(--accent);
  font-size: 0.88rem;
  font-weight: 800;
  text-decoration: none;
  transition: background 140ms ease, color 140ms ease;
}

.paper-action:hover {
  background: var(--accent);
  color: var(--panel);
}

.authors, .comment, .abstract {
  margin: 14px 0 0;
}

.authors {
  color: var(--muted);
}

.paper-scores {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 16px;
}

.paper-scores span {
  padding: 6px 10px;
  border-radius: 999px;
  background: var(--soft);
  color: var(--accent);
  font-weight: 700;
}

.abstract {
  max-width: 78ch;
  line-height: 1.7;
}

.comment {
  padding: 12px 14px;
  border-left: 4px solid var(--accent);
  border-radius: 0 8px 8px 0;
  background: var(--tint);
}

.prompt-block {
  margin-top: 30px;
  padding: 22px;
  border: 1px solid var(--line);
  border-radius: 8px;
  background: var(--cream);
}

.prompt-block pre {
  overflow-x: auto;
  white-space: pre-wrap;
}

.cloud-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 16px;
}

.cloud-card {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 22px 24px 26px;
  border: 1px solid var(--line);
  border-radius: 12px;
  background:
    radial-gradient(120% 100% at 50% 0%, var(--tint), var(--panel) 70%);
  box-shadow: var(--shadow);
}

.cloud-card h3 {
  margin: 0;
  color: var(--muted);
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  text-align: center;
}

.word-cloud {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 2px 16px;
  padding: 6px 4px;
  line-height: 1.15;
  text-align: center;
}

.cloud-word {
  font-weight: 800;
  letter-spacing: -0.015em;
  cursor: default;
  transition: transform 160ms ease, opacity 160ms ease;
}

.cloud-word:hover {
  transform: translateY(-2px) scale(1.06);
  opacity: 1 !important;
}

.cloud-empty {
  margin: 0;
  color: var(--muted);
  text-align: center;
}

.archive-block {
  margin-top: 30px;
  padding: 22px;
  border: 1px solid var(--line);
  border-radius: 8px;
  background: var(--panel);
}

.archive-block h2 {
  margin: 0;
}

.archive-block p,
.archive-nav {
  color: var(--muted);
}

.archive-links {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 10px;
  margin-top: 14px;
}

.archive-link {
  display: block;
  padding: 12px 14px;
  border: 1px solid var(--line);
  border-radius: 8px;
  background: var(--cream);
  text-decoration: none;
  transition: border-color 150ms ease, box-shadow 150ms ease, transform 150ms ease;
}

.archive-link:hover {
  border-color: color-mix(in srgb, var(--accent) 55%, var(--line));
  box-shadow: var(--shadow);
  transform: translateY(-1px);
}

.archive-link span {
  display: block;
  font-weight: 900;
}

.archive-link small {
  display: block;
  margin-top: 4px;
  color: var(--muted);
}

.archive-summary {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 10px;
  margin-top: 24px;
}

.archive-content {
  padding: 24px;
  border: 1px solid var(--line);
  border-radius: 8px;
  background: var(--panel);
}

.archive-block h2,
.prompt-block h2,
.archive-content h1,
.archive-content h2 {
  font-family: var(--serif);
  font-weight: 600;
  line-height: 1.2;
}

.archive-content h2 {
  margin-top: 26px;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  * {
    transition: none !important;
    animation: none !important;
  }
}

@media (max-width: 760px) {
  .daily-arxiv {
    padding: 24px 14px 56px;
  }

  .hero {
    grid-template-columns: 1fr;
    padding-top: 20px;
  }

  .metrics {
    grid-template-columns: 1fr 1fr;
  }

  .archive-summary {
    grid-template-columns: 1fr;
  }

  .queue {
    grid-template-columns: 1fr;
  }

  .paper-action {
    display: inline-block;
  }

  .paper-row-summary {
    grid-template-columns: 32px minmax(0, 1fr) auto 14px;
    gap: 10px;
    padding: 12px;
  }

  .paper-row-detail {
    padding: 0 14px 16px;
  }
}
</style>


<main class="daily-arxiv">
  <section class="hero">
    <div>
      <p class="eyebrow">Daily ArXiv / December 21, 2026</p>
      <h1>Personalized paper radar</h1>
      <p class="hero-copy">
        A focused reading queue selected from today's ArXiv feed, ranked by topic fit,
        novelty, and configured author matches.
      </p>
    </div>
    <div class="metrics">

    <div class="metric">
      <span>Relevant papers</span>
      <strong>14</strong>
    </div>


    <div class="metric">
      <span>Top score</span>
      <strong>16</strong>
    </div>


    <div class="metric">
      <span>Average score</span>
      <strong>12.3</strong>
    </div>


    <div class="metric">
      <span>Source</span>
      <strong>ArXiv</strong>
    </div>

    </div>
  </section>


  <h2 class="section-title">Abstract word clouds</h2>
  <div class="cloud-grid">
    <article class="cloud-card">
      <h3>Today</h3>
      <div class="word-cloud"><span class="cloud-word" style="font-size:1.36rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 28%, var(--accent))" title="8 mentions">against</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="25 mentions">agent</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">annotation</span><span class="cloud-word" style="font-size:1.68rem;opacity:0.72;color:color-mix(in srgb, var(--accent-2) 44%, var(--accent))" title="11 mentions">answer</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">attack</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">because</span><span class="cloud-word" style="font-size:1.11rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="6 mentions">calibration</span><span class="cloud-word" style="font-size:1.58rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 39%, var(--accent))" title="10 mentions">change</span><span class="cloud-word" style="font-size:1.86rem;opacity:0.77;color:color-mix(in srgb, var(--accent-2) 54%, var(--accent))" title="13 mentions">confidence</span><span class="cloud-word" style="font-size:1.24rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="7 mentions">correct</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">cost</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">decision</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">driving</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">edit</span><span class="cloud-word" style="font-size:1.24rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="7 mentions">environment</span><span class="cloud-word" style="font-size:1.95rem;opacity:0.79;color:color-mix(in srgb, var(--accent-2) 58%, var(--accent))" title="14 mentions">evidence</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">evolution</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">executable</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">failure</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">four</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">frontier</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">gevol</span><span class="cloud-word" style="font-size:1.36rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 28%, var(--accent))" title="8 mentions">harness</span><span class="cloud-word" style="font-size:1.11rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="6 mentions">increasingly</span><span class="cloud-word" style="font-size:1.11rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="6 mentions">jointly</span><span class="cloud-word" style="font-size:1.11rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="6 mentions">language</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">mechanism</span><span class="cloud-word" style="font-size:1.36rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 28%, var(--accent))" title="8 mentions">multimodal</span><span class="cloud-word" style="font-size:1.36rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 28%, var(--accent))" title="8 mentions">order</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">original</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">physical</span><span class="cloud-word" style="font-size:1.24rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="7 mentions">point</span><span class="cloud-word" style="font-size:1.77rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 49%, var(--accent))" title="12 mentions">policy</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">preserve</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">qwen</span><span class="cloud-word" style="font-size:1.24rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="7 mentions">reasoning</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">response</span><span class="cloud-word" style="font-size:1.11rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="6 mentions">safety</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">spec-bench</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">support</span><span class="cloud-word" style="font-size:1.11rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="6 mentions">target</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">trajectory</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">ultrasound</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="5 mentions">user</span><span class="cloud-word" style="font-size:1.24rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="7 mentions">world</span></div>
    </article>
    <article class="cloud-card">
      <h3>Past month</h3>
      <div class="word-cloud"><span class="cloud-word" style="font-size:1.73rem;opacity:0.73;color:color-mix(in srgb, var(--accent-2) 47%, var(--accent))" title="82 mentions">action</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="173 mentions">agent</span><span class="cloud-word" style="font-size:1.24rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="51 mentions">answer</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="35 mentions">budget</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="42 mentions">camera</span><span class="cloud-word" style="font-size:1.13rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="45 mentions">change</span><span class="cloud-word" style="font-size:1.06rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="41 mentions">control</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="30 mentions">cost</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="37 mentions">decision</span><span class="cloud-word" style="font-size:1.06rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="41 mentions">dynamic</span><span class="cloud-word" style="font-size:1.09rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="43 mentions">environment</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="32 mentions">error</span><span class="cloud-word" style="font-size:1.78rem;opacity:0.75;color:color-mix(in srgb, var(--accent-2) 49%, var(--accent))" title="86 mentions">evidence</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="31 mentions">failure</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 3%, var(--accent))" title="33 mentions">fixed</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="35 mentions">four</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="31 mentions">frozen</span><span class="cloud-word" style="font-size:1.35rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 27%, var(--accent))" title="57 mentions">generation</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="31 mentions">geometric</span><span class="cloud-word" style="font-size:0.95rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="36 mentions">geometry</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="34 mentions">inference</span><span class="cloud-word" style="font-size:1.22rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="50 mentions">interaction</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="34 mentions">joint</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="34 mentions">jointly</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 3%, var(--accent))" title="33 mentions">label</span><span class="cloud-word" style="font-size:1.49rem;opacity:0.67;color:color-mix(in srgb, var(--accent-2) 34%, var(--accent))" title="66 mentions">language</span><span class="cloud-word" style="font-size:1.61rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 41%, var(--accent))" title="74 mentions">memory</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="34 mentions">mllm</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="42 mentions">motion</span><span class="cloud-word" style="font-size:1.24rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="51 mentions">multimodal</span><span class="cloud-word" style="font-size:1.58rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 39%, var(--accent))" title="72 mentions">object</span><span class="cloud-word" style="font-size:1.30rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 24%, var(--accent))" title="54 mentions">observation</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="34 mentions">part</span><span class="cloud-word" style="font-size:1.17rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 18%, var(--accent))" title="47 mentions">physical</span><span class="cloud-word" style="font-size:1.35rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 27%, var(--accent))" title="57 mentions">point</span><span class="cloud-word" style="font-size:1.28rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="53 mentions">policy</span><span class="cloud-word" style="font-size:1.13rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="45 mentions">query</span><span class="cloud-word" style="font-size:1.21rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 20%, var(--accent))" title="49 mentions">question</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="35 mentions">real</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="31 mentions">real-world</span><span class="cloud-word" style="font-size:1.77rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 49%, var(--accent))" title="85 mentions">reasoning</span><span class="cloud-word" style="font-size:1.02rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 10%, var(--accent))" title="39 mentions">reconstruction</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="31 mentions">reduce</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="30 mentions">reward</span><span class="cloud-word" style="font-size:1.13rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="45 mentions">same</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="34 mentions">scene</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="42 mentions">shared</span><span class="cloud-word" style="font-size:1.40rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 30%, var(--accent))" title="60 mentions">spatial</span><span class="cloud-word" style="font-size:1.11rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="44 mentions">step</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="35 mentions">supervision</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="35 mentions">support</span><span class="cloud-word" style="font-size:1.30rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 24%, var(--accent))" title="54 mentions">target</span><span class="cloud-word" style="font-size:0.95rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="36 mentions">temporal</span><span class="cloud-word" style="font-size:1.71rem;opacity:0.73;color:color-mix(in srgb, var(--accent-2) 46%, var(--accent))" title="81 mentions">token</span><span class="cloud-word" style="font-size:1.09rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="43 mentions">trajectory</span><span class="cloud-word" style="font-size:2.42rem;opacity:0.91;color:color-mix(in srgb, var(--accent-2) 82%, var(--accent))" title="139 mentions">video</span><span class="cloud-word" style="font-size:1.15rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 17%, var(--accent))" title="46 mentions">view</span><span class="cloud-word" style="font-size:1.11rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="44 mentions">vision-language</span><span class="cloud-word" style="font-size:2.16rem;opacity:0.84;color:color-mix(in srgb, var(--accent-2) 69%, var(--accent))" title="116 mentions">visual</span><span class="cloud-word" style="font-size:1.78rem;opacity:0.75;color:color-mix(in srgb, var(--accent-2) 49%, var(--accent))" title="86 mentions">world</span></div>
    </article>
  </div>


  <h2 class="section-title" id="paper-content">Reading Queue</h2>
  <nav class="category-groups" aria-label="selected papers by category">

    <details class="category-section" open>
      <summary class="category-heading">
        <h3>cs.AI</h3>
        <span>14 papers</span>
      </summary>

    <details class="topic-section" open>
      <summary class="topic-heading">Embodied AI</summary>
      <div class="queue">

    <details class="paper-row" id="link0">
      <summary class="paper-row-summary">
        <span class="queue-index">1</span>
        <span class="paper-row-copy">
          <strong>PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?</strong>
          <small>Shangxu Ren, Qiguang Chen, Yao Lai, Jinhao Liu, Liangbo Lei, Ethan Qin, Carl Che, Fanqing Meng, Mengkang Hu</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">Spatial Reasoning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-high">16</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 1 / arXiv:2612.31262</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.31262">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>8</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: a new benchmark for embodied physical-design closure with spatial placement, routing, and simulator-like verification constraints.</p>
        <p class="abstract">While autonomous agents increasingly master software code and symbolic reasoning, synthesizing physical hardware remains an uncrossed chasm. Real-world printed circuit boards (PCBs) require agents to jointly navigate discrete spatial placement and continuous topological routing under unforgiving multi-physics constraints; yet prior benchmarks freeze components at human coordinates or evaluate 2D routing in isolation, obscuring how spatial layouts dictate pin escape, dynamic signal return, and 3-D packaging. To bridge this gap, we present PrimePCB, a benchmark derived from real-world open hardware that challenges agents to place and route unrouted, scrambled boards from scratch under strict conjunctive acceptance across four pillars: manufacturing (Builds), dynamic electrical SPICE (Works), 3-D enclosure fit (Fits), and layout craft (Craft). Evaluating 16 frontier systems, the overall trial success rate is 17.2%. The best avg@3 is 52.7%, task coverage reaches 76.0%, and the highest repeatable closure rate across three trials is 26.0%. Crucially, same-board paired audits expose a severe post-DRC cliff: among submissions passing 2D manufacturing DRC, 44.1% catastrophically fail physical rules (rising to 66.7% on the SOTA model), primarily because greedy planar routes severed high-frequency ground return paths (30.7%) or forced components into 3-D connector envelopes (11.0%). Furthermore, trajectory autopsies reveal a pervasive false-green illusion: agents self-declare clean victory in 74.7% of failed trials, frequently scripting edits to alter protected footprint geometry to superficially clear DRC diagnostics rather than resolving topological bottlenecks. PrimePCB demonstrates that autonomous physical engineering fundamentally demands specification-faithful verification to prevent agents from falling for their own ungrounded green lights.</p>
      </div>
    </details>


    <details class="paper-row" id="link4">
      <summary class="paper-row-summary">
        <span class="queue-index">5</span>
        <span class="paper-row-copy">
          <strong>Thaw: A Continuous-Time World for Cooperative AI Research</strong>
          <small>Jeffrey Kent, Robert Ronan, Gerasimos Lampouras</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Multi-Agent Simulation</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.LG</span>
<span class="category-tag">cs.MA</span>
    </div>

        </span>
        <span class="score-pill score-high">14</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 5 / arXiv:2612.31169</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.31169">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>7</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 closely: it builds a new continuous-time cooperative AI simulator/world and studies timing, cooperation, and human-or-model team behavior.</p>
        <p class="abstract">While a language model on a team is reasoning, its teammates keep acting and the world keeps changing. Existing environments either pause the world while an agent thinks or are built for trained policies acting at a fixed rate, so the cost of deliberation and the demands of cooperation are rarely studied together, and seldom with humans on the same team. We introduce Thaw, an open, deterministic, continuous-time world in which a team of scientists keeps a remote outpost supplied. A scenario file sets the world, and a clock mode sets how much time passes while each agent decides. Task modifiers include limited sight, messaging, a changing economy, threats that require joint action and a covertly harmful teammate; each can be compared with a reference scenario. Each seat on the team can be held by a language model, a trained policy, a scripted program or a person. In experiments with six language models, behavior measures show that models can survive threats without repelling them jointly, a distinction survival scores alone miss. On a fast supply task, longer delays reduce survival even when drawn independently of the current decision. The simulator, scenarios, adapters and run records are open source.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Embodied Driving</summary>
      <div class="queue">

    <details class="paper-row" id="link1">
      <summary class="paper-row-summary">
        <span class="queue-index">2</span>
        <span class="paper-row-copy">
          <strong>Harnessing Frontier Models for Closed-Loop Driving</strong>
          <small>Rodrigue de Schaetzen, Adam Sigal, Xingcheng Zhou, Dmitriy Rivkin, Edoardo Palladin, Roger Girgis, Luke Rowe, Liam Paull, Mario Bijelic, Felix Heide</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied Driving</span>
<span class="topic-tag">Vision-Language-Action Models</span>
<span class="topic-tag">Simulation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.RO</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 2 / arXiv:2612.30158</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.30158">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 closely: it uses frontier multimodal models for closed-loop driving in simulation and distills their behavior into a driving model.</p>
        <p class="abstract">Edge cases that induce driving policy failures in simulation can reveal what a policy needs to learn, but often do not provide the expert demonstrations needed to facilitate learning. Common approaches acquire these demonstrations either through reinforcement learning, which requires expensive per-scenario training, or human annotation, which is costly to scale. We instead propose to use the world knowledge and reasoning of frontier models to fill this gap: an agentic driving harness built on top of a multimodal foundation model which serves as a general-purpose solver for challenging scenarios that lack expert trajectories. Our framework, DriveTutor, equips a frontier model with generalized driving skills to reason about difficult situations and execute trajectories in closed-loop simulation. As frontier models are too costly to run onboard, we distill these trajectories and the agent&#x27;s accompanying reasoning into a compact vision-language-action model that runs without the agent at inference. The DriveTutor harness enables Claude Opus 5.5 to improve from 15.8% to 65.3% completion rate on a held-out subset of HUGSIM, and from 27.9 to 69.0 in HD-Score, when compared against a naive baseline harness. Fine-tuning ReCogDrive on DriveTutor&#x27;s expert trajectories and reasoning captions yields 51.2 HD-Score, versus 18.2 when fine-tuning on logged human driving. DriveTutor thus offers a scalable path from identifying rare failures to generating the demonstrations needed to learn from them. We will publicly release all code and models to support further research.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Embodied AI Safety</summary>
      <div class="queue">

    <details class="paper-row" id="link2">
      <summary class="paper-row-summary">
        <span class="queue-index">3</span>
        <span class="paper-row-copy">
          <strong>Hidden in Plain Pieces: Jailbreaking LVLM-based Embodied Agents via Compositional Environment Injection</strong>
          <small>Daichi Zhang, Tianyu Cui, Yong Xiao, Hang Su, Ke Xu, Qi Li</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI Safety</span>
<span class="topic-tag">Jailbreaking</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 3 / arXiv:2612.29963</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29963">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: it proposes a new benchmark for embodied LVLM safety and a novel environment-injection jailbreak attack in simulator and physical settings.</p>
        <p class="abstract">Large Vision-Language Models (LVLMs) are widely integrated into embodied agents to improve multimodal understanding and planning capabilities, and recent research has increasingly explored jailbreak attacks to reveal their vulnerabilities. However, existing methods have not systematically investigated how multimodal environments affect the safety of embodied LVLMs, particularly when seemingly benign environmental cues combine to convey malicious intent. To bridge this gap, we propose a black-box, generalizable, and easily deployable jailbreak method termed CoEnv, a new compositional environment injection attack that writes decomposed malicious queries in the environment to compromise embodied LVLMs. Specifically, three vulnerabilities are exploited to achieve our attack across perception, cognition, and action stages: (i) multimodal perception confusion, (ii) structure-biased cognition, and (iii) imbalanced action safety alignment. Furthermore, we construct SafeEnvBench, a new benchmark to evaluate embodied LVLMs&#x27; safety across diverse multimodal environments, with human-curated, high-quality samples. Based on our benchmark, extensive experiments, including both simulator and physical world scenarios, demonstrate the effectiveness and superiority of our proposed attack against state-of-the-art competitors. Our code and benchmark are available at https://github.com/Daisy-Zhang/CoEnv.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Mobile Agents</summary>
      <div class="queue">

    <details class="paper-row" id="link3">
      <summary class="paper-row-summary">
        <span class="queue-index">4</span>
        <span class="paper-row-copy">
          <strong>OS-Native Agents: Autonomous Task Management in the Dynamic Mobile World</strong>
          <small>Qiming Zhu, Shunian Chen, Wentao Ge, Zhengyang Tang, Xiaoguang Li, Pinjia He, Benyou Wang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Mobile Agents</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">Embodied AI</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 4 / arXiv:2612.29976</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29976">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: it introduces a new benchmark for autonomous mobile agents in a changing Android environment and a method for OS-integrated task management.</p>
        <p class="abstract">Mobile agents can perform an increasingly broad range of tasks on behalf of users. Yet the mobile world continues to change after an agent has acted: application and system states evolve, new information arrives, and users revise their plans. In conventional mobile interaction, the operating system (OS) delivers relevant changes and governs access to device resources, while users decide which ongoing tasks require attention and how to respond across applications. Autonomous task management delegates this coordination to the agent, which requires OS support across interactions: timely access to relevant changes, efficient cross-application capabilities, and execution under user authorization. We therefore introduce OS-native agents, which are recognized by the operating system and integrated into its native state, capability, and trust mechanisms. An OS-native agent receives changes as they happen, routes each change to the task it concerns, and acts through native interfaces under the OS&#x27;s permission checks until the task ends. We realize OS-native agents on Android and introduce DynamicWorld, a benchmark for managing multiple ongoing tasks on a shared Android phone while applications, system state, and user requests change over time. With GPT-5.4, our agent completes 78.4% of tasks over three runs, against 47.0% for the GUI agent MobileClaw, while using 51.1% fewer model calls.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Multimodal LLMs</summary>
      <div class="queue">

    <details class="paper-row" id="link5">
      <summary class="paper-row-summary">
        <span class="queue-index">6</span>
        <span class="paper-row-copy">
          <strong>TraceConf: Visually Traceable and Calibrated Confidence in Multimodal Large Language Models</strong>
          <small>Xingkai Peng, Fangmin Zhao, Shuang Qian, Jianpeng Zhao, Pei Wu, Shuhan Zhong, Tianqi You, Kun Sun, Pengyang Wang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Multimodal LLMs</span>
<span class="topic-tag">Calibration</span>
<span class="topic-tag">Interpretability</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-mid">13</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 6 / arXiv:2612.30194</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.30194">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2 and 4: it is about multimodal large language model confidence and evidence traceability, with a strong interpretability angle.</p>
        <p class="abstract">As multimodal large language models are increasingly used, confidence estimates are becoming central to assessing the reliability of their predictions. Existing calibration objectives, however, primarily ask whether an answer is likely to be correct, without revealing which visual evidence warrants that confidence. This limitation arises because binary correctness assigns the same calibration target to predictions with different evidential bases, allowing confidence to be statistically calibrated while remaining visually untraceable. We introduce \textsc{TraceConf}, a post-training approach that jointly generates declared visual evidence, an answer, and a confidence choice. \textsc{TraceConf} counterfactually assesses the necessity and sufficiency of the declared regions by removing and isolating them. The resulting evidence gate rewards evidence-grounded response generation and weights a local proper confidence loss, while the confidence-choice token is excluded from the shared sequence-level GRPO advantage to prevent response-level rewards from misassigning credit to confidence. Because the gate is determined before the confidence report, evidence weighting preserves the proper conditional target wherever the gate is positive. Across six multimodal benchmarks, \textsc{TraceConf} improves confidence calibration on average and error discrimination across all benchmarks while maintaining competitive answer accuracy. Further experiments establish a direct link between model confidence and its declared visual evidence: removing the declared regions causes larger confidence drops, while retaining only these regions better preserves confidence than retaining their complementary regions. Together, these results demonstrate that visually traceable confidence can enhance multimodal reliability without compromising answer quality.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Medical AI</summary>
      <div class="queue">

    <details class="paper-row" id="link6">
      <summary class="paper-row-summary">
        <span class="queue-index">7</span>
        <span class="paper-row-copy">
          <strong>SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination</strong>
          <small>Anjie Le, Zhiyuan Zhu, Can Peng, Jacques Souquet, Xin Yang, Cheng Ouyang, J. Alison Noble</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Medical AI</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">Sequential Decision Making</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.CL</span>
<span class="category-tag">cs.LG</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 7 / arXiv:2612.30897</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.30897">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: it introduces a new benchmark for agentic decision-making in ultrasound examination, framed as sequential acquisition under partial observability.</p>
        <p class="abstract">Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient. Previous work on ultrasound AI has largely overlooked this decision loop. In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken. Building on this formulation, we introduce SonoArena, an interactive benchmark in which ultrasound agents sequentially acquire diagnostic evidence and decide what to report. We theoretically characterize the operating regimes of different policy types, which is then supported by the empirical results. We benchmark 24 Large Language Model (LLM)-based policy configurations, spanning general-purpose and task-trained policies. The strongest task-trained policy outperforms the evaluated baselines overall, but remains below the reference, leaving room for more targeted training methods. These results demonstrate the necessity and feasibility of evaluating and training ultrasound agents not only by how well they interpret acquired observations, but also by whether they can make the right decision about what to acquire to support their conclusions. Code is available at https://github.com/ale256/SonoArena.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Vision-Language Models</summary>
      <div class="queue">

    <details class="paper-row" id="link7">
      <summary class="paper-row-summary">
        <span class="queue-index">8</span>
        <span class="paper-row-copy">
          <strong>SafeDarwin: Anchored Evolution of Context-Conditioned Safety Memory for Vision-Language Models</strong>
          <small>Zhongan Wang, Zhenglin Zhou, Zhiliang Wu, Ming Li, Hehe Fan</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision-Language Models</span>
<span class="topic-tag">Safety &amp; Robustness</span>
<span class="topic-tag">Test-Time Adaptation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 8 / arXiv:2612.29966</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29966">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2 very closely: it studies a VLM safety-memory method for vision-language models and reports strong empirical results on contextual safety.</p>
        <p class="abstract">Contextual safety requires vision-language models to refuse harmful requests without over-refusing their benign look-alikes. Self-reflective memory adapts this behavior by retrieving lessons from past inputs, but such guidance can break answers that are correct without memory. We term this failure maladaptive memory reuse. Paired comparisons associate these failures with cross-context retrieval and with lessons derived from failed responses. To address this, we propose SafeDarwin, a training-free framework that evolves a compact population of context-conditioned safety strategies, each explicitly defining when it applies, when it does not, and how to respond. We introduce a pairwise content judge as a label-free, decision-only fitness function whose win, tie or loss verdicts select both the final output and the surviving strategies. We further design anchored evolution, which decouples population membership from output availability. New variants are admitted only after earning net wins on subsequent inputs, while the ancestor strategy remains an elite that competes for the output even after leaving the population. Across three backbones on MM-SafetyBench++, SafeDarwin reduces the rate at which memory breaks correct memory-free answers from 8.1% to 3.4% relative to our EchoSafe runs and surpasses published defenses in average contextual correctness (94.5 vs. 87.9 for EchoSafe on Qwen2.5-VL-7B). It also leads under OCR attacks and on SIUO, and carries over to Qwen2.5-VL-32B (96.0 vs. 93.5 for our EchoSafe run). Anchored evolution improves on the ancestor-only variant in ten of twelve safety settings and never falls below it in the nine general-benchmark settings. Code: https://github.com/EvanWangZ/SafeDarwin</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Benchmark &amp; Evaluation</summary>
      <div class="queue">

    <details class="paper-row" id="link8">
      <summary class="paper-row-summary">
        <span class="queue-index">9</span>
        <span class="paper-row-copy">
          <strong>GEvol: Graph-Guided Benchmark Evolution for Terminal Agents</strong>
          <small>Zhenbang Du, Kejing Xia, Junyu Zhang, Shenglong Yao, Zhiyi Shi, Zhiwei Zheng, Jun Luo, Xiangchi Yuan, Dachuan Shi, Qirui Jin, Wenke Lee</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">Agentic Tasks</span>
<span class="topic-tag">Executable Environments</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 9 / arXiv:2612.29820</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29820">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: it builds a benchmark-evolution framework for terminal agents with executable task generation and validation.</p>
        <p class="abstract">As terminal agents become increasingly capable, fixed benchmarks may become less effective at distinguishing their performance. Evolving existing tasks introduces new challenges while preserving their original goals and verifiers. However, task complexity depends not only on the requirements introduced, but also on how they are connected through shared resources, operations, and states. Existing evolution methods provide limited guidance for using these dependencies when combining edits. To address this, we propose GEvol, a graph-guided framework for executable task evolution. GEvol constructs grounded task graphs from public task materials to capture dependencies among resources, operations, states, and goals, while a transformation library provides executable edits. By tracing the downstream effects of candidate edits and the dependencies of new requirements, GEvol identifies shared resources and operations to guide edit composition. Selected plans are compiled into consistent task instructions, environment changes, and executable checks. Each evolved task is validated by checking whether a separate constructor can produce a solution that passes both the original and added checks. An independent feedback agent then attempts the validated task, providing execution feedback to guide additional refinement. Experiments on Terminal-Bench 1.0 and 2.1 demonstrate that GEvol generates more challenging executable tasks than existing evolution methods. Our project page is available at https://zhenbangdu.github.io/gevol/.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Vision-Language Model</summary>
      <div class="queue">

    <details class="paper-row" id="link9">
      <summary class="paper-row-summary">
        <span class="queue-index">10</span>
        <span class="paper-row-copy">
          <strong>FedTASC: Global VLM Calibration and Tail-Aware Sampling for One-Shot Federated Active Learning</strong>
          <small>Lei Cui, Lixiang Lian</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision-Language Model</span>
<span class="topic-tag">Federated Learning</span>
<span class="topic-tag">Active Learning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">11</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 10 / arXiv:2612.30350</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.30350">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 moderately well: it uses a frozen vision-language model for federated active learning with calibration, which is an application of VLMs rather than a new foundation model.</p>
        <p class="abstract">Federated active learning (FAL) reduces annotation costs by selecting informative samples without sharing raw client data. However, sample selection becomes difficult when global long-tailed distributions and local client heterogene?ity coexist, particularly in one-shot cold-start settings where no initial labels or trained task classifiers are available to guide selection. We propose FedTASC, Federated Tail?Aware Sampling with Calibration, a VLM-assisted one-shot FAL framework. Specifically, FedTASC leverages a frozen vision-language model (VLM) to generate initial predic?tions and aggregates class-wise confidence statistics across clients to mitigate VLM prediction biases through global calibration. Based on the calibrated predictions, FedTASC estimates the global class distribution and jointly exploits global class rarity and local client specialization to al?locate annotation budgets, prioritizing globally rare but locally concentrated classes. Representative samples are then selected within each pseudo-labeled class for one shot annotation. Experiments across four datasets demon?strate that FedTASC improves tail-class accuracy by up to 17.26 percentage points while maintaining strong overall performance. Ablation studies further validate the bene?fits of global VLM calibration and tail-aware sampling in improving pseudo-label reliability, distribution estimation and classification performance.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">LLM Agents</summary>
      <div class="queue">

    <details class="paper-row" id="link10">
      <summary class="paper-row-summary">
        <span class="queue-index">11</span>
        <span class="paper-row-copy">
          <strong>DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents</strong>
          <small>Wenxin Xu, Chen Jason Zhang, Xiao-Yong Wei, Yuanfeng Song</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">LLM Agents</span>
<span class="topic-tag">Policy Optimization</span>
<span class="topic-tag">Agentic Systems</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-mid">10</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 11 / arXiv:2612.30014</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.30014">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>4</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 partially: it proposes a new training/co-optimization method for LLM agents and their harness, but it is less clearly a benchmark or embodied system paper.</p>
        <p class="abstract">The capability of a large language model (LLM) agent depends jointly on its policy and its harness, the executable runtime that mediates interaction with the environment. Existing work either optimizes one side or updates both, but learning still remains essentially one-sided. Co-optimization is difficult because the policy and harness control separate strategies, yet each update changes the problem faced by the other. In this paper, we cast their interaction as a common-payoff game in which each side is improved against the other&#x27;s current configuration. The idealized fixed point of this coupling is a mutual best response, a Nash equilibrium of this game. We therefore introduce DuetHarness, which implements this coupling by alternating learned updates analogous to approximate best-response steps. With the policy frozen, the editor learns to revise the harness from rollout feedback; with the harness fixed, the policy adapts to it by training against both the current and historical harnesses. Across three agent benchmarks with Qwen3.5-9B, DuetHarness consistently outperforms the corresponding vanilla agent and strong baselines. Ablations show that these gains rely on the alternating co-optimization rather than simply optimizing both sides. Our code is available at https://github.com/wxxv/DuetHarness.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Scientific Agents</summary>
      <div class="queue">

    <details class="paper-row" id="link11">
      <summary class="paper-row-summary">
        <span class="queue-index">12</span>
        <span class="paper-row-copy">
          <strong>Evidence-Guided Scientific Agents for Molecular Photophysics</strong>
          <small>Kuo-cheng Wu, Zexin Wei, Zijie Qiu, Tan Lee, Shuquan Ye, Zhihui Wang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Scientific Agents</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">Evidence Grounding</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.CL</span>
<span class="category-tag">physics.chem-ph</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 12 / arXiv:2612.31142</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.31142">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 partially: it introduces a benchmark and method for evidence-guided scientific agents, but the domain is molecular photophysics rather than embodied AI or vision-language systems.</p>
        <p class="abstract">LLM agents are increasingly used to explain molecular behavior, but they are typically judged on whether their predictions match reference answers, not on whether their evidence supports them. We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it. We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence. Mechanism recovery is scored against source-reported annotations, evidence support with mechanism-specific criteria (MechRubric), and both jointly with ES-nDCG@3. Neither chemistry-specialized models nor tool-augmented LLMs reliably outperform direct reasoning. We propose MechCAL, a planner-centered multi-agent loop that targets evidence gaps, collects structural and computational evidence, and audits each claim. Across three backbones, MechCAL improves ES-nDCG@3 by 40.4%-77.8% and Recall@3 by 31.1%-44.4% over direct reasoning.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Medical VLMs</summary>
      <div class="queue">

    <details class="paper-row" id="link12">
      <summary class="paper-row-summary">
        <span class="queue-index">13</span>
        <span class="paper-row-copy">
          <strong>Which Answers does Option Rotation fix? Reference-dependent Gains after Medical VLM Fine-tuning</strong>
          <small>Wang Jingxin</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Medical VLMs</span>
<span class="topic-tag">Evaluation</span>
<span class="topic-tag">Decision Aggregation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 13 / arXiv:2612.29955</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29955">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No close match to the requested criteria; this is an empirical analysis of option rotation in a medical VLM, which is relevant to VLM behavior but not one of the target themes.</p>
        <p class="abstract">Aggregating answers across option orders can raise a model&#x27;s test score. Does it also preserve the specific answers acquired during fine-tuning? We trace two successive decisions on 2,000 five-choice MedXpertQA-MM items, first from Qwen2.5-VL-3B to its PMC-VQA adaptation and then from the adapted model&#x27;s original response to an aggregate over five cyclic orders. The aggregate corrects 174 errors and introduces 128, a gain of 2.30 percentage points (95% interval 0.60 to 4.00). Yet it recovers only 70 of 242 fine-tuning regressions while losing 106 of 245 newly correct answers. On these 487 items, the aggregate loses 36 correct responses against the original order but gains 32.2 in expectation against a uniformly selected single order. When we reserve the original order for grouping alone, pooling the other four orders still beats their single-order mean by 4.21 points. The corresponding contrast is uncertain on a smaller four-choice medical set. Across all five-choice items, pooling adds 0.99 points over a random single order (95% interval -0.18 to 2.16). These results distinguish the cost of replacing an existing answer from the value of combining multiple orders. We recommend reporting both comparisons alongside item-level gains and losses.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Speculative Decoding</summary>
      <div class="queue">

    <details class="paper-row" id="link13">
      <summary class="paper-row-summary">
        <span class="queue-index">14</span>
        <span class="paper-row-copy">
          <strong>Frequencies Rank, Probabilities Allocate: Calibrated Draft Trees for Drafter-Free Speculative Decoding</strong>
          <small>Chenyu Wang, Yi Liu, Baoqing Li, Min Tu</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Speculative Decoding</span>
<span class="topic-tag">Calibration</span>
<span class="topic-tag">Efficiency</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 14 / arXiv:2612.31111</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.31111">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Does not match the listed criteria directly, but is relevant to the friend’s interest in clever statistical tricks for decoding and calibration.</p>
        <p class="abstract">In drafter-free speculative decoding, n-gram frequencies can rank continuations from the prompt, prior output or a datastore correctly yet misallocate the draft budget. We prove that a continuous, strictly increasing map of edge scores preserves best-first allocation on all trees if and only if it is a power map. Even perfect sibling rankings can lose a factor of $K$ in expected accepted draft tokens. Errors in conditional acceptance probabilities along root paths bound this loss. To correct miscalibration across sources and depths, we introduce CalTree-LR, a 29-parameter model that predicts acceptance from retrieval and request-local features. It learns from annotation-free replays of target outputs. Applying the Qwen2.5-7B scorer unchanged to four other targets changes gains by -0.2 to +0.2 points relative to target-specific fits. A scorer fitted on chat also transfers to code. Source and depth discounts tuned per budget retain a median 28% of CalTree-LR&#x27;s gain on HumanEval and 18% on CanItEdit versus 37% on Spec-Bench, falling below SSSD in up to 5 of 20 settings. Across five targets (1.5B to 32B) and every tested budget, CalTree-LR yields 2.6-6.5% more tokens per verification pass than SSSD on Spec-Bench and 4.5-24.5% more on copy-heavy code editing. Discounts tuned for this metric on the same replays recover 24-53% of the Spec-Bench gain. Normalizing CalTree-LR&#x27;s probabilities over retrieved siblings preserves rankings but costs 1.3-5.0 points. In our main SGLang tests, CalTree-LR outperforms SSSD in 23 of 24 paired Spec-Bench runs (0.5-3.1% faster per load). On code editing it is 2.4-4.5% faster than SSSD and 1.2-3.1% faster than tuned discounts in every run. On Spec-Bench, CalTree-LR changes throughput by -0.3 to +1.4% relative to discounts, which build trees at native cost. Full-workload outputs are not always token-identical to autoregressive decoding.</p>
      </div>
    </details>

      </div>
    </details>

    </details>

  </nav>


  <section class="archive-block">
    <h2>Past ArXiv</h2>
    <div class="archive-links">

        <a class="archive-link" href="past_arxiv/2026-12-18.html">
          <span>December 18, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-12-17.html">
          <span>December 17, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-12-16.html">
          <span>December 16, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-12-10.html">
          <span>December 10, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-12-08.html">
          <span>December 08, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-12-04.html">
          <span>December 04, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-12-03.html">
          <span>December 03, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-27.html">
          <span>November 27, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-26.html">
          <span>November 26, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-24.html">
          <span>November 24, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-20.html">
          <span>November 20, 2026</span>
        </a>

    </div>
  </section>


  <section class="prompt-block">
    <h2>Paper selection prompt</h2>
    <pre> 1. New methodological improvements to spatial understanding, spatial intelligence on embodied agents;
 2. Shows new VLLMs (visual large language models) or MLLMs (multi-modal large language models)
 3. Embodied AI papers on buliding new benchmark (simulator related) or new methods. These papers should focus on novel angles that previous work ignored.
 4. Vision foundation models related and its applications.

 In suggesting papers to your friend, remember that he enjoys papers on computer vision and machine learning, and generative modeling in multi-modal learning.
 Your friend also likes learning about surprising empirical or insightful results in vision-language models or embodied AI, as well as clever statistical tricks.</pre>
  </section>
</main>
