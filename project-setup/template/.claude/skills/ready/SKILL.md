---
name: ready
description: Interview me until a ticket is clear, then write it. No code.
disable-model-invocation: true
---

Turn my idea into a ready ticket. Do not write or change any code.

My idea: $ARGUMENTS

1. Read the parts of the project that the idea touches, so you do not ask what the code already answers.
2. Decide the type: feature, bug or maintenance. Read the matching template in `.github/ISSUE_TEMPLATE/`.
3. Interview me. Ask one question at a time and wait for my answer.
4. Look for:
   - vague words ("fast", "nice", "handle"): ask what would show it
   - missing cases: empty, invalid, too large, failure
   - contradictions with my earlier answers or with the code
   - scope: if it is more than one small change, propose a split
5. When nothing important is open, write the ticket with the template. Do not invent answers: list open points as open.
6. Show the ticket. Create the issue only if I ask.
