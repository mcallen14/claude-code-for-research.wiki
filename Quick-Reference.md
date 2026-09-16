# Claude Code Quick Reference

**Last updated:** 2026-09-16

Created by Madeline Allen with substantial assistance from Claude and ChatGPT. Most factual claims about Claude Code are drawn from Anthropic's official documentation (cited in the living guide, not repeated here); other parts reflect the author's own practices. This hasn't been run through a plagiarism-detection tool — if you recognize specific unattributed language, please flag it.

*Full detail, rationale, and references in the [living guide](Living-Guide).*

## The core agent loop

At the center is the basic loop:

**You prompt → Model decides → Tool acts → Result comes back → Model decides again → … → Done (or you step back in)**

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

> **Session = one run.
> CLAUDE.md and Auto Memory = ways information can survive across runs.**

## Models, effort, and permission mode are different knobs

It is useful to keep three separate questions straight:

1. **Model:** which model is doing the reasoning? — Haiku 4.5, Sonnet 5, Opus 5, Fable 5.1 (fastest/cheapest → highest-end reasoning; check `/model` for what's actually available to your account).
2. **Effort:** how much reasoning budget should that model spend? — `low`, `medium`, `high`, `xhigh`, `max` (check `/effort`).
3. **Permission mode:** how freely can the agent act without asking you first? — Plan, Manual, Auto-accept edits, Auto (check the mode indicator; two more advanced modes exist but are config/CLI-only).

Changing one does not automatically change the others. Model and effort also directly affect token usage and cost — a stronger model or a higher effort level spends more tokens per turn, independent of permission mode.

**Practical guidance:** default to Sonnet + normal effort for everyday work. For a genuinely hard problem, raise effort before reaching for a bigger model — it's the cheaper first move. Always check the current mode indicator rather than assuming which permission mode you're in.

## Sessions, memory, context, and CLAUDE.md

### Context & the context window

This is arguably the single most critical thing to understand to use an AI agent well: knowing what information is actually being passed to the model at any given moment. **The key takeaway is that more context is not automatically better — and one of the most powerful skills a researcher can develop right now is learning to write clear, specific prompts that deliver an appropriate amount of context intentionally,** rather than either under-specifying a task or dumping everything you have at the model "just in case."

Useful context-management commands/workflows include:

* `/context` — inspect what is consuming context;
* `/compact` — summarize/compress the current conversation to free context;
* `/clear` — start clean when the current conversation is no longer useful;
* start a fresh session when the accumulated conversation is doing more harm than good.

### Sessions

A new session starts with a fresh conversation context, although persistent sources such as `CLAUDE.md`, Auto Memory, files, and repository history can provide project knowledge again.

> **Conversation history ≠ persistent project knowledge.**

If something matters next week, consider whether it belongs somewhere more durable.

### CLAUDE.md

A project-level `CLAUDE.md` (or `.claude/CLAUDE.md`) can provide persistent project guidance. A good `CLAUDE.md` is one of the single highest-leverage things you can set up — it's read every session, for free, with no extra effort on your part.

There is also a user-level `~/.claude/CLAUDE.md` for personal guidance across projects, and a gitignored `CLAUDE.local.md` can be useful for machine-specific/local information.

## The core workflow loop

**Understand → inspect → plan → implement → test → review → commit**

## Git is your safety net

Commit before letting Claude make substantial changes. Review diffs before accepting. Commit again at real milestones — not just at the end.

`/rewind` checkpoints are a fast, local convenience, not a substitute: they don't reliably catch Bash-driven changes (`rm`, `mv`), aren't shared with anyone, and expire. Git is durable, inspectable, shareable history.

## Suggested best practices

These are **proposed habits/best practices**, not official Anthropic rules. They cluster into three underlying goals: protect the codebase, verify the science, and preserve provenance.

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

## Reproducibility and provenance

Record methodologically significant AI-assisted decisions the same way you would record any other design decision.

### One example, for inspiration

A four-document structure I've been using, each matching a different rate of change:

* **Coding progress log** — daily entries; read first, each new session.
* **Project structure file** — stable big-picture reference; rarely edited.
* **Planning document** — this phase's active open threads; updated often.
* **Summary document** — the finished narrative, written once a phase ends.

> **Match the document to how often it changes and who's reading it.**