# Developing dream

dream is a plugin of skills for Claude Code and Codex. This is its contributor
guide.

## Boot sequence

At the start of each harness session, before you answer anyone or do any work,
take these steps:

1. Run `uv run uncoded sync`, to update the documentation index and the skill
   that it generates.
2. If the commit hooks are not installed, run `uvx pre-commit install`.
3. Load the `uncoded-doc-navigation` skill.
4. Read these documents in full, and follow them. The first states the practices
   that every change follows.
   - [docs/development/practices.md](docs/development/practices.md)
   - [docs/development/documentation.md](docs/development/documentation.md)
   - [docs/development/vocabulary.md](docs/development/vocabulary.md)
   - [docs/development/behaviour.md](docs/development/behaviour.md)
   - [docs/development/standard.md](docs/development/standard.md)
   - [docs/development/checks.md](docs/development/checks.md)
   - [docs/development/plugin.md](docs/development/plugin.md)
   - [docs/development/special-cases.md](docs/development/special-cases.md)
   - [docs/compatibility.md](docs/compatibility.md)

After your context is compacted, take the steps again before you go on.

## Design rationale

The plugin is designed around these tendencies of coding agents:

- **Perimeter fixation**: fixes the site a request names, not the cause, and
  stops at a boundary it has set itself.
- **Shallow code reading**: guesses names and searches for them instead of
  tracing the code, so misses what the guess did not name.
- **Over-engineering**: adds abstraction the requirement does not justify, with
  no limit on complexity.
- **Addition over removal**: adds lines rather than deleting them.
- **Sycophancy**: defers to the person it works with rather than to the
  evidence.
- **Literal-mindedness**: follows the instance and misses the general rule.
- **Saliency decay**: attends less to earlier context as a session grows.
- **No memory between sessions**: starts each session with only what its context
  and the repository provide.
- **Over-eagerness**: attempts an underspecified request instead of questioning
  it.
- **Reactivity**: answers what is asked and volunteers nothing.

An instruction not to show a tendency does not remove it. The plugin counters
each tendency with structure, such as a step or a subagent, and where it can,
puts the tendency to work. For example, `dream:smith`'s Collect step has the
agent file issues for the work it left out of scope, which perimeter fixation
and reactivity would otherwise drop.

## How we judge

Apply these judgments, alongside the maintained documents and the design
rationale, whenever you weigh a proposed change. Each records a lesson from past
triage; add one only with the user's approval.

- **Recorded behaviour outranks predicted behaviour.** How agents behave under a
  skill is established by records of harness sessions that ran it: pull
  requests, issue comments and session transcripts. A prediction made by reading
  the skill's text is a hypothesis until such a record confirms it.
- **An instruction has a cost in every session.** Each instruction in a skill
  adds tokens to the context of every harness session that invokes the skill,
  and competes with the skill's other instructions for the model's attention. It
  helps only in the cases it covers, so weigh that cost against how often those
  cases occur.
- **Change the system that defines the behaviour.** When a fix in a skill would
  restate how dreamcatcher, an agent harness or GitHub behaves, or compensate
  for that behaviour, make the fix in that system instead. If the system is
  outside the user's control, close the issue and record the behaviour as a
  limitation in the closing comment.
- **Weigh a measurement finding against the skill's purpose.** The release
  measurement reports each place where the plugin misses a criterion of the
  standard, such as Symmetry between paired skills. When the fix for a finding
  would remove a difference that a skill needs for its purpose, such as less
  using fewer tokens than smith, keep the difference and state it in the
  stories.
