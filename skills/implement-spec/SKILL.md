---
name: implement-spec
description: "Implement a spec and its tickets on one integration branch, landed as one PR."
disable-model-invocation: true
---

You are given a spec whose tickets describe how to implement it.
The goal is the entire spec implemented on a single **integration branch**, landed as one PR that closes the spec and every ticket.
The tickets form a **task graph** of blocking relationships, so a **frontier** of tickets is always ready to grab.

Start every subagent with a fresh context window.
Keep communication to and from subagents sparse: pass **context pointers** to the spec, tickets and commits in place of their content.
Run **implementer subagents** in the background, for maximum concurrency.
Hold every brief and every review fix to this: every new or changed test passes the Authoring gate of the `test-audit` skill, and every comment the Categories of the `no-comments` skill.

## Steps

1. Read the spec and its tickets per the repo's tracker doc, and map the task graph.
2. Fetch origin and create the integration branch from origin/main in a worktree beside the repo, at an absolute path.
   Only the integration branch reaches origin.
3. Start a fresh implementer subagent for each frontier ticket, in its own worktree on a local branch `ticket-<N>`, briefed to:
   - confirm its worktree is based on the integration branch, and reset onto it if not;
   - claim its ticket and mark it started per the repo's tracker doc;
   - build with the `tdd` skill at the seams the spec's Testing Decisions assign, and change existing tests only as they say;
   - run only the checks its change affects;
   - tick the ticket's checkboxes once their criteria hold;
   - comment every decision it had to invent on the spec, each with what it chose and why;
   - commit to `ticket-<N>` and merge the integration branch tip into it before reporting done.
4. Once an implementer completes, a **merger subagent** merges its local `ticket-<N>` branch, which every worktree of the repo shares, into the integration branch and pushes it.
5. When a merge widens the frontier, start implementers for the newly ready tickets.
6. Once every ticket is merged, run every verification check the repo names on the integration branch, then the `code-review` skill since its merge-base with origin/main.
7. In one fresh implementer subagent, fix and push everything the review finds that a person need not decide; a person decides only product behavior a ticket leaves open, a trade-off between two documented rules, or a departure from a ticket's wording.
   Comment each finding left for a person on the spec.
8. After the review fixes are pushed, open the PR for the integration branch, marked as closing the spec and every ticket on merge; the session's home repo says how a PR is opened and written.
9. Remove every worktree with its local branch, the integration branch's included.

Done when every ticket's acceptance criteria hold and are ticked, every verification check passes on the integration branch after the review fixes, the PR is open with a body that matches its final diff, every ticket reads as awaiting human review, and no worktree or local branch of this run remains.
