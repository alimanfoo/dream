# Pull request review guide

This guide says what a reviewer should look for in a pull request.

## Questions for every pull request

1. Does the change do what its issue asks, and no more?
2. Is it correct?
3. Could something simpler do the same?
4. Are the [maintained documents](documentation.md#maintained-documents) still
   accurate and complete?
5. Has whatever the change replaces or leaves unused been removed?
6. Does it use [the vocabulary](vocabulary.md)'s terms, and none of the
   [deprecated ones](vocabulary.md#deprecated-terms)? Report any term that it
   adds or changes, so that the user can decide on it.
7. Does the rest of the plugin still agree with it?
8. Does it make a breaking change, as
   [the compatibility page](../compatibility.md#versions) defines one? If so,
   does its issue ask for it?
9. If it changes a skill that dreamcatcher runs, or a shared file that one of
   them uses, does that skill still meet
   [dreamcatcher's agent contract](../compatibility.md#dreamcatchers-contract)?
10. Does it add a [special case](quality-standard.md#rules-not-cases) that
    nothing outside the project requires?
11. Does it suppress or bypass any of [the automated checks](checks.md)?

## Questions for each type of change

The types are those of [the issues](issue-types.md) that the change addresses.

- **Bug:** does it correct the root cause, everywhere that it occurs?
- **Enhancement:** does the plugin specify the new behaviour in full, as
  [the stories](behaviour.md) describe it?
- **Maintenance:** is the behaviour that the plugin specifies unchanged?

## How to review

- Judge the change itself, not the pull request's description of it.
- Number the findings, the most important first. For each one, say why it
  matters and give the evidence.
- Leave out anything that the automated checks will catch.
- Don't edit anything. Whoever made the change decides which findings to act on.
