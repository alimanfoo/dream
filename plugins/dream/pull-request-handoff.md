# Pull request handoff

## Review

Run the reviews below in sequence.

Find and fetch the pull request's base by following
[Review base](branch-bases.md#review-base). Use `origin/<base>...HEAD` as the
target for both reviews.

First, run the `dream:code-review` skill over that target. Respond to its
findings and post them by following [Review response](review-response.md). Head
the comment `Code review`.

Second, run the `dream:coherence-review` skill the same way, and head its
comment `Coherence review`. It follows the code review so that it reads the
fixes that review led to.

## Simplification review

Reread the finished change once the code and coherence reviews are done. Ask
whether the PR could remove a lot of code or complexity by changing the design
or constraints given in the input that defines the change or delivering less,
while losing little functionality.

Write the opportunities as findings, then respond to them and post them by
following [Review response](review-response.md). Head the comment
`Simplification review`. Accept only an opportunity that stays within what the
input asks for. Defer one that changes the input's constraints or delivers less
than it asks for, since that needs the user's decision.

## Write the PR description

Draft the description, now that the work is final. Check the repo for
contribution rules (`CONTRIBUTING.md`, a PR template) and follow them. Include
this content:

- Add a bullet list of issues addressed. Use `Closes #N` for each one the PR
  fully resolves, and `Related to #N` for any it partly addresses. Keep any
  `Closes #N` link that the description already has.
- Follow with a summary, one to three sentences on what the PR does and why, for
  a reader new to the change.

Add a short `## Reviewer's guide` to the description. Put it near the start,
after the issue references and summary, unless the repo's template says
otherwise. Use these sections:

- `### Read first`: name the smallest set of files or parts the reviewer should
  read. Put them in order, and say what each one contains. Include generated
  output when it needs review.
- `### Check carefully`: name any behaviour or design choices that need closer
  review than the rest. Point to evidence the reviewer can inspect, such as a
  code path, a command they can run, or a PR comment. Say
  `Nothing beyond the diff` when no part needs closer review.
- `### Safe to skip`: name only changes where review would add no value, and say
  why. A generated or mechanical change is not safe to skip by default. Say
  `Nothing` when the reviewer should read the whole diff.

Replace the PR's description with the draft.

Reread the description after any later commit. Update the summary and reviewer's
guide when the diff changes what they say.
