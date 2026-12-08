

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
      <p class="eyebrow">Daily ArXiv / December 08, 2026</p>
      <h1>Personalized paper radar</h1>
      <p class="hero-copy">
        A focused reading queue selected from today's ArXiv feed, ranked by topic fit,
        novelty, and configured author matches.
      </p>
    </div>
    <div class="metrics">

    <div class="metric">
      <span>Relevant papers</span>
      <strong>15</strong>
    </div>


    <div class="metric">
      <span>Top score</span>
      <strong>17</strong>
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
      <div class="word-cloud"><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">about</span><span class="cloud-word" style="font-size:2.28rem;opacity:0.88;color:color-mix(in srgb, var(--accent-2) 75%, var(--accent))" title="12 mentions">agent</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">candidate</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">capacity</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="7 mentions">category</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">classification</span><span class="cloud-word" style="font-size:1.53rem;opacity:0.68;color:color-mix(in srgb, var(--accent-2) 36%, var(--accent))" title="8 mentions">clinical</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">crop</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">dialogue</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">dynamic</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">error</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">evidence</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">finding</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">fixed</span><span class="cloud-word" style="font-size:1.53rem;opacity:0.68;color:color-mix(in srgb, var(--accent-2) 36%, var(--accent))" title="8 mentions">geometric</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">geometry</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">grounding</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">hash</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">label</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">multimodal</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">multiple</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">natural</span><span class="cloud-word" style="font-size:1.53rem;opacity:0.68;color:color-mix(in srgb, var(--accent-2) 36%, var(--accent))" title="8 mentions">object</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">ontology</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">opportunity</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">pathology</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">pretrained</span><span class="cloud-word" style="font-size:2.11rem;opacity:0.83;color:color-mix(in srgb, var(--accent-2) 66%, var(--accent))" title="11 mentions">privacy</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">prompt</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">query</span><span class="cloud-word" style="font-size:1.53rem;opacity:0.68;color:color-mix(in srgb, var(--accent-2) 36%, var(--accent))" title="8 mentions">question</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">real-world</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="7 mentions">reasoning</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">region</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">rollout</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">sharp</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">spatial</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="6 mentions">teacher</span><span class="cloud-word" style="font-size:1.92rem;opacity:0.78;color:color-mix(in srgb, var(--accent-2) 57%, var(--accent))" title="10 mentions">token</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="7 mentions">user</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="5 mentions">utility</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="7 mentions">video</span><span class="cloud-word" style="font-size:1.53rem;opacity:0.68;color:color-mix(in srgb, var(--accent-2) 36%, var(--accent))" title="8 mentions">vision-language</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="15 mentions">visual</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="7 mentions">world</span></div>
    </article>
    <article class="cloud-card">
      <h3>Past month</h3>
      <div class="word-cloud"><span class="cloud-word" style="font-size:1.68rem;opacity:0.72;color:color-mix(in srgb, var(--accent-2) 44%, var(--accent))" title="80 mentions">action</span><span class="cloud-word" style="font-size:2.74rem;opacity:0.99;color:color-mix(in srgb, var(--accent-2) 98%, var(--accent))" title="163 mentions">agent</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 4%, var(--accent))" title="37 mentions">answer</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 4%, var(--accent))" title="37 mentions">attention</span><span class="cloud-word" style="font-size:1.33rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 26%, var(--accent))" title="59 mentions">camera</span><span class="cloud-word" style="font-size:1.02rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 10%, var(--accent))" title="43 mentions">change</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="46 mentions">control</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="34 mentions">decision</span><span class="cloud-word" style="font-size:1.18rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="51 mentions">dynamic</span><span class="cloud-word" style="font-size:1.10rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="47 mentions">environment</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="34 mentions">error</span><span class="cloud-word" style="font-size:1.52rem;opacity:0.68;color:color-mix(in srgb, var(--accent-2) 36%, var(--accent))" title="70 mentions">evidence</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="40 mentions">execution</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="35 mentions">fine-tuning</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="36 mentions">four</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="36 mentions">future</span><span class="cloud-word" style="font-size:1.62rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 41%, var(--accent))" title="76 mentions">generation</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="39 mentions">geometry</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="46 mentions">inference</span><span class="cloud-word" style="font-size:1.00rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 9%, var(--accent))" title="42 mentions">interaction</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="39 mentions">knowledge</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 4%, var(--accent))" title="37 mentions">label</span><span class="cloud-word" style="font-size:1.33rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 26%, var(--accent))" title="59 mentions">language</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="46 mentions">latent</span><span class="cloud-word" style="font-size:1.57rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 38%, var(--accent))" title="73 mentions">memory</span><span class="cloud-word" style="font-size:1.26rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="55 mentions">motion</span><span class="cloud-word" style="font-size:1.28rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="56 mentions">multimodal</span><span class="cloud-word" style="font-size:1.63rem;opacity:0.71;color:color-mix(in srgb, var(--accent-2) 42%, var(--accent))" title="77 mentions">object</span><span class="cloud-word" style="font-size:1.38rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 29%, var(--accent))" title="62 mentions">observation</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="35 mentions">part</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="35 mentions">perception</span><span class="cloud-word" style="font-size:0.96rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="40 mentions">physical</span><span class="cloud-word" style="font-size:1.22rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="53 mentions">point</span><span class="cloud-word" style="font-size:1.38rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 29%, var(--accent))" title="62 mentions">policy</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="39 mentions">prompt</span><span class="cloud-word" style="font-size:1.00rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 9%, var(--accent))" title="42 mentions">query</span><span class="cloud-word" style="font-size:1.49rem;opacity:0.67;color:color-mix(in srgb, var(--accent-2) 34%, var(--accent))" title="68 mentions">question</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="46 mentions">real</span><span class="cloud-word" style="font-size:1.87rem;opacity:0.77;color:color-mix(in srgb, var(--accent-2) 54%, var(--accent))" title="93 mentions">reasoning</span><span class="cloud-word" style="font-size:1.22rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="53 mentions">reconstruction</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="36 mentions">reference</span><span class="cloud-word" style="font-size:1.16rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 18%, var(--accent))" title="50 mentions">same</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="58 mentions">scene</span><span class="cloud-word" style="font-size:1.60rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 40%, var(--accent))" title="75 mentions">semantic</span><span class="cloud-word" style="font-size:0.87rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="36 mentions">shared</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 5%, var(--accent))" title="38 mentions">skill</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="34 mentions">space</span><span class="cloud-word" style="font-size:1.57rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 38%, var(--accent))" title="73 mentions">spatial</span><span class="cloud-word" style="font-size:1.08rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="46 mentions">step</span><span class="cloud-word" style="font-size:1.06rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="45 mentions">structure</span><span class="cloud-word" style="font-size:1.16rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 18%, var(--accent))" title="50 mentions">supervision</span><span class="cloud-word" style="font-size:1.14rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 17%, var(--accent))" title="49 mentions">support</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 20%, var(--accent))" title="52 mentions">target</span><span class="cloud-word" style="font-size:1.26rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 22%, var(--accent))" title="55 mentions">token</span><span class="cloud-word" style="font-size:1.06rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="45 mentions">trajectory</span><span class="cloud-word" style="font-size:2.42rem;opacity:0.91;color:color-mix(in srgb, var(--accent-2) 82%, var(--accent))" title="135 mentions">video</span><span class="cloud-word" style="font-size:1.38rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 29%, var(--accent))" title="62 mentions">view</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 20%, var(--accent))" title="52 mentions">vision-language</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="166 mentions">visual</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="58 mentions">world</span></div>
    </article>
  </div>


  <h2 class="section-title" id="paper-content">Reading Queue</h2>
  <nav class="category-groups" aria-label="selected papers by category">

    <details class="category-section" open>
      <summary class="category-heading">
        <h3>cs.CV</h3>
        <span>14 papers</span>
      </summary>

    <details class="topic-section" open>
      <summary class="topic-heading">World Models</summary>
      <div class="queue">

    <details class="paper-row" id="link0">
      <summary class="paper-row-summary">
        <span class="queue-index">1</span>
        <span class="paper-row-copy">
          <strong>Denoising Predictive Coding: End-to-End Generative World Models</strong>
          <small>Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">World Models</span>
<span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Generative Modeling</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
<span class="category-tag">cs.RO</span>
    </div>

        </span>
        <span class="score-pill score-high">17</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 1 / arXiv:2612.07941</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07941">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>9</strong></span>
          <span>Novelty <strong>8</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1 and 3 very closely: a new world-model method for embodied navigation/driving that learns representations end-to-end for planning and action.</p>
        <p class="abstract">World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architecture (JEPA): its high-level representation is learned end to end by predictive coding with the denoising loss itself, the error in denoising future latents from past ones. On real-world driving and navigation, DPC improves over a frozen representation and deterministic prediction. DPC-WAM, our World-Action Model trained from scratch on 4,500 hours of robot data, is comparable to recent vision-language-action and world-action models with far fewer parameters.</p>
      </div>
    </details>


    <details class="paper-row" id="link4">
      <summary class="paper-row-summary">
        <span class="queue-index">5</span>
        <span class="paper-row-copy">
          <strong>MaskWM: Object-Centric World Modeling via Mask-Derived Geometry</strong>
          <small>Kyungrae Kang, Hyunuk Shin, Dongwon Kim, Suha Kwak</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">World Models</span>
<span class="topic-tag">Object-Centric Learning</span>
<span class="topic-tag">Physical Reasoning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">14</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 5 / arXiv:2612.07627</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07627">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 closely: it is a new object-centric world-modeling method, which is squarely in embodied AI / simulator-style predictive modeling.</p>
        <p class="abstract">A key question in visual world modeling is how to represent objects to predict their motion and interactions. Many object-centric world models encode geometry implicitly in learned slots or estimate explicit geometric attributes with learned encoders. We introduce MaskWM, an object-centric world model that constructs one state for each tracked object from the masks of a frozen segmentation model. Each state combines explicit 5D geometry computed from the moments of the object&#x27;s mask, capturing center, size, orientation, and elongation, with appearance features pooled within the same mask from a frozen visual encoder. A causal tracker maintains object correspondence across frames, and a Transformer-based dynamics predictor, trained without image reconstruction, autoregressively forecasts per-step changes in geometry and appearance. Compared with the evaluated object-centric world models, MaskWM reduces object-center trajectory error on synthetic and real-world videos, improves foreground mask overlap in future frames, and achieves higher accuracy on predictive questions in physical reasoning benchmarks. Ablations show that mask-derived geometry substantially reduces trajectory error and complements appearance features in physical reasoning.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Vision Foundation Model</summary>
      <div class="queue">

    <details class="paper-row" id="link1">
      <summary class="paper-row-summary">
        <span class="queue-index">2</span>
        <span class="paper-row-copy">
          <strong>An Ontology-Guided Chest CT Foundation Model with Large-Scale Radiology Report Supervision</strong>
          <small>Han Liu, Bogdan Georgescu, Pranjal Sahu, Michael Baumgartner, Ramona Muecke, Ankith Guruprasad, Eli Gibson, Ingo Schmuecking, Sasa Grbic, Dorin Comaniciu</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision Foundation Model</span>
<span class="topic-tag">Medical AI</span>
<span class="topic-tag">Vision-Language Pretraining</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 2 / arXiv:2612.07933</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07933">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 very closely: a medical vision-language foundation model for chest CT with large-scale report supervision and ontology-guided representation learning.</p>
        <p class="abstract">Routine radiology reports offer abundant supervision for medical foundation models (FMs). However, free-text reports vary in wording and structure, while alignment between images and full reports leaves finer clinical detail implicit. We propose a compositional clinical ontology that organizes varied report descriptions into structured clinical knowledge at multiple levels of granularity. The ontology defines shared clinical categories that provide consistent targets for vision-language pretraining. We introduce an ontology agent that constructs this ontology from bottom-up report observations and top-down clinical knowledge and guidelines. Report observations establish the range of clinical properties covered by the reports, while clinical knowledge guides their definitions and category boundaries. The ontology then guides joint alignment of image features with reports, anatomy, findings and attributes to learn a unified image representation. We present a chest CT FM pretrained on about 250K CT images with supervision from 1.7M findings, 1.8M attributes and 12.7M anatomical structures. We evaluate the model on three in-house benchmarks comprising about 41K CT images from lung cancer screening and diagnostic cohorts at multiple institutions, with radiologist annotations and report-derived labels. Our model substantially outperforms existing CT FMs in finding detection and clinical characterization. It also leads the public CT-RATE benchmark under frozen-encoder probing. These results highlight the value of principled ontology design for learning from routine reports and its potential to build medical FMs at scale.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Spatial Understanding</summary>
      <div class="queue">

    <details class="paper-row" id="link2">
      <summary class="paper-row-summary">
        <span class="queue-index">3</span>
        <span class="paper-row-copy">
          <strong>SpatialMem: Object-Level 3D Memory Boosts Spatial Understanding from Monocular Videos</strong>
          <small>You Li, Kaiwen Duan, Lingxi Xie, Pengfei Chen, Xinyue Huo, Jiannan Ge, Sida He, Honggang Qi, Qi Tian</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Spatial Understanding</span>
<span class="topic-tag">3D Memory</span>
<span class="topic-tag">Embodied Question Answering</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 3 / arXiv:2612.07511</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07511">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>9</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1 very closely: it directly targets spatial understanding from monocular videos using object-level 3D memory for embodied spatial reasoning.</p>
        <p class="abstract">Monocular reconstruction can fuse adjacent objects into one 3D candidate or fragment a single object into several candidates. We introduce SpatialMem, which uses cross-view visual evidence to resolve these identity errors and organize objects and their geometric support into a reusable 3D memory. Cross-view refinement separates connected objects and consolidates fragmented instances for explicit spatial programs and learned question answering. A trainable readout integrates object attributes and pooled appearance into a frozen vision-language model. Using up to 300 sampled RGB frames per video, SpatialMem achieves a seven-task average of 65.3% on ReVSI and leads the compared methods in counting, absolute distance, relative distance, and room area. With fixed query programs, the complete refinement pipeline improves counting MRA by 20.9 percentage points over the candidate baseline. Learned readout improves Qwen3-VL-8B exact match by 5.4 and 2.3 percentage points on SQA3D and ScanQA, respectively.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">3D Geometry</summary>
      <div class="queue">

    <details class="paper-row" id="link3">
      <summary class="paper-row-summary">
        <span class="queue-index">4</span>
        <span class="paper-row-copy">
          <strong>Rethinking Efficient Multi-view 3D Geometric Perception by Exploiting Pretrained Registers as Cross-frame Proxies</strong>
          <small>Xuefeng Jiang, Zibin Geng, Yuan Ma, Jia Li, Peijin Jia, Sheng Sun, Wenke Huang, Guoping Pan, Yi Cheng, Yuheng Wang, Liujiang Yan, Ke Wang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">3D Geometry</span>
<span class="topic-tag">Spatial Perception</span>
<span class="topic-tag">Efficient Transformers</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">14</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 4 / arXiv:2612.07812</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07812">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1 very closely: it targets multi-view 3D geometric perception with a new efficiency method that preserves spatial/geometric understanding.</p>
        <p class="abstract">Visual Geometry Grounded Transformer (VGGT) delivers strong Performance across multi-view 3D geometric perception tasks, yet its quadratic global attention overhead hinders efficient inference especially for long sequences. Most of existing training-free methods mitigate this concern by pruning or merging image patch tokens, inevitably losing dense spatial cues and also overlooking the role of pretrained register tokens. Through a fine-grained layer-wise analysis, we unveil a critical insight: The pretrained register tokens of VGGT inherently serve as compact cross-frame proxies, enabling inter-frame information aggregation without dense patch-to-patch interactions. Motivated by this finding, we present VGGT-R, a training-free framework that repurposes register tokens to reduce the global attention overhead of VGGT while preserving its geometric performance. We split the network into an early geometric front-end and a geometric back-end with two tailored strategies. The front-end adopts restricted attention to route cross-frame communication solely via registers, eliminating patch-to-patch interactions and cutting attention computation by about 99%; the back-end uses register-guided token selection to pick informative patch keys and values, retaining all queries and spatial cues for dense prediction. Without explicit token pruning or merging, VGGT-R remains competitive performance against its counterparts over comprehensive geometric tasks across multiple datasets. Specifically, on 7-Scenes, it improves depth estimation and point-cloud reconstruction metrics by up to 16.7% and 28.1%, and also achieves a 3.2x speedup over VGGT given 1,000 input frames. Our code is released at: https://gezbww.github.io/VGGT-R/.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Multimodal LLM</summary>
      <div class="queue">

    <details class="paper-row" id="link5">
      <summary class="paper-row-summary">
        <span class="queue-index">6</span>
        <span class="paper-row-copy">
          <strong>Flux Learns to Write</strong>
          <small>Onkar Susladkar, Tushar Prakash, Kiet A. Nguyen, Adheesh Sunil Juvekar, Tianjiao Yu, Yifan Shen, Sparsh Mittal, Inderjit S Dhillon, Xiaochen Zhao, Ismini Lourentzou</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Multimodal LLM</span>
<span class="topic-tag">Diffusion Transformer</span>
<span class="topic-tag">Unified Understanding &amp; Generation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">13</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 6 / arXiv:2612.06439</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.06439">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2 moderately well: it proposes a unified multimodal diffusion transformer for combined understanding and generation, i.e. a new MLLM-style model.</p>
        <p class="abstract">Multimodal Diffusion Transformers (MM-DiTs) jointly attend to image and text tokens, introducing image-to-text feedback and implicit visually grounded semantics, making them promising for unified understanding and generation. However, existing approaches largely expose this capability only through pixel-level grounding and editing, while their reliance on full-sequence text denoising limits coherent long-range reasoning over jointly grounded visual and textual information. Moreover, weak cross-modal coupling limits visual feedback to textual reasoning, leading to semantic misalignment. We propose UniFlux, which adapts a pretrained MM-DiT for multimodal understanding using block-wise discrete flow matching, for long and coherent multimodal reasoning while preserving its generation prior. We further introduce X-GRPO, a cross-modal reinforcement-learning objective that couples separately normalized text- and image-side advantages through positive-gated multiplicative credit, assigning positive rollout credit only when both reasoning quality and image-regeneration fidelity exceed their respective group baselines. Across eleven understanding and generation benchmarks, UniFlux achieves strong performance, with leading results on multiple benchmarks among the evaluated unified models.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Benchmark &amp; Dataset</summary>
      <div class="queue">

    <details class="paper-row" id="link6">
      <summary class="paper-row-summary">
        <span class="queue-index">7</span>
        <span class="paper-row-copy">
          <strong>EVHW: An RGB-Event Dataset and Benchmark for Roadside Highway Perception Across Lighting Conditions</strong>
          <small>Haidong Wang, Weipeng Hu, Hengxing Cai, Junzhou Chen, Kaifeng Lin, Xiying Li, Xiaogang Xiong, Renxin Zhong</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Benchmark &amp; Dataset</span>
<span class="topic-tag">Event Camera</span>
<span class="topic-tag">Roadside Perception</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">13</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 7 / arXiv:2612.06771</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.06771">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>7</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 in a benchmark-building sense: it introduces a new RGB-Event roadside highway perception dataset and evaluation setup with novel lighting conditions.</p>
        <p class="abstract">Roadside highway vehicle perception requires continuous monitoring across daytime and nighttime conditions. When road lighting is absent, poorly visible vehicle bodies, severe headlight glare, and high-speed motion challenge conventional RGB-based vehicle detection. While event cameras offer high dynamic range and microsecond temporal resolution, existing traffic datasets primarily focus on vehicle-mounted perception or urban roadside monitoring. Real-world benchmarks combining paired RGB-Event sensing, fixed highway viewpoints, and coverage of both lit and unlit nighttime conditions remain limited. To bridge this gap, we present EVHW, a paired roadside RGB-Event dataset and benchmark, collected on two highways in urban and mountainous environments. EVHW covers five operating conditions, including daytime, dusk, and nighttime with and without road lighting. Extensive evaluations across RGB, Event, and multimodal baselines show that while conventional detectors degrade severely in unlit scenes, event-based models achieve remarkable accuracy and cross-site transferability by capturing clean, motion-focused dynamics. The evaluated RGB-Event fusion baselines exhibit wide performance variance across architectures and have yet to consistently surpass the strongest uni-modal models, indicating that further architectural advances are needed to fully unlock dual-modality complementarity. EVHW establishes a testbed for studying illumination robustness, cross-site generalization, and reliable multimodal fusion for roadside highway perception. Dataset is avaliable at: https://haidongwang96.github.io/evhw/</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Medical VLMs</summary>
      <div class="queue">

    <details class="paper-row" id="link7">
      <summary class="paper-row-summary">
        <span class="queue-index">8</span>
        <span class="paper-row-copy">
          <strong>PathoVERA: Learning and Using Visual Evidence for Generalizable Pathology Reasoning</strong>
          <small>Sameer Ambekar, Gexin Huang, Myeongkyun Kang, Beidi Zhao, Zu-hua Gao, Daniel M. Lang, Julia A. Schnabel, Xiaoxiao Li</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Medical VLMs</span>
<span class="topic-tag">Grounding &amp; Evidence Localization</span>
<span class="topic-tag">Pathology AI</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
<span class="category-tag">cs.LG</span>
    </div>

        </span>
        <span class="score-pill score-mid">11</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 8 / arXiv:2612.07869</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07869">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 very closely: a vision-language model paper focused on learning visual evidence and grounding for pathology, with clear applications of vision foundation models.</p>
        <p class="abstract">Pathology vision-language models (VLMs) can answer diagnostic questions accurately while failing to recognize the visual evidence needed to support their predictions. We study this gap through two complementary tasks: localizing tissue regions described in text and recognizing fine-grained morphology in visual question answering. We find that existing models often mislocalize relevant regions and retain substantial question-answering performance even without the image. Increasing decoder capacity offers limited improvement, suggesting that visual learning remains an important bottleneck. To address both failures, we propose PathoVERA, a perception-centered approach to learning and using visual evidence in pathology. First, we adapt the vision encoder with region-level supervised fine-tuning, so that its representations capture both the morphology and the location of the evidence a query refers to. Second, we introduce perception-based reinforcement learning with pathology-specific rewards that also shape how the model reasons about the evidence before answering. Finally, at inference, PathoVERA selects a consensus box across rotated and reflected views for grounding and reasons before answering for VQA, with no labels or parameter updates. Across public pathology grounding and question-answering benchmarks, PathoVERA improves grounding over baselines and shows greater performance gains from the presence of the image in our image-dependence comparisons. Extensive comparisons show that strengthening visual learning improves grounding more than increasing the decoder&#x27;s capacity. The improvements also transfer to out-of-distribution datasets, supporting the value of learning visual evidence for generalizable pathology reasoning.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Vision-Language Models</summary>
      <div class="queue">

    <details class="paper-row" id="link8">
      <summary class="paper-row-summary">
        <span class="queue-index">9</span>
        <span class="paper-row-copy">
          <strong>When the Crop View Becomes Privileged: Length-Routed Teachers for High-Resolution Visual Self-Distillation</strong>
          <small>Jongmok Kim, Junmo Koo, Haemoon Kim, Taehee Kim, Nojun Kwak</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision-Language Models</span>
<span class="topic-tag">Spatial Reasoning</span>
<span class="topic-tag">Self-Distillation</span>
<span class="topic-tag">High-Resolution Vision</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">10</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 9 / arXiv:2612.07441</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07441">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 1: it proposes a new method for improving spatial handling in high-resolution vision-language models via length-routed teacher selection between crop and full-image views.</p>
        <p class="abstract">On-policy self-distillation (OPSD) trains a vision-language model (VLM) without rewards, by letting the same model score the student&#x27;s rollouts token by token from a privileged view of the input. For high-resolution images, a crop of the queried region is a natural privileged view because it removes distracting surroundings, but we hypothesize that it also removes the spatial context some questions need. Consistent with this, we find that a crop teacher on every prompt raises accuracy on questions about one target but lowers it on HR-Bench&#x27;s cross-instance questions. We therefore choose the teacher&#x27;s view per prompt by the student&#x27;s rollout length. Length routing sends the 35% of prompts per batch with the shortest mean rollout to the crop teacher and the rest to the full-image teacher, with no extra forward passes or labels beyond the existing boxes. On Qwen3.5-2B/4B/9B, it outperforms both full-image and crop-only training on the 8-benchmark average (+2.2 / +1.5 / +1.1 over full-image) as well as the public S2VOPD and Vision-OPD checkpoints. In training, long rollouts refer more often to regions outside the crop, and the crop teacher scores these references much lower than the full-image teacher does. Rollout length thus tells, at no extra cost, where the crop teacher can be trusted, and on 4B routing by it outperforms random selection and every other selection rule we tested.</p>
      </div>
    </details>


    <details class="paper-row" id="link13">
      <summary class="paper-row-summary">
        <span class="queue-index">14</span>
        <span class="paper-row-copy">
          <strong>CABLE: Calibrating Cascaded Binary Verification for Zero-Shot Image Classification</strong>
          <small>Tianrui Wang, Pei Ke, Ziyi Wang, Kerui Tao, Bing Su, Haipeng Li, Bing Zeng</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision-Language Models</span>
<span class="topic-tag">Zero-Shot Classification</span>
<span class="topic-tag">Calibration</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">8</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 14 / arXiv:2612.07359</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07359">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>4</strong></span>
          <span>Novelty <strong>4</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Weak match to criterion 2 only in the sense that it uses a VLM for zero-shot classification, but it is not introducing a new VLLM/MLLM.</p>
        <p class="abstract">Zero-shot image classification aims to recognize the category label of images without task-specific labeled data. Most of the existing methods directly select the correct category from a large label space, which remains challenging particularly when candidate categories are semantically similar. Even strong vision-language models (VLMs) are prone to inter-class confusion. While some recent methods tend to decompose multi-category classification into per-candidate binary verification, the YES/NO logits elicited by independent queries do not share a common probability space across categories, hindering reliable score aggregation and final classification. To address this challenge, we introduce CABLE, a simple yet effective framework that utilizes calibrated cascaded binary verification without additional model training. This framework first adopts CLIP to narrow the candidate categories, and then queries a VLM to verify each candidate in a cascaded manner, yielding YES and NO probabilities for every category-specific binary decision. Then, CABLE fits category-wise calibration curves to the cascade outputs and adjusts verification probabilities relative to category-specific baselines, thereby aligning scores across binary classification tasks. The calibrated scores are subsequently fused with CLIP matching probabilities to determine the final classification result. Experiments across multiple datasets demonstrate that CABLE achieves higher mean classification accuracy than the compared zero-shot methods and generalizes across visual domains and model combinations.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Video-Language Generation</summary>
      <div class="queue">

    <details class="paper-row" id="link9">
      <summary class="paper-row-summary">
        <span class="queue-index">10</span>
        <span class="paper-row-copy">
          <strong>TimelyAD: Audio Description Generation with Spoken-Time Awareness</strong>
          <small>Balaji Darur, Divy Kala, Amanmeet Garg, Makarand Tapaswi</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Video-Language Generation</span>
<span class="topic-tag">Temporal Reasoning</span>
<span class="topic-tag">Accessibility AI</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">10</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 10 / arXiv:2612.06481</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.06481">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 very closely: a vision-language application for audio description generation with a strong temporal-awareness twist, but it is not primarily a new VLLM/MLLM architecture.</p>
        <p class="abstract">Audio descriptions (ADs) let blind and low vision audiences follow a film by narrating what is on screen in the pauses between dialogue. A good AD is not only accurate, but is also well placed. It is heard close to the moment it describes, and ends before the next dialogue line begins. Until recently, most methods assumed knowledge of when each AD is spoken and saw only a few seconds of video around it. Instead, professional describers decide when each description is spoken, and what is described with a sense of how long it takes to say. We present TimelyAD, a model that writes all the ADs of a few minute video in a single sequence while keeping the full video, its timestamped dialogue, and the earlier ADs in context. Thus, it jointly decides what to describe, when to speak, and how to say it in the available time. TimelyAD achieves time awareness by predicting special time budget tokens that estimate the time to next dialogue before every AD word. While other methods trade off talking over dialogue against speaking less, TimelyAD strikes the best balance between the two. The time constraint also improves AD content for both segment and video level evaluation and TimelyAD sets a new state of the art on CMD AD and REFRAMED, achieves the best zero shot results on MAD Eval, and is competitive with proprietary frontier models on MTG AD.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Medical AI</summary>
      <div class="queue">

    <details class="paper-row" id="link10">
      <summary class="paper-row-summary">
        <span class="queue-index">11</span>
        <span class="paper-row-copy">
          <strong>Language-driven quantification of tumor-infiltrating lymphocytes in breast cancer whole-slide images</strong>
          <small>Michelle Stegeman, Fr\&#x27;ed\&#x27;erique Meeuwsen, Enrico Munari, Giuseppe Bogina, Mieke van Bockstal, Esther H. Lips, Jeroen van der Laak, Francesco Ciompi</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Medical AI</span>
<span class="topic-tag">Vision-Language Models</span>
<span class="topic-tag">Biomarker Quantification</span>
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
          <span>Paper 11 / arXiv:2612.07604</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07604">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>4</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2 only indirectly: it leverages a pretrained vision-language model for pathology scoring, but does not present a new VLLM/MLLM.</p>
        <p class="abstract">Vision-language models enable image analysis through natural language prompts. Here, we developed a framework that converts digital pathology image-text similarity from a pretrained vision-language model into a continuous biomarker score using a small annotated development dataset to select natural language prompts and similarity thresholds, without fine-tuning the model or training a downstream predictor. We evaluated the framework using tumor-infiltrating lymphocyte (TIL) quantification in breast cancer across 1,140 whole-slide images from triple-negative breast cancer (TNBC) and human epidermal growth factor receptor 2 (HER2)-positive breast cancer, including 82 images with pathologist-assigned visual TIL scores for framework configuration and 1,058 images from external cohorts for validation. Prompt-derived TIL scores showed performance within the range of three previously reported supervised TIL quantification methods and moderate to strong correlations with pathologist visual TIL scores (Spearman $\rho$ = 0.70-0.75). Associations with pathological complete response after neoadjuvant therapy were cohort- and subtype-dependent, with associations observed in both TNBC and HER2-positive biopsy cohorts. In 569 TNBC surgical resections, median-dichotomized prompt-derived scores stratified groups with significantly different overall survival (log-rank p = 0.012). These findings demonstrate that pretrained vision-language representations can support quantitative TIL assessment and provide a framework that could be explored for other quantitative biomarkers.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Image Restoration</summary>
      <div class="queue">

    <details class="paper-row" id="link11">
      <summary class="paper-row-summary">
        <span class="queue-index">12</span>
        <span class="paper-row-copy">
          <strong>SHARP: A Self-Improving Hyperspectral Agent for Restoration and Planning</strong>
          <small>Zhehui Wu, Yong Chen, He Huang, Yu Sheng, Wei He, Naoto Yokoya</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Image Restoration</span>
<span class="topic-tag">Agentic Planning</span>
<span class="topic-tag">Hyperspectral Imaging</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 12 / arXiv:2612.07138</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07138">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Only weakly related to criterion 3 in the broader embodied/agent sense: it proposes a self-improving restoration agent, but not for embodied spatial intelligence.</p>
        <p class="abstract">Hyperspectral images (HSIs) often suffer from diverse composite degradations during acquisition, which challenge restoration methods with fixed capabilities. Cascaded task-specific models accumulate errors, while all-in-one models suffer from interference among degradations in shared parameters. In this work, we propose SHARP, a self-improving HSI restoration agent that grows by filling its measured capability gaps. By evaluating the spatial and spectral quality of its restoration tools, SHARP locates coverage gaps where its tools perform worst and decision gaps where it overlooks suitable tools. For coverage gaps, a coding agent constructs base tools, spatial-spectral coordinators that fuse tool outputs across locations and bands, and adapters that make tool chains compatible. SHARP records new tools once they pass staged admission. To use these tools under user requirements such as spectral fidelity and efficiency, we build a shared decision model that performs pre-execution planning and post-execution assessment without clean references. The model is retrained when selection regret reveals a decision gap. Experiments on natural and remote sensing HSIs show that SHARP outperforms state-of-the-art all-in-one models and restoration agents, while demonstrating generalization and real-world applicability. Code is available at https://github.com/ZhehuiWu/SHARP.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Neural Representation</summary>
      <div class="queue">

    <details class="paper-row" id="link12">
      <summary class="paper-row-summary">
        <span class="queue-index">13</span>
        <span class="paper-row-copy">
          <strong>RIM-Hash: Retrievable Information Maximization Based Multiresolution Hash Encoding for Efficient Signal Fitting</strong>
          <small>Linfeng Ye, Zhixiang Chi, Wenbo Yang, Wei Zhang, Guang Li, Zhao Li, Takahiro Ogawa, Miki Haseyama, Zhou Wang, En-Hui Yang, Konstantinos N. Plataniotis</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Neural Representation</span>
<span class="topic-tag">Hash Encoding</span>
<span class="topic-tag">Efficient Image Fitting</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.GR</span>
<span class="category-tag">cs.LG</span>
    </div>

        </span>
        <span class="score-pill score-low">9</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 13 / arXiv:2612.07147</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.07147">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 loosely: it improves a neural signal representation / encoding method with clear vision applications, but it is not a vision foundation model paper.</p>
        <p class="abstract">Multiresolution hash encodings, popularized by Instant-NGP, provide fast and compact implicit neural representations. However, their layout is data-agnostic, level resolutions follow a fixed geometric schedule, and every spatial location accesses the hash tables identically. This uniform capacity allocation is mismatched to natural signals, whose information varies sharply across space and frequency. Consequently, it wastes capacity on low-information regions while inducing hash collisions in information-dense ones. To improve the efficiency of the multiresolution hash encoding, we recast its layout design as a Retrievable Information Maximization (RIM) problem. Specifically, for a given hash-table size, RIM selects the layout that maximizes the information that remains retrievable after hash collisions. The resulting encoder, RIM-Hash, routes low-information blocks to lightweight fallback features and concentrates hash capacity where information is both present and recoverable. Across benchmarks involving 2D images and 3D signed-distance fields, RIM-Hash consistently achieves a better parameter-fidelity trade-off than strong hash-grid baselines. On Tokyo, RIM-Hash achieves fidelity comparable to the prior state-of-the-art method using only 11.43% of its parameters, while on Girl it improves PSNR by 12.43 dB at a comparable parameter scale.</p>
      </div>
    </details>

      </div>
    </details>

    </details>


    <details class="category-section" open>
      <summary class="category-heading">
        <h3>cs.AI</h3>
        <span>1 paper</span>
      </summary>

    <details class="topic-section" open>
      <summary class="topic-heading">Multi-Agent Benchmark</summary>
      <div class="queue">

    <details class="paper-row" id="link14">
      <summary class="paper-row-summary">
        <span class="queue-index">15</span>
        <span class="paper-row-copy">
          <strong>AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems</strong>
          <small>Jasper Burns, Batu El, Mete Erdogan, Fan Nie, Mykel J. Kochenderfer, James Zou, Aneesh Pappu</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Multi-Agent Benchmark</span>
<span class="topic-tag">Privacy-Utility Tradeoff</span>
<span class="topic-tag">LLM Agents</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.AI</span>
<span class="category-tag">cs.MA</span>
    </div>

        </span>
        <span class="score-pill score-low">8</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 15 / arXiv:2612.06945</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.06945">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3 only loosely: it is a benchmark for multi-agent privacy/utility tradeoffs, but not an embodied AI or simulator-related benchmark.</p>
        <p class="abstract">AI agents increasingly act on behalf of people and will soon interact with agents acting for others. Two such agents can find opportunities that neither person knew to look for, but only by disclosing private facts before they know which ones are relevant. Previous work on agentic privacy evaluates disclosure in specific tasks known in advance, so it remains unclear how agents trade privacy for utility when the opportunity itself must be discovered in conversation. We introduce AgentMixerBench, a benchmark that simulates a mixer where agents meet on behalf of their users to find opportunities between them. Across 3,509 conversations and 14 models, we first show that different models make different privacy-utility tradeoffs: when users state no privacy preference, some find fewer than half of the opportunities, while others irrelevantly disclose up to 21% of the facts they hold. Surprisingly, newer model releases do not meaningfully improve these tradeoffs, whereas larger models within the same generation do. Second, models are much more responsive to prompts steering them toward privacy than toward utility: the median model cuts 75% of its irrelevant disclosure when its user prefers privacy, but finds only 22% of the opportunities it missed when its user prefers utility. Which models are Pareto-optimal depends on the user&#x27;s privacy preference: Muse Spark 1.3 is Pareto-optimal under a preference for privacy but not for utility, and GPT-6 Luna the reverse. Finally, multi-agent privacy is relational: in all models tested, an agent discloses more irrelevant facts when its partner&#x27;s user prefers utility, even if its own user prefers privacy. Our results suggest that privacy-utility tradeoffs will depend less on newer model releases than on the model providers and model sizes that people choose, the privacy preferences they give their agents, and the privacy behavior of the agents they meet.</p>
      </div>
    </details>

      </div>
    </details>

    </details>

  </nav>


  <section class="archive-block">
    <h2>Past ArXiv</h2>
    <div class="archive-links">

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
