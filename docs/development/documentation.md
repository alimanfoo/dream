# Documentation guide

Read this before you write or change any of dream's documentation. It doesn't
cover the Markdown in `plugins/dream`, which is the product. For that, see
[the prompt engineering guide](prompt-engineering.md).

## Locations

- **User documentation** is for people who use dream. It lives in `docs/`,
  outside `docs/development/`. On the site, that's the home page, which says how
  to install dream and what each skill does, and the Reference section.
- **Developer documentation** is for the people and coding agents who change
  dream. It lives in `docs/development/`, which is the Development section of
  the site. Plans for larger pieces of work live in `specs/`, with a dated
  folder for each.
- **The README and `AGENTS.md`** stay at the root of the repository, where
  people and coding agents look for them. The README links to both kinds of
  documentation. `AGENTS.md` tells a coding agent how to start. `CLAUDE.md` just
  imports it.

Don't link from the user documentation to the developer documentation. Someone
who only wants to use dream shouldn't end up reading about how it's made.

## Register

Write as one experienced British developer would explain something to another.

That takes more than British spelling. If you wouldn't say it to a colleague,
don't write it. Say what a thing does, and let the reader decide whether it's
any good. Say what it doesn't do, and where it's likely to let them down. Don't
oversell: someone who knows the subject will trust a plain account sooner than
an enthusiastic one. Be accurate, and use the precise term where there is one:
write "root cause", not "what caused it". Use plain words for the rest.

## Maintained documents

A maintained document describes dream as it is now. If your change makes one
wrong or incomplete, correct it in the same pull request, and say so in the
description.

The README, `AGENTS.md` and everything in `docs/` are maintained, apart from
these records, which stay as they were written:

- the changelog's section for each release;
- the measurement's results, shortfalls and notes.

A plan in `specs/` is kept up to date while the work goes on, and becomes a
record once it's finished.

## The site

Add every new page to the navigation in `mkdocs.yml`. The site won't build
without it.

When you add, remove or change what a skill does, update the home page,
`docs/index.md`. Keep each skill to one table row, so that people can see the
whole plugin at a glance. If you change the steps that `dream:smith` reports,
update the sample session in `overrides/home.html` to match.

To preview the site:

```bash
uvx --with-requirements docs/requirements.txt mkdocs serve
```

## Formatting

Prettier wraps Markdown at 80 columns when you commit, so don't wrap it by hand.
Don't edit `.uncoded/docs.yaml` or the `uncoded-doc-navigation` skill either:
`uncoded sync` generates them.
