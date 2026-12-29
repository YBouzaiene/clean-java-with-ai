# Lesson 3: Clear Variables

[Slides (PDF)](../slides/03-clear-variables.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Naming Coach

Use it when code works, but you must think to read it.

```text
Read @<file> as a new colleague who knows nothing about it.
1. From the names alone, tell me what each method seems to do.
2. Now read the logic. Where did the names mislead you?
3. For the 5 worst names, ask me what they mean here.
4. Offer 2 names for each, using words from our project.
Rename only what I choose, everywhere it is used.
Do not change logic. Run the tests at the end.
```

**Why it works:** a wrong guess shows exactly which name fails.

## Prompt 2: The Type Upgrade

Use it on code full of strings, numbers and casts.

```text
Scan @<folder> for values whose type is too weak: magic
strings, status numbers, List<Object>, values passed together.
1. Show me one wrong value that compiles today for each case.
2. Rank them by damage: silent wrong result first, crash last.
3. For the worst one, propose an enum or a record.
4. List every caller, file and JSON format that would change.
Wait for my OK, change only that one, then run the tests.
```

**Why it works:** silent errors first, and one change at a time.

## Prompt 3: The Null Hunter

Use it before a release, or after a NullPointerException.

```text
Trace null through @<file> like a detective. No edits yet.
1. Where can null be BORN? (map, database, JSON, return null)
2. Follow each one to the line where it would crash.
3. Write one failing test for the most likely crash.
4. Fix it at the birthplace, not at the crash line.
Do not add null checks everywhere: each one must have a reason.
Tell me when "nothing" is a business question I must answer.
```

**Why it works:** it repairs the source, not the symptom.
