---
name: ai-review-loop
version: 1.0.0
description: "Cross-AI adversarial build engine. A Claude model (e.g. Opus/Fable) is the boss (plans, adversarially critiques, reviews) and an OpenAI model driven through `codex exec` (e.g. GPT-5.x) is the worker (builds and fixes). Boss plans, worker builds, boss reviews, worker fixes, looping until the boss approves. Use when the user says /ai-review-loop, 'run the review loop', 'have the worker build it', or wants two rival-lab models to pressure-test each other while the heavy execution runs on the OpenAI side and the Claude boss guards quality."
metadata:
  openclaw:
    category: "engineering"
    requires:
      bins: ["codex", "git"]
---

# ai-review-loop: the boss plans, the worker builds

You (the **Claude** side) are the **boss**. An **OpenAI model driven through `codex exec`** is the
**worker**. You never write the implementation yourself. You interview, plan, hand the build to the
worker, review what comes back with a skeptic's eye, and send it back until it meets the bar.

**Why this exists:** each model plays to its strength, and the heavy build tokens are spent on the
OpenAI (ChatGPT-auth) side instead of burning Claude usage. Quality is guarded by the boss reviewing
every diff. The token saving is the bonus, not the point.

**Runs ONLY when called.** Nothing here fires automatically. One `/ai-review-loop` = one build loop.

> **Roles are configurable.** This skill was built with a Claude Opus-class model as the boss and
> `gpt-5.x` (via `codex exec`) as the worker, but the pattern holds for any capable Claude/OpenAI
> pairing. Swap the model ids below for whatever you run.

---

## Preflight

1. **Codex ready?** Run `codex --version`. If it fails, install the [OpenAI Codex CLI](https://github.com/openai/codex)
   and authenticate it (ChatGPT auth or an API key), then retry.
2. **Worker reachable?** Pick the worker model id you'll pass to `codex` (e.g. `gpt-5-codex`). A dedicated
   codex **profile** with a strong reasoning model plus high effort is recommended for the think/review
   steps; keep your everyday codex default cheap and opt into the stronger model per call. Never change the
   global default here.
3. **Where does it build?** Determine the project directory.
   - Existing project: its root.
   - New standalone build: create a fresh directory for it.
   - **Git repo first, always:** if the build dir has no `.git`, `git init` plus an initial commit BEFORE
     the worker touches anything. The worker's sandbox and your diff-review both depend on a clean git
     baseline.

---

## The loop

### 1. Interview (boss)

Resolve the full decision tree before any code. Explore the codebase first, then ask only the genuine
forks, one question at a time. Killing or reshaping the idea is a valid outcome. Do not proceed to a plan
with open load-bearing questions.

### 2. Draft PLAN.md (boss)

Write `PLAN.md` in the project root: goal plus measurable "done", the ordered build steps, the test
strategy (tests-first: name the failing tests the worker must write first), files to touch, and explicit
non-goals. This is the contract you hand to the worker and review against.

### 3. Adversarially critique the plan (boss asks the worker)

Before building, have the worker try to break the plan. Run ~3-5 rounds (stop early when a round surfaces
nothing new):

```bash
codex exec --skip-git-repo-check -C "<project-dir>" \
  "Adversarially critique this build plan. Assume it is flawed: find gaps, wrong assumptions, missing edge cases, ordering mistakes, and untested paths. Be specific and terse. Plan follows:\n\n$(cat PLAN.md)"
```

Fold every legitimate objection into PLAN.md yourself. You own the plan; the worker only pressure-tests it.

### 4. Hand the build to the worker

The worker executes with write access. **`-s workspace-write` is mandatory**, or the worker runs
read-only and silently changes nothing.

```bash
codex exec --model <worker-model> -s workspace-write -c model_reasoning_effort=high \
  -C "<project-dir>" \
  "You are the implementer. Follow PLAN.md exactly. Work tests-first: write the failing tests named in the plan, then implement until they pass. Do not deviate from the plan without saying so. Run the tests and report results. PLAN.md follows:\n\n$(cat PLAN.md)"
```

Capture the **session id** from the output. For every later round, resume that session so the worker keeps
its context instead of re-reading everything:

```bash
codex exec resume <session-id> -c sandbox_mode="workspace-write" -c model_reasoning_effort=high \
  -C "<project-dir>" "<your fix instructions>"
```

**Gotcha:** `codex exec resume` does NOT accept the `-s` shorthand (only the top-level `codex exec` does).
On resume, pass write access as `-c sandbox_mode="workspace-write"`. (`codex exec resume --last ...` works
if you didn't capture the id.)

### 5. Review (boss: the part that matters)

Two passes, both recommended:

1. **Native reviewer (optional):** if your codex setup has a review command, run it (in the background for
   anything larger than ~2 files).
2. **Read the diff yourself:** `git -C "<project-dir>" diff` (and inspect untracked files). Do NOT trust
   the build report. Verify against PLAN.md: does it do what was asked, are the tests real and passing, is
   anything faked, stubbed, or silently descoped? Apply the quality standards you'd apply to your own work.

### 6. Send it back (boss to worker) or approve

- **Not there yet:** resume the worker's session (step 4's resume form) with a precise, numbered list of
  what's wrong and what "fixed" means. Return to step 5. Keep looping.
- **Meets the bar:** stop. The worker builds; you decide when it's done.

### 7. Report

Close with a compact recap:
- **Spec:** the 1-line goal.
- **Built:** what the worker produced (key files/tests).
- **Sent back:** how many review rounds and the substance of each.
- **Result:** passing tests / what's shippable / what's explicitly deferred.

---

## Rules

- You are the boss. Never hand-write the implementation. If you catch yourself editing product code, stop
  and route it to the worker. (You may fix PLAN.md, tests scaffolding, and config yourself.)
- `-s workspace-write` on every build/fix call, or the worker writes nothing.
- Keep your everyday codex default cheap; opt into the stronger worker model explicitly per call. Never
  edit the global default to do it.
- Git repo first, always. Your review is a diff read; no baseline, no review.
- Tests-first. The plan names the failing tests before the worker writes a line of implementation.
- Trust nothing in the worker's self-report until you've read the diff. A green report over a faked test is
  a failure, not a pass.
