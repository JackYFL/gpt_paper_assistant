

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
      <p class="eyebrow">Daily ArXiv / December 03, 2026</p>
      <h1>Personalized paper radar</h1>
      <p class="hero-copy">
        A focused reading queue selected from today's ArXiv feed, ranked by topic fit,
        novelty, and configured author matches.
      </p>
    </div>
    <div class="metrics">

    <div class="metric">
      <span>Relevant papers</span>
      <strong>23</strong>
    </div>


    <div class="metric">
      <span>Top score</span>
      <strong>17</strong>
    </div>


    <div class="metric">
      <span>Average score</span>
      <strong>11.4</strong>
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
      <div class="word-cloud"><span class="cloud-word" style="font-size:1.23rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="9 mentions">appearance</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="7 mentions">change</span><span class="cloud-word" style="font-size:1.87rem;opacity:0.77;color:color-mix(in srgb, var(--accent-2) 54%, var(--accent))" title="15 mentions">chart</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="7 mentions">complete</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="6 mentions">control</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="9 mentions">evidence</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">fine-tuning</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">frame</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="7 mentions">fusion</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">gaussian</span><span class="cloud-word" style="font-size:1.46rem;opacity:0.66;color:color-mix(in srgb, var(--accent-2) 33%, var(--accent))" title="11 mentions">generation</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="7 mentions">geometric</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="9 mentions">geometry</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">interaction</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="6 mentions">language</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="7 mentions">mllm</span><span class="cloud-word" style="font-size:1.34rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 27%, var(--accent))" title="10 mentions">motion</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="6 mentions">multimodal</span><span class="cloud-word" style="font-size:1.87rem;opacity:0.77;color:color-mix(in srgb, var(--accent-2) 54%, var(--accent))" title="15 mentions">physical</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="7 mentions">plant</span><span class="cloud-word" style="font-size:1.34rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 27%, var(--accent))" title="10 mentions">point</span><span class="cloud-word" style="font-size:2.14rem;opacity:0.84;color:color-mix(in srgb, var(--accent-2) 68%, var(--accent))" title="18 mentions">query</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="9 mentions">real</span><span class="cloud-word" style="font-size:1.57rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 38%, var(--accent))" title="12 mentions">reasoning</span><span class="cloud-word" style="font-size:1.77rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 49%, var(--accent))" title="14 mentions">reconstruction</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">reference</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="6 mentions">rendered</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="6 mentions">rendering</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">same</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">scene</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="7 mentions">semantic</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">source</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="6 mentions">space</span><span class="cloud-word" style="font-size:1.34rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 27%, var(--accent))" title="10 mentions">standard</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">structure</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">supervision</span><span class="cloud-word" style="font-size:1.67rem;opacity:0.72;color:color-mix(in srgb, var(--accent-2) 44%, var(--accent))" title="13 mentions">teacher</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="9 mentions">temporal</span><span class="cloud-word" style="font-size:1.87rem;opacity:0.77;color:color-mix(in srgb, var(--accent-2) 54%, var(--accent))" title="15 mentions">token</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="7 mentions">trait</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="8 mentions">trajectory</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="6 mentions">understanding</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="26 mentions">video</span><span class="cloud-word" style="font-size:1.57rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 38%, var(--accent))" title="12 mentions">view</span><span class="cloud-word" style="font-size:1.77rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 49%, var(--accent))" title="14 mentions">visual</span></div>
    </article>
    <article class="cloud-card">
      <h3>Past month</h3>
      <div class="word-cloud"><span class="cloud-word" style="font-size:1.76rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 48%, var(--accent))" title="86 mentions">action</span><span class="cloud-word" style="font-size:2.42rem;opacity:0.91;color:color-mix(in srgb, var(--accent-2) 82%, var(--accent))" title="138 mentions">agent</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="34 mentions">answer</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="37 mentions">attention</span><span class="cloud-word" style="font-size:1.37rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 28%, var(--accent))" title="61 mentions">camera</span><span class="cloud-word" style="font-size:1.13rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="48 mentions">change</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="46 mentions">control</span><span class="cloud-word" style="font-size:1.13rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="48 mentions">dynamic</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="43 mentions">environment</span><span class="cloud-word" style="font-size:1.45rem;opacity:0.66;color:color-mix(in srgb, var(--accent-2) 32%, var(--accent))" title="66 mentions">evidence</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="40 mentions">execution</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="33 mentions">fine-tuning</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="34 mentions">fixed</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="38 mentions">foundation</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="37 mentions">four</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="34 mentions">future</span><span class="cloud-word" style="font-size:1.73rem;opacity:0.73;color:color-mix(in srgb, var(--accent-2) 47%, var(--accent))" title="84 mentions">generation</span><span class="cloud-word" style="font-size:1.02rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 10%, var(--accent))" title="42 mentions">geometry</span><span class="cloud-word" style="font-size:1.06rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="44 mentions">inference</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="38 mentions">interaction</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 3%, var(--accent))" title="36 mentions">knowledge</span><span class="cloud-word" style="font-size:1.37rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 28%, var(--accent))" title="61 mentions">language</span><span class="cloud-word" style="font-size:1.26rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="55 mentions">latent</span><span class="cloud-word" style="font-size:1.44rem;opacity:0.66;color:color-mix(in srgb, var(--accent-2) 32%, var(--accent))" title="65 mentions">memory</span><span class="cloud-word" style="font-size:1.34rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 26%, var(--accent))" title="59 mentions">motion</span><span class="cloud-word" style="font-size:1.25rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="54 mentions">multimodal</span><span class="cloud-word" style="font-size:1.77rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 49%, var(--accent))" title="87 mentions">object</span><span class="cloud-word" style="font-size:1.35rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 27%, var(--accent))" title="60 mentions">observation</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="33 mentions">pair</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 3%, var(--accent))" title="36 mentions">part</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="35 mentions">perception</span><span class="cloud-word" style="font-size:1.28rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 24%, var(--accent))" title="56 mentions">physical</span><span class="cloud-word" style="font-size:1.26rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="55 mentions">point</span><span class="cloud-word" style="font-size:1.35rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 27%, var(--accent))" title="60 mentions">policy</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 3%, var(--accent))" title="36 mentions">prompt</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="38 mentions">query</span><span class="cloud-word" style="font-size:1.26rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="55 mentions">question</span><span class="cloud-word" style="font-size:1.06rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="44 mentions">real</span><span class="cloud-word" style="font-size:1.94rem;opacity:0.79;color:color-mix(in srgb, var(--accent-2) 57%, var(--accent))" title="99 mentions">reasoning</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="53 mentions">reconstruction</span><span class="cloud-word" style="font-size:1.06rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="44 mentions">reference</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="46 mentions">same</span><span class="cloud-word" style="font-size:1.47rem;opacity:0.67;color:color-mix(in srgb, var(--accent-2) 33%, var(--accent))" title="67 mentions">scene</span><span class="cloud-word" style="font-size:1.74rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 47%, var(--accent))" title="85 mentions">semantic</span><span class="cloud-word" style="font-size:0.95rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="39 mentions">shared</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="38 mentions">skill</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="35 mentions">space</span><span class="cloud-word" style="font-size:1.58rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 39%, var(--accent))" title="74 mentions">spatial</span><span class="cloud-word" style="font-size:1.12rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="47 mentions">step</span><span class="cloud-word" style="font-size:1.12rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="47 mentions">structure</span><span class="cloud-word" style="font-size:1.15rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 17%, var(--accent))" title="49 mentions">supervision</span><span class="cloud-word" style="font-size:1.21rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 20%, var(--accent))" title="52 mentions">support</span><span class="cloud-word" style="font-size:1.17rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 18%, var(--accent))" title="50 mentions">target</span><span class="cloud-word" style="font-size:1.13rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="48 mentions">token</span><span class="cloud-word" style="font-size:1.15rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 17%, var(--accent))" title="49 mentions">trajectory</span><span class="cloud-word" style="font-size:2.44rem;opacity:0.92;color:color-mix(in srgb, var(--accent-2) 83%, var(--accent))" title="140 mentions">video</span><span class="cloud-word" style="font-size:1.28rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 24%, var(--accent))" title="56 mentions">view</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="45 mentions">vision-language</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="171 mentions">visual</span><span class="cloud-word" style="font-size:1.28rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 24%, var(--accent))" title="56 mentions">world</span></div>
    </article>
  </div>


  <h2 class="section-title" id="paper-content">Reading Queue</h2>
  <nav class="category-groups" aria-label="selected papers by category">

    <details class="category-section" open>
      <summary class="category-heading">
        <h3>cs.CV</h3>
        <span>23 papers</span>
      </summary>

    <details class="topic-section" open>
      <summary class="topic-heading">Embodied AI</summary>
      <div class="queue">

    <details class="paper-row" id="link0">
      <summary class="paper-row-summary">
        <span class="queue-index">1</span>
        <span class="paper-row-copy">
          <strong>Measuring Agentic Physical Reasoning</strong>
          <small>Heekyung Lee, Zirui Wang, Fiona Ryan, David M. Chan, Trevor Darrell, Yutong Bai</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Simulator Benchmark</span>
<span class="topic-tag">Physical Reasoning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.RO</span>
    </div>

        </span>
        <span class="score-pill score-high">17</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 1 / arXiv:2612.03204</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03204">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>9</strong></span>
          <span>Novelty <strong>8</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: a simulator-grounded embodied AI benchmark for agentic physical reasoning, focusing on the gap between perception and action.</p>
        <p class="abstract">Recent vision-language models (VLMs) are emerging both as high-level planners and low-level executors for robotics. Prior work has tackled benchmarking physical perception and end-to-end manipulation, but neither captures how physical perception translates into action. We introduce APRO, a unified simulator-grounded evaluation suite that evaluates agentic physical reasoning through three regimes: (1) Inferring physical properties, (2) Predicting from experience, and (3) Adapting through active physical interactions. APRO contains 480 items across 11 tasks in controlled simulators, designed to reflect agentic physical reasoning. Evaluations on 4 proprietary and 2 open-weight VLMs reveal that models benefit from physical evidence in prediction, but they struggle to generate actions to acquire it.</p>
      </div>
    </details>


    <details class="paper-row" id="link5">
      <summary class="paper-row-summary">
        <span class="queue-index">6</span>
        <span class="paper-row-copy">
          <strong>Rover: Interaction-Preserving Video Reshooting</strong>
          <small>Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Video Generation</span>
<span class="topic-tag">Manipulation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 6 / arXiv:2612.04354</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.04354">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: embodied/video reshooting for object interactions in simulator-like manipulation settings, with a novel focus on preserving contact and non-rigid dynamics.</p>
        <p class="abstract">Extending video reshooting from general scenes to object interactions requires preserving contact, motion, and object state across viewpoints. However, existing synchronized multi-view datasets offer limited coverage of interaction dynamics under diverse camera trajectories. We present Rover for interaction-preserving video reshooting. Our approach distills interaction and dynamics priors from a pretrained video generator through ObjAlive, a collection of 13.5K filtered videos produced via image-to-video generation. The collection covers contact-rich manipulation, fluid motion, deformation, topology changes, articulation, and appearance changes. We combine it with synchronized multi-view and real single-view videos to fine-tune a video diffusion model conditioned on source videos and target-view warps. Blinded four-way human evaluation favors Rover, which receives 71.6% and 63.6% of interaction-fidelity votes on held-out human-object interaction and robotic manipulation videos, respectively. Among the compared methods, Rover also achieves the best source-output consistency (MEt3R) in both domains and the best hand-pose consistency (PA-MPJPE) on human-object videos. These results indicate generalization to robotic manipulation without robot-specific fine-tuning. A controlled, step-matched ablation demonstrates the benefit of ObjAlive for preserving contact and non-rigid dynamics.</p>
      </div>
    </details>


    <details class="paper-row" id="link12">
      <summary class="paper-row-summary">
        <span class="queue-index">13</span>
        <span class="paper-row-copy">
          <strong>Adaptive Query-Conditional Fusion for Egocentric Natural Language Query Grounding</strong>
          <small>Enmin Zhong, Carlos R. del-Blanco, Fernando Jaureguizar, Narciso Garc\&#x27;ia</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Egocentric Video</span>
<span class="topic-tag">Query Grounding</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">10</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 13 / arXiv:2612.03792</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03792">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 closely: embodied AI on egocentric NLQ grounding, with a new query-conditional fusion method and a novel auxiliary modality (hand trajectory) for manipulation-centric queries.</p>
        <p class="abstract">Egocentric Natural Language Query (NLQ) grounding aims to localize, within a long first-person video, the temporal interval that answers a free-form text query. Not all queries rely on the same visual evidence: a manipulation query is answered by hand kinematics, a social query by appearance, and a localization query by scene context. Existing systems, however, fuse auxiliary modalities uniformly across all query types and ignore the semantic structure that the queries themselves encode. We argue that fusion should instead be conditioned on the query, so that each evidence source contributes only when it is relevant. Building on this principle, we introduce hand trajectory as an auxiliary modality that complements video and text for NLQ grounding, particularly informative for manipulation-centric queries, and a Query-Conditional Fusion module that weights it according to query content. On Ego4D NLQ, our method attains the best overall performance and improves or matches uniform-fusion methods across all query categories.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Vision-Language Reasoning</summary>
      <div class="queue">

    <details class="paper-row" id="link1">
      <summary class="paper-row-summary">
        <span class="queue-index">2</span>
        <span class="paper-row-copy">
          <strong>MEANDER: Diagnosing and Bridging the Motion-Geometry Gap in Vision-Language Models</strong>
          <small>Raphi Kang, Junhwa Hur, Maks Ovsjanikov, Pietro Perona, Deqing Sun, Leonidas Guibas, Ming-Hsuan Yang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision-Language Reasoning</span>
<span class="topic-tag">Spatial/3D Understanding</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-high">16</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 2 / arXiv:2612.02737</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.02737">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>8</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1 very closely: it diagnoses and improves motion-geometry reasoning in VLMs across ego/exo and viewpoint shifts, which is a spatial understanding problem.</p>
        <p class="abstract">Can vision-language models (VLMs) reason about 3D motion trajectories across viewpoints, or do they mainly rely on 2D image-plane cues and appearance shortcuts? To investigate this motion-geometry gap, we introduce MEANDER (Motion Equivalence under Appearance, Novel-view, Domain, Ego/exo, and Rendering shifts), a scalable pipeline rendering human trajectories from synchronized third-person, egocentric, and moving cameras across distinct environments. We construct MEANDER-bench (12K QA pairs across synthetic videos and real Ego-Exo4D videos) and MEANDER-data (120K labeled videos). Evaluating 19 open-source and proprietary VLMs reveals a stark divide: frontier models handle appearance shifts (&gt;97% accuracy) yet drop sharply under camera and ego-exo viewpoint changes, while open models (4B-30B) fall to or below chance, and all models favor screen-space over egocentric descriptions. To bridge this motion-geometry understanding gap, we propose MapMaker, a modular front-end combining geometric vision tools and two lightweight probes to reconstruct ground-plane, image-plane, or camera ego-motion as structured text maps. Plugged zero-shot into nine frozen VLMs, MapMaker significantly improves average accuracy by 6.8p on MEANDER and 5.8p across six external motion, navigation, and driving benchmarks. LoRA finetuning further raises MEANDER accuracy by 6.8-12.7 points over zero-shot maps. Code and data will be shared upon release.</p>
      </div>
    </details>


    <details class="paper-row" id="link10">
      <summary class="paper-row-summary">
        <span class="queue-index">11</span>
        <span class="paper-row-copy">
          <strong>MultiChartNet: Task-Aware Data Generation for Multi-Panel Chart Understanding</strong>
          <small>Pengyuan Li, Alexander Skula, Isaac Sanchez, Dhiraj Joshi, Jovana Kondic, Aude Oliva, Rogerio Feris</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision-Language Reasoning</span>
<span class="topic-tag">Chart Understanding</span>
<span class="topic-tag">Dataset &amp; Benchmark</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-mid">11</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 11 / arXiv:2612.02690</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.02690">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 closely: it is a vision-language dataset/application paper for multi-panel chart understanding, with large-scale supervision for VLMs on chart reasoning tasks.</p>
        <p class="abstract">Understanding multi-panel charts requires vision-language models (VLMs) to integrate information across related views and perform complex reasoning beyond individual chart interpretation. However, large-scale, grounded supervision aligned with cross-panel reasoning tasks remains limited. We introduce MultiChartNet, a large-scale dataset for multi-panel chart understanding, constructed from real-world tables through task-aware semantic view planning. Rather than generating charts independently, our planner selects and organizes source-table information into complementary views according to learning objectives. These views are rendered into coordinated multi-panel charts using executable plotting code, while inter-view semantic relationships and rationales guide QA generation, and source-cell references enable answer computation and verification. This framework supports scalable, verifiable supervision across five task families: reconstruction, summarization, comparison, compositional reasoning, and verification. MultiChartNet contains 2.4 million training examples derived from 292,341 real-world tables, with automated checks for numerical consistency and visual quality. Experiments across three VLM families demonstrate that both task-specific and joint training improve chart understanding, particularly cross-panel compositional reasoning. Compact models trained on MultiChartNet outperform substantially larger open-weight models on our test set and show promising transfer to public chart benchmarks. The dataset will be publicly available to the research community at: https://huggingface.co/datasets/ibm-granite/ChartNet/viewer/multichart.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">World Models</summary>
      <div class="queue">

    <details class="paper-row" id="link2">
      <summary class="paper-row-summary">
        <span class="queue-index">3</span>
        <span class="paper-row-copy">
          <strong>JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback</strong>
          <small>Qingchen Xie, Shengwen Zheng, Fan Yang, Yufei Guo</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">World Models</span>
<span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Physical Reasoning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 3 / arXiv:2612.04116</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.04116">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1 closely: it learns latent world models for physical reasoning and control using outcome-aware feedback, which is directly about embodied predictive modeling.</p>
        <p class="abstract">Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control. However, conventional future representation matching relies on largely uniform supervision: pointwise regression treats patches, timesteps, and feature dimensions indiscriminately, diluting learning signals across task-irrelevant variations while underemphasizing the physical interactions and task-relevant dynamics that determine embodied outcomes. We term this limitation the uniform supervision problem. To address it, we introduce JudgeJEPA, a framework that enables latent world models to learn from semantic judgments of their own predictions. A conditional flow-matching decoder generates diverse trajectory hypotheses from JEPA-predicted representations, which are rendered into interpretable visual outcomes for a multimodal large language model to assess their physical plausibility and task relevance. To transform these evaluative, potentially miscalibrated judgments into effective supervision while exploiting the informative contrasts offered by unsuccessful hypotheses, we further propose JudgeGRFO, which integrates semantic judgments and geometric feedback into group-relative preferences. These preferences guide reward-weighted flow matching toward higher-quality trajectories, propagating outcome-level feedback back into latent predictive learning. Extensive experiments on EgoDex, Physion, Maze, and MazeR demonstrate state-of-the-art or competitive performance in egocentric trajectory forecasting, physical reasoning, and visual planning, establishing outcome-aware predictive learning as a promising paradigm for advancing latent world models beyond conventional representation matching.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">3D Reconstruction</summary>
      <div class="queue">

    <details class="paper-row" id="link3">
      <summary class="paper-row-summary">
        <span class="queue-index">4</span>
        <span class="paper-row-copy">
          <strong>Complete3D: Unified 3D Scene Reconstruction and Completion</strong>
          <small>Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg, Zhongzheng Ren</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">3D Reconstruction</span>
<span class="topic-tag">Scene Completion</span>
<span class="topic-tag">Embodied AI</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.RO</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 4 / arXiv:2612.03578</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03578">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: it builds a unified 3D reconstruction/completion framework specifically aimed at simulator and embodied AI environments.</p>
        <p class="abstract">Robot simulation and embodied AI require complete, faithful 3D environments, yet occlusions and limited viewpoint coverage leave real-world captures incomplete. Reconstruction methods recover observed surfaces but offer limited completion, while completion methods risk altering observed geometry. We present Complete3D, a unified framework for reconstruction and completion from captured or image-predicted point clouds, with optional posed images and layout guidance. Complete3D combines three innovations. First, it integrates spatially aligned multimodal evidence to distinguish observed surfaces, observed free space, and unknown regions. Second, decoded-space preservation objectives constrain structure, geometry, and appearance generation in observation-supported regions while allowing learned priors to complete unknown space, without additional inference-time optimization. Third, privileged teacher-student adaptation uses predictions from richer observations to train on sparse real captures without treating incomplete scans as complete ground truth. Using image-predicted point clouds, Complete3D reduces observed-region Chamfer distance relative to GenRecon by 22.6% on ScanNet++ and 44.4% on Replica, while increasing unobserved-region recall by 7.1 and 7.2 percentage points, respectively. By enabling point-goal navigation in completed scenes, Complete3D turns incomplete captures into functional simulation environments for embodied AI.</p>
      </div>
    </details>


    <details class="paper-row" id="link13">
      <summary class="paper-row-summary">
        <span class="queue-index">14</span>
        <span class="paper-row-copy">
          <strong>3D reconstruction and phenotyping of plants in field conditions using drone-based and 360-degree panoramic imaging</strong>
          <small>Shambhavi Joshi, Ashlyn Rairdin, Elizabeth Tranel, Talukder Jubery, Soumik Sarkar, Asheesh K. Singh, Arti Singh, Baskar Ganapathysubramanian, Adarsh Krishnamurthy</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">3D Reconstruction</span>
<span class="topic-tag">Vision Foundation Models</span>
<span class="topic-tag">Phenotyping</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.GR</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 14 / arXiv:2612.02831</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.02831">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>4</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 very closely: vision foundation-style neural reconstruction methods applied to field plant phenotyping, with a strong empirical comparison of reconstruction quality versus geometric/trait reliability.</p>
        <p class="abstract">Neural 3D reconstruction methods are usually compared by the quality of their rendered images rather than by the quality of the reconstructed geometry, from which plant traits are measured. Plant studies of neural reconstruction have also mostly been conducted indoors. We therefore compared the reconstructed geometry and canopy traits of field-grown soybean and mungbean plants across three imaging platforms and four neural reconstruction methods. The plants were imaged at three different time-points using a handheld smartphone, a drone, and a 360-degree camera on a ground robot, and were reconstructed using Nerfacto, Instant-NGP, 3D Gaussian Splatting (3DGS), and 2D Gaussian Splatting (2DGS). We used the close-range handheld reconstructions as a reference for the geometry of the drone and 360-degree reconstructions. We also measured the canopy height and projected canopy area of individual plants from the reconstructions. Rendered image quality was a poor indicator of geometric agreement and trait stability. The drone 3DGS reconstructions had high image quality but contained floating geometry above the canopy which affected trait measurements, whereas the Nerfacto reconstructions agreed best with the handheld reference despite their low image quality. The 360-degree robot gave canopy areas close to those from the drone, but not reliable heights. This study shows that neural reconstruction methods for plant phenotyping should therefore be compared by geometric agreement and trait reliability along with rendered image quality. Overall, we found that 2DGS combined high image quality with stable trait measurements, and that drone imaging with 2DGS or Nerfacto is a practical platform for measuring plant traits in the field.</p>
      </div>
    </details>


    <details class="paper-row" id="link16">
      <summary class="paper-row-summary">
        <span class="queue-index">17</span>
        <span class="paper-row-copy">
          <strong>VoxelAtlas: Reconstructing Real-World Scenes as Parametric Surfaces</strong>
          <small>Xuan Lin, Qingshan Xu, Yuanyuan Liu, Yuhua Qian, Kun Sun</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">3D Reconstruction</span>
<span class="topic-tag">Parametric Surfaces</span>
<span class="topic-tag">Geometry</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 17 / arXiv:2612.03438</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03438">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No very close match to criteria 1-4; this is 3D reconstruction with parametric surfaces, relevant to vision but not the targeted embodied or VLM/foundation-model themes.</p>
        <p class="abstract">Parametric surfaces provide continuous geometry and local coordinates for direct evaluation, differential queries, and flexible discretization. Reconstructing them from real images requires both accurate geometry and a valid network of patches. VoxelAtlas addresses general real scenes by first recovering a layout from unorganized MVS observations and then constructing shared parametric geometry on that layout. Geometric checks and local restriction yield an embedded, piecewise-regular network. On TNT, VoxelAtlas achieves an F-score of 56.00%, 11.01 percentage points above the strongest compared backend with the same MVS input. Its DTU mean bidirectional distance is 0.328 mm. Controlled experiments show that layout substantially affects accuracy. We demonstrate geometric queries, CAD operations, and cross-patch computation directly on the reconstructed surfaces.</p>
      </div>
    </details>


    <details class="paper-row" id="link18">
      <summary class="paper-row-summary">
        <span class="queue-index">19</span>
        <span class="paper-row-copy">
          <strong>DefO-Flow: Monocular 4D Garment Reconstruction with Shape and Deformation Flows</strong>
          <small>Yingxuan You, Lilian Welschinger, Ren Li, Federico Stella, Oliver Heinimann, Pascal Fua</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">3D Reconstruction</span>
<span class="topic-tag">Dynamic Humans</span>
<span class="topic-tag">Flow Matching</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">8</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 19 / arXiv:2612.03960</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03960">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No very close match to the listed criteria; it is mainly a monocular 4D reconstruction method for garments, so it is only adjacent to the friend’s general computer vision interests.</p>
        <p class="abstract">Monocular 4D garment reconstruction aims to recover the 3D shape and motion of garments from a single video. Existing methods rely on garment templates or panel parameterizations that limit the range of supported designs. They also enforce temporal consistency either by tying garment motion to the body or through costly per-video optimization. We present DefO-Flow, a flow-matching framework that decouples garment shape from deformation. A shape flow first reconstructs the garment in a canonical A-pose, combining a pretrained 3D shape prior with normal maps fused across frames. A deformation flow then predicts per-frame vertex displacements by completing partial estimates from pixel-to-surface correspondences and depth, using image, geometric, and temporal guidance. Both flows operate on DefO-Voxel, a template-free mesh representation with fixed connectivity that preserves vertex correspondence across frames. To train our model, we introduce DefO-Garment, a synthetic dataset of 4,522 outfit sequences and 9.6M frames with paired canonical and posed meshes. Experiments show that DefO-Flow achieves state-of-the-art accuracy on synthetic data and generalizes to real videos at a fraction of the runtime of competing methods.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Video VLMs</summary>
      <div class="queue">

    <details class="paper-row" id="link4">
      <summary class="paper-row-summary">
        <span class="queue-index">5</span>
        <span class="paper-row-copy">
          <strong>QUOTE: Query-Anchored Unbalanced Optimal Transport for Efficient Video Temporal Grounding</strong>
          <small>An Yu, Ting Yu Tsai, Yu-Fan Lin, Zhenfei Zhang, Felix X. -F. Ye, Xin Li, Ming-Ching Chang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Video VLMs</span>
<span class="topic-tag">Temporal Grounding</span>
<span class="topic-tag">Token Compression</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 5 / arXiv:2612.02686</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.02686">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2 very closely: a new efficiency method for video VLMs, using query-anchored optimal transport to compress visual tokens for temporal grounding.</p>
        <p class="abstract">Dense frame sampling improves temporal coverage for video temporal grounding, yet substantially increases the visual-token cost of video large language models, while query-agnostic compression risks diluting query-relevant evidence under tight budgets. We propose QUOTE, a parameter-free Query-Anchored Unbalanced Optimal Transport compressor integrated into standard projector and LoRA fine-tuning. Within each clip, QUOTE uses query similarity to initialize anchors and source priors, refines anchors with clip features, and merges source tokens via KL-unbalanced transport, whose relaxed marginals reduce the transported mass of poorly matched tokens. We evaluate QUOTE across three benchmarks on LLaVA-NeXT-Video, plus Charades-STA on LLaVA-OneVision and Qwen2.5-VL. On QVHighlights, compressing 128 frames to 576 tokens (3.13% retention) outperforms ToMe by 3.93 test R1-avg points at the same budget, and surpasses the uncompressed 16-frame baseline by 15.05 points using one-quarter as many visual tokens. On Charades-STA, compressing 32 frames to 288 tokens yields a 1.35$\times$ speedup in time to first token and reduces peak GPU memory by 11\% over the uncompressed input.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Multimodal LLMs</summary>
      <div class="queue">

    <details class="paper-row" id="link6">
      <summary class="paper-row-summary">
        <span class="queue-index">7</span>
        <span class="paper-row-copy">
          <strong>ChartAlign: Decoder-Free Visual Adaptation for Pictorial Chart Understanding in Large MLLMs</strong>
          <small>Jing Xu, Lutao Yan, Zhihao Shuai, Yiyun Chen, Weikai Yang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Multimodal LLMs</span>
<span class="topic-tag">Chart Understanding</span>
<span class="topic-tag">Vision Adaptation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 7 / arXiv:2612.03124</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03124">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2 very closely: a new MLLM adaptation method for pictorial chart understanding, with a lightweight vision-tower/projector alignment approach.</p>
        <p class="abstract">Despite significant advances in Multimodal Large Language Models (MLLMs) for standard chart understanding, existing models experience substantial performance degradation when presented with semantically equivalent variants of the standard chart, such as standard charts without numerical data labels or pictorial charts with complex visual elements. This suggests that existing MLLMs rely heavily on textual cues and standard shapes, motivating adaptation of their visual representations. To address this issue, we first introduce ChartPairs, a novel dataset consisting of pairs of standard charts and their visually diverse yet semantically equivalent variants. Leveraging this dataset, we propose ChartAlign, a lightweight instance-level alignment method that adapts the vision tower and projector without loading or fine-tuning the LLM backbone. Unlike QA-supervised fine-tuning, ChartAlign requires only paired images. It aligns spatial features between equivalent standard and pictorial charts, using the frozen original model as a reference for feature retention. Across eight MLLMs, ChartAlign improves pictorial chart QA accuracy by 9.3-22.7 percentage points while largely preserving standard-chart performance. The gains also extend to real-world pictorial charts and chart-to-table extraction. On Qwen3.5-9B, ChartAlign outperforms QA-supervised fine-tuning on unlabeled WildPictorials while reducing GPU-hours by a factor of 11.9.</p>
      </div>
    </details>


    <details class="paper-row" id="link8">
      <summary class="paper-row-summary">
        <span class="queue-index">9</span>
        <span class="paper-row-copy">
          <strong>PILOT: Privileged-Information Learning Over Textual Simulation for Video Moment Retrieval</strong>
          <small>Kun Wang, Yongkang Wong, Zongyao Li, Satoshi Yamazaki, Jianquan Liu, Mohan Kankanhalli</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Multimodal LLMs</span>
<span class="topic-tag">Video Moment Retrieval</span>
<span class="topic-tag">Reasoning Supervision</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">13</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 9 / arXiv:2612.03618</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03618">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>7</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2 very closely: it is an MLLM-based method for video moment retrieval with direct supervision of reasoning via textual simulation.</p>
        <p class="abstract">Video moment retrieval aims to localize the specific temporal segment in an untrimmed video described by a natural-language query. While recent multimodal large language models (MLLMs) generate intermediate reasoning steps prior to answering, their training objectives primarily reward the final predicted moment, leaving the reasoning indirectly supervised, hard to control, and weakly coupled to the prediction. To supervise it directly, we turn to learning using privileged information (LUPI), which suggests an ideal teacher: the world model behind the video, which knows why each answer is right and how it would change. In practice, however, real videos rarely support this ideal, as their events are neither precisely observable nor controllable at will. We therefore propose Privileged-Information Learning Over Textual Simulation (PILOT), which trains MLLMs on simulated textual videos rendered from LLM-generated event timelines. Each timeline provides two forms of supervision: (1) knowledge transfer, which supervises the supporting evidence and rewards predictions grounded in the model&#x27;s reasoning; and (2) similarity control, which edits the timeline and rewards predictions that shift or remain invariant accordingly. Without additional training on real videos, PILOT improves general-purpose and dedicated moment retrieval models across three benchmarks, especially on queries involving event relations. Further analysis suggests that PILOT encourages predictions to rely more on the model&#x27;s internal reasoning. Project page: https://www.khylon.wang/paper/pilot</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Vision Foundation Models</summary>
      <div class="queue">

    <details class="paper-row" id="link7">
      <summary class="paper-row-summary">
        <span class="queue-index">8</span>
        <span class="paper-row-copy">
          <strong>Pale Blue Dot on a Dime: Compute-Efficient Foundation Model Pretraining for Remote Sensing</strong>
          <small>Charith Wickrema, Eliza Mace, Heidys Cabrera, Shivangi Sarkar, Sravya Kotamraju, Eric Hughes, Guido Zarrella</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision Foundation Models</span>
<span class="topic-tag">Remote Sensing</span>
<span class="topic-tag">Self-Supervised Pretraining</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">14</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 8 / arXiv:2612.03025</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03025">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>7</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 very closely: a compute-efficient pretraining method for a vision foundation model in remote sensing, with interest-guided sampling and scaling studies.</p>
        <p class="abstract">The rapid proliferation of Earth observation platforms has produced an unprecedented volume of unlabeled satellite imagery, creating new opportunities for self-supervised pretraining of remote sensing foundation models. In practice, however, training is increasingly constrained by compute rather than data availability. Ground sample distance and the uneven distribution of visual structure across the Earth&#x27;s surface make training-content selection an important part of compute allocation. We present a compute-aware framework for remote sensing foundation model pretraining that combines scaling studies, dataset mixing, and interest-guided sampling to improve representation quality under constrained computational budgets. Our sampling approach precomputes lightweight interest sidecars for large raster scenes using GPU-based image statistics and uses offline epoch plans to prioritize structurally informative chips throughout training while remaining fully compatible with existing masked autoencoder pipelines. In the recorded campaign comparison, offline interest-guided pretraining reaches a validation-loss threshold of 0.15 using approximately 49% of the reported tokens required by conventional sampling. At the shared reported 5,000-step checkpoint, the interest-guided campaign achieves 13.00 percentage points higher EuroSAT classification accuracy and 11.50 points higher DIOR-R detection mAP. Together with our scaling and dataset-mixing studies, these results inform practical training decisions under constrained compute budgets.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">3D Gaussian Splatting</summary>
      <div class="queue">

    <details class="paper-row" id="link9">
      <summary class="paper-row-summary">
        <span class="queue-index">10</span>
        <span class="paper-row-copy">
          <strong>LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction</strong>
          <small>Xujie Song, Haowei Sun, Jun Gao, Xintao Yan, Jiawei Wang, Henry X. Liu</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">3D Gaussian Splatting</span>
<span class="topic-tag">View Synthesis</span>
<span class="topic-tag">Reconstruction</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 10 / arXiv:2612.03196</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03196">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 moderately well: it is a 3D reconstruction method for 3DGS and uses imagined views to improve reconstruction, relevant to simulation environments.</p>
        <p class="abstract">Feed-forward 3D Gaussian Splatting (3DGS) methods reconstruct scenes within seconds, but they predict the Gaussians in a single pass without feedback. As a result, they fall behind optimization-based methods in reconstruction quality with long input sequences. To this end, we propose LoopT$^3$, a linear-time feed-forward 3DGS method that uses a looped test-time training (TTT) network as a neural optimizer to refine the Gaussians iteratively. In each loop, it feeds the residuals between its renderings and the input views back into the same network to correct the Gaussians. To improve the quality at extrapolated views, LoopT$^3$ uses a unified optimization framework that treats views imagined by a video diffusion model as additional constraints and cross-checks them against the captured views. On DL3DV-140 and Tanks&amp;Temples with 16 to 64 input views, LoopT$^3$ achieves the highest PSNR among all compared methods and outperforms the previous state-of-the-art linear-time method by up to 1.25 dB. To the best of our knowledge, it is the first linear-time feed-forward 3DGS method that surpasses optimization-based methods in PSNR with 64 input views, while running over 30$\times$ faster. Adding the imagined views further improves PSNR at extrapolated views by up to 0.8 dB, and the final renderings even surpass the images produced by the diffusion model alone.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Audio-Visual Learning</summary>
      <div class="queue">

    <details class="paper-row" id="link11">
      <summary class="paper-row-summary">
        <span class="queue-index">12</span>
        <span class="paper-row-copy">
          <strong>HAViST: Heterogeneous Audio-Visual Spatial-Temporal Distillation</strong>
          <small>Yifan Li, Zheda Mai, Yu Kong</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Audio-Visual Learning</span>
<span class="topic-tag">MLLM Distillation</span>
<span class="topic-tag">Efficient Adaptation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">11</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 12 / arXiv:2612.02732</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.02732">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2: it distills a frozen MLLM into lightweight audio-visual adapters, i.e., an MLLM-to-small-model transfer method.</p>
        <p class="abstract">Efficient audio-visual perception is essential for real-time multimodal understanding in resource-constrained applications. To this end, audio-visual adaptation offers a lightweight solution, yet they typically learn cross-modal interactions separately for each task. Meanwhile, multimodal large language models (MLLMs) offer rich priors but are costly to deploy. We propose Heterogeneous Audio-Visual Spatial-Temporal distillation (HAViST), which distills a frozen MLLM&#x27;s spatial-temporal and semantic knowledge into lightweight adapters and LoRA on frozen unimodal encoders. Direct distillation is difficult because teacher and student tokens differ in context and granularity. We place one bottleneck adapter per encoder stage to model cross-modal spatial interactions and temporal dependencies. Learnable resamplers reconcile token granularity, while spatial, temporal, and fusion losses align token features, inter-segment relations, and joint clip representations. After distillation, the same pretrained student is adapted with task-specific heads, without the teacher or resamplers. HAViST achieves 83.0% accuracy on AVE with 3.5% trainable parameters. The same distilled initialization transfers to segmentation and question answering, suggesting that MLLM priors can be reused across tasks with different spatial and semantic demands.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Talking Avatars</summary>
      <div class="queue">

    <details class="paper-row" id="link14">
      <summary class="paper-row-summary">
        <span class="queue-index">15</span>
        <span class="paper-row-copy">
          <strong>KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation</strong>
          <small>Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Talking Avatars</span>
<span class="topic-tag">Motion Control</span>
<span class="topic-tag">Audio-Visual Generation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 15 / arXiv:2612.03219</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03219">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No very close match to criteria 1-4; this is a talking-avatar control method, which is adjacent to multimodal generation but not a requested VLLM/MLLM or embodied-AI benchmark/method.</p>
        <p class="abstract">Audio-driven co-speech avatar generation has achieved impressive visual quality, yet existing methods lack frame-level spatiotemporal control over body motion. In particular, text instructions cannot precisely specify fine-grained poses or align them with exact timestamps. To address this limitation, we introduce KFCAvatar, a training-free framework that enables timestamped keyframe control for existing audio-driven avatar models. Given a reference image and sparse keyframes, KFCAvatar first constructs a dense pseudo-video motion prior through pose interpolation and pose-conditioned video generation. It then employs Keyframe-Anchored Directional Sampling, which locally steers the model&#x27;s denoising direction toward the prior around each target timestamp. This mechanism improves keyframe fidelity and temporal alignment while preserving smooth transitions, visual quality, and audio synchronization. This modular design allows KFCAvatar to combine different motion priors with existing avatar backbones without retraining. Experiments on a dedicated benchmark demonstrate that KFCAvatar substantially improves the keyframe controllability of existing audio-driven avatar models while maintaining high visual quality and accurate lip synchronization.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Image Editing</summary>
      <div class="queue">

    <details class="paper-row" id="link15">
      <summary class="paper-row-summary">
        <span class="queue-index">16</span>
        <span class="paper-row-copy">
          <strong>PaRDi: Learning to Preserve and Revise with Discrete Diffusion</strong>
          <small>Haoxiang Cao, Jiajiong Cao, Bao Tang, JiaHao Guo, Shenhui Zhang, Xuanpu Zhang, Changqian Yu, Chaoqun Wang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Image Editing</span>
<span class="topic-tag">Discrete Diffusion</span>
<span class="topic-tag">Generative Modeling</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 16 / arXiv:2612.03638</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03638">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No very close match to criteria 1-4; it is an image editing method built on discrete diffusion rather than a VLLM/MLLM, embodied AI, or foundation-model paper.</p>
        <p class="abstract">Existing discrete diffusion methods for image editing often encode the source as a reference sequence and generate a separate target from a fully masked canvas---a paradigm we call reference-based regeneration. This forces even content meant to remain unchanged to be generated again, potentially introducing unwanted drift, such as background changes during foreground edits or facial changes during clothing edits. We introduce PaRDi, a discrete diffusion framework that starts from the source canvas and models preservation and repeated revision within the same dynamics. Each token can retain its value or pass through MASK before taking a new value, and newly generated tokens remain eligible for further revision. These asynchronous updates produce partially revised canvases in which preserved source tokens and completed revisions jointly guide subsequent generation, supporting both local and image-wide edits. Endpoint-conditioned bridges, combined with constant paths at unchanged positions, analytically provide training-state distributions and transition targets, yielding training canvases and transition-matching objectives without hand-designed remasking trajectories.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Diffusion Transformers</summary>
      <div class="queue">

    <details class="paper-row" id="link17">
      <summary class="paper-row-summary">
        <span class="queue-index">18</span>
        <span class="paper-row-copy">
          <strong>fwDiT: Boosting Diffusion Transformers with Cross-Step Feature Forwarding</strong>
          <small>Daniel Gilo, Noam Rotstein, Or Litany</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Diffusion Transformers</span>
<span class="topic-tag">Generative Modeling</span>
<span class="topic-tag">Sampling Efficiency</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.LG</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 18 / arXiv:2612.02632</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.02632">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No very close match to criteria 1-4; this is a diffusion/generative modeling paper rather than embodied AI, VLLM/MLLM, or vision foundation model benchmarking.</p>
        <p class="abstract">Diffusion transformers (DiTs) dominate visual generation, yet they still rely on guidance to produce high-quality samples, which comes with its own drawbacks. We identify an overlooked bottleneck in the sampling process: each step computes rich internal features, yet consecutive steps communicate only through the much lower-dimensional sample space. We propose fwDiT, which forwards late-layer features from one sampling step to the next: a trainable projector maps them to forwarded features that are added to the model&#x27;s input, and a LoRA adapter on the frozen pre-trained model learns to use them. Remarkably, about two epochs of fine-tuning suffice to reduce the unguided ImageNet 256x256 FID of SiT-XL/2 from 8.67 to 1.74 and that of REPA from 6.00 to 1.36, outperforming the pre-trained models with classifier-free guidance (CFG) at a matched sampling budget. Even shorter fine-tuning is effective: a single epoch allows SiT-L/2 to outperform the larger and longer-trained SiT-XL/2, and about half an hour on a single GPU more than halves the unguided FID of SiT-XL/2. Interestingly, we find that the forwarded features alone, without the adapter trained to process them, dramatically improve the pre-trained model. We further propose two inference-time knobs specific to our framework: adapter scaling, which controls the adapter&#x27;s influence, and feature-space CFG (F-CFG), which amplifies the condition-specific component of the forwarded features. We study their behavior and use them to further improve results, e.g., to 1.30 FID on REPA. Beyond its strong performance and cheap adaptation, fwDiT opens the door to studying information pathways in feature space to further improve DiTs. Project page: https://danielgilo.github.io/fwdit/</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">LiDAR Perception</summary>
      <div class="queue">

    <details class="paper-row" id="link19">
      <summary class="paper-row-summary">
        <span class="queue-index">20</span>
        <span class="paper-row-copy">
          <strong>CuLaG-Net: An Ultra Fast, Physically Grounded Network for Joint Curb, Lane, and Ground Detection from LiDAR</strong>
          <small>Si Tan, Zihan Yang, Nanjie Yu, Yuhang Wu, Zhoujia Li, Xi Cheng</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">LiDAR Perception</span>
<span class="topic-tag">Autonomous Driving</span>
<span class="topic-tag">Multi-Task Detection</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-low">8</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 20 / arXiv:2612.02816</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.02816">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No close match to the listed criteria; it is a physically grounded LiDAR detection network, more about autonomous driving perception than embodied spatial intelligence or VLMs.</p>
        <p class="abstract">We present CuLaG-Net, a single network that detects curbs, lane markings, and drivable ground jointly from one LiDAR scan in a single forward pass. The three tasks are usually solved in isolation, each with a specialized network, yet they describe one interdependent physical configuration. We observe that the local evidence distinguishing these structures is a physical signal expressed across the azimuth direction, recoverable by a one-dimensional operator running along the orthogonal axis, provided the cross-azimuth structure is supplied as explicit gradient inputs. This motivates an asymmetric two-stage design: a decoder-less 1D encoder that extracts most of the discriminative signal from each line independently, followed by a compact refiner that reintroduces coarse cross-line context to group local candidates into coherent structures. On public benchmarks, CuLaG-Net matches or exceeds specialized single-task baselines on each task, reaching lane F1 0.8854 on K-Lane, curb F1 0.8358 on 3D-Curb, and road IoU 0.961 on SemanticKITTI, while running at 1.65~ms per frame when predicting all three outputs jointly on our own higher resolution dataset, a small fraction of the cost of running three separate networks. Controlled experiments that degrade the two sampling axes independently show that each structure&#x27;s robustness to coarser resolution is governed by its physical scale and continuity, not by the architecture. This is evidence for the broader principle the design embodies: that the right operator for a detection task can be read off from the physical signature of the structure being detected, its characteristic scale and orientation.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Medical VLMs</summary>
      <div class="queue">

    <details class="paper-row" id="link20">
      <summary class="paper-row-summary">
        <span class="queue-index">21</span>
        <span class="paper-row-copy">
          <strong>AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training</strong>
          <small>Cheng Wan, Chenjun Li, Haomiao Chen, Rachit Saluja, Fengbei Liu, Johannes C. Paetzold, Qingyu Zhao</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Medical VLMs</span>
<span class="topic-tag">Knowledge Distillation</span>
<span class="topic-tag">Report Generation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-low">8</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 21 / arXiv:2612.02892</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.02892">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No close match to the criteria; it is medical VLM post-training rather than a new general MLLM or embodied/3D method.</p>
        <p class="abstract">Distilling specialist medical vision-language models (VLMs) can transfer radiology report generation and visual question answering (VQA) to a single compact model. On-policy distillation (OPD) gives the student token-level feedback on its own responses. For a specialist teacher, this feedback mixes the effect of visual evidence with a mismatch in the writing style between the student and teacher. When distilling a radiology report generator into a small general-purpose VLM, standard OPD collapses into repetition within a few steps and produces lower-quality reports than offline distillation. We score the same student-generated tokens with and without the image. The change in the teacher&#x27;s score measures the image&#x27;s contribution, while the difference that remains under image-free teacher scoring defines the language-style gap. For the report teacher this distance is 3.05 nats per token and dominates the signal. With such a gap, repeating earlier text results in smaller penalties, and the OPD loss falls even when the report degenerates. We propose AdaOPD, which adaptively weights OPD and supervised fine-tuning (SFT) on teacher outputs. One additional image-free teacher pass estimates the language-style gap on student rollouts. AdaOPD gives supervised training on teacher-generated reports more weight when the gap is large and shifts weight toward OPD as the gap narrows. On chest X-ray report generation, AdaOPD achieves the best 1/RadCliQ on MIMIC-CXR and IU X-ray among evaluated methods, including standard OPD, GKD, offline distillation, and fixed-schedule mixtures. In joint training for radiology report generation and VQA, AdaOPD uses only the report teacher&#x27;s outputs for SFT and achieves the highest report score among evaluated methods while preserving VQA accuracy. It also adds report generation capability to a VQA-trained student in a setting where standard OPD collapses.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Gaussian Splatting</summary>
      <div class="queue">

    <details class="paper-row" id="link21">
      <summary class="paper-row-summary">
        <span class="queue-index">22</span>
        <span class="paper-row-copy">
          <strong>SplatAtlas: A Reusable State-Level Benchmark for Gaussian Splatting</strong>
          <small>Xuan Lin, Qingshan Xu, Yuexin Ma, Chang Tang, Kun Sun</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Gaussian Splatting</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">3D Reconstruction</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">8</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 22 / arXiv:2612.03433</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03433">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No very close match to criteria 1-4; it is a benchmark/resource paper for Gaussian splatting states, which is useful for vision research but not one of the requested categories.</p>
        <p class="abstract">Different Gaussian splatting methods often achieve similar novel-view synthesis (NVS) quality under common evaluation. Their trained Gaussian representations, however, can differ substantially. We build SplatAtlas, comparing 30 methods on 31 common scenes across four datasets and linking 930 trained states to saved training histories, rendering records, and measurements. We find that these representation differences show method-specific patterns that recur across scenes, despite similar image quality. SplatAtlas provides reusable states and records for studying these cross-scene patterns beyond image scores.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Image Fusion</summary>
      <div class="queue">

    <details class="paper-row" id="link22">
      <summary class="paper-row-summary">
        <span class="queue-index">23</span>
        <span class="paper-row-copy">
          <strong>MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation</strong>
          <small>Jianfeng Ding, Linfeng Tang, Hao Zhang, Xunpeng Yi, Muhang Cheng, Huabing Zhou, Zhongyuan Wang, Jiayi Ma</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Image Fusion</span>
<span class="topic-tag">Large-Model Distillation</span>
<span class="topic-tag">Low-Light/Exposure</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">7</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 23 / arXiv:2612.03783</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.03783">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>4</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No very close match to the requested criteria; it is mainly an image fusion method with large-model distillation, only loosely related to vision foundation models.</p>
        <p class="abstract">Existing multi-exposure image fusion (MEF) datasets derive their references from prior algorithms and manual processing, so their quality is bounded by the candidate algorithms and their scale is hard to expand. Meanwhile, current methods struggle to balance fusion quality and runtime efficiency. Large image-generation models produce appealing exposure, tone, and color, but they may hallucinate details and are expensive to run. We propose MELD, which decouples the appearance and content of fused images. A large-model teacher makes the appearance decisions, while local affine rendering helps preserve source structures and details. Specifically, Large-Model Teacher Projection projects the teacher reference onto a joint-exposure grid space and re-renders it at native resolution, yielding pixel-aligned supervision without per-scene manual selection or refinement. Joint-Exposure Grid Fusion predicts the grids from a thumbnail with a Semantic-Aware Grid Predictor, queries them with the luminance of both exposures, and applies local affine transforms at native resolution to fuse exposures while adjusting color and tone. The teacher is used only to build supervision. Experiments on three benchmarks show that MELD inherits the natural appearance of the large model without hallucinated details and ranks first on most perceptual, aesthetic, and fusion metrics. MELD also runs in real time at over 100 FPS for images with a long side of 1024 pixels on a single RTX 3090 GPU, substantially faster than all compared methods.</p>
      </div>
    </details>

      </div>
    </details>

    </details>

  </nav>


  <section class="archive-block">
    <h2>Past ArXiv</h2>
    <div class="archive-links">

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


        <a class="archive-link" href="past_arxiv/2026-11-19.html">
          <span>November 19, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-18.html">
          <span>November 18, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-16.html">
          <span>November 16, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-14.html">
          <span>November 14, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-11.html">
          <span>November 11, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-09.html">
          <span>November 09, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-06.html">
          <span>November 06, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-05.html">
          <span>November 05, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-03.html">
          <span>November 03, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-02.html">
          <span>November 02, 2026</span>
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
