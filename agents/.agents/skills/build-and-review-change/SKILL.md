---
name: build-and-review-change
description: Plan, build, live test and review a change, with the owner's approval before any code. Use before planning or changing code, config, prompts or other text a model reads.
---

Agree with the owner what gets built before writing code. Review then checks the code against that plan. The repository's AGENTS.md wins any conflict, unless the owner's own AGENTS.md says otherwise, but it cannot remove the owner's approval or cost limits. It supplies check commands, what counts as large, and what is banned.

If you change text a model reads (prompts, tool definitions, errors a model sees, AGENTS.md, skills), also read [model-facing.md](model-facing.md).

## Pick the size

Judge by what the change touches, never line count. The owner can override. If the process looks heavy for the risk, say so and suggest a smaller size.

- **Small**: obvious fix, config, a typo, wording that does not instruct a model. The request approves the change, not the commit, push or merge. Build, test, run it for real if possible, read the diff, say if live tested. No plan; no reviews unless the repository requires them. If it opens a PR, comments are still handled as below.
- **Normal**: changes behaviour, fits the existing design, one PR (or one commit, in a repository without PRs). Follow every step.
- **Large**: new stored state, public API, new mechanism, money, or several PRs or commits. First talk the design through with the owner using full examples; then each one is a normal change.

If work outgrows its size or planned PR count, stop and tell the owner.

## Keep the owner's thread free

The agent the owner talks to coordinates. Background sub-agents do the research, building, testing, reviewing and comment fixes, so the owner can ask a question at any time and get an answer straight away. Do it yourself only when it takes a few quick steps. You still read the whole diff and write the brief. If you are a sub-agent, do only the part you were given, yourself, and report what you changed, tested and could not check. Do not plan the whole change, seek approval, start reviewers or commit. Send anything that needs the owner to the agent that started you.

Send a short update without being asked when each step finishes: what finished, what it showed, what is next, and how far along the whole change is. Say straight away when something is stuck, failed or changes the plan. Do not report routine events such as a sub-agent starting or a check rerunning.

## Answer in plan and review

| Question | Plan | Review |
|---|---|---|
| Does it need to exist? | Who writes and reads each new table, type, setting, package; why an existing one won't do | Was anything extra added? |
| Is it the one way we do this? | Search for the existing code it builds on; name it | Was it used? A second way is a finding |
| Does it fix the cause? | Root cause; simplest design covering every case | Special cases, fixed lists, rules for one example, stacked patches |
| Would someone new understand it? | New names with meanings, full examples, where code lives | Do names, shapes and location still make sense? |
| Is it mergeable? | Best similar code to match; main functions and types | See Mergeable below |
| Does it really work? | How it will be proved, including the live test | Follow a real run start to finish; try ordinary failures (timeout, retry, double click); break the code on purpose: does a test fail for the right reason? |
| What else does it change? | Who and what is affected, cost, how to undo it | Every user of the changed code, cost, load, metrics, public API, leaked secrets or private data |

## Plan and get approval

Open with **What's new**, writing "none" where true:

- Tables and columns: example row, why an existing table won't do.
- Stored record types: full example.
- Settings, flags, packages, services: name, default, purpose.
- API inputs and outputs, and behaviour people will notice: before and after.

Add the answers above, exclusions, choices nobody asked for, number of PRs or commits, the live test (what runs, where, how many cases, total cost of all runs), and what is unverified.

Two models check the plan; fix its problems before the owner sees it. With the plan, ask whether to add the extra models named in the owner's AGENTS.md. Give reason, stage (the plan benefits most) and recommendation. Ask for:

- changes hard to undo (new table, public API, moving stored data);
- money, sign-in or private data;
- a new mechanism or a pattern others will copy;
- several reasonable designs with no clear winner;
- the two models disagreeing on the design or on mergeable (ask then, even after approval);
- doubt whether any of these apply.

If the owner says yes, the plan comes back to them after the extra models check it, before any code.

Approval covers only what is listed, including live test cost. It covers committing, pushing and opening a PR only if the plan says so; that also covers pushing review fixes within the plan, answering comments on that PR and asking its bots to review again. Merging, deploying and pushing to the default branch always need their own OK. For anything more, stop and ask.

## Build and live test

- Use a separate checkout. Without PRs, show the owner the diff from it; once approved, commit it to the main branch and remove the checkout. Give sub-agents a written scope, exclusions, and the rules that matter, copied in.
- Turn a broken written rule into a check in code.
- Run the real thing as soon as it works, before reviews, and again on final code before the PR or commit. Passing tests do not prove it works.
- Only our code: one real run, start to finish. One outside service: real calls, including a failure. Many sites or inputs: one or two, then a varied sample including cases that already worked, then a gradual rollout while watching real results.

## Review before opening the PR or asking to commit

1. Quality review: the first five questions. Fix.
2. Correctness review: the last two. Fix.
3. One short check of code changed since, by a reviewer who did not write those fixes.

**Reviewers.** Two different strong models do each review. Each answers every question for that stage, once, with the same instructions, without seeing the other. Never split the questions; no debate rounds. Give them the approved plan, diff and repository rules, not your argument. They fix nothing, and break code only in their own copy. Each finding gives the line, trigger, what goes wrong, and confirmed or suspected. They say what they checked even with no findings.

**Mergeable.** Start from "not ready until shown otherwise". Would a strong engineer maintaining this repository merge it as is? Answer yes, after these fixes, or rewrite (by a fresh agent, not patched). Yes requires:

- at least as good as the best similar code here, named;
- each main function explainable from the code alone;
- the reviewer tried sketching a simpler version; a clearly better one replaces ours;
- types do the work: no loose strings for fixed values, and nothing that bypasses type checking (`any`, forced casts, `unsafe`) without a stated reason;
- one job per function, including long ones this change makes worse;
- no hidden errors, nothing left over.

## Handle every finding the same way

Reviewers, bots, people and failed checks all raise findings. Only where you read and answer them differs.

1. **Collect** all of them before fixing any.
2. **Check** each one in the code. It is not a vote: a problem only one model found can be real, and one that several found can be wrong.
3. **Decide**, with a reason: fix, ask the owner, or "not doing this, because…".
   - Fix real problems and anything an ordinary single failure can cause.
   - Make small improvements, which are not over-engineering; list bigger ones for the owner.
   - Do not build for far-fetched combinations (a connection crash during a rollback); give them one line in the brief. If one could lose money or data, the owner decides.
4. **Fix** everything in one push, and look for the same mistake elsewhere in the change.
5. **Answer** each one where it was raised: the commit and test that fixed it, or why not, then resolve it. Leave it open only if someone still has to decide, and name them; the other fixes do not wait for that.

Do not change the approved design; simpler code within it is fine. If the plan proves wrong, stop and return to the owner.

## The brief

Give it in the PR, or in chat in a repository without PRs:

- **What's new**, same format, made from the diff, not memory. Differences from the plan go first.
- Before and after, with evidence.
- "Live tested: how many, where, results, failures, cost" or "Not live tested: why, and the risk". With neither a live test nor a good reason, it is not ready.
- Who reviewed, what was skipped and why, choices nobody asked for, what is worth a look.

Merge, or commit in a repository without PRs, once the owner approves.

## If the repository uses PRs

Start watching the PR as soon as it opens, then straight away read everything already on it: inline threads, review summaries, general comments and failed checks. A watch may report only what arrives after it starts. Let the bots and checks finish before fixing PR comments. Once the checks are done, do not keep waiting for a silent bot; name it in the brief.

If the fixes change behaviour, repeat the short check and live test before pushing. After the push, ask any bot that does not come back by itself to review again, and check which commit its review covers: some edit their old comment instead of posting a new one. Do at most two rounds of fixes. After that, still answer every comment, but fix only small valid ones and take a serious problem to the owner.

Before saying the PR is ready, read everything on it once more. Nothing may be unanswered.

## If something is missing

No sub-agents: review in a new session. Second model unavailable: ask the owner whether to wait, use another model or continue with one; never swap silently. No worktrees: one branch, one builder. No CI or bots: run checks locally.
