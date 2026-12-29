# Development practices

Every change to dream follows these practices. This document is dream's
statement of practices: it lists each practice that dream follows, and links to
where each is stated. Read it before any other developer document.

Some of the practices are taken from
[Igata](https://github.com/alimanfoo/igata/tree/v0.6.0), version 0.6.0. dream
adopts each of those with its recommendations, except where a change is stated
here with its reason. The rest are dream's own.

dream leaves out one of Igata's practices,
[Test Your Product](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/test-your-product.md).
Its product is prompts, and most of its skills work over many turns, so evals
would cost too much to be practical.

## State Your Development Practices

This document adopts Igata's
[State Your Development Practices](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/state-your-development-practices.md)
practice.

## Define Documentation Conventions

[The documentation guide](documentation.md) says where each kind of document is
kept, how it is written and which documents are maintained. It adapts Igata's
[Define Documentation Conventions](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/define-documentation-conventions.md)
practice:

- **Requirement 2**, to write each document in its register. Some of the
  developer documentation is stiffer than the guide asks.
  [Issue 1174](https://github.com/alimanfoo/dream/issues/1174) is to put that
  right.
- **Recommendation 2**, to keep developer documentation in `docs/development/`.
  The records of planned work are developer documentation, but are kept in
  `specs/`. They do not describe dream as it is, and their place shows that.

## State Your Purpose

[The purpose](purpose.md) says what problem dream addresses, and what it aims to
achieve. It adopts Igata's
[State Your Purpose](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/state-your-purpose.md)
practice.

## Define Your Product

[The product](product.md) says what dream is, who uses it and which parts of the
repository make it. It adopts Igata's
[Define Your Product](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/define-your-product.md)
practice.

## State Your Principles

[The principles](principles.md) guide how we design and develop dream. They
adapt Igata's
[State Your Principles](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/state-your-principles.md)
practice:

- **Requirement 2**, to say when a change departs from a principle, and why.
  dream doesn't ask for this, because its principles are weighed against each
  other, not kept or broken.
  [Igata's issue 93](https://github.com/alimanfoo/igata/issues/93) proposes to
  drop the requirement.

## Describe Product Behaviour

[The stories](behaviour.md) describe what dream is meant to do for its users.
Behaviour of the plugin that contradicts a story is a defect. The stories adapt
Igata's
[Describe Product Behaviour](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/describe-product-behaviour.md)
practice:

- **Recommendation 2**, to leave out implementation details. The stories say
  which work a coding agent gives to subagents, and what `dream:less` leaves out
  that `dream:smith` does. Both tell a user how thoroughly the work is done and
  checked, which is much of what a skill offers them.
- **Recommendation 3**, to describe the user errors and external faults that are
  expected. The stories say little about either.
  [Issue 1153](https://github.com/alimanfoo/dream/issues/1153) is to add them,
  together with dreamcatcher's.

## Keep a Vocabulary

[The vocabulary](vocabulary.md) defines the concepts of dream's domain and the
terms for them. It adapts Igata's
[Keep a Vocabulary](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/keep-a-vocabulary.md)
practice:

- **Requirement 5**, to use the vocabulary's terms. Much of the plugin and the
  documentation still shortens five of them, such as "agent harness" to
  "harness". New text writes them in full, and
  [issue 1171](https://github.com/alimanfoo/dream/issues/1171) is to correct the
  rest.

## Define an Agent Boot Sequence

[`AGENTS.md`](https://github.com/alimanfoo/dream/blob/main/AGENTS.md#boot-sequence)
states the steps that a coding agent takes at the start of each harness session,
and again after its context is compacted. It adopts Igata's
[Define an Agent Boot Sequence](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/define-an-agent-boot-sequence.md)
practice.

The steps leave out three of the maintained developer documents, because only
one task needs each: the [release checklist](release.md) and the
[quality measurements](measurements.md), for a release, and the
[sources for the guide to agent mechanics](agent-mechanics-sources.md), for a
change to that guide.

## Add Automated Checks

[The checks page](checks.md) says where dream's automated checks are defined,
when they run and what stops them being bypassed. It adopts Igata's
[Add Automated Checks](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/add-automated-checks.md)
practice.

## Document Your Release Process

[The release checklist](release.md) says how a release of dream is made. It
adopts Igata's
[Document Your Release Process](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/document-your-release-process.md)
practice. Make a release only when the user asks for one.

## Keep a Changelog

[The changelog](../changelog.md) records each change to dream that a user would
notice. It adopts Igata's
[Keep a Changelog](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/keep-a-changelog.md)
practice. The sections up to 48.3.1 were written before it, and stay as they
are.

If your pull request changes something that a user would notice, add an entry
for it under "Unreleased", which comes first, and under the heading for its
kind: Added, Changed, Deprecated, Removed, Fixed or Security. Add the section or
the heading if it isn't there. Write for someone who uses dream: say what's
different for them, and what they need to do about it, if anything. If the
change renames or removes a name in
[the interface](../compatibility.md#the-interface), give the name and what
replaces it.

## State Your Compatibility Policy

[The compatibility page](../compatibility.md) defines dream's interface, which
is what stays the same from one release to the next. It also says which changes
are breaking, and how a release's version follows from its changes. It adopts
Igata's
[State Your Compatibility Policy](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/state-your-compatibility-policy.md)
practice.

## Keep a Navigation Index

[uncoded](https://alimanfoo.github.io/uncoded/) generates an index of dream's
code and documentation. The
[boot sequence](https://github.com/alimanfoo/dream/blob/main/AGENTS.md#boot-sequence)
updates it, and loads the two skills that tell a coding agent how to use it and
keep it up to date. This adopts Igata's
[Keep a Navigation Index](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/keep-a-navigation-index.md)
practice.

The index leaves out `specs/`, because it holds plans and records of work, which
don't describe dream as it is, and `AGENTS.md`, because every harness session
reads it in full.

## Make Changes Visible

Each change starts from an open issue that says what's needed and why, and goes
through a pull request. This adopts Igata's
[Make Changes Visible](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/make-changes-visible.md)
practice.

**Issue first.** Before you start a change, make sure that there's an issue for
it. These need no issue:

- a release;
- an update that Dependabot opens;
- a trivial correction that changes no meaning, such as a typing error or a
  broken link.

**Pull request.** Open it as a draft, as early as you can. Link each issue that
it addresses, and say which of them it resolves. Main is protected, as
[the checks page](checks.md#what-stops-them-being-bypassed) says, so nothing
reaches it any other way.

**Work that needs specifications.** Start from an issue here too. It gives the
problem or opportunity and the rough idea, and leaves the solution open. The
pull request for the specifications addresses that issue but doesn't resolve it,
so write "Part of", not "Closes". When it merges, add a line at the top of the
issue that links to the specification folder. If there's a roadmap, create a
sub-issue for each of its stages beneath the issue.

## Use Issue Types and Templates

[Issue types](issue-types.md) defines the types of issue that dream uses, with
the label and the template for each. When you file an issue, choose its type
from there, use the template for that type and make sure that the issue has the
label. Add no other label unless the user asks for it, because a dispatch label
starts work. This adapts Igata's
[Use Issue Types and Templates](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/use-issue-types-and-templates.md)
practice:

- **Requirement 4**, to give every issue a type and use the template for it. A
  sub-issue needs no label or template. Only its parent issue does.
  [Igata's issue 107](https://github.com/alimanfoo/igata/issues/107) proposes to
  allow this.

## Measure Quality

[The quality standard](quality.md) sets the quality criteria that dream is held
to, with how each is measured, its target and what enforces it. dream is
measured against it before each release, and
[the quality measurements](measurements.md) hold the latest results. This adopts
Igata's
[Measure Quality](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/measure-quality.md)
practice.

The quality standard also holds the definition of done for a pull request.
[The ledger of special cases](special-cases.md) records each special case that
the quality standard allows, with its cause.

## Document Your Architecture

[The architecture](architecture.md) describes the plugin's components, and the
dependencies allowed between them. It adapts Igata's
[Document Your Architecture](https://github.com/alimanfoo/igata/blob/v0.6.0/docs/practices/document-your-architecture.md)
practice:

- **Recommendation 3**, to add automated checks that enforce the architecture.
  dream leaves that to review for now, because a script can't reliably tell a
  skill that another depends on from one that it only mentions.

## Prompt engineering guide

[The prompt engineering guide](prompt-engineering.md) says how to write dream's
prompts, which are its skills, its subagent files and the files that they share.

## Coding style guide

[The coherent coding guide](https://github.com/alimanfoo/dream/blob/main/plugins/dream/coherent-coding.md),
which is part of the plugin, is also dream's own coding style guide. Read it
before you change or review the code in `scripts/`.

## Pull requests

Answer [the definition of done](quality.md#definition-of-done) in every pull
request description, as the quality standard specifies. Keep the rest of the
description short and current: say what the pull request does and why, and leave
line-by-line detail to the diff. Update the description whenever a later commit
changes what the pull request does.

What the pull request changes for a user goes in
[the changelog](#keep-a-changelog). Leave the version alone, because only a
release changes it.

## Maintainer skill

[The maintainer skill](https://github.com/alimanfoo/dream/blob/main/.claude/skills/maintainer/SKILL.md)
states how the user and a coding agent plan features, triage issues, dispatch
work and review it.
