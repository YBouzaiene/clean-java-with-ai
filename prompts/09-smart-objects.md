# Lesson 9: Smart Objects

[Slides (PDF)](../slides/09-smart-objects.pdf) · [All prompts](README.md) · [Course](../README.md)

Replace the words in `<angle brackets>` with your own.

## Prompt 1: The Job Interview

Use it on a Manager class, or before you create a new one.

```text
Interview the class <class> for its job. No edits.
1. "What are you responsible for?" One sentence, no "and".
2. "Whose data do you use most?" List every get...() chain
   where it asks others for data and decides for them.
3. "What could the others do themselves?" For each decision,
   name the object that already has the data.
4. "What is left if they do?" Describe the smaller you.
Show it as cards: class | knows | does | works with.
Move ONE decision to its owner after my OK. Tests before, after.
```

**Why it works:** decisions move to the object that has the data.

## Prompt 2: The New Type Drill

Use it to test how flexible your design really is.

```text
Fire drill on a separate git branch. We add a new kind of
<concept>, called Test<concept>, with silly but legal values.
1. Add only the new class. What does not compile? Good, list it.
2. Run the program and the tests with it. Where is it ignored,
   free, or treated as something else? This is the danger list.
3. Find every instanceof, type string and type switch involved.
4. Count: how many files must a developer know by heart?
Suggest the smallest change that turns the silent places into
compile errors. Delete the branch after your report.
```

**Why it works:** a drill finds what a review only suspects.

## Prompt 3: The Inheritance Judge

Use it for every extends in your own code.

```text
Put each "extends" in @<folder> on trial. No edits.
Prosecutor: which inherited methods make no sense for the
  child, or can break its rules? Show one call that does it.
Defender: where is the child really used as the parent?
Judge: decide KEEP, COMPOSE (has-a) or INTERFACE (ability),
  with one sentence of reasons.
Proof: run the parent's tests against the child.
Show a table, worst case first. For the worst one, show me
the code after the change, and wait for my decision.
```

**Why it works:** the parent’s tests are the parent’s promise.
