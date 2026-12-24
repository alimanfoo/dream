# Vocabulary

This vocabulary defines the concepts of the domain that dream works in, and
gives each one term. The plugin, the documentation and the issues use these
terms with these meanings. A change that needs a new term, or a new meaning for
one, adds it here.

Where nothing else could be meant, five terms may be shortened: coding agent to
"agent", agent harness to "harness", harness session to "session",
implementation step to "step" and review lens to "lens".

Git's and GitHub's own terms, such as pull request, keep the meanings that they
have there. Words for what dreamcatcher does, such as dispatch label, dispatch
route, agent assignment, issue conversation, campaign and agent round, mean what
[dreamcatcher's concepts page](https://alimanfoo.github.io/dreamcatcher/concepts/)
says they mean.

## agent harness

A program that calls a language model in a loop to work on software, and runs
the tools that the model asks for, such as Claude Code or Codex.

## coding agent

A language model and the agent harness that calls it, working together.

## user

The person who gives a coding agent its input, and on whose behalf it works.

## context

The sequence of tokens from which a coding agent's language model generates its
next output.

## harness session

A conversation between a user and a coding agent, with a context of its own.

## turn

A coding agent's whole response to one input, from when the input arrives until
the agent answers without asking for another tool.

## skill

A folder of instructions or information, described by its `SKILL.md`, that an
agent harness makes available to a coding agent.

## subagent

A coding agent that another coding agent starts within its harness session, to
do a delegated task in a context of its own.

## subagent file

A Markdown file that defines a kind of subagent: its name, its description and
the instructions that it starts from.

## plugin

A directory of components, such as skills and subagent files, that an agent
harness installs and loads as one unit.

## sub-issue

An issue that GitHub links beneath another issue.

## parent issue

An issue that has sub-issues.

## triage outcome

The decision reached on an issue: that it needs information, needs discussion,
is ready to implement, waits on something outside the repository, or is closed.

## change type

The kind of change that some work makes: an enhancement, maintenance or a bug
fix.

## enhancement

A change that adds a capability.

## maintenance

A change that improves coherence, naming or structure, without changing
behaviour.

## bug fix

A change that repairs incorrect behaviour.

## implementation step

A part of a change that is one idea and one commit.

## implementation plan

An ordered list of implementation steps that delivers a change in one pull
request.

## review

A reading of a change, or of code or documents, that reports each way in which
the work could be better.

## finding

One claim that a review makes about the work it reads, with the evidence for it.

## review lens

One narrow question that a review asks of the work it reads, such as whether a
change introduces races.

## specification

A document in the repository that records thinking about a piece of work before
it is built.

## specification folder

The folder that holds the specifications for one piece of work.

## requirements specification

A specification of what the user wants and why, without a solution.

## reading guide

A specification that leads a reader through the existing code behind a piece of
work.

## design specification

A specification of a solution, in enough detail to plan its implementation.

## stage

One of the ordered parts into which a large piece of work is divided, each
delivered by one pull request.

## roadmap

A specification that divides a piece of work into stages.

## Deprecated terms

Each is deprecated only for the concept whose term is given.

| Deprecated                         | Use instead                |
| ---------------------------------- | -------------------------- |
| host                               | agent harness              |
| agent prompt, named agent          | subagent file              |
| child, child issue                 | sub-issue                  |
| issue type, session type, category | change type                |
| task                               | implementation step        |
| spec                               | specification              |
| brief, requirements brief          | requirements specification |
| design                             | design specification       |
| campaign plan, plan                | roadmap                    |
