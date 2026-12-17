# Measurement

This page holds the latest measurement of dream against
[the standard](standard.md). Step 3 of [the release checklist](releasing.md)
replaces it before each release. Earlier measurements are in Git history.

Measured on 2026-12-17 for the 48.1.0 release. The plugin and the documentation
were read on the release branch, which starts from `aa49e86a`, and whose working
tree differs from that commit only in the version in the manifest and the new
changelog section, which step 6 set while this measurement was taken. True
documents records what this reading found at `aa49e86a`, before any fix from the
release's consistency review. Each measure is compared with the measurement for
the last release, 48.0.0, tagged `v48.0.0`, whose figures are given in brackets.
48.1.0 is a minor release, because two pull requests change what `dream:sift`
and `dream:big` do, and none changes a name in the interface.

## Results

| Criterion             | Measured                                                                                                      | Status  |
| --------------------- | ------------------------------------------------------------------------------------------------------------- | ------- |
| Single responsibility | 0 of 27 files without a one-sentence purpose (0 of 27)                                                        | met     |
| No orphaned files     | 0 unreferenced files; every shared file has at least 2 referring skills (at least 2)                          | met     |
| One fact, one home    | 36 rules or facts stated in more than one file (36)                                                           | not met |
| Size                  | 4,223 lines in the plugin (4,204), a change of +19                                                            | no bar  |
| One vocabulary        | 0 uses in the plugin, 0 in the documentation, 0 open issues use retired terms (0, 0, 0)                       | met     |
| True documents        | 0 statements that the plugin contradicts, at `aa49e86a` (0)                                                   | met     |
| Docs by purpose       | 0 misplaced pages, 0 links to a Development page (0, 0)                                                       | met     |
| Versioned contract    | The compatibility page states all three; 48.1.0 is a minor release, as changes to what two skills do call for | met     |
| Machine-checked rules | 0 rules missed twice by review that a small check could enforce (0)                                           | met     |
| No suppressions       | 0 markers (0)                                                                                                 | met     |
| Current tracker       | 0 of 11 open issues out of date (0 of 8)                                                                      | met     |
| Reviewed changes      | 3 of 3 pull requests answer every definition-of-done question (3 of 3)                                        | met     |
| Rules not cases       | 1 special case not on the ledger; 0 ledger entries with an internal cause (2; 0)                              | not met |
| Few concepts          | 0 concepts added since 48.0.0 (0)                                                                             | met     |
| Symmetry              | 10 unshared or unmatched steps across the three pairs (10)                                                    | not met |

## Shortfalls

Each shortfall is filed as an issue unless an open issue already covers it.

1. **One fact, one home.** 36 rules or facts are stated in more than one skill,
   subagent file or shared file. The list is under
   [One fact, one home](#one-fact-one-home) below. Issue #1091 covers the copies
   in `dream:code-review` and `dream:coherence-review`, and the four steps still
   written out both in `dream:smith`, or the shared file it follows, and in
   `dream:less`, whose differences it asks about: Implement, Review, Write the
   PR description and Handle user posts, with `dream:big`'s copy of Handle user
   posts, which a comment of 2026-11-27 added. Issue #1102 covers the persona
   paragraph and Mark the PR ready for review in `dream:smith` and `dream:less`,
   the change-type labels, the rule for finding the repository's label for a
   change type, which a comment of 2026-11-27 added, checking an issue's claims
   against the current code, drafts in a temporary file, the copies of the
   review rules in `dream:precedent-review` and `dream:quest`, the report rules
   of the two subagent files, the reason for an absolute path in `dream:trace`
   and `dream:weave`, and the turn-output rule in `dream:big` and
   `assignment-boot.md`. Issue #1083 covers the marks, the 13 rules common to
   the skills in the user's voice, and `dream:sift`'s restatements of the
   coherent coding guide. No issue is filed for `dream:less`'s summary of the
   engineering principles: the decision on #1083 keeps it as a deliberate
   stand-in for the guide, as less's story states, under "Weigh a measurement
   finding against the skill's purpose" in `AGENTS.md`.
2. **Rules not cases.** One special case is not on the ledger: the
   `AskUserQuestion` tool, named in `assignment-boot.md` and four skills. Point
   1 of the decision on issue #1085 covers it.
3. **Symmetry.** `dream:smith` and `dream:less` write out 5 steps that do the
   same thing in both, and `dream:code-review` and `dream:coherence-review`
   write out 5. Issue #1091 covers Implement, the code review, Write the PR
   description, Handle user posts, and the 5 steps of the review pair. Issue
   #1102 covers Mark the PR ready for review.

## Notes

### Single responsibility and Size

`git diff --stat v48.0.0 HEAD -- plugins/dream` shows that two pull requests
changed the plugin. Pull request #1135 added one paragraph to `dream:big`'s
"Merge a sub-issue's pull request": when every merge condition holds except that
the `merge_state` is `BLOCKED`, the lead posts on the campaign's pull request so
that the user can resolve it. Pull request #1136 gave `dream:sift` a numbered
sequence for each issue, in a new section "Work through each issue"; had it read
and group every issue in scope before investigating any; took the queue oldest
first and added to it each `needs-info` or `needs-discussion` issue with a newer
comment not written by an agent; and removed the Dispatch section. Both files
were read whole, and each still has one purpose: removing dispatch leaves sift
with triage alone. Every other file is unchanged since `v48.0.0`, and its 48.0.0
finding was confirmed and carried forward. `dream:big` is long, but it is one
procedure.

The change is from the same commands run on a copy of the plugin at `v48.0.0`,
which reproduce that measurement's 4,204 lines.
`git diff --shortstat v48.0.0 HEAD -- plugins/dream` reports 2 files changed, 50
insertions and 31 deletions, a net change of +19: 5 lines added by #1135, and 45
added and 31 removed by #1136. The version that step 6 sets in the manifest
changes one line in place, so it does not change the count.

| File                                | Lines | Change | Purpose                                                                                                               |
| ----------------------------------- | ----: | -----: | --------------------------------------------------------------------------------------------------------------------- |
| `skills/agent-mechanics/` (3 files) |   986 |      0 | Explains how a coding agent works under Claude Code and Codex.                                                        |
| `coherent-coding.md`                |   359 |      0 | States the coherent coding guide.                                                                                     |
| `skills/weave/`                     |   326 |      0 | Works out a solution with the user in design models, and writes a design specification.                               |
| `skills/big/`                       |   319 |     +5 | Leads a dreamcatcher campaign, from its sub-issues' pull requests to the user's merge of the campaign's pull request. |
| `skills/spark/`                     |   286 |      0 | Talks an idea through with the user and writes a requirements specification.                                          |
| `skills/trace/`                     |   259 |      0 | Tours the code relevant to a change with the user, and writes a checked reading guide.                                |
| `skills/quest/`                     |   256 |      0 | Breaks a design specification into a roadmap of stages, and its sub-issues.                                           |
| `skills/sift/`                      |   242 |    +14 | Triages issues with the user, one decision at a time.                                                                 |
| `assignment-boot.md`                |   172 |      0 | States the boot sequence that `dream:smith` and `dream:less` run before their own work.                               |
| `skills/plan/`                      |   116 |      0 | Writes an implementation plan.                                                                                        |
| `agents/precedent-reviewer.md`      |   102 |      0 | Reviews a change against the user's past review comments.                                                             |
| `pull-request-handoff.md`           |   101 |      0 | States the reviews and the description that hand a finished change over on its pull request.                          |
| `skills/coherence-review/`          |    98 |      0 | Reviews a change for coherence through lenses drawn from the guide.                                                   |
| `skills/code-review/`               |    89 |      0 | Reviews a change through lenses chosen for the diff.                                                                  |
| `skills/less/`                      |    79 |      0 | Carries an easy change to a pull request with one inline review.                                                      |
| `skills/smith/`                     |    78 |      0 | Carries a well-specified issue to a planned, reviewed pull request.                                                   |
| `skills/precedent-review/`          |    71 |      0 | Launches the precedent reviewer and verifies its findings.                                                            |
| `skills/scout/`                     |    59 |      0 | Answers the user's questions on an issue from the code.                                                               |
| `specification-files.md`            |    55 |      0 | Says where a specification file goes and how it reaches a pull request.                                               |
| `agents/code-review-lens.md`        |    50 |      0 | Reviews a diff through one lens.                                                                                      |
| `subagent-waiting.md`               |    26 |      0 | Says how to wait for launched subagents under each agent harness.                                                     |
| `skills/coherent-coding/`           |    25 |      0 | Loads the coherent coding guide.                                                                                      |
| `collect.md`                        |    19 |      0 | Says how to file and list the issues for work left out of scope, once the pull request merges.                        |
| `.codex-plugin/plugin.json`         |    17 |      0 | The manifest. `.claude-plugin/plugin.json` is a symlink to it and is not counted twice.                               |
| `github-text.md`                    |    15 |      0 | Says how to lay out text that GitHub renders, and how to pass it to `gh`.                                             |
| `branch-bases.md`                   |    11 |      0 | Says how to find the default branch and the review base.                                                              |
| `agent-written-marks.json`          |     7 |      0 | Holds the comment footer and the commit trailers.                                                                     |
| **Plugin total**                    | 4,223 |    +19 |                                                                                                                       |

### No orphaned files

The plugin holds the same files as at 48.0.0: the 15 `SKILL.md` files, the
manifest and 13 other files. Each is referenced by path or link, and the
referrers are as at 48.0.0. Counting only skills and subagent files,
`agent-written-marks.json` is referenced from 6 skills, `branch-bases.md` from
4, `coherent-coding.md` from 4, `github-text.md` from 7,
`specification-files.md` from 4, `subagent-waiting.md` from 7,
`assignment-boot.md` from `dream:smith` and `dream:less`,
`pull-request-handoff.md` and `collect.md` each from `dream:smith` and
`dream:big`, `agents/code-review-lens.md` from 2 skills,
`agents/precedent-reviewer.md` from `dream:precedent-review`, and
`claude-code.md` and `codex.md` from `dream:agent-mechanics`. The fewest
referring skills for a shared file is 2, the bar's minimum, for
`assignment-boot.md`, `pull-request-handoff.md` and `collect.md`.

### One fact, one home

A rule counts once however many files repeat it. A one-line summary beside a
link to the rule's home counts as a reference, not a copy; that is how most
skills point to `github-text.md`, how step 1 of `dream:smith` and `dream:less`
points to `assignment-boot.md`, and how `dream:smith` and `dream:big` point to
`pull-request-handoff.md` and `collect.md`. The closing "Use only when
explicitly invoked." in every skill's description is frontmatter that each skill
needs for itself, and is not counted.

The groups that touch only unchanged files are carried forward from 48.0.0. The
groups that touch `dream:sift` or `dream:big` were checked afresh against the
files at `aa49e86a`. Neither pull request adds or removes a copy:

- #1136 changed none of the parts of `dream:sift` that the groups below cite:
  its list of change-type labels, its comment footer, its Judgments, which hold
  its restatements of the coherent coding guide and its check of an issue's
  claims against the current code. Its new text, the sequence for each issue,
  grouping, the queue and the description of each issue for a fresh reader,
  states nothing that another file states. The search of closed issues and pull
  requests moved within sift. The Dispatch section it removed was not counted at
  48.0.0: no other file says how to offer dispatch after triage.
- #1135's paragraph applies `dream:big`'s own "Write to the user", which posts
  problems for the user on the campaign's pull request, within the same file. No
  other file states a rule for a sub-issue's merge state.

Since 48.0.0, comments on open issues cover the two copies that no issue covered
then. The 36:

- **`dream:smith` and `dream:less`, 6.** Written out in both skills, or in
  `pull-request-handoff.md` and `dream:less`: the opening persona, "You are an
  autonomous software developer…" with "Follow the instructions below in
  order."; Implement's loop of running the tests, committing with a short
  subject and pushing at each step; the review base, the `origin/<base>...HEAD`
  target, and weighing each finding on its merits, in the handoff file's Review
  and less's Code review; Write the PR description's contribution rules and its
  issue list, in the handoff file and less; Mark the PR ready for review; and
  Handle user posts, apart from smith going on to Collect, which smith's story
  states. `dream:big`'s Handle user posts repeats the requested change, the
  question, the answer to a question you raised, and "An approval, or anything
  with nothing to act on, needs no reply.", and, as in smith and less, posts
  where work stopped when the pull request closes and never merges it. It counts
  with the group. Issue #1091 covers Implement, Review, Write the PR description
  and Handle user posts, including big's copy since a comment of 2026-11-27, and
  #1102 the persona and Mark the PR ready for review.
- **Change-type labels, 1.** `assignment-boot.md`, in "I. Open the session PR",
  and `dream:sift` each list the labels `enhancement`, `maintenance` and `bug`.
  Issue #1102 covers it.
- **Finding the repository's label for a change type, 1.** `assignment-boot.md`,
  in "I. Open the session PR", says to run `gh label list` to find the
  repository's closest label for each change type and to apply none when there
  is no clean match. `collect.md` states it again, because `dream:big`, which
  also follows `collect.md`, does not run the boot sequence. Issue #1102 covers
  it, since a comment of 2026-11-27.
- **The review skills, 6.** As at 48.0.0, since none of the files has changed:
  the default target, Read the diff, keeping only the findings the code
  confirms, and Rank and output, in `dream:code-review`,
  `dream:coherence-review` and `dream:precedent-review`; how to launch a
  subagent file under Codex, in the same three; and that subagents inherit the
  session's model and effort, in those three and `dream:quest`. Issue #1091
  covers the copies in `dream:code-review` and `dream:coherence-review`, and
  #1102 those in `dream:precedent-review` and `dream:quest`.
- **The marks, 2.** How to apply the comment footer, as a closing blockquote so
  that a reader can tell an agent wrote it, in `dream:spark`, `dream:trace`,
  `dream:weave`, `dream:quest`, `dream:big`, `dream:sift`, `assignment-boot.md`
  and `specification-files.md`. How to apply the commit trailer, in
  `assignment-boot.md`, `specification-files.md` and `dream:big`. Issue #1083
  covers both.
- **The two subagent files, 1.** The report rules: change nothing, say what
  establishes a claim of absence, two or three sentences, only findings, clean
  is a valid answer. Issue #1102 covers it.
- **Subagent paths, 1.** "A subagent can't resolve a path relative to its own
  prompt file", in `dream:trace` and `dream:weave`. Issue #1102 covers it.
- **Turn output, 1.** `dream:big`'s "Write to the user" keeps turn output to
  usually one sentence per turn, "because the user follows the campaign's pull
  request and the sub-issues' pull requests". "Turn output" in
  `assignment-boot.md` keeps it to usually one sentence per turn because the
  user interacts via GitHub. Issue #1102 covers it.
- **The skills in the user's voice, 13.** As at 48.0.0, since `dream:spark`,
  `dream:trace`, `dream:weave` and `dream:quest` are unchanged: one thing per
  turn, with no recap; how to sound like a person; no flattery; how to start
  from the seed; reading the documentation that governs the code, and checking
  its claims in the code; the two fresh readers, launched together and waited
  for together; Where it goes; think out loud; push back on the user; tell the
  user only what you have read in the code; say when you use an analogy and
  where it stops holding; the user can stop at any time, and "just write it up"
  is an answer; and end every turn with a next move ready. Issue #1083 covers
  them.
- **The coherent coding guide, 2.** `dream:less`'s step 2, Adopt the engineering
  principles, restates "Resolve the root cause" and "The burden of proof is on
  the addition". `dream:sift`'s Judgments restate several of the guide's rules,
  although sift loads the guide. Issue #1083 covers sift's. Its decision scopes
  out less's summary as a deliberate stand-in for the guide, which less does not
  load, as less's story states. The measure has no exception for it, so it still
  counts. No issue is filed, because removing it would remove a difference that
  less needs for its purpose, which "How we judge" in `AGENTS.md` says to keep.
- **Checking an issue's claims against the current code, 1.**
  `assignment-boot.md`, in "G. Read the cited material and the code",
  `dream:scout`'s Investigate and `dream:sift`'s Judgments each say to check the
  input's claims against the current code, because the code may have changed
  since the issue was written. Issue #1102 covers it.
- **Drafts in a temporary file, 1.** The Review in `pull-request-handoff.md`,
  `dream:plan`, `dream:spark`, `dream:trace`, `dream:weave` and `dream:quest`
  each write their draft to a temporary file outside the repo. Issue #1102
  covers it.

As at 48.0.0, the rule to ask the user on GitHub rather than in the session, in
`assignment-boot.md`'s "Autonomy" and `dream:big`'s "Write to the user", is not
counted.

### One vocabulary

The searches under [Method](#method) find no retired term that names its concept
in the plugin, the documentation or the 11 open issues. A search for the
multi-word terms split across a line break finds none outside the changelog.

The remaining hits are the other senses that 48.0.0 found: "brief" as an
adjective or a verb, in `dream:precedent-review`, `dream:scout`,
`dream:coherent-coding`, `dream:coherence-review`, `assignment-boot.md`,
`dream:big` and the 47.3.0 changelog section; `children` in `dream:big`, the
name of a field in dreamcatcher's input; the `specs/` folder in
`specification-files.md`; "the spec" for an API in `coherent-coding.md`; "child
process" in `codex.md`; "permission host" in `claude-code.md`; "host" as the
example in `releasing.md`; "task" for a piece of work or a TODO item; "plan" for
an implementation plan; and "design" for the solution being worked out or for
designing. Pull request #1136 adds two hits of the last kind, "a design or
product decision" in `dream:sift`'s step 3 and "a design or a product decision"
in step 4 of sift's story, both for designing, not a design specification. The
47.1.0 section of the changelog names "requirements brief", "campaign plan" and
"session type" as the terms that #1106 replaced, which is not a use. In the open
issues, the hits are a path in dreamcatcher's `specs/` folder in #1126, "the
task" for the work in hand in issue #1133, smith's step Plan in issue #1091,
"design" for designing in issue #1048, `dream:plan` and "keep turn output brief"
in issue #1102, and `spec-files.md`, the earlier name of a file, in a comment on
issue #1083.

### True documents

Every statement of the concepts page, the stories, the standard, the
compatibility page, the home page and `AGENTS.md` that concerns `dream:sift` or
`dream:big` was read against the plugin at `aa49e86a`, and the rest of each
document, unchanged since `v48.0.0` or describing unchanged skills, was
confirmed against the two changed skills. None is contradicted. Since `v48.0.0`,
pull request #1136 rewrote steps 1 and 4 to 9 of sift's story and sift's row on
the home page, and #1135 added a sentence to step 9 of the campaign story. Each
agrees with the plugin:

- Sift's story step 1 follows the queue, its order and the grouping in "Start
  from what I've given you" and "Pace and responsibility"; steps 3 to 6 follow
  steps 1 to 5 of "Work through each issue", with the opening description and
  the three options in "Pace and responsibility"; steps 7 and 8 follow "Record
  the decision" and "Labels and outcomes".
- The home page's row no longer says sift can dispatch accepted work, and sift
  no longer has a Dispatch section. The stories in which dreamcatcher starts an
  agent assignment, an issue conversation or a campaign have the user add the
  dispatch label, which sift no longer offers to do.
- The campaign story's step 9 follows the paragraph #1135 added to "Merge a
  sub-issue's pull request".
- The other statements about sift still hold: the compatibility page's "Sift
  adapts to whatever labels a repository has", the stories' "`dream:smith` and
  `dream:sift` load `dream:coherent-coding`", the home page's "The triage skill
  records each decision on the issue", the concepts page's five triage outcomes,
  and `AGENTS.md`'s list of the skills in the user's voice.

Two statements were weighed and not counted:

- Step 1 of sift's story names the issues with no triage outcome and the parked
  issues with a newer comment from a person. The skill's queue also holds every
  `blocked-externally` issue, for its check alone. The story omits these issues
  but does not exclude them, and the check is not triage, so the story is not
  contradicted. The same omission stood at 48.0.0.
- The story's "a comment from a person" and the skill's comment "not written by
  an agent" name the same comments: the skill tells an agent's comment by its
  footer.

Of the statements that 48.0.0 weighed and did not count, all still stand as it
judged them, since neither pull request changed what they concern: step 14 of
the campaign story on keeping the pull request current; `dream:smith` as the
standard's example of a long skill; "the user's account" in step 4 of the
campaign story; the smith and less stories' omission of the session input
comment; the compatibility page's "Each skill is one file that both read."; and
saliency decay in `AGENTS.md`. The sample session in `overrides/home.html` is
unchanged, and shows a selection of smith's steps.

### Docs by purpose

The navigation in `mkdocs.yml`, the README and the compatibility page are
unchanged since 48.0.0. The home page changed only in sift's row, which adds no
link, and the changelog gained only the 48.1.0 section in the release's working
tree, which links only to pull requests. The navigation puts the home page
alone, the compatibility page and the changelog under Reference, and the
concepts, stories, standard, measurement, release checklist, ledger and
agent-mechanics sources under Development. The home page links only to
dreamcatcher's site and the issue tracker, the compatibility page only to
dreamcatcher's site, the changelog only to the compatibility page, the home page
and pull requests, and the README only to the site.

### Versioned contract

The compatibility page states the interface under "The interface", the rules for
a major, minor and patch release under "Versions", and version 2 of
dreamcatcher's agent contract under "dreamcatcher's contract"; it is unchanged
since 48.0.0. The comparison of skill names from step 1 of the checklist prints
nothing. At `aa49e86a`, the manifest is as at `v48.0.0`, and
`.claude-plugin/marketplace.json` differs only in the entry's `sha`, which pull
request #1125 pinned to the commit tagged `v48.0.0`. Pull request #1136 changes
what `dream:sift` does, and #1135 what `dream:big` does, which "Versions" makes
minor changes; neither renames or removes a name in the interface, and each
Names kept answer says so. The three Dependabot pull requests change only the
repository's infrastructure. 48.0.0 to 48.1.0 is a minor increment.

### Machine-checked rules

The hooks in `.pre-commit-config.yaml` are those the standard lists, plus
`zizmor`, which covers the workflows. Since 48.0.0, Dependabot's #1127 moved
`markdownlint-cli2` to v0.24.2 and `zizmor` to v1.33.1, and no hook was added or
removed; the scripts are unchanged. Among the pull requests since 48.0.0, no
rule was missed by review more than once.

### Current tracker

The issue sweep read all 11 open issues with their comments. None uses a term
that a "Replaces:" line on the concepts page retires for the concept it names:
the matches for "task", "spec", "brief" and "child" are other senses or file
names. None asks only for work already done, concerns a skill the plugin no
longer has, or asks for behaviour a story excludes. Pull request #1136 did point
3 of the decision on #1085, sift's dispatch, and the sweep recorded that in a
comment on #1085, whose point 1 remains. #1133's comment of 2026-12-16 already
brings its shape up to date with #1136.

### Reviewed changes

The window is the pull requests merged since `v48.0.0`, in order of merge: pull
requests #1125, #1135, #1130, #1128, #1127 and #1136. No commit reached main
without a merge. Pull requests #1127, #1128 and #1130 are dependency updates
that Dependabot opened, which the bar excludes. Each of the other three says
what it changes and why, links the issues it closes or, for #1125, the release
pull request it follows, and answers all eleven definition-of-done questions by
title under a "Definition of done" heading, each with its evidence. Each Line
count answer matches the merged change: nothing under `plugins/dream` for #1125,
5 lines added for #1135, and 45 added and 31 removed for #1136. The issues they
close are #1043, for #1135, and #1131, #1132 and #1134, for #1136.

### Rules not cases

The ledger has 3 entries, unchanged since 48.0.0. Each is caused by a difference
between the agent harnesses, and each still matches the plugin. The guide to
agent mechanics is not searched for special cases, because the agent harnesses
are its subject. One special case elsewhere in the plugin is not on the ledger:

- `assignment-boot.md`, which `dream:smith` and `dream:less` share, and
  `dream:spark`, `dream:trace`, `dream:weave` and `dream:quest` name
  `AskUserQuestion`, a Claude Code tool, to say how not to ask the user a
  question. Under Codex the name refers to nothing.

Pull request #1136 removed the other one that 48.0.0 found, `dream:sift`'s
condition on `dreamcatcher.toml`, with the Dispatch section, as point 3 of the
decision on issue #1085 asked.

Two texts were weighed and not counted:

- #1135's paragraph in `dream:big` applies to one merge state, `BLOCKED`. It
  completes the skill's handling of GitHub's merge states, which the merge
  conditions already list by name. A pull request behind its base already
  reaches the sub-issue's agent, and `BLOCKED` is a state that neither agent can
  resolve. The list follows GitHub's enumeration, and the paragraph applies the
  skill's general rule to post problems for the user on the campaign's pull
  request.
- `dream:sift` still reads "any pull request that an assignment has opened" when
  resuming, and puts guidance on an assignment's pull request once it has
  started. The decision on #1085 asked to drop both with dispatch, and #1136
  kept them. They apply to any assignment, whoever dispatched it, so they state
  a general rule rather than a case.

### Few concepts

The concepts page has 27 entries, and no commit has changed it since `v48.0.0`.
No concept was added.

### Symmetry

The concepts page and the stories state the steps that only `dream:smith` has:
Plan, the coherence review, the simplification review and Collect. They also
state that `dream:less` runs its code review without subagents, and that it
follows a short summary of the engineering principles rather than loading the
coherent coding guide. `dream:smith`, `dream:less`, `dream:code-review`,
`dream:coherence-review`, the shared files and the guide to agent mechanics are
unchanged since `v48.0.0`, so each pair's finding is carried forward.

- **`dream:smith` and `dream:less`.** The heading comparison shows smith's
  single step 5, "Review and prepare the pull request", where less has two,
  "Code review" and "Write the PR description", besides Plan and Collect, which
  only smith has. Steps 1 and 2 have the same names in both. Step 1, Boot, runs
  the shared `assignment-boot.md`. Step 2, Adopt the engineering principles,
  differs as less's story states. Five later steps do the same thing in both and
  are written out in each: Implement, the code review, Write the PR description,
  Mark the PR ready for review, and Handle user posts.
- **`dream:code-review` and `dream:coherence-review`.** Unchanged since 47.0.0.
  The step headings match. Arguments, Read the diff, Launch the lenses, Combine
  and verify, and Rank and output are written out in both.
- **The two agent harnesses.** Each launch step and `subagent-waiting.md` give
  both agent harnesses corresponding instructions, and `dream:big`'s commit
  trailer reads the value for either harness. #1135 and #1136 add no text that
  differs by agent harness. `claude-code.md` and `codex.md` are unchanged since
  46.5.0, and each adds to a heading of `SKILL.md` only what is specific to its
  agent harness, so a missing heading is not a missing step.

## Method

Run from the repository root. The plugin is `plugins/dream`, and the
documentation is `docs/`, `overrides/home.html`, `README.md` and `AGENTS.md`.
`v<last>` is the last release's tag.

- **Size.** Per skill folder, then per other file, then the total, which counts
  the symlinked manifest once:

  ```bash
  for d in plugins/dream/skills/*/; do printf '%s\t%s\n' "$(find "$d" -type f -exec cat {} + | wc -l | tr -d ' ')" "$d"; done | sort -rn
  wc -l plugins/dream/agents/*.md plugins/dream/*.md plugins/dream/*.json plugins/dream/.codex-plugin/plugin.json
  find plugins/dream -type f -exec cat {} + | wc -l
  ```

  For the change, extract the last release's plugin into an empty directory
  outside the repository, run the same commands there, and check the net change
  against `git diff --shortstat`:

  ```bash
  git archive v<last> plugins/dream | tar -x -C <empty directory>
  git diff --shortstat v<last> HEAD -- plugins/dream
  ```

- **Single responsibility, One fact, one home, Rules not cases and Symmetry.**
  Read every file in the plugin whole, largest first. A file that
  `git diff --stat v<last> HEAD -- plugins/dream` shows unchanged may instead
  carry its last finding forward, once the finding is confirmed against the
  files that changed. For the pairs, compare their step headings, without the
  step numbers or the headings inside fenced examples, and then their text step
  by step:

  ````bash
  h() { awk '/^```/{f=!f} !f && sub(/^## ([0-9]+\. )?/, "")' "$1"; }
  diff <(h plugins/dream/skills/smith/SKILL.md) <(h plugins/dream/skills/less/SKILL.md)
  diff <(h plugins/dream/skills/code-review/SKILL.md) <(h plugins/dream/skills/coherence-review/SKILL.md)
  ````

  To find text that applies under one agent harness, search outside the guide to
  agent mechanics:

  ```bash
  grep -rn -i -e 'claude code' -e 'codex' -e 'AskUserQuestion' -e 'harness' plugins/dream | grep -v '^plugins/dream/skills/agent-mechanics/'
  ```

- **No orphaned files.** For each file that is not an entry point, list the
  files that name it:

  ```bash
  cd plugins/dream && for f in agent-written-marks.json assignment-boot.md branch-bases.md coherent-coding.md collect.md github-text.md pull-request-handoff.md specification-files.md subagent-waiting.md code-review-lens.md precedent-reviewer.md claude-code.md codex.md; do echo "$f: $(grep -rl --include='*.md' "$f" skills agents *.md | grep -v "$f\$" | tr '\n' ' ')"; done
  ```

  Count only the skills and subagent files among the referrers. Compare the
  loop's list with `find plugins/dream -type f`, so that a file added since the
  last measurement joins it.

- **One vocabulary.** Search for each retired term on the concepts page's
  "Replaces:" lines, then read each hit. "design", "plan" and "task" have other
  senses, so search for them as whole words and judge each line. The third
  search finds a multi-word term split across a line break:

  ```bash
  rg -niP '\bhosts?\b|agent prompt|named agent|\bchild(ren)?\b|\bspecs?\b|requirements brief|\bbriefs?\b|campaign plan|issue type|session type|\bcategor' plugins/dream docs overrides README.md AGENTS.md -g '!docs/concepts.md' -g '!docs/measurement.md' -g '!docs/assets/**'
  rg -niw 'design|plans?|tasks?' plugins/dream docs overrides README.md AGENTS.md -g '!docs/concepts.md' -g '!docs/measurement.md' -g '!docs/assets/**'
  rg -niUP 'requirements\s+brief|session\s+type|issue\s+type|campaign\s+plan|agent\s+prompt|named\s+agent|child\s+issue' plugins/dream docs overrides README.md AGENTS.md -g '!docs/concepts.md' -g '!docs/measurement.md'
  ```

  Search the body and every comment of each open issue, fetched as under Current
  tracker, for the same terms, and read each hit in its sentence.

- **No suppressions.**

  ```bash
  git grep -n -e 'markdownlint-disable' -e 'prettier-ignore' -- '*.md'
  ```

  The only hits are the standard's own description of the measure, and this
  line.

- **Docs by purpose.** Read the `nav` in `mkdocs.yml`, and list the links on the
  home page, the Reference pages and the README:

  ```bash
  grep -no '](\([^)]*\))' docs/index.md docs/compatibility.md docs/changelog.md README.md
  grep -no 'href="[^"]*"' overrides/home.html
  ```

- **Current tracker.** Fetch every open issue with its comments, then read each
  against the plugin, the stories and the list of skills:

  ```bash
  gh issue list --state open --limit 300 --json number,title,body,comments
  ```

- **Reviewed changes.** List the pull requests merged since the last release,
  and the commits that reached main without a merge, such as Dependabot's:

  ```bash
  git log --merges --first-parent --oneline v<last>..HEAD
  git log --first-parent --no-merges --oneline v<last>..HEAD
  ```

  Read each description with `gh pr view <N> --json title,author,body`, and
  check it for each of the definition of done's eleven titles in bold.

- **True documents and Versioned contract.** Read each document named in True
  documents whole, and check each statement it makes about the plugin against
  the plugin. For the version, run the skill-name comparison and the diff of the
  interface's files from step 1 of the checklist.

- **Few concepts.** Count the entries under "Definitions" on the concepts page,
  and list the commits that changed it since the last release:

  ```bash
  git log --oneline v<last>..HEAD -- docs/concepts.md
  ```
