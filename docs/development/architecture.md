# Architecture

This page describes the components of the plugin, in `plugins/dream/`, and the
one rule on how they can depend on each other.

## Components

| Component      | Location                                                                          | Responsibility                                                                         | Depends on                                                                    |
| -------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Skills         | `skills/`, with a folder for each                                                 | Telling a coding agent how to do one kind of work, or giving it knowledge to work from | Shared files, subagent files and [some other skills](#skills)                 |
| Shared files   | the root of the plugin                                                            | Holding what more than one skill or subagent file needs                                | Each other, the manifest, and the skills that they tell a coding agent to run |
| Subagent files | `agents/`                                                                         | Telling one kind of subagent what to do                                                | Nothing else in the plugin                                                    |
| Manifest       | `.codex-plugin/plugin.json`, with a symlink to it at `.claude-plugin/plugin.json` | Giving an agent harness the plugin's name, version and dependencies                    | The scena plugin                                                              |

[The compatibility page](../compatibility.md#agent-harnesses) covers the agent
harnesses, scena and dreamcatcher's agent contract, which the plugin depends on.

## Skills

The skills fall into six groups, by purpose:

| Group                    | Skills                                          | Responsibility                                                           |
| ------------------------ | ----------------------------------------------- | ------------------------------------------------------------------------ |
| **Decide** what to build | sift, spark, trace, weave, quest                | Working out with the user what to build, before anyone writes code       |
| **Investigate** an issue | scout                                           | Answering the user's questions about an issue                            |
| **Implement** a change   | smith, less                                     | Taking a change to a pull request that's ready for review                |
| **Lead** a campaign      | big                                             | Taking a parent issue to a single pull request, by way of its sub-issues |
| **Review** a change      | code-review, coherence-review, precedent-review | Finding ways to improve a change                                         |
| **Support** the work     | plan, coherent-coding, agent-mechanics          | Giving a coding agent an implementation plan or a guide to work from     |

Only Implement and Lead skills can have a coding agent run another skill, and
only a Review or Support skill. That includes anything that a skill tells the
agent through a shared file. For example, `pull-request-handoff.md` has it run
the review skills, so only Implement and Lead skills can use it.

Nothing enforces this automatically, so check it in review. If you need an
exception, change the rule in the same pull request and say why.
