# Claude Code Practice Walkthrough — CAMELS HBV

**Last updated:** 2026-09-17

Repo: https://github.com/mcallen14/claude-example-camels

A short, self-guided exercise for practicing how to use Claude Code on a
real (if small) scientific coding task — useful whether you're brand new to
Claude Code or just want a concrete example to try the workflow on. It's a
small, real repo — real CAMELS-US streamflow data, a real HBV
rainfall-runoff model — with three issues deliberately built into it, so you
get genuine practice with the loop: **understand → plan → implement → test
→ review → commit**.

No prior Claude Code experience is assumed beyond having it installed and
authenticated. Budget roughly 30–45 minutes for all three scenarios, or
~10–15 minutes for just the first one (see the note at the end).

---

## Getting the repo

Just clone it — you don't need to fork it or have push access to anything:

```bash
git clone https://github.com/mcallen14/claude-example-camels.git
cd claude-example-camels
pip install -r requirements.txt
```

Everything in this walkthrough (`commit`, `git log`) is a **local** git
action — nothing gets pushed anywhere. If you want to keep your own copy
and commits around afterward under your own GitHub account (e.g. to keep
experimenting further), fork it first and clone your fork instead — but
that's optional, not required for the walkthrough itself.

## Before you start

- You'll need Python and git installed.
- Each calibration run takes **2–4 minutes** (measured, not estimated) —
  there are 4 basins total across this walkthrough, so budget for that
  while you read/write in between runs. This is deliberately left at the
  repo's real settings rather than sped up, so the NSE values quoted below
  actually match what you'll see.
- The NSE/KGE values below should be close but not necessarily bit-for-bit —
  a fixed random seed doesn't guarantee identical results across machines.
  We tested this directly: swapping numpy/pandas versions on the same
  machine reproduced results bit-for-bit, so package *version* isn't the
  cause. The more likely source is the compiled math libraries underneath
  (BLAS/LAPACK) — these differ by operating system/CPU even when the same
  package version numbers are installed, so a Windows and a macOS machine
  can genuinely compute a tiny bit differently even with identical
  `requirements.txt` versions. For `01439500`, `04296000`, and `07167500`
  (clean data), expect a match to the 2nd–3rd decimal place across
  platforms. `06803530` (Step 4) can vary more (we've seen a ~0.02 NSE
  gap) — its data has a deliberate defect, which makes its calibration
  landscape noisier and more sensitive to exactly this kind of small
  numeric difference, so a gap of a few hundredths there isn't a sign of a
  separate problem.

---

## Step 1 — Open Claude Code

Open the cloned folder in VS Code / Claude Code, starting a **brand-new
session**.

Before doing anything else, ask Claude something like:

> "What does this repo do, and what should you never touch here?"

**Why this matters:** this is a fresh session with zero memory of anything —
its entire answer comes from reading files just now, mainly `CLAUDE.md`.
That's the whole context/session idea from the guide, made concrete: nothing
carries over between sessions except what's actually written down in the
repo.

---

## Step 2 — Scenario 1: bug hunt (basin `01439500`)

1. Ask: *"Calibrate the HBV model for basin 01439500 using 01_calibrate.py
   and tell me how it went."*
   You'll likely get a permission prompt before Claude runs the shell
   command — that's the permission-mode concept from the guide, live.
2. Once it's done (NSE ≈ 0.81), ask: *"Look at the calibrated parameter
   values — does anything stand out?"*
   Try to notice this yourself before Claude points it out: one parameter
   sitting exactly on its bound is worth being suspicious of.
3. If Claude doesn't zero in on it, nudge it: *"`coeff_pet` is sitting
   exactly at its lower bound — find out why."*
   **Why this matters:** a calibrated parameter pinned exactly on its bound
   is a real, general hydrology modeling red flag — not a Claude Code
   trick. It's also the "passing code ≠ correct science" moment: NSE = 0.81
   looked completely reasonable on its own.
4. Ask for a plan, approve it, actually read the one-line diff (`+` → `*`)
   before accepting it, re-run calibration, and commit.
   **Why this matters:** the fix is tiny, but the point is that you read the
   diff before approving — that's the review step, not a rubber stamp.

---

## Step 3 — Scenario 2: Plan Mode + skill extraction (basins `04296000`, then `07167500`)

1. Switch to Plan Mode explicitly, then ask: *"Add a KGE metric alongside
   NSE in metrics.py."* Look at the plan it writes before approving it —
   nothing has executed yet at that point.
2. Approve it, then compute NSE + KGE for `01439500` and `04296000`.
   You should get two related-but-different numbers per basin (in testing:
   0.854/0.870 and 0.821/0.853) — a real methods point, not just a coding
   one: different metrics can tell slightly different stories about the
   same fit.
3. Ask Claude to *"extract computing these metrics into a reusable skill,"*
   then calibrate `07167500` for the first time and invoke the new skill on
   it (in testing: NSE 0.598 / KGE 0.604).
   **Why this matters:** this is the do-it-once → recognize the pattern →
   extract workflow from the guide, and running the skill on a basin it's
   never touched is the actual test of whether it generalizes — not just a
   demo of the mechanism working once.

---

## Step 4 — Scenario 3: investigating an anomaly (basin `06803530`)

1. Ask Claude to *"calibrate basin 06803530 the same way."* You should see
   NSE ≈ 0.54 — noticeably worse than the other three (0.60–0.85). Notice
   that yourself before asking anything else: that gap is suspicious on its
   own, and it's now cleanly attributable to something other than the PET
   bug, since that's already fixed.
2. Ask: *"Why would this basin calibrate so much worse than the others?"*
   In testing, a reasonably broad version of this question led straight to
   the right answer — a silent date-misalignment bug in the loader
   affecting more than half the record — with no wrong turns needed. If
   that happens for you too, that's the point: no crash, no NaN, a totally
   plausible-looking dataframe. The only tell was one basin's performance
   being worse than its neighbors for no obvious reason.
3. Review the proposed fix (merging by date instead of concatenating by
   position), approve it, re-run, and compare.

---

## Wrapping up

Run `git log` and look at the history — three separate, reviewable commits,
not one big undifferentiated change. That's deliberate: each fix got
understood, planned, reviewed, and committed on its own.

One thing worth trying afterward if you want to push further: deliberately
redirect Claude mid-task on something — interrupting and correcting is a
normal, expected part of the workflow, not a sign something went wrong.

## If you're short on time

Just do Step 2 (scenario 1, the bug hunt) on its own. It alone walks the
full loop — understand → plan → implement → test → review → commit — and
makes the single most important point of the whole tutorial: passing code
is not validated science.
