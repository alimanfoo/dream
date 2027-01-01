# Pull request conventions

These conventions apply to every pull request to main.

## Description

Write the description from the template,
[`.github/pull_request_template.md`](https://github.com/alimanfoo/dream/blob/main/.github/pull_request_template.md?plain=1).
If a later commit changes what the pull request does, update the description.

## Review

1. Finish the work, and make sure that its checks pass. If you're working with
   the user, agree with them that it's finished. Keep the pull request a draft
   until step 4.
2. Have an independent coding agent review it: one that doesn't have the context
   of the harness session that made the change. It follows
   [the review guide](pull-request-review.md).
3. Post the review on the pull request in one comment, word for word, with a
   response to each finding, in the form below.
4. Mark the pull request as ready for review, and ask the user to review it.

You may leave out steps 2 and 3 where a review would cost more than it gives,
such as for a typing error or an update that Dependabot opens.

Each finding is accepted, with what was changed, or rejected or deferred, with
the reason. If the review has no findings, the comment says so.

```markdown
## Independent agent review

> 1. The first finding, word for word.

**Accepted.** What was changed, and in which commit.

> 2. The second finding, word for word.

**Rejected.** Why nothing was changed.

> 3. The third finding, word for word.

**Deferred.** Why it is left for later.
```

## Merging

Never merge a pull request to main unless the user has explicitly authorised it.
