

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
      <p class="eyebrow">Daily ArXiv / December 10, 2026</p>
      <h1>Personalized paper radar</h1>
      <p class="hero-copy">
        A focused reading queue selected from today's ArXiv feed, ranked by topic fit,
        novelty, and configured author matches.
      </p>
    </div>
    <div class="metrics">

    <div class="metric">
      <span>Relevant papers</span>
      <strong>11</strong>
    </div>


    <div class="metric">
      <span>Top score</span>
      <strong>15</strong>
    </div>


    <div class="metric">
      <span>Average score</span>
      <strong>12.0</strong>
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
      <div class="word-cloud"><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">backbone</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">budget</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">combine</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">error</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">event</span><span class="cloud-word" style="font-size:1.41rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 30%, var(--accent))" title="7 mentions">evidence</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">failure</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">frame</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">frozen</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">generator</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">geometry</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">head</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">interaction</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">language</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">later</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">mean</span><span class="cloud-word" style="font-size:1.58rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 39%, var(--accent))" title="8 mentions">memory</span><span class="cloud-word" style="font-size:1.41rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 30%, var(--accent))" title="7 mentions">mllm</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">motion</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="17 mentions">object</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">observation</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">participant</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">perceptual</span><span class="cloud-word" style="font-size:2.16rem;opacity:0.84;color:color-mix(in srgb, var(--accent-2) 69%, var(--accent))" title="12 mentions">point</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">pose</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">preserving</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">reasoning</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">reconstruction</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">reduce</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">same</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">selection</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">shared</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">stream</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">streaming</span><span class="cloud-word" style="font-size:1.23rem;opacity:0.61;color:color-mix(in srgb, var(--accent-2) 21%, var(--accent))" title="6 mentions">temporal</span><span class="cloud-word" style="font-size:2.03rem;opacity:0.81;color:color-mix(in srgb, var(--accent-2) 62%, var(--accent))" title="11 mentions">token</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">training-free</span><span class="cloud-word" style="font-size:1.41rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 30%, var(--accent))" title="7 mentions">tree</span><span class="cloud-word" style="font-size:1.04rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="5 mentions">twin</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">understanding</span><span class="cloud-word" style="font-size:2.54rem;opacity:0.94;color:color-mix(in srgb, var(--accent-2) 88%, var(--accent))" title="15 mentions">video</span><span class="cloud-word" style="font-size:1.74rem;opacity:0.74;color:color-mix(in srgb, var(--accent-2) 47%, var(--accent))" title="9 mentions">view</span><span class="cloud-word" style="font-size:1.89rem;opacity:0.77;color:color-mix(in srgb, var(--accent-2) 55%, var(--accent))" title="10 mentions">visual</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">wildtrack</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="4 mentions">write</span></div>
    </article>
    <article class="cloud-card">
      <h3>Past month</h3>
      <div class="word-cloud"><span class="cloud-word" style="font-size:1.61rem;opacity:0.7;color:color-mix(in srgb, var(--accent-2) 41%, var(--accent))" title="80 mentions">action</span><span class="cloud-word" style="font-size:2.64rem;opacity:0.97;color:color-mix(in srgb, var(--accent-2) 93%, var(--accent))" title="163 mentions">agent</span><span class="cloud-word" style="font-size:0.86rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="38 mentions">answer</span><span class="cloud-word" style="font-size:0.86rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="38 mentions">attention</span><span class="cloud-word" style="font-size:1.27rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="59 mentions">camera</span><span class="cloud-word" style="font-size:1.03rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="46 mentions">change</span><span class="cloud-word" style="font-size:1.09rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="49 mentions">control</span><span class="cloud-word" style="font-size:1.13rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="51 mentions">dynamic</span><span class="cloud-word" style="font-size:1.05rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="47 mentions">environment</span><span class="cloud-word" style="font-size:0.86rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="38 mentions">error</span><span class="cloud-word" style="font-size:1.56rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 38%, var(--accent))" title="77 mentions">evidence</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 4%, var(--accent))" title="40 mentions">execution</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="37 mentions">four</span><span class="cloud-word" style="font-size:0.86rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="38 mentions">frame</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="37 mentions">future</span><span class="cloud-word" style="font-size:1.56rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 38%, var(--accent))" title="77 mentions">generation</span><span class="cloud-word" style="font-size:0.97rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 8%, var(--accent))" title="43 mentions">geometry</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="48 mentions">inference</span><span class="cloud-word" style="font-size:1.03rem;opacity:0.55;color:color-mix(in srgb, var(--accent-2) 11%, var(--accent))" title="46 mentions">interaction</span><span class="cloud-word" style="font-size:0.89rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 3%, var(--accent))" title="39 mentions">knowledge</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="37 mentions">label</span><span class="cloud-word" style="font-size:1.36rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 28%, var(--accent))" title="64 mentions">language</span><span class="cloud-word" style="font-size:1.09rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 14%, var(--accent))" title="49 mentions">latent</span><span class="cloud-word" style="font-size:1.63rem;opacity:0.71;color:color-mix(in srgb, var(--accent-2) 41%, var(--accent))" title="81 mentions">memory</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="37 mentions">mllm</span><span class="cloud-word" style="font-size:1.27rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="59 mentions">motion</span><span class="cloud-word" style="font-size:1.27rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="59 mentions">multimodal</span><span class="cloud-word" style="font-size:1.81rem;opacity:0.75;color:color-mix(in srgb, var(--accent-2) 51%, var(--accent))" title="94 mentions">object</span><span class="cloud-word" style="font-size:1.41rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 30%, var(--accent))" title="67 mentions">observation</span><span class="cloud-word" style="font-size:0.82rem;opacity:0.5;color:color-mix(in srgb, var(--accent-2) 0%, var(--accent))" title="36 mentions">perception</span><span class="cloud-word" style="font-size:0.93rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 6%, var(--accent))" title="41 mentions">physical</span><span class="cloud-word" style="font-size:1.37rem;opacity:0.64;color:color-mix(in srgb, var(--accent-2) 28%, var(--accent))" title="65 mentions">point</span><span class="cloud-word" style="font-size:1.32rem;opacity:0.63;color:color-mix(in srgb, var(--accent-2) 26%, var(--accent))" title="62 mentions">policy</span><span class="cloud-word" style="font-size:0.91rem;opacity:0.52;color:color-mix(in srgb, var(--accent-2) 4%, var(--accent))" title="40 mentions">prompt</span><span class="cloud-word" style="font-size:0.99rem;opacity:0.54;color:color-mix(in srgb, var(--accent-2) 9%, var(--accent))" title="44 mentions">query</span><span class="cloud-word" style="font-size:1.42rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 31%, var(--accent))" title="68 mentions">question</span><span class="cloud-word" style="font-size:1.05rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="47 mentions">real</span><span class="cloud-word" style="font-size:1.87rem;opacity:0.77;color:color-mix(in srgb, var(--accent-2) 54%, var(--accent))" title="98 mentions">reasoning</span><span class="cloud-word" style="font-size:1.27rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="59 mentions">reconstruction</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="37 mentions">reference</span><span class="cloud-word" style="font-size:1.20rem;opacity:0.6;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="55 mentions">same</span><span class="cloud-word" style="font-size:1.27rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 23%, var(--accent))" title="59 mentions">scene</span><span class="cloud-word" style="font-size:1.56rem;opacity:0.69;color:color-mix(in srgb, var(--accent-2) 38%, var(--accent))" title="77 mentions">semantic</span><span class="cloud-word" style="font-size:0.95rem;opacity:0.53;color:color-mix(in srgb, var(--accent-2) 7%, var(--accent))" title="42 mentions">shared</span><span class="cloud-word" style="font-size:0.86rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="38 mentions">skill</span><span class="cloud-word" style="font-size:0.84rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 1%, var(--accent))" title="37 mentions">space</span><span class="cloud-word" style="font-size:1.53rem;opacity:0.68;color:color-mix(in srgb, var(--accent-2) 37%, var(--accent))" title="75 mentions">spatial</span><span class="cloud-word" style="font-size:1.05rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="47 mentions">step</span><span class="cloud-word" style="font-size:1.05rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 12%, var(--accent))" title="47 mentions">structure</span><span class="cloud-word" style="font-size:1.11rem;opacity:0.57;color:color-mix(in srgb, var(--accent-2) 15%, var(--accent))" title="50 mentions">supervision</span><span class="cloud-word" style="font-size:1.13rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 16%, var(--accent))" title="51 mentions">support</span><span class="cloud-word" style="font-size:1.18rem;opacity:0.59;color:color-mix(in srgb, var(--accent-2) 19%, var(--accent))" title="54 mentions">target</span><span class="cloud-word" style="font-size:0.86rem;opacity:0.51;color:color-mix(in srgb, var(--accent-2) 2%, var(--accent))" title="38 mentions">temporal</span><span class="cloud-word" style="font-size:1.39rem;opacity:0.65;color:color-mix(in srgb, var(--accent-2) 29%, var(--accent))" title="66 mentions">token</span><span class="cloud-word" style="font-size:1.07rem;opacity:0.56;color:color-mix(in srgb, var(--accent-2) 13%, var(--accent))" title="48 mentions">trajectory</span><span class="cloud-word" style="font-size:2.50rem;opacity:0.93;color:color-mix(in srgb, var(--accent-2) 86%, var(--accent))" title="150 mentions">video</span><span class="cloud-word" style="font-size:1.47rem;opacity:0.67;color:color-mix(in srgb, var(--accent-2) 33%, var(--accent))" title="71 mentions">view</span><span class="cloud-word" style="font-size:1.15rem;opacity:0.58;color:color-mix(in srgb, var(--accent-2) 17%, var(--accent))" title="52 mentions">vision-language</span><span class="cloud-word" style="font-size:2.77rem;opacity:1.0;color:color-mix(in srgb, var(--accent-2) 100%, var(--accent))" title="176 mentions">visual</span><span class="cloud-word" style="font-size:1.31rem;opacity:0.62;color:color-mix(in srgb, var(--accent-2) 25%, var(--accent))" title="61 mentions">world</span></div>
    </article>
  </div>


  <h2 class="section-title" id="paper-content">Reading Queue</h2>
  <nav class="category-groups" aria-label="selected papers by category">

    <details class="category-section" open>
      <summary class="category-heading">
        <h3>cs.CV</h3>
        <span>11 papers</span>
      </summary>

    <details class="topic-section" open>
      <summary class="topic-heading">3D Tracking</summary>
      <div class="queue">

    <details class="paper-row" id="link0">
      <summary class="paper-row-summary">
        <span class="queue-index">1</span>
        <span class="paper-row-copy">
          <strong>WildTrack3D: Metric 3D Tracking in the Wild</strong>
          <small>Weikai Huang, Jieyu Zhang, Sijun Li, Bowen Wen, Baicheng Wu, Gehao Zhang, Bharath Hariharan, Zhongzheng Ren, Ranjay Krishna</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">3D Tracking</span>
<span class="topic-tag">Benchmark &amp; Dataset</span>
<span class="topic-tag">Promptable Vision</span>
<span class="topic-tag">Temporal Geometry</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 1 / arXiv:2612.12963</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.12963">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>8</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3: it introduces a new benchmark/dataset and method for promptable in-the-wild 3D object tracking.</p>
        <p class="abstract">To understand the physical world, vision models must reason about objects not just as they appear in individual 2D frames, but as they persist and evolve through 3D space and time. Although it is possible today to track 3D objects by combining 2D tracking methods with single-frame 3D detection, independently estimating geometry in each frame fails to exploit information accumulated across observations. We introduce WildTrack3D, a model for promptable in-the-wild 3D object tracking that maintains both object identity and geometric information over time. WildTrack3D combines a promptable video tracker with a depth-anchored 3D prediction head and an object-centric 3D memory of earlier frames, which keeps the predicted boxes consistent over time. To support training across diverse objects and motion patterns, we introduce WildTrack3D-2M, a collection of 238K videos and 2.29M object tracks from fourteen sources, including four newly constructed datasets. WildTrack3D substantially outperforms the strongest baseline, a promptable 2D tracker whose masks are lifted to 3D boxes with depth in every frame, achieving 37.4 vs. 26.6 3D AUC with depth input on evaluation datasets drawn from training domains and 49.0 vs. 30.5 on datasets excluded from video training. We will release our code, models, and the newly constructed datasets.</p>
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
          <strong>Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models</strong>
          <small>Byungjun Kim, Hyunsoo Cha, Shengze Wang, Alex Trevithick, Shalini De Mello, Hanbyul Joo</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Embodied AI</span>
<span class="topic-tag">Video World Models</span>
<span class="topic-tag">Digital Twins</span>
<span class="topic-tag">Multi-Agent Interaction</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-high">15</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 2 / arXiv:2612.13701</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.13701">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>7</strong></span>
          <span>Novelty <strong>8</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3: it is an embodied/multi-agent video world model with a persistent shared digital twin state for consistent interaction across views.</p>
        <p class="abstract">When several people act in a shared virtual world, a change made by one must persist after it leaves view and appear to everyone who looks later. Video generators can synthesize realistic interactions, but maintaining the resulting object states across views and over time remains difficult. We introduce Twin-in-the-Loop, which couples a video generator with a shared digital twin: the generator produces interactions, and the twin stores the resulting object poses. Given renders of the twin and the participants&#x27; body motions, the generator jointly produces the two participants&#x27; egocentric views. Recovering shared object states from partial views requires linking the generated observations to the same object geometry. Our geometry interpreter predicts object IDs, NOCS maps, and depth to establish correspondences between generated pixels and the twin&#x27;s known geometry. We combine these correspondences across views to recover object poses, which update the twin and condition later views through its renders. We construct two-person interaction data with synchronized egocentric videos and ground-truth object states for training and evaluation. Our experiments show that updating the twin from generated video makes later views more consistent with object changes made by another participant. Our demonstrations in rooms reconstructed from real captures show how video generation and persistent shared state can support worlds that evolve through participants&#x27; interactions.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Multimodal Benchmark</summary>
      <div class="queue">

    <details class="paper-row" id="link2">
      <summary class="paper-row-summary">
        <span class="queue-index">3</span>
        <span class="paper-row-copy">
          <strong>Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models</strong>
          <small>Fan Gao, Yahui Liu, Zhaoxing Zhang, Jiyang Qi, Jiahui Yang, Dongjia Zhao, Chunsheng Shi, Chao Yuan, Cheng Chen, Mu Chuan</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Multimodal Benchmark</span>
<span class="topic-tag">Perception-Reasoning Gap</span>
<span class="topic-tag">Self-Alignment</span>
<span class="topic-tag">Vision-Language Evaluation</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
    </div>

        </span>
        <span class="score-pill score-high">14</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 3 / arXiv:2612.13392</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.13392">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>7</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3: it builds a new benchmark for real-world multimodal reasoning and proposes a self-alignment method to reduce perception failures.</p>
        <p class="abstract">Recent multimodal large language models (MLLMs) can solve Olympiad-level reasoning problems from clean images yet struggle to read basic symbols and spatial relations in human-legible photographs. We term this mismatch between advanced reasoning and fragile visual perception the Perception-Reasoning Imbalance. To investigate this imbalance, we introduce Homework in the Wild (HIW-100), a benchmark comprising 100 homework problem groups that pair naturally captured student photographs with corresponding digital versions. Across 15 frontier MLLMs, accuracy drops by 21.0-60.0 percentage points on photographs, with a mean drop of 33.9 points. Extended reasoning, using token budgets up to 96K or provider-specific maximum reasoning settings, does not close this gap: the best observed wild-image accuracy is 69.0%, and some models regress by up to 13.0 points. Error analysis identifies perceptual errors in 87.8% of 288 audited clean-correct/wild-incorrect responses, involving glyph recognition, spatial relation binding, and separation of printed content from student annotations. Attention analysis, together with image rotation correction and handwriting removal, provides further evidence for these perceptual failures. Motivated by these findings, we develop a self-alignment method that trains a model on its own verified clean-image solutions paired with synthetically degraded views. This approach improves wild accuracy by 7.0-9.0 points and reduces the clean-wild gap by 23.7%-31.6%, alongside a 2-3-point decline in clean-image accuracy. Together, our benchmark, diagnostic analyses, and self-alignment method provide a systematic approach to identifying and reducing perceptual failures in real-world multimodal reasoning.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Streaming Video Understanding</summary>
      <div class="queue">

    <details class="paper-row" id="link3">
      <summary class="paper-row-summary">
        <span class="queue-index">4</span>
        <span class="paper-row-copy">
          <strong>REVIVE: REVisable Inference-time Visual Event Memory for Streaming Video Understanding</strong>
          <small>Dezhen Wang, Yu Wang</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Streaming Video Understanding</span>
<span class="topic-tag">MLLM Memory</span>
<span class="topic-tag">Long-Context Inference</span>
<span class="topic-tag">Video Reasoning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">13</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 4 / arXiv:2612.12422</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.12422">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2: it introduces a training-free memory controller for streaming video understanding in frozen MLLMs.</p>
        <p class="abstract">Streaming video understanding requires models to answer queries at arbitrary times from an ever-growing observed prefix under bounded memory and unknown future queries. Existing training-free controllers limit memory growth by evicting, merging, or summarizing visual tokens, but these irreversible operations prevent later evidence from correcting early event boundaries and linkages. The problem is acute near emerging boundaries, where transient changes, recurring objects, and delayed cues make early assignments uncertain. We call this Premature Memory Commitment (PMC). To address this problem, we propose REVIVE, a training-free controller that represents the history of a frozen MLLM as a versioned, revisable event belief state. A Provisional Event Ledger retains recent evidence for direct querying, while Versioned Event Subspace Memory compresses older evidence into event-local subspaces supporting bounded move, split, merge, and reopen operations. Source-linked boundary witnesses retain traceability, and revision-risk allocation directs fixed token and rank budgets toward unstable events. Across Qwen2.5-VL-7B, Qwen3-VL-4B, and LLaVA-OneVision-7B, REVIVE achieves the best StreamingBench score and OVO Real-Time/Backward mean for every backbone. At the same 6K-token budget, it outperforms HERMES by 1.16-3.32% and 1.70-5.08%, respectively. Capacity-matched ablations show that revision improves OVO Backward Tracing by 2.62 points and reduces residual revision regret from 18 to 7 points. These results highlight REVIVE&#x27;s potential for robust long-horizon streaming video understanding under fixed memory by preserving both evidence and its organizational revisability.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">MLLMs</summary>
      <div class="queue">

    <details class="paper-row" id="link4">
      <summary class="paper-row-summary">
        <span class="queue-index">5</span>
        <span class="paper-row-copy">
          <strong>Bigger Is Not Better: Inverse Scaling and Arbitration Failure in Counterfactual Visual Grounding</strong>
          <small>Fabian Grob, Sanghwan Kim, Cordelia Schmid, Zeynep Akata</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">MLLMs</span>
<span class="topic-tag">Visual Grounding</span>
<span class="topic-tag">Interpretability</span>
<span class="topic-tag">Language-Prior Bias</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">13</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 5 / arXiv:2612.12852</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.12852">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>7</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2: it studies MLLM failure modes in counterfactual visual grounding and proposes a new visual arbitration mechanism.</p>
        <p class="abstract">Images that violate everyday semantic expectations, such as a dog with five legs, expose a limitation of multimodal large language models (MLLMs): they may rely more on learned priors than on the visual evidence itself. We ask when such failures worsen, why they arise, and how to mitigate them. Across six MLLM families and three counterfactual visual grounding benchmarks, language-prior bias grows with model size on VAB and ViLP and does not shrink on VLind-OE (when). Linear probing reveals that visual information is faithfully encoded throughout the LLM backbone, yet the model fails to act on it, reflecting an arbitration failure rather than a perceptual one. Further analysis suggests that language priors are shaped in the early layers, before visual signals integrate in the middle of the network, so the imbalance is best addressed at the first LLM layers (why). We propose Visual Arbitration for MLLMs (VisArb), where a sparse autoencoder (SAE) is inserted between the vision backbone and the MLP connector, replacing dense feature maps with sparse, concept-aligned representations that are legible to the arbitration mechanism from the first LLM layer onward (how). VisArb substantially improves counterfactual conflict recognition and reduces language-prior dominance on LLaVA-1.5 13B (VLind-Bench S_CB 0.35 to 0.67, S_LP 0.24 to 0.46) while preserving performance on standard VQA benchmarks.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">3D Reconstruction</summary>
      <div class="queue">

    <details class="paper-row" id="link5">
      <summary class="paper-row-summary">
        <span class="queue-index">6</span>
        <span class="paper-row-copy">
          <strong>TAP3R: Temporal Annealing of Pacing for Recurrent 3D Reconstruction</strong>
          <small>Yichuan Deng, Mohan Cao, Xiuyuan Wu, Wenqi Wang, Huayu Wang, Yuguang Li, Zixuan Liu, Linda Shapiro</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">3D Reconstruction</span>
<span class="topic-tag">Streaming Perception</span>
<span class="topic-tag">Recurrent Models</span>
<span class="topic-tag">Geometric Memory</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
<span class="category-tag">cs.AI</span>
<span class="category-tag">cs.LG</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 6 / arXiv:2612.12180</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.12180">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3: it is a new method for streaming 3D reconstruction with recurrent memory updates and long-horizon geometric consistency.</p>
        <p class="abstract">Streaming 3D reconstruction requires recurrent models to integrate new observations while retaining geometric information from earlier frames. Repeated strong updates to a fixed-size latent state can erode this accumulated evidence, leading to trajectory drift over long sequences. We find that the preferred memory write rate decreases with sequence horizon, and that its overall magnitude matters more than its allocation across tokens on long indoor streams. Motivated by these findings, we introduce TAP3R, a training-free streaming reconstruction method with slow and fast recurrent states. A calibrated temporal write rate annealing schedule reduces the slow state&#x27;s write rate as observations accumulate to preserve geometric context, while a discrepancy-adaptive fast state tracks local motion. Gated pose fusion combines fast relative motion with the slow-state pose reference to maintain global consistency and accurate local tracking. Both states share a frozen backbone but are updated independently. The annealing schedule can also control the mean write rate of existing adaptive gates while preserving their token-wise ordering. On held-out ScanNet++ at 60 fps and 4,500 frames, TAP3R achieves 0.225 m absolute trajectory error (ATE) compared with 1.070 m for TTT3R. Compared with its slow state alone, it reduces rotational relative pose error (RPE) from 2.246 degrees to 0.658 degrees while retaining comparable trajectory accuracy.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Video LLMs</summary>
      <div class="queue">

    <details class="paper-row" id="link6">
      <summary class="paper-row-summary">
        <span class="queue-index">7</span>
        <span class="paper-row-copy">
          <strong>Time Flies: Preserving Temporal Information in Video LLMs at Ultra-Low Token Budgets</strong>
          <small>Ahmed Nasri, Ahmed Farrag, M. Usman Rafique</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Video LLMs</span>
<span class="topic-tag">Token Compression</span>
<span class="topic-tag">Temporal Understanding</span>
<span class="topic-tag">Efficiency</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">12</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 7 / arXiv:2612.12221</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.12221">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>6</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2: it proposes a new Video-LLM token compression method designed to preserve temporal information under ultra-low token budgets.</p>
        <p class="abstract">Video large language models (Video-LLMs) excel at video understanding, yet processing dense visual-token sequences remains a major computational bottleneck, motivating compression methods that balance efficiency and accuracy. Existing training-free and lightweight learned methods are nearly lossless at 10-30% token retention. However, under extreme compression (1.5-5% retention), fine-grained temporal understanding deteriorates disproportionately. We attribute this to their design, which prunes or merges away the per-frame deviations that we argue carry key temporal information. We instead reformulate video token compression as a self-supervised latent reconstruction problem, in which a lightweight 39M-parameter compressor, trained in only 6 single-GPU hours, learns a compact representation that reconstructs the full visual feature set. We further factorize this latent space into time-invariant (TIV) tokens, capturing semantic content shared across the video, and per-frame time-variant (TV) tokens, preserving frame-specific temporal residuals. On LLaVA-OneVision-7B and LLaVA-Video-7B at 1.5-5% token retention, our reusable compressor achieves state-of-the-art results on temporal benchmarks, outperforming the second-best method by up to 9.2 points and retaining over 96% of the full model&#x27;s temporal accuracy, while remaining competitive on general benchmarks. It also speeds up time-to-first-token by up to 2.4x on an A100 GPU and reduces prefill FLOPs to 2.5%. This offers a new perspective on temporally aware token compression.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Person Retrieval</summary>
      <div class="queue">

    <details class="paper-row" id="link7">
      <summary class="paper-row-summary">
        <span class="queue-index">8</span>
        <span class="paper-row-copy">
          <strong>Fully Automated Text-Image Synthesis for Robust Text-Based Person Retrieval</strong>
          <small>Delong Liu, Haiwen Li, Zhaohui Hou, Weishu Chen, Fei Su, Zhicheng Zhao</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Person Retrieval</span>
<span class="topic-tag">Synthetic Data Generation</span>
<span class="topic-tag">Diffusion Models</span>
<span class="topic-tag">MLLM Filtering</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">11</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 8 / arXiv:2612.12379</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.12379">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>6</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 3: it builds a new text-image synthesis framework for robust person retrieval, with diffusion-based data generation plus MLLM filtering and TTA.</p>
        <p class="abstract">Text-based Person Retrieval (TPR) faces critical challenges in practical applications, including zero-shot adaptation, few-shot adaptation, and robustness issues. To address these challenges, we propose a Text-Image Pairs Synthesis (TIPS) framework, which is capable of generating high-fidelity and diverse pedestrian text-image pairs in various real-world scenarios. Firstly, two task-specific adaptations of a diffusion model are used to develop a Seed Person Image Generator (SPG) and an Identity Preservation Generator (IDPG), thus generating person image sets that preserve the same identity. Secondly, a general TIPS approach utilizing LLM-driven text prompt synthesis is constructed to produce person images in conjunction with SPG and IDPG. Meanwhile, a Multi-modal Large Language Model (MLLM) is employed to filter images to ensure data quality and generate diverse captions. Furthermore, a Test-Time Augmentation (TTA) strategy is introduced, which combines textual and visual features via dual-encoder inference to consistently improve performance without architectural modifications. Extensive experiments conducted on TPR datasets demonstrate consistent performance improvements of three representative TPR methods across zero-shot, few-shot, and generalization settings.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Multimodal LLMs</summary>
      <div class="queue">

    <details class="paper-row" id="link8">
      <summary class="paper-row-summary">
        <span class="queue-index">9</span>
        <span class="paper-row-copy">
          <strong>OmniVol: Cross-Modal Budget Allocation for Omni-LLMs</strong>
          <small>Chaeyoung Jung, Teja Gollapudi, Renjie Tao, Siddhant Arora, Kai Sun, Xin Luna Dong, Seungwhan Moon, Haibin Wu, Joon Son Chung, Anuj Kumar, Ahmed Aly, Yue Liu, Zhaojiang Lin</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Multimodal LLMs</span>
<span class="topic-tag">Efficient Inference</span>
<span class="topic-tag">Audio-Visual Learning</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-mid">10</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 9 / arXiv:2612.12505</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.12505">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 2 reasonably well: it is a new method for Omni-LLMs / multimodal LLMs, focused on cross-modal input selection and efficiency.</p>
        <p class="abstract">Keyframe selection has been actively studied in Video-LLMs as a means of efficient inference, but its extension to Omni-LLMs, which additionally consume an audio stream, remains largely unexplored. A naive extension falls short, since the two streams cost different numbers of tokens for the same time span and their relative importance shifts from clip to clip. We propose OmniVol, a two-stage input selection method operating before the modality encoders, so that discarded input incurs neither encoding latency nor memory cost. Speech-priority selection first detects and reserves budget for speech regions, after which audio-visual (AV) max-volume selection greedily picks segments from either stream, whichever adds the most volume in a shared AV space. Because both modalities draw on a single budget, the split between them emerges per video rather than being fixed in advance. OmniVol is training-free and query-agnostic, and extends naturally to causal, online selection. On three representative Omni-LLMs across three AV benchmarks, it outperforms existing input selection methods, with the margin widening as the budget tightens.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Vision Foundation Models</summary>
      <div class="queue">

    <details class="paper-row" id="link9">
      <summary class="paper-row-summary">
        <span class="queue-index">10</span>
        <span class="paper-row-copy">
          <strong>Robust Tree Species Classification from Point Clouds with Multi-View Density Projections and a Vision Foundation Model</strong>
          <small>Maksymilian Kulicki, Maciej Wielgosz, Grzegorz Krok, Janusz B\k{e}dkowski, Krzysztof Stere\&#x27;nczak</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Vision Foundation Models</span>
<span class="topic-tag">Point Clouds</span>
<span class="topic-tag">Remote Sensing</span>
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
          <span>Paper 10 / arXiv:2612.11923</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.11923">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>5</strong></span>
          <span>Novelty <strong>4</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> Matches criterion 4 very closely: it applies a frozen vision foundation model (DINOv3) to a real downstream task, tree species classification from point clouds.</p>
        <p class="abstract">Tree species classification from laser scans is a key step towards automated forest inventories. Current methods train 3D point-cloud networks or fine-tune 2D networks on renderings of the trees. We show that a frozen vision foundation model can replace them. Each segmented tree is rendered into 32 orthographic density images in which the inner structure of the crown stays visible. Each image is embedded once by a frozen DINOv3 model, and only a small head that pools the views is trained. A single head matches the best published result on the FOR-species20K test set (85% overall accuracy), and three heads with intermediate-layer features reach 87%, the highest on the leaderboard. On TreeScanPL, hand-segmented trees from Polish forest plots, the classifier outperforms 2D and 3D networks fine-tuned on the same trees. Training is light: after one embedding pass a head trains in about a minute, against 12 to over 150 GPU-hours for the fine-tuned methods. The smaller ViT-L, with 0.3B instead of 6.7B parameters, loses at most 3.4 balanced-accuracy points. On trees detected by automatic segmentation models, accuracy drops by only 0.6-3.1 points, and the classifier&#x27;s confidence identifies unreliable predictions. The recipe also transfers to other types of objects. It is competitive with frozen 3D networks on ScanObjectNN and ModelNet40, while ReCon, a leading network there, is 22 points below ours on trees. Frozen image foundation models are thus a strong and inexpensive alternative for classifying complex natural objects in point clouds.</p>
      </div>
    </details>

      </div>
    </details>


    <details class="topic-section" open>
      <summary class="topic-heading">Image Restoration</summary>
      <div class="queue">

    <details class="paper-row" id="link10">
      <summary class="paper-row-summary">
        <span class="queue-index">11</span>
        <span class="paper-row-copy">
          <strong>CLEMENS: Controllable Learning for Multi-Degradation Image Restoration and Enhancement with Selectivity</strong>
          <small>Qiyu Yang, Fayang Liu, Tingyu Yang, Yuchen Zhang, Yuan Cheng, Xiaoyun Yuan</small>

    <div class="topic-tags" aria-label="fine-grained topic tags">
      <span class="topic-tag">Image Restoration</span>
<span class="topic-tag">Diffusion Models</span>
<span class="topic-tag">Controllable Editing</span>
    </div>


    <div class="category-tags" aria-label="arXiv categories">
      <span class="category-tag">cs.CV</span>
    </div>

        </span>
        <span class="score-pill score-low">8</span>
      </summary>
      <div class="paper-row-detail">
        <div class="paper-row-meta">
          <span>Paper 11 / arXiv:2612.12441</span>
          <a class="paper-action" href="https://arxiv.org/abs/2612.12441">Open arXiv</a>
        </div>

        <div class="paper-scores" aria-label="model scores">
          <span>Relevance <strong>3</strong></span>
          <span>Novelty <strong>5</strong></span>
        </div>

        <p class="comment"><strong>Why selected:</strong> No very close match to criteria 1-4; it is a controllable image restoration method, which is only loosely adjacent to the vision/generative modeling interest area.</p>
        <p class="abstract">Real-world images often contain interacting degradations that obscure visual information while shaping scene appearance. In photographic restoration, improving visibility while preserving the desired atmosphere requires different degrees of correction rather than uniform removal. Achieving this balance is difficult because most all-in-one image restoration (AIOIR) methods commit to a single fully-clean target, offering limited flexibility for such objectives. To this end, we propose CLEMENS, which extends existing AIOIR methods to selective, strength-adjustable correction via a decompose-recompose design. Specifically, an all-in-one module decomposes the input into a coarse clean reconstruction and a residual degradation pattern; conditioned on these estimates and the original observation, a pretrained one-step diffusion module then performs the reconstruction. Multi-mode training combined with classifier-free guidance further realizes control over which degradations are removed and how strongly, while gated skip connections preserve structure and texture. CLEMENS achieves state-of-the-art reconstruction fidelity on WeatherBench and the best perceptual quality with competitive fidelity on CDD-11; on CCDD-11, it accurately removes only the target degradations while preserving non-target ones, and adjusts removal strength continuously. This gives photographers control over how visibility is recovered and atmosphere is retained.</p>
      </div>
    </details>

      </div>
    </details>

    </details>

  </nav>


  <section class="archive-block">
    <h2>Past ArXiv</h2>
    <div class="archive-links">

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
