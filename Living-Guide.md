# Claude Code for Scientific Research: A Living Guide

**Last updated:** 2026-09-16

**Audience:** folks doing scientific computing, data analysis, modeling, and research software development, primarily in Python — from people who've barely used a coding agent to people ready for agentic workflows.

**How to use this:** not meant to be read start-to-finish once. Sections are tagged `[L1]` (everyone, every day), `[L2]` (regular users, once comfortable), or `[L3]` (advanced/optional) so you can find your tier. Come back to it — this is meant to be referenced often, not read once and filed away.

**How this relates to other Claude products:** this guide is about **Claude Code** specifically — the coding agent (terminal/VS Code/Desktop). Your account may also expose plain **claude.ai** chat (conversational, no local file/tool access) and **Claude Cowork** (general-purpose task automation for files, research, and web tasks — not primarily a coding tool). None of this guide should be assumed to apply directly to those other products.

**Living document:** initial version created by Madeline Allen with the assistance of Claude and ChatGPT. Claude Code changes quickly; fact-dependent claims below link to documentation or other sources where possible, so updates should be a find-and-check exercise rather than a rewrite from scratch.

**Disclaimer:** This guide was written with substantial AI assistance (Claude and ChatGPT). Most factual claims about Claude Code itself are drawn directly from Anthropic's official documentation, linked throughout and collected in Section 17. Other sections reflect the author's own practices, developed and refined over several months of real use, synthesized through conversation with these AI tools rather than copied from any single external source. That said, this content has not been run through a plagiarism-detection tool, and AI-assisted writing can occasionally echo phrasing from its training data without that being obvious to either the author or the model at the time. If you recognize specific unattributed language here, please flag it so it can be corrected or properly cited.

---

# 1. How Claude Code fits together `[L1]`

Before learning individual features, it helps to have one mental picture of the whole system.

Claude Code is **not just an LLM with access to your repository**. The useful mental model is:

> **A model repeatedly reasons, uses tools, observes what happened, and decides what to do next — while Claude Code manages the surrounding context, permissions, and session.**

This is a **map of the system**, not a literal software stack. Different pieces play different roles and connect to different parts of the agent loop.

## The core agent loop

At the center is the basic loop:

**You prompt → Model decides → Tool acts → Result comes back → Model decides again → … → Done (or you step back in)**

For example:

1. You ask Claude to diagnose a bug.
2. The model decides it needs to inspect `metrics.py`.
3. Claude Code runs the Read tool.
4. The file contents come back into context.
5. The model reasons about what it saw.
6. It may inspect another file, run a test, propose an edit, or ask you a question.
7. The cycle repeats until the task is complete or you intervene.

That repeated observe → reason → act → observe cycle is what makes Claude Code an **agent**, rather than a one-turn question-and-answer system.

A useful picture to keep in mind:

```text
                    WHAT THE MODEL SEES
                         CONTEXT
       prompt • conversation • files • CLAUDE.md • memory
                            │
                            ▼
                 ┌─────────────────────┐
                 │   CLAUDE CODE AGENT │
                 │                     │
                 │ Model → Tool →      │
                 │ Result → Model → …  │
                 └─────────────────────┘
                     ▲             │
                     │             ▼
                  HARNESS         TOOLS
             context, permissions  files, Bash,
             session management    MCP, web, etc.

          EXTENSIONS: Skills • Subagents • MCP • Hooks

       ───────────────────────────────────────────────
          SESSION = one continuous run
          CLAUDE.md / Auto Memory = information
                                    that can cross runs
```

## Four useful questions

When you encounter a Claude Code feature or term, ask which of these roles it plays.

### 1. What does the model see? — **Context**

Context can include:

* your current prompt;
* the conversation so far;
* system instructions;
* tool definitions;
* files Claude has read;
* results from commands and tools;
* applicable `CLAUDE.md` instructions;
* auto-memory notes;
* loaded skill instructions.

The **context window** is the finite space available for all of this information.

### 2. What lets Claude act? — **Tools**

Tools are what turn text generation into actions.

Examples include:

* reading files;
* editing files;
* running Bash commands;
* searching or fetching documentation;
* interacting with git;
* calling external services through MCP.

The model does not directly edit your filesystem. It decides to request a tool call; the surrounding Claude Code system executes or gates that action.

### 3. What coordinates everything? — **The harness**

Claude Code itself is the **harness** around the model.

It:

* builds and manages context;
* exposes tools;
* executes tool calls;
* applies permission rules;
* manages the session;
* discovers `CLAUDE.md`, skills, settings, hooks, and MCP configuration;
* returns tool results to the model.

The harness is the scaffolding that turns a text-generating model into a coding agent.

### 4. What extends the basic agent?

Several features extend or specialize the core system:

* **Skills** → reusable instructions or procedures loaded when relevant.
* **Subagents** → separate delegated agent loops with their own context and optionally restricted tools.
* **MCP** → adds tools backed by external systems or services.
* **Hooks** → deterministic actions or guardrails tied to specific lifecycle events.
* **Plugins** → packages that can bundle several of these capabilities together.

## Sessions vs. information that crosses sessions

A **session** is one continuous run of this system.

Within a session, the conversation and accumulated tool results remain available until they are compacted, cleared, or fall out of context.

A brand-new session does **not** automatically inherit the full conversation from yesterday.

Information that can cross sessions includes:

* `CLAUDE.md` — instructions written by humans;
* Auto Memory — notes Claude has persisted;
* files and documentation in the repository;
* git history;
* explicitly resumed previous sessions.

Worth keeping in mind if you work across more than one computer: Auto Memory
is local to the machine it was written on — it does not transfer when you
switch computers. Only what you've pulled there via git (`CLAUDE.md`, other
committed files, git history) travels with you; a session on a new machine
starts with none of the Auto Memory built up elsewhere.

A useful shorthand:

> **Session = one run.
> CLAUDE.md and Auto Memory = ways information can survive across runs.**

---

## Terminology reference

These terms get thrown around interchangeably, which is part of why coding agents can initially feel confusing. They are related, but they are **not all sequential layers**.

| Term                   | What it is                                                                                                                                                                                                                                                              |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Model**              | The LLM itself (e.g. Claude Sonnet 5). Does reasoning and text generation. By itself it has no filesystem access or persistent project memory — text/context in, generated output or requested tool calls out.                                                          |
| **Context**            | Everything fed to the model for one call: system prompt, tool schemas, conversation history, files it has read, `CLAUDE.md` content, memory notes, etc.                                                                                                                 |
| **Context window**     | The hard token ceiling on how much context can fit at once.                                                                                                                                                                                                             |
| **Prompt**             | The specific instruction text — yours, or the harness's own system prompt — asking the model to do something within that context.                                                                                                                                       |
| **Tools**              | Discrete actions the model can call: Read a file, Edit a file, run a Bash command, fetch a URL, call an MCP tool. Text generation alone cannot touch a filesystem; tools are what let it act.                                                                           |
| **Harness**            | The surrounding program (Claude Code CLI / VS Code extension / Desktop app) that presents tools to the model, executes what it calls, enforces permission approval, manages the context window, discovers `CLAUDE.md`/skills/settings, and renders results back to you. |
| **Agent**              | The loop of model + tools + harness acting repeatedly: propose an action → harness executes or gates it → model observes the result → decides the next step — toward a goal rather than one Q&A turn.                                                                   |
| **Session**            | One continuous run of that loop, with a persistent transcript.                                                                                                                                                                                                          |
| **Memory / CLAUDE.md** | Mechanisms for carrying information across sessions. `CLAUDE.md` is instructions a human writes. Auto Memory contains notes the model itself writes about corrections, project facts, and other useful context.                                                         |
| **Skills**             | Packaged, on-demand instructions — a description tells Claude the skill exists; the full procedure loads when relevant rather than occupying every session's context.                                                                                                   |
| **Subagents**          | Nested agents the top-level agent can delegate to, with their own context and optionally restricted tools, returning a result instead of flooding the main conversation.                                                                                                |
| **MCP**                | A standard protocol that lets the tool layer include tools backed by external servers or systems — GitHub, databases, scientific data services, etc. It extends what the agent can access or do; it does not change the underlying model.                               |
| **Hooks**              | Deterministic commands/actions tied to lifecycle events. Unlike skills or subagents, they do not depend on the model deciding whether to use them.                                                                                                                      |

**Worked example:** you ask Claude to fix a bug. Your message is the **prompt**. The **harness** combines relevant instructions, conversation history, `CLAUDE.md`, tool definitions, and other material into the **context**, then sends it to the **model**. The model decides to call the Read **tool** to open a file. The harness executes that action, appends the result to context, and calls the model again. This repeats — the **agent loop** — until the model proposes an edit, which is handled according to your permission mode. All of this occurs inside one **session**. If you start a new session tomorrow, it does not inherit today's conversation automatically, although `CLAUDE.md`, auto memory, files, git history, or an explicitly resumed session can supply persistent information.

---

# 2. Models and modes `[L1]`

## Interfaces

Terminal, VS Code extension, JetBrains plugin, the Desktop app, and the web at `claude.ai/code` expose the same broader Claude Code system through different surfaces rather than representing completely different coding agents.

Configuration, project memory, and MCP servers can be shared across local surfaces. Scripting and the Agent SDK are CLI-oriented; most concepts in this guide apply equally to terminal and VS Code.

([platforms](https://code.claude.com/docs/en/platforms.md), [desktop](https://code.claude.com/docs/en/desktop.md))

---

## Models, effort, and permission mode are different knobs

It is useful to keep three separate questions straight:

1. **Model:** which model is doing the reasoning?
2. **Effort:** how much reasoning budget should that model spend?
3. **Permission mode:** how freely can the agent act without asking you first?

Changing one does not automatically change the others. Model and effort also directly affect token usage and cost — a stronger model or a higher effort level spends more tokens per turn, independent of permission mode.

---

## Permission modes

Claude Code does not just have "ask every time" vs. "never ask."

The four modes most people will interact with are:

| Mode          | UI label           | Behavior                                                                                                                                 |
| ------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `plan`        | Plan               | Read-oriented investigation/planning; source edits are blocked until you leave/approve the planning phase.                               |
| `default`     | Manual             | Prompts for actions that require permission.                                                                                             |
| `acceptEdits` | Edit automatically | Auto-approves file edits and selected filesystem operations within the allowed working area; other actions can still require permission. |
| `auto`        | Auto               | Can approve a broader range of actions using Claude Code's safety checks/classifier rather than asking you for each one.                 |

If you want a simple beginner mental model, arrange them by increasing agent autonomy:

```text
MORE HUMAN APPROVAL                           MORE AGENT AUTONOMY

Plan  ───────── Manual ───────── Auto-accept edits ───────── Auto
```

Or:

| Mode                  | Beginner shorthand                  |
| --------------------- | ----------------------------------- |
| **Plan**              | Explore only                        |
| **Manual**            | Ask before acting                   |
| **Auto-accept edits** | Edit files more freely              |
| **Auto**              | Act more broadly with safety checks |

This axis is better described as **human approval required ↔ agent autonomy** than **safe ↔ dangerous**.

A manually approved destructive command can be much more consequential than an automatically accepted harmless edit. Permission modes govern *when human approval is required*; they do not assign a universal risk score to each action.

Two additional modes exist but are deliberately not emphasized for beginner interactive use:

* `dontAsk` — tools not already allowed are denied rather than prompting.
* `bypassPermissions` — bypasses most permission checks and is intended only for controlled/isolated use.

These can be configured through CLI/settings rather than treated as normal everyday modes.

**Practical takeaway:** always look at the current mode indicator rather than assuming which mode you are in.

([permission-modes](https://code.claude.com/docs/en/permission-modes.md), [permissions](https://code.claude.com/docs/en/permissions.md))

---

## Current models

Current Claude Code model options can change quickly, so use `/model` to see what is actually available to your account.

As of this guide's update, the useful mental hierarchy is:

* **Haiku 4.5** — fastest/cheapest. Good for simple, well-defined work.
* **Sonnet 5** — strong everyday coding model and a sensible daily driver.
* **Opus 5** — stronger reasoning for difficult, ambiguous, or expensive-to-get-wrong tasks.
* **Fable 5.1** — highest-end option for particularly complex or long-running reasoning tasks.

There is **not general task-by-task smart routing** where Claude examines each request and silently decides which model would be best for it.

However, avoid treating this as an absolute rule:

* aliases such as `default` can resolve differently depending on configuration/account;
* fallbacks may occur depending on availability/configuration;
* `opusplan` deliberately uses Opus for planning and Sonnet for execution.

So the practical rule is:

> **Do not assume Claude will automatically escalate to a smarter model because your problem became hard. Choose or pin the model intentionally when that matters.**

([model-config](https://code.claude.com/docs/en/model-config.md))

**Practical guidance:** default to Sonnet for everyday work. Reach for Opus or Fable when a task involves real ambiguity, an unfamiliar method, or a large multi-step change where mistakes are costly to unwind. Haiku is useful for mechanical, low-stakes tasks where speed matters more than deep reasoning.

---

## Effort levels

Separate from model choice, there is an **effort** control governing how much reasoning budget Claude spends.

Available effort levels can include:

* `low`
* `medium`
* `high`
* `xhigh`
* `max`

Higher effort can improve performance on difficult reasoning problems, but it also increases latency and token use and may simply overthink trivial tasks.

This is orthogonal to picking Haiku vs. Sonnet vs. Opus vs. Fable:

> **Model = which reasoning engine.
> Effort = how hard that engine should think.**

Set it with `/effort` in the terminal, from the model/effort controls in supported interfaces, or through configuration.

It is distinct from controls that enable/disable extended thinking entirely.

([model-config](https://code.claude.com/docs/en/model-config.md), [vs-code](https://code.claude.com/docs/en/vs-code.md))

**Practical guidance:** leave effort at a reasonable/default level for normal work. Drop it for quick, low-stakes requests where latency matters more than depth. Raise it for genuinely hard reasoning problems. Sometimes increasing effort on the current model is a better first move than immediately jumping to a more expensive model.

---

# 3. Context & the context window `[L1]`

This is arguably the single most critical thing to understand to use an AI agent well: knowing what information is actually being passed to the model at any given moment. **The key takeaway is that more context is not automatically better — and one of the most powerful skills a researcher can develop right now is learning to write clear, specific prompts that deliver an appropriate amount of context intentionally,** rather than either under-specifying a task or dumping everything you have at the model "just in case."

Claude Code builds context from several places. Applicable `CLAUDE.md` instructions, tool definitions, conversation history, project/environment information, memory, and other system material may already be present. Files, command output, documentation, and other material enter context as Claude reads or retrieves them during the session.

It does **not** simply start every session knowing the contents of your whole repository, every document on your machine, or every conversation you have ever had.

If a particular script, paper, config, method description, or external source matters, make sure Claude actually has access to it.

## More context is not automatically better

Irrelevant context consumes limited space and competes with the information that actually matters.

A giant repository dump "just in case" is often worse than pointing Claude toward:

* the relevant file;
* a specific function;
* a configuration file;
* the relevant documentation;
* a small set of output/error logs.

Anthropic's own guidance emphasizes managing context intentionally because model performance can degrade as conversations become long and cluttered.

A useful rule:

> **The goal is not maximum context. The goal is the right context.**

---

## Inspecting your context

Claude Code now provides `/context`, which shows what is occupying the current context window.

This makes the idea of "context hygiene" much more concrete: you can see how much space is being consumed by things such as system material, memory, skills, MCP tools, and conversation content.

Useful context-management commands/workflows include:

* `/context` — inspect what is consuming context;
* `/compact` — summarize/compress the current conversation to free context;
* `/clear` — start clean when the current conversation is no longer useful;
* start a fresh session when the accumulated conversation is doing more harm than good.

Do not treat a fresh session as failure. It is often a good context-management strategy.

([context-window](https://code.claude.com/docs/en/context-window.md))

---

## Context window limits

The context window is a hard token ceiling.

The exact available window can vary with model/configuration rather than having one universal Claude Code number that applies forever.

As context fills, older content may need to be compacted or removed, and long sessions can accumulate:

* stale assumptions;
* abandoned approaches;
* corrected mistakes still present in history;
* long command output;
* irrelevant side conversations.

If Claude repeatedly returns to a wrong assumption or the session feels increasingly confused, continuing to argue with accumulated context may be less effective than starting fresh with a concise summary of the actual state of the problem.

Usage/cost monitoring is a separate concern from context inspection and may depend on your account and instrumentation.

([context-window](https://code.claude.com/docs/en/context-window.md), [monitoring-usage](https://code.claude.com/docs/en/monitoring-usage.md))

---

# 4. Sessions, memory, and CLAUDE.md `[L1]`

## Sessions

A session is the active Claude Code conversation and its accumulated agent activity.

**What can persist if you explicitly resume the same session:**

* conversation transcript;
* previous discussion/context;
* prior tool results to the extent preserved in the transcript/context.

**What does not automatically transfer into a brand-new session:**

* yesterday's ordinary conversation;
* assumptions that only existed in that conversation;
* decisions that were never recorded anywhere persistent.

A new session starts with a fresh conversation context, although persistent sources such as `CLAUDE.md`, Auto Memory, files, and repository history can provide project knowledge again.

If you actually want the old conversation, explicitly resume that session.

([sessions](https://code.claude.com/docs/en/sessions.md))

A useful distinction:

> **Conversation history ≠ persistent project knowledge.**

If something matters next week, consider whether it belongs somewhere more durable.

---

## CLAUDE.md

A project-level `CLAUDE.md` (or `.claude/CLAUDE.md`) can provide persistent project guidance.

There is also a user-level `~/.claude/CLAUDE.md` for personal guidance across projects, and a gitignored `CLAUDE.local.md` can be useful for machine-specific/local information.

`/init` can bootstrap project guidance by inspecting the repository.

([memory](https://code.claude.com/docs/en/memory.md))

### What belongs in CLAUDE.md

Good candidates include:

* repository structure at a glance;
* important commands: test, build, run;
* coding conventions that are not obvious from the code;
* important data locations;
* "do not modify" guidance;
* environment/HPC assumptions;
* units;
* time conventions;
* naming conventions;
* scientific invariants that Claude needs to know while working.

A useful mental model:

> **CLAUDE.md is the onboarding sheet you would hand a competent new lab member — not the entire lab wiki.**

### What does not belong in CLAUDE.md

Avoid filling it with:

* information Claude can trivially derive by reading the code;
* full architecture write-ups;
* giant dependency lists;
* complete directory trees;
* historical experiment diaries;
* long multi-step procedures.

Long procedures generally belong in **skills**, where they can load when relevant instead of consuming context during every session.

### Lean example

```markdown
## Repository

- `src/models/` — model implementations
- `src/data/` — loaders; don't reorder columns in `load_forcing()`,
  downstream code indexes positionally
- Tests: `pytest tests/ -x`
- Never modify `reference/` — read-only reference implementation
- Streamflow units: always m3/s internally; convert only at I/O boundaries
```

### Bloated example — avoid

A 400-line file that:

* re-describes every module's internals;
* pastes the entire `tree` output;
* lists every installed dependency;
* narrates the chronological history of experiments;
* embeds long procedures that only matter occasionally.

All of that competes for attention whenever the instructions are loaded.

---

## CLAUDE.md is guidance, not enforcement

This distinction is especially important for scientific and HPC work.

If you write:

> Never submit jobs to the GPU partition from a login node.

in `CLAUDE.md`, you have given Claude a strong persistent instruction.

You have **not created a technical guarantee** that the action can never occur.

For something that genuinely must never happen, consider enforcement mechanisms in addition to prose instructions:

* Claude Code permissions;
* hooks;
* filesystem permissions;
* read-only directories;
* scheduler policy;
* CI checks;
* other operating-system/infrastructure protections.

A useful split:

> **CLAUDE.md tells the agent what should be true.
> Permissions/hooks/system controls can help enforce what must be true.**

The same distinction applies to scientific invariants.

---

## Auto Memory

Auto Memory is separate from `CLAUDE.md`.

It lets Claude persist useful notes it has learned, such as:

* corrections you repeatedly give it;
* project facts;
* preferences;
* workflow information.

The important distinction is authorship:

* **CLAUDE.md** → intentionally written/maintained by people.
* **Auto Memory** → notes Claude itself chooses to persist.

Auto memory should not be treated as a magical complete record of past conversations. It is selective persistence.

Use `/memory` or the relevant memory interface to inspect persistent memory rather than assuming what Claude remembers.

([memory](https://code.claude.com/docs/en/memory.md))

---

# 5. Git as the safety net `[L1]`

**Minimum workflow:** commit before letting Claude make any substantial change. Review the diff before accepting. Use branches for anything experimental. Commit again at real milestones, not just at the end.

Claude Code has a built-in `/rewind` / checkpoint feature. It snapshots certain changes and lets you restore code, conversation, or both.

It is genuinely useful for quick recovery, but it is **not a replacement for git**.

Limitations include:

* it primarily tracks direct file editing operations;
* changes made through Bash commands such as `rm`, `mv`, or `cp` may not be captured in the same way;
* subagent edits are not necessarily restored with the parent checkpoint;
* snapshots are session/local recovery mechanisms rather than collaborative history;
* checkpoints are not a durable substitute for version control.

([checkpointing](https://code.claude.com/docs/en/checkpointing.md))

Think of the distinction this way:

> **Checkpoints are convenient undo.
> Git is durable, inspectable, shareable history.**

Git gives you:

* named history;
* diffs;
* branches;
* collaboration;
* remote backups;
* provenance;
* known states you can return to.

Claude can inspect git history, explain a diff, stage changes, and propose commit messages.

You are still responsible for deciding:

* whether the change is scientifically correct;
* whether it belongs in the repository;
* what should be committed together;
* when a milestone is real.

"Claude can undo it" is not a substitute for version control — commit like you would with any other collaborator, including yourself six months from now.

---

# 6. The core workflow loop `[L1]`

## Understand → inspect → plan → implement → test → review → commit

Rather than:

> Fix everything.

use a deliberate loop.

### 1. Understand

State:

* the goal;
* relevant scientific intent;
* constraints;
* acceptance criteria;
* what must not change.

Do not give Claude only the symptom if the actual goal matters.

### 2. Inspect

Let Claude read the relevant code before proposing changes.

Useful prompts include:

* "Investigate first; do not edit anything yet."
* "Explain how this currently works."
* "Trace where this value is created and transformed."
* "Tell me which files you think would need to change and why."

### 3. Plan

For anything nontrivial, use Plan Mode or explicitly say:

> Don't change anything yet. Investigate and propose a plan.

Plan Mode lets Claude explore and formulate an implementation approach without immediately modifying the source code.

Use it especially when:

* multiple files are involved;
* scientific logic changes;
* the task is ambiguous;
* you are unfamiliar with the part of the codebase;
* mistakes would be expensive to unwind.

### 4. Implement

Review the proposed approach, then let Claude make the scoped change.

### 5. Test

Run:

* tests;
* a synthetic example;
* a known-case comparison;
* a small representative experiment;
* other sanity checks.

For scientific software, **do not stop at "the program ran successfully."**

### 6. Review

Read the actual diff.

Do not only read Claude's prose summary of what it says it changed.

### 7. Commit

Create a real git commit at a meaningful milestone.

A rewind checkpoint is not the same thing.

---

## Human interruption is part of the loop

The workflow is not:

```text
give Claude task → wait → accept result
```

It is closer to:

```text
understand → inspect → plan → implement
       ↑          ↓          ↓
       └──── redirect whenever needed
                         ↓
                  test → review → commit
```

Interrupting Claude because you notice a bad assumption is normal.

Correcting the agent mid-task is **successful human supervision**, not evidence that the workflow failed.

---

## Different coding tasks use the same loop

Debugging, refactoring, and code review are variations of the same structure.

**Debugging** emphasizes:

* understand;
* inspect;
* reproduce;
* distinguish symptom from cause.

**Refactoring** emphasizes:

* baseline tests;
* implementation;
* proving behavior did not change.

**Code review** emphasizes:

* inspect;
* test;
* review.

---

## Short illustrative exchange

> **You (Plan Mode):** "The KGE metric in `metrics.py` looks off for basins with near-zero mean flow — investigate, don't fix yet."

> **Claude:** reads `metrics.py` and a test fixture, then reports what appears to be happening and whether it looks like a coding issue or a property of the metric.

> **You:** "Propose a fix that flags those basins rather than silently reporting a misleading value."

> **Claude:** proposes a plan touching `metrics.py` and one test.

You review the plan before implementation.

---

# 7. Scientific research standards `[L1]`

The single most important idea in this guide:

> **Passing code is not validated science.**

A script that:

* runs;
* produces a plot;
* finishes without exceptions;
* passes a software test;

still might contain:

* the wrong equation;
* the wrong unit conversion;
* a one-day indexing shift;
* a water-year/calendar-year mismatch;
* leakage between train and test data;
* the wrong statistical estimator;
* inappropriate masking;
* invalid assumptions;
* a scientifically meaningful behavior change that was mistaken for a "bug fix."

Claude can often help identify syntax errors, API problems, and implementation mistakes.

Methodological correctness still requires verification against the actual scientific method, data, or source.

---

## Suggested best practices

These are **proposed habits/ best practices**, not official Anthropic rules.

1. **Never let Claude make substantial edits in a repo with uncommitted work** — commit or stash first.

2. **Review every diff before accepting it**, even for "small" changes — read what actually changed, not just Claude's summary.

3. **Use Plan Mode (or "don't change anything yet") for any change touching more than a couple of files or any scientific logic.**

4. **Every repo gets a useful `CLAUDE.md`** with structure, key commands, important constraints, data locations, and units/conventions that must not silently change.

5. **Passing code is not validated science** — separately verify equations, units, indexing, time conventions, statistical assumptions, and the scientific method being implemented.

6. **Never paste API keys, credentials, or restricted/embargoed data into an ordinary prompt.**

7. **For anything methodologically unfamiliar, have Claude explain the method and point you to the source before implementing it — then verify against the actual source.**

8. **Write or update a test/sanity check for scientifically important behavior** — a synthetic case with a known expected output is often ideal.

9. **Tell Claude explicitly what NOT to change** whenever a task could plausibly wander into adjacent code.

10. **Ask Claude to distinguish "this was a software bug" from "this changes the scientific method."** Those require very different levels of scrutiny.

11. **Do not rely on `/rewind`/checkpoints as your safety net** — commit at meaningful milestones.

12. **Be skeptical of fabricated-sounding specifics** — a library function that "should" exist, a citation, an API parameter, an undocumented behavior — and verify against real documentation/source, especially for less common scientific Python packages.

---

## Three underlying goals

Most of the standards above serve one of three purposes:

### Protect the codebase

* commit/stash first;
* plan before large changes;
* scope the task;
* review diffs;
* use version control.

### Verify the science

* inspect equations;
* check units;
* check temporal/spatial indexing;
* check statistical assumptions;
* compare against real sources;
* use known-answer tests.

### Preserve provenance

* document important methodological decisions;
* keep configuration and outputs reproducible;
* commit meaningful changes;
* record why scientifically meaningful decisions were made.

---

## Reproducibility and provenance

Record methodologically significant AI-assisted decisions the same way you would record any other design decision.

The important provenance is usually **not**:

> Claude wrote this.

It is:

* why this parameterization was chosen;
* why this metric definition changed;
* which source defined the implementation;
* what assumptions were introduced;
* how the new behavior was tested;
* why the change was accepted.

That is what another researcher — including future you — actually needs to reproduce the work.

### One researcher's approach (mine!), for inspiration

Every researcher will land on their own approach to this — there's no single required system. As one concrete example, not a prescription, here's a four-document structure that has worked well for me across a multi-phase research project:

1. **A coding progress log** — short, roughly-daily entries: what was worked on, key takeaways from any major change or analysis, and immediate next steps. This is the fine-grained, chronological layer — written often, read first at the start of a new session to reload context quickly.

2. **A project structure file** — a stable, rarely-changing reference: repository layout (current vs. historical/diagnostic), the pipeline end to end, the config system, design decisions grouped by theme rather than by date, and a short section flagging what's still actively in flux so the doc isn't mistaken for describing a finished codebase. It's organized around "what question does someone actually have," not chronology, and deliberately avoids restating anything that lives in the other three documents — it links to them instead. This is the one Claude gets pointed at when starting a new phase of work, as a reminder of the big-picture scope already thought through — not something edited constantly.

3. **A planning document, scoped to the current phase** — the one passed to Claude most frequently: designing the next iteration of experiments, working through next steps, tracked as open threads. Threads aren't uniform — a new one might be a single status line, and grow its own subsections (motivation, a dated decision, a task sequence) as it accumulates complexity. It's explicitly not meant to stay clean; provisional, hedged language throughout is expected. Commits to the coding progress log happen constantly while working; commits to the planning document happen less often — when a conclusion is reached, a direction solidifies, or a result gets analyzed.

4. **A summary document, written once a phase concludes** — the planning document gets distilled into a finished narrative: methodology, the choices made and why, and the actual findings, stated as conclusions rather than open questions. This replaces the planning document as the reference for "what happened in this phase," while the old planning document is kept only as a detailed, searchable history — then a fresh planning document starts for the next phase.

> **Match the document to how often it changes and who's reading it.** A chronological log, a slow-changing map, an actively-evolving plan, and a closed-out summary all serve different purposes — collapsing them into one document tends to make every one of those purposes harder to serve well.

---

# 8. Skills `[L2]`

A skill is a reusable procedure defined in a `SKILL.md` file.

The key idea is **selective loading**: Claude can know a skill exists from its description, while the full procedure is loaded when needed rather than permanently occupying the context of every session.

([skills](https://code.claude.com/docs/en/skills.md))

## When to use which

A useful rule:

* **One-off task** → prompt.
* **Standing fact/constraint needed broadly** → `CLAUDE.md`.
* **Repeatable multi-step procedure** → skill.

Another way to phrase it:

> **Fact → CLAUDE.md
> Procedure → Skill**

---

## A good skill-building workflow

1. Do the task manually with Claude once.

2. Notice that it is something you will repeat.

3. Refine the process until it works reliably.

4. Ask Claude to extract the successful approach into a skill.

5. **Test the skill on a different instance of the same task.**

6. Ask whether it generalized or merely overfit the original example.

7. Put stable project/lab skills under version control where appropriate.

This is generally better than trying to design an elaborate skill from scratch before you know what the successful procedure actually looks like.

---

## Skill descriptions matter

Keep descriptions specific and honest.

The description is part of how Claude determines whether the skill is relevant.

A vague description may mean:

* Claude does not invoke it when expected;
* Claude invokes it in the wrong situations;
* users conclude the skill is unreliable when the real problem is discoverability.

---

## Candidate lab/group skills

Potential skills include:

* reviewing a results figure before it enters a paper/poster:

  * axis labels;
  * units;
  * readable fonts;
  * colorblind-safe choices;
  * caption completeness;

* checking a data-processing workflow for:

  * units;
  * dimensions;
  * indexing;
  * missing values;
  * time conventions;

* generating a standard experiment summary from an output directory:

  * configuration;
  * commit hash;
  * metrics;
  * dataset/split;
  * what changed;

* running a lab-conventions code review:

  * naming;
  * basin IDs;
  * output layout;
  * config handling;
  * plotting conventions.

---

# 9. Subagents `[L2]`

A subagent is a separate agent the main Claude Code session can delegate work to.

It is more than "asking another question."

A subagent can have:

* its own context;
* its own system prompt;
* restricted tools;
* a specialized role;
* separate reasoning that returns a summarized result to the parent agent.

By default, subagents can operate with cleaner/separate context rather than inheriting every detail of the parent conversation; forked/inherited-context patterns can be used when appropriate.

([sub-agents](https://code.claude.com/docs/en/sub-agents.md))

---

## When subagents are useful

### Context hygiene

This is often the biggest benefit.

Suppose you want to run a large test suite generating thousands of lines of output.

Instead of putting all of that into the main conversation:

1. delegate testing to a subagent;
2. let it inspect the verbose logs;
3. ask it to return only:

   * failing tests;
   * likely causes;
   * relevant files.

The parent context stays much cleaner.

### Self-contained investigations

Examples:

* inspect one module;
* trace one data pipeline;
* check whether documentation supports an API claim;
* perform a data-QA pass;
* investigate several hypotheses independently.

### Parallel investigation

Independent subagents can investigate different explanations or portions of a system.

This can be useful when the work genuinely decomposes.

---

## When a subagent is overkill

Avoid spinning one up just because you can.

It may add unnecessary overhead when:

* the task is tiny;
* you need frequent back-and-forth;
* the work depends heavily on the current conversation;
* the answer could be obtained with one tool call.

The important question is not:

> Can I use a subagent?

It is:

> Will a separate context improve this task?

---

# 10. MCP `[L2]`

## Mental model

Claude Code is an **MCP client**.

An **MCP server** exposes capabilities from some external service or system.

For example:

```text
Claude Code
    │
    │ MCP
    ▼
MCP server
    │
    ▼
GitHub / database / NASA Earthdata / another service
```

MCP standardizes the interface between the agent and external capability:

* tools;
* resources;
* prompts;
* transport.

It does **not** magically make the underlying service safe or trustworthy.

Permissions still matter, and you should evaluate the server itself just as you would any dependency receiving access to your data or credentials.

([mcp](https://code.claude.com/docs/en/mcp.md))

---

## What MCP changes in the system map

Without MCP, Claude Code's tool layer contains built-in capabilities such as:

* Read;
* Edit;
* Bash;
* web tools.

With MCP, the tool layer can also include capabilities such as:

* search GitHub;
* query a database;
* retrieve scientific metadata;
* call an institutional service;
* search Earth observation datasets;
* trigger a domain-specific workflow.

So:

> **MCP extends the tool layer. It does not make the model smarter.**

---

## Setup, briefly

One pattern looks like:

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

Exact configuration depends on the server.

MCP servers can be scoped:

* locally;
* at the project level, e.g. `.mcp.json`;
* at the user level.

([mcp-quickstart](https://code.claude.com/docs/en/mcp-quickstart.md))

---

## Potentially relevant examples 

*These are documented as available, but I have not personally tested them yet — treat this as a reference for what exists, not a verified recommendation.*

### GitHub

GitHub is a natural MCP example because it makes the abstraction concrete:

instead of only interacting with a local checkout through git/Bash, the agent can potentially interact with GitHub-hosted information or actions through structured tools.

### SQL/databases

Generic database MCP servers can expose querying capability.

For research databases, read-only credentials are generally preferable unless writing is truly necessary.

### NASA Earthdata

NASA maintains an `earthdata-mcp` project that exposes NASA Common Metadata Repository/Earthdata capabilities through MCP.

For Earth science research, this is a particularly relevant example of the direction MCP can take:

```text
research question
      ↓
Claude Code
      ↓
Earthdata MCP
      ↓
NASA dataset discovery / metadata
```

This does not remove the need to validate:

* dataset identity;
* temporal coverage;
* spatial resolution;
* version;
* scientific suitability.

It simply gives the agent a structured way to interact with the service.

### Google Earth Engine

Community/research Google Earth Engine MCP implementations now exist.

For example, current projects expose capabilities such as:

* dataset discovery;
* metadata;
* Earth Engine computations;
* zonal statistics;
* temporal composites;
* code generation/execution.

These should be treated as **community/research integrations unless otherwise documented**, not automatically as official Google-supported infrastructure.

This is potentially very relevant to geospatial/hydrologic workflows.

### STAC and other geospatial services

MCP development around geospatial catalogs is moving quickly, including projects that expose STAC/imagery functionality and catalogs of geospatial MCP servers.

Before adopting one into research infrastructure, verify:

* who maintains it;
* whether it is active;
* what credentials it receives;
* whether calls are read-only or mutating;
* exactly which STAC service/catalog it supports;
* whether outputs retain enough provenance for scientific use.

The practical lesson is no longer:

> We'd have to build every Earth-science MCP ourselves.

It is:

> Some pieces already exist, but maturity and trust vary considerably — evaluate them like research software dependencies.

---

## MCP security

Before connecting a server:

* verify who maintains it;
* inspect what capabilities it exposes;
* understand where data is sent;
* use read-only credentials when possible;
* avoid giving unnecessary scopes;
* treat credentials as secrets;
* assume an MCP server may see the information sent through its tools.

MCP is standardized plumbing, **not a security guarantee**.

---

# 11. Other configuration & extensibility `[L3 — map, not a deep-dive]`

| Feature                       | Tier            | What it is / when to reach for it                                                                                                                                                                                                                                                                                                                                                |
| ----------------------------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Hooks**                     | Advanced        | Commands/actions that fire deterministically on lifecycle events such as PreToolUse, PostToolUse, SessionStart, etc. Unlike skills/subagents, there is no model judgment about whether they run. Useful for "this must happen every time": formatting after edits, policy checks, or blocking specific behavior. ([hooks-guide](https://code.claude.com/docs/en/hooks-guide.md)) |
| **Custom slash commands**     | Useful          | Project- or user-level `/command` shortcuts for reusable prompts/procedures; a lightweight way to make common workflows easy to invoke.                                                                                                                                                                                                                                          |
| **Plugins**                   | Advanced/Niche  | Can bundle skills, agents, hooks, MCP capabilities, and related configuration for distribution. Worth considering once a lab has stable reusable infrastructure rather than as the first thing to build. ([plugins](https://code.claude.com/docs/en/plugins.md))                                                                                                                 |
| **Settings scopes**           | Useful          | `settings.json` at user, project, and local/gitignored levels can control permissions, hooks, environment variables, model defaults, and related behavior. ([settings-reference](https://code.claude.com/docs/en/settings-reference.md))                                                                                                                                         |
| **Sandboxing**                | Niche           | OS-level isolation for Bash commands. Useful when you need a stronger technical boundary around command execution rather than relying only on model instructions. ([sandboxing](https://code.claude.com/docs/en/sandboxing.md))                                                                                                                                                  |
| **GitHub Action / `@claude`** | Niche (for now) | Official integration patterns allow Claude to participate in PR/issue/CI workflows. Potential future direction for automated review on shared lab repositories. ([github-actions](https://code.claude.com/docs/en/github-actions.md))                                                                                                                                            |

---

## One useful distinction: instructions vs. deterministic automation

These features solve different problems.

### "Claude should know this"

Use:

* `CLAUDE.md`;
* Auto Memory;
* context.

### "Claude should follow this procedure when appropriate"

Use:

* skills;
* slash commands.

### "This should always happen whether Claude remembers or not"

Use:

* hooks;
* permissions;
* CI/system controls.

### "Another isolated worker should do this"

Use:

* subagents.

### "Claude needs access to something outside its built-in tools"

Use:

* MCP.

This maps directly back to the system picture from Section 1.

---

# 12. Claude Code on the supercomputer `[L2]`

HPC work needs its own habits.

Important constraints often include:

* no hard-coded paths;
* no heavy computation on login nodes;
* configurable device selection (`cpu` / `cuda` / `auto`);
* scheduler conventions;
* allocation/account names;
* memory limits;
* walltime;
* structured output directories;
* checkpoint handling;
* environment/module configuration.

These are good candidates for persistent project documentation because Claude should not have to rediscover them every session.

---

## CLAUDE.md for HPC conventions

For example, a project's `CLAUDE.md` might document:

* where the repository lives;
* where large datasets live;
* where outputs should go;
* which partition/account is appropriate;
* which commands are safe on login nodes;
* how devices are selected;
* how experiments are launched.

This means future Claude sessions can inherit those conventions instead of rediscovering them through trial and error.

But remember:

> **CLAUDE.md communicates a rule. It does not technically enforce that rule.**

For actions with serious blast radius, consider stronger controls.

---

## Worked example — Delta workflow

Delta is an NCSA/ACCESS GPU cluster used here for GPU-heavy work such as:

* PyTorch training;
* LSTM experiments;
* differentiable-HBV experiments.

A project's persistent instructions can document that:

* Delta jobs go through SLURM;
* the correct allocation/account should be used;
* outputs belong under a known project-space path;
* GPU compute belongs in scheduled jobs;
* code must choose its device through configuration rather than assuming CUDA exists.

This last point matters because the same code might need to run on:

* a GPU compute node;
* a CPU-only login node for lightweight checks;
* a laptop.

Good research software should not silently assume all three environments are identical.

---

## What Claude can help with on HPC

Claude can help:

* draft `sbatch` scripts;
* debug SLURM errors;
* interpret scheduler output;
* inspect logs;
* construct experiment configurations;
* monitor jobs if shell access permits;
* compare failed and successful runs;
* summarize large log files;
* reason about resource requests.

If the Claude session has shell access to the cluster, it may also be technically capable of actions such as:

```bash
sbatch ...
squeue ...
scancel ...
```

Those actions can affect shared resources.

Treat them accordingly.

Job submission and cancellation deserve more scrutiny than ordinary local code editing, particularly when:

* many jobs are involved;
* GPU allocations are scarce;
* the command could cancel another experiment;
* usage incurs meaningful allocation/cost.

---

## Hopper

Some lab members may run CPU-heavy work on Hopper instead of Delta.

The same general principles apply:

* document scheduler conventions;
* document paths;
* document resource limits;
* keep environment-specific details explicit;
* do not assume Delta commands/configuration transfer exactly.

Hopper-specific details should be added once they are verified rather than guessed from the Delta workflow.

---

# 13. Common errors to avoid `[L1]`

## Context problems

* **CLAUDE.md bloat** — dumping architecture documentation, dependency lists, or anything trivially derivable from the code into persistent instructions.

* **Multi-step procedures crammed into CLAUDE.md instead of a skill** — creating permanent context cost for something only needed occasionally.

* **Stale/conflicting CLAUDE.md** — the repository changes but its instructions do not, so Claude is confidently given outdated information.

* **Dumping entire repositories or irrelevant files into context "just in case"** — more context can make the model worse rather than safer.

* **Continuing an increasingly confused session indefinitely** — stale assumptions and irrelevant history compound. Sometimes `/compact`, `/clear`, or a fresh session is the better move.

---

## Delegation problems

* **Vague prompts** — "fix this" instead of a goal, constraints, acceptance criteria, and what not to touch.

* **Giving Claude autonomy before it understands the problem** — implementation begins before the relevant files/method have been inspected.

* **Using advanced machinery unnecessarily** — creating subagents, skills, MCP infrastructure, or hooks for tasks that would be simpler as a normal prompt.

* **Skill descriptions too vague to auto-trigger reliably** — then concluding the skill itself is broken.

* **Assuming CLAUDE.md is an enforcement mechanism** — prose guidance is not equivalent to a permission rule, hook, filesystem restriction, or CI check.

---

## Verification problems

* **Treating "it ran" as "it's correct"** — probably the most costly habit for scientific computing.

* **Skipping commits before large changes**, then relying on `/rewind` as if it were git.

* **Reading Claude's summary instead of the actual diff.**

* **Trusting a cited API, function, paper, dataset, or parameter without checking that it exists.**

* **Asking Claude to verify its own hallucinated claim without opening the real source.**

Better:

> Show me where the official documentation/source defines that.

rather than:

> Are you sure?

---

# 14. Troubleshooting `[L1]`

### "It asked/didn't ask permission and I'm not sure why."

Check the current permission mode.

Different modes deliberately require different amounts of human approval.

---

### "It changed something I didn't ask for."

Inspect the diff and restore as needed.

Then tighten the task boundary:

* what should change;
* what should not;
* which files are in scope.

Do not rely on Claude's interpretation of "obvious scope" if adjacent code matters scientifically.

---

### "A long session feels sluggish or keeps repeating a wrong assumption."

Try:

1. `/context` — inspect what has accumulated.
2. `/compact` — compress useful history.
3. `/clear` or a fresh session — remove stale context.
4. restart with a short explicit state summary and relevant files.

Fighting bad accumulated context indefinitely is rarely productive.

---

### "You suspect a fabricated API/function/citation."

Verify it against the actual source.

Do not merely ask:

> Are you sure that exists?

Instead ask Claude to:

* open the official documentation;
* find the actual definition;
* show the real function signature;
* identify the paper/DOI;
* compare its claim with the real source.

Then inspect the source yourself when the fact matters.

---

### "You're mid-task and realize the approach is wrong."

Interrupt.

Redirect.

Tell Claude what assumption was wrong and whether existing edits should be reverted.

This is a normal agent workflow.

You do **not** need to let Claude finish a bad plan because it has already started.

---

### "I don't know whether this belongs in CLAUDE.md, a skill, a hook, or MCP."

Use this decision tree:

```text
Is it a one-time instruction?
    └─ Yes → Prompt

Should Claude know this fact/constraint across normal sessions?
    └─ Yes → CLAUDE.md

Is it a repeatable multi-step procedure?
    └─ Yes → Skill

Must something happen deterministically every time?
    └─ Yes → Hook / permission / system control

Is it a separate self-contained task that would benefit
from isolated context?
    └─ Yes → Subagent

Does Claude need a capability from an external service/system?
    └─ Yes → MCP
```

---

# 15. Level 1 → Level 2 → Level 3

This guide is intentionally tiered.

You do **not** need to build an elaborate agent ecosystem to use Claude Code well.

## Level 1 — everyone should do these

Focus on:

* git before major changes;
* clear prompts;
* inspect before editing;
* Plan Mode for substantial/scientific changes;
* lean `CLAUDE.md`;
* tests and sanity checks;
* reading diffs;
* scientific verification;
* source verification.

If these become routine, you are already using Claude Code much more effectively.

---

## Level 2 — improve everyday workflows

Once Level 1 feels normal:

* curate context intentionally;
* use `/context`, `/compact`, and fresh sessions strategically;
* move repeatable procedures into skills;
* use subagents for isolated/noisy work;
* create hooks for truly deterministic workflows;
* connect one useful MCP server;
* deliberately choose model/effort for different tasks.

The point is **repeatability and context hygiene**, not complexity for its own sake.

---

## Level 3 — build an agentic research environment

Advanced workflows can combine:

* lab-specific skills;
* specialized subagents;
* deterministic hooks;
* MCP servers;
* plugins;
* CI automation;
* shared research infrastructure.

For example, a future Earth-science workflow might look like:

```text
Research question
      ↓
Main Claude Code agent
      ↓
Dataset-discovery subagent
      ↓
Earthdata / GEE / geospatial MCP tools
      ↓
Processing workflow
      ↓
Scientific QA skill
      ↓
Tests + provenance + human review
```

That is interesting.

It is **not required homework for someone who just installed Claude Code**.

Build advanced infrastructure after the basic workflow is boring and reliable.

---

# 16. Quick conceptual recap `[L1]`

If you remember only a few things:

### Agent ≠ model

The model reasons.

Claude Code gives it context, tools, permissions, and a loop that lets it act.

---

### Context is a resource

Do not maximize it indiscriminately.

Curate it.

Use `/context` to inspect it.

---

### Persistent fact → CLAUDE.md

Examples:

* units;
* data paths;
* naming conventions;
* key commands;
* project constraints.

---

### Repeated procedure → skill

Examples:

* figure QA;
* experiment-summary generation;
* standard data-processing checks.

---

### Isolated delegated task → subagent

Examples:

* run noisy tests;
* inspect one module;
* investigate competing hypotheses.

---

### External capability → MCP

Examples:

* GitHub;
* database;
* NASA Earthdata;
* Earth Engine/geospatial services.

---

### "Must always happen" → deterministic control

Use:

* hooks;
* permissions;
* CI;
* filesystem/system protections;

rather than trusting a reminder in prose alone.

---

### Claude can test software; you validate science

That responsibility does not disappear when the agent becomes more capable.

---

# 17. Recommended resources & citations

* Platforms & Desktop: [code.claude.com/docs/en/platforms.md](https://code.claude.com/docs/en/platforms.md), [code.claude.com/docs/en/desktop.md](https://code.claude.com/docs/en/desktop.md)

* Setup & auth: [code.claude.com/docs/en/setup.md](https://code.claude.com/docs/en/setup.md), [code.claude.com/docs/en/authentication.md](https://code.claude.com/docs/en/authentication.md)

* Permission modes: [code.claude.com/docs/en/permission-modes.md](https://code.claude.com/docs/en/permission-modes.md), [code.claude.com/docs/en/permissions.md](https://code.claude.com/docs/en/permissions.md)

* Models: [code.claude.com/docs/en/model-config.md](https://code.claude.com/docs/en/model-config.md)

* Context window: [code.claude.com/docs/en/context-window.md](https://code.claude.com/docs/en/context-window.md)

* Usage/cost monitoring: [code.claude.com/docs/en/monitoring-usage.md](https://code.claude.com/docs/en/monitoring-usage.md)

* Sessions & memory: [code.claude.com/docs/en/sessions.md](https://code.claude.com/docs/en/sessions.md), [code.claude.com/docs/en/memory.md](https://code.claude.com/docs/en/memory.md)

* Checkpoints: [code.claude.com/docs/en/checkpointing.md](https://code.claude.com/docs/en/checkpointing.md)

* Worktrees: [code.claude.com/docs/en/worktrees.md](https://code.claude.com/docs/en/worktrees.md)

* Skills: [code.claude.com/docs/en/skills.md](https://code.claude.com/docs/en/skills.md)

* Subagents & agent view: [code.claude.com/docs/en/sub-agents.md](https://code.claude.com/docs/en/sub-agents.md), [code.claude.com/docs/en/agent-view.md](https://code.claude.com/docs/en/agent-view.md)

* MCP: [code.claude.com/docs/en/mcp.md](https://code.claude.com/docs/en/mcp.md), [code.claude.com/docs/en/mcp-quickstart.md](https://code.claude.com/docs/en/mcp-quickstart.md)

* Hooks: [code.claude.com/docs/en/hooks-guide.md](https://code.claude.com/docs/en/hooks-guide.md)

* Plugins: [code.claude.com/docs/en/plugins.md](https://code.claude.com/docs/en/plugins.md)

* Settings reference: [code.claude.com/docs/en/settings-reference.md](https://code.claude.com/docs/en/settings-reference.md)

* Sandboxing: [code.claude.com/docs/en/sandboxing.md](https://code.claude.com/docs/en/sandboxing.md)

* GitHub Actions: [code.claude.com/docs/en/github-actions.md](https://code.claude.com/docs/en/github-actions.md)

### Geoscience MCP examples

* NASA Earthdata MCP: `nasa/earthdata-mcp` on GitHub.
* Google Earth Engine MCP example: `FrontierDevelopmentLab/gee-mcp` on GitHub.
* Geospatial MCP projects change quickly; evaluate maturity and provenance before making one part of a scientific workflow.

---

# Appendix A: Installation & authentication

Do this once; revisit when re-imaging a machine, onboarding someone new, or when official installation guidance changes.

1. Install:

```bash
npm install -g @anthropic-ai/claude-code
```

2. Run:

```bash
claude
```

This opens the authentication flow.

3. Choose the appropriate auth method:

| Method                                  | When to use                                                          |
| --------------------------------------- | -------------------------------------------------------------------- |
| Claude Pro/Max subscription             | Individual researchers with a personal Claude subscription           |
| Claude for Teams/Enterprise             | Lab/org-managed accounts                                             |
| Console (API-based)                     | Billing through the Anthropic API console rather than a subscription |
| Cloud provider (Bedrock/Vertex/Foundry) | Institution already using one of these platforms                     |

([setup](https://code.claude.com/docs/en/setup.md), [authentication](https://code.claude.com/docs/en/authentication.md))

---

# Appendix B: A minimal everyday checklist

Before a substantial task:

* [ ] Is my current work committed or stashed?
* [ ] Am I on the branch I intend to use?
* [ ] Did I tell Claude the actual goal?
* [ ] Did I state important constraints and what not to change?
* [ ] Does Claude need to inspect the code before editing?
* [ ] Should I use Plan Mode?
* [ ] Does this task change scientific logic?

During the task:

* [ ] Is Claude still solving the problem I intended?
* [ ] Do I understand the assumptions it is making?
* [ ] Should I interrupt or redirect?
* [ ] Is the session accumulating irrelevant context?
* [ ] Has Claude verified unfamiliar APIs/methods against real sources?

Before accepting the result:

* [ ] Did the tests/sanity checks pass?
* [ ] Did I inspect the actual diff?
* [ ] Did I independently validate the scientific behavior?
* [ ] Did units/indexing/time conventions remain correct?
* [ ] Did any "bug fix" actually change the scientific method?
* [ ] Is the change reproducible?
* [ ] Should this now be committed?

---

# Appendix C: Where should this information live?

| Information/workflow                            | Best default home                                |
| ----------------------------------------------- | ------------------------------------------------ |
| One-time request                                | Prompt                                           |
| Repo structure                                  | `CLAUDE.md`                                      |
| Important unit convention                       | `CLAUDE.md`                                      |
| "Never modify `reference/`" guidance            | `CLAUDE.md` + stronger control if truly critical |
| Repeated figure QA workflow                     | Skill                                            |
| Repeated experiment-summary workflow            | Skill                                            |
| Formatting after every edit                     | Hook                                             |
| Blocking a dangerous tool/action                | Permission/hook/system control                   |
| Run a noisy test suite and summarize failures   | Subagent                                         |
| Independent investigation of several hypotheses | Subagents                                        |
| Query GitHub/database/Earthdata                 | MCP                                              |
| Actual code history                             | Git                                              |
| Important methodological decision               | Research notes/docs + git/config/provenance      |
| Temporary discussion                            | Current session                                  |

The governing idea is simple:

> **Put information where it can be available when needed without making every future Claude session carry everything all the time.**
