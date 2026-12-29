# Lesson 7: When Things Fail

[Slides (PDF)](../slides/07-when-things-fail.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Disaster Rehearsal

Use it before your code meets real users.

```text
Read the feature in @<folder>. Be the worst day of its life.
1. List every contact with the outside world: files, network,
   database, user input, clock, other services.
2. For each: missing, slow, wrong format, no permission, full.
3. Follow the code. What does the USER see in each case?
4. Rank: silent wrong data first, clear error message last.
Show the top 5 as a table with the exact line. No fixes yet.
Ask me what the program should do. Then simulate one for real.
```

**Why it works:** it asks what the user sees, not the compiler.

## Prompt 2: The Silence Breaker

Use it on every project you inherit.

```text
Search @<folder> for places where errors disappear:
empty catch, catch that only prints, catch (Exception),
ignored return values, return null or -1 after an error.
For each, tell the story in 2 lines:
  "When <problem>, the user sees <...> and we know <...>."
Sort by damage. Mark those where silence is a good decision.
Fix only the first one: log with context, message for a human,
and a test that forces the error. Then wait for my review.
```

**Why it works:** a story shows damage; a warning list does not.

## Prompt 3: The Midnight Test

Use it to check your messages and logs.

```text
Force this failure in a test: <failure> in <feature>.
Show me only two things: the user's screen and the log lines.
Then play two people who have NOT seen the code:
1. The user, 60 years old: what do I understand? What do I do?
2. The engineer on call at midnight: can I name the cause and
   the affected record within 5 minutes? What is missing?
Improve message and log until both say yes. Check that all
resources are closed and no secret or password is logged.
```

**Why it works:** messages are judged by their readers.
