---
name: check
description: Find the cause of a Data Alerting issue in the code, with Datalyze. Data Alerting saw an event stop, drop or spike, a property go blank, or an event a Tracking Agent design built never arrive; this reads the check Datalyze wrote in `.datalyze/checks/<id>.json`, finds where the event is sent and what changed around it, looks at the issue's own data, and writes one verdict with evidence to `.datalyze/checks/<id>.answer.json`. A run can carry several checks from one alert run; each gets its own answer. When this repo's code broke it, it also builds the fix, checked by the verifier, which the Datalyze action opens as one pull request. Use when Datalyze runs a check (the prompt names the check file).
---

# Check

One issue, one answer. Data Alerting already knows what broke and when: the check file says it. Your job is why. Say it in at most three sentences a person can act on, backed by the commit, the pull request, the `file:line` or the query that shows it. Target: an answer within 20 minutes. Don't audit the repo.

Until the verdict is `code_broke`, this skill reads only. With that verdict it builds the fix (step 6): the smallest change to the code, and the plan when the fix needs it. It never commits: the Datalyze action puts the fix on its own branch and opens the pull request. Every other verdict changes nothing but its answer file.

**Several checks.** When the prompt names more than one check file, they come from one Data Alerting run. Do steps 1 to 7 for each, one after another, and write each answer to the file the prompt names for it. Read what you already found for one before the next: two issues often share a cause (one change broke both), and then they get the same verdict and one fix. Keep each fix to its own files and list them in its answer (`fix_files`, step 7); fixes that touch the same file are opened as one pull request. Run the verifier once, after every fix is built, with all of them.

## On a runner

When Datalyze runs this skill on GitHub (the prompt comes from Datalyze), the run has one disk and a time limit, and Datalyze saves your work every few minutes so a run that stops part-way is carried on by the next one (RUN-FRAMEWORK.md). So:

- **Never install the repo's dependencies or build it** (`npm install`, `yarn`, `pip install`, `gradle`, `docker build` and the like). Datalyze refuses those commands on a runner: a large repo's dependencies fill the disk. Read the code, its types and its call sites instead. Datalyze's build check runs the repo's own commands after you finish, in a sandbox.
- **Give work to subagents only where this skill's steps say to,** and never two subagents the same file. Never split a build into subagents that each edit the code or the plan, or run the checks at the same time: you write every change yourself, one item after another. A long piece of work fits without them: when the run's time is up, Datalyze keeps what's done and carries the rest on in a new run.
- **Mark progress where this skill asks, as you go,** never all at the end (a work list's `state`, area files, cards). What's marked when a run stops is what the run that carries it on knows is done.
- **Carrying on from a stopped run:** when the prompt says an earlier run stopped part-way and its work is in the working tree, read `git status` and `git diff` first. What's marked done is done. Something still to do may be half written: finish it from what's there, don't write it again.

## 1. Read the check and the knowledge

Call the `knowledge` tool with `job: "audit"`. If the licence is inactive, say so in one line and stop.

Read the check file the prompt names. What it holds:

- `issue.unit`: `event:<event>`, or `prop:<event>:<property>` for a property on an event (`:` in a name is written `%3A`). `issue.event` and `issue.property` are the plain names.
- `issue.condition`: `stopped`, `dropped`, `spiked` or `never_arrived`. `issue.first_broken` and `issue.last_broken`: the days, in `issue.time_zone`. For `never_arrived`, `first_broken` is the day the event went live.
- `issue.design`, for `never_arrived` only: the Tracking Agent design that built the event. `repo`, `n` (design #n), `pr` (its events pull request, when known), `merged_at`, `live_date`, `live_source` (`deployment`: a production deployment held the merge; `merge`: none was seen, so it was judged from the merge; `data`: none was seen, but another event of the same design had data from `live_date`, so the release was out; `version`: mobile, the first new app version), `mobile`, `live_version` and the event's `properties`. It can be null: then find the design from the plan's changelog (`ref: design-<n>`) and the events pull request that added the call.
- `issue.values`: the daily values Data Alerting saw, oldest first (`value_kind` says counts or fill rates), and `issue.normal`, the value it expects.
- `issue.group`: the other units broken by the same cause (one property gone on several events, everything down at once).
- `earlier`: earlier checks on this issue, their answers and what the person replied. A person's reply is binding: don't give the same answer again unless something new shows it, and carry on from what they said. An earlier check's `fix` is the pull request it followed and where that stands (`merged`, `live_at`): when it merged and went live and the issue is still broken, the fix didn't work or didn't reach people. Start from it: read what it changed, check it is on the default branch and was deployed, and look for what it missed.
- `started_by`: `automatic` when Data Alerting started the check by itself, `person` when someone pressed the button.

Read `.datalyze/context.md` and `.datalyze/decisions.yaml` if they're there.

## A never-arrived event

`never_arrived` is different from the other conditions: the event has never sent anything since a design built it, so there is no "before" to compare with. The question is why the call that design added sends nothing. Steps 2 to 5 apply with these changes:

- **Where it is sent (step 2):** start from the design's events pull request (`issue.design.pr`, else the merge that added the call). When `issue.design.repo` is another repo and nothing here sends it, the verdict is `not_in_this_repo`, naming that repo.
- **What changed (step 3):** the design's pull request itself, then every commit since it that touches the call, its caller, the wrapper or the SDK setup. Check, in this order:
  - The call is on the default branch, not reverted or lost in a later change.
  - The name it sends matches the plan exactly, character for character, and the tool's spelling.
  - It is reached: not behind a flag, an env var, a development-only check or a branch that can't run, and the side's wrapper sends in production.
  - It fires at the moment the plan's `fires_at` says.
  - It reached people: with `live_source: merge` no deployment was seen, so check one ran after the merge; with `data` the release was out (its other events arrived), so look at this event's own path; on mobile, check that `live_version` holds the code.
- **The data (step 4):** the event's own values are all zero, so the question is whether people got to it. Look at the steps before it in the same flow, and at the design's other new events. If they arrive and this one doesn't, the code is the likely cause. If the steps before it have no data either, nobody has reached it yet.
- **The verdict (step 5):**
  - `code_broke`: the call is missing, misnamed or unreachable because of this repo's code. Build the fix (step 6), with the commit and line that show it.
  - `already_fixed`: a later change on the default branch wires it up and hasn't gone live yet.
  - `changed_on_purpose`: a later change removed the event or its feature on purpose. Suggest `stop_watching`.
  - `real_change`: the call is right and reached, and the data shows nobody has done it since it went live. No `suggest`.
  - `outside_code`: the code is right and people reach it, but nothing arrives: a key or env var, the deployment, the tool.
  - `unsure`: as for the other conditions.

## 2. Find where it is sent

Look the event up in the plan with the `registry` tool (`name`): its entry, its area and `fires_at`. Then run `scan` for the code that sends it and read the code around each call (`sed -n` on the lines `scan` gives). For a property, find where its value comes from.

If no code in this repo sends it, stop here: the verdict is `not_in_this_repo`. Say where it probably comes from when you can tell (a library name in the data, a service the plan names).

## 3. Find what changed

List the commits on the default branch from 14 days before `first_broken` up to now that touch the files around each call: the call itself, its caller, the component, the analytics wrapper and the SDK setup, `package.json` and the lockfile (an SDK bump), and the env var names the call reads. Use `git log --format='%H %ad %s' --date=iso -- <files>` and `git show <sha> -- <file>` on the ones that matter. A `(#123)` in the commit's own subject names its pull request. Otherwise name a pull request only when the commit is in it: for a merge `M` after the commit, `git merge-base --is-ancestor <sha> M^2` succeeds and `git merge-base --is-ancestor <sha> M^1` fails. A merge that came after the commit didn't bring it just because it came next. A commit on the default branch's own line (`git log --first-parent`) with no pull request of its own was pushed straight to the branch: say so ("pushed straight to main"), and name no pull request. `gh pr view` gives a pull request's details when `gh` works here.

When GitHub has production deployment statuses for those commits, use the time the change went live, not the merge: a change merged on 6 Dec that went live on 7 Dec explains a break on 7 Dec.

## 4. Look at the data

Call `snapshot` once with `audit: true`. In a check run it returns the run's own pull, made before you started: only the issues' events and the plan's other events in the same areas, for the last 60 days, never the whole project. Then use `data_query` for the splits that decide it, for example:

- the event per day by `platform` and `lib`: one platform or one library gone points to code; all of them down the same share points to people.
- the steps before it in the same flow, per day: down by the same share as the event, it's a real change in how many people got there.
- for a property: its fill rate per day by platform (`prop_values`).

A day with status `not_measured` is unknown, never zero. When there's no data (no keys, the pull failed), say so and work from `issue.values` and the code.

## 5. Decide one verdict

| Verdict | When |
|---|---|
| `code_broke` | A change in this repo stopped, moved or broke the call, or the value it sends. |
| `already_fixed` | It broke, and a later change on the default branch already put it back. Give that change in `related_pr`. |
| `changed_on_purpose` | A change removed or replaced it on purpose (a page retired, an event renamed). Give the replacement in `suggest` when there is one. |
| `real_change` | The code didn't change and the data shows fewer people doing it (the steps before it fell too). |
| `outside_code` | The code didn't change and the data doesn't show fewer people: a key or env var, the analytics tool, a server outside the repo. |
| `not_in_this_repo` | No code in this repo sends it (step 2). |
| `unsure` | Two or more causes fit and the evidence doesn't pick one. Ask the one question that settles it. |

Pick the first that the evidence shows. Never pick `code_broke` without the commit and the line.

## 6. Code broke it: build the fix

Only for `code_broke`, and only when you have the commit and the line. One cause, one fix: put back what the change dropped or broke, the way this codebase already sends tracking. Read the `implement` skill (`../implement/SKILL.md` from this skill's folder) for how a fix is built and checked: its sections 2 to 4 apply as written, with the issue's event as the one item and the default branch as the base.

- The smallest change that makes the event (or the property) send again, at the moment and with the values its plan entry says. No refactors, nothing unrelated. Keep the event's `fires_at` true to the calls you write.
- Run `validate` and `scan` with `base` set to the default branch, and fix until both pass. Never change the rules to make them pass.
- Give the `verifier` agent the diff, the event's plan entry and what broke it (the commit and the line), as implement does, in the foreground. Wait for it. Apply its blockers, at most two rounds. Its answer must end with a `Verdict:` line and a call to its `verdict` tool: if it didn't make that call, ask it again to record its result. Without that record the fix opens as a draft, however the verifier judged it. Never call the `verdict` tool yourself.
- When the fix needs a choice only a person can make (two ways to put it back, a platform you can't tell should send it), don't build it: undo your edits, and ask that one question in the answer (below). The person's answer comes back in `earlier` on the next check, and that run builds it.

Write `.datalyze/checks/<id>.fix.md` (the check's id): what the fix changes, in two to five plain lines, naming files and lines. The pull request shows it. Leave the work list, the branch and the commit to the action.

## 7. Write the answer

Write `.datalyze/checks/<id>.answer.json`, the file the prompt names:

```json
{
  "verdict": "code_broke",
  "summary": "PR #412 (merged 6 Dec) moved Pay into PaymentSheet and dropped the track call (checkout/PaymentSheet.tsx:88).",
  "evidence": [
    { "kind": "pr", "ref": "https://github.com/acme/shop/pull/412", "note": "Merged 6 Dec 14:02, moved the Pay button." },
    { "kind": "file", "ref": "checkout/PaymentSheet.tsx:88", "note": "The new button has no track call." },
    { "kind": "query", "ref": "checkout_completed by platform, 1 to 8 Dec", "note": "Web went from about 400 a day to 0 on 7 Dec; iOS unchanged." }
  ],
  "related_pr": null,
  "suggest": null,
  "question": null,
  "fix_files": ["checkout/PaymentSheet.tsx"]
}
```

- `summary`: at most three sentences and 600 characters, what the issue page and Slack show. Longer is cut at the last sentence that fits, so put what happened first. Name files, lines, commits and pull requests; never quote code. Plain words: what happened and when.
- `evidence`: up to 12 items, each `{ kind, ref, note }`. `kind` is `commit` (the sha), `pr` (its GitHub link), `file` (`path:line`) or `query` (what you asked and over which days). Every number in the summary comes from a query here.
- `related_pr`: `{ number, url, merged_at, live_at }` for `already_fixed` (the change that put it back) and, when there's one, the change that broke it.
- `suggest`: `"expected"` or `"new_normal"` for `real_change`; `"stop_watching"` or `{ "watch_instead": "<event>" }` for `changed_on_purpose`; otherwise null.
- `question`: for `unsure`, and for `code_broke` when the fix needs a choice first (step 6): `{ "text": "...", "options": [{ "label": "...", "recommended": true }, { "label": "..." }] }`, at most four options and one recommended. Any other verdict has none.
- `fix_files`: for `code_broke` with a fix built, every file the fix changed (paths from the repo's root), the plan files included. With several checks, only this check's fix: a file you changed for another check's fix goes in that one's list.
- `repo_kind`: how the code with the call ships: `web` (a site or web app), `server` (a backend or job) or `mobile` (iOS, Android, React Native, Flutter). Data Alerting waits longer for a mobile fix to reach people.

Leave out `id`, `repo`, `head`, `run_id` and `pr`: the run adds them, and opens the pull request from your fix. Datalyze reads only this file; nothing you say elsewhere reaches the person.
