---
name: implement
description: "Implement one ticket, or the work this session decided, and land it on the checked-out branch or through a PR."
disable-model-invocation: true
---

The arguments name a **source** and a **landing**.
The source is a ticket reference, such as `#14` or `PSD-123`, or else **this**: the work the arguments name, as this session decided it.
The landing is `pr` or `here`; a ticket defaults to `pr`, and `this` defaults to `here`.

For a ticket, claim it and mark it started per the repo's tracker doc, then read its parent spec if it has one.
For `here`, note HEAD as the review's fixed point, and commit and push all work to the checked-out branch.
For `pr`, fetch origin and add a worktree beside the repo, at an absolute path, on a new branch from origin/main named after the ticket number, if any, and a short slug; brief every subagent with that path, commit and push all work there, and take its merge-base with origin/main as the review's fixed point.

Build with the `tdd` skill at the seams the spec's Testing Decisions assign, and change existing tests only as they say.
Without a spec, read the tests that cover the code you touch and pick the seam yourself: the interface of the deepest module that owns the behavior.
For a bug, first write a test at that seam that goes red on the bug, then change the code.
Every new or changed test passes the Authoring gate of the `test-audit` skill, and every comment the Categories of the `no-comments` skill.

Once the work builds green, run the `code-review` skill since the fixed point.
Fix everything it finds that a person need not decide; a person decides only product behavior the ticket leaves open, a trade-off between two documented rules, or a departure from the ticket's wording or this session's decision.
Decide every judgement call the ticket, spec or session leaves open and keep going.
Record each with what you chose and why, together with every review finding left for a person: as a comment on the parent spec, else on the ticket, and for `this` in your final report in the chat.
For `pr`, after the review fixes are pushed, open the PR for the branch, marked as closing the ticket on merge, then remove the worktree and its local branch; the session's home repo says how a PR is opened and written.

Done when every verification check the repo names passes on the pushed work, the review fixes are committed and pushed, and a ticket has every acceptance criterion holding and ticked and reads as awaiting human review.
For `pr`, done also needs the PR open with a body that matches its final diff.
