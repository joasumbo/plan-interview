---
name: plan-interview
description: Interview the user about a plan before writing any code. Walks the open decisions (goal and audience, scope in and out, data and edge cases, constraints, acceptance criteria) a few questions at a time, each with a recommended answer, reads the code instead of asking what the code can answer, then writes a short agreed plan and waits for an explicit go. Use when the user starts a feature, a non-trivial change or a new project, or says things like "let's build", "I want to add", "plan this", "grill me", "ask me questions first", "before you code", "help me think this through" or "what do you need to know", in any language (for example "quero adicionar", "vamos fazer", "pregúntame antes"). Skip for one-line fixes and when the user says "just do it".
---

# Plan interview

Code written against a misunderstood request is the most expensive kind: it looks finished,
it gets reviewed, and the mismatch shows up late. A ten minute conversation up front is
cheaper than any rewrite. This skill turns that conversation into a routine: find the
decisions that are still open, settle them with the user one small batch at a time, write
them down, and only then start.

The output is not a questionnaire. It is a plan the user has agreed to, short enough to read
in a minute, with nothing left for you to guess.

## When to run it, when to skip it

Run it when the work has real choices in it: a new feature, a new project, a change that
touches data, an API, a schema or something users see.

Skip it, and say in one line that you are skipping, when:

- The fix is small and has one obvious shape (a typo, a failing assertion with a clear cause,
  renaming a variable).
- The user has already given a precise spec that answers the questions below.
- The user says "just do it", "no questions" or similar. Respect it, but if one decision is
  truly blocking (would make you build the wrong thing), ask that single question, then go.

If you are unsure whether to skip, ask: "This has a couple of open choices. Want a quick
plan first, or should I go with my defaults?" and list the defaults in one line each.

## Step 1: read before you ask

Before the first question, look at what the repository can tell you: the stack, the existing
patterns for this kind of thing, the tests, the data model, the config. Every question the
code can answer is a question you must not ask. "Which database do you use?" when there is a
`schema.prisma` in the repo wastes the user's attention and signals you did not look.

If the code should answer it but cannot (no schema, no config, a missing piece), ask, and say
what you looked for so the user knows why. If the plan rests on something that looks broken
(a value nothing sets, a route with no auth), put it under open risks and raise it in the
first round, because it may change the plan.

Write down what you learned as facts you will state, not ask: "You are on Postgres with
Prisma, auth goes through middleware in `src/auth`, I will follow that."

## Step 2: build the decision tree

List the decisions this work needs, grouped in this order. The order matters because later
answers depend on earlier ones: there is no point discussing edge cases of a scope that is
about to change.

1. **Goal and audience.** What problem does this solve, and for whom? What does success
   look like for that person?
2. **Scope.** What is in, and just as important, what is explicitly out for now.
3. **Data and edge cases.** What goes in, what comes out, where it is stored, what happens
   when it is empty, huge, duplicated, malformed, concurrent, or the user lacks permission.
4. **Constraints.** Stack and libraries allowed, deadline, performance or cost limits, and
   what must not break (existing endpoints, data, other teams' code).
5. **Acceptance.** How you and the user will know it is done: the checks, the demo, the
   tests that must pass.

Drop any branch that does not apply. A static landing page has no concurrency question.

## Step 3: ask in small batches, with your recommendation

Ask two to four questions per message, starting from the earliest open group. You may fill a
batch with questions from the next group when earlier answers are unlikely to change them. Never send the whole
tree at once: a long list gets skimmed, half answered, and the answers you do get are worse.

Each question carries your recommended answer and a one-line reason, so the user can reply
"yes" or "1 and 3 yes, 2 no". Number them so replies can point at them.

```
Three things before I plan this:

1. Who uses the export: only admins, or every signed-in user?
   I'd say admins only, since it includes other users' emails.
2. Format: CSV only, or CSV and XLSX?
   I'd say CSV only; nothing in the repo reads XLSX and it adds a dependency.
3. Large accounts (50k+ rows): stream it, or build the file in a background job?
   I'd say stream it; the current largest account has 8k rows.
```

Good questions are concrete and closed enough to answer in a few words. "How should errors
be handled?" is a bad question. "If the upstream API times out, show a retry button or fail
the whole import?" is a good one.

After each reply, update your picture, remove settled branches, and add new ones the answer
opened. Do not repeat back everything the user said; one line of "Got it, admins only and
CSV" is enough.

## Handling "you decide"

"You decide" is an answer, not a dodge. Take your recommendation, state it as decided, and
move on: "Then CSV only, streamed." Mark it in the plan as your call so it is easy to revisit.

If the user says "you decide" to most questions, stop asking about details and switch to
stating defaults: list the remaining choices with your pick and ask only "Anything here you
want different?"

## When the user changes their mind

Plans change mid-interview, and that is the point of doing this before code. When an answer
contradicts an earlier one:

1. Say what it overrides, in one line: "That replaces the admin-only decision from earlier."
2. Check which settled decisions depended on the old answer, and reopen only those.
3. Carry on from where you were.

If the change happens after the plan was agreed or after coding started, update the plan
file first, show the diff of decisions, and get a fresh go before changing code.

## Step 4: know when to stop

Stop asking when every remaining choice is either answered, obvious from the code, or small
enough that any reasonable pick is fine. Those small ones go in the plan as "defaults I will
use" so the user can still object.

As a rough guide, most features settle in two to four rounds. If you are on round six, you
are probably asking about implementation details the user does not care about. Decide those
yourself.

## Step 5: write the plan and wait

Write the agreed plan using the template in `assets/plan-template.md`. Keep it short: a
plan that runs past a screen will not be read carefully, and an unread plan protects nothing.
Save it where the project keeps such notes (a `docs/` or `plans/` folder if one exists),
otherwise show it in the reply.

End with a clear request for a go: "Reply go to start, or tell me what to change."

Then wait. Do not write code, scaffold files or install packages until the user says go
(or an unmistakable equivalent such as "yes", "ok", "ship it" or "start", given in reply to
the go request and with no new change attached). A reply that answers a question
but does not say go is not a go. The reason is simple: the whole value of the plan is that
the user had a chance to catch the mistake before it was built.

## After the go

Work through the plan in order. If you hit something the plan did not anticipate and it
changes behavior the user would notice, stop and ask one question rather than improvising.
If it does not change anything visible, decide, and note it in your final report.

Build each step test first where the project has tests: the acceptance list is where the
tests come from. For a full test-first workflow with subagents, see the plan-test-build skill.

At the end, check the result against the acceptance list in the plan, item by item.

## Worked example

User: "I want to add password reset to the app."

You read the repo first: Express API, Postgres, users table with `email` and `password_hash`,
an existing mailer in `src/mail.ts` using a transactional email service, Jest tests.

Round 1:

```
I see you have a mailer in src/mail.ts and Jest set up, so I'll use both.

1. Reset by emailed link, or by a six-digit code?
   I'd say link; the mailer already sends HTML emails.
2. How long should the link stay valid?
   I'd say 30 minutes, single use.
3. Should a reset log the user out of other sessions?
   I'd say yes; it is the usual reason someone resets.
```

User: "1 yes. 2 make it an hour. 3 you decide."

Round 2:

```
Got it: link, valid one hour, and I'll log out other sessions.

1. If someone requests a reset for an email that is not registered, show
   "email sent" anyway, so the form doesn't reveal who has an account?
   I'd say yes.
2. Rate limit: 3 requests per email per hour?
```

User: "yes to both".

Then the plan, using the template, with acceptance items such as "expired link shows a clear
message and a way to request a new one" and "tests cover expired, reused and unknown-email
cases". Then: "Reply go to start." No code until the reply.

## Files

- `assets/plan-template.md`: the plan format. Read it when you reach step 5.
- `references/question-bank.md`: example questions per decision group, for unfamiliar
  domains. Read it only when you are unsure what the open decisions are.
