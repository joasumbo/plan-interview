# Question bank

Starting points for when the open decisions are not obvious. Pick the few that matter for
this piece of work, rewrite them in the user's terms, and attach your recommendation. Never
paste this list at the user.

Each question is here because getting it wrong tends to cause a rewrite, not a tweak.

## Goal and audience

- Who triggers this, and how often? (A daily admin task and a per-request user path need
  different care.)
- What are they doing today instead? (The workaround tells you the real requirement.)
- If this shipped with only one thing working, which thing?
- Is this for production, a demo, or a one-off script? (Changes how much hardening is worth.)

## Scope

- Is there an existing screen, endpoint or command this extends, or is it new?
- Which related request are we explicitly not doing now?
- Does this need to work on mobile, offline, in other languages, for other roles?
- Is there a migration of existing data, or does it only apply going forward?

## Data and edge cases

- Where does the data come from, and who can change it?
- What happens with zero items? With one? With far more than today?
- What if the same action is submitted twice, or by two people at once?
- What if an external service is slow, down or returns something unexpected?
- Who must not see this data? What happens when they try?
- Is anything here personal or regulated data that needs deleting, masking or logging?
- Time zones, currencies, encodings: which ones, and stored how?

## Constraints

- Any library, service or pattern that is required or forbidden?
- What must keep working exactly as now? (Public APIs, file formats, other teams' code.)
- Is there a deadline that should shape the scope?
- Budget limits: API costs, hosting, bundle size, query time?
- Who reviews or deploys this, and do they need anything from us?

## Acceptance

- What will you check first when you try it?
- Which cases must have automated tests?
- Is there a sample input and expected output we can agree on now?
- What would make you say "this is not what I meant"?

## Domain-specific prompts

**CLI tools:** flags vs config file, exit codes, output for humans vs for pipes, Windows
support.

**Web UI:** empty, loading and error states; what happens on narrow screens; keyboard use;
which existing components to reuse.

**APIs:** versioning, auth, pagination, idempotency, error format, who consumes it.

**Data pipelines:** reruns and partial failures, ordering, backfill, where bad rows go.

**Integrations:** sandbox access, credentials handling, webhooks vs polling, retry policy.
