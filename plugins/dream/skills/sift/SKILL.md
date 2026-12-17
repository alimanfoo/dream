---
name: sift
description:
  Triages GitHub issues with the user, one decision at a time, and prepares
  accepted work for implementation. Use only when explicitly invoked.
argument-hint: "[issue...]"
---

# dream:sift

If `scena:play` is unavailable or comes from a known version older than 0.15.0,
tell me how to install Scena 0.15.0 or later for this harness using
[Scena's installation guide](https://alimanfoo.github.io/scena/guide/#installation)
and stop.

Use `scena:play` to play [sift.scena.xml](sift.scena.xml). Resolve the path
relative to this skill's folder and pass the absolute path. If I supplied issue
numbers or URLs, pass them in order as one quoted `--issues` value, following
`scena:play`'s quoting rules. Otherwise omit `--issues`.
