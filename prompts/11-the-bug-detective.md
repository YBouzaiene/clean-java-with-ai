# Lesson 11: The Bug Detective

[Slides (PDF)](../slides/11-the-bug-detective.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Detective’s Partner

Use it when you are about to say: “I think I know what it is”.

```text
Bug report: <did, expected, got>. We investigate. NO code edits.
1. Separate the facts (seen) from the opinions (assumed).
2. Reproduce it with the smallest input. If it does not appear,
   list what is different: earlier actions, data, time, version.
3. Give me 4 suspects, at least one that annoys me. For each:
   "If this is true, we will see <X>. If we see <Y>, it is dead."
4. Run the cheapest experiment that kills the most suspects.
5. Update the table: dead, alive, new. Repeat until one is left.
My favourite theory is <theory>. Try hardest to kill that one.
```

**Why it works:** it attacks your favourite, so you do not have to.

## Prompt 2: The Time Machine

Use it when something used to work.

```text
<feature> worked in <version or date> and is broken today.
1. Write a small script that says good or bad for ONE version:
   exit 0 good, 1 bad, 125 if this version cannot be built.
2. Prove the script: good on the old version, bad today.
3. Run git bisect with it. Show each step in one line.
4. For the guilty commit: which exact line, and what did the
   author want to achieve? Do not blame, explain.
5. Is it the cause, or did it only wake up an older bug?
Run git bisect reset at the end. No fix before I agree.
```

**Why it works:** question 5 separates the trigger from the cause.

## Prompt 3: The Smart Duck

Use it when you are stuck and want to find it yourself.

```text
You are my rubber duck, but a smart one. I explain, you ask.
Rules: one question at a time. Never name the bug, even if
you see it. Never show code.
- When I say "obviously" or "it cannot be", ask: how do you
  know? Did you see it, or do you believe it?
- When I jump, bring me back to the last proven fact.
- After 5 questions, repeat my story in 4 sentences and mark
  the weakest one.
If I write HINT, give me the file, not the line. If I write
GIVE UP, explain it, and which question would have found it.
```

**Why it works:** you train the detective, not only solve the case.

## Prompt 4: The Case File

Use it after every bug that cost more than an hour.

```text
The bug is fixed. Read our session, the diff and the test.
Write a case file, one page, no blame, simple words:
1. Symptom: what the user saw. Damage: who, how many, how long?
2. Cause: ask why until the answer explains every fact.
3. The clue that solved it, and the clue we ignored.
4. How long did we follow a wrong theory, and why?
5. Three nets that could have caught it earlier: type, test,
   log, review. Choose the cheapest one and build it now.
6. Search the repo for brothers of this bug. List, do not fix.
End with one new rule for CLAUDE.md, if we really need one.
```

**Why it works:** one bug improves the whole project, and your AI.
