# Issue types

Each issue is a bug report, an enhancement proposal or a maintenance task, and
has a label that says which.

Each type has a template in `.github/ISSUE_TEMPLATE/`.

A sub-issue needs no label or template of its own. Without a label, it has the
same type as its parent issue.

## Bug report

A bug report describes a possible defect, in which dream doesn't do what it's
meant to. For example, a skill might skip one of the steps in its story. Its
label is `bug 🦠`, and its template is `bug-report.md`.

## Enhancement proposal

An enhancement proposal describes a proposed change to what dream does, or an
addition to it. For example, it might propose a new skill, or a different way
for a review to report its findings. Its label is `enhancement 🚀`, and its
template is `enhancement-proposal.md`.

## Maintenance task

A maintenance task describes work on the upkeep of the project, which leaves
what dream does as it is. For example, a rule that two skills state might move
to one shared file. Its label is `maintenance 🛠️`, and its template is
`maintenance-task.md`.
