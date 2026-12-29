# Lesson 5: Loops That End

[Slides (PDF)](../slides/05-loops-that-end.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Loop X-Ray

Use it when a loop gives a result you do not understand.

```text
Help me trace the loop in <method>, @<file>. Do not fix it.
1. Choose a tiny input: 3 items, one of them unusual.
2. Draw an empty table: round | variables | condition | output.
3. I fill in the first 3 rounds. Correct only my wrong cells.
4. Run the real code with prints and compare with my table.
5. Ask me: in which round did my picture become wrong?
Repeat with 0 items and with 1 item. Then I propose the fix.
```

**Why it works:** you find the exact round where your idea breaks.

## Prompt 2: The Proof of the End

Use it for every while before it goes to production.

```text
Find every while loop and every retry in @<folder>. No edits.
For each one, try to make it run forever:
1. Name the value that must change to reach the end.
2. List every path, also continue and exceptions: which path
   does NOT change that value?
3. Give me the exact input that freezes it, and a test with
   a 2-second timeout that proves it.
If you cannot break it, explain in two sentences why it ends.
"It should end" is not an answer.
```

**Why it works:** AI plays the attacker, not the friend.

## Prompt 3: The Loop Surgeon

Use it on a loop that does more than one job.

```text
Examine the loop in <method>, @<file>. First the diagnosis:
1. List its jobs. More than one? Name each with a verb.
2. Mark every line that controls the loop, and every exit.
3. Which jobs need the same round, which could run alone?
Then offer 3 versions: named methods, separate loops, stream.
For each: what gets clearer, what gets worse, cost for a
million items. Recommend one, but let me choose.
Test before the operation: 0 items, 1 item, many items.
```

**Why it works:** you compare options, not just accept one.
