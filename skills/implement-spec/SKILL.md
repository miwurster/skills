---
name: implement-spec
description: "Implement a spec and its tickets on one integration branch, landed as one PR."
disable-model-invocation: true
---

You are given a spec whose tickets describe how to implement it.
The arguments may also name a **repo**, such as `in web-app`; the repo is that one, found the way the session's home repo lists its repos, and otherwise the repo of the working directory.
The spec and ticket references, the tracker doc, every worktree and every check belong to the repo.
The goal is the entire spec implemented on a single **integration branch**, landed as one PR that closes the spec and every ticket.
The tickets form a **task graph** of blocking relationships, so a **frontier** of tickets is always ready to grab.

Delegate all hands-on work, debugging included, to subagents, each started with a fresh context window and briefed with the absolute paths of the repo and of the worktree it works in.
Keep communication to and from subagents sparse: pass **context pointers** to the spec, tickets and commits in place of their content.
Run **implementer subagents** in the background, for maximum concurrency.
Hold every brief and every review fix to this: every new or changed test passes the Authoring gate of the `test-audit` skill, and every comment the Categories of the `no-comments` skill.

`<default>` is the repo's default branch, the one `git ls-remote --symref origin HEAD` names when run in the repo, and `<branch>` is the integration branch.
Push `<branch>` from its worktree with `git push origin HEAD:<branch>`: a branch started from `origin/<default>` tracks it, so a bare `git push` aims at the default branch.
Keep the branch linear: to catch up with the default branch, run `git fetch origin`, rebase onto `origin/<default>`, and push with `git push --force-with-lease origin HEAD:<branch>`.
A rebase conflict that needs a decision: run `git rebase --abort` and hand it back.
Catch up this way where the steps say, and whenever a push of the integration branch is rejected or its PR falls behind the default branch.

## Steps

1. Claim the spec per the repo's tracker doc, then read it and its tickets and map the task graph.
2. Fetch the repo's origin and create the integration branch from `origin/<default>` in a worktree beside the repo, at an absolute path.
   Only the integration branch reaches origin.
3. Start an implementer subagent for each frontier ticket, in its own worktree beside the repo on a local branch `ticket-<N>`, briefed to:
   - confirm its worktree is based on the integration branch, and reset onto it if not;
   - claim its ticket per the repo's tracker doc;
   - build with the `tdd` skill at the seams the spec's Testing Decisions assign, and change existing tests only as they say;
   - run only the checks its change affects;
   - tick the ticket's checkboxes once their criteria hold;
   - comment every decision it had to invent on the spec, each with what it chose and why;
   - commit to `ticket-<N>` and rebase it onto the integration branch tip before reporting done.
4. Once an implementer completes, land its ticket yourself: landing coordinates the integration branch, so it is no hands-on work to delegate.
   In the integration branch's worktree, fast-forward it to the implementer's local `ticket-<N>` branch, which every worktree of the repo shares, with `git merge --ff-only`, and push it.
   When the fast-forward fails because another ticket landed meanwhile, rebase `ticket-<N>` onto the new tip in that ticket's worktree and fast-forward again; hand a rebase that conflicts to a subagent in that worktree.
   The integration branch's history stays linear, so the PR lands with Rebase and merge.
5. When a landed ticket widens the frontier, start implementers for the newly ready tickets.
6. Once every ticket has landed, catch up the integration branch with the default branch, run every verification check the repo names on it, then run the `code-review` skill since `origin/<default>`.
7. Act on each finding the review's report shows in full by its Status:
   - In one implementer subagent working in the integration branch's worktree, fix and push every `confirmed` finding a person need not decide, wherever it sits, a caller outside a ticket's scope included.
   - Leave for a person every `confirmed` finding that needs a decision and every `unresolved` blocker, with the verifier's Basis.

   A person decides only product behavior a ticket leaves open, a trade-off between two documented rules, or a departure from a ticket's wording.
   Comment on the spec the review's tally, such as `12 findings, 5 confirmed, 4 fixed, 2 need your decision`, and every finding left for a person in full.
8. Catch up with the default branch again, then open the PR for the integration branch, marked as closing the spec and every ticket on merge; the session's home repo says how a PR is opened and written.
9. Remove every worktree with its local branch, the integration branch's included.

Done when every ticket's acceptance criteria hold and are ticked, every verification check passes on the integration branch as last pushed, the PR is open with a body that matches its final diff, every ticket reads as awaiting human review, and no worktree or local branch of this run remains.
