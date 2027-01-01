# Review response

Respond to the findings of a review, and post them with your responses on the
pull request, in one comment.

Start the comment as soon as the review returns, before you weigh any finding or
change any code. Write it to a temporary file outside the repo, named after the
comment's heading so one review's file never overwrites another's. Under the
heading, add each finding verbatim as a numbered blockquote, and leave one blank
line under it for the response. When the review returned no findings, the
comment is the heading and one line saying so.

For a finding that the review marked as rejected, the response is the reason
that the review gave.

Use common sense when you weigh each of the others. Accept the ones that the
evidence supports and that are worth acting on. Reach for the coherent fix even
when it goes wider than the site the finding names, and commit it. Defer a
finding that holds but needs a PR of its own. Once you settle a finding, write
one response under its blockquote. Use exactly one of these forms:

- `**Accepted.** {what you changed, and in which commit}`
- `**Rejected.** {reason}`
- `**Deferred.** {why it needs a PR of its own or the user's decision}`

Keep the response to one or two sentences.

Before you post a comment that has findings, reread the file. Between the
heading and the required footer, keep only repeating finding-and-response
blocks. Keep each finding verbatim and make each response match one of the forms
above. A finished comment looks like this:

```text
## Code review

> 1. The parser drops empty fields, so callers cannot preserve them.

**Accepted.** `parse_row` now preserves empty fields, in 3f2a91c.

> 2. `parse_row` accepts duplicate fields, so a later value replaces the first.

**Deferred.** Rejecting duplicate fields changes the input contract and needs a PR of its own.

> 3. `parse_row` raises an error on a row with no fields.

**Rejected.** It returns an empty list, as `test_parse_row_empty` shows.
```

Push the fixes, then post the file as a PR comment.
