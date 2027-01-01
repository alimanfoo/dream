---
title: dream
template: home.html
hide:
  - navigation
  - toc
headline: Skills for building software with coding agents
lede:
  Give a coding agent a task and get back a pull request that's been planned,
  built and reviewed. Or work through the requirements and design with it first.
  It does make mistakes, so read the pull request before you merge it.
---

## Install

```bash title="Claude Code"
claude plugin marketplace add alimanfoo/marketplace
claude plugin install dream@alimanfoo
```

```bash title="Codex"
codex plugin marketplace add alimanfoo/marketplace
codex plugin add dream@alimanfoo
codex plugin add scena@alimanfoo
```

Claude Code installs scena, which `/dream:sift` needs, with dream. Codex needs
it installed separately. If you installed dream as `dream@dream`, first follow
[Moving from the old marketplaces](https://github.com/alimanfoo/marketplace#moving-from-the-old-marketplaces).

Call a skill by name, with a leading slash under Claude Code and a `$` under
Codex: `/dream:smith` or `$dream:smith`.

Most skills work with GitHub issues and pull requests. For those, install `gh`
2.94.0 or later and sign in.

## Decide what to build

With these skills, an agent works with you on the thinking that comes before
code, one decision or question at a time. When you triage issues, it records
each decision on the issue. With the other skills, it ends by writing a
specification, and offers to put it on a pull request where you can comment on
any line.

| Skill          | What it does                                                                                              |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| `/dream:sift`  | Triages GitHub issues with you and records each decision.                                                 |
| `/dream:spark` | Interviews you about an idea and how you see it working, then writes a requirements specification.        |
| `/dream:trace` | Explores code relevant to your change with you, and writes a reading guide to it.                         |
| `/dream:weave` | Works out a solution with you, as design models tested against use cases.                                 |
| `/dream:quest` | Breaks a design specification into a roadmap of pull requests, with each issue blocked only by its needs. |

Run `/dream:sift` to work through a repository's issue queue. Run the
specification skills in order on a large piece of work, or run the one you need.
Each specification skill takes an issue, a file or free text, so you can point
it at what the one before it wrote.

## Investigate an issue

With this skill, an agent answers your questions about an issue before anyone
implements it, such as whether a bug is real or a design would hold up. It runs
under [dreamcatcher](#run-skills-from-labelled-issues), so you ask in a comment
on the issue and the agent answers there.

| Skill          | What it does                                                              |
| -------------- | ------------------------------------------------------------------------- |
| `/dream:scout` | Answers your questions about an issue from the code, and changes nothing. |

## Implement a change

With these skills, an agent carries a task to a pull request on its own. It
opens the pull request as a draft before it touches any code. Follow its work
there, and answer anything it asks you.

| Skill          | What it does                                                             |
| -------------- | ------------------------------------------------------------------------ |
| `/dream:smith` | Plans a well-specified task, builds it one commit at a time, reviews it. |
| `/dream:less`  | Builds a relatively easy change, with no plan and one review.            |

Name the task as an argument: an issue such as `GH123`, or free text. Without an
argument, the agent takes the issue numbers in the branch name.

## Lead a campaign

With this skill, an agent leads a large piece of work that's divided into the
sub-issues of one parent issue. It runs under
[dreamcatcher](#run-skills-from-labelled-issues), which starts another agent on
each sub-issue. You talk to the lead agent on the campaign's pull request, then
review and merge that when it's ready.

| Skill        | What it does                                                                           |
| ------------ | -------------------------------------------------------------------------------------- |
| `/dream:big` | Coordinates the sub-issues, and merges their pull requests into one for you to review. |

## Review a change

Each review reads the branch against its open pull request's base, or against
the repository's default branch when there is no pull request. You can give it a
git range or a path instead. With `/dream:smith` and `/dream:big`, the agent
runs the code and coherence reviews, then a simplification review, before it
marks a pull request ready. With `/dream:less`, one subagent reviews the change.
You can also run the review skills yourself.

If your repository has a guide to reviewing pull requests, `/dream:code-review`
follows it. Say where it is in your `AGENTS.md` or `CLAUDE.md`. The skill uses
three subagents, each looking for something different. You can ask for another
number.

| Skill                     | What it looks for                                                         |
| ------------------------- | ------------------------------------------------------------------------- |
| `/dream:coherence-review` | Root causes, duplicated facts, weak boundaries, and unnecessary code.     |
| `/dream:code-review`      | Correctness bugs, and the other problems that matter most for the change. |
| `/dream:precedent-review` | What you would catch, learned from your own past review comments.         |

## Support the work

| Skill                    | What it does                                                                 |
| ------------------------ | ---------------------------------------------------------------------------- |
| `/dream:plan`            | Creates an implementation plan for one pull request, a commit per step.      |
| `/dream:coherent-coding` | Loads the coherent coding guide, for the agent to code to.                   |
| `/dream:agent-mechanics` | Loads a guide to how coding agents work, for building systems that use them. |

## Run skills from labelled issues

[dreamcatcher](https://alimanfoo.github.io/dreamcatcher/) runs some of the
skills for you, with no session to watch. Label a GitHub issue, and dreamcatcher
starts an agent on it in a worktree of its own, with several agents at a time.
You talk to each agent on GitHub. Reply on its pull request or issue, and
dreamcatcher passes your reply to the agent. dreamcatcher also wakes the agent
when the pull request falls behind its base or conflicts with it, or when a
check fails, so the agent can fix it on its own. When you merge or close the
pull request, dreamcatcher gives the agent a last round to wrap up.

dreamcatcher runs `/dream:smith` and `/dream:less` as assignments,
`/dream:scout` as a conversation and `/dream:big` as a campaign.

`dreamcatcher init` installs this plugin, and routes a label to each skill.
Follow the
[dreamcatcher tutorial](https://alimanfoo.github.io/dreamcatcher/tutorial/) for
a first run.

## If something goes wrong

Start each session in an automatic permissions mode, so that most permissions
are handled for you.

```bash title="Claude Code"
claude --permission-mode auto
```

```bash title="Codex"
codex --approve-for-me
```

With `/dream:smith` and `/dream:less`, the agent prints the plugin version as it
starts. Quote that version when you
[raise an issue](https://github.com/alimanfoo/dream/issues).
