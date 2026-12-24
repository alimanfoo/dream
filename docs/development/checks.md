# Checks

dream's automated checks are the [pre-commit](https://pre-commit.com/) hooks
defined in `.pre-commit-config.yaml`. There's no test suite.

## When they run

- **On each commit**, over the files that the commit changes. The boot sequence
  in `AGENTS.md` installs the hooks. Some of them fix what they find, but the
  commit still fails, so stage the fixes and commit again.
- **On GitHub**, over every file, for every pull request and every push to main.
  The lint job in `.github/workflows/lint.yml` does this.

If you move a file or change a heading, the commit may not catch the links that
you've broken in files you haven't touched. Run the hooks over every file to
find them:

```bash
uvx pre-commit run --all-files
```

## What stops them being bypassed

A commit hook can be skipped, or never installed, so the lint job is the one
that counts. Main is a protected branch on GitHub: it changes only by pull
request, and a pull request can't be merged until its lint job has passed. That
goes for administrators too.

A pull request can still weaken the checks themselves, by taking out a hook or
excluding a file from one. Nothing stops that but review, so look hard at any
change to `.pre-commit-config.yaml`, `lint.yml` or `scripts/`.
