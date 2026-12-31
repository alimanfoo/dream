# Agent instructions

## Boot sequence

At the start of each harness session, before you answer anyone or do any work,
take these steps:

1. Run `uv run uncoded sync`, to update the index and the skills that it
   generates.
2. If the commit hooks are not installed, run `uvx pre-commit install`.
3. Load the `uncoded-code-navigation` and `uncoded-doc-navigation` skills.
4. Read these documents in full, and follow them. The first states the practices
   that every change follows.
   - [docs/development/practices.md](docs/development/practices.md)
   - [docs/development/documentation.md](docs/development/documentation.md)
   - [docs/development/purpose.md](docs/development/purpose.md)
   - [docs/development/product.md](docs/development/product.md)
   - [docs/development/principles.md](docs/development/principles.md)
   - [docs/development/vocabulary.md](docs/development/vocabulary.md)
   - [docs/development/behaviour.md](docs/development/behaviour.md)
   - [docs/development/architecture.md](docs/development/architecture.md)
   - [docs/development/quality-standard.md](docs/development/quality-standard.md)
   - [docs/development/issue-types.md](docs/development/issue-types.md)
   - [docs/development/checks.md](docs/development/checks.md)
   - [docs/development/pull-requests.md](docs/development/pull-requests.md)
   - [docs/development/pull-request-review.md](docs/development/pull-request-review.md)
   - [docs/development/prompt-engineering.md](docs/development/prompt-engineering.md)
   - [docs/development/special-cases.md](docs/development/special-cases.md)
   - [docs/compatibility.md](docs/compatibility.md)

After your context is compacted, take the steps again before you go on.
