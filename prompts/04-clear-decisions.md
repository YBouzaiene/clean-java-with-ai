# Lesson 4: Clear Decisions

[Slides (PDF)](../slides/04-clear-decisions.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Missing Else

Use it before you say: “this method is finished”.

```text
Read @<file>. Do not edit. For every if without an else, and
every switch without a default, fill a table:
line | what happens if it is false | intended or forgotten?
Mark FORGOTTEN only if you can give a real input that goes wrong.
Then list what the code assumes but never checks:
file exists, list not empty, input valid, user logged in.
Ask me about the 3 riskiest. I decide, then you write the tests.
```

**Why it works:** a real input is required, so no empty warnings.

## Prompt 2: The Condition Untangler

Use it on a condition you must read three times.

```text
Look at the condition in <method>, @<file>. Before any edit:
1. Say the rule in one plain sentence. I confirm or correct it.
2. Build a truth table of every combination that matters.
3. Mark checks that protect others (null, length, empty):
   their order must survive.
Then rewrite it with positive, named booleans.
Prove it: a test runs old and new over the whole table.
If one row differs, show me that row. Do not hide it.
```

**Why it works:** a truth table is proof; “looks equal” is not.

## Prompt 3: The Border Patrol

Use it for prices, grades, ages, dates and limits.

```text
Check the ranges in <method>, @<file>. Do not fix yet.
1. Draw the number line: which branch wins for each part?
2. List gaps, overlaps and branches that can never run.
3. For each border give 3 values: below, exactly, above.
4. Add extremes: 0, negative, very large, NaN if it is a double.
Show expected and real result side by side. If the expected
value is not written anywhere, ask me. Never assume it.
After my answers: write the tests first, then the fix.
```

**Why it works:** you own the business rule; AI searches the holes.
