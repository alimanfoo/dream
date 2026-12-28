# Compatibility

This page says what dream keeps the same from one release to the next, and how a
release's version number tells you what changed.

## The interface

dream's interface is what users and dreamcatcher rely on to stay the same:

- the plugin's name, `dream`;
- the name of each skill in the plugin, such as `dream:smith`;
- the version of dreamcatcher's agent contract that dream meets;
- the agent harnesses that dream runs on.

These are not part of the interface, because a coding agent reads them, or
because something else defines them:

- the marketplace that offers the plugin, and the install ID it gives the
  plugin, `dream@alimanfoo`. `alimanfoo/marketplace` defines both, and
  [the install commands](index.md#install) name them;
- what a skill tells the coding agent to do;
- a skill's arguments. The one exact form, `GH123`, is defined by dreamcatcher's
  contract;
- how the specification skills hand over to each other. Each starts from
  whatever it is given, and any of them can be skipped;
- the triage outcome labels that `dream:sift` uses. Sift asks the user which
  existing labels to use, or whether to create them, when a repository lacks
  them;
- the `> written by an agent` footer;
- a parent issue, its sub-issues and the links that say which blocks which.
  dreamcatcher gives that graph its meaning. The user can write it directly or
  with `dream:quest`;
- the names of the plugin's subagent files and the paths of its files. Only
  dream's own skills use them.

## Versions

A version has three parts, `major.minor.patch`. A release takes the highest part
that any of its changes calls for.

- **Major**: it makes a breaking change, which is one that renames or removes a
  skill or the plugin, moves to a new version of dreamcatcher's contract, or
  drops an agent harness.
- **Minor**: it adds a skill or an agent harness, or changes what a skill does.
- **Patch**: it makes a skill do what it was meant to, or rewords a skill
  without changing what it does.

## Agent harnesses

dream runs on Claude Code and Codex. Both agent harnesses read the same skill
entry points. dream depends on the scena plugin, which `dream:sift` uses. Claude
Code installs scena with dream; under Codex, scena is a separate install.

## dreamcatcher's contract

dream meets version 2 of
[dreamcatcher's agent contract](https://alimanfoo.github.io/dreamcatcher/contract/).
Under it, `dream:smith` and `dream:less` are assignment skills, `dream:big` is a
campaign skill, and `dream:scout` is a conversation skill. dreamcatcher's
default configuration runs each of them.

The contract's version is dreamcatcher's, and is independent of dream's.
dreamcatcher's
[compatibility page](https://alimanfoo.github.io/dreamcatcher/compatibility/#agent-contract)
says when it changes.
