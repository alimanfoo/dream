# Adopt Igata: roadmap

Every session that implements a stage should correct the specifications as
details change and say on its pull request what it corrected. It may change how
it delivers the stage when earlier work or implementation discoveries justify
that change. It should raise any change to the roadmap's stages, boundaries,
order or dependencies with the user instead of restructuring the roadmap itself.

There is no design specification. The practices of
[Igata 0.5.0](https://github.com/alimanfoo/igata/tree/v0.5.0/docs/practices)
stand in for one, and each stage names those it follows. Follow a practice with
all its recommendations unless there is a very good reason not to, because the
aim is to bring all of the user's projects into line.
[scena](https://github.com/alimanfoo/scena/tree/main/docs/development) has
adopted Igata already, and is the example to look at first.

Each stage is meant to give its review one conversation, and names the question.
Stages marked interactive are worked out with the user in a session of their
own, not handed to an agent to build alone.

## Stage 1: Move the documents

The question: is everything in the right place, under the right name?

**Delivers.** Seven documents move from `docs/` to `docs/development/`. Two take
the names that Igata recommends as they move:

- `concepts.md`, `standard.md`, `measurement.md`, `special-cases.md` and
  `agent-mechanics-sources.md` keep their names;
- `stories.md` becomes `behaviour.md`;
- `releasing.md` becomes `release.md`.

The headings of those two change to match their new names, as scena's do.

`compatibility.md`, `changelog.md` and `index.md` stay in `docs/`, because they
are for users.

Every link and path that names a moved document follows it: in `AGENTS.md`, the
maintainer skill, `mkdocs.yml`, the documents themselves, and the commands in
the measurement's Method. The text otherwise stays as it is, so the documents
are still called the stories and the release checklist. `specs/`, the
measurement's results and the changelog's past sections are records, and are not
edited.

A pre-commit hook builds the site in strict mode when `docs/`, `overrides/` or
`mkdocs.yml` changes, as dreamcatcher's does, with the command that
`.github/workflows/docs.yml` uses. The lint job runs every hook and is required
on main, so a broken site can then no longer be merged. The docs workflow stays
as it is. The standard's list of the hooks gains the new one, so that it stays
true until stage 6 removes it.

**Done when.** Every hook passes, the new one included. The diff of each moved
document shows only paths and links changing, apart from the two headings, the
new hook in the standard's list, and the measurement's search of the concepts
page's history, which now follows the page across the move. A search for the old
paths finds them only in records.

**Leaves for later.** The new name for `concepts.md`, which comes with its new
content in stage 3. Redirects from the old addresses on the site: there are
none, as with scena.

**Needs.** Nothing.

## Stage 2: Statement of practices

The question: what does dream follow, and what does it do differently?

**Delivers.** `docs/development/practices.md`, by Igata's State Your Development
Practices. It lists only what dream follows on the day it merges, and each later
stage adds its own entry. It starts with:

- State Your Development Practices itself;
- Describe Product Behaviour, which the stories follow except for two
  recommendations, each recorded as an adaptation. For recommendation 2, they
  say which work an agent gives to subagents, because that tells a user how
  thoroughly it is done and checked. For recommendation 3, they say little about
  users' errors or expected faults, until alimanfoo/dream#1153 is done. The
  entry also says that behaviour of the plugin which contradicts the stories is
  a defect;
- dream's own practices: the standard and its measurement, the ledger of special
  cases, the compatibility page, and the rules for pull requests, which move
  here from `AGENTS.md`;
- a link to each section of `AGENTS.md` that states a practice and has not moved
  yet.

Each entry for one of Igata's practices links to it at `v0.5.0` and says whether
dream adopts or adapts it, with a reason for each change. `AGENTS.md` sends its
reader to the statement first, and the statement comes first in the site's
Development section.

**Done when.** Each entry has been checked against dream, requirement by
requirement and recommendation by recommendation, and is true. Each rule that
moved is stated in exactly one place.

**Leaves for later.** Every practice that dream does not follow yet. The
statement does not list them, because this roadmap does. The stories of what
goes wrong, which alimanfoo/dream#1153 will write beside dreamcatcher's.

**Needs.** Stage 1, for the documents at the paths that the statement links to.

## Stage 3: Vocabulary

The question: are these the right words, and does each definition hold?

**Delivers.** `docs/development/vocabulary.md`, by Igata's Keep a Vocabulary, in
place of `concepts.md`. Each entry is cut to a definition that could replace its
term in a sentence. Explanation of how a thing works goes, once the guide in
`plugins/dream/skills/agent-mechanics/` is seen to cover it.

Each term is checked against its use in the plugin and the documentation. A term
that hardly anything uses is dropped. A longer term is kept where a shorter one
could be taken for something else, as "harness session" and "implementation
step" are. The short forms are not allowed, so that a search can check the use
of a term. Terms that are Git's or GitHub's own, such as pull request, need no
entry. Where
[Igata's vocabulary](https://github.com/alimanfoo/igata/blob/v0.5.0/docs/development/vocabulary.md)
has a term for the same concept, dream takes it, except for "session", where
dream keeps "harness session", as dreamcatcher does.

The "Replaces:" lines become one list of deprecated terms at the end. Everything
that reads those lines, or names the concepts page, follows: the stories, the
standard, the release checklist, the measurement's Method, `AGENTS.md` and the
maintainer skill. The statement of practices gains its entry.

**Done when.** Each definition can replace its term, none is circular, and a
search finds no deprecated term used for its concept outside records. The
statement records the short forms that are still in use as an adaptation.

**Leaves for later.** Writing the terms in full where dream still shortens them,
which is alimanfoo/dream#1171, after the adoption. Terms for the types of
change, beyond trimming what is there. Igata has yet to write its triage
practice, which will define them.

**Needs.** Stage 2, for the statement that its entry joins. Nothing later needs
this stage, but it comes this early so that the later documents are written in
its words.

## Stage 4: Boot sequence

The question: what must every session read, and what can wait?

**Delivers.** By Igata's Define an Agent Boot Sequence, `AGENTS.md` opens with
one numbered list of steps, in the form of scena's:

1. run `uv run uncoded sync`;
2. run `uvx pre-commit install`, if the commit hooks are not installed;
3. load the `uncoded-doc-navigation` skill;
4. read the listed documents in full, the statement of practices first.

It then says to take the steps again after compaction. `git pull origin main`
goes. It is in none of the user's other projects, and after compaction it would
merge main into a branch in the middle of its work.

The list holds every maintained document in `docs/development/` except three,
each needed only for one task: the release checklist and the measurement, for a
release, and the agent mechanics sources, for a change to that guide. The
stories stay in for every session. The list also holds `docs/compatibility.md`,
which the maintainer skill reads today and the definition of done relies on. It
replaces the list under "The enduring documents". The statement records leaving
the three out as an adaptation of recommendation 2. A later stage that adds a
document adds it to the list.

The maintainer skill loses its Boot section, because `AGENTS.md` has the session
booted before the skill is run.

An issue on Igata reports that dream has now made the same adaptation as scena.
alimanfoo/igata#43 says the recommendation can be revised if other projects find
the same need.

**Done when.** Every step is safe to take twice, on any branch, and a new
session given only `AGENTS.md` takes them all before it answers.

**Leaves for later.** The sections of `AGENTS.md` that other stages move. They
stay below the boot sequence until then.

**Needs.** Stage 2, for the statement that the sequence reads first.

## Stage 5: Documentation guide

The question: who is each document for, and how should it sound?

**Delivers.** `docs/development/documentation.md`, by Igata's Define
Documentation Conventions. It says:

- where each kind of document is kept. `.github/SECURITY.md` moves to `docs/`,
  as scena's did, and joins the site's Reference section; GitHub finds it there
  too. `specs/` stays where it is, which the statement records as an adaptation,
  as scena's does;
- that the Markdown in `plugins/dream` is the product, not documentation, and is
  not the guide's concern;
- the one register of all the documentation: one experienced British developer
  telling another, in British English. Say what that means, because an agent
  told only "British" will change the spelling and go on enthusing. It says what
  a thing does and leaves the reader to judge it, owns up to what it does not
  do, and does not sell;
- that a change which makes a maintained document untrue corrects it in the same
  pull request. This rule moves here from "The enduring documents" in
  `AGENTS.md`, and the rest of that section goes;
- which documents are maintained, and which are records: `specs/`, the
  measurement's results and the changelog's past sections;
- dream's own conventions for its site and its formatting, which move here from
  "Documentation site" and "Checks" in `AGENTS.md`.

"Maintained documents" replaces "enduring documents" everywhere. In the
standard, True documents covers the maintained documents, and Docs by purpose
refers to the guide for where things go. The README links to the start of each
kind of documentation, as Igata recommends, so that criterion no longer forbids
it.

The home page's opening and the README are rewritten in the register.

**Done when.** Every document is in the place that the guide gives it, and
"enduring documents" is found only in records.

**Leaves for later.** The register of the other pages, which is
alimanfoo/dream#1174, after the adoption. The register of the plugin's own text.

**Needs.** Stage 2, for the statement that its entry joins.

## Stage 6: Checks

The question: what does a machine hold for us, and what is left to review?

**Delivers.** `docs/development/checks.md`, by Igata's Add Automated Checks. It
says where the checks are defined, when they run, and what prevents their being
bypassed: main takes only pull requests whose lint job has passed,
administrators included, and that job runs every hook over every file. The
standard's list of what each hook enforces goes, because the configuration
already says it and the list had fallen behind. "Checks" goes from `AGENTS.md`.

**Done when.** The document agrees with `.pre-commit-config.yaml`, the workflows
and the protection that `gh api repos/alimanfoo/dream/branches/main/protection`
reports.

**Leaves for later.** New checks. Machine-checked rules in the standard says
when one is earned.

**Needs.** Stage 2, for the statement that its entry joins. Stage 5, which takes
the formatting conventions out of "Checks" before the rest of it goes.

## Stage 7: Release and changelog

The question: does writing the entry with the change work for dream?

**Delivers.** Igata's Document Your Release Process and Keep a Changelog, both
adopted. A pull request that changes something a user would notice adds its
entry to the changelog, under "Unreleased" and the heading for its kind, as Keep
a Changelog 1.1.0 lays out. Past sections stay as they are.

The release checklist no longer writes the entries. It checks that none is
missing, then puts them under the version and date. Only a release changes the
version. The rules for pull requests say so, and the definition of done gains a
question about the entry. "Releases and the manifest" goes from `AGENTS.md`:
what it says about releases moves into the release checklist, and what it says
about the manifest joins "Changing the plugin", which stage 8 moves.

**Done when.** The changelog has an "Unreleased" section holding an entry for
each change since the last release that a user would notice, and the checklist
can be followed from start to end without the old step.

**Leaves for later.** The first release made this way, which is the real proof.

**Needs.** Stage 2, for the statement and the rules for pull requests that it
holds.

## Stage 8: Rules for writing the plugin

The question: is this still how we want instructions to agents written?

**Delivers.** `docs/development/prompt-engineering.md`, which takes "The
repository", "Changing the plugin" and "Writing instructions for coding agents"
from `AGENTS.md`, except for what they say about the manifest, which goes to the
ledger of special cases. It also takes the rule on countering a tendency from
"Design rationale", and the rule on what an instruction costs from "How we
judge". The statement lists it as a practice of dream's own. The other projects
have no such document, because dream does far more prompting than they do. The
maintainer skill reviews against it, as one of the maintained documents.

**Done when.** Each rule is in the new document or has been dropped by the user
at review, and none is left in `AGENTS.md`.

**Leaves for later.** Offering any of it to Igata.

**Needs.** Stage 2, for the statement that its entry joins.

## Stage 9: Purpose

The question: what problem is dream for?

**Delivers.** `docs/development/purpose.md`, by Igata's State Your Purpose. The
user has given its substance:

- the aim is to make high-quality, long-horizon, autonomous software engineering
  possible. dream addresses part of that goal, and dreamcatcher another, so that
  together they pursue the whole;
- the tendencies of coding agents, listed under "Design rationale" in
  `AGENTS.md`, were part of the original problem and still are. The coherent
  coding guide, the review skills, `dream:smith` and `dream:less` came from
  them;
- the skills for ideation, design and planning came later, for work with a long
  horizon.

The document names the whole goal, then the part that dream takes, so that
dreamcatcher's can do the same. The list of tendencies leaves `AGENTS.md`, and
what the problem needs of it is stated here.

**Done when.** The user agrees that it says why dream exists, and it prescribes
no solution.

**Leaves for later.** How dream and dreamcatcher fit together, which is stage
10's.

**Needs.** Stage 2, for the statement that its entry joins.

## Stage 10: Product (interactive)

The question: what is dream, and what only supports it?

**Delivers.** `docs/development/product.md`, by Igata's Define Your Product.
dream is a plugin of skills for Claude Code and Codex. Most of them work on
their own, and four are also built for dreamcatcher to run under its contract.
The product is `plugins/dream` and the documentation for its users, and
everything else supports it. The standard's own account of what the plugin is
refers to this document.

Who its users are is open. It is primarily for the software and product engineer
whose work it does, but agents are users in a way too. scena's product document,
which says whom Scena is for and then what agents do for them, is a place to
start.

**Done when.** The user agrees the account of what dream is and whom it is for,
and each part of the repository falls clearly inside the product or outside it.

**Leaves for later.** Nothing.

**Needs.** Stage 2, for the statement that its entry joins.

## Stage 11: Principles (interactive)

The question: what do we reason from?

**Delivers.** `docs/development/principles.md`, by Igata's State Your
Principles. The session opens with Igata's
[meditation on principles](https://github.com/alimanfoo/igata/blob/v0.5.0/docs/techniques/meditation-on-principles.md),
so that anything distinct in dream can show itself first. Then it starts from
[scena's five](https://github.com/alimanfoo/scena/blob/main/docs/development/principles.md):
naturalness, simplicity, clarity, consistency and elegance. The last four are
already the aims of dream's standard, which then refers to the principles rather
than defining them again.

One candidate for a principle of dream's own is that an agent's tendency is not
cured by an instruction against it, but countered with structure and, where
possible, put to use. It may be naturalness said more sharply. The prompt
engineering guide has the rule that follows from it.

"How we judge" and what is left of "Design rationale" go from `AGENTS.md`. The
lessons from past triage that are left are dropped, to be thought about again
only if later triage shows the need. The maintainer skill loses the
retrospective that adds to them, and judges issues by the purpose and
principles. The rules for pull requests ask for any departure from a principle
to be stated, with its reason.

**Done when.** The user agrees each principle, and nothing outside records
refers to "How we judge" or "Design rationale".

**Leaves for later.** Questions that every proposal must answer. Igata has yet
to decide whether they are a practice or only the principles applied to a
change.

**Needs.** Stage 2, for the statement and the rules for pull requests that it
holds. Stage 9, which takes the list of tendencies out of "Design rationale"
before the rest of it goes, and writes the purpose that the maintainer skill
then judges by.

## Stage 12: Tests (interactive)

The question: what would show that a skill works?

**Delivers.** A trial, then `docs/development/testing.md`, by Igata's Test Your
Product. The user and the agent take the story of one skill that dreamcatcher
runs, and read the records of a few real rounds against it, step by step, to see
where they part. The records are on the user's machine, and may hold other
repositories' content, so only findings are published. The document then says
what this kind of test establishes, what it cannot, and when and how it is done.

**Done when.** The trial has either found a departure from the story or shown
that it would have, and the statement says truthfully how far dream follows the
practice.

**Leaves for later.** A tool that does this, which alimanfoo/dream#1048 holds
and which needs requirements and a design of its own. Evals, which cost too much
for skills that work over many turns. The skills used in conversation, which
dreamcatcher does not run.

**Needs.** Stage 2, for the statement that its entry joins.
