# Lesson 10: Tests You Trust

[Slides (PDF)](../slides/10-tests-you-trust.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Test Designer

Use it before the code exists, or without showing the code.

```text
Design tests for this rule: <rule in plain words>.
Do NOT read the implementation: test the rule, not the code.
1. Ask me about every unclear word ("up to", "from", "empty").
2. Table: group | example | borders | expected result.
   Calculate expected values by hand and show how.
3. Add 5 nasty but legal inputs a real user could send.
4. I cross out or add rows. Only then write the tests,
   one behaviour each, with names that read like sentences.
Run them. If one is red, do not touch the test: tell me who
is wrong, the code, the test, or the rule.
```

**Why it works:** tests copied from the code repeat its mistakes.

## Prompt 2: The Saboteur

Use it to test your tests, above all the ones an AI wrote.

```text
Sabotage <file> on a separate git branch. All tests are green.
Make ONE small change at a time, run the tests, undo it:
- turn < into <=, + into -, true into false
- delete one line, return early, return an empty result
Show a table: change | caught by which test | or SURVIVED.
A survivor means: a bug could live here and nobody would know.
For each survivor, write the one test that kills it, or
explain why the change makes no difference.
At the end, prove the original code is unchanged (git diff).
```

**Why it works:** it measures if tests notice, not if they run.

## Prompt 3: The Flaky Hunter

Use it when somebody says: “just run it again”.

```text
The test <test> is sometimes red. Do not add sleep or retry.
1. Collect evidence: run it 50 times alone, then with all
   tests, then in random order. Report the numbers.
2. List every hidden input: clock, time zone, random, files,
   network, shared data, order, language of the computer.
3. For each suspect, FORCE the failure. No proof, no guilt.
4. Fix the cause: make the hidden input visible.
5. Run it 50 times again and show the numbers.
Tell me honestly: was the test wrong, or did it find a real
bug that also happens to our users?
```

**Why it works:** numbers before and after; flaky can mean a real bug.

## Prompt 4: Red Light First

Use it for every bug report, large or small.

```text
Bug: <what the user did, expected, and got>.
1. Do not fix anything. Write the smallest test that shows
   this bug. Run it and show me the red message.
2. Is it red for the RIGHT reason? Explain in one sentence.
3. Now make the smallest change that turns it green.
4. Run ALL tests. Never edit, skip or weaken an old test
   to make it pass. If one turns red, stop and tell me.
5. Look for brothers of this bug: same mistake, other place.
   List them, do not fix them yet.
```

**Why it works:** rule 4 closes the shortcut of changing the test.
