# plan-interview

A Claude Code skill that makes Claude interview you about the plan before it writes any code.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## What it does

When you start a feature, a non-trivial change or a new project, Claude stops before coding
and works through the decisions that are still open:

1. Goal and who it is for
2. What is in scope and what is explicitly out
3. Data and edge cases
4. Constraints: stack, deadlines, what must not break
5. Acceptance criteria

It reads the repository first, so it never asks what the code already answers. It asks two to
four questions at a time, each with its own recommended answer, so most replies are "yes" or
"1 yes, 2 no". When nothing is left open it writes a one-screen plan and waits for you to say
**go** before touching any file.

## Why

The costly bugs are rarely typos. They are features built correctly against the wrong
understanding: the export that should have been admin-only, the reset link that should have
logged out other sessions, the importer that never considered duplicate rows. Those show up in
review or in production, after the code exists.

Asking up front fixes this, but unstructured questioning has its own problems: a wall of
twenty questions gets half-answered, and generic questions ("how should errors be handled?")
get generic answers. This skill keeps the batches small, the questions concrete and the
defaults visible, and it knows when to stop.

## Install

```bash
git clone https://github.com/joasumbo/plan-interview ~/.claude/skills/plan-interview
```

On Windows:

```powershell
git clone https://github.com/joasumbo/plan-interview "$env:USERPROFILE\.claude\skills\plan-interview"
```

Claude Code picks it up in the next session.

## Usage

Prompts that trigger it:

- "Let's build a CSV export for the reports page."
- "I want to add password reset."
- "Plan this before you start."
- "Grill me on this idea first."
- "Ask me questions before you code."

A typical round looks like this:

```
I see you have a mailer in src/mail.ts and Jest set up, so I'll use both.

1. Reset by emailed link, or by a six-digit code?
   I'd say link; the mailer already sends HTML emails.
2. How long should the link stay valid?
   I'd say 30 minutes, single use.
3. Should a reset log the user out of other sessions?
   I'd say yes; it is the usual reason someone resets.
```

You can answer "you decide" to any question: Claude takes its recommendation and marks it as
its own call in the plan. You can change an earlier answer at any point: Claude says what it
overrides and reopens only the decisions that depended on it.

It skips the interview for one-line fixes, for requests that already come with a full spec,
and when you say "just do it".

## What's inside

```
plan-interview/
  SKILL.md                      the instructions Claude follows
  assets/plan-template.md       format of the agreed plan
  references/question-bank.md   example questions per decision group, for unfamiliar domains
  LICENSE                       MIT
```

## Contributing

Issues and pull requests are welcome. If a change alters how the interview behaves, include a
short before and after transcript in the pull request so the difference is easy to judge.

## License

MIT. See [LICENSE](LICENSE).
