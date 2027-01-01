---
name: precedent-review
description:
  Reviews changed code against the precedent set by the user's own past review
  comments. Use only when explicitly invoked.
argument-hint: "[target]"
---

# dream:precedent-review

Review changed code against the precedent set by the user's own past review
comments on this repository. Their comments prime the review. The review itself
stands on its own.

## Arguments

Read the argument the user gives. It names what to review: a git range, or a
path. Without one, follow [Review base](../../branch-bases.md#review-base) and
review `origin/<base>...HEAD`.

## Read the diff

Read the diff and the source files you need for context. This read gives you the
context to verify what the review returns.

## Find the pull request to leave out

Read the pull request for the current branch
(`gh pr view --json number --jq .number`). Pass its number to the subagent, so
the review isn't primed by the user's comments on the very diff it is reviewing.
When the branch has no pull request, say there is none to leave out.

## Launch the review

Prepare one subagent. Brief it with the target, as a git range like
`origin/<base>...HEAD` or an absolute path, along with the pull request to leave
out.

Pin no model and no effort. The subagent inherits the session's, and this review
wants a reader as strong as the session running it.

Under Claude Code:

- Use the `dream:precedent-reviewer` subagent.

Under Codex:

- Use a plain subagent.
- Give it the absolute path of
  [the review instructions](../../agents/precedent-reviewer.md) and tell it to
  follow them, skipping the file's YAML frontmatter, which configures the agent
  under Claude Code.

Launch the prepared subagent.

## Wait for the review

Read and follow the [subagent waiting protocol](../../subagent-waiting.md) for
the launched subagent.

## Verify

The report opens with the precedent the review drew on. That is context for
weighing the findings, not a finding itself.

Read the code each finding cites. If you can't confirm a finding, keep it in the
list and mark it as rejected, saying what you found.

## Rank and output

Output the findings as a numbered list. Put the confirmed ones first, most
important first, then the rejected ones, each with the reason. If you have
nothing to report, say so.
