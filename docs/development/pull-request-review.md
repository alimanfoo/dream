# Pull request review guide

This guide says what a reviewer should look for in a pull request.

## Questions for every pull request

1. Does the change do what its issue asks, and no more?
2. Is it correct?
3. Could something simpler do the same?
4. Are the [maintained documents](documentation.md#maintained-documents) still
   accurate and complete?
5. Has whatever the change replaces been removed?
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
