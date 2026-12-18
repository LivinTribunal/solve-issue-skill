---
name: solve-issue
description: >
  Decide whether a GitHub issue is stale (already fixed on the base branch),
  a false positive (the claim never held), or worth pursuing, by reading the
  code on the base branch against every claim in the issue. Then explain in
  2-3 plain sentences what is going on, in 2 sentences how to fix it, and
  whether that fix is scalable and future-proof or just a good fix. The check
  is read-only. When the user then says "go", it implements the fix, opens the
  PR, runs which-review on it, pushes the review's fixes and posts its
  comment. Use when the user says "/solve-issue", "is this issue stale", "is
  this a false positive", "is this still real", or hands over an issue
  number/URL and asks whether it is worth doing.
license: MIT
---

# solve-issue

A verdict on one issue (or several, one block each), backed by code on the
base branch, and a short plain-language read on the fix. Steps 1-6 change
nothing. Step 7 runs only after the user says "go".

## Requires

The check (steps 1-6) needs only `git` and an authenticated `gh`. Step 7 hands
the new PR to `which-review` from
[pr-review-skills](https://github.com/LivinTribunal/pr-review-skills); install
that bundle next to this skill. Without it, step 7 stops after opening the PR
and says the review was not run.

## Project profile

Read `.claude/pr-review.md` first, the repo profile written by
`pr-review-setup` from pr-review-skills. This skill uses:

| Section | For | Default when absent |
|---|---|---|
| Repo | base branch, issue repo, instruction files | the repo's default branch and its own issues |
| Architecture | exemplars for the fix, legacy areas (step 3 "not worth it") | read `AGENTS.md`/`CONTRIBUTING.md` |
| Contracts | the consumers the scalability checklist must name | trace callers with `git grep` |
| Risk | the "too big" warning in step 4 | none |
| Issues | the gate in step 7 (priority labels, who may start work) | no gate |
| PR workflow | branch name, commit style, PR body | the repo's own style |
| Skill notes → solve-issue | where sibling code lives, retired areas | none |

No profile: say so in one line, suggest `pr-review-setup`, infer what you can
from `AGENTS.md`/`CLAUDE.md`/`CONTRIBUTING.md`, and carry on.

## 0. Where to work

The check never touches the user's checkout and never boots the app. It reads
the base branch through `git show` and `git grep` on `origin/<base>`, so it can
run from any clean or dirty checkout.

Step 7 works in a new git worktree under the profile's worktree root, created
only after the user says "go".

## 1. Read the issue

```bash
gh issue view <n> --repo <owner>/<repo> \
  --json title,body,labels,state,createdAt,comments
```

Pull out: every concrete claim, every `file:line` it cites, the commit or date
it was observed on, and any PR or issue it links. Split the issue into its
separate claims. A verdict covers each claim, not just the headline.

## 2. Check the base branch without touching the checkout

```bash
git fetch -q origin <base>
git log --oneline <issue-base-sha-or---since=date>..origin/<base> -- <cited files>
git show origin/<base>:<path> | sed -n '<a>,<b>p'
git grep -n '<symbol>' origin/<base> -- <dirs>
```

- Line numbers drift. Find the cited code by symbol and quote the current line
  numbers.
- If the cited code was moved or renamed, follow it before calling it fixed.
- For each claim, look for whatever would make it untrue: a broader
  exception handler, a failure hook, a sweeper or scheduled job, a caller that
  guards it. A claim only survives once you have checked those.

Then look for fixes in flight:

```bash
gh pr list --repo <owner>/<repo> --state all --search "<n>" \
  --json number,title,state
```

Read any matching PR body. "Closes #n" means a fix is in flight; a PR that
names the issue as out of scope means it is not.

Then look for the same root cause elsewhere:

- **Same bug elsewhere.** Search sibling code for the same pattern (the
  profile's solve-issue notes say where siblings live): the other adapters,
  the other workers, every place that sets a status from "did it throw". The
  result decides whether the fix belongs in shared code.
- **Related issues.** `gh issue list --state all --search "<keywords>"` for
  open and closed issues with the same root cause. One fix may close several,
  and a closed one may say why it was dropped.

Static evidence is the default. Do not run tests for the check. If a claim
cannot be settled by reading, say so and name the test or command that would
settle it.

## 3. Root cause and verdict

No verdict without a root cause. Write it in one sentence with its
`file:line`, and say whether you agree with the reporter's own root cause. If
you can only describe the symptom, the verdict is "can't tell from the code".

Then weigh the impact: who hits it, how often, customer or internal, whether
data is lost or only shown wrong. Say whether the priority label still fits,
but never change it.

Pick one verdict for the issue and one for each claim:

- **Stale**: fixed on the base branch. Name the commit or PR and the
  `file:line` that now does the right thing.
- **False positive**: the claim never held. Name the code that already
  prevents it (and say if the reporter's repro hit something else).
- **Worth pursuing**: still true, and the impact justifies the fix. Note any
  open PR that removes the trigger but not the bug.
- **Real but not worth it**: true, but the impact is low, or the code is on
  its way out (a legacy area in the profile, a feature being replaced). Say
  what would make it worth doing.
- **Can't tell from the code**: the claim depends on runtime behaviour. Name
  the test or local check that would settle it.
- **Partly**: some claims hold and some don't. Say which.

## 4. Shape the fix (worth pursuing only)

The fix mirrors the nearest existing pattern (the profile's exemplars) and is
the smallest change that fully solves the problem. If the `grain` skill is
installed, load it.

- **Approaches.** Only when there is a real choice, list 2-3 with the
  recommended one first and one line on why each other one loses. A one-line
  bug gets no options.
- **Edge cases.** Runs twice, fails halfway, is retried, runs at the same time
  as another, partly succeeds. Decide each in one line.
- **Rows already broken.** Say whether existing bad data needs cleaning up
  (rows stuck in a state, wrong values already saved). A fix that only
  prevents new cases says so.
- **Out of scope.** One line on what this fix deliberately leaves alone.
- **Too big.** If the fix touches more than about 5 files, crosses layers or
  hits a row of the profile's Risk table, say so and offer to split it.

Then answer the scalability checklist. The verdict comes from these answers:

1. Does the fix sit where the bug comes from, or does it guard only the caller
   we saw?
2. Does it cover every consumer: each integration, each parallel surface and
   each consumer the profile's Contracts list names for this kind of change?
3. Does it add cost per request, row or run at scale?
4. Does it also catch related failures nobody reported, or only this one?
5. Which test stops this from coming back?

All five good is "Yes". Correct but narrow (one caller, one integration) is
"Just a good fix". A guard on the symptom, or a cost that grows with load, is
"No", and you say what the right fix would need.

## 5. Ask when something is unclear

Collect open questions while checking. Never ask what the code can answer.

Ask when it is a product decision (for example, whether a partly failed run is
`completed` or `failed`), when two approaches have a real trade-off, when the
issue can be read two ways, or when the verdict depends on runtime behaviour.

Ask one question at a time, multiple choice with the recommendation first. If
the answer changes the verdict, ask before writing the answer. Otherwise list
it under "Open question" at the end.

## 6. Write the answer

Write plainly: verdict on the first line, the one thing waiting on the user on
the last, no preamble, no restating the question, concrete `file:line`, short
sentences, no hype words. If pr-review-skills is installed, its
`pr-check/WRITING.md` has the full rules. Output exactly this shape:

```
**Verdict: <stale | false positive | worth pursuing | real but not worth it |
can't tell from the code | partly>.** <one sentence why; also name any new
bug found>
- <claim>: <holds / fixed / never true>, `file:line`
- ... (at most 5; group the rest in one line)

**Also found:** <optional: a bug the issue didn't claim, `file:line`, with its
caveat next to it>

**Root cause:** <one sentence, `file:line`; agree or not with the reporter's>

**What's going on:** <2-3 sentences, plain words, user-visible effect first>

**The fix:** <2 sentences: what changes and where, naming the pattern it
mirrors>
<Options, only when there is a real choice: one line each, recommended first>

**Scalable and future-proof?** <Yes / Just a good fix / No>, <1-2 sentences
drawn from the checklist answers>

**Open question:** <optional, only if it blocks "go"; otherwise state the
default you will use>

Separately: <optional, one line: process notes>

<last line: the one thing waiting on the user. Worth pursuing: "Say go to
<what go does>." Stale / false positive / not worth it: the close offer.>
```

Edge cases, existing-row cleanup, out of scope and size warnings go in as one
short line each under the fix, and only when they say something.

Be honest in the scalability section. A narrow fix that is correct is "just a
good fix". Don't inflate it into a framework, and don't suggest a broader
rewrite unless the code actually needs one.

For stale, false positive and real but not worth it, skip the fix and
scalability sections. Say instead whether the issue can be closed, and with
what comment. For can't tell from the code, say what check would settle it and
offer to run it.

Do not comment on or close the issue yourself. Offer to, and wait for a yes.
Then stop and wait for the user.

## 7. After "go"

The user may reply with comments on the fix or questions before saying "go".

- If the reply only has questions, answer them and wait. Questions are not a
  go.
- If the reply has comments together with "go", fold the comments into the
  fix. If they change the design, restate the fix in two sentences, then go
  on.
- On a stale, false-positive or not-worth-it verdict, "go" means post the
  closing comment you offered and close the issue. Nothing else.

On a "worth pursuing" verdict:

1. **Gate.** Apply the profile's Issues rules (for example: the issue must
   carry a priority label; if it doesn't, stop and say who sets it). Assign
   yourself (`gh issue edit <n> --add-assignee @me`) if the team does that.
2. **Checkout.** `git fetch origin <base>`, then
   `git worktree add -b <branch> <worktree root>/i<n> origin/<base>`, with the
   branch named per the profile, and run the profile's Worktree setup.
3. **Implement.** One test per claim the verdict kept, on the real code path.
   The edge-case decisions, existing-row cleanup and out-of-scope line from
   step 4 are part of the work. If the `architect` skill is installed, route
   the implementation through it. Tests run locally only if the profile's
   Local tests says `run`; lint, format and typecheck always.
4. **Commit and PR.** Commits and PR body follow the profile's PR workflow;
   the body opens with the problem in plain words, then the fix, and carries
   `Closes #<n>` and whatever the profile requires. Open it non-draft.
5. **Review.** If pr-review-skills is installed, invoke `which-review <PR>`,
   with the instruction to push the fixes it proves and post its comment.
   Forward its phase-agent notices as that skill's step 4b says.
6. **Clean up.** Remove the worktree once the review is done with the PR (or
   right after opening it, when no review runs).
7. **Report** in one line each: PR URL, the review used, fix commits pushed,
   CI state, comment URL, and whether the ready label was added. Do not
   approve or merge.
