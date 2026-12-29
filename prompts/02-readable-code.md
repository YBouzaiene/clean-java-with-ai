# Lesson 2: Readable Code

[Slides (PDF)](../slides/02-readable-code.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Clutter Detective

Use it before you delete anything in code you did not write.

```text
Inspect @<file> for unused, unreachable and commented-out code.
Do not edit yet. For each finding, give me:
1. The line, and the proof that nothing uses or reaches it.
2. What git history says about why it was added.
3. A verdict: SAFE to delete, or SUSPICIOUS (maybe a bug).
Search the whole repo for callers before you say SAFE.
Then delete only the SAFE items I approve, and run the tests.
```

**Why it works:** it demands proof and separates trash from bugs.

## Prompt 2: The Comment Auditor

Use it before a commit that changes behaviour.

```text
Review my uncommitted changes (git diff). Do not edit files.
For every method I touched, read its comments AND its callers.
1. List each comment that no longer matches the code.
2. Prove it with one input: comment promises X, code does Y.
3. Tell me who relies on the old promise.
4. Ask me which is right, the comment or the code.
Also list parrot comments. Never invent a reason: ask me why.
```

**Why it works:** AI sees the what; only you know the why.

## Prompt 3: The Safe Refactoring

Use it when a method is too long, but it works.

```text
Help me split <method> in @<file> without changing behaviour.
1. First write tests that record what it does today, bugs too.
2. Tell its story in at most 5 steps, no code.
3. Propose one method name per step. Wait for my approval.
4. Extract ONE method at a time and run the tests each time.
5. If a test fails, undo that step and tell me what we missed.
Report bugs you find separately. Do not fix them silently.
```

**Why it works:** tests first, small steps, you choose the names.
