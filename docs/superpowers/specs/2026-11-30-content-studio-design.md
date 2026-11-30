# Content Studio — PRD / Design

**Date**: 2026-11-30
**Owner**: Aaron Held
**Status**: Draft for review
**Working name**: "Content Studio" (placeholder; the project moves to its own repo, name TBD)

---

## 1. Intent: why this exists

Aaron's content pipeline ([`content-workspace/`](https://github.com/aheld/aaronheld-blog/blob/main/content-workspace/CONTEXT.md) in the blog repo) works well. It reliably turns an idea into a researched, in-voice blog post plus LinkedIn and Bluesky companions, with a human checkpoint between each of four stages (research → outline → draft → publish & amplify). Aaron wants to extend it into a multi-user platform. Three things stand in the way:

1. **It's manual.** Aaron does the handoffs himself: he runs Gemini research by hand and exports the PDF, moves folders between stages, copies text between tools. He wants agents to do the handoffs, and he wants to *learn how* AI workflows are built by building one.
2. **It's developer-only.** Running it means using Claude Code in a terminal and knowing the folder conventions. Aaron wants his wife and adult children to use it as a hands-on introduction to working with AI, each writing *their own* pieces in *their own* voice.
3. **It's invisible.** A piece's status is just which folder it's in, and that drifts: three finished pieces (Haaland, the video-vs-diagram post, Private Link) still sit in active stage folders. Nothing shows what's in flight, what an agent is doing, or what's waiting on a human.

Content Studio is a small, self-hosted web app that keeps the pipeline's shape and judgment (stages, human gates, voice files) and adds a board, automated work between gates, best-of-breed model routing (cloud *and* Aaron's local GPU), and full visibility into every AI call. It starts with blog posts and is built so short-form video (local avatars or HeyGen) and, later, long-form video slot in as more templates.

## 2. Users

| User | Who | Needs |
|---|---|---|
| Aaron | Owner, developer, primary writer | Everything; also admin (invites, templates, providers, costs) and the learning view (traces, prompts, routing) |
| Family members (wife, adult children; ~3–4 people) | Non-developers, writing their own pieces | A browser UI that makes sense without knowing git, markdown folders, or the terminal. Their own voice/audience profile. Clear "what's next / what needs me" |

No public sign-up. Aaron invites people.

## 3. Goals, non-goals, anti-goals

### Goals

- **G1 Visibility.** A board shows every piece, its stage, whether an AI job is running (with progress), and whether it's waiting on a human, and on whom.
- **G2 Automation between gates.** Within a stage, the system runs the AI work itself (e.g. sends a research brief to Gemini Deep Research, files the result as `sources.md`), then stops at the gate.
- **G3 Best-of-breed routing.** Each step uses the best-fit provider: Gemini Deep Research for deep research, the strongest Claude model for voice-critical drafting, a local Ollama model for mundane work (tagging, front-matter checks, alt-text drafts, social variants, lint), ComfyUI or HeyGen for avatar video.
- **G4 Local where local AI is good enough.** Mundane steps run on Aaron's PC (Ollama) by default, with a per-step fallback policy when the PC is offline.
- **G5 Non-developer usable.** A family member can start, move through, and finish a piece from a browser without Aaron at the keyboard.
- **G6 Multi-user voices.** Each user has their own profile (the equivalent of today's `_config/`), and each piece is produced against its owner's profile.
- **G7 Learnable internals.** Every AI call is traced (prompt, model, provider, tokens, latency, cost) and reachable from the piece's card. Templates and prompts are plain files in the repo you can read.
- **G8 Extensible.** New content types (short video, long video) are new *templates*; new tools (HeyGen, a new TTS) are new *providers*. Neither needs a rewrite.

### Non-goals (for this project)

- A packaged product for other households, public sign-up, or multi-tenant hosting.
- Autonomous posting without approval. Nothing goes public without a human clicking approve.
- LinkedIn API posting. Personal-profile posting needs a company-page-backed app plus LinkedIn approval, and the current pipeline deliberately posts by hand. LinkedIn stays "copy-ready text, paste the URL back."
- Automating NotebookLM. It has no official API, and the unofficial libraries drive Google's web UI and will break. Gemini Deep Research (official Interactions API) is the automated path; NotebookLM stays a manual tool.
- Replacing Hugo or the blog's deploy pipeline. Studio publishes *into* the existing blog repo.
- Migrating archived pieces' history into the new system.

### Anti-goals (would make this a failure even if it works)

- **Auto-flowing past checkpoints.** The gates are the point (`content-workspace/CONTEXT.md`: "Claude does not auto-flow between stages"). The system never advances a stage without a human approval.
- **Voice drift.** Output that stops sounding like its author, or reintroduces known AI tells (em dashes, "negative, then positive" constructions, hedging). The constraints in each profile are enforced, not suggested.
- **A black box.** If Aaron can't see which model did what with which prompt, the learning goal fails.
- **Exposing the home PC to the internet.** No port forwarding, no public endpoints on the PC.
- **Unusable when the PC is off.** Local steps degrade (wait or fall back), they don't block the whole system.
- **Surprise spend.** Paid steps above a threshold show an estimate and need a click; cost is visible per piece and per month.
- **Unlabeled synthetic media, or likeness without consent.** AI-generated realistic video is labeled per platform rules; no avatar or cloned voice of a real person without that person's recorded consent (family included).
- **Slower than the terminal for Aaron.** If running a post through Studio is clearly more work than running it through Claude Code today, Aaron will stop using it.

## 4. Constraints and environment

- **VPS** (Aaron's, provider TBD): hosts the web app, database, job runner, LLM gateway, tracing, and receives provider webhooks. Public HTTPS on a subdomain (e.g. `studio.aaronheld.com`).
- **Aaron's PC with a GPU**: runs Ollama, ComfyUI and other local tools. Can be off. Reached from the VPS only over a private Tailscale network (see §6.4).
- **Aaron's Mac Mini**: hosts the existing Remotion video projects (`~/Projects/content-production/`). Not part of the runtime in phases 1–3; may be rebuilt on the new PC.
- **Blog repo** (`aheld/aaronheld-blog`): Hugo site; Aaron's published posts land in `content/post/[slug]/index.md`. Deploys via GitHub Actions to Azure Static Web Apps on push to `main`.
- **Small scale**: ~5 users, a handful of pieces in flight at once. Design for clarity, not throughput.
- **Cloud accounts**: Anthropic (Claude), Google AI (Gemini, incl. Deep Research preview on a paid tier), ElevenLabs (already used), HeyGen (optional, later). Bluesky app passwords per user.
- **External API realities** (verified 2026-11):
  - Gemini Deep Research: official, via the Interactions API; background jobs polled by ID; model IDs are preview and change, so configure, don't hard-code.
  - HeyGen: async video API with a `callback_url`; billed per second of output (official rate sheet ~$0.05–0.08/s, so ~$3–5 for a 60s clip, but HeyGen's own pages conflict; verify at build time).
  - LinkedIn: no auto-posting (see non-goals).
  - Bluesky: open AT Protocol API; posting with an app password is fine.

## 5. Approaches considered

| Approach | What it is | Trade-offs | Verdict |
|---|---|---|---|
| **A. n8n + hosted board (Vikunja)** | Moving a card fires an n8n workflow; approvals via email/Telegram | Fastest to stand up; n8n's step inspector is good for learning. But the drafting stage (iterative, section-by-section collaboration) fits n8n's chat poorly, and voice/constraint files end up buried in node configs | Rejected |
| **B. Own small app on standard parts** | Board + database-backed job runner + LiteLLM gateway + tracing + provider adapters; local GPU reached over Tailscale | Most work. Maximum learning; routing, retries, gates, and tracing are all visible and owned. Clean path to multi-user and video | **Chosen** |
| **C. Board that triggers headless Claude Code** | Card move runs the existing stage skill in Claude Code, which calls Gemini/Ollama as tools and commits to git | Least new code, reuses today's skills. But routing stays hidden inside Claude Code (weak for learning) and reviewing markdown-in-git is still developer work | Rejected |
| OpenHands, Vibe Kanban | Coding-agent platforms | Built around coding tasks in a code repo; Vibe Kanban's company shut down in April 2026 | Ruled out |

Aaron picked **B**, extended with content-type **templates** and swappable **providers** after testing it against an AI-influencer short-video use case and HeyGen as a provider.

## 6. Design

### 6.1 Core concepts

- **Profile**: a user's equivalent of `content-workspace/_config/`: voice-and-tone, audience, themes, signature moves, recurring references, format patterns, platforms, constraints. Versioned markdown documents, editable in the UI. Aaron's is seeded from the existing `_config/` files. Family members get a **guided profile setup** (phase 2): they paste or upload a few things they've written and answer a short interview (who they write for, what they want to sound like, what they never want to sound like); a `best`-tier job drafts the profile files, and they edit and approve them like any other artifact. A profile starts from a shared baseline of constraints (alt text, no AI tells) that each person can extend.
  - **AI-guided voice discovery**: besides pasting samples, a user can upload a folder of their writing or point at their own web content (blog, articles) and their LinkedIn posts; an AI job reads it and drafts the initial voice profile. LinkedIn content comes from the user's own LinkedIn data export ("Get a copy of your data"), not scraping, which LinkedIn's terms forbid.
  - **Anti-slop baseline**: the shared baseline is built from general guidance on avoiding AI-sounding prose (filler hedges, "it's not X, it's Y" constructions, em-dash overuse, generic triplets, empty intensifiers), seeded from Aaron's `_config/constraints.md`, so every new profile starts protected before it has learned the person's voice.
- **Content Template**: a content type, e.g. `blog-post`, `short-video`, later `long-video`. An ordered list of **stages**; each stage has **steps** (AI jobs or human tasks), the **artifacts** it produces, and a **gate** (the checkpoint question, e.g. "Did I find material that genuinely challenges my premise?"). Templates are files in the repo (structured config + prompt markdown), reviewed like code. No in-UI template editor in v1.
- **Piece**: one card. Owner, template, slug/title, current stage, status, cost to date, timeline.
- **Artifact**: a named output of a stage (`sources.md`, `contrarian-view.md`, `outline.md`, `index.md`, `social-hooks.md`, an image, an audio file, a video clip). Versioned. Text lives in the database; binaries in object storage. Every version records whether a job or a human produced it.
- **Job**: one unit of AI or automated work. Has a *kind*, a *provider*, inputs, outputs, status, attempts, cost, trace link, timestamps, progress.
- **Provider**: something that does a kind of work. Behind a common adapter interface (§6.3).
- **Gate decision**: approve / request changes (with notes, which re-run or revise the stage) / park. Recorded with who and when.
- **Event log**: every state change, job, edit, and decision on a piece, in order. Drives the card timeline and the auto-drafted close-out summary.

### 6.2 Piece lifecycle (state machine)

Per stage, a piece moves through:

```
queued → running (jobs in flight) → needs-review (gate) → approved → [next stage: queued]
                     ↓                       ↓
                   failed ──retry──→      changes-requested → running
                     ↓
              blocked (provider unavailable / budget approval needed)
```

- A stage's steps run in the order the template declares; steps with no dependency between them may run in parallel.
- **Only a human action moves a piece from `needs-review` to the next stage.**
- The final stage's approval marks the piece `done`, triggers the close-out summary draft and archival.
- The publish stage keeps today's ordered sub-steps (blog live → LinkedIn → back-link → Bluesky/others → retro), each as a step, with human tasks ("post this on LinkedIn, paste the URL") as first-class steps the board shows as waiting on the owner.

### 6.3 Providers and routing

**Kinds of work and providers:**

| Kind | Local (PC, via Tailscale) | Cloud |
|---|---|---|
| `text` | Ollama | Claude, Gemini (via LiteLLM) |
| `research` | n/a | Gemini Deep Research (Interactions API) |
| `tts` | a local TTS model (phase 4) | ElevenLabs |
| `image` / `diagram` | ComfyUI | (optional later) |
| `avatar-video` | ComfyUI (e.g. InfiniteTalk, LongCat Avatar) | HeyGen |
| `render` | Remotion / ffmpeg (location decided in phase 4) | n/a |
| `publish` | n/a | GitHub (blog repo), Bluesky |

**Text routing goes through LiteLLM** using tier aliases, so templates name a *tier*, not a model:

- `local` → an Ollama model on the PC (mundane work)
- `standard` → a cheap, fast cloud model
- `best` → the strongest Claude model (voice-critical drafting, hooks, outline)

Concrete model IDs live only in LiteLLM config, so swapping models is a config change. Local models cost $0 in LiteLLM's accounting.

**Non-text providers** sit behind one adapter shape: `estimate(input) → cost`, `submit(input) → external id`, completion by `callback` (webhook to the VPS) or `poll(id)`, `fetch(id) → artifact(s)`, plus `cancel(id)` and `health()`. HeyGen and ComfyUI look identical to the rest of the system.

**Per-step routing policy** (declared in the template, overridable per piece):

- default provider (and tier, for text)
- `fallback`: `wait` (hold until the local provider is healthy, up to a timeout) or `cloud:<tier/provider>`
- `approval_over`: cost threshold above which the step blocks for a one-click OK with the estimate shown

Each card shows which provider ran each step, so the same script can be compared across providers (e.g. ComfyUI vs HeyGen avatar).

### 6.4 Reaching the local PC

The VPS and the PC join a private **Tailscale** network. The VPS calls Ollama and ComfyUI on the PC directly over it; LiteLLM treats Ollama as just another backend, and the ComfyUI adapter uses ComfyUI's HTTP API (submit prompt, watch progress, fetch outputs). ComfyUI's own queue serializes GPU work.

- The PC opens no public ports; Tailscale connections are outbound from both sides.
- Family members never touch Tailscale; only Aaron's two machines are on it.
- `health()` on local providers drives the board's "PC online/offline" indicator and the fallback policy.

*Design note*: an earlier sketch had a custom worker on the PC that pulled jobs from the VPS. Tailscale removes the need for that worker while keeping the PC private, and keeps LiteLLM as the single gateway for all text calls (so every text call is traced the same way). If Tailscale proves unworkable, the pull-worker is the fallback design.

### 6.5 Visibility and learning

- **Board**: columns are the stages of the template (one board per template, filterable by person). Card shows title, owner, stage, status badge (running with progress / needs review / blocked / failed), PC-dependent indicator, cost to date.
- **"Needs me" view**: every card waiting on the signed-in user, across templates. This is the family members' home screen.
- **Card detail**: artifacts (rendered markdown, images, audio/video players), version history with diffs, the stage's gate question with Approve / Request changes, the drafting chat (§6.6), and the timeline.
- **Timeline**: each job shows template step, provider, model, tokens, latency, cost, and a link to its trace in the tracing backend (full prompt and response).
- **Prompts are files**: each step's prompt template lives in the repo next to its template, so "why did it say that" is answerable by reading.
- **Costs**: per piece, per user, per month; LiteLLM for text, adapters report the rest.
- **Close-out summary**: at `done`, a `standard`/`local` job drafts the `_completed`-style retrospective from the event log (stage timings, decisions, pivots, costs) for the owner to edit.

### 6.6 The drafting stage

Drafting is collaborative, not a single job. The card's draft view is an editor plus a chat panel:

- The chat works **section by section** against the outline, using the `best` tier with the owner's profile, the approved research, and the approved outline as context.
- The author can edit the draft directly at any time; their edits are artifact versions and are visible to the chat.
- **Constraint lint** runs on every saved version: deterministic checks for hard rules (em dashes, missing alt text, banned phrases) plus a `local`-tier check for softer AI tells (e.g. "negative, then positive"). Findings show inline; they don't block, the gate does.
- `summary.md` and `social-hooks.md` are produced in the same stage, per today's pipeline.

### 6.7 Publishing

- **Aaron's blog (Hugo)**: the publish step writes `content/post/[slug]/index.md` (+ images) to `aheld/aaronheld-blog` via the GitHub API, following the repo's existing commit-message conventions, watches the GitHub Actions run, and verifies the live URL. The LinkedIn back-link is a second commit, as today.
- **LinkedIn**: copy-ready text with one-click copy, then a human step "paste the LinkedIn URL."
- **Bluesky**: posted via API after approval, per-user app password.
- **Threads and others**: copy-ready text (API publishing optional later).
- **Family members' targets**: v1 gives them copy-ready blog text and social posts; direct publishing to their own destinations is added per person as needed (a new publish provider each).

### 6.8 Short video (phase 4) and long video (phase 5)

`short-video` template sketch: idea → script (gate) → voice (`tts`, gate on listen) → visuals (`avatar-video` and/or `image` b-roll, gate) → edit/render (captions, gate) → publish (copy-ready + platform uploads where APIs allow).

Requirements that apply now, because they shape phases 1–3:

- Templates are data, not hard-coded stages (§6.1).
- Binaries go to object storage from day one, not the database and not git.
- Jobs support progress reporting, cancellation, and long runtimes (minutes), and one GPU job at a time on the PC.
- The publish gate for video includes **AI-content disclosure** (per YouTube/TikTok/Meta rules) and a **consent record** for any real person's likeness or voice (HeyGen requires its own consent recording for custom avatars; Studio records it for local models too).

`long-video` (10–15 min) reuses the same parts with more stages (research, script, storyboard, scene-by-scene render with Remotion). It's out of scope beyond "don't block it."

### 6.9 Accounts and security

- Invite-only accounts; login by email magic link or passkey. Every family member is a normal user; Aaron is admin.
- Everyone can see everyone's board (it's family); only a piece's owner (or an owner-invited reviewer) can approve its gates.
- Secrets (API keys, Bluesky app passwords, GitHub token) are stored server-side, never shown in the UI after entry.
- Nightly database backup; object storage is the provider's durability.

### 6.10 Tech stack: open until the UX design is done

The stack is deliberately **not decided** here. The first task in phase 1 is UX design, and the UX drives the choice. What follows are the fixed points, the open decisions with their trade-offs, and a current lean for each.

**Fixed (decided):**

- **LiteLLM** as the single gateway for text models (tier aliases, fallbacks, per-call cost).
- **Tracing via OpenTelemetry / OpenInference**, so the tracing backend is swappable by config.
- **S3-compatible object storage** for binaries (Cloudflare R2, or MinIO on the VPS).
- **Docker Compose** on the VPS; **Tailscale** between VPS and PC.

**Two layers of workflow, which answers "do we need n8n / LangChain / a state machine?"**

| Layer | What it is | Timescale | What it needs |
|---|---|---|---|
| **Piece workflow** (outer) | Stages, gates, who's waiting on whom | Hours to weeks, mostly waiting on humans | A status field, a list of allowed transitions, and the event log. Not a framework: Temporal, LangGraph or n8n would add weight here without adding capability. Aaron doesn't need to build a state machine for the learning goal, and this one is small enough that a package isn't worth it either |
| **Step internals** (inner) | What happens inside one step | Seconds to minutes | Varies per step, and templates can mix: (1) plain code for a single model call; (2) an agent loop (**LangGraph** or the Claude Agent SDK) where a step genuinely iterates, e.g. a research-then-critique loop for `contrarian-view.md`; (3) an **n8n workflow** as a step kind: Studio calls an n8n webhook with the step's inputs and n8n calls back with outputs. n8n suits glue-heavy steps (publish fan-out, notifications) and is visual, which helps learning. Self-hosting n8n for family use is within its Sustainable Use license |

Lean: plain code first; add n8n as a provider at the first glue-heavy step (likely phase 2 publish); try LangGraph at the first step that really needs a loop. Each gets learned where it earns its place.

**Language and framework: open.** Remotion doesn't decide this. Rendering is a provider called as a CLI or service (§6.3), so the app's language is irrelevant to it.

| Option | Strengths | Weaknesses |
|---|---|---|
| **Python + Django** (server-rendered, HTMX, small JS islands) | Users, invites, admin UI, ORM and migrations out of the box: a lot of the "family app" plumbing for free. Django 6's tasks framework (with a database backend package) covers background jobs without Redis. The AI ecosystem is Python-first (LangGraph, google-genai, tracing instrumentation, ComfyUI tooling, LiteLLM SDK) | Highly interactive pieces (drag-and-drop board, streaming chat, inline lint in an editor) need JavaScript anyway |
| **TypeScript full-stack** (e.g. a React meta-framework) | Best fit for a rich, app-like UI; one language front to back; every needed SDK exists | Auth, admin, invites, ORM, job queue all assembled from separate libraries; AI tooling is a step behind Python |
| **Python backend + TypeScript/React front end** | Best of each | Two languages and a build pipeline to maintain for a ~5-user app |

Decision rule: after the UX design, if most screens are lists, forms and review pages with a few interactive islands (board drag, chat stream, editor), choose Django. If the UX is app-like throughout (live board, collaborative editor), put TypeScript on the front end. **Current lean: Python + Django**, because the plumbing comes free, the AI libraries are Python-first, and the learning goal is AI workflows, not web plumbing.

**Database and tracing: decide together**, because the supporting services set the floor:

- At ~5 users, **SQLite** (WAL mode, continuous backup with Litestream) is enough for the app itself.
- But **self-hosted Langfuse v3** needs Postgres + ClickHouse + Redis + blob storage; third-party guides suggest ~4 cores / 16 GB RAM for a single-VM install. That's heavy for a family VPS.
- **Arize Phoenix** runs as one container on SQLite (or Postgres) and accepts OpenTelemetry traces; LiteLLM has a Phoenix integration.
- LiteLLM's built-in spend tracking wants Postgres, but LiteLLM can run stateless with the app recording per-call cost from its responses (verify at build time).

| Option | Shape | Trade-off |
|---|---|---|
| **Light** | App on SQLite, Phoenix for tracing, LiteLLM stateless | Smallest VPS, fewest moving parts; Phoenix's UI is less polished than Langfuse's |
| **Middle** | App + LiteLLM on Postgres, Phoenix on Postgres | One real database for everything; still light |
| **Hosted tracing** | Either of the above, traces to Langfuse Cloud | Best tracing UI, nothing to run; family drafts and prompts leave the VPS for a third party |
| **Full self-host** | Postgres + self-hosted Langfuse | Richest tooling; biggest VPS and most ops |

Current lean: **Light**, upgrading to Middle if SQLite gets in the way. Tracing stays behind OpenTelemetry, so moving to Langfuse later is a config change.

### 6.11 Relationship to the existing `content-workspace/`

- Aaron's profile is seeded from `content-workspace/_config/*.md`.
- The `blog-post` template's stage prompts and gate questions are derived from `01_research/` through `04_publish_amplify/` `CONTEXT.md` and the `write-blog` / `publish-blog` skills.
- The existing Claude Code workflow stays usable in parallel until the `blog-post` template reaches parity (end of phase 2); then `content-workspace/` gets a note pointing to Studio and becomes legacy.
- Separately (not part of Studio): the three finished pieces still in active stage folders should be archived.

## 7. Phases

| Phase | Delivers | Done when |
|---|---|---|
| **1. Foundation + research/outline** | UX design (first; it drives the stack decision in §6.10), VPS stack (app, database, LiteLLM, tracing, object storage), Tailscale to PC, auth + invites, profiles (Aaron's seeded), template engine, board + "Needs me" + card detail + timeline, `blog-post` stages 1–2: Deep Research adapter, Claude/Ollama via LiteLLM, gates | Aaron takes a real idea through research and outline in Studio, with Deep Research automated and at least one mundane step on Ollama, every call traced |
| **2. Draft + publish (parity)** | Guided profile setup for family members, drafting editor + chat, constraint lint, summary/social hooks, publish stage (GitHub commit + deploy watch, LinkedIn human step + back-link, Bluesky API), close-out summary, archival | Aaron publishes a post end-to-end in Studio; a family member finishes a piece without Aaron at the keyboard |
| **3. Diagrams & images** | `image`/`diagram` kind: ComfyUI adapter, diagram generation (e.g. Mermaid/SVG) as artifacts usable in posts | A post ships with a generated diagram and a ComfyUI image |
| **4. Short video** | `short-video` template, `tts` (ElevenLabs + local), `avatar-video` (ComfyUI + HeyGen), render, disclosure + consent gate | A 30–60s short produced end-to-end, once with ComfyUI and once with HeyGen, costs compared on the card |
| **5. Long video** | `long-video` template | Out of scope here |

## 8. Success measures

- Aaron's next blog post goes through Studio, and he'd choose Studio over the terminal for the one after.
- At least one family member completes a piece on their own.
- Every AI call in a piece is traceable from its card to the full prompt and response.
- Monthly AI spend is visible to the dollar, split local ($0) vs cloud.
- Aaron can explain (and blog about) how routing, gates, retries and tracing work, because he built them.

## 9. Left to the builder

- Web framework, UI library, database, job-queue library, auth library, tracing backend (per §6.10's decision rule and leans).
- Exact template file format (structured config + prompt markdown is the requirement).
- Artifact diff UI details.
- Where the new repo lives and its name (Aaron to name; `content-studio` as placeholder).
- Remotion/ffmpeg render location (phase 4 decision).
