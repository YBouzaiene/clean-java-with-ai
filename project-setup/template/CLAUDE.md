# <Project name>

<One sentence: what the project does, and for whom.>

## Commands
- Build: `mvn compile`
- All tests: `mvn test`
- One test class: `mvn test -Dtest=CartTest`
- Format: `<your formatter command, for example mvn yourformatter:apply>`

## What the code does not show
- Decisions and their reasons are in `docs/decisions/`.
- Trap: <something that looks right here but is wrong>
- Required environment variables: <name and purpose, never the value>

## How we work
- Start only with a ready ticket. If something is missing, ask.
  - Feature: goal, acceptance criteria, non-goals.
  - Bug: observed, expected, steps to reproduce.
  - Maintenance: problem, expected outcome.
- One branch per ticket: `issues/<number>-<short-name>`.
- End commit messages with `(#<number>)`.
- Stay inside the ticket. Report other problems, do not fix them.
- Done means: the checklist in `.github/pull_request_template.md` is met, with real output.
- No TODO in the code. Propose a maintenance ticket.
