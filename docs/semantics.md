# Semantics

This page sets out dream's common language: the terms for the software, its
purpose and the domain it is used in, and what each term means. Everything else
builds on it. The code, the documentation, the skills, the specifications and
the issues use its terms with its meanings. A change that needs a new term, or a
new meaning for one, updates this page in the same pull request. Where anything
else disagrees with this page, it is wrong and is corrected to match.

Each term has its own entry, which uses only terms defined before it.
[Replaced words](#replaced-words), at the end of the page, lists the words that
each term replaces. A replaced word is not used for its term's concept.

This page names the things dream deals with and says what the words mean. Most
of them belong to the domain that dream works in: agent harnesses, skills,
issues, pull requests and specifications.

## Definitions

### Agent harness

An **agent harness** is a program that calls a language model in a loop to work
on software. Each time it calls the model, the model's output can ask for a
tool, such as reading a file, running a command or editing code. The agent
harness runs the tool and calls the model again. Claude Code and Codex are agent
harnesses.

### Coding agent

A **coding agent** is a language model and the agent harness that calls it,
working together. The model decides which tool comes next, and the agent harness
acts on it.

### Context

A coding agent's **context** is the sequence of tokens from which its language
model generates its next output. It includes every earlier input to the model
and every output from it. The agent harness builds it.

### Compaction

**Compaction** is an operation that replaces earlier parts of a coding agent's
context with a summary of them.

### Skill

A **skill** is a folder of instructions or information that an agent harness
gives its coding agent. Its one required file, `SKILL.md`, holds a name, a
description and a body. From the start, the agent harness lists the available
skills in the agent's context, by name and, within a size limit, by description.
The body enters the context only when the skill is invoked, by a person or by
the agent itself. The folder can also bundle scripts and other files, which
enter the context only when the agent reads them or receives a script's output.

### User

The **user** is the person who gives a coding agent its input, and on whose
behalf the agent works.

### Harness session

A **harness session** is one conversation between a user and a coding agent, run
by an agent harness, with a context of its own.

### Turn

A **turn** is a coding agent's whole response to one input, from when the input
arrives until the agent answers without asking for another tool. A harness
session is a sequence of turns.

### Subagent

A **subagent** is a coding agent that another coding agent starts inside its
harness session to do a delegated task. It has a context of its own, and its
final output returns to the agent that started it. A subagent starts either
fresh, without its parent's conversation history, or as a **fork**, with a copy
of that history.

### Subagent file

A **subagent file** is a Markdown file that defines a kind of subagent. Its
frontmatter holds a name and a description, and its body holds the instructions
the subagent starts from.

### Plugin

A **plugin** is a directory of components, such as skills, subagent files and
hooks, that an agent harness installs and loads as one unit. It has a name,
usually given in its manifest, which the harness uses as a prefix for the names
of the plugin's skills.

### Repository

A **repository** is the git repository that a coding agent works in.

### Issue

An **issue** is a GitHub issue on the repository. It can record anything worth
tracking, such as a bug, a maintenance chore, a small enhancement or an epic
describing a major new feature.

### Sub-issue and parent issue

A **sub-issue** is an issue that GitHub links beneath another issue, its
**parent issue**. A parent issue can have many sub-issues, and a sub-issue can
be a parent issue in turn.

### Pull request

A **pull request** is a GitHub pull request on the repository: a proposal to
merge the changes on one branch into another, where the changes can be reviewed
and discussed before they merge.

### Default branch and base branch

The **default branch** is the branch on GitHub that a new pull request merges
into unless another is chosen. A pull request's **base branch** is the branch it
would merge into.

### Implementation plan and implementation step

An **implementation plan** is an ordered list of **implementation steps** that
delivers a change in one pull request. Each implementation step is one idea and
one commit.

### Review and finding

A **review** is a reading of a change, or of code or documents, that reports
each way the work could be better as a **finding**. A finding is one claim about
the work read, with the evidence for it. For example, a finding can name a bug,
a simpler form, a fact kept in two places, something a reader is missing, or a
departure from the repository's instructions.

### Review lens

A **review lens** is one narrow question that a review asks of the work it
reads. For example, whether a change introduces races, or whether each fact has
one home.

### Specification and specification folder

A **specification** is a document in the repository that records thinking about
a piece of work before it is built. For example, a requirements specification, a
reading guide, a design specification or a roadmap. The specifications for one
piece of work are kept together in a **specification folder**.

### Requirements specification

A **requirements specification** describes what the user wants and why, without
a solution. It records the motivation, the stories of how the user sees things
working, the constraints a solution must work within, and what is still open.

### Reading guide

A **reading guide** is a specification that leads a reader through the existing
code behind a piece of work. It recommends what to read and in what order, gives
the background that makes the code make sense, and names the code's awkward
parts.

### Design specification

A **design specification** describes a solution: how the software in the
repository will meet a set of requirements, in enough detail to plan its
implementation. It may present the solution using design models, such as a
component model with its interfaces, a data model, a lifecycle or an algorithm.
It may also say which parts of the existing software the solution changes or
removes, which alternatives were rejected and why, and which questions remain
open.

### Roadmap and stage

A **roadmap** is a specification that breaks a piece of work too large for one
pull request into ordered **stages**, each delivered by one pull request. It
describes what each stage will deliver, how to tell it is done, what it leaves
for later, and which earlier stages it needs.

### Issue triage and triage outcome

**Issue triage** is deciding what should happen next to an issue. The decision
is its **triage outcome**: the issue needs information, needs discussion, is
ready to implement, waits on something outside the repository, or is closed.

### Change type

A **change type** says what kind of change some work makes. An **enhancement**
adds a capability that doesn't exist yet. **Maintenance** improves coherence,
naming or structure, without changing behaviour. A **bug fix** repairs incorrect
behaviour.

### dreamcatcher

**dreamcatcher** is a program that dispatches coding agents to work autonomously
on a repository's issues, with the user steering them from GitHub. Some of
dream's skills are designed to be compatible with it, so dreamcatcher can use
them to drive and direct that work. Words for what dreamcatcher does, such as
dispatch label, dispatch route, agent assignment, issue conversation, campaign
and agent round, mean what
[dreamcatcher's semantics page](https://alimanfoo.github.io/dreamcatcher/semantics/)
says they mean.

## Replaced words

Each item names a term and the words it replaces.

- This page: "concepts page".
- [Agent harness](#agent-harness): "host".
- [Subagent file](#subagent-file): "agent prompt", "named agent".
- [Sub-issue and parent issue](#sub-issue-and-parent-issue): "child", "child
  issue".
- [Implementation plan and implementation step](#implementation-plan-and-implementation-step):
  "task", for an implementation step.
- [Specification and specification folder](#specification-and-specification-folder):
  "spec", for a specification.
- [Requirements specification](#requirements-specification): "requirements
  brief", "brief".
- [Design specification](#design-specification): "design", for a design
  specification.
- [Roadmap and stage](#roadmap-and-stage): "plan" and "campaign plan", for a
  roadmap.
- [Change type](#change-type): "issue type", "session type", "category".
