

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
      <p class="eyebrow">Daily ArXiv / December 18, 2026</p>
      <h1>Personalized paper radar</h1>
      <p class="hero-copy">
        A focused reading queue selected from today's ArXiv feed, ranked by topic fit,
        novelty, and configured author matches.
      </p>
    </div>
    <div class="metrics">

    <div class="metric">
      <span>Relevant papers</span>
      <strong>21</strong>
    </div>


    <div class="metric">
      <span>Top score</span>
      <strong>16</strong>
    </div>


    <div class="metric">
      <span>Average score</span>
      <strong>11.7</strong>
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
      <div class="word-cloud"><span class="cloud-word" style="font-size:2.02rem;opacity:0.81;color:color-mix(in srgb, var(--accent-2) 62%, var(--accent))" title="17 mentions">action</span><span class="cloud-word" style="font-size:1.78rem;opacity:0.75;color:color-mix(in srgb, var(--accent-2) 49%, var(--accent))" title="14 mentions">agent</span><span class="cloud-word" style="font-size:1.86rem;opacity:0.77;color:color-mix(in srgb, var(--accent-2) 54%, var(--accent))" title="15 mentions">answer</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">appearance</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="8 mentions">average</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">camera</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="8 mentions">consistency</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="7 mentions">control</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">drive</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">dynamic</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="7 mentions">environment</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">error</span><span class="cloud-word" style="font-size:1.51rem;opacity:0.68;color:color-mix(in srgb, var(--accent-2) 35%, var(--accent))" title="11 mentions">evidence</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="7 mentions">evolution</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">fixed</span><span class="cloud-word" style="font-size:2.17rem;opacity:0.85;color:color-mix(in srgb, var(--accent-2) 69%, var(--accent))" title="19 mentions">generation</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">inference</span><span class="cloud-word" style="font-size:1.60rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 40%, var(--accent))" title="12 mentions">interaction</span><span class="cloud-word" style="font-size:1.60rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 40%, var(--accent))" title="12 mentions">label</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="7 mentions">latent</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">loop</span><span class="cloud-word" style="font-size:2.02rem;opacity:0.81;color:color-mix(in srgb, var(--accent-2) 62%, var(--accent))" title="17 mentions">memory</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="9 mentions">motion</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="8 mentions">object</span><span class="cloud-word" style="font-size:1.60rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 40%, var(--accent))" title="12 mentions">observation</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">physical</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="7 mentions">point</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="7 mentions">policy</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="8 mentions">question</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="8 mentions">reasoning</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="8 mentions">reconstruction</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">reducing</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="8 mentions">rollout</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="9 mentions">segmentation</span><span class="cloud-word" style="font-size:1.69rem;opacity:0.72;color:color-mix(in srgb, var(--accent-2) 45%, var(--accent))" title="13 mentions">spatial</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="7 mentions">step</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">tail</span><span class="cloud-word" style="font-size:1.60rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 40%, var(--accent))" title="12 mentions">target</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="9 mentions">taxonomic</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="7 mentions">temporal</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="9 mentions">token</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="6 mentions">trajectory</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="28 mentions">video</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="7 mentions">visual</span><span class="cloud-word" style="font-size:2.71rem;opacity:0.98;color:color-mix(in srgb, var(--accent-2) 97%, var(--accent))" title="27 mentions">world</span></div>
    </article>
    <article class="cloud-card">
      <h3>Past month</h3>
      <div class="word-cloud"><span class="cloud-word" style="font-size:1.80rem;opacity:0.75;color:color-mix(in srgb, var(--accent-2) 50%, var(--accent))" title="88 mentions">action</span><span class="cloud-word" style="font-size:2.71rem;opacity:0.98;color:color-mix(in srgb, var(--accent-2) 97%, var(--accent))" title="160 mentions">agent</span><span class="cloud-word" style="font-size:1.00rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 9%, var(--accent))" title="42 mentions">answer</span><span class="cloud-word" style="font-size:1.28rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="56 mentions">camera</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="46 mentions">change</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="44 mentions">control</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="34 mentions">cost</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="34 mentions">decision</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="44 mentions">dynamic</span><span class="cloud-word" style="font-size:1.12rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="48 mentions">environment</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="36 mentions">error</span><span class="cloud-word" style="font-size:1.76rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 48%, var(--accent))" title="85 mentions">evidence</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 4%, var(--accent))" title="37 mentions">execution</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="36 mentions">fixed</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="35 mentions">four</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="35 mentions">frame</span><span class="cloud-word" style="font-size:1.44rem;opacity:0.66;color:color-mix(in srgb, var(--accent-2) 32%, var(--accent))" title="65 mentions">generation</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="40 mentions">geometry</span><span class="cloud-word" style="font-size:1.02rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 10%, var(--accent))" title="43 mentions">inference</span><span class="cloud-word" style="font-size:1.22rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="53 mentions">interaction</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="34 mentions">joint</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="39 mentions">label</span><span class="cloud-word" style="font-size:1.42rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 31%, var(--accent))" title="64 mentions">language</span><span class="cloud-word" style="font-size:1.02rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 10%, var(--accent))" title="43 mentions">latent</span><span class="cloud-word" style="font-size:1.65rem;opacity:0.71;color:color-mix(in srgb, var(--accent-2) 43%, var(--accent))" title="78 mentions">memory</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="36 mentions">mllm</span><span class="cloud-word" style="font-size:1.33rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 26%, var(--accent))" title="59 mentions">motion</span><span class="cloud-word" style="font-size:1.16rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 18%, var(--accent))" title="50 mentions">multimodal</span><span class="cloud-word" style="font-size:1.76rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 48%, var(--accent))" title="85 mentions">object</span><span class="cloud-word" style="font-size:1.47rem;opacity:0.67;color:color-mix(in srgb, var(--accent-2) 33%, var(--accent))" title="67 mentions">observation</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="36 mentions">part</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="46 mentions">physical</span><span class="cloud-word" style="font-size:1.40rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 30%, var(--accent))" title="63 mentions">point</span><span class="cloud-word" style="font-size:1.24rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="54 mentions">policy</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="47 mentions">query</span><span class="cloud-word" style="font-size:1.26rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="55 mentions">question</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="44 mentions">real</span><span class="cloud-word" style="font-size:1.97rem;opacity:0.8;color:color-mix(in srgb, var(--accent-2) 59%, var(--accent))" title="100 mentions">reasoning</span><span class="cloud-word" style="font-size:1.18rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="51 mentions">reconstruction</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="35 mentions">reduce</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="35 mentions">reference</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="39 mentions">reward</span><span class="cloud-word" style="font-size:1.16rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 18%, var(--accent))" title="50 mentions">same</span><span class="cloud-word" style="font-size:1.12rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="48 mentions">scene</span><span class="cloud-word" style="font-size:1.00rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 9%, var(--accent))" title="42 mentions">semantic</span><span class="cloud-word" style="font-size:1.02rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 10%, var(--accent))" title="43 mentions">shared</span><span class="cloud-word" style="font-size:1.57rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 38%, var(--accent))" title="73 mentions">spatial</span><span class="cloud-word" style="font-size:1.33rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 26%, var(--accent))" title="59 mentions">step</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="36 mentions">structure</span><span class="cloud-word" style="font-size:1.02rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 10%, var(--accent))" title="43 mentions">supervision</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="38 mentions">support</span><span class="cloud-word" style="font-size:1.24rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="54 mentions">target</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="39 mentions">temporal</span><span class="cloud-word" style="font-size:1.70rem;opacity:0.72;color:color-mix(in srgb, var(--accent-2) 45%, var(--accent))" title="81 mentions">token</span><span class="cloud-word" style="font-size:1.16rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 18%, var(--accent))" title="50 mentions">trajectory</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="166 mentions">video</span><span class="cloud-word" style="font-size:1.40rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 30%, var(--accent))" title="63 mentions">view</span><span class="cloud-word" style="font-size:1.06rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="45 mentions">vision-language</span><span class="cloud-word" style="font-size:2.58rem;opacity:0.95;color:color-mix(in srgb, var(--accent-2) 90%, var(--accent))" title="149 mentions">visual</span><span class="cloud-word" style="font-size:1.82rem;opacity:0.76;color:color-mix(in srgb, var(--accent-2) 51%, var(--accent))" title="89 mentions">world</span></div>
    </article>
  </div>


  <h2 class="section-title" id="paper-content">Reading Queue</h2>
  <nav class="category-groups" aria-label="selected papers by category">

    <details class="category-section" open>
      <summary class="category-heading">
        <h3>cs.CV</h3>
        <span>16 papers</span>
      </summary>

    <details class="topic-section" open>
      <summary class="topic-heading">World Models</summary>
      <div class="queue">

    <details class="paper-row" id="link0">
      <summary class="paper-row-summary">
        <span class="queue-index">1</span>
        <span class="paper-row-copy">
          <strong>WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence</strong>
          <small>Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang, Hanqing Wang, Zhenhao Zhang, Haitian Zheng, Zhifei Zhang, Truong Nguyen, Jianfei Yang, Yeying Jin, Ming-Hsuan Yang, Felix Heide, Wei Xiong, Enze Xie, Wanhua Li</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">World Models</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">Generative Video Modeling</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">16</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 1 / arXiv:2612.29238</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29238">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>8</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 very closely: it is a large-scale benchmark for world generation / world models, directly relevant to vision foundation and generative modeling applications.</p>
        <p class="abstract">World generation aims to synthesize persistent worlds whose states endure across viewpoints and time, evolve under physically plausible dynamics, and respond faithfully to camera and action control. Yet video synthesis, camera-conditioned video generation, explicit 3D and 4D generation, and interactive world models are evaluated with different tasks, interfaces, and metrics, obscuring whether visual quality reflects a consistent world. We present WorldAtlas, a unified benchmark with 5,000 core image-conditioned world specifications, 960 duration-specific memory inputs, and 4,961 evaluator-side reference videos. A shared next-state protocol maps each specification to a model&#x27;s native interface, records unsupported controls, and evaluates all outputs as videos, enabling capability-level comparison across paradigms. WorldAtlas measures generative quality, spatiotemporal consistency, physical plausibility, and controllability, with additional long-horizon revisitation tests for memory. We audit metrics for discriminative power, robustness, redundancy, and agreement with human judgments, and introduce complementary measures where existing metrics leave gaps. Across 44 models/variants and 113 leaderboard runs, we find a recurring tension between perceptual fidelity and world consistency: strong visual quality often accompanies weak camera control or implausible dynamics. Interactive rollouts can remain locally smooth while losing action fidelity and scene recoverability. Among 19 models evaluated at both 30 and 60 seconds, strict action accuracy decreases for 18 and rendering recovery for 17. WorldAtlas reframes progress toward world intelligence as reconciling open-ended generation with the physical and causal constraints of a persistent world.</p>
      </div>
    </details>


    <details class="paper-row" id="link5">
      <summary class="paper-row-summary">
        <span class="queue-index">6</span>
        <span class="paper-row-copy">
          <strong>MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds</strong>
          <small>Qi Zhu, Deyi Ji, Hanjie Xu, Jun Liao, Lingyu Lu, Haowei Wang, Siqi Li, Pei Liu, Kaiwen Zheng, Shuo Wang, Chengji Qiu, Shanwen Tan, Qiqi Wang, Yuxiang Xu, Xin Zhang, Zihao Xie, Jiale Yang, Yixiang Zhou, Dayi Zhu, Yifan Ye, Cheng Chen, Jiayi Ji, Shaofeng Zhang, Zhihang Zhong, Xue Yang, Yan Wang, Tianrun Chen</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">World Models</span>
<span class="topic-tag">Embodied AI</span>
<span class="topic-tag">3D Reconstruction</span>
<span class="topic-tag">Gaussian Splatting</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">13</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 6 / arXiv:2612.27264</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.27264">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>8</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: an embodied/world-model paper building a reconstruction-native, simulation-ready 3D world model with navigation, generation, and reconstruction.</p>
        <p class="abstract">Building interactive and simulation-ready 3D worlds from limited observations is a central goal of world models. Prevailing video generation-centered methods constrain spatial consistency, geometric fidelity, and inference costs. In this work, we introduce a reconstruction-native world model, MoWorld-1.5, which unifies generative observation expansion and explicit 3D reconstruction, producing a persistent, navigable, and renderable spatial representation rather than transient video frames. Specifically, MoWorld-1.5 is realized through a multi-stage pipeline. First, we perform World Prior Initialization with MoPano-360 to enhance panorama fidelity and object richness, laying the foundation for the initial structure of the 3D scene. Next, MoLM carries out World Interpretation, grounding the world in semantic understanding and reasoning, upon which MoNav plans exploratory World Navigation. Then, in World Generation, we upgrade the geometric memory mechanism of MoWorld to explicitly enforce cross-view spatial consistency, expanding into unobserved regions. Finally, MoSpace performs World Reconstruction, lifting world observations into a 3D Gaussian Splatting representation with outlier correction, supporting real-time rendering. Extensive experiments across benchmarks show that MoWorld-1.5 delivers strong performance while achieving lower deployment costs than both open-source and commercial methods.</p>
      </div>
    </details>


    <details class="paper-row" id="link10">
      <summary class="paper-row-summary">
        <span class="queue-index">11</span>
        <span class="paper-row-copy">
          <strong>Decoupled Latent Dynamics for Reconstruction-Free World Models</strong>
          <small>Jiahua Ma, Qibin Hu, Yiran Qin, Xuyang Li, Wangxin Liu, Yulan Guo, Ruimao Zhang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">World Models</span>
<span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Spatial Dynamics</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 11 / arXiv:2612.28582</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28582">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1: it introduces a reconstruction-free world model with decoupled latent dynamics to improve spatial detail and planning for embodied agents.</p>
        <p class="abstract">JEPA-based latent world models enable efficient planning by predicting compact future representations without pixel-level reconstruction. However, existing approaches typically apply a uniform next-latent-state prediction mechanism to predictive factors with different temporal properties. This tends to favor globally predictive features at the expense of fine-grained spatial information, producing rollouts that remain globally coherent but are inaccurate in local geometry and spatial configuration. We propose DeWM (Decoupled Latent World Model), a reconstruction-free world model designed to organize the predictive factors into functionally distinct latent components and separately model their transitions according to their respective temporal properties. Specifically, DeWM functionally decomposes the predictive latent state into a task-state component and a spatial-detail component. The former captures smooth macroscopic task progression, whereas the latter preserves local geometric relations and event-sensitive spatial changes. Subsequently, DeWM introduces a component-specialized predictor comprising two separate latent velocity-field branches. The Task-State Evolution Branch places greater emphasis on velocity matching to capture smooth task evolution, whereas the Spatial-Detail Transition Branch prioritizes the accuracy of the integrated next state to preserve fine-grained spatial transitions. During deployment, this functional decomposition further enables configurable Event--Evolution Planning Modes, through which we can manually specify task-dependent preferences between fine-grained spatial fidelity and coherent task evolution without retraining. Experiments across navigation, manipulation, and continuous-control benchmarks show that DeWM improves spatially sensitive planning while maintaining competitive performance on general dynamics tasks.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Embodied AI</summary>
      <div class="queue">

    <details class="paper-row" id="link1">
      <summary class="paper-row-summary">
        <span class="queue-index">2</span>
        <span class="paper-row-copy">
          <strong>Tail2Drive: A Collaborative Benchmark for Long-Tail Driving</strong>
          <small>\&#x27;Eloi Zablocki, Elias Ramzi, Ellington Kirby, Amaia Cardiel, Monika Wysoczanska, Alexandre Boulch, Andrei Bursuc, Matthieu Cord</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Autonomous Driving Benchmark</span>
<span class="topic-tag">Long-Tail Evaluation</span>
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
          <span>Paper 2 / arXiv:2612.29206</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29206">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: it introduces a new embodied driving benchmark focused on long-tail scenarios, a novel benchmark angle that previous driving evaluation work often underemphasizes.</p>
        <p class="abstract">Driving policies now score close to a privileged expert on closed-loop benchmarks, yet these scores say little about how they handle rare situations. Such situations are countless, often safety-critical, and together form the long tail of driving, which no fixed set of scenarios built by one team can cover. We introduce Tail2Drive, a collaborative closed-loop benchmark of the long tail, designed to grow generation after generation. Its first generation spans 75 distinct rare situations in CARLA with no counterpart in Bench2Drive. Many of them need new assets and motions, such as a hot-air balloon whose basket is dragged across the road, a wheel that comes off a truck and rolls into the lane, or a crane that lifts a slab across the street. To grow Tail2Drive together, we release tools to write new scenarios with coding agents and check them automatically. Despite their high scores on existing benchmarks, six state-of-the-art policies succeed in at most 9.3% of the scenarios of Tail2Drive, far from handling rare situations safely. The code is available at https://valeoai.github.io/tail2drive</p>
      </div>
    </details>


    <details class="paper-row" id="link2">
      <summary class="paper-row-summary">
        <span class="queue-index">3</span>
        <span class="paper-row-copy">
          <strong>See as I Move, Move as I See: World Modeling with Human Motion</strong>
          <small>Jungbin Cho, Minsu Kim, Yiming Huang, Jiho Park, Sihaeng Lee, Seung Hwan Kim, Jinhyung Kim, Lingjie Liu</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Human Motion World Modeling</span>
<span class="topic-tag">Egocentric Video Generation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 3 / arXiv:2612.28024</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28024">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1 very closely: it proposes a new method for human motion/egocentric vision world modeling, directly targeting reciprocal spatial understanding in embodied settings.</p>
        <p class="abstract">Human motion and egocentric vision are inherently coupled, allowing humans to anticipate what they see from how they move, and infer how they move from what they see. Yet existing approaches largely model these two directions separately, overlooking their reciprocal dependencies. In this paper, we introduce SeeMo, a human motion world model that unifies motion-conditioned future video generation (See as I Move) and 3D motion reconstruction from egocentric video (Move as I See). Our key insight is that these complementary capabilities can emerge by learning only how independently pretrained video and motion generators interact, without jointly retraining them. To this end, we propose Visuomotor Bridges (VMBs), a bidirectional conditioning mechanism that connects frozen generators through joint attention, allowing either modality to serve as a condition or generation target while mutually exchanging information. Furthermore, VMB exploits temporal correspondence through Temporally Local Grouped (TLG) Attention, improving both performance and computational efficiency. By keeping both generators frozen, SeeMo preserves their pretrained generative priors and retains their original conditioning capabilities, enabling flexible inference pipelines such as text-guided motion reconstruction without additional training. Extensive experiments show that SeeMo achieves 6.6% lower PA-MPJPE than the strongest GT camera conditioned baseline without requiring camera trajectories, while reducing motion conditioned video FVD by 28.9% compared with EgoControl.</p>
      </div>
    </details>


    <details class="paper-row" id="link8">
      <summary class="paper-row-summary">
        <span class="queue-index">9</span>
        <span class="paper-row-copy">
          <strong>RoboForcing: Streaming Action-Conditioned World Models across Embodiments</strong>
          <small>Runjia Qian, Yunhan Zhou, Fan Wu, Jiaxing Li, Fan Xie, Zile Wang, Guanjie Chen, Kai Zou, Yaokun Li, Zidong Wang, Jihai Zhang, Yunyi Li, Xingyu Lai, Bolun Wang, Zexiang Liu, Yuzhong Wu, Fei Kang, Mengyin An, Hua Xue, Boyi Jiang, Yaohui Wang, Yang Liu, Yangguang Li</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">World Models</span>
<span class="topic-tag">Video Diffusion</span>
<span class="topic-tag">Action Conditioning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 9 / arXiv:2612.28590</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28590">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3: action-conditioned world models for embodied AI, with cross-embodiment training and controllable streaming generation.</p>
        <p class="abstract">Action-conditioned video world models offer a promising approach to simulating physical interactions for embodied AI. To support applications such as policy learning, evaluation, and planning, these models need to learn from diverse sources of physical interactions, faithfully follow commanded actions, and efficiently generate future observations. However, learning from diverse sources is challenging due to differences in their action spaces and camera configurations. We propose RoboForcing, a streaming action-conditioned video world model trained jointly on human and robot interaction videos. We represent both human and robot actions as 2D trajectories by projecting hand and gripper keypoints onto the image plane using per-frame camera poses. We train a mixture-of-experts (MoE) diffusion transformer with 30B total parameters and 2.9B active parameters per token on 7,227 hours of videos. To enable efficient streaming generation, we combine block-causal training with consistency distillation, and further optimize the generator on its own rollouts using a higher-fidelity bidirectional model as the target distribution. We evaluate video prediction across human and robot interactions and measure action controllability on an egocentric human video benchmark. Across 99 held-out cases spanning human and robot interactions, our distilled 4-step generator outperforms its 40-step causal teacher by a median of 0.45 dB in PSNR. On our benchmark for egocentric human video generation, RoboForcing outperforms Cosmos3 Nano and Super, reducing the median hand keypoint error by 67.4% and 69.4%, respectively.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Vision Foundation Models</summary>
      <div class="queue">

    <details class="paper-row" id="link3">
      <summary class="paper-row-summary">
        <span class="queue-index">4</span>
        <span class="paper-row-copy">
          <strong>MoM: Metric World Mapping on Maps</strong>
          <small>Hengyi Wang, Leonard Bruns, Axel Barroso-Laguna, Alan Savio Paul, Shuai Chen, Tommaso Cavallari, Victor Adrian Prisacariu, Eric Brachmann</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision Foundation Models</span>
<span class="topic-tag">Visual SLAM</span>
<span class="topic-tag">Metric Mapping</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.RO</span>
    </div>

        </span>
        <span class="score-pill score-high">14</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 4 / arXiv:2612.28885</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28885">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>7</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 very closely: this is a vision foundation-model-style mapping/localization method using 2D street maps as geometric prior, with a strong application to large-scale reconstruction and localization.</p>
        <p class="abstract">Large-scale localization and mapping with monocular SLAM inherently suffers from accumulated drift and scale ambiguity without loop closures, while localization against pre-built 3D maps is prohibitively expensive to scale. In this paper, we introduce MoM, a framework that leverages standard-definition 2D street maps as a universal geometric and metric prior to ground 3D reconstruction. At its core, it is a multi-view transformer that jointly predicts gravity-aligned metric 3D geometry and 3-DoF map localization volumes from images and 2D map tiles. To train our model at scale, we develop a pseudo ground-truth pipeline that fuses neural map matching with SfM poses to correct GPS noise. For large-scale online mapping, we formulate a submap-based pose graph optimization with a max-mixture model to dynamically resolve perceptual ambiguities in map localization. Experiments demonstrate that MoM achieves state-of-the-art large-scale metric tracking and reconstruction, eliminating horizontal drift without loop closures.</p>
      </div>
    </details>


    <details class="paper-row" id="link15">
      <summary class="paper-row-summary">
        <span class="queue-index">16</span>
        <span class="paper-row-copy">
          <strong>TeleMatte: Synthesizing Video Matting Data for Background Replacement in Video Calls</strong>
          <small>Prakrut Patel, Ryan Krasinski, Haoze Li, Katie Sugg, Shikha Vyas, Shreya Ravi, Mengnan Wang, Miao Song, Roni Sengupta</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision Foundation Models</span>
<span class="topic-tag">Video Matting</span>
<span class="topic-tag">Synthetic Data Generation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">10</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 16 / arXiv:2612.27925</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.27925">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4: it builds a new data pipeline and dataset for video matting, with applications to background replacement in teleconferencing and VLM-based quality judging.</p>
        <p class="abstract">Every major teleconferencing platform offers real-time background replacement, yet these systems still fail in common situations -- they cut off objects that the speaker is holding, miss fingers during gestures, and treat people in the background as part of the call. These systems employ real-time, auxiliary-free video matting techniques that learn which objects belong to the foreground from their training data. However, existing datasets rarely contain a variety of scenarios that we often encounter in practice -- object interactions, pose variations, challenging lighting, and complex backgrounds. We argue that the drawbacks of existing video matting are a data problem rather than a modeling one, and present TeleMatte, a video matting dataset and generation pipeline for teleconferencing. TeleMatte generates videos from an attribute grid covering scene, lighting, subject appearance, framing, pose, as well as held and worn objects, labels them with SAM~3 and the guided matting model VideoMaMa, and checks each video and its matte with a hybrid human-VLM quality judge. Across six auxiliary-free models, RVM with ResNet and MobileNet, BiRefNet, VideoMaMa guided with automatic segmentation from GFM, SAM2-UNet and SAM3-UNet, when finetuned on TeleMatte reduces MAD by $60\%$ and MSE by $70\%$ on real-world captures with chroma-keyed ground truth.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Benchmark &amp; Evaluation</summary>
      <div class="queue">

    <details class="paper-row" id="link7">
      <summary class="paper-row-summary">
        <span class="queue-index">8</span>
        <span class="paper-row-copy">
          <strong>LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models</strong>
          <small>Meihao Fan, Yuanlong Larry Di, Hongyang Cheng, Sicheng Hu, Weimin Ouyang, YuTong Chen, Hao Jiang, Gyeryung Oh, Yijie Xu, Peterson Co, Shaolei Zhang, Yuan Zhang, Shiji Zhou, Fangyuan Zhao, Rui Ma, Ju Fan, Zhongxia Zhao, Huajie Tan, Shanghang Zhang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Video World Models</span>
<span class="topic-tag">State Memory</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 8 / arXiv:2612.28941</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28941">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 very closely: an embodied AI benchmark focused on interaction-induced state memory in video world models, which is a novel evaluation angle.</p>
        <p class="abstract">Video world models (VWMs) must remember how past interactions changed the world to simulate its subsequent evolution. We study interaction-induced state memory: retaining the latest valid object states and recovering them upon subsequent revelation. Extended histories, multiple memory targets, distracting events, similar objects, and repeated state updates challenge this capability. Existing benchmarks primarily assess scene consistency or state evolution, leaving interaction-induced state recovery under these conditions underexplored. We introduce LotusTea-Bench, a benchmark for this capability in action-conditioned VWMs across action interfaces and embodiments. We construct controlled tests along memory duration and four interference factors to characterize how state recovery varies with memory demands. A two-stage evaluation framework checks target observability and interaction physics, then assesses the inventory, appearance, and spatial relations of revealed objects. This separates target-revelation failures from historical state-recovery errors. We collect real-world human interactions and reconstruct them in simulation, yielding 1,947 evaluation instances across 53 task categories supporting Text Control, Direct Action, and Visual Signals. Evaluation across 15 VWM settings reveals failures in both interaction execution and state recovery, with the highest Memory Score below 55 points.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Large Multimodal Models</summary>
      <div class="queue">

    <details class="paper-row" id="link9">
      <summary class="paper-row-summary">
        <span class="queue-index">10</span>
        <span class="paper-row-copy">
          <strong>What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models</strong>
          <small>Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar, Salman Khan, Fahad Shahbaz Khan, Jorma Laaksonen, Rao Muhammad Anwer</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Large Multimodal Models</span>
<span class="topic-tag">Grounded Learning</span>
<span class="topic-tag">Self-Improvement</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 10 / arXiv:2612.29446</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29446">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2: it improves self-evolving large multimodal models with a grounded curriculum based on visual evidence and supported answer sets.</p>
        <p class="abstract">In the self-evolving paradigm of large multimodal models, a Proposer and a Solver derived from a shared backbone cooperate in a closed training loop: the Proposer generates questions from visual input, and the Solver&#x27;s most frequent answer serves as a self-defined &quot;golden label&quot;. This avoids human labels but raises a fundamental question: how is self-evolution steered, and can its self-rewarding signal be trusted? We identify two failure modes: Proposer bias, where question rewards favor invalid or unhelpful tasks, and Solver bias, where agreement-based supervision reinforces shared errors as self-generated ground truth. Across seven checkpoints on POPE and HallusionBench, unanimous errors account for 14.5% to 76.7% of wrong majority answers, while entropy-targeted question rewards can further increase invalid questions. We propose a grounded learning curriculum that separates what to trust from what to learn. A frozen detector grounds candidate questions in visual evidence and constructs supported answer sets in place of Solver consensus. The Solver learns from the full supported set, while the Proposer earns credit only when matched trial updates yield greater Solver progress on separate probe images. No task-specific QA labels, teacher model, or answer judge are used, preserving the self-evolving setting while grounding its signals in visual evidence. On eleven standard benchmarks, our curriculum raises Qwen3.5-9B&#x27;s average accuracy from 75.58% to 78.61%, with the largest gains on CV-Bench (+4.85) and MMBench (+4.80), and consistently improves Qwen2.5-VL-7B (+2.88) and Qwen3-VL-8B (+2.60). Evidence-grounded targets drive most of the gain, outperforming majority-vote targets by 2.43 points, while a learned Proposer adds a consistent 1.30-point gain over a frozen one.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Vision-Language Models</summary>
      <div class="queue">

    <details class="paper-row" id="link11">
      <summary class="paper-row-summary">
        <span class="queue-index">12</span>
        <span class="paper-row-copy">
          <strong>SightLine: What a Vision-Language Model Reads From an Image Is Not What It Answers From</strong>
          <small>Qingtao Xia, Siyao Cheng, Jiahua Bao, Yuanjun Jiang, Jie Liu</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision-Language Models</span>
<span class="topic-tag">Interpretability</span>
<span class="topic-tag">Mechanistic Analysis</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.CL</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 12 / arXiv:2612.28565</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28565">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2: it studies vision-language model internals and shows a surprising answer-pathway mismatch between what a VLM reads and what it uses to answer.</p>
        <p class="abstract">Information about an image can often be read from a vision-language model&#x27;s internal states. It is natural to conclude that the model answers from this information. We show that the language model overwrites a perfectly readable label and answers through a different pathway. SightLine tests this by changing a value inside the model, verifying the new value with an independent probe, and checking whether the answer follows. In a legend-lookup task, a symbol&#x27;s pixels stay identical when its assigned label changes. A probe still reads the assigned label from the symbol&#x27;s visual tokens with perfect accuracy: the vision encoder wrote it there from the surrounding legend. On both Qwen models, the language model overwrites a different label installed at these tokens by its middle layers and keeps its original answer. Re-imposing it at every layer still fails to redirect the answer. The answer follows the printed label through eight attention heads, and this separation and pathway replicate in three model families. A row identity at the symbol&#x27;s tokens can redirect which legend entry is read. On Qwen2.5-VL-7B, injecting it without training switches the answer to the predicted label on 68% and 88% of evaluation pairs in two layouts, and reversing it switches the answer back. The injection steers the same eight heads to a different printed label. On real charts, the answer also follows the printed label. On natural benchmarks, an image-quality feature is readable in four model families and generalizes across degradations, yet does not predict which items the model gets wrong. Overwriting, not reading, is the test of use. More experiments and code are provided in the appendix and https://anonymous.4open.science/r/sightline-supplement/.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Novel View Synthesis</summary>
      <div class="queue">

    <details class="paper-row" id="link12">
      <summary class="paper-row-summary">
        <span class="queue-index">13</span>
        <span class="paper-row-copy">
          <strong>Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images</strong>
          <small>Jameel Hassan, Vishal M. Patel</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Novel View Synthesis</span>
<span class="topic-tag">Vision Foundation Models</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">3D Vision</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">11</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 13 / arXiv:2612.29443</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29443">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4: a vision foundation-model-style feed-forward novel view synthesis method with a new benchmark for in-the-wild images.</p>
        <p class="abstract">Recent feed-forward models have shown promise for novel view synthesis (NVS) from unconstrained photo collections. However, existing training setups offer limited coverage of real-world appearance variation, transient occlusion, or diverse source-view configurations, while differences in evaluation protocols complicate comparisons. We introduce the Wild-NVS dataset and benchmark, curated from internet photo collections, with a sampling strategy that constructs source--target view sets using bidirectional covisibility, joint target coverage, and viewpoint diversity. The benchmark provides scene-level splits and fixed evaluation protocols across multiple source-view counts. We also propose Wild-NVS, a feed-forward model that synthesizes target views from latent representations. It combines bottlenecked appearance conditioning with a learned transient prediction head that guides source-feature suppression before decoding. Experiments on Wild-NVS and PhotoTourism demonstrate consistent improvements over existing deterministic feed-forward methods for in-the-wild NVS, with improved appearance modeling and reduced transient artifacts. Our models and dataset will be made public.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Flow Matching</summary>
      <div class="queue">

    <details class="paper-row" id="link16">
      <summary class="paper-row-summary">
        <span class="queue-index">17</span>
        <span class="paper-row-copy">
          <strong>Rollout Endpoint Supervision for Image and Video Generation with Flow Matching</strong>
          <small>Zhihan Gao, Jiaqing Hu, Yaowu Hu, Peng Chen, Zhenyu Gao, Hongjia Wu, Hongxin Zhang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Flow Matching</span>
<span class="topic-tag">Video Generation</span>
<span class="topic-tag">Sampling/Training Tricks</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 17 / arXiv:2612.28260</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28260">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No close match to the listed criteria; it is mainly a generative modeling/training trick for image and video flow matching.</p>
        <p class="abstract">During sampling, an error in the predicted velocity changes the latent used for the next prediction. We fine-tune flow-matching models with an endpoint loss alongside the standard pointwise velocity loss. During training, we select one interval of a base sampling schedule and split it near its midpoint in noise strength. The model takes two Euler substeps within that interval, using the first update to predict the velocity for the second. We compare the resulting endpoint with the analytical endpoint from the same clean sample and noise realization. We recompute the first prediction during backpropagation. At inference, we use the original sampler and keep the number of velocity evaluations fixed for each step budget. We vary dimension-wise dispersion weighting independently. Across four image models evaluated at 8, 12, 16, and 20 Euler steps on 200 training-set prompts, rollout training lowers Clean-FID in all 16 model-budget pairs with either reduction. The gain averages 6.03 points across the two error-reduction schemes. Averaged over pointwise and rollout training, dispersion weighting lowers Clean-FID in 12 of 16 pairs, by 0.53 points on average across all 16. We evaluate two video models on 100 fixed prompt and first-frame pairs. On Wan2.2-TI2V-5B, both rollout configurations improve consistency, smoothness, and aesthetics relative to standard flow matching at every budget while reducing motion intensity. On LTX-2, dispersion-weighted rollout improves background consistency at every budget while reducing motion smoothness. With one training seed per configuration, these comparisons leave open how much timestep sampling, intermediate-state exposure, endpoint supervision, and training computation each contribute to the gains.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Video Generation</summary>
      <div class="queue">

    <details class="paper-row" id="link17">
      <summary class="paper-row-summary">
        <span class="queue-index">18</span>
        <span class="paper-row-copy">
          <strong>GenLoop: Adaptive Looped Diffusion Transformer for Video Generation</strong>
          <small>Shuyao Shang, Qiushi Yang, Zihao Wang, Xiaoyuan Zhang, Lin Song, Haoyang Huang, Lue Fan, Zhaoxiang Zhang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Video Generation</span>
<span class="topic-tag">Diffusion Transformers</span>
<span class="topic-tag">Adaptive Computation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 18 / arXiv:2612.28061</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28061">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No close match to criteria 1-4; it is a video generation efficiency method, relevant to generative modeling but not specifically a VLLM/MLLM or embodied/spatial understanding paper.</p>
        <p class="abstract">Denoising difficulty in video generation varies substantially across steps, yet existing methods typically rely on uniform per-step computation or rigid stage-wise switching, limiting the flexibility of computation allocation. To address this limitation, we propose GenLoop, a Looped Video DiT framework that dynamically allocates computational depth according to the evolving generation state. We first construct a multi-exit Looped Video DiT and train it with Progressive Multi-Exit Distillation (PMD) to enable reliable denoising at different loop depths. We then formulate loop-depth allocation as a sequential decision-making problem and introduce an autoregressive routing policy conditioned on the current generation state and denoising history. To optimize this policy, we define a trajectory-level utility that balances generation quality and computational cost, and develop a two-stage optimization strategy consisting of offline Utility-Weighted Regression (UWR) followed by online Utility-Guided Policy Optimization (UGPO). Extensive experiments on VBench and VBench 2.0 demonstrate that GenLoop outperforms larger video generation models while substantially reducing latency compared with full-depth looping at comparable generation quality.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Spatial Reasoning</summary>
      <div class="queue">

    <details class="paper-row" id="link19">
      <summary class="paper-row-summary">
        <span class="queue-index">20</span>
        <span class="paper-row-copy">
          <strong>Beyond Pixels: Hierarchical Prototype Reasoning for Efficient Few-Shot Whole-Slide Segmentation</strong>
          <small>Jiusong Ge, Qidong Liu, Mingzhao He, Ke Wang, Di Zhang, Chunze Yang, Lei Wu, Junbo Lu, Ye Li, Huazhu Fu, Chen Li, Zeyu Gao</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Spatial Reasoning</span>
<span class="topic-tag">Few-Shot Segmentation</span>
<span class="topic-tag">Computational Pathology</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 20 / arXiv:2612.28313</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28313">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>4</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1: it proposes a new method for spatial understanding in dense visual data via hierarchical prototype reasoning and spatially coherent region reasoning.</p>
        <p class="abstract">Accurate tissue segmentation in whole-slide images (WSIs) is essential for quantitative pathological analysis, but obtaining dense annotations for gigapixel slides is prohibitively expensive. Few-shot segmentation can alleviate this burden, yet applying existing pixel-level methods to WSIs requires expensive sliding-window inference and provides limited modeling of slide-wide tissue organization. To address these challenges, we propose Patho-HPR^2, an efficient few-shot segmentation framework for complete WSIs. It replaces dense pixel-level inference with Hierarchical Prototype Reasoning and lightweight boundary Refinement. Unlike conventional pixel-level segmentation approaches, Patho-HPR^2 reformulates WSI segmentation as a patch-level reasoning problem and achieves fine-grained prediction through subsequent boundary refinement. The framework introduces two complementary reasoning levels: patch-level prototype reasoning and adaptive region-level prototype reasoning, which capture fine-grained morphological information and spatially coherent tissue structures, respectively. The two levels are integrated through hierarchical fusion to generate complete WSI-level predictions, while an image-guided boundary refinement strategy is employed to reduce boundary errors caused by patch reconstruction. Extensive experiments across 11 tissue segmentation tasks on five datasets demonstrate that Patho-HPR^2 achieves state-of-the-art segmentation performance while substantially reducing inference time, establishing a new paradigm for efficient few-shot WSI segmentation.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Spiking Vision</summary>
      <div class="queue">

    <details class="paper-row" id="link20">
      <summary class="paper-row-summary">
        <span class="queue-index">21</span>
        <span class="paper-row-copy">
          <strong>SpikeRWKV: Efficient Spatiotemporal Representation Learning with Receptance Weighted Key-Value Modeling for Spiking Vision</strong>
          <small>Yusen Qiu, Long Chen, Jiangrong Shen, Hongming Xu, Shuo Yu, Qi Xu, Hongwei Ge</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Spiking Vision</span>
<span class="topic-tag">Efficient Representation Learning</span>
<span class="topic-tag">Event-Based Vision</span>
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
          <span>Paper 21 / arXiv:2612.28671</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28671">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No close match to criteria 1-4; this is a spiking vision efficiency paper rather than embodied spatial intelligence, VLLMs/MLLMs, or a new benchmark.</p>
        <p class="abstract">Spiking neural networks (SNNs) offer an energy-efficient backbone for event-based vision, where accurate recognition requires both spatial modeling of scene structure and temporal modeling of how events unfold. Spiking Transformers capture global spatial dependencies through self-attention, yet the dense pairwise query-key interactions of self-attention scale quadratically with the number of spatial tokens, ignore spike sparsity, and leave temporal information to the implicit dynamics of spiking neurons. This calls for a spike-compatible framework that couples efficient global spatial aggregation with explicit temporal modeling. To this end, we propose SpikeRWKV, which performs joint spatiotemporal modeling through weighted key-value (WKV) recurrence over binary spikes. Spatially, bidirectional WKV scans along two orthogonal axes aggregate global context with linear complexity. Along time, the Temporal WKV SCAN with learnable decay carries historical spike activity across timesteps in a recurrent state. Selective Spike Gating then introduces channel competition within each head, so that the aggregated responses are selectively transmitted as binary spikes. Experiments show that SpikeRWKV achieves the best accuracy on CIFAR10-DVS and N-Caltech101, matches or exceeds the strongest baselines on CIFAR-10, CIFAR-100, DVS-Gesture and N-CARS, and reaches the best ImageNet-1K accuracy at its $\sim$16.6M-parameter budget.</p>
      </div>
    </details>

      </div>
    </details>

    </details>


    <details class="category-section" open>
      <summary class="category-heading">
        <h3>cs.AI</h3>
        <span>5 papers</span>
      </summary>

    <details class="topic-section" open>
      <summary class="topic-heading">Embodied AI Benchmark</summary>
      <div class="queue">

    <details class="paper-row" id="link4">
      <summary class="paper-row-summary">
        <span class="queue-index">5</span>
        <span class="paper-row-copy">
          <strong>Benchmarking Embodied Fluid Intelligence</strong>
          <small>Boyang Deng, Carl Vondrick, Raja Giryes, Santhosh Kumar Ramakrishnan, Kevin Chen, Gordon Wetzstein, Philipp Kr\&quot;ahenb\&quot;uhl, Vladlen Koltun</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI Benchmark</span>
<span class="topic-tag">3D Environments</span>
<span class="topic-tag">Physical Reasoning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">14</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 5 / arXiv:2612.29393</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29393">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>7</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3: it introduces a new embodied benchmark for fluid intelligence in immersive 3D environments with first-person interaction.</p>
        <p class="abstract">We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment&#x27;s objective from the layout and appearance of the environment itself -- and then achieve the objective by physically manipulating the environment&#x27;s mechanisms. Our experimental results indicate that embodied fluid intelligence in frontier models has undergone a dramatic transformation. The success rate of frontier models on Flint went from 25.6% for Claude Opus 4.8 (released in late May 2026) to 98.1% for Gemini 4 Neon (released in November 2026) -- a 39x reduction in failure rate in six months. In comparison, human testers solved 92.9% of Flint environments on average. We perform extensive analyses that shed light on this transformation and highlight opportunities for further advancing embodied fluid intelligence.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Multimodal Agent</summary>
      <div class="queue">

    <details class="paper-row" id="link6">
      <summary class="paper-row-summary">
        <span class="queue-index">7</span>
        <span class="paper-row-copy">
          <strong>TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery</strong>
          <small>Jiawei Wang, Shenghao Wang, Zexin Huang, Peijie Ye, Chuanqi Wang, Qiwei Ma, Quanlin Chen, Zheqi Lv, Xueqi Li, Da Cao, Tat-Seng Chua</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Multimodal Agent</span>
<span class="topic-tag">Benchmark &amp; Evaluation</span>
<span class="topic-tag">Hierarchical Reasoning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.CV</span>
<span class="category-tag">cs.IR</span>
<span class="category-tag">cs.MM</span>
    </div>

        </span>
        <span class="score-pill score-mid">13</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 7 / arXiv:2612.29210</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29210">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2 and criterion 3: it proposes a self-evolving multimodal reasoning agent and introduces a new multimodal benchmark for hierarchical taxonomic identification and discovery.</p>
        <p class="abstract">Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or hierarchical scores, or from a multimodal large language model&#x27;s comparison of retrieved references. However, these methods decide from evidence that is fixed in advance. They cannot reason over image, DNA, and taxonomic text evidence jointly or acquire further evidence when a known or an undescribed species closely resembles its known relatives. To address this limitation, we propose TriLoupe, a self-evolving multimodal agent for hierarchical taxonomic identification and discovery that takes image, DNA, or paired queries, reasons over image, DNA, and taxonomic text evidence jointly, and answers at the most specific rank that the evidence supports. TriLoupe consists of two components. First, progressive tri-modal evidence reasoning uses a taxonomic harness of tools and skills to retrieve reference evidence step by step and to combine whichever modalities are available, through the model&#x27;s own comparison or through tools that compute on their features. Second, taxonomic harness self-improvement records harness versions with their reasoning traces and scores in an evolution history graph. Over this graph, it iterates Taxonomic Harness Analysis, Evolution, and Evaluation to improve the tools and skills on both identification and discovery. To evaluate both tasks, we build BIOSCAN-Nova on BIOSCAN-5M, the first multimodal benchmark for hierarchical taxonomic identification and discovery. Extensive experiments on BIOSCAN-Nova show that TriLoupe achieves the highest joint identification and discovery score with both image queries and DNA queries.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Embodied AI</summary>
      <div class="queue">

    <details class="paper-row" id="link13">
      <summary class="paper-row-summary">
        <span class="queue-index">14</span>
        <span class="paper-row-copy">
          <strong>When Predicting the Environment Hurts Control: Loss Normalization and Target Alignment in Multi-Turn LLM Agents</strong>
          <small>Zihang Yu, Ruitong Liu, Siyuan Li, Junyu Lin, Yuxuan Tian, Xiaocen Liu, Lai Wei</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Agent Training</span>
<span class="topic-tag">Loss Normalization</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.CL</span>
    </div>

        </span>
        <span class="score-pill score-mid">11</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 14 / arXiv:2612.28456</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.28456">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1 moderately: it studies how joint observation prediction affects embodied/interactive control, giving an empirical insight about training multi-turn agents, though it is not a vision-centric spatial understanding paper.</p>
        <p class="abstract">Predicting environment observations alongside actions lets multi-turn LLM agents internalize world dynamics without external simulators, yet it can sharply degrade closed-loop control. We show that whether observation supervision helps or hurts control depends on two factors: loss normalization across asymmetric token lengths and target alignment with executed actions. First, sequence-level token pooling weights observations over actions by their length ratio. When action cross-entropy stays unsaturated, inflated near-orthogonal observation gradients can crowd out action updates through AdamW&#x27;s shared second moments. Second, independently of scalar weights, misaligned or high-surprisal observation targets degrade execution or action legality even after action fitting saturates. In development experiments across ScienceWorld, ALFWorld, and InterCode-SQL, we find that decoupling action and observation averages restores long-observation control and avoids severe reinforcement-learning drift and malformed syntax. Across 1,509 pre-registered sealed tasks, we confirm two key empirical predictions. Pooled loss lowers three-seed ScienceWorld success by 14.05 percentage points, while aligned targets beat same-database mismatches on unseen SQL databases by 4.48 percentage points; three remaining contrasts are non-significant. Our findings suggest that effective joint supervision should pair decoupled token averages with causally aligned observation targets.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Multi-Agent Path Finding</summary>
      <div class="queue">

    <details class="paper-row" id="link14">
      <summary class="paper-row-summary">
        <span class="queue-index">15</span>
        <span class="paper-row-copy">
          <strong>Refit: LLM-Driven Adaptation of MAPF Algorithms to New Agent Models</strong>
          <small>Eyal Weiss, Yulun Zhang, Philip Huang, He Jiang, Jiaoyang Li</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Multi-Agent Path Finding</span>
<span class="topic-tag">Embodied Planning</span>
<span class="topic-tag">LLM-Assisted Algorithm Adaptation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.MA</span>
<span class="category-tag">cs.RO</span>
    </div>

        </span>
        <span class="score-pill score-mid">10</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 15 / arXiv:2612.27557</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.27557">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3: it automates adaptation of MAPF algorithms to new agent models, which is a new embodied/navigation method for a novel agent-setting angle.</p>
        <p class="abstract">Multi-agent path finding (MAPF) algorithms assume agents that occupy one cell, whereas warehouse robots differ in size, occupy several cells and sweep cells as they turn. So far, each new agent model has required adapting the algorithms by hand. In this paper, we present Refit, which automates this adaptation: given an implementation of a MAPF algorithm with one decision function left open and code that models the agents, a large language model (LLM) writes that function inside a fixed evolutionary loop. Refit can in principle build on any MAPF algorithm whose decisions are made by such a function and on any agent model and fleet that the code describes, and the functions it writes can exploit properties of the agents, such as their sizes, that the original algorithm ignores. We applied Refit to several MAPF algorithms and warehouse agent models, one of them held out during development. In every setting, the best planner it produced matches or outperforms the strongest planners available for these agents in success rate, published or adapted by hand; only our tuned hand adaptation of MAPF-LNS2 is stronger, on small fleets. An LLM from a second model family achieves similar success rates per run on average, though lower ones after Refit picks among its runs. Still, these planners leave room for progress: Refit&#x27;s loop is deliberately constrained and costs tens of dollars per adaptation, and a less restricted search with more time, computation and tokens may go further.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">LLM Agents</summary>
      <div class="queue">

    <details class="paper-row" id="link18">
      <summary class="paper-row-summary">
        <span class="queue-index">19</span>
        <span class="paper-row-copy">
          <strong>From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents</strong>
          <small>Hao Zhou (Charlie), Yan Xin (Charlie), Mandar Kulkarni (Charlie), William Xia (Charlie), Eyong Kim (Charlie), Jianzhong (Charlie), Zhang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">LLM Agents</span>
<span class="topic-tag">Memory Selection</span>
<span class="topic-tag">Trajectory Utility</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 19 / arXiv:2612.29081</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.29081">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No close match to criteria 1-4; this is about memory selection for LLM agents, which is adjacent to agents but not specifically embodied spatial intelligence, VLLMs/MLLMs, or vision foundation models.</p>
        <p class="abstract">Memory selection for large language model (LLM) agents hinges on a fundamental question: How should the value of a memory unit be defined? Existing methods often approximate memory value through relevance or novelty, while generative selectors and learned memory policies can require additional training and interaction. A practical observation is that many real-world agents operate repeatedly within bounded workflow domains, naturally accumulating execution histories over time. Motivated by this setting, we take a decision-centric view and define memory value by its query-conditioned contribution to downstream task utility. Based on this definition, we propose a practical trajectory-grounded Value-aware Memory (VAM) estimator, which directly induces a low-overhead Top-K memory selection method without additional learned selectors and rollouts. First, when does the estimated value meaningfully reflect downstream memory contribution? Second, how much trajectory evidence is enough to make the valuation reliable? We answer the first through an average marginal-contribution interpretation, and the second by deriving a Valuation Reliability Assessment (VRA) method to quantify how strongly the available trajectory evidence supports the reliability of the resulting valuation. Experiments on HotpotQA, ALFWorld, and ToolBench demonstrate a favorable performance-cost trade-off across tool use, multi-hop question answering, and interactive decision making. Cross-task evaluation on ALFWorld further shows that values estimated solely from training-task trajectories support effective memory selection for structurally matched, unseen test tasks, without using test-task trajectories for valuation. Additional analyses show that VRA characterizes trajectory-evidence sufficiency for reliable valuation and that VAM progressively improves downstream utility as execution history accumulates.</p>
      </div>
    </details>

      </div>
    </details>

    </details>

  </nav>


  <section class="archive-block">
    <h2>Past ArXiv</h2>
    <div class="archive-links">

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


        <a class="archive-link" href="past_arxiv/2026-11-19.html">
          <span>November 19, 2026</span>
        </a>


        <a class="archive-link" href="past_arxiv/2026-11-18.html">
          <span>November 18, 2026</span>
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
