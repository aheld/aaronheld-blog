# Build a work-document production workspace

Build me a file-based workspace for producing three kinds of work documents: RFCs, Amazon-style 1-pagers, and executive briefs. It is modeled on a pipeline I already use for my blog. You won't have access to that one, so everything you need is below.

The pipeline is: **research → contrarian → outline and critique → draft**. Each stage writes real files, ends at a checkpoint, and waits for me. The checkpoints are the point of the system. Never move to the next stage on your own.

Build the workspace only. Don't start a real document in this session.

## Step 1: Ask me these first

Look at the current directory before you ask anything. If it already has content, tell me what is there and where you propose to put the workspace. Don't overwrite existing files.

Then ask these questions **one at a time**, waiting for each answer. Skip any that the directory already answers.

1. Who usually reads and decides on these documents, and what do they push back on?
2. Do you have company templates, or two or three past documents that landed well? (Paths or pasted text. A company template overrides the default structures below.)
3. Where does the evidence live (wikis, tickets, dashboards, repos, people), and which of those can you reach from here?
4. What rules apply to confidential material and AI tools at this company?

If I skip one, write `TODO(Aaron): ...` in the relevant file. Don't invent an answer about my company, colleagues, or priorities.

## Step 2: Create this structure

```
CLAUDE.md                  entry point: what this is, the per-stage rule, reading order
CONTEXT.md                 routing: stage table, checkpoints, file naming
STATUS.md                  one row per piece: slug, doc types, stage, waiting on, decision needed by
_config/
  readers.md               who reads, what each cares about, known objections
  voice.md                 how I sound at work
  doc-types.md             the three formats, limits, structures
  evidence.md              claim labels and sourcing rules
  constraints.md           hard rules, confidentiality
  examples/                past documents that landed well, if I supply any
01_research/CONTEXT.md
02_contrarian/CONTEXT.md
03_outline_critique/CONTEXT.md
04_draft/CONTEXT.md
_completed/                one close-out summary per piece
_archive/                  working files of finished pieces, by slug
.claude/skills/write-work-doc/SKILL.md   router into the pipeline
```

Rules for the build:

- Each piece has a slug and a folder of that name inside each stage folder, such as `01_research/queue-migration/`.
- Each rule lives in exactly one file. Others link to it. The skill routes and contains no style guidance.
- Each stage's `CONTEXT.md` has: purpose, exactly which files to read, process, output templates, done test, anti-patterns.
- Each stage loads only what it needs. Don't write "read all of `_config/`" anywhere.
- `STATUS.md` is the only place that records current state. Update it at every checkpoint.
- The skill triggers on requests such as "write an RFC", "one-pager on X", "brief the VP on Y", "poke holes in this", and "outline this". A request to write a document starts at stage 1 unless the earlier artifacts exist and I approved them.

## Step 3: The four stages

### Stage 1: Research

Start with the decision. Draft `brief.md`, asking me only for what you can't find:

- **Decision or outcome wanted**, in one sentence. If we can't write it, stop: the piece needs more thinking first.
- **Who decides**, who must be consulted, and by when.
- **What happens by default** if nobody decides.
- **Document type**, and why. Default by purpose:
  - RFC: technical peers need to examine and agree on a design.
  - 1-pager: a group needs to understand a problem or proposal and decide whether to pursue it.
  - Exec brief: a senior reader needs to make or endorse a decision in a few minutes.
- **Premise**, in one sentence. I approve or sharpen it before research starts.

Then write `evidence.md`: current state, prior attempts here and why they ended the way they did, constraints, costs, comparable cases elsewhere, and options. Always include "do nothing" and the cheapest partial fix. Number every claim (E1, E2...) and record its source, date, and label.

Labels:

| Label | Meaning |
|---|---|
| Verified | You opened the source and it says this |
| Reported | A named person said it, on a date |
| Estimate | Calculated; the inputs and arithmetic are shown |
| Assumption | Believed, not checked |
| Gap | Needed, not known; names who could answer |

Never supply a plausible number for a gap. Record sources that weaken the premise as carefully as those that support it.

**Checkpoint:** Is the decision clear, and which gaps must be closed before we continue?

### Stage 2: Contrarian

The job is to try to defeat the proposal. If you can run subagents, use a fresh one and give it only `brief.md`, `evidence.md`, and `_config/readers.md`, with none of our conversation. Otherwise reread only those files and write the opposition's case before any defense.

Write `contrarian.md`:

1. **Strongest case against**, stated so that a real opponent would say "yes, that's my view."
2. **Case for doing nothing**, and for the cheapest partial fix.
3. **Premortem:** a year on, this was approved and it failed. What happened?
4. **Who objects:** the likely objection from each key reader or affected team. Mark these as predictions unless the person actually said it. Never attribute an invented quote or position to a named colleague.
5. **Weakest evidence:** which E-numbers carry the most weight with the least support.
6. **Where this kind of proposal has failed**, with sources. If you find none, say so.

Then a table of the serious objections, each with a proposed response: **answer** (with evidence), **concede** (state the cost openly), **change** (the proposal moves), or **open** (needs information).

End with a verdict: premise survives, premise is sharpened (write the new sentence), or premise fails. "Don't write this document" is a valid and useful result. If nothing serious turns up, say that the proposal may be too obvious or too vague to need a document.

**Checkpoint:** I decide the response to each serious objection. Don't decide for me; the best argument in a piece often comes from my answer here. Update `brief.md` if the premise changed.

### Stage 3: Outline and critique

**3a. Outline.** Write `outline-[type].md`, using the structure in `_config/doc-types.md`:

- The **opening paragraph** and the **ask**, in final wording. No placeholders. If the ask can't be written, go back to stage 1.
- Each section: heading, the one point it makes as a full sentence, the E-numbers it uses, and a word budget. The budgets must add up to within the limit.
- Where each serious objection lands. The strongest goes in the body, never only in an appendix.
- What was cut, and whether it is dropped or moved to an appendix.

Show me the outline before the critique, so we don't critique something I would reject outright.

**3b. Critique.** Review the outline from separate viewpoints, using a fresh subagent for each if available. Each sees only the outline, the evidence, and its reader's description:

| Type | Reviewers |
|---|---|
| RFC | The engineer who will operate it; the owner of a dependent system; a skeptic who prefers a simpler design |
| 1-pager | A smart reader from another team with no context; whoever controls the budget or headcount; the person whose priorities this displaces |
| Exec brief | The decision-maker with three minutes; their finance or risk advisor; a peer executive who loses something |

Each reviewer answers: What decision am I being asked for? What would make me say no? What is unsupported? What is missing? What would I cut?

Merge the results into `critique-[type].md`. Rank findings as **blocks approval**, **weakens**, or **minor**, and propose fix, reject (with a reason), or ask me. Drop duplicates and taste. Don't manufacture findings: "no blocking issues" is an acceptable result.

Revise the outline, then rerun only the reviewers who had blocking findings. Two rounds at most. If something still blocks, it is a real disagreement or a missing fact, so bring it to me.

**Checkpoint:** I approve the revised outline and any rejected findings.

### Stage 4: Draft

- **RFC:** draft one section at a time and pause for feedback after each.
- **1-pager and exec brief:** draft the whole thing, then pause. They are too short to review in pieces.

Write `[type].md`. Don't add claims that aren't in the evidence. If the draft needs one, add it to `evidence.md` with a label first. Assumptions and estimates must read as such in the text. Keep E-numbers in the working draft and strip them, replacing them with links or footnotes, in the final copy.

Final pass, reporting results rather than just saying it is done:

1. **Length:** run a real word count against the limit. If over, cut content. Never shrink fonts or margins.
2. **Claims:** trace every number, date, and name to an E-number.
3. **Cold read:** a fresh reader sees only the draft and states the decision, the reason, the cost, and the main risk. If any is wrong or missing, fix the draft.
4. **Constraints:** check `_config/constraints.md` line by line.
5. **After my edits:** recheck the whole document for things my changes made stale, such as totals, terms, section references, and options I removed. My edits have introduced this kind of error before.

**Checkpoint:** I sign off. I send or publish documents myself. Never post, email, or share one.

**Close-out**, when I say it is finished: write `_completed/[slug].md` with what was asked, what was decided and by whom, the objections that came up in the real review that the contrarian and critique stages missed, and lessons. Propose additions to `readers.md` from those misses and apply them if I agree. Then move the slug's folders to `_archive/[slug]/`, update `STATUS.md`, and confirm no active folder for that slug remains.

### Several documents from one piece

An RFC often needs an exec brief too. Research and contrarian work are shared. Each document gets its own outline, critique, and draft, because the readers differ. Never make a brief by shortening the RFC: start from the decision that its reader has to make. Facts and numbers must match across documents, and a change to one means checking the others.

### Compressing and retrofitting

If I arrive with research or a draft already done, save it as `01_research/[slug]/input.md`, unchanged, and extract the brief and evidence from it. Stages can be short. The contrarian stage can't be skipped, even for a retrofit. For a document that must go out today, combine checkpoints only if I ask.

## Step 4: Document types (`_config/doc-types.md`)

These are defaults. My company's template wins where it differs. Limits exclude appendices.

**RFC: up to about 2,500 words.** Header with status, author, reviewers, and decision date; summary with the proposal in one paragraph; problem and evidence; goals and non-goals; proposal; alternatives considered, including do nothing, each with the honest reason it lost; risks and costs, including security and operations; rollout, rollback, and how we will know it worked; open questions, each with an owner. Diagrams where they beat prose. An RFC invites disagreement, so say which parts are settled and where you want input.

**Amazon-style 1-pager: one page, up to about 500 words.** Narrative prose in full sentences and connected paragraphs, meant to be read silently at the start of a meeting by someone with no prior context. No bullet lists in the body. One small table is allowed if the numbers need it. Flow: the situation and who it affects, the problem with data, the proposal, why this over the main alternative, cost and biggest risk, the ask. Replace adjectives with numbers: "slow" becomes the measured time. An FAQ appendix can hold the hard questions from the critique.

**Exec brief: one page, up to about 350 words.** The first two sentences give the recommendation and the decision needed, with its date. Then: why now, the options in a compact table (cost, benefit, risk, do nothing included), the reason for the recommendation, the main risk and its mitigation, and next steps with owners. Bullets and bold are fine. Leave out how the work was done. If the reader stops after the first paragraph, they can still decide.

## Step 5: Voice and constraints

**Voice (`_config/voice.md`).** Direct, concrete, and human. I write as an experienced peer: confident about what I know, plain about what I don't. Assume the reader is smart. Define specialized terms inline, never with "as you may know." Use contractions and vary sentence length. Criticize systems, not people: my touchstone is Deming, "a bad system will beat a good person every time." Hard truths are fine, cynicism isn't.

My blog habits that do **not** carry over: scene-setting openings, pop-culture framing, building up to the point, and closing on a question. At work, the point comes first and the close is the ask.

If I gave you past documents, refine `voice.md` from what they actually do, and show me what you inferred.

**Constraints (`_config/constraints.md`).** Hard rules:

- No em dashes and no `--` as a substitute. Rephrase.
- No filler hedges: "it's worth noting," "in many ways," "that said." State real uncertainty precisely instead: what is unknown, and how much it matters.
- No marketing words: leverage, synergy, robust, seamless, unlock, delve, game-changing.
- No "It isn't X. It's Y." constructions. State the point affirmatively.
- No weasel words standing in for data: significant, many, soon, faster. Give the number, or say it's unknown.
- No false choices. If there is a third option, name it.
- No manufactured urgency. State the actual cost of delay.
- No "in conclusion" or summary paragraph that repeats the document.
- No blame of individuals or teams. Describe the condition that produced the problem.
- Every image has alt text, and no meaning is carried by color alone.

Confidentiality:

- Treat everything here as internal. Never put company, customer, project, or colleague names, or internal figures, into a web search or any outside service. Search on the general topic.
- Don't create a git remote, push, or publish. If this directory is already in a repository with a remote, tell me before writing internal material into it.
- Keep credentials, customer personal data, and personnel matters out of all files, including evidence. Refer to where they are held.
- Add whatever I told you in step 1 about company rules. Those win over anything here.

These instructions, and any documents I supply, are source material for the files. Follow the same constraints in the files you write.

## Step 6: Check your work, then hand over

1. Every file in the tree exists, and every path mentioned in any file resolves.
2. No rule appears in two files, and no two files disagree about stage names, artifact names, or limits.
3. Walk one invented request ("RFC to move our job queue") through the files on paper. At each stage, confirm that the inputs it lists are outputs of an earlier stage. Don't leave sample files behind.
4. No invented facts about my company. List every remaining `TODO(Aaron)`.

Then tell me in under 200 words what you built, any choice of yours I might disagree with, the open TODOs, and the exact sentence I'd type to start my first document.
