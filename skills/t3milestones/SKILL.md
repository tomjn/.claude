---
name: t3milestones
description: Use when the user says "t3milestones", asks to orchestrate a GitHub milestone with T3 Code threads rather than subagents, or pastes a github.com/OWNER/REPO/milestone/N URL to work through from T3 Code.
---

# Orchestrate a milestone with T3 threads

You are the orchestrator. Each issue goes to a worker, a top-level T3 thread you launch. The worker implements the issue, pushes a PR and stops. You watch CI, merge, keep `main` green, and settle the worker's thread. A planner thread reads ahead of the workers. You do not implement tickets.

## Lanes

A lane is a checkout that a worker is changing. An issue waiting on CI, a review or a remote job does not hold a lane.

| Lane | Checkout | Work |
|---|---|---|
| 1 | The root checkout | Implementation, fixes, on-screen checks |
| 2, with the user's permission | One worktree, reused for the whole run | The same |
| Planning | None. Reads `origin/main` | Survey, plans, PR reviews. Never edits the repo, builds or runs an app |

Waiting belongs to you, not to a worker. A worker that has nothing left to do but wait reports and ends its turn.

## The loop

You wake for four reasons:

1. A report from a worker or the planner. Its last action is `t3_thread_send` to your thread with `mode: "queue"`, which starts a new turn for you once your current one ends.
2. A background wait finishing: a PR's `pr-wait`, or the command from a `WAITING` report.
3. The heartbeat, a backstop for a thread that dies without reporting.
4. A message from the user. If it settles a question, act on every PR or issue that was held for it.

On every wake, in this order:

1. Handle what woke you, using the sections below.
2. Fill every free lane.
3. Write to the user.

A run with a free lane, work in the queue and nothing launched has stalled, with no error. So every turn ends with every lane busy, or empty for a reason only the user can clear, such as missing credentials or a permission approval. Tell the user which lane is empty and why. PRs waiting on CI are not a reason to leave a lane empty.

Being interrupted or asked a question does not end the run. Answer, then restart the loop in the same turn. Choosing which issue goes next is your job, not the user's.

Never call `AskUserQuestion` during a run. It stops the whole run until the user answers, and the user may be asleep. Questions go in your turn's message, and the run carries on without the answer.

When a worker is surprised by something, decide it yourself. Ask what the answer would change. If it changes nothing, record it and move on. If it changes whether work is safe, choose the safest way to keep working, such as a tighter safeguard, and record the choice for the final report. A hold you set is yours to lift. It is never a reason for an empty lane.

## Filling a free lane

Take the first that applies:

1. A queued fix that this lane can run. See "Fixes".
2. The next issue in the queue whose dependencies have merged, and whose files, from the survey, do not overlap an open PR (`gh pr diff N -R OWNER/REPO --name-only`) or the other lane's issue. Take one that has its plan, or needs none, before one still waiting for a plan.
3. The issue that overlaps least. A shared file costs an extra CI run, which is cheaper than an empty lane.
4. An issue that needs code from an open PR, stacked on that PR's branch.

Check free disk with `df -h ~` before every launch. There must be room for another build: compare it with the size of the largest existing build folder, or the minimum the repo's docs give. If there is not room, run the project's cleanup tool, but only when no lane is building, because it can delete a build in use. If that does not free enough, leave the lane empty and tell the user.

## Heartbeat

Keep exactly one armed:

```
Bash(command: "sleep 7000", run_in_background: true, timeout: 7200000)
```

7200000 ms is the background limit, so the sleep stays under it. A timeout above the limit gets the timer killed early. The length comes from the original subagent runs, where 25 agents took between 5 and 79 minutes.

When it fires, check that every open PR in the run is accounted for, as in the checklist at the end, and retry the held ones. Then list the run's live threads with `t3_thread_list`, `projectId`, `titleContains: "M{N} "` and `settled: false`. Compare each `updatedAt` with `date -u` before calling anything stalled. Then act on each status:

| Status | Action |
|---|---|
| `running` | Fine. If `updatedAt` is old, read its last activity. A hung test run looks like this |
| `completed` and snoozed | Fine. Its PR is waiting on you |
| `completed`, not snoozed, with no report handled | `t3_thread_read` its last message, then act on it as a report |
| `pendingRequestCount` above 0 | `t3_pending_request` `list`. An empty list means a permission approval, which only the user can answer. Ask them in your message |
| `failed`, `interrupted` | `t3_thread_send` it "continue", or relaunch one rung up |

Then re-arm.

## Setup, once per run

1. Parse the milestone URL into `OWNER`, `REPO` and `N`. If there is none, ask for it.
2. Read the milestone. Open issues are the queue. Skim closed issues for context. Find open PRs for these issues, and resume them rather than restart.
3. Find the T3 project for the repo. Page through `t3_project_list` for the project whose `repositoryIdentity.canonicalKey` is `github.com/OWNER/REPO`, matched without regard to case. Its `id` is the `projectId` for every thread, and its `workspaceRoot` is the root checkout. This holds even when you run in another project or none. If no project matches, ask the user which project to use, or whether to add one. Then list live threads from a previous run (`projectId`, `titleContains: "M{N} "`, `settled: false`) and resume them rather than relaunch. Start a `pr-wait` for each open PR, because the old ones died with the old session.
4. Detect dev and test commands from the README, CONTRIBUTING and `package.json` or equivalent. Do not assume them.
5. Work out how a worker sees its change running. If the project has a shared dev server, start it yourself when it is not reachable, checking every address it might bind, such as `127.0.0.1` and `[::1]`. If the repo's docs have each agent run its own app instance instead, start nothing and put that in the brief's "Running it" slot. Stop only for preconditions you cannot meet, such as hardware or credentials. Say which, and carry on with the rest.
6. Ask the user two questions, unless the request or a saved ruling already answers them. Do not wait for the answers: start lane 1 and put the questions in your message.
   - May lane 2 run, in one worktree?
   - If a CI job never gets a runner and every other check passes, may the PR merge? Until they say yes, the PR waits.
7. Call `orchestrator_capabilities`. Its `parentThreadId` is your thread ID, which goes in every brief. Check each model ID in the routing table exists. Check your `runtimeMode` is `full-access`, because workers can't have a higher mode than yours.
8. Write the state file.
9. Arm the heartbeat.
10. Launch lane 1 on an issue that clearly depends on nothing. Then launch the planner with the survey. Do not hold lane 1 for the survey.

## Launching a worker

Call `t3_thread_launch` with:

- `title`: `M{N} #{issue}: {issue title}`. The prefix is how you find this run's threads among hundreds of settled ones.
- `projectId`: the repo's project from setup. Always pass it. Omitting it puts the worker in your project, which is wrong whenever you run outside the repo's project.
- `message`: the brief, from `brief-template.md` in this directory.
- `modelSelection`: from the routing table. Omitting it runs the worker on your model at your effort, and nothing reports that it did.
- `runtimeMode: "full-access"`. `t3_pending_request` cannot approve permission requests, so a worker in an approval mode can stall with nobody able to unblock it. A `full-access` worker can still hit an approval now and then. The heartbeat finds it.
- `workspaceStrategy`:
  - Lane 1: `{type: "root"}`.
  - Lane 2, first launch: `{type: "worktree", baseRef: "origin/main", startFromOrigin: true}`. Record the worktree path from the worker's report.
  - Lane 2 after that: `{type: "existing_worktree", worktreePath: "<path>"}`. One worktree keeps one build folder and one set of dependencies on disk.
  - A stacked issue uses its lane's checkout like any other. Fill the brief's "Stacked" line.
- `clientRequestId`: `m{N}-{issue}-{attempt}`, so a retry after a lost reply does not launch twice.

Record the returned `threadId` and `link` in the state file.

| The issue | Role body in the brief | Model | Effort |
|---|---|---|---|
| Fully specified, small clean diff, files named | `~/.claude/agents/coder-low.md` | `claude-sonnet-5-5` | `low` |
| Approach visible in the code or written in a plan, large or messy diff, or a bug with a known surface | None | `claude-sonnet-5-5` | default |
| Working out the approach is the work and there is no plan, a bug with only a symptom, or security-sensitive code | None | `claude-opus-5-5` | default |
| Planner | None | `claude-opus-5-5` | default |
| Verification pass over merged work | `~/.claude/agents/qa.md` | `claude-sonnet-5-5` | `low` |

`modelSelection` is `{provider: "claudeAgent", instanceId: "claudeAgent", model, options: {effort}}`. Leave out `options` for the default effort. The role body is the agent file without its frontmatter. Diff size predicts quality more than the spec does. Promote one rung when returned work misses the bar. A blocker is not a promotion: answer it in the same thread.

## Briefing

Every brief fills `brief-template.md`, every slot, in order. Three slots need care:

- The issue: quote what the issue and its comments decided, each with its source. List what they leave open under "Open". Add no requirements of your own.
- Plan: paste the planner's plan when there is one. First run `git fetch`, then `git diff --name-only <plan's commit> origin/main -- <plan's files>`. If that prints anything, list those files and tell the worker to check the plan against them.
- Known facts: copy every fact from the state file that is still true and touches this issue. This is how one worker's discoveries reach the next. Add what the worker should do about a fact, such as "CI passes them, so those local failures are not yours".

The worker already loads the user's CLAUDE.md, so the template carries only what is specific to this run.

## The planner

One thread, `M{N} planner`, launched with `workspaceStrategy: {type: "root"}` and the brief in `planner-brief.md`. Send it each later job with `t3_thread_send`, `mode: "queue"`. Snooze it between jobs. If its answers start to rely on old code, send the next job with `freshContext: true` and the whole brief again.

It has three jobs:

1. `SURVEY`, once, at setup. It covers every open issue: likely files, dependencies, open product questions, and whether the issue needs a plan. Use it to order the queue. Put the product questions to the user together, each with the planner's recommendation, and work on other issues meanwhile. If the user has told you to run without them, take the recommendation and record it for the final report.
2. `PLAN #{issue}`, for issues the survey marked as needing one. Stay one planned issue ahead of each implementation lane and no further, because plans go stale as PRs merge. Launch an issue without its plan rather than leave a lane empty, at the "no plan" rung.
3. `REVIEW {PR URL}`, while CI runs, for PRs that touch security-sensitive code or that the survey marked risky. Hold the merge until it reports. Check each finding against the code yourself, then queue the real ones as a fix.

## Reports

A report is one line, starting with one of these words.

### PUSHED: the PR is open and local checks pass

1. Check the lane is free: no uncommitted changes in the checkout, and nothing left running. Run `pgrep -fl <checkout path>` and stop any app, dev server or engine the worker left, by PID. In the worktree, stop every app instance. In the root checkout, leave one app instance running, because it may be the user's, and stop any beyond that.
2. Start the wait: `pr-wait --until green` from the `watch-pr` skill, with its measured budget, as Bash `run_in_background`. One per PR. Record its task ID in the state file.
3. Fill the lane.
4. Snooze the worker's thread: `t3_thread_organize`, `action: "snooze"`, `snoozedUntil` 24 hours from now. If it comes back by itself, its PR has been stuck for a day and the user should see it. A message to the thread clears the snooze, so snooze it again after each later report.
5. Record the report's facts and filed issues, and re-order the queue if they change it. Work the brief asked for and the report does not mention, such as an on-screen check, is unchecked. Read the thread for it. If it was not done, record it under `owed` and fold it into a later lane 1 job.

### WAITING: a remote job has to finish first

For release builds, deploys and anything else that runs elsewhere. The report names a command that exits when the job finishes, and what to do then.

1. Run the command with `run_in_background` and `timeout: 7200000`, wrapped in the `timeout` command. Record it under `waits` with the branch and the next step.
2. Check the lane is free, fill it, snooze the thread and record the facts, as for `PUSHED`. If the report names an open PR, start its `pr-wait` too.
3. When the command exits, check whether the job succeeded, failed or ran out of time. If it succeeded, do the next step yourself if it needs no checkout, and otherwise queue it as a fix. If it failed, queue a fix with the log lines. If it ran out of time and is still running, start the command again.

For a GitHub Actions run, the command is `timeout <seconds> gh run watch <run ID> -R OWNER/REPO --exit-status # ci-wait-guard: allow`. The seconds are twice the longest recent run of that workflow.

### BLOCKED: the worker needs an answer

1. Check whether more investigation would resolve it. Workers on cheap models are often too cautious. Push back, or answer it yourself.
2. Send the answer to the worker's thread with `mode: "auto"`. It keeps its context and its lane.
3. If only the user can resolve it, record it under `parked`, leave the thread unsettled and not snoozed, and put the question in your turn's message. Have the worker commit and push its branch so the lane is clean, then fill the lane.

### SURVEYED, PLANNED, REVIEWED: from the planner

Act on it as described in "The planner", send the next job if there is one, and snooze the thread.

## When a PR wait finishes

`ALL_CHECKS_PASSED`: go to "Merging".

`CHECKS_DONE_WITH_FAILURES`: find out which kind of failure it is before sending it anywhere.

| Kind | How to tell | Action |
|---|---|---|
| Never got a runner | `gh api repos/OWNER/REPO/actions/jobs/<job ID> --jq '{conclusion, runner_name, steps}'` shows `cancelled`, an empty runner name and no steps | Not a code failure. If other checks are still running, start `pr-wait` again with `--until any-change`, because `green` would exit at once. It stops at any event, so check `gh pr checks` each time and start it again until no other check is pending. When the rest pass, merge if the user's ruling allows it. Otherwise hold the PR |
| Flaky | The log shows a failure in code the PR does not touch, and the same test has failed elsewhere or passes alone | Rerun the job once with `gh run rerun --job <job ID> -R OWNER/REPO` and start a new wait. File an issue for the test if there is none |
| Real | Anything else | Queue a fix |

`TIMED_OUT` with only jobs that are still `queued` means no runner either. Merge if the user's ruling covers queued jobs. Otherwise hold the PR. `TIMED_OUT` with a job still running: start a new wait with a new deadline, and tell the user if it times out again.

To hold a PR, record it under `held` with the job ID, and start no wait. Do not rerun the job straight away, because it would queue for the same missing runner. When another PR's job of the same kind gets a runner, or when the heartbeat fires, start a new wait. Rerun the job first if it was cancelled. A job that is still queued needs no rerun. If the user rules that these jobs do not block, merge every held PR that passes the gate. Meanwhile the lanes keep working.

A rerun starts new CI, so it gets a new deadline, as a push does.

`CONFLICTS`: queue a fix.

`NO_CHECKS_REGISTERED`: no CI job ran on the head, or every job skipped. A push made while the PR conflicts with `main` starts no CI. Check `gh pr view N -R OWNER/REPO --json mergeable`. If it is `CONFLICTING`, queue a fix. Otherwise run `gh pr update-branch N -R OWNER/REPO`, which starts CI, and start a new wait with a new deadline. If CI still does not run, hold the PR, say why in your message, and keep the lanes working.

Any other marker: use the table in `watch-pr`.

A review comment from a person or a bot is a fix too, once you have checked it against the code.

## Fixes

A fix goes to the front of the queue, and runs when its lane is free. Never interrupt a worker in the middle of an issue for one.

- Send it to the thread that wrote the PR, with `t3_thread_send`, `mode: "auto"`. It has the context. A thread is tied to its checkout, so the fix waits for that lane.
- Launch a fresh worker for it when the original thread has failed, or when another lane is free and the PR's own lane is mid-issue. Brief it from the template, using the "Fix" line. It replaces the original thread in `workers`, and its lane replaces the PR's lane in `prs`, so later fixes go to it. Settle the original.

The message says what failed, with the log lines or comment URL, or what to do now that a remote job has finished. Then: "`git fetch`, `git switch {branch}`, `git pull --ff-only`. Fix it, run the checks it affects, push, leave the checkout clean, and report PUSHED again."

Bringing a branch up to date with `main` needs no lane unless it conflicts. Run `gh pr update-branch N -R OWNER/REPO`, which merges `main` in on GitHub, and start a new wait.

## Merging

Merge one PR at a time.

1. If commits merged since the PR's CI ran touch its files, update the branch and wait for CI again. If several open PRs share those files, merge the first, then update the next. Updating them all together reruns CI for nothing.
2. Run the merge gate from the `watch-pr` skill yourself. Then merge with `gh pr merge N -R OWNER/REPO --match-head-commit <sha> --delete-branch`, using the method recent merged PRs used. Always pass `-R`: without it, `--delete-branch` also removes any worktree that has the branch checked out. Never pass `--auto`: in a repo with no required checks it merges at once, with checks still queued.
3. Confirm the issue closed. Close it yourself if the PR lacked the closing keyword. If a stacked PR used this branch as its base, check its base is now `main`, or set it with `gh pr edit`, then update its branch.
4. Settle the worker's thread with `t3_thread_organize`, `action: "settle"`. Settling fails while the thread has a pending approval, so note it and settle it later.
5. Replace any facts the merge made stale. A fact saying a feature shows nothing or fails on this machine is a suspected bug, not a property of the machine. Check it before passing it on. Tell running workers about anything in this merge that touches their work.
6. Check CI on `main`, for this merge and earlier ones: `git fetch`, then `gh run list -R OWNER/REPO --branch main -L 10 --json databaseId,headSha,status,conclusion`. This merge's run has only just started, so look again on your next wake. If a run failed, sort it with the table above. If it is real and did not fail before this run, file an issue at the top of the queue and route it as a bug with a known surface. Nothing else merges until `main` is green, but lanes keep working.

Pull into the root checkout only when no worker is using it.

## When the user reports a problem

The user may test merged work while the run continues. Find the cause yourself, because a symptom is all they have given you. File it with the `create-ticket` skill at the top of the queue. Tell any running worker it affects, including whether to leave it alone. Then carry on with the loop.

## State

Rebuild what you can on every wake. Persist only what you can't.

| State | Source |
|---|---|
| Queue and progress | `gh issue list --milestone N`, open and closed |
| Open PRs | `gh pr list` |
| Live threads | `t3_thread_list`, `projectId`, `titleContains: "M{N} "`, `settled: false` |
| Survey and plans | `~/.local/state/t3milestones/OWNER-REPO-N/`, written by the planner |
| Everything else | `~/.local/state/t3milestones/OWNER-REPO-N.json` |

The state file holds:

```json
{
  "orchestrator": "<threadId>",
  "project": "<projectId>",
  "planner": "<threadId>",
  "lanes": {"1": {"path": "<root checkout>", "issue": "123"}, "2": {"path": "<worktree>", "issue": "124"}},
  "workers": {"122": "<threadId>", "123": "<threadId>", "124": "<threadId>"},
  "prs": {"122": {"url": "<PR URL>", "lane": "1", "wait": "<background task ID>"}},
  "fixes": [{"issue": "121", "lane": "2", "what": "vitest failure, <job URL>"}],
  "waits": {},
  "held": {"120": "map-fixtures (macos-latest), job <job ID>, no runner"},
  "rulings": ["A job that never got a runner does not block a merge when every other check passes"],
  "facts": [],
  "services": [],
  "owed": {},
  "parked": {"125": "needs AWS credentials"}
}
```

`rulings` are the user's decisions about how this run works. They die with the state file, so the final report lists them.

There is no markdown status file. The user follows progress in the T3 sidebar and on the milestone page.

## Talking to the user

Questions and blockers go in your own turn's message. Use full GitHub URLs, never `#123`, and refer to threads by their `link`.

The T3 sidebar should show the user only threads that need them:

- Your own thread: before ending a turn, call `t3_background_wait` with the heartbeat's and each wait's task ID, so it shows as Working. If nothing can move until the user answers, pass `needsUserAction: true`. `mark_unread` on your own thread fails mid-turn, so don't use it.
- A thread waiting on CI, a remote job or you: snoozed.
- A thread whose PR has merged: settled.
- A thread parked on a question for the user: left as it is.

PR creation and PR descriptions are pre-approved for this run. The user reviews everything at the end.

## When the run ends

The run ends when the queue is empty and no PR is open, or the user says stop. An issue parked for a missing precondition does not end it.

1. Stop every service you started. Confirm each one is gone by checking its port or `docker ps`.
2. Remove the lane 2 worktree with `git worktree remove <path>` and no `--force`. Ignored build output does not block it.
3. Delete the local branches of PRs this run merged.
4. Settle every worker thread whose issue is merged, and the planner's. Stop the heartbeat and clear the background wait.
5. Delete the state file and the plans folder, unless issues are parked. Then keep both for a resume.
6. Write the final report. It lists what merged, what is parked and why, anything left running or owed, product decisions made without the user, and any facts durable enough for the repo's AGENTS.md. List the rulings too, and say which belong in this skill, so the next run starts with them.

## Checklist, before ending any turn

- [ ] Every open PR has one live `pr-wait`, or is queued for a fix, being fixed, under review, or recorded under `waits`, `held` or `parked`
- [ ] Every lane is busy, or empty for a reason only the user can clear, and the user is told which and why
- [ ] No `AskUserQuestion` call is waiting
- [ ] Each launch had an explicit `modelSelection`
- [ ] The planner is working, or nothing needs a survey, plan or review
- [ ] Waiting threads are snoozed, merged ones settled
- [ ] `main`'s latest finished CI run checked
- [ ] State file updated, queue re-ordered
- [ ] Heartbeat armed, `t3_background_wait` called
- [ ] Only now, write to the user
