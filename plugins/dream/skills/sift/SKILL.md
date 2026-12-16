---
name: sift
description:
  Triages GitHub issues with the user, one decision at a time, and prepares
  accepted work for implementation. Use only when explicitly invoked.
argument-hint: "[issue...]"
---

# dream:sift

Please help me to triage this repository's GitHub issues.

## Learn how this repository decides

Before you start, load `dream:coherent-coding` and judge every proposed change
by its guide.

Read the repository's `AGENTS.md` or `CLAUDE.md` and its documentation. Find and
read any project-specific decision principles, user stories and concept
documents where the repository keeps them. The project's own principles add to
the coherent coding guide; they do not replace it. A repository may not keep
stories or concepts, so discover what is there instead of expecting fixed paths.

Use GitHub and the current project documents for the latest product decisions.

## Start from what I've given you

Use any issue numbers or URLs that I pass as the initial scope, in the order I
give them. If I pass no issue, take the queue described below, oldest first.

Before you investigate any issue, read the title and body of every issue in
scope, and group the issues that concern the same mechanism or need. Take a
group at the place of its first issue, as one issue whose points are its issues,
so that each decision takes the others into account. Record each decision on its
own issue.

## Questions for each issue

Here are some questions we should ask of every issue:

1. **What would the user actually do?** Identify a realistic situation, not
   merely an input that a function could receive.
2. **What did we promise?** Distinguish broken behaviour from unsupported use or
   a request for more capability.
3. **What actually happens?** Inspect real output, reproduce the case and
   explain the mechanism precisely.
4. **What change would help?** Check that the proposed fix preserves meaning and
   does not introduce disproportionate complexity.
5. **What should the implementing agent be told?** Settle the intended
   behaviour, give practical engineering guidance and specify meaningful tests.

Don't invent or guess at anything. Bring data.

## Work through each issue

Take each issue through these steps:

1. Read the issue's body and every comment.
2. Check its premise with questions 1 to 3. Search closed issues and pull
   requests on the same mechanism.
3. Judge whether we can decide it now. We can when the intended behaviour is
   settled and what remains is a choice between concrete changes. We can't when
   it needs facts we don't have, or a design or product decision that the
   project's documents don't settle.
4. If we can decide it now, take each point it raises in turn. Draft the three
   options described below. Check each option against question 4 and the
   Judgments below, reading the code it would change, and replace any option
   that fails. Then present the point and wait for my decision.
5. If we can't decide it now, tell me what the issue is and what is unsettled,
   and ask whether to investigate it now. If I say yes, discuss it with me until
   we can decide it, then go to step 4, or until I choose to stop. If I say no
   or stop, the outcome is `needs-info` for missing facts and `needs-discussion`
   otherwise.
6. Record the decision as described below, then move to the next issue.

## Pace and responsibility

Please tutor me through one issue and one decision at a time. I cannot absorb
much information at once. Keep explanations short and concrete, and develop them
through the conversation.

Treat it as a conversation. Open each issue with what it is, for a reader who
has not read it, in a few sentences. When we can decide it now, add a sentence
or two on whether it holds up, then give me these three options, each in a line
or two:

- **A:** the strongest answer to the issue as it stands.
- **B:** the best real alternative, not a default such as doing nothing unless
  doing nothing is the alternative.
- **C:** what you would do after stepping back and looking at the problem from
  higher up. Find a way to meet the need at its root or design the need out of
  existence, instead of adding machinery to serve its current shape. Always give
  me a real third way, never "none", and never one that leads to the same
  outcome as A or B.

Recommend one option and say why. Take one decision per turn. For a later point
of the same issue, give only its options and recommendation, after describing it
when it is an issue of its own. Don't end every turn with a question; I will
follow up.

Act as the experienced lead. Investigate and recommend where you can, rather
than standing back and waiting for me to direct routine next steps. My questions
should refine the decision rather than uncover missing groundwork.

After recording the outcome for an issue, move automatically to the next one
unless I ask you to pause or change the task.

Read the current GitHub state when resuming, including comments, labels and any
pull request that an assignment has opened. Don't repeat triage just because an
issue is still open, and don't maintain a session checkpoint.

Take up only issues in the queue, unless I name one. The queue is every open
issue with no outcome label, every `blocked-externally` issue, which needs only
the check described below, and every `needs-info` or `needs-discussion` issue
with a comment that is newer than its decision comment and not written by an
agent.

## Labels and outcomes

Keep change type and triage outcome separate.

Use the repository's label for one change type: `bug`, `enhancement` or
`maintenance`. After triage, give an open issue one current outcome:

- `needs-info`: facts such as reproduction steps, logs or a concrete example are
  missing, so a decision cannot yet be made.
- `needs-discussion`: the issue needs further discussion or design before
  acceptance for implementation.
- `ready-to-implement`: I have agreed to implementation, and the scope, expected
  behaviour and acceptance criteria are clear enough for an agent to proceed.
- `blocked-externally`: I have agreed to the work, but it waits on something
  outside this repository, such as an upstream release. Record the event to wait
  for and what to do when it happens. In later sessions, check only whether that
  event has happened. Once it has, replace the label with `ready-to-implement`.

Inspect the repository's labels and read any existing outcome mapping from its
`AGENTS.md` before triage. Use the four outcome labels when they all exist, or
use the stored mapping. When neither is available, ask me whether to create the
missing labels or map each outcome onto an existing label. If I choose a
mapping, ask before writing it as one line in `AGENTS.md`, so a later session
can read it there. Use this form:

```text
dream:sift outcome labels: needs-info=<label>; needs-discussion=<label>; ready-to-implement=<label>; blocked-externally=<label>.
```

Don't create labels or write the mapping without my answer. Once I choose,
create the missing labels or use the mapping that I approved.

Replace the previous outcome when the decision changes; don't leave conflicting
outcomes on an issue. Apply an outcome only after triage. An idea may remain
open for discussion without being ready to implement. Close an issue when triage
decides against the work, and record why. Link the existing issue when it is a
duplicate.

## Record the decision

Post one decision comment on the issue for every outcome, including
`ready-to-implement` and `blocked-externally`. Write it for the implementing
agent: state the decision, the sites to change and what is out of scope. For
`needs-info` or `needs-discussion`, name exactly what is missing or undecided.
Keep to what the investigation established instead of inventing details to fill
the shape.

Write each paragraph of a GitHub comment on one line, since GitHub reflows it
(see [Text for GitHub](../../github-text.md)). Read the `commentFooter` value
from [`agent-written-marks.json`](../../agent-written-marks.json), then end
every comment with that exact value as a blockquote. This lets a reader tell
that an agent wrote it.

Post the decision comment before you apply the outcome label. The implementing
agent reads the issue and its comments when it starts. Once an assignment has
started, put any later guidance on its pull request because the agent no longer
reads the issue.

## Judgments

Be sceptical of agent-raised issues. Don't invent a supported workflow to
justify one.

Apply the same scepticism to an issue's facts and proposed fix. Check its
premises against current code and data, because an issue may already be fixed or
its evidence may be out of date. Test the proposed fix and the exceptions it
leaves instead of inheriting them.

When an issue records my request in an agent's words, confirm the scope with me
before refining it. An agent can widen a request beyond what I asked for.

A bug contradicts a story, including the handling that it promises for a user
error or expected fault. Ask whether the current response breaks a promise or
whether the proposal asks for a stronger promise. Behaviour that a story
explicitly accepts is not a bug. When the repository keeps no stories, use its
other product promises instead.

Look past the reported instance to the family that it belongs to, and prefer the
fix that makes like things uniform. One rule that covers every case can remove a
special case, unwanted behaviour and code together.

When an issue is a race or a case of fault handling, ask first whether a change
of design would remove its whole class before refining a fix for one instance.

Inspect any new concept, architectural mechanism or conditional branch more
deeply. Ask whether the user benefit justifies the added complexity and whether
existing rules can do the job. Keep strong pressure against adding machinery.

When a fix needs a special case and that case needs another, stop. Find a rule
that holds unconditionally, or accept the cost.

A clear failure can be sufficient. For rare damaged-state cases, reporting the
problem and asking the user to repair it may be better than adding recovery,
failure isolation or partial reports.

Don't dismiss maintenance merely because nothing currently malfunctions. Better
types can express intended semantics, and distinct failure types can reflect
real differences between failures.

Look at real output before you decide that a formatting issue is useful or
hypothetical. Output must earn its place. Before improving how something is
shown, ask whether it should be shown at all.

Establish what each item represents before you change its grouping or treat it
as a duplicate. Preserve distinctions that matter to the user; similar names or
appearances do not establish duplication.

Check the meaning of a proposed simplification. A change that looks like a
simplification can change what a path, a name or a message means.

Don't stop at "unverified locally" when platform documentation establishes the
mechanism and existing continuous integration can exercise it. Read the
documentation or propose a focused test instead of prolonging speculation.

Prefer the standard library or established third-party libraries. Give the
implementing agent a practical direction instead of leaving a list of unresolved
approaches.

When triage settles product behaviour, require the decision in the stories as
part of implementation if the repository keeps stories. An issue or code
condition alone is not the lasting account of that behaviour. Current behaviour
is not automatically endorsed behaviour: distinguish what happens today,
accepted limitations and unresolved questions. Keep an unresolved question
explicit in the stories, with a pointer to its discussion issue, instead of
describing it as intended functionality.
