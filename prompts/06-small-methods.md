# Lesson 6: Small Methods

[Slides (PDF)](../slides/06-small-methods.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Honest Name Test

Use it on code that you call but never read.

```text
Test the methods in @<file> for honesty. Do not edit.
1. Read ONLY name, parameters and return type. Write what a
   caller would expect, in one sentence.
2. Now read the body and what it calls. List every effect:
   files, database, fields, changed parameters, network.
3. Show me only methods where 1 and 2 disagree.
4. For each: give the brutally honest name. If it needs "and",
   show how to split it. Then ask me which one to fix first.
```

**Why it works:** expectation first, reality second.

## Prompt 2: The Path Explorer

Use it when a small method still feels difficult.

```text
Explore <method> in @<file>. Do not refactor yet.
1. Count its cyclomatic complexity. Show me each +1.
2. Make a table: one row per path, with a real input,
   the real result, and whether the result makes sense.
3. Point at rows nobody would sell, pay or accept.
   Ask me: bug, or strange but correct?
4. Turn the table into tests. Then suggest ONE extraction
   that removes most paths, and prove the tests still pass.
```

**Why it works:** it looks at results, not only at style.

## Prompt 3: The Contract Writer

Use it before you write a new method.

```text
I need a method that <goal>. No code yet. Interview me:
1. What comes in, and which values are forbidden?
2. What comes out: normal case, nothing found, failure?
3. What may it change? If nothing, write "changes nothing".
Then write the contract: signature, 3 lines of Javadoc,
and 5 example calls with results, 2 of them nasty.
If the description contains "and", propose two methods.
I write the body. You run the 5 examples against it.
```

**Why it works:** a clear promise first, your code second.
