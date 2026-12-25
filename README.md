<h1 align="center">Tharun Kumar Gunapati</h1>

<h3 align="center">Full-stack engineer · AI agents · Data pipelines</h3>

<p align="center">
  <b>I build software that AI can't quietly break, and products people actually use.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Open%20to%20work-2EA44F?style=for-the-badge" alt="Open to work">
  <a href="https://www.linkedin.com/in/tharunkumar-gunapati/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:gunapatitharun263@gmail.com"><img src="https://img.shields.io/badge/Email-Contact%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I work where web, data and AI agents meet. I care about the unglamorous parts that make systems trustworthy: authoritative servers, enforced invariants, transactional data loads, tests, and a human in the loop wherever it matters.

---

### Selected work

**🐕 [Leash](https://github.com/TharunGunapati/leash): guardrails for AI coding agents** · Python<br>
AI agents fix the bug you asked about, then quietly edit your schema too. Leash scopes an agent to the files you allow, diffs what it actually changed through git, flags everything outside scope and reverts it in one command. Works with Claude Code, Cursor, Copilot, Aider, Codex or any script. Zero dependencies, CI-friendly exit codes and JSON output.

<a href="https://github.com/TharunGunapati/leash"><img src="https://raw.githubusercontent.com/TharunGunapati/leash/main/assets/demo.gif" width="620" alt="Leash catching an AI agent that edited files outside its task, then undoing them"></a>

**🎬 [Social Video Agent](https://github.com/TharunGunapati/social-video-agent-by-Thor): an AI marketing pipeline with safety built into the database** · TypeScript, Python<br>
Turns product features into YouTube Shorts: Claude writes the script (Gemini fallback), FFmpeg renders 1080×1920 video in GitHub Actions, and a Next.js + Supabase dashboard runs approvals. An approval binds to one immutable version, the database refuses to publish anything else even with a service-role key, unsupported claims in scripts are blocked, and retries are idempotent.

**⚡ [Greener Hours](https://github.com/TharunGunapati/greener-hours): when is Britain's electricity cleanest?** · Python, DuckDB<br>
A CLI and an hourly-updated live page that find the lowest-carbon window to charge a car or run appliances, across all 14 GB regions. Built as a bronze/silver/gold pipeline: raw API responses kept untouched, typed tables in DuckDB, and quality checks that roll back the whole load if any one fails. It also scores its own forecast accuracy.

**🏁 [Lap Dash](https://github.com/TharunGunapati/lap-dash): real-time racing for phones** · Node.js, Socket.IO, Canvas<br>
A top-down racer for up to four friends in the browser. Physics and lap rules live in one module shared by client and server so the server can stay authoritative; checkpoint logic blocks shortcuts, and the track, physics and lap rules are covered by tests. Online rooms are in progress.

**🌍 [Where AI Goes Next](https://tharungunapati.github.io/where-ai-goes-next/): a 3D scrolling explainer** · three.js<br>
A single-file site where a particle system morphs from a sphere into data centres, a robot, water and a galaxy as you scroll through AI's energy, water and job impact. Every figure links to its source, and motion respects reduced-motion settings.

---

### How I work

- **Ship, then harden.** Blank page to deployed app, followed by the tests and constraints that keep it standing.
- **Make the safe path the only path.** Enforce rules in the server or database, not in hopeful UI code.
- **Use AI as a power tool, not a pilot.** I build with agents daily, and I build the tooling that keeps them in bounds.
- **Show the evidence.** Real output in READMEs, sourced numbers, honest caveats.

### Stack

| | |
|---|---|
| **Languages** | TypeScript, JavaScript, Python, Java, C/C++ |
| **Web** | React, Next.js, Angular, Node.js, Express, Socket.IO, HTML5 Canvas, three.js |
| **Data** | Python, pandas, DuckDB, data pipelines and visualisation |
| **AI** | LLM APIs (Claude, Gemini), agent workflows, prompt design, evaluation and guardrails |
| **Infra** | Git, GitHub Actions, Supabase, Vercel, Render, Linux, automated testing |

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,py,react,nextjs,angular,nodejs,express,threejs,supabase,vercel,githubactions,linux,git,java,cpp&perline=8" alt="TypeScript, JavaScript, Python, React, Next.js, Angular, Node.js, Express, three.js, Supabase, Vercel, GitHub Actions, Linux, Git, Java, C++" />
</p>

### Now

Making AI agents reliable enough to trust with real work, and building real-time multiplayer systems over WebSockets.

---

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=TharunGunapati&theme=tokyonight&hide_border=true" alt="GitHub streak stats for TharunGunapati" />
</p>

<p align="center"><b>Hiring for web, AI or data engineering? Let's talk: <a href="mailto:gunapatitharun263@gmail.com">gunapatitharun263@gmail.com</a> · <a href="https://www.linkedin.com/in/tharunkumar-gunapati/">LinkedIn</a></b></p>
