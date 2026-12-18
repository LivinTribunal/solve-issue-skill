# solve-issue

A Claude Code skill that tells you whether a GitHub issue is still worth
fixing, before anyone spends a day on it.

Issue trackers fill up with reports that were true once. Some were fixed by a
later change nobody linked back. Some were never true: the reporter's repro
hit something else. Some are real, but the obvious fix only patches the one
caller that was seen. Reading the code to tell these apart takes an hour per
issue. This skill does that reading, against the code on your base branch, and
gives you a short verdict you can act on.

## What it does

1. **Reads the issue** and splits it into separate claims. A verdict covers
   each claim, not just the headline.
2. **Checks each claim against the base branch**, without touching your
   checkout (`git show` and `git grep` on `origin/<base>`). Line numbers in old
   issues drift, so it finds the code by symbol and follows renames. Before it
   accepts a claim, it looks for what would make it untrue: a broader error
   handler, a retry, a scheduled cleanup, a caller that guards it, a later
   commit to the cited files. It also looks for open PRs that already fix it,
   the same bug in sibling code, and related issues, open or closed.
3. **Names the root cause** in one sentence with `file:line`, and says whether
   it agrees with the reporter's. No root cause, no verdict.
4. **Gives a verdict**: **stale** (already fixed, by which commit),
   **false positive** (never true, and what prevents it), **worth pursuing**,
   **real but not worth it** (and what would make it worth it),
   **can't tell from the code** (and what check would settle it), or
   **partly**.
5. **Shapes the smallest fix** for an issue worth pursuing, following the
   repo's existing patterns, with its edge cases decided (runs twice, fails
   halfway, runs concurrently), and answers five questions about it:
   - Does it fix where the bug comes from, or only the caller we saw?
   - Does it cover every consumer of this kind of change?
   - Does it add cost per request, row or run at scale?
   - Does it also catch related failures nobody reported?
   - Which test stops it from coming back?

   The answers decide whether the fix is **future-proof**, **just a good fix**
   (correct but narrow), or **no** (a guard on the symptom).
6. **Stops and waits.** Nothing changes until you say "go".
7. **On "go"**: for a stale or false-positive issue, posts the closing comment
   it offered and closes the issue. For one worth fixing, it creates a git
   worktree, writes the fix with one test per claim, opens the PR, and hands
   it to `which-review` from
   [pr-review-skills](https://github.com/LivinTribunal/pr-review-skills),
   which reviews it with proof, pushes any fixes and posts the comment.

## How it fits with pr-review-skills

```
.claude/pr-review.md  ◄── written by pr-review-setup (pr-review-skills)
        │
        ▼
  solve-issue ──"go"──► fix + PR ──► which-review ──► review-proof / pr-check / e2e
  (this repo)                          (pr-review-skills)
```

The check itself (steps 1-6) needs nothing but `git` and `gh`. The repo
profile, `.claude/pr-review.md`, makes it sharper: where sibling code lives,
which consumers a change of each kind has, which areas are being retired, how
branches and PRs are named, and which issues may be worked on. That profile is
written by `pr-review-setup` from the pr-review-skills bundle, and this skill
reads its `### solve-issue` notes for repo-specific rules.

## Install

```bash
git clone https://github.com/LivinTribunal/pr-review-skills.git
git clone https://github.com/LivinTribunal/solve-issue-skill.git
cp -r pr-review-skills/skills/* ~/.claude/skills/
mkdir -p ~/.claude/skills/solve-issue
cp solve-issue-skill/SKILL.md solve-issue-skill/LICENSE ~/.claude/skills/solve-issue/
```

Then, in your repo, run `/pr-review-setup` once to write the profile.

You can install only this skill. The check works without the bundle; on "go"
it opens the PR and says the review was not run.

## Example

Issue #87 in a web shop's repo says: "Orders paid with a gift card show as
*pending* forever."

```
> /solve-issue 87
```

```
Verdict: worth pursuing. The gift-card path never moves the order out of pending.
- "stays pending forever": holds, payments/giftcard.py:142

Root cause: capture_giftcard() marks the payment captured but never calls
order.mark_paid(), which the card path does at payments/card.py:98. Agrees with
the reporter.

What's going on: a customer who pays with a gift card is charged, but the order
never leaves "pending", so it is never shipped and support has to release it by
hand.

The fix: move mark_paid() into the shared capture step that every payment
method goes through, mirroring how card payments already do it.
Rows already broken: orders paid by gift card and still pending need a one-off
update; the fix only prevents new ones.

Scalable and future-proof? Yes: one shared step covers every payment method,
including the next one, and a test per method keeps it fixed.

Say go to fix it in a new branch, open the PR and run which-review on it.
```

```
> go
```

It creates a worktree on a new branch, writes the fix and a test for each
payment method, opens the PR with `Closes #87`, and runs `which-review`, which
picks the full `pr-check` because `payments/` is a risky path in the profile.

A different issue might come back as:

```
Verdict: stale. Fixed on main by 4e1c2a9 (PR #301).
- "export times out over 10k rows": fixed, exports/csv.py:58 now streams rows
Close it with: "Fixed by #301, which streams the export instead of building it
in memory. Reopen if you still see a timeout on main."
```

## License

MIT
