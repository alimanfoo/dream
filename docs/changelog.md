# Changelog

This page records each release of dream, newest first: what the release changed
for a user, and each name in dream's interface that it renamed or removed. A
release's version follows the rules in [Versions](compatibility.md#versions) on
the compatibility page. A change under "Unreleased" reaches you in the next
release, unless it's a change to this site, which is already live.

## Unreleased

### Added

- The documentation site has a page for the security policy.
- There are templates for raising an issue about dream: a bug report, an
  enhancement proposal and a maintenance task.

### Changed

- The documentation site's pages for people who develop dream have moved to
  addresses under `/development/`. There, `concepts` is now `vocabulary`,
  `stories` is `behaviour`, `standard` is `quality`, `measurement` is
  `measurements` and `releasing` is `release`. The old addresses don't redirect.
- The home page groups the skills by what they're for, so each one is listed
  once.
- `dream:smith` and `dream:less` no longer label their pull requests as an
  enhancement, maintenance or a bug. If you use those labels, add them yourself.
- `dream:smith` and `dream:big` give each issue that they file one of your
  repository's own types, whether you use GitHub's issue types or labels.
  `dream:sift` does the same for each issue that it triages.
- If your repository has a guide to reviewing pull requests, `dream:code-review`
  now works through its questions, as the first of its review lenses. So do the
  skills that run it: `dream:smith`, `dream:less` and `dream:big`. Say where the
  guide is in your `AGENTS.md` or `CLAUDE.md`, so that it's found.
- You can tell `dream:code-review` how many lenses to use. It uses three if you
  don't. Its `inline` argument is gone.
- `dream:code-review`, `dream:coherence-review` and `dream:precedent-review`
  show the findings that they rejected, with the reason for each. They used to
  leave them out.
- `dream:less` has a subagent review its change, and posts the review on the
  pull request with an answer to each finding. It used to review its own change
  and post nothing.
- The reviews that `dream:smith` and `dream:big` post have numbered findings,
  and say which commit fixed each one that was accepted.

## 48.3.1 (2026-12-19)

`dream:sift` needs Scena 0.16.0 or later. Its prompt uses Scena 0.16.0's `until`
element of a `converse`, which replaces `goal`, and its triage is unchanged.
Claude Code installs the new scena with dream. Under Codex, update scena when
you update dream. See
[Scena's changelog](https://github.com/alimanfoo/scena/releases/tag/v0.16.0).
([#1150](https://github.com/alimanfoo/dream/pull/1150))

## 48.3.0 (2026-12-18)

dream moves to the alimanfoo marketplace, in
[`alimanfoo/marketplace`](https://github.com/alimanfoo/marketplace), which also
offers scena and be. Install dream as `dream@alimanfoo`, with the commands under
[Install](index.md#install). The `dream` marketplace in `alimanfoo/dream` is
gone, so `dream@dream` receives no further releases. To move off it, follow
[Moving from the old marketplaces](https://github.com/alimanfoo/marketplace#moving-from-the-old-marketplaces).
([#1147](https://github.com/alimanfoo/dream/pull/1147))

dream declares scena as a dependency. Claude Code installs scena with dream.
Under Codex, install it too, with `codex plugin add scena@alimanfoo`.
([#1147](https://github.com/alimanfoo/dream/pull/1147))

When `scena:play` is unavailable, `dream:sift` gives you the command that
installs scena under your agent harness.
([#1147](https://github.com/alimanfoo/dream/pull/1147))

This release removes the marketplace `dream` and the install ID `dream@dream`
from [the interface](compatibility.md#the-interface). Their replacements, the
marketplace `alimanfoo` and the install ID `dream@alimanfoo`, are defined by
`alimanfoo/marketplace` and are not part of the interface. It renames and
removes no other name. ([#1147](https://github.com/alimanfoo/dream/pull/1147))

## 48.2.0 (2026-12-18)

`dream:sift` needs Scena 0.15.0 or later. Its triage is now a Scena prompt,
which the skill plays with `scena:play`. If `scena:play` is unavailable, sift
tells you how to install Scena for your agent harness, and stops. See
[Install](index.md#install).
([#1140](https://github.com/alimanfoo/dream/pull/1140))

`dream:sift` takes issues one at a time, with one decision per issue. It no
longer groups related issues to decide them together, and instead takes related
open issues into account when it checks an issue's premise. It tells you how
many issues are in scope, and ends by summarising each issue it triaged and its
outcome. ([#1140](https://github.com/alimanfoo/dream/pull/1140))

For an issue that can be decided now, `dream:sift` reviews a handful of
candidate approaches against the code before it presents three options, and
recommends one with its change type and the outcome it leads to. For an issue
that can't, sift no longer offers to investigate it. It recommends closing the
issue, or that it needs information or discussion, and says what is missing or
undecided. ([#1140](https://github.com/alimanfoo/dream/pull/1140))

`dream:sift` triages a `blocked-externally` issue again once the event it waits
on has happened, since the earlier decision may no longer hold. When outcome
labels are missing, it proposes existing labels or creating them, and uses the
labels you approve for that session. It no longer writes a label mapping into
`AGENTS.md`. ([#1140](https://github.com/alimanfoo/dream/pull/1140))

## 48.1.0 (2026-12-17)

`dream:sift` takes each issue through an explicit sequence. It describes the
issue for a reader who has not read it and says whether it holds up. It then
judges whether the issue can be decided now. If it can, sift drafts three
options, checks each against the code it would change and the project's
judgments, and recommends one. If it can't, sift says what is unsettled and asks
whether to investigate it now; if not, the issue needs information or
discussion. ([#1136](https://github.com/alimanfoo/dream/pull/1136))

`dream:sift` reads every issue in scope first and decides issues on the same
mechanism or need together. It takes the queue oldest first, and issues you name
in the order you give them. An issue that needs information or discussion
rejoins the queue when a person comments on it after its decision.
([#1136](https://github.com/alimanfoo/dream/pull/1136))

`dream:sift` no longer offers to dispatch accepted work. To dispatch an issue,
assign and label it yourself.
([#1136](https://github.com/alimanfoo/dream/pull/1136))

`dream:big` tells you on the campaign's pull request when a sub-issue's pull
request is ready to merge but GitHub reports it as blocked, instead of waiting
in silence. ([#1135](https://github.com/alimanfoo/dream/pull/1135))

## 48.0.0 (2026-11-27)

dream meets version 2 of dreamcatcher's agent contract, in place of version 1.
`dream:big` needs dreamcatcher 10.0.0, the release that brings version 2, and
does not run campaigns under earlier releases. `dream:smith`, `dream:less` and
`dream:scout` run under either.
([#1120](https://github.com/alimanfoo/dream/pull/1120))

`dream:big` leads a campaign through a pull request of its own, from the
campaign branch into your default branch. You talk to the lead on that pull
request instead of on the parent issue. The lead merges each sub-issue's pull
request into the campaign branch. When every sub-issue is done, it reviews the
whole change, writes the description and marks the pull request ready for
review. It then makes the changes you ask for, keeps the pull request current
with the default branch, and takes up any sub-issue you add. When you merge the
pull request, which closes the parent issue, the lead files an issue for each
thing it left out of scope. A campaign is any parent issue whose sub-issues
define the work, with blocked-by links between them. The sub-issues can define
their work inline or point to a specification such as a roadmap, and the lead
takes their dependencies only from the blocked-by links.
([#1120](https://github.com/alimanfoo/dream/pull/1120))

`dream:smith` shares its review, description and Collect steps with `dream:big`,
so its steps after implementing are renumbered: 5, "Review and prepare the pull
request", 6, "Mark the PR ready for review", 7, "Handle user posts", and 8,
"Collect". ([#1120](https://github.com/alimanfoo/dream/pull/1120))

Simplification opportunities become a third review, after the code and coherence
reviews, in `dream:smith` and `dream:big`. The agent applies each opportunity
that stays within what the issue asks for, and defers each one that needs your
decision, which Collect files as an issue.
([#1122](https://github.com/alimanfoo/dream/pull/1122))

This release renames and removes no name in
[the interface](compatibility.md#the-interface). It changes the version of
dreamcatcher's agent contract that dream meets, from 1 to 2.

## 47.3.0 (2026-11-26)

`dream:spark` talks your idea through the way a curious colleague would, and
builds the requirements specification around stories. Instead of working down a
checklist, it lets the conversation set the order, and makes sure that by the
end it has covered why you want the change, the stories of how you see it
working, from the happy paths to what should happen when someone makes a mistake
or something fails, and the constraints a solution must work within. It leaves
constraints until the idea has taken shape, unless you raise them. The
specification it writes has four headings: "What do I want and why?", "How do I
see it working?", "What limits this?" and "What's still open?". Each story gives
its goal, its steps and its outcome. Spark also reads any documented
requirements your repository keeps, and says which ones the idea extends or
changes. ([#1116](https://github.com/alimanfoo/dream/pull/1116))

`dream:trace` keeps its tour to the code relevant to your change: its opening
story covers that code, and every stop is a component or mechanism the change
will touch or depend on. ([#1115](https://github.com/alimanfoo/dream/pull/1115))

`dream:big` keeps its turn output brief, since you follow the parent issue and
the stages' pull requests rather than the session.
([#1114](https://github.com/alimanfoo/dream/pull/1114))

This release renames and removes no name in
[the interface](compatibility.md#the-interface).

## 47.2.0 (2026-11-25)

`dream:smith` and `dream:less` start by running one shared boot sequence, with
its steps lettered A to I, and then adopt their engineering principles: smith
loads the coherent coding guide, and less follows its short summary. Smith now
loads the guide after opening the session PR, not before it orients to the
repository. Neither skill now rereads its session rules after the conversation
is summarised. The steps after the boot are renumbered, and "Handle what the
user posts" is now "Handle user posts".
([#1111](https://github.com/alimanfoo/dream/pull/1111))

This release renames and removes no name in
[the interface](compatibility.md#the-interface).

## 47.1.0 (2026-11-25)

`dream:weave` now works out the solution in design models chosen to suit it,
such as a component model with its interfaces, a data model, a lifecycle or an
algorithm. Once the what-ifs stop changing the design, you and the agent choose
the models, sketch each one, and walk the use case that motivates the work
through them, developing the models at each step. You then test them with the
other use cases, their errors and faults, and a failure of each assumption the
design rests on. The design specification it writes presents the chosen models
and the walk of the motivating use case, so its headings change.
([#1105](https://github.com/alimanfoo/dream/pull/1105))

`dream:less` now does what `dream:smith` does in the steps they share: it
orients to the whole repository, looks for all of its tests and checks, not only
the test command, checks the issue against the code as it is now, and posts the
session input as the first comment on its pull request. The two skills share the
text of these steps, and number their steps with the same names.
([#1107](https://github.com/alimanfoo/dream/pull/1107))

The skills use the terms that dream's concepts page defines, such as
"requirements specification" for a requirements brief, "roadmap" for a campaign
plan and "change type" for a session type. Two step names change with them:
"Name the change type" in `dream:smith` and `dream:less`, and "Read the roadmap"
in `dream:big`. ([#1106](https://github.com/alimanfoo/dream/pull/1106))

This release renames and removes no name in
[the interface](compatibility.md#the-interface).

## 47.0.0 (2026-11-24)

`dream:plain-english` is removed, with the Plain English guide that it loaded.
The guide simplified prose at the cost of technical accuracy.
([#1095](https://github.com/alimanfoo/dream/pull/1095))

`dream:big` no longer stops all merging while it waits for your answer to a
question. It holds back only the stages the question bears on, and every stage
when it can't tell which.
([#1099](https://github.com/alimanfoo/dream/pull/1099))

`dream:sift` no longer offers a third option that leads to the same outcome as
one of the other two. ([#1096](https://github.com/alimanfoo/dream/pull/1096))

Comments and pull request descriptions that the skills post on GitHub keep their
line breaks, instead of showing `\n` where a new line belongs.
([#1097](https://github.com/alimanfoo/dream/pull/1097))

Every skill's description, which your agent harness lists for the agent, is in
the third person, and says to use the skill only when it is explicitly invoked.
([#1100](https://github.com/alimanfoo/dream/pull/1100))

This release removes one name from
[the interface](compatibility.md#the-interface): the skill
`dream:plain-english`, which nothing replaces.

## 46.5.0 (2026-11-20)

This is the first release made by dream's release process. Until now, every
change merged to main reached you at once, and each one changed the version.
From this release on, the marketplace installs a tagged release of dream, not
the latest commit on main. Changes reach you only when a release is made, and
the version changes only at a release. Claude Code installs a new release when
you update the plugin, and Codex at your next session.
([#1081](https://github.com/alimanfoo/dream/pull/1081))

If smith's banner still shows 46.4.0 or earlier after you update the plugin
under Claude Code, or start a new session under Codex, remove the plugin and
install it again with the commands on [the home page](index.md#install).

This release renames and removes no name in
[the interface](compatibility.md#the-interface).
