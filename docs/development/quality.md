# Quality standard

This page defines the quality standard that dream is held to. It sets out the
quality criteria, how each is measured, the target for each, and what enforces
it. It relies on two other documents: [the vocabulary](vocabulary.md), which
defines the terms for dream's domain, and [the stories](behaviour.md), which
specify dream's intended behaviour as scenarios. The page is adapted from
[dreamcatcher's engineering standard](https://github.com/alimanfoo/dreamcatcher/blob/main/docs/standard.md).

The quality standard covers the plugin, which [the product](product.md)
describes, and its documentation. A shared file is a file at the plugin's root
that skills or subagent files reference, such as `branch-bases.md`. An entry
point is a file that the agent harness loads without a reference from another
file: each skill's `SKILL.md`, and the manifest. The documentation is the site
built from `docs/`, the README and `AGENTS.md`. The repository's infrastructure,
such as its CI workflows, its Dependabot configuration and its pre-commit
configuration, is outside its scope.

## Quality criteria

The quality criteria are grouped by four of dream's [principles](principles.md):
simplicity, clarity, consistency and elegance. Each criterion makes part of its
principle measurable.

Each quality criterion is identified by its heading, by which the definition of
done and reviewers refer to it. A criterion opens with a statement of the
requirement, followed by a **measure**, the count or fact that is observed; a
**target**, the value of the measure that passes; and a **check**, the mechanism
that detects a failure.

Three mechanisms serve as checks:

- **Automated checks**: the hooks that [the checks page](checks.md) describes,
  which run on every pull request.
- **Review**: a reviewer's reading of a pull request before it merges, including
  its answers to the [definition of done](#definition-of-done).
- **Release checks**: the consistency review, the issue sweep and the
  [measurement](#measurement), which [the release checklist](release.md) runs
  before each release.

Review is the check for every quality criterion that does not qualify for an
automated check under [Machine-checked rules](#machine-checked-rules).

### Simplicity

#### Single responsibility

Each skill, subagent file and shared file has a single responsibility: one
purpose, which a reviewer can state in one sentence.

- Measure: the number of skills, subagent files and shared files whose purpose a
  reviewer cannot state in one sentence.
- Target: zero. A skill is split only at a boundary that leaves each part with a
  single responsibility, never to reduce its length. A long skill whose steps
  form one procedure, such as `dream:big`, stays whole.
- Check: review of each file that a pull request adds or enlarges, and, at each
  measurement, of every file in descending order of line count.

#### No orphaned files

Every file in the plugin other than an entry point is referenced, by link or by
path, from at least one skill or subagent file, and every shared file from at
least two.

- Measure: the number of files, other than entry points, that no skill or
  subagent file references, plus the number of shared files that fewer than two
  skills or subagent files reference.
- Target: zero. A shared file with only one referencing file belongs with that
  file instead: in the same skill's folder, or inline. A subagent file needs
  only one referencing skill, the one that launches it. It sits in `agents/`
  because Claude Code registers each file there as a subagent type, not because
  it is shared.
- Check: review.

#### One fact, one home

Each rule or fact in the plugin has a single source of truth: one file states
it, and every other file that needs it references that file.

- Measure: the number of rules or facts that more than one skill, subagent file
  or shared file states, whether verbatim or paraphrased.
- Target: zero. For example, `branch-bases.md` states how a skill finds the
  default branch, and each skill that needs the default branch references it.
- Check: review. The consistency review before each release also reports copies
  that have come to disagree, but not copies that still agree.

#### Small skills

Each `SKILL.md` is small enough for Claude Code to keep all of it after
compaction. Claude Code keeps at most the first 5,000 tokens of each skill that
has been invoked, so a longer skill loses its end.

- Measure: the number of `SKILL.md` files larger than 15,000 bytes. That many
  bytes fit in 5,000 tokens as long as the text averages at least three bytes a
  token.
- Target: zero. A skill that is too large is shortened.
  [Single responsibility](#single-responsibility) says when to split one.
- Check: the measurement before each release.

### Clarity

#### One vocabulary

Each concept that [the vocabulary](vocabulary.md) defines is referred to by its
term, and never by one of the
[deprecated terms](vocabulary.md#deprecated-terms).

- Measure: the number of places in the plugin, the documentation and the open
  issues that use a deprecated term for the concept it names.
- Target: zero.
- Check: review of each pull request that refers to a concept, and the issue
  sweep before each release.

#### True documents

The [maintained documents](documentation.md#maintained-documents) agree with the
plugin's current behaviour.

- Measure: the number of statements in those documents that the plugin
  contradicts.
- Target: zero.
- Check: review, through the definition of done's
  [Documents still true](#definition-of-done) question, and the consistency
  review before each release.

#### Docs by purpose

Each document is kept where
[the documentation guide](documentation.md#locations) says, and is written in
its [register](documentation.md#register).

- Measure: the number of documents in the wrong place, plus the number of links
  from the user documentation to the developer documentation, plus the number of
  documents with a passage out of register.
- Target: zero.
- Check: review of the site navigation in `mkdocs.yml` and of the documentation
  index, `.uncoded/docs.yaml`, which lists the documents and their headings.

#### Versioned contract

[The compatibility page](../compatibility.md) defines dream's public interface,
and each release's version number follows from the release's changes, by the
rules the page states.

- Measure: whether the compatibility page states the interface, the rules for a
  major, minor and patch release, and the version of dreamcatcher's agent
  contract that dream meets; and the number of releases whose version increment
  does not follow those rules.
- Target: the page states all three, and no release breaks the rules.
- Check: review, through the definition of done's
  [Names kept](#definition-of-done) and
  [Contract still met](#definition-of-done) questions, and, before each release,
  a comparison of the skill list with the previous release's.

### Consistency

#### Machine-checked rules

An automated check enforces each rule that review has missed more than once,
provided a small check can enforce the rule with no false positives.

- Measure: the number of rules that review has missed more than once, that a
  small check could enforce with no false positives, and that no automated check
  enforces.
- Target: zero.
- Check: review of each violation that an earlier review missed.

#### No suppressions

No lint or formatting rule is disabled for part of a file or for a single file.

- Measure: the number of `markdownlint-disable`,
  `markdownlint-disable-next-line` and `prettier-ignore` markers in the
  repository's Markdown.
- Target: zero. A rule that does not suit the project is disabled for every file
  in `.markdownlint.json`, as `MD013` is. Files that are not authored source,
  such as generated skill files, are excluded from the Markdown hooks in
  `.pre-commit-config.yaml`; an exclusion is not a suppression.
- Check: review.

#### Current tracker

The open issues on GitHub are consistent with the current plugin and its
documents.

- Measure: the number of open issues that use a deprecated term, ask for work
  already done, concern a skill the plugin no longer has, or ask for behaviour
  that a story excludes.
- Target: zero.
- Check: the issue sweep before each release, and `dream:sift` for each issue
  that has no triage outcome yet.

#### Reviewed changes

Every pull request is reviewed against this quality standard before it merges.

- Measure: the number of pull requests merged since the last release whose
  description leaves any question of the
  [definition of done](#definition-of-done) unanswered.
- Target: zero, excluding the dependency updates that Dependabot opens.
- Check: review, which reads the answers before the pull request merges.

### Elegance

These three quality criteria are checked by review alone, and call for more
judgement than the others. A finding under them must name the target that is not
met and give the evidence. A preference for a different design is not a finding.

#### Rules not cases

The plugin specifies behaviour by general rules. A special case is text that
applies to one particular situation rather than stating a general rule. A
special case exists only where a constraint outside the project requires it, and
the ledger of special cases,
[`docs/development/special-cases.md`](special-cases.md), records it with that
constraint as its cause. For example, a step that differs by agent harness is a
special case, and a difference between the agent harnesses is its external
cause.

- Measure: the number of special cases in the plugin that are not on the ledger,
  plus the number of ledger entries whose cause is a choice this project made.
- Target: zero.
- Check: review, which asks of each new special case whether a more general rule
  would remove it.

#### Few concepts

The vocabulary defines no concept that a combination of its existing concepts
can express.

- Measure: the number of concepts added to the vocabulary without a
  specification showing that no combination of the existing concepts expresses
  them.
- Target: zero. Removing a concept needs no justification.
- Check: review, through the definition of done's
  [Concepts' words](#definition-of-done) question. The specification is itself
  committed in a pull request, so review reads the justification with the
  change.

#### Symmetry

Where two parts of the plugin are variants of one another, they have
corresponding steps with corresponding names, and they share the text of any
step that does the same thing in both. The pairs of variants are `dream:smith`
and `dream:less`, `dream:code-review` and `dream:coherence-review`, and the
instructions for the two agent harnesses, Claude Code and Codex.

- Measure: the number of steps that one member of a pair has and the other
  lacks, plus the number of steps that do the same thing in both members but are
  written out in each rather than shared.
- Target: zero, except where the vocabulary or the stories state the difference
  between the two members.
- Check: review, comparing each pair step by step, starting from their headings
  in the documentation index.

## Definition of done

A pull request is done when its author can answer yes to each of these
questions, or can give the reason a question does not apply.

1. **Explained.** Does its description say what it changes and why, link each
   issue it addresses and any specification it relates to, and say which of the
   issues it resolves, or why it
   [needs no issue](practices.md#make-changes-visible)?
2. **Checks pass.** Does every pre-commit hook and every required CI check pass,
   with none suppressed or bypassed?
3. **Files justified.** Does every file it adds or changes meet
   [Single responsibility](#single-responsibility), and every file it adds meet
   [No orphaned files](#no-orphaned-files)?
4. **Concepts' words.** Is every domain term it introduces defined in the
   vocabulary, or added to it in the same pull request, and does it avoid every
   deprecated term?
5. **Documents still true.** Does every document that
   [True documents](#true-documents) covers still agree with the plugin?
6. **Every copy changed.** Does it change every other place that states a fact
   it changes?
7. **Replaced things removed.** Does it remove what it replaces?
8. **Names kept.** Does it leave unchanged every name in the interface that
   [the compatibility page](../compatibility.md) defines? If not, does its
   description list each name it renames or removes?
9. **Changelog entry.** If it changes something that a user would notice, does
   it add an entry to the changelog, as
   [Keep a Changelog](practices.md#keep-a-changelog) says?
10. **Contract still met.** If it changes `dream:smith`, `dream:less`,
    `dream:big` or `dream:scout`, does the skill still meet the version of
    dreamcatcher's agent contract that the compatibility page names, read
    against the contract itself?
11. **Cases on the ledger.** Is every special case it adds recorded on the
    ledger with its external cause?
12. **Line count.** Does it state the lines it adds to and removes from the
    plugin, as `git diff --shortstat` reports them for `plugins/dream` against
    its base branch? If it is a bug fix or maintenance change that grows the
    plugin, does it say why?

The pull request description answers each question under a "Definition of done"
heading. Each answer starts with the question's title in bold, not its number,
and gives the evidence for it. "Yes" alone is not an answer. An answer that a
question does not apply gives the reason, such as "It changes none of those
skills."

## Exceptions

A quality criterion may be waived for a specific location, never for the project
as a whole. The waiver is recorded with its reason where the criterion's check
will find it, such as an automated check's configuration or a comment beside a
suppression marker. A waiver without a stated reason is a violation of the
criterion.

## Measurement

Before each release, every quality criterion is measured and the maintained
documents are read against the plugin. The results replace the previous
[quality measurements](measurements.md), which say how each measure was taken,
so that the next measurement can repeat it. They also record the line count of
each part of the plugin and of the whole, with the change since the last
release, so that growth is visible. Each shortfall is filed as an issue unless
an open issue already covers it. A shortfall does not block a release.
