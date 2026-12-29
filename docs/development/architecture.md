# Architecture

This page says what the plugin, in `plugins/dream/`, is made of, and which of
its parts may depend on which. A part depends on another if an agent that
follows the first is told to read, run or launch the second. Naming a skill for
another reason, such as to say where a specification came from, doesn't count.

The page gives rules, and doesn't list every dependency, because the files show
those themselves. If you need a dependency that the rules don't allow, change
the rule in the same pull request, and say why.

## Skills

Each skill is a folder in `skills/`. Its `SKILL.md` is where an agent starts,
and any other file in the folder belongs to that skill alone. Each skill is in
one of six groups, by what it's for:

| Group                    | Skills                                          | What it's responsible for                                          |
| ------------------------ | ----------------------------------------------- | ------------------------------------------------------------------ |
| **Decide** what to build | sift, spark, trace, weave, quest                | Working with the user on what to build, before any code is written |
| **Investigate** an issue | scout                                           | Answering the user's questions about an issue                      |
| **Implement** a change   | smith, less                                     | Taking one change to a pull request that's ready for review        |
| **Lead** a campaign      | big                                             | Taking a parent issue to one pull request, through its sub-issues  |
| **Review** a change      | code-review, coherence-review, precedent-review | Finding what's wrong with a change                                 |
| **Support** the work     | plan, coherent-coding, agent-mechanics          | Giving an agent a plan or a guide to work from                     |

- **Any skill** may depend on the [shared files](#shared-files).
- **Implement and Lead skills** may depend on Review and Support skills. No
  other skill may depend on a skill.
- **Review skills** may depend on the [subagent files](#subagent-files). No
  other skill may.

Decide skills hand work on through specifications and issues instead.

## Shared files

These are at the root of the plugin, and are of two kinds.

**Shared instruction files** each hold part of a procedure that several skills
have in common: `assignment-boot.md`, `pull-request-handoff.md`, `collect.md`
and `specification-files.md`. One may depend on whatever all the skills that
follow it may depend on. For example, `pull-request-handoff.md` may depend on
the review skills, because only `dream:smith` and `dream:big` follow it.

**Shared reference files** each hold rules, facts or guidance that any skill may
need: `coherent-coding.md`, `github-text.md`, `branch-bases.md`,
`subagent-waiting.md` and `agent-written-marks.json`. They depend on nothing
else in the plugin.

## Subagent files

Each file in `agents/` holds the instructions for one kind of subagent:
`code-review-lens.md` and `precedent-reviewer.md`. They depend on nothing else
in the plugin.

## Manifest

An agent harness reads `.codex-plugin/plugin.json` to load the plugin.
`.claude-plugin/plugin.json` is a link to it. It holds the plugin's name and
version, and names the other plugins that dream needs.

## Outside the plugin

- **[dreamcatcher's agent contract](https://alimanfoo.github.io/dreamcatcher/contract/).**
  Only Investigate, Implement and Lead skills may depend on it: Investigate
  skills run as conversations, Implement skills as assignments and Lead skills
  as campaigns.
  [The compatibility page](../compatibility.md#dreamcatchers-contract) says
  which version they meet.
- **[scena](https://alimanfoo.github.io/scena/).** Only `dream:sift` depends on
  this plugin, to play its prompt.
