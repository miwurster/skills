---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along four axes: Standards (does the code follow this repo's documented coding standards?), Spec (does the code match what the originating issue/spec asked for?), Correctness (does it behave right?), and Security (does it open an attack path?). Runs every axis in a parallel sub-agent, sends an adversarial critic after what they missed, has an adversarial verifier try to refute every finding, and reports the axes side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Four-axis review of the changes since a fixed point, uncommitted work included:

- **Standards**: does the code conform to this repo's documented coding standards?
- **Spec**: does the code faithfully implement the originating issue / spec?
- **Correctness**: does the changed code behave right, at its edges and under load?
- **Security**: does the change introduce or widen an exploitable vulnerability?

Each axis runs as a **parallel sub-agent** with a fresh context window, so the axes don't pollute each other.
An **adversarial** **critic** then hunts what every axis missed, an **adversarial** **verifier** tries to refute each finding, and this skill aggregates the verified findings.
The review is a report: it fixes nothing, and it runs to the end without asking, so a caller can act on the findings.

## Process

### 1. Pin the fixed point

The fixed point is whatever the caller said (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.); with none given, use `git merge-base main HEAD`.

The diff is two commands: `git diff --merge-base <fixed-point>` for commits, staged and unstaged changes, and `git ls-files --others --exclude-standard` for the untracked files, each read in full.
Also note the list of commits via `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty: at least one of the two commands prints something.
A bad ref or empty diff ends the review here, reported as such, not inside four parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the issue-tracker doc the repo's `AGENTS.md` or `CLAUDE.md` points at.
2. A path the caller passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.

With none found, the **Spec** sub-agent is skipped and the report says "no spec available".

### 3. Spawn the sub-agents in parallel

Each axis is a file in this skill's base directory: [standards.md](standards.md), [spec.md](spec.md), [correctness.md](correctness.md), [security.md](security.md).
Issue all sub-agent calls together, in the foreground.
Each prompt carries:

- The absolute path of its axis file, with the instruction to read it and apply it as the complete brief.
- Both diff commands and the commit list.
- For **Standards**, the absolute path of the `no-comments` skill's `SKILL.md`, and for **Correctness** that of the `test-audit` skill: each sits in a sibling folder of this skill's base directory.
- For **Spec**, the path or fetched contents of the spec.

Every axis reports in the format of [findings.md](findings.md); the axis file says so, and the prompt does not restate it.

### 4. Criticize and verify

An axis checks its findings against its own reading of the code, so it can confirm its own error, and it looks only where its brief points.
Once every axis has reported, issue these sub-agents together, each with a fresh context, in the foreground:

- One **critic**, also when the axes found nothing, whose prompt carries:
  - The absolute path of [critic.md](critic.md), with the instruction to read it and apply it as the complete brief.
  - Both diff commands and the commit list.
  - For **Spec**, the spec as step 3 passed it.
  - The absolute paths of the `no-comments` and `test-audit` skills, as in step 3.
  - The Claim of every axis finding, and nothing else of the axis reports, framed as known: find what is missing from this list.
- One **verifier** for every axis that reported findings.

Once the critic reports findings, spawn one more verifier for them.
That is the last agent: the critic runs once, and its findings get no critic of their own.

Every verifier prompt carries:

- The absolute path of [verify.md](verify.md), with the instruction to read it and apply it as the complete brief.
- The fixed point.
- The absolute path of each skill a finding's Rule cites, as in step 3.
- Each finding's Claim, Evidence kind, Evidence and Rule, and no other field.
- For **Spec** findings, the spec as step 3 passed it.

Severity, Direction, the commit list and the rest of the report stay out of the prompt, so the verifier judges the code rather than the stated intent and rates the severity fresh.

The step is done when every finding, the critic's included, carries a Status.

### 5. Aggregate

Present the verified reports under `## Standards`, `## Spec`, `## Correctness` and `## Security`, with each critic finding in the axis the critic assigned it, marked "found by critic".
Within each axis, show in full, with Status and Basis, every finding a person needs, ordered by the verifier's severity where it set one, else the reporter's:

- every `confirmed` finding;
- every `unresolved` finding whose severity, the verifier's where it set one, is `blocker`.

Every other finding, `refuted` or `unresolved` below `blocker`, appears only in its axis's counts.
Keep each axis's findings in its own section, because the axes are deliberately separate (see _Why separate axes_).

Before reporting, run `git -C <repo> worktree prune` and remove any worktree under the temp directory that this review created.

End with a one-line summary that counts, per axis, the findings, the `confirmed` ones and the `unresolved` blockers, such as `Correctness: 12 findings, 5 confirmed, 1 unresolved blocker`.
The summary stays within each axis and names no worst finding: a ranking across axes is the reranking the separation exists to prevent.

## Why separate axes

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks on an empty list → **Spec pass, Correctness fail.**
- Code that is correct for every honest caller but trusts a hostile one → **Correctness pass, Security fail.**

Reporting them separately stops one axis from masking another.
Each axis file names what belongs to its neighbors, so a finding lands on one axis only.
