# Measurement

This page holds the latest measurement of dream against
[the standard](standard.md). Step 3 of [the release checklist](releasing.md)
replaces it before each release. Earlier measurements are in Git history.

Measured on 2026-12-18 for the 48.3.0 release. The plugin and the documentation
were read on the release branch, which starts from `781b065d`, and whose working
tree differs from that commit only in the version in the manifest and the new
changelog section, which step 6 set while this measurement was taken. True
documents records what this reading found at `781b065d`; the release's
consistency review found nothing to fix. Each measure is compared with the
measurement for the last release, 48.2.0, tagged `v48.2.0`, whose figures are
given in brackets. 48.3.0 is a minor release, because one pull request changes
what `dream:sift` does: it tells the user the command that installs scena. The
same pull request removes the marketplace and the install ID from the interface,
which the compatibility page no longer counts as part of it.

## Results

| Criterion             | Measured                                                                                                         | Status  |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- | ------- |
| Single responsibility | 0 of 27 files without a one-sentence purpose (0 of 27)                                                           | met     |
| No orphaned files     | 0 unreferenced files; every shared file has at least 2 referring skills (at least 2)                             | met     |
| One fact, one home    | 36 rules or facts stated in more than one file (36)                                                              | not met |
| Size                  | 4,204 lines in the plugin (4,201), a change of +3                                                                | no bar  |
| One vocabulary        | 0 uses in the plugin, 0 in the documentation, 0 open issues use retired terms (0, 0, 0)                          | met     |
| True documents        | 0 statements that the plugin contradicts, at `781b065d` (0)                                                      | met     |
| Docs by purpose       | 0 misplaced pages, 0 links to a Development page (0, 0)                                                          | met     |
| Versioned contract    | The compatibility page states all three; 48.3.0 is a minor release, as a change to what one skill does calls for | met     |
| Machine-checked rules | 0 rules missed twice by review that a small check could enforce (0)                                              | met     |
| No suppressions       | 0 markers (0)                                                                                                    | met     |
| Current tracker       | 0 of 12 open issues out of date (0 of 12)                                                                        | met     |
| Reviewed changes      | 2 of 2 pull requests answer every definition-of-done question (2 of 2)                                           | met     |
| Rules not cases       | 1 special case not on the ledger; 0 ledger entries with an internal cause (1; 0)                                 | not met |
| Few concepts          | 0 concepts added since 48.2.0 (0)                                                                                | met     |
| Symmetry              | 10 unshared or unmatched steps across the three pairs (10)                                                       | not met |

## Shortfalls

Each shortfall is filed as an issue unless an open issue already covers it. The
three are those of 48.2.0, with the same counts and the same issues.

1. **One fact, one home.** 36 rules or facts are stated in more than one skill,
   subagent file or shared file. The list is under
   [One fact, one home](#one-fact-one-home) below. Issue #1091 covers the copies
   in `dream:code-review`, `dream:coherence-review` and
   `dream:precedent-review`, the launch instructions those three share with
   `dream:quest`, the report rules of the two subagent files, and four steps
   still written out both in `dream:smith`, or the shared file it follows, and
   in `dream:less`: Implement, Review, Write the PR description and Handle user
   posts, with `dream:big`'s copy of Handle user posts. Issue #1144 covers the
   persona paragraph and Mark the PR ready for review in `dream:smith` and
   `dream:less`, and the turn-output rule in `dream:big` and
   `assignment-boot.md`. Issue #1142 covers the change-type labels and the rule
   for finding the repository's label for a change type. Issue #1143 covers
   checking an issue's claims against the current code, drafts in a temporary
   file, and the reason for an absolute path in `dream:trace` and `dream:weave`.
   Issue #1083 covers the marks and the 13 rules common to the skills in the
   user's voice. No issue is filed for `dream:less`'s summary of the engineering
   principles: the decision on #1083 keeps it as a deliberate stand-in for the
   guide, as less's story states, under "Weigh a measurement finding against the
   skill's purpose" in `AGENTS.md`.
2. **Rules not cases.** One special case is not on the ledger: the
   `AskUserQuestion` tool, named in `assignment-boot.md` and four skills. Point
   1 of the decision on issue #1085 covers it.
3. **Symmetry.** `dream:smith` and `dream:less` write out 5 steps that do the
   same thing in both, and `dream:code-review` and `dream:coherence-review`
   write out 5. Issue #1091 covers Implement, the code review, Write the PR
   description, Handle user posts, and the 5 steps of the review pair. Issue
   #1144 covers Mark the PR ready for review.

## Notes

### Single responsibility and Size

`git diff --stat v48.2.0 781b065d -- plugins/dream` shows that one pull request,
pull request #1147, changed the plugin, in four files. It added
`"dependencies": ["scena"]` to the manifest; added one sentence on plugin
dependencies to the Plugins section of `claude-code.md` and one to that of
`codex.md`; and made `dream:sift`'s launcher name the command that installs
scena under each agent harness, in place of a link to Scena's installation
guide. Each changed file was read whole, and keeps its purpose. Every other file
is unchanged since `v48.2.0`, and its 48.2.0 finding was confirmed and carried
forward. `dream:big` is long, but it is one procedure.

The change is from the same commands run on a copy of the plugin at `v48.2.0`,
which reproduce that measurement's 4,201 lines.
`git diff --shortstat v48.2.0 781b065d -- plugins/dream` reports 4 files
changed, 9 insertions and 6 deletions, a net change of +3. The version that step
6 sets in the manifest changes one line in place, so it does not change the
count.

| File                                | Lines | Change | Purpose                                                                                                               |
| ----------------------------------- | ----: | -----: | --------------------------------------------------------------------------------------------------------------------- |
| `skills/agent-mechanics/` (3 files) |   989 |     +3 | Explains how a coding agent works under Claude Code and Codex.                                                        |
| `coherent-coding.md`                |   359 |      0 | States the coherent coding guide.                                                                                     |
| `skills/weave/`                     |   326 |      0 | Works out a solution with the user in design models, and writes a design specification.                               |
| `skills/big/`                       |   319 |      0 | Leads a dreamcatcher campaign, from its sub-issues' pull requests to the user's merge of the campaign's pull request. |
| `skills/spark/`                     |   286 |      0 | Talks an idea through with the user and writes a requirements specification.                                          |
| `skills/trace/`                     |   259 |      0 | Tours the code relevant to a change with the user, and writes a checked reading guide.                                |
| `skills/quest/`                     |   256 |      0 | Breaks a design specification into a roadmap of stages, and its sub-issues.                                           |
| `skills/sift/` (2 files)            |   219 |     -1 | Triages issues with the user, one decision at a time.                                                                 |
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
| `.codex-plugin/plugin.json`         |    18 |     +1 | The manifest. `.claude-plugin/plugin.json` is a symlink to it and is not counted twice.                               |
| `github-text.md`                    |    15 |      0 | Says how to lay out text that GitHub renders, and how to pass it to `gh`.                                             |
| `branch-bases.md`                   |    11 |      0 | Says how to find the default branch and the review base.                                                              |
| `agent-written-marks.json`          |     7 |      0 | Holds the comment footer and the commit trailers.                                                                     |
| **Plugin total**                    | 4,204 |     +3 |                                                                                                                       |

### No orphaned files

The plugin holds the same 30 files as at 48.2.0, and the referrers are as at
48.2.0: #1147 added and removed no reference. Counting only skills and subagent
files, `agent-written-marks.json` is referenced from 6 skills, `branch-bases.md`
from 4, `coherent-coding.md` from 5, `github-text.md` from 7,
`specification-files.md` from 4, `subagent-waiting.md` from 7,
`assignment-boot.md` from `dream:smith` and `dream:less`,
`pull-request-handoff.md` and `collect.md` each from `dream:smith` and
`dream:big`, `agents/code-review-lens.md` from 2 skills,
`agents/precedent-reviewer.md` from `dream:precedent-review`,
`skills/sift/sift.scena.xml` from `dream:sift`, and `claude-code.md` and
`codex.md` from `dream:agent-mechanics`. The fewest referring skills for a
shared file is 2, the bar's minimum, for `assignment-boot.md`,
`pull-request-handoff.md` and `collect.md`.

### One fact, one home

A rule counts once however many files repeat it. A one-line summary beside a
link to the rule's home counts as a reference, not a copy; that is how most
skills point to `github-text.md`, how step 1 of `dream:smith` and `dream:less`
points to `assignment-boot.md`, and how `dream:smith` and `dream:big` point to
`pull-request-handoff.md` and `collect.md`. A Scena element whose `from` names a
shared file, such as sift's `<rule from="../../github-text.md"/>`, is a
reference. The closing "Use only when explicitly invoked." in every skill's
description is frontmatter that each skill needs for itself, and is not counted.

The groups are carried forward from 48.2.0, since #1147's text states nothing
that another file of the plugin states. The install commands in sift's launcher
appear nowhere else in the plugin. The guide to agent mechanics states plugin
dependencies once for each agent harness, in the file for that harness.

The 36:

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
  and Handle user posts, including big's copy, and #1144 the persona and Mark
  the PR ready for review.
- **Change-type labels, 1.** `assignment-boot.md`, in "I. Open the session PR",
  and `dream:sift`'s prompt each list the labels `enhancement`, `maintenance`
  and `bug`. Issue #1142 covers it.
- **Finding the repository's label for a change type, 1.** `assignment-boot.md`,
  in "I. Open the session PR", says to run `gh label list` to find the
  repository's closest label for each change type and to apply none when there
  is no clean match. `collect.md` states it again, because `dream:big`, which
  also follows `collect.md`, does not run the boot sequence. Issue #1142 covers
  it.
- **The review skills, 6.** As at 48.2.0, since none of the files has changed:
  the default target, Read the diff, keeping only the findings the code
  confirms, and Rank and output, in `dream:code-review`,
  `dream:coherence-review` and `dream:precedent-review`; how to launch a
  subagent file under Codex, in the same three; and that subagents inherit the
  session's model and effort, in those three and `dream:quest`. Issue #1091
  covers all six, since a comment of 2026-12-18.
- **The marks, 2.** How to apply the comment footer, as a closing blockquote so
  that a reader can tell an agent wrote it, in `dream:spark`, `dream:trace`,
  `dream:weave`, `dream:quest`, `dream:big`, `dream:sift`, `assignment-boot.md`
  and `specification-files.md`. How to apply the commit trailer, in
  `assignment-boot.md`, `specification-files.md` and `dream:big`. Issue #1083
  covers both.
- **The two subagent files, 1.** The report rules: change nothing, say what
  establishes a claim of absence, two or three sentences, only findings, clean
  is a valid answer. Issue #1091 covers it, since a comment of 2026-12-18.
- **Subagent paths, 1.** "A subagent can't resolve a path relative to its own
  prompt file", in `dream:trace` and `dream:weave`. Issue #1143 covers it.
- **Turn output, 1.** `dream:big`'s "Write to the user" keeps turn output to
  usually one sentence per turn, "because the user follows the campaign's pull
  request and the sub-issues' pull requests". "Turn output" in
  `assignment-boot.md` keeps it to usually one sentence per turn because the
  user interacts via GitHub. Issue #1144 covers it.
- **The skills in the user's voice, 13.** As at 48.2.0, since `dream:spark`,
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
  the addition". The decision on #1083 scopes it out as a deliberate stand-in
  for the guide, which less does not load, as less's story states. The measure
  has no exception for it, so it still counts. No issue is filed, because
  removing it would remove a difference that less needs for its purpose, which
  "How we judge" in `AGENTS.md` says to keep.
- **Checking an issue's claims against the current code, 1.**
  `assignment-boot.md`, in "G. Read the cited material and the code",
  `dream:scout`'s Investigate and `dream:sift`'s prompt each say to check the
  input's claims against the current code, because the code may have changed
  since the issue was written. Issue #1143 covers it.
- **Drafts in a temporary file, 1.** The Review in `pull-request-handoff.md`,
  `dream:plan`, `dream:spark`, `dream:trace`, `dream:weave` and `dream:quest`
  each write their draft to a temporary file outside the repo. Issue #1143
  covers it.

As at 48.2.0, the rule to ask the user on GitHub rather than in the session, in
`assignment-boot.md`'s "Autonomy" and `dream:big`'s "Write to the user", is not
counted.

### One vocabulary

The searches under [Method](#method) find no retired term that names its concept
in the plugin, the documentation or the 12 open issues. A search for the
multi-word terms split across a line break finds none outside the changelog.
Pull request #1147 adds no hit.

The remaining hits are other senses: "brief" as an adjective or a verb, in
`dream:precedent-review`, `dream:scout`, `dream:coherent-coding`,
`dream:coherence-review`, `assignment-boot.md`, `dream:big` and the 47.3.0
changelog section; `children` in `dream:big`, the name of a field in
dreamcatcher's input; the `specs/` folder in `specification-files.md`; "the
spec" for an API in `coherent-coding.md`; "child process" in `codex.md`;
"permission host" in `claude-code.md`; "host" as the example in `releasing.md`;
"task" for a piece of work or a TODO item, as in step 10 of sift's story; "plan"
for an implementation plan; and "design" for the solution being worked out or
for designing, as in `dream:sift`'s prompt and in steps 5 and 7 of sift's story.
The 47.1.0 section of the changelog names "requirements brief", "campaign plan"
and "session type" as the terms that pull request #1106 replaced, which is not a
use. In the open issues, the hits are a path in dreamcatcher's `specs/` folder
in #1126, "brief" as an adjective in #1144, smith's step Plan in issue #1091,
"design" for designing in #1048 and in #1091, "tasks" for work in hand in #1048,
and `spec-files.md`, the earlier name of a file, in a comment on issue #1083.
The pointer comments that the 48.2.0 release posted on three issues add no hit.

### True documents

Every statement of the concepts page, the stories, the standard, the
compatibility page, the home page and `AGENTS.md` that concerns installing
dream, scena, the marketplace or the release was read against the plugin and the
release checklist at `781b065d`, and the rest of each document, unchanged since
`v48.2.0`, was confirmed against the changed files. None is contradicted. #1147
changed the compatibility page's interface, its Major rule and its Agent
harnesses section, the home page's install commands, the standard's line for
`claude plugin validate`, and `AGENTS.md`'s "Releases and the manifest". Each
agrees with the plugin:

- The home page and the compatibility page say that Claude Code installs scena
  with dream, which the manifest's `dependencies` declares, and that under Codex
  scena is a separate install, as `codex.md` says. The home page's Codex block
  installs `scena@alimanfoo`.
- Step 1 of sift's story, "If a required plugin is unavailable, the agent gives
  installation instructions and stops", agrees with the launcher, which now
  names the command.
- The standard's `claude plugin validate` checks the plugin manifest only, as
  the remaining hook does, since the marketplace manifest and its hook are gone.
- The compatibility page names no marketplace in the interface, and the release
  checklist's step 1 no longer compares one.

One statement was weighed and not counted: the home page's "`dreamcatcher init`
installs this plugin". dreamcatcher's released `init` still adds the marketplace
in `alimanfoo/dream`, which no longer exists, until dreamcatcher's move to
`alimanfoo/marketplace` is released. The plugin does not contradict the
statement; dreamcatcher's release does, and its own change fixes it.

These statements, weighed and not counted at earlier releases, still stand as
judged, since #1147 changed nothing they concern:

- Step 6 of sift's story says that the agent can propose splitting an issue that
  holds more than one decision. The prompt does not mention splitting, but
  nothing in it rules a proposal out, and the conversation it opens leaves room
  for one, so the story is not contradicted.
- The story's "a comment from a person" and the prompt's comment "not written by
  an agent" name the same comments: the agent tells an agent's comment by its
  footer.
- Step 14 of the campaign story on keeping the pull request current,
  `dream:smith` as the standard's example of a long skill, "the user's account"
  in step 4 of the campaign story, the smith and less stories' omission of the
  session input comment, and saliency decay in `AGENTS.md`, each as 48.0.0
  judged it.

The sample session in `overrides/home.html` is unchanged, and shows a selection
of smith's steps.

### Docs by purpose

The navigation in `mkdocs.yml`, the README and `overrides/home.html` are
unchanged since 48.2.0. The home page now links to the README of
`alimanfoo/marketplace`, an external page, in place of Scena's installation
guide. The compatibility page gained a link to the home page's install commands.
The changelog gained only the 48.3.0 section in the release's working tree,
which links to the marketplace's repository and README, the home page, the
compatibility page and a pull request. No page links to a Development page.

### Versioned contract

The compatibility page states the interface under "The interface", the rules for
a major, minor and patch release under "Versions", and version 2 of
dreamcatcher's agent contract under "dreamcatcher's contract". The comparison of
skill names from step 1 of the checklist prints nothing. The manifest differs
from `v48.2.0` only in the new `dependencies`. #1147 took the marketplace and
the install ID out of the interface and out of the Major rule, and lists them
among what `alimanfoo/marketplace` defines. It also changes what `dream:sift`
does, which tells the user the command that installs scena, and "Versions" makes
that a minor change. Its Names kept answer lists the marketplace and the install
ID that leave the interface, and the changelog section lists them. 48.2.0 to
48.3.0 is a minor increment.

### Machine-checked rules

The hooks in `.pre-commit-config.yaml` are those the standard lists, plus
`zizmor`, which covers the workflows. Since 48.2.0, #1147 removed the
`claude-marketplace-validate` hook with the marketplace manifest, and changed
the standard's list to match. Among the pull requests since 48.2.0, no rule was
missed by review more than once.

### Current tracker

The issue sweep read all 12 open issues with their comments, the same issues as
at 48.2.0. None uses a term that a "Replaces:" line on the concepts page retires
for the concept it names. None asks only for work already done, concerns a skill
the plugin no longer has, or asks for behaviour a story excludes. None concerns
the marketplace or how dream installs.

### Reviewed changes

The window is the pull requests merged since `v48.2.0`, in order of merge: pull
requests #1146 and #1147. No commit reached main without a merge. Each says what
it changes and why, links what it relates to, #1145 for #1146 and the roadmap,
design and spike in `alimanfoo/marketplace` for #1147, and answers all eleven
definition-of-done questions by title under a "Definition of done" heading, each
with its evidence. Each Line count answer matches the merged change: nothing
under `plugins/dream` for #1146, and 4 files changed, 9 insertions and 6
deletions for #1147.

### Rules not cases

The ledger has 4 entries, one more than at 48.2.0: #1147 added `dream:sift`'s
launcher, which names a different command to install scena under each agent
harness, caused by each agent harness having its own command to install a
plugin. Each entry is caused by a difference between the agent harnesses, and
each still matches the plugin. The guide to agent mechanics is not searched for
special cases, because the agent harnesses are its subject. One special case
elsewhere in the plugin is not on the ledger:

- `assignment-boot.md`, which `dream:smith` and `dream:less` share, and
  `dream:spark`, `dream:trace`, `dream:weave` and `dream:quest` name
  `AskUserQuestion`, a Claude Code tool, to say how not to ask the user a
  question. Under Codex the name refers to nothing.

### Few concepts

The concepts page has 27 entries, and no commit has changed it since `v48.2.0`.
No concept was added.

### Symmetry

`dream:smith`, `dream:less`, `dream:code-review`, `dream:coherence-review` and
the shared files are unchanged since `v48.2.0`, so the findings for the first
two pairs are carried forward:

- **`dream:smith` and `dream:less`.** Five steps do the same thing in both and
  are written out in each: Implement, the code review, Write the PR description,
  Mark the PR ready for review, and Handle user posts. The other differences are
  stated by the concepts page and the stories, as 48.2.0 recorded.
- **`dream:code-review` and `dream:coherence-review`.** Unchanged since 47.0.0.
  The step headings match. Arguments, Read the diff, Launch the lenses, Combine
  and verify, and Rank and output are written out in both.
- **The two agent harnesses.** Each launch step and `subagent-waiting.md` give
  both agent harnesses corresponding instructions, and `dream:big`'s commit
  trailer reads the value for either harness. Sift's launcher gives the install
  command for each agent harness in one sentence. #1147 added one sentence on
  plugin dependencies under Plugins in each of `claude-code.md` and `codex.md`,
  and each still adds to a heading of `SKILL.md` only what is specific to its
  agent harness.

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
  files that name it. Scena prompts name files in `from` attributes, so the
  search reads `.xml` files too:

  ```bash
  cd plugins/dream && for f in agent-written-marks.json assignment-boot.md branch-bases.md coherent-coding.md collect.md github-text.md pull-request-handoff.md specification-files.md subagent-waiting.md code-review-lens.md precedent-reviewer.md claude-code.md codex.md sift.scena.xml; do echo "$f: $(grep -rl --include='*.md' --include='*.xml' "$f" skills agents *.md | grep -v "$f\$" | tr '\n' ' ')"; done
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
