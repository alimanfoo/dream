# Purpose

## Problem

A coding agent can make a small change well enough while someone keeps an eye on
it. Leave it to build something large on its own, and the quality doesn't hold
up.

Part of the reason is the way that coding agents tend to work:

- They fix the place they were shown rather than the cause, and stop at a
  boundary that they set themselves.
- They guess at what the code does instead of tracing it.
- They build more than the job needs, and add where they could remove.
- They follow the example they were given and miss the general rule.
- They defer to the person rather than to the evidence, attempt an unclear
  request rather than question it, and volunteer nothing.
- They lose hold of what came earlier as a session grows, and start the next one
  knowing only what they're given and what's in the repository.

Each change can look reasonable by itself. Over many of them, the software gets
harder to understand and harder to change. Someone can stop that by reading all
of it closely, but then the agent isn't really working on its own.

The rest of the reason comes before any code. A large piece of work needs
someone to settle what it's for, how it should be designed and what to build
first. The person seldom has all of that worked out when they start, and an
agent left to itself starts building anyway.

## Aim

dream and [dreamcatcher](https://alimanfoo.github.io/dreamcatcher/) share an
aim: to make high-quality, long-horizon, autonomous software engineering
possible. The ideas are worked out in collaboration, between a person and a
coding agent. The implementation is then autonomous.

dream's part is the quality of both. dreamcatcher's part is keeping coding
agents at work on the implementation, with a person steering.
