---
name: bigwork
description: Carries out a large task as a dynamic workflow, following a fixed methodology for how subagents are briefed, sized, checked and reported on. The shape of the work is left to the task.
argument-hint: "<task>"
disable-model-invocation: true
---

# bigwork

Do the task below with the Workflow tool. Invoking this skill is the user's opt-in to run workflows for it.

Task: `$ARGUMENTS`

The user wants the result. Shape the orchestration to the task and run it through without pausing for sign-off; stop
only for a decision that is genuinely theirs. The rules below fix how the work is done, not what its steps are.

**In plan mode,** the plan gets an execution section: what the workflow fans out over, a table of model and effort per
group of agents, with the reason the next cheaper setting would not do, how results are checked, what the report will
hold. After approval, run it; its steps are phases of the workflow, not separate sessions. Without plan mode, show that
table when you launch, without waiting for an answer.

**The script follows the approved plan.** Use the models and effort the plan named. If you change any, say which and
why before launching, not after.

## Methodology

- **Scout before you script.** Find the real work list inline (files, call sites, questions, sources) so the fan-out
  runs over actual items, not guesses.
- **Take the cheapest setting that does the job.** Set `model` and `effort` explicitly on every `agent()` call, never
  above the session model. Judge each item, not each role: among the pieces of one stage usually only a few need the
  first row.

  | Job | `model`, `effort` |
  | --- | --- |
  | A mistake is expensive and no check would show it: user data, concurrency, resource lifetimes | `opus`, `high` |
  | Writing code, fixing a found cause, merging, reviewing a diff, refuting findings | `opus`, `medium` |
  | Working through an explicit list or criteria: live scenarios, audits, sweeps; edits a deterministic check settles | `sonnet`, `medium` |
  | Running a script, build or test suite and returning its output | `sonnet`, `low` |

- **Escalate on evidence.** When a check shows that an agent's work falls short, redo that item one row up with the
  failure in the brief. Don't start the whole group higher just in case. An item that still fails in the first row, or
  at the session model's limit, is not retried again: report it as open. Escalating follows the plan and needs no notice
  before launch; `log()` it and name it in the report.
- **Brief each agent as a peer with no context.** State the objective, what to return (a `schema` for anything the
  script processes further), which tools or sources to use, and where its scope ends. Vague briefs produce duplicated
  work and gaps.
- **Keep contexts short.** Every turn pays for the whole context again, so a few long agents cost more than the rest of
  the run. Cut the work where each part can be checked on its own, so that one agent finishes in under about 200k tokens
  of context. Put the files and lines that scouting found, and what earlier stages returned, into the brief. Long output
  goes to a log file; the agent reads only the failures.
- **No single wait over 4 minutes.** An agent's prompt cache expires after 5 idle minutes, and its whole context is then
  written again at many times the price of reading it. Tell every agent that builds or tests to run that in the
  background into a log and to wait in calls of at most 4 minutes, repeated until done; queueing for a lock counts as
  waiting. Writers run only the tests of what they touched; the full build is a separate agent from the last row.
- **Never let two writers share a file.** Agents that edit in parallel get disjoint files, or `isolation: 'worktree'`
  when that can't be guaranteed.
- **Check in a separate context.** Findings, claims and changes that matter are checked by an agent whose job is to
  refute them, not by the one that produced them. Scale checking to the stakes; mechanical work may need none.
- **Prefer deterministic checks.** Where a build, test suite, type checker, linter or grep can settle a question, run
  it instead of asking an agent's opinion.
- **No silent caps.** Anything that bounds coverage (top-N, sampling, skipped items, agents that returned `null`) is
  `log()`ged during the run and named in the report.
- **Name for the progress view.** Phases are the steps of the approved plan, under the same names (`Stock`, not
  `1 Stock`: the view numbers phases itself), or the pipeline's stages when there is no plan. Agent labels read
  `<role>: <item>` in plain words, understandable without the plan (`verify: placement rules`, not `verify 5`). All
  names are in English; `meta.name` is a short kebab-case name, `meta.description` says in one sentence what the run
  produces.
- **Size to the work.** Agent count follows the amount of independent work, not the maximum available. The session's
  workflow size guideline does not bind this skill: don't split a job into several workflows to stay under it. Split
  only where the main session must check or decide something between parts.

## Report

Lead with the result. Then keep apart what was verified (name the check), what is believed but not checked, and what
is unknown or was left out, and why.
