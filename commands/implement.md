---
description: Implement a GitHub issue with the developer agent, then review and fix it with the reviewer agent (up to 2 fix rounds).
argument-hint: <issue-number> [owner/repo]
---

Implement GitHub issue `$ARGUMENTS` using the plugin's agents. Follow these steps in order.

## 1. Read the issue

Use the `read-github-issue` skill with `$ARGUMENTS` to fetch the issue. If the issue can't be read, or the number is missing, stop and tell the user why.

Keep the full report (summary, details, acceptance criteria, discussion) as the **issue brief**. Subagents start without this conversation's context, so every agent prompt below must include the whole brief.

## 2. Create a branch

Do this in the target repository before any code changes:

1. Run `git status --porcelain`. If there are uncommitted changes, stop and tell the user: they would be carried onto the new branch and mixed into the review.
2. Find the default branch: `git symbolic-ref --short refs/remotes/origin/HEAD` (strip the `origin/` prefix), falling back to `main`.
3. Name the branch `issue-<number>-<slug>`, where `<slug>` is the issue title in lowercase kebab-case, ASCII only, at most ~40 characters.
4. If a branch with that name already exists, stop and ask the user whether to reuse it or pick another name.
5. Create and switch to it from the default branch: `git switch -c <branch> <default-branch>`.

## 3. Implement

Run the `tomi0-ai-plugin:developer` agent. In its prompt include:

- The issue brief.
- The task: implement what the issue asks (a feature, a bug fix or anything else), verify it works, and report what was changed with `file:line` references.
- That it must work on the current branch, without switching branches, committing or pushing.

## 4. Review

Run the `tomi0-ai-plugin:reviewer` agent. In its prompt include:

- The issue brief, so it can judge the change against what was asked.
- That the changes to review are the uncommitted changes in the working tree.
- The developer's report from the latest run.

Read the reviewer's verdict:

- **Looks correct** or **Correct with minor issues** (only `nit` findings): the change passes. Go to step 6.
- **Has problems**, or any `bug` or `risk` finding: the change fails. Go to step 5.

## 5. Fix and review again (at most 2 rounds)

Run the `tomi0-ai-plugin:developer` agent again. In its prompt include the issue brief, the reviewer's full findings and the task: fix every `bug` and `risk` finding, verify the fixes, and report what changed. If it disagrees with a finding, it should say why instead of changing the code.

Then run step 4 again.

Do at most **2** fix rounds. If the reviewer still finds problems after the second round, stop and go to step 6 anyway.

## 6. Report

Tell the user:

- The issue: `owner/repo#number: title`.
- The branch the changes are on.
- The outcome: **passed review** (and after how many fix rounds) or **still has problems after 2 fix rounds**.
- What was changed, with `file:line` references.
- The reviewer's final verdict and why. If it failed, list the remaining findings so the user can decide what to do.
- Any remaining `nit` findings or open questions from the issue.

Don't commit, push or open a pull request. Leave the changes uncommitted on the new branch for the user.
