---
name: Implementation task
about: One buildable unit of work, built whole by one pull request and judged by its features
title: ""
labels: []
assignees: []
---

## Problem

<!-- What is wrong or missing, and why it matters, for a reader who was not
there when it was discussed. Say what, never how: where the code goes and how
it is built are the builder's to decide. -->

## Traces to

<!-- The requirement this builds, its revision and the criteria in scope:
`FR-XXX-000 rev N [criteria: id, id]`. For untraced defect work: `none (defect)`. -->

## Tests

<!-- Name every test this issue adds. A test that is not named here is not
written; if the build shows that one is missing, it comes back here first.

FEATURES. A feature is one complete behaviour: somebody wants something, does it
from start to finish, and gets what they came for. Most issues have one. What can
go wrong on the way (a refusal, a bad value, a second try) is a step inside it,
not a scenario of its own. One feature may prove several criteria.

It is a unit test in Gherkin, and does not belong here, when:
  - it makes one call and checks one value or one message
  - only somebody who has read the code would know why it matters
  - another feature already goes through the same thing

  No:   Scenario: An empty name is refused
          When legion init is given an empty name
          Then it says that a name is needed
  Yes:  Scenario: A person sets legion up
          Given a machine where legion has never been set up
          When a person runs legion init, leaves the name empty, is asked again,
            and gives one
          Then legion starts, and answers to that name

UNITS. A unit test exists because we could not be sure of the logic just by
reading it, and no feature proves it: maths against known answers, a rule over
very many inputs, an order of events that a feature cannot force. One exception:
a rule that is easy to read, but would lose data, leak it or let somebody in if
it broke quietly. One line each: what it proves, and which of these it is. "none"
is the usual answer.

NEVER: the same thing tested twice, a wrapper or a getter, the wording of an
error, or a test written for coverage. Coverage is not a gate, and a line that no
test reaches is not a reason to write one.

Say where the feature file lives, mirroring the source tree: behaviour whose
entry point is `src/a/b.rs` is in `tests/a/b.feature`. When it is generated from
a requirement it is never hand-edited, and its header has the requirement's id
and revision. -->

- Feature file:
- Features:
- Units: none

## Acceptance criteria

<!-- Traced work: do not restate the requirement. Done when the features named
above pass. List only what a feature cannot carry, by evidence kind:
  - event: the real occurrence that proves it, and who records it
  - artifact: the file and the text checked at the pull request's head
  - research: the toy it waits on
Untraced defect: the behaviour that was broken, whole, as one feature. When a
feature already covers it, add the case to that one. Steps name only what a cited
contract exposes, never endpoints, fields, tables or invented example data.

Every criterion is checkable against this issue's own pull request. Nothing is
deferred to another issue, another pull request or a release; when this issue
needs another's work, that issue comes first. Steps the gates already record
(tests, review, verify) do not belong here. -->

- [ ]

## Out of scope

<!-- What this deliberately does not do, and where that work lives. -->

## Notes

<!-- Evidence, links, prior art. -->
