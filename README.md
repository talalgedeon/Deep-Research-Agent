# 🔬 Deep Research Agent

An AI-powered research dashboard that researches any topic in real-time. Watch the agent think, search, analyze, and write a comprehensive report — live.

**Week 3 of 12** — Building and shipping one product every week.

## Features

- **Live Agent Progress** — Watch 6 research steps execute in real-time with animated indicators
- **Real Web Search** — Uses Claude API with web search to pull current data
- **Glassmorphism UI** — Futuristic dashboard with frosted glass, floating orbs, and grid backgrounds
- **Full Report Generation** — Structured report with executive summary, key findings, stats, and takeaways
- **One-Click Copy** — Copy the entire report to clipboard
- **Responsive** — Works on desktop and mobile
- **Single File** — No build step, no dependencies, just one HTML file

## Deploy on Netlify

1. Fork this repo
2. Go to [Netlify](https://app.netlify.com)
3. Click **"Add new site"** → **"Import an existing project"**
4. Connect your GitHub and select this repo
5. Deploy — that's it, no build settings needed

## Tech Stack

- Vanilla HTML/CSS/JS (single file)
- Claude API (Sonnet 4) with web search tool
- Zero dependencies, zero build step

## How It Works

1. User enters a research topic
2. Agent executes 6 steps: Understand → Plan → Search → Analyze → Cross-reference → Write
3. Left panel shows live progress with stats (sources, facts, time, word count)
4. Right panel shows real-time log, then reveals the formatted report

## License

MIT
