# Release

A release of dream is a commit on main, tagged `v<version>`, whose
`plugins/dream/.codex-plugin/plugin.json` sets the plugin's `version` and whose
[changelog](../changelog.md) has a section for that version. A GitHub release is
published from the tag. Users install dream from the marketplace in
[`alimanfoo/marketplace`](https://github.com/alimanfoo/marketplace), whose entry
for dream names the tagged commit of a release by its `sha`. Both agent
harnesses install the commit that the entry names, so a release reaches no user
until the entry names it.

A release takes two pull requests: the release pull request in dream, which
completes the changelog and sets the version, and whose merge commit is the one
that is tagged, and then one in `alimanfoo/marketplace` that sets dream's `sha`
to that commit.

A coding agent runs each release in a harness session with the user, when the
user asks for one. dreamcatcher does not run releases. The agent performs every
step in order, including the tag, the GitHub release and the marketplace pull
request, which follow the merge of the release pull request.

The last release is the one with the highest `v<version>` tag, and the steps
compare main against that tag.

The release pull request's branch starts from the current main, and every step
before the merge in step 7 that changes the repository commits to it.

## 1. Choose the version

The changes in a release are the pull requests merged into main since the last
release's tag. List their merge commits, and read each pull request's
description and diff:

```bash
git log --merges --first-parent --oneline v<last>..HEAD
```

The version's increment is the highest that any of them calls for, under the
rules in [Versions](../compatibility.md#versions) on the compatibility page. A
change to the interface that the page defines calls for a major increment, and a
change to what a skill does calls for a minor or patch increment. Compare each
part of the interface with the last release directly, as well as through the
descriptions, so that no major change is missed. The skill names, which are the
`name` fields in the skills' frontmatter, differ wherever this prints a line:

```bash
diff <(git grep -h '^name:' v<last> -- 'plugins/dream/skills/*/SKILL.md' | sort) \
     <(git grep -h '^name:' HEAD -- 'plugins/dream/skills/*/SKILL.md' | sort)
```

The plugin's name, the version of dreamcatcher's agent contract and the agent
harnesses are in these files:

```bash
git diff v<last> HEAD -- plugins/dream/.codex-plugin/plugin.json docs/compatibility.md
```

## 2. Run the consistency review

The consistency review reads the plugin and the documentation, as
[the quality standard](quality-standard.md) defines them, for statements that
contradict each other. A finding is a pair of statements about one concept that
cannot both be true, each quoted with its file and heading. A difference in
wording between statements that agree is not a finding.

The review also reads `dream:smith`, `dream:less`, `dream:big` and `dream:scout`
against the version of dreamcatcher's agent contract that
[the compatibility page](../compatibility.md#dreamcatchers-contract) names, each
under the role that the page gives it. A finding is a requirement that the
contract places on a skill of that role and the skill does not meet, quoted from
the contract.

Fix each finding whose fix is small enough to review in the release pull
request. The rest are filed in step 5.

## 3. Measure against the quality standard

Measure every quality criterion in [the quality standard](quality-standard.md),
and replace `docs/development/quality-measurements.md` with the results, as the
quality standard's [Measurement](quality-standard.md#measurement) section
describes. A shortfall is a measure that does not meet its criterion's target.

## 4. Run the issue sweep

The issue sweep brings the open issues up to date with the plugin and its
documents. It changes issues on GitHub, not the release branch.

Search the open issues for each of the
[deprecated terms](vocabulary.md#deprecated-terms) in the vocabulary, such as
"host". A deprecated term is a finding only where it names the concept that it
is deprecated for. Edit each issue that uses one so that it uses the concept's
term. Close each issue that asks for work already done on main, concerns a skill
the plugin no longer has, or asks for behaviour that a story excludes, with a
comment that gives the reason.

## 5. File the findings

File an issue for each finding from step 2 that the release pull request does
not fix, and for each shortfall from step 3, unless an open issue already
reports it. Findings and shortfalls do not hold a release back. A failing check
does: the release pull request merges only when every pre-commit hook and every
required CI check passes on it.

## 6. Complete the changelog and set the version

Check the changelog's entries under "Unreleased" against the pull requests read
in step 1. If a change that a user would notice has no entry, add one, by the
rules in [Keep a Changelog](practices.md#keep-a-changelog). Correct any entry
that a later pull request has made wrong. Then replace the heading "Unreleased"
with the version and the date of the release, in the form
`## <version> - <yyyy-mm-dd>`.

Set `version` in `plugins/dream/.codex-plugin/plugin.json`, which
`plugins/dream/.claude-plugin/plugin.json` links to. Both agent harnesses detect
an update by a change in this field. Claude Code replaces its cached copy of a
plugin only when the version it computes, which is this field when it is set,
differs from the installed version. Codex reinstalls a plugin only when its
version changes. The version in `pyproject.toml` is a placeholder that `uv`
requires, and never changes.

## 7. Merge, tag and publish

Open the release pull request and merge it with a merge commit. Tag that merge
commit `v<version>`, push the tag, and publish a GitHub release from the tag,
with the changelog section as its notes, followed by the list of pull requests
that GitHub generates.

## 8. Pin the release in the marketplace

Clone `alimanfoo/marketplace` into a temporary directory, and from there open a
pull request that pins the release, as its README's
[Pinning a release](https://github.com/alimanfoo/marketplace#pinning-a-release)
describes. Merge it when its checks pass. Until it merges, the entry names the
last release, and no user receives the new one. Once it merges, Codex installs
the release at a user's next session, and Claude Code installs it when the
plugin is next updated.
