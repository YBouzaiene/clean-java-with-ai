# Lesson 8: Clean Modules

[Slides (PDF)](../slides/08-clean-modules.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Moving Company

Use it on your biggest Util or Helper class.

```text
We are moving out of @<file>. Do not move anything yet.
1. Make a card for each method: what it does, what data it
   needs, who calls it, what changed with it in git history.
2. Group the cards. Two rules: same subject, same reason
   to change. Show me methods that fit nowhere.
3. Name each group. Forbidden: Util, Helper, Manager, Common.
4. Show the new home of each method, and dead ones to delete.
I approve one group. Move only that one, fix the callers,
run the tests, and stop.
```

**Why it works:** git history shows what really belongs together.

## Prompt 2: The Ripple Test

Use it to measure coupling with a real question.

```text
Imagine this change: <new rule or new technology>.
Do not implement it. Trace the ripples through the repo:
1. Which files must change, and in what order?
2. Which would still COMPILE but give wrong results?
   These are the dangerous ones: show the exact line.
3. For each ripple: is the reason a flag, shared data,
   an open field, or a copied rule?
Draw the modules as boxes, one arrow per dependency.
Then: which ONE connection should we loosen first, and how?
```

**Why it works:** you see the cost of change before you pay it.

## Prompt 3: The Black Box

Use it to test if your module is understandable from outside.

```text
Look ONLY at the public methods and comments of <module>.
You are not allowed to read any method body.
1. Write a small program that uses it for: <real task>.
2. List every moment when you had to guess: units, order of
   calls, null, errors, side effects.
3. Now read the inside. Which guesses were wrong?
4. Improve the door, not the inside: better names, types or
   comments, so that the next reader does not need to guess.
Also list public methods that nobody outside uses.
```

**Why it works:** every guess is a future bug of a colleague.
