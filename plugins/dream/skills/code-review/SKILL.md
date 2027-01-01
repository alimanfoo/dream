---
name: code-review
description:
  Reviews changed code through different review lenses. Use only when explicitly
  invoked.
argument-hint: "[target] [number of subagents]"
---

# dream:code-review

Review changed code through different review lenses.

## Arguments

Read the arguments the user gives. `target` names what to review: a git range,
or a path. Without it, follow [Review base](../../branch-bases.md#review-base)
and review `origin/<base>...HEAD`. `number of subagents` says how many to
launch, each with its own lens. Without it, launch three.

## Read the diff

Read the diff and the source files you need for context. This read picks the
lenses, and it gives you the context to verify what they return.

## Launch the lenses

Pick one review lens for each subagent, in this order:

1. The repository's guide to reviewing pull requests, if it has one. The
   repository's agent instructions or developer documentation usually say where
   it is.
2. Correctness bugs.
3. Others that fit the diff's scale and nature. Each is one narrow question
   chosen for what the diff actually does, not a generic "review this." For
   example: concurrent code invites a races-and-ordering lens, a parser invites
   a malformed-input lens, a refactor invites a reuse-and-duplication lens, and
   new prose invites a lens on what its reader needs.

Prepare one subagent per lens. Give every subagent the target, as a git range
like `origin/<base>...HEAD` or an absolute path, and the one lens it applies.
The subagent that applies the guide also needs the guide's absolute path and the
original issue or request. Tell it to work through every question.

The lenses inherit the session's model and effort.

Under Claude Code:

- Use the `dream:code-review-lens` subagent.

Under Codex:

- Use a plain subagent.
- Give it the absolute path of
  [the lens instructions](../../agents/code-review-lens.md) and tell it to
  follow them, skipping the file's YAML frontmatter, which configures the agent
  under Claude Code.

Launch every prepared subagent at the same time so they run in parallel.

## Wait for the lenses

Read and follow the [subagent waiting protocol](../../subagent-waiting.md) for
the launched lenses.

## Combine and verify

Combine their findings into one list, word for word, and drop duplicates.

Read the code each finding cites. Keep only the findings you can confirm.

## Rank and output

Output the verified findings as a numbered list, most important first. If you
have nothing to report, say so.
