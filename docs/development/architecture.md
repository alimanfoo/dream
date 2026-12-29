# Architecture

This page says what the plugin, in `plugins/dream/`, is made of, and which parts
can depend on which. One part depends on another if it tells an agent to read,
run or launch it. Just mentioning a skill, say to explain where a specification
came from, doesn't count.

You won't find a list of every dependency here, because you can see those in the
files. Nothing checks these rules automatically either, so look out for them in
review. If you need a dependency that they don't allow, change the rule in the
same pull request, and say why.

## Skills

Each skill has a folder in `skills/`. An agent starts from its `SKILL.md`, and
no other skill uses anything else in the folder. There are six groups of skills:

| Group                    | Skills                                          | What they're for                                                         |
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

So the Decide skills don't run each other, for example. The user takes the
specification or the issues from one to the next.

## Shared files

These are at the root of the plugin. There are two kinds.

**Shared instruction files** hold steps that several skills have in common. They
are `assignment-boot.md`, `pull-request-handoff.md`, `collect.md` and
`specification-files.md`. Each one can depend on anything that all the skills
using it can depend on. For example, only `dream:smith` and `dream:big` use
`pull-request-handoff.md`, and both can depend on the review skills, so it can
too.

**Shared reference files** hold rules, facts or guidance that any skill might
need. They are `coherent-coding.md`, `github-text.md`, `branch-bases.md`,
`subagent-waiting.md` and `agent-written-marks.json`. They don't depend on
anything else in the plugin.

## Subagent files

Each file in `agents/` tells one kind of subagent what to do. There are two,
`code-review-lens.md` and `precedent-reviewer.md`. They don't depend on anything
else in the plugin either.

## Manifest

`.codex-plugin/plugin.json` is what an agent harness reads to load the plugin.
It has the plugin's name and version, and names the other plugins that dream
needs. `.claude-plugin/plugin.json` is just a link to it.

## Outside the plugin

- **[dreamcatcher's agent contract](https://alimanfoo.github.io/dreamcatcher/contract/).**
  dreamcatcher only runs Investigate, Implement and Lead skills, so they're the
  only ones that have to meet it.
  [The compatibility page](../compatibility.md#dreamcatchers-contract) says
  which version they meet, and what each one runs as.
- **[scena](https://alimanfoo.github.io/scena/).** Only `dream:sift` needs this
  plugin, to play its prompt.
