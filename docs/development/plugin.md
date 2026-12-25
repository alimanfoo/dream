# Plugin guide

Read this before you change anything in `plugins/dream`, which is all that users
install. Rules for developing the plugin go here. Rules that the installed
skills follow go in the plugin.

## Read the guides first

Before you change or review a skill or a subagent file, read the guide to agent
mechanics in `plugins/dream/skills/agent-mechanics/`: `SKILL.md`, then
`claude-code.md` and `codex.md`. Before you change or review code, read
`plugins/dream/coherent-coding.md`. Read both from the working tree, not by
invoking their skills: an invoked skill loads from the installed plugin, which
may be an older release.

When you change the guide to agent mechanics, check each changed claim against
the sources that [the sources page](agent-mechanics-sources.md) lists for its
section, and add any new source to that list.

## Writing instructions for coding agents

### Three kinds of skill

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
  order that [Instruction paragraphs](#instruction-paragraphs) gives. In a Scena
  prompt, this applies to the prose inside elements, not to the XML.
- **Skills that give knowledge** for a coding agent to work from:
  `dream:coherent-coding` and `dream:agent-mechanics`. Write these to explain
  their subject, not to set the agent a task.

In every skill, write the frontmatter `description` in the third person, because
the agent harness lists it in the coding agent's context, where the model reads
it to choose a skill.

### Counter a tendency with structure

Telling an agent not to show one of
[its tendencies](https://github.com/alimanfoo/dream/blob/main/AGENTS.md#design-rationale)
doesn't remove it. Counter it with structure instead, such as a step or a
subagent, and where you can, put the tendency to work. For example, agents tend
to drop work that they notice but leave out of scope, so `dream:smith` has a
step for filing it as issues.

### Make each instruction earn its place

Each instruction in a skill adds tokens to every harness session that invokes
the skill, and competes with the skill's other instructions for the model's
attention. It helps only in the cases it covers, so weigh that cost against how
often those cases occur.

### Tell each agent only what it needs

Tell each agent only what it needs to do its task. An agent treats every line as
a possible instruction, so background it does not need dilutes the instructions
that matter and can lead it to act on an aside. Typical examples are how a
mechanism works when the agent takes no part in it, why a past decision was
made, and what another role does later.

### Instruction paragraphs

Order the parts of an instruction paragraph as condition, imperative, reason,
examples, exceptions. Omit the parts you do not need, and keep the rest in that
order, so that the reader knows what to do before it reads why.

Give the reason that motivates the action, not the reason the instructions take
their shape. Design history and the justification for a decision already made
belong in the pull request description and the commit message, not in the
instruction.

### Generalise rules

Don't pin a rule to the incident. State a rule that arose from one failure for
the general case. For example, a rule prompted by git verbs at the end of a
numbered list of steps applies to git verbs anywhere.

### Keep rules small

A single sentence usually does the work of a prescriptive template. Do not add
structure, such as mandatory closing sections, worked examples or taxonomies,
unless the bare rule leaves a real ambiguity.

### References to skills and subagent types

Write `dream:foo` for a skill or a subagent type, so that a coding agent can act
on the name as it stands. Write `/dream:foo` for what a person types.

## The plugin's files

### Subagent files

Keep a short subagent task inline in the skill that launches it. Move it to a
subagent file in `plugins/dream/agents/` when it is long or more than one skill
launches it.

Name a subagent file for the task it performs, not for the skill that launches
it, because under Claude Code a subagent and a skill with the same name share
the scoped name `dream:foo`, which makes a reference to it ambiguous (see the
[guide to agent mechanics](https://github.com/alimanfoo/dream/blob/main/plugins/dream/skills/agent-mechanics/claude-code.md#plugin-names)).

### The manifest

The manifest is a real file under `.codex-plugin/`, and
`.claude-plugin/plugin.json` is a symlink to it, because Codex drops symlinks
when it installs a plugin and Claude Code follows them. `claude plugin validate`
warns that it ignores the `interface` block; keep the block, which Codex needs.
