# Purpose

## Problem

A coding agent can make a small change well enough under close supervision.
Leave it to implement something large on its own, and the quality doesn't hold
up.

Part of the problem is how coding agents tend to behave:

- They fix the symptom they were shown rather than the root cause, and stop at a
  boundary they set themselves.
- They guess at names and search for them instead of tracing the code, and miss
  whatever the guess didn't cover.
- They over-engineer, adding abstraction that the requirements don't justify,
  and add code where they could remove it.
- They take an instance literally and miss the general rule.
- They defer to the person rather than to the evidence, attempt an
  underspecified request rather than question it, and don't volunteer what they
  weren't asked for.
- They attend less to earlier context as a harness session grows, and start each
  new one with only what its context and the repository provide.

Each change can look reasonable in isolation. Over many of them, the codebase
loses its coherence and gets harder to maintain. Close review of every change
can prevent that, but then the work isn't really autonomous.

The other part comes before implementation. A large piece of work needs its
requirements, its design and its division into stages worked out first. People
rarely have all of that when they start, and an agent left to itself will start
implementing anyway.

## Aim

dream and [dreamcatcher](https://alimanfoo.github.io/dreamcatcher/) share an
aim: to make high-quality, long-horizon, autonomous software engineering
possible. That means collaborative ideation, in which a person and a coding
agent work out the requirements, the design and the stages together, and then
autonomous implementation by coding agents.

dream is concerned with the quality of both. dreamcatcher dispatches the coding
agents that do the implementation, and lets a person steer them.
