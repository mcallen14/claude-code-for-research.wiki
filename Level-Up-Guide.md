# Leveling Up with Claude Code

**Last updated:** 2026-09-16

Created by Madeline Allen with substantial assistance from Claude and ChatGPT. Most factual claims about Claude Code are drawn from Anthropic's official documentation (cited in the living guide, not repeated here); other parts reflect the author's own practices. This hasn't been run through a plagiarism-detection tool — if you recognize specific unattributed language, please flag it.

This is for once the [Level 1 standards](Living-Guide) are habits, not a
checklist you're consciously running through, and you've done the
understand→plan→implement→test→review→commit loop enough times that it feels
routine. Pick one of these at a time — they're roughly ordered from
easiest-to-adopt to most-involved, but none of them depend on the others.

---

## 1. Deliberate context curation

**Once comfortable with:** the basic workflow loop.

**What it is:** pointing Claude at exact files, functions, or line ranges
instead of "look at the whole repo," and starting a fresh session when a long
one has drifted or accumulated irrelevant back-and-forth, rather than
fighting to keep one session going forever. (Guide §3)

**Why it's worth it:** this is a pure habit change — no new feature to learn —
and it's the single highest-leverage thing you can do once the basics are
comfortable, since irrelevant context measurably degrades output quality.

**Try it:** next time you'd normally say "look at the data pipeline and fix
X," instead name the specific file(s) you already suspect are involved. If a
session has been running for a while and keeps circling back to a wrong
assumption, close it and start over with a tighter prompt instead of trying
to correct it in place.

---

## 2. Extracting a skill from a repeated task

**Once comfortable with:** context curation, and you've noticed yourself
asking Claude to do the same multi-step thing more than once.

**What it is:** the do-it-manually → recognize the pattern → extract →
test-on-a-different-instance → commit workflow. (Guide §8)

**Why it's worth it:** it turns a procedure that lives only in your head (or
in a prompt you keep re-typing) into something consistent, shareable, and
committed to the repo — the next person (including future you) inherits it
instead of re-deriving it.

**Try it:** one real example that worked well — a skill that writes
structured entries to a coding-progress log, extracted after doing that
"summarize what we did" step by hand a few times first. Before trusting a
skill you extract, test it on a second, different instance of the task —
does it generalize, or did it overfit to the one example you built it from?

---

## 3. Using subagents for context hygiene

**Once comfortable with:** skills, and a task is starting to produce output
verbose enough to clutter the main conversation.

**What it is:** delegating self-contained, verbose work (running a full test
suite and reporting only failures, a literature/method check, a QA pass) to
a subagent with its own fresh context, rather than letting that output eat
your main session's context window. (Guide §9)

**Why it's worth it:** the benefit isn't really speed — it's keeping the main
conversation focused on decisions instead of logs. A subagent that reports
back "3 tests failed, here's why" is more useful than 400 lines of pytest
output sitting in your context.

**Try it:** next time you'd run a full test suite or a big search and read
through all of it yourself, ask Claude to delegate that specific piece and
report back only the relevant findings.

---

## 4. Writing a hook for something that must always happen

**Once comfortable with:** skills and subagents — understanding the
difference between "the model chooses to act" (skills, subagents) and
"this happens every time, no judgment involved" (hooks). (Guide §11)

**What it is:** a deterministic shell command tied to a lifecycle event —
auto-formatting code after an edit, blocking edits to a raw-data directory,
reminding you to log progress after a commit.

**Why it's worth it:** some things shouldn't depend on Claude remembering to
do them or judging them worth doing. A hook removes the judgment call
entirely for the cases where you genuinely never want an exception.

**Try it:** start with something low-stakes and reversible — an
auto-formatter, or a reminder rather than a hard block — before writing a
hook that blocks an action outright.

---

## 5. Standing up one real MCP server

**Once comfortable with:** hooks, and you've identified a specific external
tool the lab actually uses regularly (not a speculative "might be useful
someday" integration). (Guide §10)

**What it is:** connecting Claude Code's tool layer to an external service —
GitHub and generic databases are the confirmed, well-supported starting
points.

**Why it's worth it:** it's real leverage, but only once there's a concrete,
recurring need — chasing a wishlist of integrations (especially anything
Earth-science-specific like Earthdata or Earth Engine, where no ready-made
server currently exists) burns time without a clear payoff.

**Try it:** GitHub is the highest-value, lowest-effort starting point if the
lab doesn't already have it connected. Resist the urge to reach for MCP
before you have a specific, recurring task it would actually solve.

---

## 6. Designing repos to be agent-friendly

**Once comfortable with:** all of the above — this is less a single skill
than a design sensibility that develops from having used them.

**What it is:** clear module boundaries, a living CLAUDE.md that gets updated
as the project changes (not written once and forgotten), and tests that make
it cheap to verify a change didn't silently break something scientifically
load-bearing. The `claude-example-camels` demo repo's own `CLAUDE.md` —
naming a structural invariant explicitly and marking `data/` read-only — is
a small, real, public worked example of this in practice.

**Why it's worth it:** a repo that's easy for an agent to work in correctly
is, not coincidentally, usually a repo that's easier for a new labmate to
work in correctly too.

---

## 7. Treating your Claude Code workflow as a lab asset

**What it is:** committing skill and CLAUDE.md improvements the same way
you'd commit a useful analysis script — under version control, available to
the next person — rather than letting good habits live only in your own head
or your own machine's local settings.

**Why it's worth it:** this is the practice that compounds all the others.
A skill or CLAUDE.md convention that only exists on your laptop helps only
you; committed to the repo, it helps everyone who clones it, including
yourself on a different machine.
