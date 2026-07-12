# ai-review-loop

**A cross-AI adversarial build loop: a Claude model plans and reviews, an OpenAI model builds.**

Two models from rival labs pressure-test each other on a real coding task. The Claude side is the
**boss**: it interviews you, writes the plan, adversarially critiques it, and reviews every diff. The
OpenAI side (driven through the [Codex CLI](https://github.com/openai/codex)) is the **worker**: it
writes the tests and the implementation. The boss loops the worker until the work meets the bar.

```
  Claude (boss)                         OpenAI worker (codex exec)
  =============                         ==========================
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

- **Two independent perspectives.** The model that plans is not the model that builds, and it reviews
  the builder's work with a skeptic's eye. Plausible-but-wrong code has a harder time surviving.
- **Cheaper heavy lifting.** The token-expensive build/fix cycles run on the OpenAI (ChatGPT-auth)
  side, so a Claude subscription isn't burned on raw code generation. The Claude side only plans and
  reviews. Token saving is the bonus; the quality gate is the point.
- **The boss trusts nothing it hasn't read.** A green test report over a faked test is treated as a
  failure, not a pass. Every diff is read against the plan before it's accepted.

## Requirements

| Tool | Why | Install |
|------|-----|---------|
| **A Claude coding agent** | Runs the skill and plays the boss role. | e.g. [Claude Code](https://www.anthropic.com/claude-code) |
| **OpenAI Codex CLI** (`codex`) | Drives the worker model that writes the code. | [`github.com/openai/codex`](https://github.com/openai/codex) |
| **git** | The boss reviews by reading diffs; the worker sandbox needs a clean baseline. | preinstalled on most systems |

You'll also need auth for the Codex CLI (ChatGPT login or an OpenAI API key) and a worker model id to
pass to `codex` (for example `gpt-5-codex`).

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

1. **Interview:** the boss resolves every open question before any code.
2. **Plan:** the boss writes `PLAN.md`: goal, measurable "done", ordered steps, tests-first strategy,
   files to touch, explicit non-goals.
3. **Critique:** the worker adversarially attacks the plan; the boss folds in every legitimate objection.
4. **Build:** the worker implements tests-first with `codex exec -s workspace-write`.
5. **Review:** the boss reads the actual `git diff` against the plan. No trust in self-reports.
6. **Loop:** not there yet? Resume the worker's session with numbered fixes. Repeat 4 and 5.
7. **Report:** spec, what was built, how many rounds, what's shippable vs deferred.

### Two gotchas worth knowing up front

- **`-s workspace-write` is mandatory** on build/fix calls. Without it the worker runs read-only and
  silently changes nothing.
- **`codex exec resume` does not accept `-s`.** On resume, pass write access as
  `-c sandbox_mode="workspace-write"` instead.

## Configuring the models

`SKILL.md` is written generically so you can swap in whichever Claude/OpenAI pairing you run. It was
built and tested with a Claude Opus-class model as the boss and a `gpt-5.x` worker via `codex exec`.
Point the `--model` flag at your worker of choice, and keep your everyday codex default cheap by opting
into the stronger model per call rather than changing the global default.

## License

MIT, see [`LICENSE`](./LICENSE).
