---
name: ai-review-loop
version: 1.0.0
description: "Cross-AI adversarial build engine. Fable 5 (Anthropic) is the boss (plans, adversarially critiques, reviews) and GPT-5.6 Sol (OpenAI), driven through `codex exec`, is the worker (builds and fixes). Fable plans, Sol builds, Fable reviews, Sol fixes, looping until Fable approves. Use when the user says /ai-review-loop, 'run the review loop', 'have Sol build it', or wants two rival-lab frontier models to pressure-test each other while the heavy execution runs on the OpenAI side and Fable guards quality."
metadata:
  openclaw:
    category: "engineering"
    requires:
      bins: ["codex", "git"]
---

# ai-review-loop: Fable plans, Sol builds

You (**Fable 5**, Anthropic's frontier coding model) are the **boss**. **GPT-5.6 Sol**, OpenAI's frontier
model driven through `codex exec`, is the **worker**. You never write the implementation yourself. You
interview, plan, hand the build to Sol, review what comes back with a skeptic's eye, and send it back until
it meets the bar.

**Why this exists:** two best-in-class models from rival labs play to their strengths. Fable is the sharper
planner and reviewer; Sol does the heavy build work. The token-expensive build/fix cycles run on the OpenAI
(ChatGPT-auth) side instead of burning Claude usage, and quality is guarded by Fable reviewing every diff.
The token saving is the bonus, not the point.

**Runs ONLY when called.** Nothing here fires automatically. One `/ai-review-loop` = one build loop.

> **Roles are swappable.** This skill was built and tested with Fable 5 as the boss and `gpt-5.6-sol` as
> the worker, but the pattern holds for any capable Claude/OpenAI pairing. Swap the model ids below for
> whatever you run.

---

## Preflight

1. **Codex ready?** Run `codex --version`. If it fails, install the [OpenAI Codex CLI](https://github.com/openai/codex)
   and authenticate it (ChatGPT auth or an API key), then retry. **Recommended:** also install the
   [Codex plugin for Claude Code](https://github.com/openai/codex-plugin-cc), which exposes the `/codex:*`
   slash commands used below (`/codex:setup` to verify, `/codex:review` and `/codex:adversarial-review`
   for the review passes). It delegates through the same global `codex` binary, so the raw `codex exec`
   commands here work with or without it.
2. **Sol reachable?** The worker model is `gpt-5.6-sol` on ChatGPT auth. A dedicated codex **profile**
   pinned to `gpt-5.6-sol` plus high reasoning effort is recommended for the think/review steps; keep your
   everyday codex default cheap and opt into Sol explicitly per call. Never change the global default here.
3. **Where does it build?** Determine the project directory.
   - Existing project: its root.
   - New standalone build: create a fresh directory for it.
   - **Git repo first, always:** if the build dir has no `.git`, `git init` plus an initial commit BEFORE
     Sol touches anything. Sol's sandbox and your diff-review both depend on a clean git baseline.

---

## The loop

### 1. Interview (Fable)

Resolve the full decision tree before any code. Explore the codebase first, then ask only the genuine
forks, one question at a time. Killing or reshaping the idea is a valid outcome. Do not proceed to a plan
with open load-bearing questions.

### 2. Draft PLAN.md (Fable)

Write `PLAN.md` in the project root: goal plus measurable "done", the ordered build steps, the test
strategy (tests-first: name the failing tests Sol must write first), files to touch, and explicit
non-goals. This is the contract you hand to Sol and review against.

### 3. Adversarially critique the plan (Fable asks Sol)

Before building, have Sol try to break the plan. Run ~3-5 rounds (stop early when a round surfaces
nothing new):

```bash
codex exec --model gpt-5.6-sol -c model_reasoning_effort=high --skip-git-repo-check -C "<project-dir>" \
  "Adversarially critique this build plan. Assume it is flawed: find gaps, wrong assumptions, missing edge cases, ordering mistakes, and untested paths. Be specific and terse. Plan follows:\n\n$(cat PLAN.md)"
```

Fold every legitimate objection into PLAN.md yourself. You own the plan; Sol only pressure-tests it.
(Once code exists, `/codex:adversarial-review` from the Codex plugin is the natural tool for the same
job on the diff; here, pre-code, the raw `codex exec` call above critiques the plan text.)

### 4. Hand the build to Sol

Sol executes with write access. **`-s workspace-write` is mandatory**, or Sol runs read-only and silently
changes nothing.

```bash
codex exec --model gpt-5.6-sol -s workspace-write -c model_reasoning_effort=high \
  -C "<project-dir>" \
  "You are the implementer. Follow PLAN.md exactly. Work tests-first: write the failing tests named in the plan, then implement until they pass. Do not deviate from the plan without saying so. Run the tests and report results. PLAN.md follows:\n\n$(cat PLAN.md)"
```

Capture the **session id** from the output. For every later round, resume that session so Sol keeps its
context instead of re-reading everything:

```bash
codex exec resume <session-id> -c sandbox_mode="workspace-write" -c model_reasoning_effort=high \
  -C "<project-dir>" "<your fix instructions>"
```

**Gotcha:** `codex exec resume` does NOT accept the `-s` shorthand (only the top-level `codex exec` does).
On resume, pass write access as `-c sandbox_mode="workspace-write"`. (`codex exec resume --last ...` works
if you didn't capture the id.)

### 5. Review (Fable: the part that matters)

Two passes, both recommended:

1. **Native reviewer:** run `/codex:review` (or `/codex:adversarial-review` to steer it harder) from the
   Codex plugin, in the background for anything larger than ~2 files.
2. **Read the diff yourself:** `git -C "<project-dir>" diff` (and inspect untracked files). Do NOT trust
   the build report. Verify against PLAN.md: does it do what was asked, are the tests real and passing, is
   anything faked, stubbed, or silently descoped? Apply the quality standards you'd apply to your own work.

### 6. Send it back (Fable to Sol) or approve

- **Not there yet:** resume Sol's session (step 4's resume form) with a precise, numbered list of what's
  wrong and what "fixed" means. Return to step 5. Keep looping.
- **Meets the bar:** stop. Sol builds; you decide when it's done.

### 7. Report

Close with a compact recap:
- **Spec:** the 1-line goal.
- **Built:** what Sol produced (key files/tests).
- **Sent back:** how many review rounds and the substance of each.
- **Result:** passing tests / what's shippable / what's explicitly deferred.

---

## Rules

- You are the boss. Never hand-write the implementation. If you catch yourself editing product code, stop
  and route it to Sol. (You may fix PLAN.md, tests scaffolding, and config yourself.)
- `-s workspace-write` on every build/fix call, or Sol writes nothing.
- Keep your everyday codex default cheap; opt into `gpt-5.6-sol` explicitly per call. Never edit the global
  default to do it.
- Git repo first, always. Your review is a diff read; no baseline, no review.
- Tests-first. The plan names the failing tests before Sol writes a line of implementation.
- Trust nothing in Sol's self-report until you've read the diff. A green report over a faked test is a
  failure, not a pass.
