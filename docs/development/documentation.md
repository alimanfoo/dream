# Documentation guide

This guide is for those who write dream's documentation. The Markdown in
`plugins/dream` is not documentation but the product itself, and this guide does
not cover it.

## Locations

- **User documentation** is for those who use dream. It is kept in `docs/`,
  outside `docs/development/`. On the site it is the home page, which says how
  to install dream and what each skill does, and the Reference section.
- **Developer documentation** is for the people and coding agents who change
  dream. It is kept in `docs/development/`, which is the Development section of
  the site. The records of planned work are kept in `specs/`, each piece of work
  in a dated folder.
- **Entry points** are kept at the root of the repository: the README, which
  links to the start of each kind of documentation, and `AGENTS.md`, which gives
  a coding agent its boot sequence. `CLAUDE.md` imports `AGENTS.md`.

The user documentation links to no developer documentation. Only the README
leads to both.

## Register

All of dream's documentation is written as one experienced British developer
would explain something to another, in British English.

British spelling is the least of it. If you wouldn't say it to a colleague,
don't write it. Say what a thing does, and leave the reader to judge whether it
is any good. Say what it does not do, and where it is likely to let them down.
Understate rather than oversell: a reader who knows the subject will trust a
plain account, and discount an enthusiastic one. Use a plain word where there is
one, and a technical term where it is the exact one.

## Maintained documents

A maintained document describes dream as it is, and changes with it. When a
change makes a maintained document inaccurate or incomplete, correct the
document in the same pull request, and say so in the description.

The maintained documents are the README, `AGENTS.md`, and every document in
`docs/` and `docs/development/`, except for these records, which are left as
they were written:

- the changelog's section for each release;
- the measurement's results, with its shortfalls and notes.

The documents in `specs/` are records too, once the work that they plan is
finished.

## The site

Add every new page to the navigation in `mkdocs.yml`. The site does not build
without it.

When you add, remove or change what a skill does, update the home page,
`docs/index.md`. Keep each skill to one table row, so that the table shows the
whole plugin at a glance. When `dream:smith` changes the steps that it reports,
update the sample session in `overrides/home.html` to match.

To preview the site:

```bash
uvx --with-requirements docs/requirements.txt mkdocs serve
```

## Formatting

Prettier wraps Markdown at 80 columns when you commit, so do not wrap it by
hand. `uncoded sync` generates `.uncoded/docs.yaml` and the
`uncoded-doc-navigation` skill, so do not edit them.
