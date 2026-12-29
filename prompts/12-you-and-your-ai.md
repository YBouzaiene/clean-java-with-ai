# Lesson 12: You and Your AI

[Slides (PDF)](../slides/12-you-and-your-ai.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Clear Order

Use it when your wish is still one sentence long.

```text
I want: <my one sentence>. Do not write any code yet.
1. Show me 3 different ways to understand this sentence, each
   with one example where the results differ.
2. List what I did not say: order, limits, empty input, wrong
   input, null, size, what may change and what may not.
3. Ask me at most 5 questions, the most important first.
4. Turn my answers into a precise order: signature, rules,
   3 examples with results.
I approve it. Then write the code, and check it against
exactly these examples.
```

**Why it works:** you see the misunderstanding before it becomes code.

## Prompt 2: The Honest Intern

Use it directly after the AI has written code for you.

```text
Now review your own code as if a stranger wrote it.
1. List every class and method you call that is not ours.
   For each: where is it documented? Compile to prove it.
2. Check these types one by one, with evidence: misread
   request, missing edge case, missing branch, wrong formula
   or order, identical branches, incomplete code, wrong API use.
3. Run it with a value I can check by hand, with an empty
   input, and at each limit. Show the real output.
4. Finish with: PROVED (you ran it), BELIEVED (you did not),
   NOT CHECKED. Be honest: an empty BELIEVED list is suspicious.
```

**Why it works:** it must separate what it ran from what it hopes.

## Prompt 3: The Tournament

Use it when there is more than one good way.

```text
Problem: <task with examples>. Let three versions compete.
1. Write 3 really different versions, not 3 dresses for one
   idea. Give each a one-line motto.
2. Before you run anything, write a table of test inputs:
   normal, empty, limits, and one mean but legal case.
3. Run all versions on all inputs. Show the full table with
   the real results. A crash stays visible.
4. Compare the survivors: readable, simple, easy to change.
5. Name a winner, and the situation where another one wins.
I choose. Delete the losers, keep the test table as tests.
```

**Why it works:** facts choose the winner, not the most convincing text.

## Prompt 4: The Careful Renovator

Use it on old code that works, but nobody likes.

```text
Renovate @<file>. First you are the inspector, then the builder.
INSPECT: list problems by our CLAUDE.md, worst first. For each:
  line, rule, what can go wrong. Separate BUGS from STYLE.
STOP. I mark what we do. Bugs are my decision, not yours.
PROTECT: write tests that record what the code does TODAY,
  boundary values included, even where it looks wrong.
BUILD: style only, one step at a time, tests after each step.
COMPARE: run old and new on many inputs. Show every difference.
  Expected differences: none. If there is one, undo it.
REPORT: what is clearer now, and which bugs still wait for me.
```

**Why it works:** cleaning and changing rules never happen together.
