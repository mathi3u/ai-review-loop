# ai-review-loop

**A cross-AI adversarial build loop: Fable 5 plans and reviews, GPT-5.6 Sol builds.**

Two frontier models from rival labs pressure-test each other on a real coding task. **Fable 5**
(Anthropic's best-in-class coding model) is the **boss**: it interviews you, writes the plan,
adversarially critiques it, and reviews every diff. **GPT-5.6 Sol** (OpenAI, driven through the
[Codex CLI](https://github.com/openai/codex)) is the **worker**: it writes the tests and the
implementation. Fable loops Sol until the work meets the bar.

```
  Fable 5 (boss)                        GPT-5.6 Sol (worker, codex exec)
  ==============                        ================================
  1. interview you
  2. write PLAN.md      ---- critique --->  adversarially break the plan
                        <--- objections ---
  3. hand off the build ---- build ------->  tests-first implementation
  4. read the diff      <--- report -------
  5. send it back       ---- fixes ------->  resume session, fix
     (loop 4-5)                              (loop)
  6. approve
```

## Why

- **Best model for each job.** Fable is the sharper planner and reviewer; Sol does the heavy build work.
  The model that plans is not the model that builds, and it reviews the builder's work with a skeptic's
  eye, so plausible-but-wrong code has a harder time surviving.
- **Cheaper heavy lifting.** The token-expensive build/fix cycles run on the OpenAI (ChatGPT-auth)
  side, so a Claude subscription isn't burned on raw code generation. Fable only plans and reviews.
  Token saving is the bonus; the quality gate is the point.
- **The boss trusts nothing it hasn't read.** A green test report over a faked test is treated as a
  failure, not a pass. Fable reads every diff against the plan before accepting it.

## Requirements

| Tool | Why | Install |
|------|-----|---------|
| **A Claude coding agent (Fable 5)** | Runs the skill and plays the boss role. | e.g. [Claude Code](https://www.anthropic.com/claude-code) |
| **OpenAI Codex CLI** (`codex`) | Drives GPT-5.6 Sol, the worker that writes the code. | [`github.com/openai/codex`](https://github.com/openai/codex) |
| **Codex plugin for Claude Code** | Exposes the `/codex:*` commands (`/codex:setup`, `/codex:review`, `/codex:adversarial-review`) used by the review passes. | [`github.com/openai/codex-plugin-cc`](https://github.com/openai/codex-plugin-cc) |
| **git** | The boss reviews by reading diffs; the worker sandbox needs a clean baseline. | preinstalled on most systems |

You'll also need auth for the Codex CLI (ChatGPT login or an OpenAI API key). The worker model id is
`gpt-5.6-sol`. Install the Codex plugin from inside Claude Code:

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/reload-plugins
/codex:setup
```

The plugin delegates through the same global `codex` binary, so the raw `codex exec` calls in
`SKILL.md` work with or without it, it just adds the `/codex:*` slash commands the review steps use.

## Install (as a Claude Code skill)

Drop the skill folder into your skills directory:

```bash
git clone https://github.com/mathi3u/ai-review-loop.git
mkdir -p ~/.claude/skills/ai-review-loop
cp ai-review-loop/SKILL.md ~/.claude/skills/ai-review-loop/SKILL.md
```

Then invoke it in a Claude Code session with `/ai-review-loop`, or by asking it to "run the review loop"
on a build.

> Not on Claude Code? `SKILL.md` is a plain, self-contained playbook. The loop mechanics (the exact
> `codex exec` commands, the resume gotcha, and the review discipline) work as a manual runbook for any
> Claude-side agent.

## How it works

The full playbook lives in **[`SKILL.md`](./SKILL.md)**. The short version:

1. **Interview:** Fable resolves every open question before any code.
2. **Plan:** Fable writes `PLAN.md`: goal, measurable "done", ordered steps, tests-first strategy,
   files to touch, explicit non-goals.
3. **Critique:** Sol adversarially attacks the plan; Fable folds in every legitimate objection.
4. **Build:** Sol implements tests-first with `codex exec -s workspace-write`.
5. **Review:** `/codex:review` for a native pass, then Fable reads the actual `git diff` against the
   plan. No trust in self-reports.
6. **Loop:** not there yet? Resume Sol's session with numbered fixes. Repeat 4 and 5.
7. **Report:** spec, what was built, how many rounds, what's shippable vs deferred.

### Two gotchas worth knowing up front

- **`-s workspace-write` is mandatory** on build/fix calls. Without it the worker runs read-only and
  silently changes nothing.
- **`codex exec resume` does not accept `-s`.** On resume, pass write access as
  `-c sandbox_mode="workspace-write"` instead.

## Swapping the models

The loop was built and tested with **Fable 5** as the boss and **GPT-5.6 Sol** (`gpt-5.6-sol`) as the
worker, but the pattern holds for any capable Claude/OpenAI pairing. Point the `--model` flag at your
worker of choice, and keep your everyday codex default cheap by opting into the stronger model per call
rather than changing the global default.

## License

MIT, see [`LICENSE`](./LICENSE).
