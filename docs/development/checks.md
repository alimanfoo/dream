# Checks

dream's automated checks are the [pre-commit](https://pre-commit.com/) hooks
defined in `.pre-commit-config.yaml`. There's no test suite.

## What they check

- **Every file**: no trailing whitespace, a newline at the end, no merge
  conflict markers and no large added files (`pre-commit-hooks`), and no
  invisible characters, such as a zero-width space (`check-invisible-chars`).
- **JSON and YAML**: each file parses (`pre-commit-hooks`).
- **Markdown**: one style (`markdownlint-cli2`) and one layout (`prettier`), and
  every link to another file in the repository, or to a heading in one, goes
  somewhere (`remark-validate-links`).
- **Skills**: the frontmatter is valid, and the title heading is the skill's
  name (`validate-skill`).
- **Subagent files**: the frontmatter is valid (`validate-agent`).
- **The manifest**: Claude Code accepts it (`claude-plugin-validate`).
- **Scena prompts**: the layout and grammar are right, and the files that a
  prompt references can be read (`scena-format`, `scena-check`).
- **The documentation site**: it builds, with every page in the navigation
  (`mkdocs`).
- **The documentation index**: it's up to date (`uncoded`).
- **The GitHub workflows**: `zizmor` finds no security problems in them.

Everything else is left to review. That includes whether an instruction is
clear, whether it's needed, and whether a coding agent will do what it says.
[The standard](standard.md#machine-checked-rules) says when a rule should get a
check of its own.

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
