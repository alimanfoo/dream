# Purpose

## Problem

A coding agent can make a small change well enough while someone keeps an eye on
it. Leave it to build something large on its own, and the quality doesn't hold
up.

Part of that is how coding agents tend to work:

- They fix what they were shown rather than what caused it, and stop at a
  boundary of their own making.
- They guess at what the code does instead of tracing it.
- They build more than the job needs, and add code where they could take it out.
- They follow the example they were given and miss the general rule.
- They go along with the person rather than the evidence, have a go at an
  unclear request rather than ask about it, and don't mention what nobody asked
  about.
- They lose track of what came earlier in a long session, and start the next one
  knowing only what they're given and what's in the repository.

Each change can look fine by itself. Over many of them, the software gets harder
to understand and harder to change. Someone can stop that by reading all of it
closely, but then the agent isn't really working on its own.

The rest comes before anyone writes any code. Somebody has to settle what a
large piece of work is for, how it should be designed and what to build first.
People rarely have all of that worked out when they start, and an agent left to
itself will start building anyway.

## Aim

dream and [dreamcatcher](https://alimanfoo.github.io/dreamcatcher/) share an
aim: to make high-quality, long-horizon, autonomous software engineering
possible. A person and a coding agent work out the ideas together. Coding agents
then build them on their own.

dream looks after the quality of both. dreamcatcher keeps the agents going while
they build, with a person steering.
