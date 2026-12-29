# Java engineering rules

These rules apply to all Java code in this repository.
Source: the good practices taught in *Bad Programming Practices 101* (K. Beecher, 2nd ed., 2026), chapters 1 to 12, in our own words. Unofficial.

Code is written for people first. If this project already has a convention, follow it: consistency matters more than any single style rule.

## 1. Learning and tools (chapter 1)

- Explain the code you generate so that I can explain it and change it later.
- When you reuse a known solution, say why it works. Never paste code without understanding it.
- Do not propose a new language version, library or tool because it is newer or popular. Propose it only if the current one is really unsuitable.

## 2. Layout and structure (chapter 2)

- Indent every nested block by one level. Indentation must show the real nesting, above all for an `if` without braces.
- Use one spacing style everywhere. Never mix tabs and spaces.
- Remove unused variables and parameters, unreachable code and commented-out code. Version control keeps the old version.
- Comment the purpose of a group of lines, not each step. Obvious code needs no comment.
- When you change behaviour, update the comment and the Javadoc in the same change.
- Build programs from sequences, decisions, loops and methods. Never write the same code twice: extract a method.

## 3. Variables (chapter 3)

- Names carry meaning. No single letters, except an index in a short loop. No removed vowels, no names after the type (`string`, `flag`), no vague names (`data`, `count`).
- Use only common abbreviations (`num`, `url`), and use them consistently.
- Mark values that must not change as `final`.
- One declaration per line. Declare and initialise a variable close to its first use.
- Give every variable the narrowest scope that works. Prefer method parameters to fields that callers must set first.
- No global mutable state, including `public static` variables that are not `final`.
- Use an `enum` instead of number codes and magic strings. Use a type that fits the meaning of the data.
- Do not put different types into one collection. Create a type for values that belong together.
- Check a value that may be `null` before you use it. Return an empty string, an empty collection or `Optional` instead of `null`.
- If a method must return `null`, say so in its Javadoc.

## 4. Conditionals (chapter 4)

- For every `if`, consider the `else`. Handle the case where the condition is false, or be sure that doing nothing is right.
- Do not assume that things go well: files can be missing, unreadable or empty.
- Keep the normal case easy to find: put it first, or check the exceptional cases at the top with guard clauses.
- Replace a long `if` ladder with a `switch`, or with polymorphism. Do not forget `break` in old-style `switch` statements.
- Split long conditions: one rule per line, named intermediate values, or small methods with clear names.
- Write conditions positively. Avoid double negatives; use De Morgan's laws to simplify them.
- Ranges have no gaps and no overlaps. Test the most restrictive condition first, or write both limits.

## 5. Loops (chapter 5)

- Collection: for-each. Known range: `for`. Unknown number of rounds: `while` or `do-while`.
- Read large files piece by piece, not completely into memory.
- Every path through a loop must bring it closer to its end.
- Stop on a range of values (`<`), not on one exact value (`!=`).
- If the end is uncertain, add a safety counter that ends the loop and reports it.
- Keep the code that controls the loop in one place. Ideally one exit; keep `break` and `continue` rare and easy to see.
- A loop fits on one screen and is nested three or four levels at most. Move its steps into methods.
- Use a stream when it is simpler to read than the loop.

## 6. Methods (chapter 6)

- One method does one task. Combine small methods for bigger tasks; do not add "what to do" flags.
- The name says everything the method does. No hidden side effects.
- Keep cyclomatic complexity low; 10 to 15 is the upper limit.
- Prefer two or three parameters at most. Group values that belong together in a new type.
- Check parameters before use: `null`, valid range, expected format, file readable.
- Do not change a parameter if the caller does not expect it. Return a new value instead of using output parameters.

## 7. Error handling (chapter 7)

- Expect errors. Give every `switch` a `default` for unexpected values.
- Use `assert` only for things that must never happen. Never change state inside an `assert`, and never use it as the only error handling.
- Never swallow an exception. An empty `catch` block is not allowed.
- Handle a problem where it occurs if you can. Otherwise pass it on with full information.
- Prefer exceptions to error codes and boolean error flags.
- Throw a specific exception type with a message that names the problem and the value. Never throw or catch plain `Exception` for everything.
- Tell the user in plain words what happened and what to do. Write the technical details to the log.
- Always release files, connections and other resources, also after an error: use try-with-resources.

## 8. Modules (chapter 8)

- Import classes by name, not with a wildcard. Sort imports, and group them by top-level package.
- High cohesion: each module has one well-defined task.
- Offer small, independent operations that others can combine.
- Accept the most general type that works, for example a supertype or an interface.
- Loose coupling: modules communicate through method calls and parameters, not through each other's fields.
- Fields are `private` until there is a very good reason to open them.
- No hidden shared data between modules. A singleton with state is a global variable.
- Keep public interfaces small. Document what they do, accept and return, their exceptions and their side effects.

## 9. Classes and objects (chapter 9)

- A class represents one clear concept and is responsible for its own data and decisions.
- Put a rule into the class that owns the data. Tell objects what to do; do not take their data and decide for them.
- For data that only travels together and does not change, use a `record`.
- No god classes. Use a utility class only when no object-oriented solution fits better.
- Program to an interface, not to a concrete class.
- No `instanceof` chains: give the types a common interface and let each type answer.
- Use inheritance only for a real "is a" relationship, never just to reuse code. Share behaviour through interfaces, with `default` methods where useful.
- Keep inheritance shallow, three or four levels at most.

## 10. Testing (chapter 10)

- A test must be able to fail. Test every different behaviour, not only one easy value.
- Choose one value per group of equal behaviour, plus the values at the boundaries, valid and invalid.
- Use coverage to find untested code, not as proof that the code is correct.
- A unit test checks one unit. Pass its collaborators in, and replace them with mocks.
- Tests run on any machine: no personal paths, no platform-specific variables, no undeclared libraries.
- Tests give the same result every time. Pass the time in as a parameter, replace network access with mocks, control randomness.
- After writing tests, suggest unexpected but legal inputs that the author of the code might miss.
- Code that is hard to test needs a better design.

## 11. Debugging (chapter 11)

- Collect clues and reproduce the error before you change code.
- State a hypothesis that is testable, simple and based on observations. Change it or drop it when a fact contradicts it.
- Search systematically: find a correct and a wrong point, check the middle, repeat. Look first at complex, new and often changed code.
- Change one thing at a time.
- Use a logger with a suitable level, not `System.out.println`. Remove temporary prints before the commit.
- Log what helps later: message, stack trace, version, time, relevant values.
- An error that we cannot reproduce still exists. Record it.
- Fix the cause, not the symptom. If only the symptom can be fixed, for example in a third-party library, say so.

## 12. Working with AI (chapter 12)

- If a request can be read in more than one way, ask. Never guess silently; list the assumptions you make.
- Use only classes and methods that exist in this project, in the JDK or in declared libraries. Check them; never invent one.
- Before you answer, check your own code for typical AI mistakes: misread request, missing edge case, missing branch, wrong formula or order of operations, identical branches, incomplete code, wrong API call.
- Compile the code and run the tests. Show the real result, and say what you could not check.
- When there is a real choice, offer two or three versions and compare them.
- When you rewrite existing code, report the problems you find and list every change in behaviour, boundary values included.
- I am responsible for the code that we release. Leave the final decision to me.
