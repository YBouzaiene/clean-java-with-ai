# Set up a Java project for people and AI

A good setup is small. It tells the AI what the code cannot, gives it a way to check its work, and leaves the responsibility with you. The [template](template/) does this for [Claude Code](https://code.claude.com/docs), an AI coding assistant.

A **ticket** is one written task, here a GitHub issue. A **skill** is a saved instruction that you start by typing `/` and its name.

## 1. Start in 5 steps

You need Git, Java, Maven and Claude Code.

**1. Copy the template** into a new project (in Git Bash or another Unix shell). The command overwrites files with the same name, so in an existing project merge them by hand.

```sh
git clone https://github.com/YBouzaiene/clean-java-with-ai.git
cp -r clean-java-with-ai/project-setup/template/. your-project/
```

**2. Fill in `CLAUDE.md`.** Replace everything in `<...>` and check that each command works. Replace the example in `docs/decisions/` with a real decision, or delete it, so the AI does not take it for yours.

**3. Start Claude Code** in the project folder: `claude`. Accept the trust question only for code you trust.

**4. Check what is loaded.** Type `/context all` and find `CLAUDE.md` under **Memory files**. The Java rules in `java.md` are not there yet. They load when Claude first reads, writes or edits a `.java` file, so they cost nothing in other work.

**5. Write your first ticket.** Type `/ready` and your idea, for example `/ready customers can remove an item from the cart`. Answer the questions.

## 2. Where does it belong?

| The instruction is | Put it in |
|---|---|
| needed in every session | `CLAUDE.md` |
| only for some files | `.claude/rules/` with `paths` |
| a procedure with steps | a skill |
| something that must happen without exception | a hook (your own script that Claude Code runs), a permission rule, or CI (checks that run on the server) |
| only for you | `CLAUDE.local.md`, not committed |

**`CLAUDE.md` guides. It does not enforce.** The AI usually follows it, but nothing guarantees it.

The template's `settings.json` asks before `git push` and blocks reading `.env` and `secrets/`. It is a guard rail, not a lock: a script can still open those files, and a push written in another way is not matched. Keep real secrets out of the project.

## 3. Eight working habits

### 1. Clear ticket before code
**What:** Write the goal, the acceptance criteria and what you will not do.
**Why:** The AI fills every gap with a guess, and a guess can look right.
**Today:** Run `/ready` on your next task.

### 2. Fast checks the AI can run
**What:** One command to build, one to test, in `CLAUDE.md`.
**Why:** Without a check, "looks finished" is all the AI has. Confidence is not evidence: ask for test results, output or a screenshot.
**Today:** Run each command in your `CLAUDE.md` yourself.

### 3. You own the code
**What:** Read every line before you merge. If you cannot explain it, do not merge it.
**Why:** You answer for the bug, not the tool.
**Today:** Ask the AI to explain the part you understand least, then check the answer in the code.

### 4. Small branches and worktrees
**What:** One ticket, one branch, small changes. A worktree is a second folder of the same repository, so two tasks do not collide:

```sh
git worktree add ../shop-12 -b issues/12-remove-item
```

Start `claude` in that folder. (`claude --worktree` also works, but it chooses its own branch name.)
**Why:** A small change can be reviewed and undone.
**Today:** Split your largest open task in two.

### 5. A written definition of "done"
**What:** The pull request checklist says it. `/done` checks it.
**Why:** "Done" otherwise means something else to everyone.
**Today:** Run `/done` before your next pull request. A pull request asks to add your branch to the main one.

### 6. Look back at quality regularly
**What:** Let the AI review first with `/code-review`, then a person reviews.
**Why:** AI is weaker over many changes than on one small task. Each change can be fine while the whole gets worse, so quality needs constant care.
**Today:** When a review finds the same problem twice, add a rule or an automatic check.

### 7. Plan time for maintenance
**What:** Keep maintenance tickets and take one regularly.
**Why:** Small debts make every later change slower and riskier. Use the time the AI saves you for better quality, not only for more features.
**Today:** Write one maintenance ticket for something that annoys you.

### 8. Automate what repeats
**What:** A repeated procedure becomes a skill. A rule without exceptions becomes a hook or a CI check.
**Why:** People and models both forget.
**Today:** Find an instruction you typed twice and save it.

## 4. From ticket to merge

```text
/ready cart items can be removed            -> then: "create the issue" (#12)
git switch -c issues/12-remove-item
claude: "Implement ticket #12. Tests first."
mvn test                                    -> read the output yourself
/done                                       -> fix every NOT MET
/code-review                                -> fix the real findings
commit: "Allow removing cart items (#12)"
open the pull request, a teammate reviews, merge
```

## 5. Common mistakes

- **A `CLAUDE.md` that is too long.** Important lines get lost. Remove what the AI can see in the code.
- **Rules that contradict each other.** The AI may pick either one. Read your rules again from time to time.
- **No command to check the work.** Then you are the only test.
- **Huge changes nobody can review.** Stop and split them.
