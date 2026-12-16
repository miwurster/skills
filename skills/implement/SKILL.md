---
name: implement
description: "Implement one ticket, or the work this session decided, and land it through a PR."
disable-model-invocation: true
---

The arguments name a **source**: a ticket reference, such as `#14` or `PSD-123`, or else **this**: the work the arguments name, as this session decided it.
The arguments may also name a **repo**, such as `in web-app`; the repo is that one, found the way the session's home repo lists its repos, and otherwise the repo of the working directory.
The ticket reference, the tracker doc, the worktree and every check belong to the repo.

For a ticket, claim it per the repo's tracker doc, then read its parent spec if it has one.
`<default>` is the repo's default branch, the one `git ls-remote --symref origin HEAD` names when run in the repo, and `<branch>` is the branch the work lands on.
Fetch the repo's origin and add a worktree beside the repo, at an absolute path, on a new `<branch>` from `origin/<default>` named after the ticket number, if any, and a short slug.
Brief every subagent with the absolute paths of the repo and of the worktree, commit and push all work there, and take `origin/<default>` as the review's fixed point.
Push `<branch>` from its worktree with `git push origin HEAD:<branch>`: a branch started from `origin/<default>` tracks it, so a bare `git push` aims at the default branch.
Keep the branch linear: to catch up with the default branch, run `git fetch origin`, rebase onto `origin/<default>`, and push with `git push --force-with-lease origin HEAD:<branch>`.
A rebase conflict that needs a decision: run `git rebase --abort` and hand it back.
Catch up this way before the review, before opening the PR, and whenever a push is rejected or the PR falls behind the default branch.

Build with the `tdd` skill at the seams the spec's Testing Decisions assign, and change existing tests only as they say.
Without a spec, read the tests that cover the code you touch and pick the seam yourself: the interface of the deepest module that owns the behavior.
For a bug, first reproduce it end to end as a user hits it, then write a test at that seam that goes red on it, then change the code.
Every new or changed test passes the Authoring gate of the `test-audit` skill, and every comment the Categories of the `no-comments` skill.

A subagent runs only the checks its change affects.
Once the work builds green and is committed and pushed, run the `code-review` skill since the fixed point, and act on each finding its report shows in full by its Status:

- Fix every `confirmed` finding a person need not decide, wherever it sits, a caller outside the ticket's scope included.
- Leave for a person every `confirmed` finding that needs a decision and every `unresolved` blocker, with the verifier's Basis.

A person decides only product behavior the ticket leaves open, a trade-off between two documented rules, or a departure from the ticket's wording or this session's decision.
Decide every other judgment call the ticket, spec or session leaves open, and keep going.
Record each with what you chose and why, together with the review's tally, such as `12 findings, 5 confirmed, 4 fixed, 2 need your decision`, and every finding left for a person in full: as a comment on the parent spec, else on the ticket, and for `this` in your final report in the chat.
Once the review fixes are pushed, catch up with the default branch, run every verification check the repo names yourself, once, and push; then open the PR for the branch, marked as closing the ticket on merge if there is one, then remove the worktree and its local branch; the session's home repo says how a PR is opened and written.

Done when every verification check the repo names passes on the pushed work, the review fixes are committed and pushed, the PR is open with a body that matches its final diff, no worktree or local branch of this run is left, and a ticket has every acceptance criterion holding and ticked and reads as awaiting human review.
