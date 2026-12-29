# Architecture

This page describes the components of the plugin, in `plugins/dream/`, and the
dependencies allowed between them. One component depends on another if it tells
an agent to read, run or launch it. A mention doesn't count, such as
`dream:weave` saying that a specification might have come from `dream:spark`.

The page doesn't list the actual dependencies, because you can see those in the
files. Nothing enforces the rules automatically, so check them in review. If you
need a dependency that they don't allow, change the rule in the same pull
request and say why.

## Skills

Each skill has its own folder in `skills/`, with `SKILL.md` as its entry point.
Nothing in the folder is shared with other skills. The skills fall into six
groups:

| Group                    | Skills                                          | Responsibility                                                           |
| ------------------------ | ----------------------------------------------- | ------------------------------------------------------------------------ |
| **Decide** what to build | sift, spark, trace, weave, quest                | Working out with the user what to build, before anyone writes code       |
| **Investigate** an issue | scout                                           | Answering the user's questions about an issue                            |
| **Implement** a change   | smith, less                                     | Taking a change to a pull request that's ready for review                |
| **Lead** a campaign      | big                                             | Taking a parent issue to a single pull request, by way of its sub-issues |
| **Review** a change      | code-review, coherence-review, precedent-review | Finding ways to improve a change                                         |
| **Support** the work     | plan, coherent-coding, agent-mechanics          | Giving an agent a plan or a guide to work from                           |

- Any skill can depend on the [shared files](#shared-files) and the
  [subagent files](#subagent-files).
- Only Implement and Lead skills can depend on other skills, and only on Review
  and Support skills.

So a Decide skill never runs another Decide skill, for example. The user passes
the specification or the issues from one to the next.

## Shared files

These live at the root of the plugin. There are two kinds.

**Shared instruction files** hold steps common to several skills:
`assignment-boot.md`, `pull-request-handoff.md`, `collect.md` and
`specification-files.md`. Each can depend on anything that every skill using it
can depend on. For example, `pull-request-handoff.md` can depend on the review
skills, because only `dream:smith` and `dream:big` use it.

**Shared reference files** hold rules, facts or guidance that any skill might
need: `coherent-coding.md`, `github-text.md`, `branch-bases.md`,
`subagent-waiting.md` and `agent-written-marks.json`. They have no dependencies
within the plugin.

## Subagent files

Each file in `agents/` defines one kind of subagent: `code-review-lens.md` and
`precedent-reviewer.md`. They have no dependencies within the plugin either.

## Manifest

An agent harness loads the plugin from `.codex-plugin/plugin.json`, which sets
its name and version, and declares its dependencies on other plugins.
`.claude-plugin/plugin.json` is a symlink to it.

## External dependencies

- **[dreamcatcher's agent contract](https://alimanfoo.github.io/dreamcatcher/contract/).**
  Only Investigate, Implement and Lead skills run under dreamcatcher, so only
  they have to meet its contract.
  [The compatibility page](../compatibility.md#dreamcatchers-contract) gives the
  version, and each skill's role under it.
- **[scena](https://alimanfoo.github.io/scena/).** Only `dream:sift` depends on
  this plugin, which plays its prompt.
