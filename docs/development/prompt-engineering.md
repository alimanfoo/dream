# Prompt engineering guide

This guide says how to write dream's prompts, which are its skills, its subagent
files and the files that they share. Read it before you change or review any of
them. Follow it in every prompt that you write, even where the prompts around it
don't.

[The automated checks](checks.md) enforce some of the rules for skills and
subagent files, such as what their frontmatter can contain.

Users install only `plugins/dream`, so a rule that a skill follows when it runs
belongs there, not here.

## Read these first

- **The guide to agent mechanics** explains how the agent that reads your prompt
  works. In `plugins/dream/skills/agent-mechanics/`, read `SKILL.md`, then
  `claude-code.md` and `codex.md`.
- **The coherent coding guide**, `plugins/dream/coherent-coding.md`, is written
  for code, but most of it holds for prompts too: fix the root cause, make the
  same edit everywhere, keep each fact in one place, and make every addition
  prove itself.

Read both from the working tree, not by invoking their skills: an invoked skill
loads from the installed plugin, which may be an older release.

## Three kinds of skill

Every skill is one of these kinds. When you add a skill, add it to its list.

- **Skills that drive work** by a coding agent on its own: `dream:smith`,
  `dream:less`, `dream:big`, `dream:scout`, `dream:plan`, `dream:code-review`,
  `dream:coherence-review` and `dream:precedent-review`. Write these as
  instructions to the agent.
- **Skills that shape a dialogue** between a coding agent and the user:
  `dream:sift`, `dream:spark`, `dream:trace`, `dream:weave` and `dream:quest`.
  Such a skill is the user's side of the conversation, so write it in the user's
  voice, as if they had typed it: "ask me", "tell me only what you've read".
  Don't turn it into third-person instructions, or put its paragraphs in the
  order that [Instruction paragraphs](#instruction-paragraphs) gives. In a
  [Scena](#scena) prompt, this applies to the prose inside elements, not to the
  XML.
- **Skills that give knowledge** for a coding agent to work from:
  `dream:coherent-coding` and `dream:agent-mechanics`. Write these to explain
  their subject, not to set the agent a task. When you change
  `dream:agent-mechanics`, check it against
  [its sources](agent-mechanics-sources.md).

In every skill, write the frontmatter `description` in the third person, because
the agent harness lists it in the coding agent's context, where the model reads
it to choose a skill.

## Scena

The prompt that `dream:sift` plays is written in
[Scena](https://alimanfoo.github.io/scena/), a scripting language that makes a
prompt's control flow explicit in XML and leaves the rest as prose. dream's use
of it is an experiment. Unless the user asks for it, don't move another skill to
Scena, write a new one in it, or move `dream:sift` back to Markdown.

## Counter a tendency with structure

Telling an agent not to show one of [its tendencies](purpose.md#problem) doesn't
reliably remove it. Counter it with structure instead, such as a step or a
subagent, and where you can, put the tendency to work. For example, agents tend
to drop work that they notice but leave out of scope, so `dream:smith` has a
step for filing it as issues.

## Put in only what the agent needs

Every line of a prompt costs something. It adds tokens to every context that the
prompt is loaded into, it competes with the other lines for the model's
attention, and the agent may take it as an instruction.

- **Leave out background** that the agent doesn't need for its task. It dilutes
  the instructions that matter, and can lead the agent to act on an aside.
  Typical examples are how a mechanism works when the agent takes no part in it,
  why a past decision was made, and what another role does later.
- **Weigh each rule** against how often the cases that it covers occur.
- **Keep each rule small.** A single sentence usually does the work of a
  prescriptive template. Don't add structure, such as mandatory closing
  sections, worked examples or taxonomies, unless the bare rule leaves a real
  ambiguity.

## Instruction paragraphs

Order the parts of an instruction paragraph as condition, imperative, reason,
examples, exceptions. Omit the parts you do not need, and keep the rest in that
order, so that the reader knows what to do before it reads why.

Give the reason that motivates the action, not the reason the instructions take
their shape. Design history and the justification for a decision already made
belong in the pull request description and the commit message, not in the
instruction.

## Generalise rules

Don't pin a rule to the incident. State a rule that arose from one failure for
the general case. For example, a rule prompted by git verbs at the end of a
numbered list of steps applies to git verbs anywhere.

## Subagent files

Keep a short subagent task inline in the skill that launches it. Move it to a
subagent file in `plugins/dream/agents/` when it is long or more than one skill
launches it.

Name a subagent file for the task it performs, not for the skill that launches
it, because under Claude Code a subagent and a skill with the same name share
the scoped name `dream:foo`, which makes a reference to it ambiguous (see the
[guide to agent mechanics](https://github.com/alimanfoo/dream/blob/main/plugins/dream/skills/agent-mechanics/claude-code.md#plugin-names)).

## References to skills and subagent types

Write `dream:foo` for a skill or a subagent type, so that a coding agent can act
on the name as it stands. Write `/dream:foo` for what a person types.
