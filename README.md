# Clean Java with AI

The slides carry the course title: Bad Code, Better Engineer.

**Learn to write clean, reliable Java together with AI, and stay the engineer.**

![Java](https://img.shields.io/badge/language-Java-orange?style=flat-square)
[![License: CC BY 4.0 and MIT](https://img.shields.io/badge/license-CC%20BY%204.0%20%7C%20MIT-blue?style=flat-square)](#author-and-license)

**[Slides](#the-12-lessons)** · **[Prompts](prompts/README.md)** · **[CLAUDE.md](CLAUDE.md)** · **[Project setup](#set-up-your-own-project)**

AI now writes code faster than anyone can type, and that includes bad code. This course shows you how to recognise bad code, ask clearly, check what the AI writes, and stay responsible for the result.

12 lessons · 360 slides · 47 exercises · 39 prompts

## Quick start

**1. Copy the rules.** Put [CLAUDE.md](CLAUDE.md) into the main folder of your Java project. If you already have one, add these rules to it. Then add your own build and test commands, for example:

```markdown
## Commands
- Build: mvn compile
- Test: mvn test
```

**2. Start Claude Code there.** It is Anthropic's AI coding assistant for the terminal. See the [installation guide](https://code.claude.com/docs) if you do not have it yet.

```sh
cd your-java-project
claude
```

**3. Try one prompt.** Replace `<file>` with one of your files:

```text
Read @<file>. I did not write this code and I want to own it.
Do not edit anything and do not explain it yet.
1. Ask me to predict the output for one normal input.
2. Ask me to predict one edge case that could break it.
3. Run both, then compare the real results with my answers.
4. Explain only the parts I got wrong, in simple words.
Finish with: safe to keep, or not yet, and the exact reason.
```

`CLAUDE.md` guides the AI, but it does not force it. You still check the result.

## Set up your own project

Good code with AI needs more than good prompts: the project itself has to tell the AI what to do and how to check it. The [setup guide](project-setup/README.md) shows how in 5 steps and 8 working habits.

It comes with a [template](project-setup/template/) you can copy into a new Java project:

| In the template | What it does for you |
|---|---|
| `CLAUDE.md` and the Java rules | tell the AI your commands, your way of working and the 87 course rules |
| `/ready` | interviews you until a task is clear, before any code |
| `/done` | checks your change against a checklist, with real output |
| Ticket and pull request forms | keep every task and review complete |
| `settings.json` | asks before `git push` and blocks reading secret files |

In a hurry? Copy only [CLAUDE.md](CLAUDE.md), as in the quick start.

## Before and after

From [lesson 3](slides/03-clear-variables.pdf).

**Before:** a customer orders `"Small"` and pays nothing.

```java
static int price(String size) {
    if (size.equals("small")) return 3;
    if (size.equals("large")) return 5;
    return 0;
}
```

**After:** the wrong order cannot exist (Java 14 or newer).

```java
enum Size { SMALL, LARGE }

static int price(Size size) {
    return switch (size) {
        case SMALL -> 3;
        case LARGE -> 5;
    };
}
```

A typo such as `Size.SMAL` does not compile, and a new size forces you to give it a price.

## The 12 lessons

Start with lesson 1 and go in order.

| # | Lesson (PDF) | You learn to | Prompts |
|--:|---|---|---|
| 1 | [Learning to Code](slides/01-learning-to-code.pdf) | explain code before you keep it | [3](prompts/01-learning-to-code.md) |
| 2 | [Readable Code](slides/02-readable-code.pdf) | lay out code for the next reader | [3](prompts/02-readable-code.md) |
| 3 | [Clear Variables](slides/03-clear-variables.pdf) | make wrong values impossible | [3](prompts/03-clear-variables.md) |
| 4 | [Clear Decisions](slides/04-clear-decisions.pdf) | cover the case you forgot | [3](prompts/04-clear-decisions.md) |
| 5 | [Loops That End](slides/05-loops-that-end.pdf) | write loops that always finish | [3](prompts/05-loops-that-end.md) |
| 6 | [Small Methods](slides/06-small-methods.pdf) | give each method one honest job | [3](prompts/06-small-methods.md) |
| 7 | [When Things Fail](slides/07-when-things-fail.pdf) | fail clearly, never silently | [3](prompts/07-when-things-fail.md) |
| 8 | [Clean Modules](slides/08-clean-modules.pdf) | hide what may change | [3](prompts/08-clean-modules.md) |
| 9 | [Smart Objects](slides/09-smart-objects.pdf) | put each rule where its data is | [3](prompts/09-smart-objects.md) |
| 10 | [Tests You Trust](slides/10-tests-you-trust.pdf) | write tests that can really fail | [4](prompts/10-tests-you-trust.md) |
| 11 | [The Bug Detective](slides/11-the-bug-detective.pdf) | find a bug with a method, not luck | [4](prompts/11-the-bug-detective.md) |
| 12 | [You and Your AI](slides/12-you-and-your-ai.pdf) | let AI propose, and decide yourself | [4](prompts/12-you-and-your-ai.md) |

## How each lesson works

1. **Trap:** a bad habit, and why it fails.
2. **Exercise:** short code to predict or repair. Try it before you turn the slide.
3. **Solution:** what really happens, and the better way.
4. **Prompt:** a ready-to-use request that lets the AI help without thinking for you.
5. **Rules:** a few lines for your `CLAUDE.md`.

## Three favourite prompts

- [Prove I Understand](prompts/01-learning-to-code.md#prompt-2-prove-i-understand): use it before you keep copied or generated code.
- [The Saboteur](prompts/10-tests-you-trust.md#prompt-2-the-saboteur): use it to check that your tests notice real mistakes.
- [The Honest Intern](prompts/12-you-and-your-ai.md#prompt-2-the-honest-intern): use it right after the AI has written code for you.

## What CLAUDE.md contains

[CLAUDE.md](CLAUDE.md) has 87 rules in 12 sections, one for each lesson:

| Section | Rules | Section | Rules |
|---|--:|---|--:|
| 1. Learning and tools | 3 | 7. Error handling | 8 |
| 2. Layout and structure | 6 | 8. Modules | 8 |
| 3. Variables | 10 | 9. Classes and objects | 8 |
| 4. Conditionals | 7 | 10. Testing | 8 |
| 5. Loops | 8 | 11. Debugging | 8 |
| 6. Methods | 6 | 12. Working with AI | 7 |

Remove what does not fit your team, and keep what you use.

## Who it is for

People who know basic Java and want to work well with AI. Some examples need a recent Java version (Java 16 or newer for records, Java 21 for `switch` on sealed types).

## Credits

This is an unofficial course. Its topics follow a published book on programming practices. This course is not affiliated with or endorsed by its author or publisher. The explanations, code examples and prompts are original and were created with the help of AI. The author of this course is responsible for the content.

## Author and license

**Yassine Bouzaiene**, engineering student in an exchange programme between the University of Passau (Germany) and the École Nationale des Sciences de l'Informatique (ENSI, Tunisia).

| What | License |
|---|---|
| Slides, prompts and the setup guide | [CC BY 4.0](LICENSE-CC-BY-4.0): share and adapt them, and give credit |
| Code examples, `CLAUDE.md` and the project template | [MIT](LICENSE) |
