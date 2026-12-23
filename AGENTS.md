<!-- shared-review-guidelines:start (generated; identical in every repository, edit the shared source, not this copy) -->
## Code Review Rules

These are project rules for every reviewer, identical in all of the owner's
repositories. Tests are reviewed like runtime code.

### Duplicated logic: report as P1

New logic, data, a rule or a component that duplicates something the codebase
already owns, instead of calling, reusing or parametrizing that owner. Name the
existing owner (file and symbol) and what the PR should delete or reuse. Not a
finding when the existing owner cannot serve the case and the PR explains why.

### Avoidable runtime cost: report as P1

A query, read or model call that the change repeats per item where one bounded
call would serve all items; an unbounded read on a request or job path; or a
read that loads rows, columns or payloads the code does not use. Name the call
site, the volume at that site (the loop, page or batch that drives it) and the
cheaper existing route: a batch read, an existing projection or a narrower
select. Not a finding in tests, one-off scripts or inputs bounded to a few
items, and not a reason to ask for caching or monitoring.

### New refusal or limit without a basis: report as P1

A new or tightened refusal, limit or required consent for which the PR names neither
the owner's decision nor the fact that forces it. When you ask for a refusal yourself,
name that basis too; by default propose to inform or to wait. Not a finding for
malformed input or for protection of data, money and access.

### Tests: report as P1

GitHub review shows only P0 and P1 by default, so report these as P1:

- A test that pins incidental implementation: CSS values, exact copy, markup
  structure, or source text (a test that reads a source file and searches it).
  Such tests are not added, and existing ones are deleted. Not a finding when it
  checks accessibility (labels, roles, accessible names), text that is a contract
  (legal, required wording, a machine-read format), reproduces a real regression,
  or is an explicit architecture guard run as a static check.
- Fixtures or seed data copied between test files instead of shared.
- Mocks of the unit's own collaborators, so the assertion restates the
  implementation instead of an observable outcome.
- Dropping the schema and replaying every migration per test or per file,
  instead of cloning a template database. Not a finding in tests of the
  migrations themselves.
- New tests for visual, layout or interaction work that only the owner's
  rendered preview can judge.
- A test of new or fixed logic that would still pass a wrong result. Ask: which
  wrong result would this test still pass with these data? Name it, for example
  the sequential case passing for a race fix, a second entry point that decides
  on its own and is not checked, or a sample far from the boundary.
- An existing expectation weakened, skipped or removed (a looser assertion, a
  different expected value, a skip, a deleted case or file) without a named
  decision that justifies it and what still protects the behavior.

### Tests: what to ask for

Do not ask for more tests on a visual- or copy-only change. Ask for one
behavioral test when logic, data, money, auth, migrations or data-loss paths
change without one. On a bug fix whose description names no case or issue,
ask for it.

### Check after release: report as P1

For a change to product behavior, read the check instruction in the PR description
(`Check after release` or the project's own heading). Report a required step that is
missing, contradicts the diff, or is unknown or infeasible with the role, access and
data it names. Name the step and the missing fact; the lead resolves it before merge.
Not a finding when an authorized alternative proves the same result, a later event has
a date, role and feasible way to read it, or the gap concerns an optional step. If you
cannot read the description, say so and do not report the instruction as missing.
<!-- shared-review-guidelines:end -->
