---
name: review
description: Decide what analytics tracking a code change needs, with Datalyze, and write the proposal a person approves. Use on a pull request, a branch or the working tree in any repo with a Datalyze tracking plan (a `.datalyze/` folder), for "what does this branch need", "what does this branch need for tracking", "is this PR ready", "review this PR's tracking", "did this break any events", "what events does this change need", or when Datalyze runs on a pull request. In such a repo, a question about what a branch or PR needs includes its tracking, so run this skill even when the question doesn't say "tracking", alongside any code review. Most changes need none. It checks every existing event the change can reach before proposing anything. It doesn't edit code, and in the plan it changes only where the reached events fire (`fires_at`).
---

# Review

The job is to say what a change needs for tracking, and nothing more. Most changes need nothing, and "no tracking change needed" is a good result. Breaking an existing event is worse than missing a new one, so the existing events come first.

Review doesn't edit code or the plan, with one exception: where the reached events fire (`fires_at`), which describes the code and needs no one's approval (step 2). It writes a proposal; `implement` builds it once a person approves.

## 1. Get the knowledge and the change

Call the `knowledge` tool with `job: "review"` and read all of it. If the licence is inactive, say so in one line and stop.

Read `.datalyze/context.md`, `.datalyze/decisions.yaml` if it's there (the team's answers to audit questions and skipped suggestions: binding, and never asked again), the plan (the `registry` tool), and the change, with the `change` tool, `base` the one you were given, else the default branch: first the list of changed files, then the hunks of each file that matters for tracking. On a working tree with no branch, use `git diff HEAD` plus untracked files. Leave `.datalyze/` out of the change.

**Read only what you need.** Every result stays in your context for the rest of the review, so a whole file read once is paid for on every later step. Read a diff file by file with `change` (never `git diff` or `cat` on whole files), code around a call with `sed -n` on the lines `scan` and `reach` give, and the plan with the `registry` tool (`name` for one event, `area` for one area), never by printing its YAML files. The tools' rules are in this skill and `proposal-format.md`: when `check_proposal` refuses something, fix the file from its message and these files, and never read Datalyze's own code to find out why. A `_map/` folder in the registry is a tracking map an older Datalyze version wrote. It's out of date: never read it, search it or edit it, and leave it out of everything you write.

The proposal file is `.datalyze/proposals/pr-<n>.json` for pull request n, or `.datalyze/proposals/branch-<branch>.json` when there is no pull request yet (a laptop run; slashes in the branch name become `-`). If it already exists on the branch (the pull request was pushed again), read it first. Items `implement` already built are done; they aren't part of what you decide.

If the change is empty, or touches nothing but `.datalyze/`, write a `no_change` proposal saying so, and stop.

**Carrying on from an earlier review.** When the prompt says Datalyze already reviewed this pull request at a commit and names the files changed since, review only those. Read the proposal on the branch first; it was this pull request's review until now. Call `change` and `reach` with `since` set to that commit. Keep every card and item for an event the new files don't reach exactly as it is: the reviewer may already have decided it. For each event they do reach, redo its card from the code as it is now and change its items where needed; a new thing a person can do in those files gets an item or a question as usual. Then the rest of this skill on that part only: `fires_at` for the events reached, `check_proposal` (it still checks every event the whole change reaches, so the cards you kept count), and the report, which covers the whole proposal, with the verdict line saying what changed since the earlier review. Set `head` and `run` to the ones in the prompt. When the prompt doesn't say so, review the whole change from the code, even when a proposal for this pull request or this branch is already in `.datalyze/proposals/`: Datalyze sends the full review exactly when the earlier one can't be trusted.

## 2. Map and check before deciding

Write nothing yet. Go end to end, as `event-check.md` says:

- **Every tracking call** the change can touch: run `scan` (each JS or TS call comes with its `within`, `component`, `trigger` and `after`), then read the code around each call.
- **What the change does for users,** in product terms: "reports can be exported from a toolbar", "coupon checks moved to the server". Skip refactors, styling, copy, tests and tooling, or say "no user-facing change" when that's the truth.
- **Every existing event, user property and identify or reset call it can reach,** by the five steps in `datalyze-method.md`. Start from the `reach` tool (with `base`): a short summary by area, then call it with `area` for one area's events at a time. Its list is the least you account for: add what else you find, never drop one of its events. `check_proposal` refuses a proposal that leaves one out. An event listed `call_removed` lost a call in this change (the file deleted, or the call taken out): say whether it's still sent from somewhere else, should be retired (a `deprecate` item), or was lost by mistake (a problem this change caused). For each event, map it: its call sites, what triggers it, its side, where each property's value comes from, its funnel, its tier, and the places the action happens that don't send it.
- **The event check on every reached event, C1 to C10, from the code.** One card each (`proposal-format.md`, `checked`), problems or not. An event `reach` lists as `uses_changed_file` (reached only through an import, its call and plan entry untouched) gets `"indirect": true` and may leave out C5, C6 and C10 (`name_accurate`, `name_clear`, `could_carry`): a change elsewhere can't make its name wrong or give it a new value to carry. The other seven still apply, since a changed helper can move when it fires or what its values hold. Assume it misfires until the code shows it doesn't. Walk `good-vs-bad.md`'s checklist for how the change affects it.
- **Every property on every path the change adds or touches** (`event-check.md`, "Only when"). A property the plan gives no `only_when` must be sent and filled on each of them; a new path without it, or one that can now send it null, is a problem the change caused. One with `only_when` must be sent wherever its condition holds: a new path inside the condition without it is a problem the change caused; one outside it needs nothing. A property you propose that's sometimes absent or null gets `only_when` from the code (`check_proposal` refuses `required: false`, or a `null` in the example, without it).

**Where each reached event fires** (`fires_at`, `event-structure.md`). Compare each reached event's `fires_at` with its call sites after the change: a page or route the change moved or renamed, a button whose visible text changed (in the code or a content file), a call moved to another element or now after an API response, a new path that sends it, a path that's gone. Correct `fires_at` in the area file for each of these, and write it where a reached event has none, with a changelog line (`ref: PR #<n>`, `change: Where it fires, corrected`). Change nothing else in the plan: Datalyze commits these `fires_at` edits with the proposal and puts back any other plan edit. A call site the change adds or moves for an item you propose still carries its `fires_at` in the item's `proposed` (`proposal-format.md`). Leave events the change can't reach alone; the audit keeps theirs.

**Linked repos.** When the workspace links other repos to the same analytics project, their plans are in `.datalyze/cache/siblings/` (read only; `index.json` lists them). Before proposing a new event, look there: an event another repo already defines is reused by name, added here as `external: true` with `owner: <owner/repo>` and only the name, so the two repos send the same event, never a second definition. A change to an event another repo owns (an entry here with `owner`) isn't yours to make: ask it as a question naming that repo. When the change removes this repo's last call to an event a linked plan still lists with `fires_at`, say the event still fires there, so it isn't lost. The `scan` and `validate` tools judge a call to an owned event on the owner's definition (drift with `owner`): a mismatch this change brings is a fix to the call, or, when the owner's definition is what should change, a question naming that repo.

**A review doesn't ask the analytics tool.** Don't call `snapshot` or `match`, or query the tool through a connection, even when keys or a connection exist: the data side of each card is `not_measured`. What the data showed is the latest audit's to say: Datalyze adds the audit's findings and data warnings for the events the change reaches to the proposal itself (`from_audit`), from the audit stored on `datalyze/audit`, and shows them beside your cards. Don't write `from_audit`, and don't repeat the audit's findings as items unless this change makes one worse.

**Caused by the change, or already there.** Split each card's problems in two:

- **Caused by this change** (it moved the call, added a path without it, made a value nullable, changed a type): these become proposal items as below, and they decide the status. A change that makes a value nullable (a new optional chain, a value now read before it loads) is caught on the code side of C8 and is a change item, even though the data can't show it yet.
- **Already there** (true on the base too): `existing` items, written in full like any item so they can be built, with `"existing": true`. They never fail the status; the reviewer picks Fix in this PR or Leave for the audit, and each carries your `recommended` (`fix` or `leave`, see `proposal-format.md`), which Approve follows when the reviewer picks nothing. To tell the two apart, run the code checks on the base's version of each call (`git show $(git merge-base <base> HEAD):<file>`).

**Could carry more:** on reached core, money, onboarding, identity and funnel events the change touches directly (not `indirect` ones), at most two C10 suggestions each, as proposal questions ("Add `coupon_applied` to `checkout_completed`?"), each with its question and the value at the call site. Skip any `decisions.yaml` already skipped.

## 3. Decide each item, in this order

No change, extend, modify, deprecate, new. Stop at the first that fits. A new event must pass the question test, have no near-duplicate in the plan, come with its pair if the action can fail, and fit the budget, with a written reason for each event past it.

- **A new thing a person can do** (an export button, a new way to share) gets an item or a visible question with your recommendation. Never a buried note.
- **A rename or deprecation** comes with its replacement event fully written in the same proposal, and a `dual_fire_until` date. A `replaced_by` pointing at an event nobody proposed can't be built.
- **Legacy problems** outside the reached events aren't yours. Leave them to the audit. Inside the reached events, they are `existing` items (step 2).
- **If the change already edits the plan correctly,** there is nothing to propose for that item. List it as checked.
- **Every datalyze/rules failure this change causes gets an item** (an event or property the code now sends that the plan doesn't have, a planned event no code sends any more, a value outside the plan's list): add it to the plan, change the plan or the call, or retire the event. Building the approved proposal is what makes that check pass, and `check_proposal` refuses a proposal that leaves one without an item.
- **What you add passes the plan's own rules, or a person decides first.** A new event or property is named as the base branch's `_conventions.yaml` says, and reuses names from `_properties.yaml` as they are. When the team's habit differs from the conventions (camelCase properties under a snake_case pattern), name it the conventions' way, or ask a question on the item that names the rule ("R007") with options the build can carry out on this branch. The rules are the base branch's, so "keep the team's naming" isn't one of them until `_conventions.yaml` changes there. `check_proposal` runs the rules on what the items add and refuses a rule error with neither.
- **On a second run,** keep the reviewer's decisions, edits, notes and answers for every item whose target and code didn't change, and keep the proposal's top-level `note` as it is. Don't propose a rejected item again unless the change altered the reason it was rejected.

## 4. Write the proposal and the report

**The proposal file** in the format in `proposal-format.md` (next to this file). Check it with `check_proposal`. If the check fails, fix the file from the error message and check again. Never discard it.

**`.datalyze/report.md`,** short, for the pull request comment. The Datalyze action posts it and doesn't commit it.

1. **Verdict.** One line: `No tracking change needed`, or what the proposal changes and asks.
2. **Changes.** Per item: the event, the kind of change, breaking or not, the question it answers.
3. **Existing events checked.** A short table of the events the change reaches: the event, then ✓ (ok), ✗ (problem), ◦ (suggestion) or – (not measured, or left out of an `indirect` card) for each of the ten checks, and one line under it for each ✗. Every event with a ✗ in full; past 20 events, count the rest ("41 more events checked, no problems: see Datalyze"). No unrelated events.
4. **Already wrong in events this change touches.** Each `existing` item: what's wrong, the evidence, your recommendation (fix it in this pull request, or leave it for the audit) and why. It doesn't block the merge.
5. **Breaking changes.** What each affects and the migration (`replaced_by`, dual-fire date).
6. **Open questions.** Each with options the person can pick in the Datalyze UI and your recommendation. Never ask them to send you something, run something, or change a setting ("send that excerpt", "raise the budget").

Then stop.
