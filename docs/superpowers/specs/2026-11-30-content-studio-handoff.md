# Content Studio: Session Handoff

**Date**: 2026-11-30
**From**: brainstorming / design session
**To**: the session that writes the implementation plan
**Read with**: [`2026-11-30-content-studio-design.md`](./2026-11-30-content-studio-design.md) (the PRD; the source of truth)

## Where things stand

- The PRD is written, reviewed by Aaron, and revised with his edits. It lives on branch `claude/zen-tesla-6w2dfw` of `aheld/aaronheld-blog` at `docs/superpowers/specs/2026-11-30-content-studio-design.md`.
- Aaron also has a Google Doc copy ("Content Studio PRD"). The **repo file is canonical**; the Google Doc predates the tech-stack rewrite.
- Aaron asked for this handoff instead of giving a final explicit "approved" on the revised PRD. **Confirm approval in your first message** (one line), then plan.
- No code exists yet. The project will move to its own new private repo (placeholder name `content-studio`); it hasn't been created.

## The next step

Write the implementation plan for **phase 1 only** (PRD §7): UX design first, then foundation + `blog-post` stages 1–2 (research and outline). Phases 2–5 get their own plans later. Phase 1 is done when Aaron takes a real idea through research and outline in Studio, with Gemini Deep Research automated, at least one mundane step on local Ollama, and every AI call traced.

The plan's first task is **UX design**, because PRD §6.10 makes the stack decision depend on it (decision rule below). Plan the UX task to produce something Aaron can react to (screens for: board, "Needs me", card detail with artifacts + gate + timeline), then a stack decision checkpoint, then build tasks.

## What Aaron wants, and why

- **Why**: the current Claude Code + markdown-folder pipeline (`content-workspace/`) produces good work. He wants to (1) learn how AI workflows are built by building one, (2) have agents do the handoffs he does by hand (e.g. running Gemini research and exporting a PDF), (3) let his wife and adult children use it from a browser, each writing their own pieces in their own voice, and (4) see what's in flight.
- **Scope**: blog posts with LinkedIn and Bluesky companions first, then diagrams/images, then AI short videos (local ComfyUI avatars or HeyGen), then 10–15 min long-form video.
- **The sacred rule**: human gates between stages. The system never advances a stage without a person approving. Automation fills the work *between* gates.
- **Learning is a goal, not a side effect**: every AI call must be traceable (prompt, model, provider, tokens, cost). A black box fails the project even if it works.

## Decisions made (and why)

| Decision | Reason |
|---|---|
| Build our own small app (approach B) over n8n-as-backbone (A) or a board that triggers headless Claude Code (C) | Max learning and owned routing/tracing; n8n's chat is weak for collaborative drafting; C hides routing and keeps review developer-only |
| OpenHands and Vibe Kanban ruled out | Coding-agent tools; Vibe Kanban's company shut down April 2026 |
| Multi-user: each person writes their own pieces against their own profile | Aaron's answer: family members produce their own work |
| Self-hosted on Aaron's VPS; his GPU PC reached over Tailscale; no custom worker on the PC | PC never exposed to the internet; LiteLLM stays the single text gateway. Pull-worker is the fallback if Tailscale fails |
| Content-type **templates** (stages/steps/gates as data in repo files) | So short video and long video are new templates, not rewrites |
| Swappable **providers** by kind of work (text, research, tts, image, avatar-video, render, publish), each behind one adapter shape | Lets HeyGen and ComfyUI, ElevenLabs and local TTS, be interchangeable; per-step default, per-piece override |
| Text models via **LiteLLM** with tiers `local` / `standard` / `best`; model IDs only in config | Swapping models is config; local = $0 |
| Paid steps over a threshold show a cost estimate and need a click | HeyGen is ~$0.05–0.08/s of output |
| Gemini **Deep Research** via its official Interactions API (preview); NotebookLM stays manual | NotebookLM has no official API; unofficial libs drive the web UI and break |
| LinkedIn is copy-ready text + "paste the URL back"; Bluesky posts via API after approval | LinkedIn personal posting needs a company-page app plus approval; the existing pipeline posts LinkedIn by hand on purpose |
| Video publish gate includes AI-content disclosure and a consent record for any real likeness/voice | Platform rules; family included |
| Voice profiles: guided setup, AI-guided discovery from uploaded writing, web content, and the user's own **LinkedIn data export** (not scraping) | Non-developers need an easy start; LinkedIn ToS forbids scraping |
| Shared anti-slop baseline in every profile, seeded from `content-workspace/_config/constraints.md` | Every new profile is protected before it has learned the person's voice |

## Deliberately left open (decide during planning)

From PRD §6.10, with the current leans:

- **Language/framework**: Python + Django (lean) vs TypeScript full-stack vs both. **Remotion does not justify TypeScript**: rendering is an external provider. Decision rule: if the UX is mostly lists/forms/review pages with a few interactive islands (board drag, streaming chat, editor lint), choose Django (+ HTMX + small JS). If the UX is app-like throughout, put TypeScript on the front end.
- **Workflow layers**: the *piece workflow* (stages, gates, days-long waits) is a status field + allowed transitions + event log, no framework. *Step internals* may be plain code, a LangGraph / Claude Agent SDK loop, or an **n8n workflow** called as a step (webhook in, callback out). Lean: plain code first; n8n at the first glue-heavy step (likely phase 2 publish); LangGraph at the first step that truly loops.
- **Database + tracing** (decide together): lean **Light** = app on SQLite (WAL + Litestream), Arize Phoenix (single container) for tracing, LiteLLM stateless with the app recording per-call cost. Self-hosted Langfuse v3 needs Postgres + ClickHouse + Redis + blob storage (~16 GB RAM per third-party guides), too heavy for a family VPS. Tracing stays behind OpenTelemetry/OpenInference so the backend is swappable.

Fixed: LiteLLM, OpenTelemetry tracing, S3-compatible object storage (R2 or MinIO), Docker Compose on the VPS, Tailscale VPS↔PC.

## Things only Aaron can answer (ask one at a time, when they block)

1. OK to create the new private repo, and its name (placeholder `content-studio`)?
2. VPS: existing or new, which provider, size? (Affects the database/tracing choice.)
3. PC OS (Windows/Linux)? Matters for Ollama/ComfyUI setup notes, not the design.
4. Monthly cloud budget and the per-step approval threshold.
5. Should the Google Doc be synced from the repo file?

## Environment facts

- Machines: VPS (to be set up); Aaron's GPU PC (Ollama, ComfyUI, other local tools; can be off); Mac Mini (existing Remotion projects in `~/Projects/content-production/`, may move to the PC).
- Blog: Hugo + PaperMod at `aheld/aaronheld-blog`, deploys via GitHub Actions to Azure Static Web Apps on push to `main`. Posts at `content/post/[slug]/index.md`. See `HUGO_CONTEXT.md`.
- Existing pipeline to mine for the `blog-post` template and Aaron's profile: `content-workspace/CONTEXT.md`, `content-workspace/0{1..4}_*/CONTEXT.md`, `content-workspace/_config/*.md`, `.claude/skills/write-blog/` and `.claude/skills/publish-blog/`. Close-outs in `content-workspace/_completed/` show how pieces actually flow.
- Accounts Aaron has or uses: Anthropic, Google AI (Gemini), ElevenLabs; HeyGen optional later; Bluesky per user.

## How to work with Aaron

- Ask **one question at a time**.
- He reads trade-off tables happily and makes the "how" calls when they're laid out; give a recommendation with each.
- He edits docs directly and expects his edits merged, not overwritten.
- His writing constraints (no em dashes, no "it's not X, it's Y" constructions, no AI hedging) apply to anything that becomes content, and are good manners in docs too.
- Commit to the session's designated branch; no PRs unless he asks.

## Suggested opening prompt for the new session

> Read `docs/superpowers/specs/2026-11-30-content-studio-handoff.md` and the PRD it points to, on branch `claude/zen-tesla-6w2dfw` of aheld/aaronheld-blog. Confirm the PRD is approved, then write the implementation plan for phase 1, starting with the UX design task and the stack decision checkpoint.

## Key sources from the research

- Gemini Deep Research API: https://blog.google/innovation-and-ai/technology/developers-tools/deep-research-agent-gemini-api/
- NotebookLM unofficial client (why we don't automate it): https://github.com/teng-lin/notebooklm-py
- Vibe Kanban shutdown: https://tekai.dev/references/2026-04-11-vibe-kanban-ai-agent-management
- n8n human-in-the-loop: https://docs.n8n.io/advanced-ai/human-in-the-loop-tools
- LinkedIn API access: https://learn.microsoft.com/en-us/linkedin/shared/authentication/getting-access
- LiteLLM custom pricing (local = $0): https://docs.litellm.ai/docs/proxy/custom_pricing
- HeyGen API pricing: https://developers.heygen.com/docs/pricing.md
- InfiniteTalk (local lip-sync avatar): https://lilting.ch/en/articles/infinitetalk-comfyui-lipsync
- Langfuse self-host requirements: https://langfuse.com/self-hosting/deployment/infrastructure/clickhouse.md
- Arize Phoenix self-hosting: https://arize.com/docs/phoenix/self-hosting/architecture
- Django 6 tasks framework: https://docs.djangoproject.com/en/6.0/topics/tasks
