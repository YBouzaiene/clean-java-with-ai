# Lesson 1: Learning to Code

[Slides (PDF)](../slides/01-learning-to-code.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Patient Tutor

Use it when you want to practise, not to receive the answer.

```text
I am learning <topic> in <language>. Be my tutor, not my coder.
1. Ask me 2 questions to find my real level.
2. Give me ONE exercise slightly above that level.
3. Wait for my attempt. Do not write the solution.
4. If I am stuck, give one hint at a time, smallest first.
5. When it works, change one requirement and let me adapt it.
At the end, name the one weakness I should practise next.
```

**Why it works:** step 3 keeps the thinking on your side.

## Prompt 2: Prove I Understand

Use it before you keep any copied or generated code.

```text
Read @<file>. I did not write this code and I want to own it.
Do not edit anything and do not explain it yet.
1. Ask me to predict the output for one normal input.
2. Ask me to predict one edge case that could break it.
3. Run both, then compare the real results with my answers.
4. Explain only the parts I got wrong, in simple words.
Finish with: safe to keep, or not yet, and the exact reason.
```

**Why it works:** real output decides, not opinion.

## Prompt 3: The Hype Filter

Use it before you switch a tool, library or framework.

```text
We use <tool A>. I am tempted by <tool B>. Do not edit files.
1. Ask me which concrete problem A causes us today.
2. Inspect this repo: list what a switch would touch.
3. Argue FOR keeping A, then FOR moving to B, equally strongly.
4. Mark every claim: seen in repo, documented, or assumption.
5. Design a one-day experiment that could prove me wrong.
If I cannot name a real problem, tell me to keep A.
```

**Why it works:** evidence and assumptions are separated.
