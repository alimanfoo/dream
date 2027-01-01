---
name: coherence-review
description:
  Reviews changed code for coherence and maintainability. Use only when
  explicitly invoked.
argument-hint: "[target]"
---

# dream:coherence-review

Review changed code for coherence and maintainability.

## Arguments

Read the argument the user gives. It names what to review: a git range, or a
path. Without one, follow [Review base](../../branch-bases.md#review-base) and
review `origin/<base>...HEAD`.

## Read the diff

Read the diff and the source files you need for context. This read gives you the
context to verify what the lenses return.

## Launch the lenses

Read the [coherent coding guide](../../coherent-coding.md). It is the home of
the disciplines this review checks.

- **Scope and consistency.** Does the change address the cause and carry its
  rule through every affected site? Use the
  [Resolve the root cause](../../coherent-coding.md#resolve-the-root-cause),
  [Same edit, every instance](../../coherent-coding.md#same-edit-every-instance),
  [Cross-site rules](../../coherent-coding.md#cross-site-rules), and
  [Names that tell the truth](../../coherent-coding.md#names-that-tell-the-truth)
  sections.
- **Facts and boundaries.** Does each fact and concept have one home, with
  boundaries that hide complexity? Use the
  [One fact, one home](../../coherent-coding.md#one-fact-one-home),
  [One concept, one model](../../coherent-coding.md#one-concept-one-model),
  [Separation and boundaries](../../coherent-coding.md#separation-and-boundaries),
  and [Deep modules](../../coherent-coding.md#deep-modules) sections.
- **Unnecessary code.** Could the change remove defensive or compensating
  machinery? Use the
  [Define errors out of existence](../../coherent-coding.md#define-errors-out-of-existence),
  [Code-shape ladder](../../coherent-coding.md#code-shape-ladder),
  [Wrong-layer defensive code](../../coherent-coding.md#wrong-layer-defensive-code),
  [Strip the compensation](../../coherent-coding.md#strip-the-compensation), and
  [Defend behaviour, not surface](../../coherent-coding.md#defend-behaviour-not-surface)
  sections.

Pass the target as a git range, or as an absolute path.

Tell each lens to give every finding a proposed fix that resolves it by taking
out more code than it puts in, naming what goes and from where. Fixing
incoherence by adding makes a codebase harder to maintain, however careful the
review that found it. So a finding with no removal behind it costs more than it
returns. A lens that can't propose one drops the finding.

Prepare one subagent per lens. Brief every subagent with the target and all the
guide sections listed for its lens, pasting each heading and the text beneath it
into the briefing, so that it applies exactly those sections and no others. The
lenses inherit the session's model and effort.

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

Combine their findings into one list. Drop duplicates and resolve
inconsistencies.

Read the code each finding cites. If you can't confirm a finding, keep it in the
list and mark it as rejected, saying what you found.

Confirm each proposed fix against the code too: what it removes is really there,
removing it resolves the finding, and the result is less code than before.
Reject any finding whose proposed fix fails one of those, in the same way.

## Rank and output

Output the findings as a numbered list. Put the confirmed ones first, most
important first, then the rejected ones, each with the reason. Include the
proposed fix for each. If you have nothing to report, say so.
