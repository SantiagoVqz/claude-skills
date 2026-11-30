---
name: verify
description: "Review a diff against its ticket and the repo's standards, and report hard findings and judgment calls. Use when /deliver or /phase-done asks for a cold read, or the user asks to verify a diff."
argument-hint: "[issue] [ref]"
metadata:
  credits:
    skill: code-review
    author: Matt Pocock
    organisation: AI Hero
    url: "https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md"
---

# Verify

`/verify` is the adversarial review of one diff. It reports and edits nothing. The caller fixes the findings.

A finding is **hard** or a **judgment call**. A hard finding blocks the ticket. A judgment call goes to the user.

## 1. Pin the diff

Use the diff and the criteria that the caller gave. When you run on your own:

- **Issue**: the argument, or the number in the branch name.
- **Base**: the ref. With no ref, use `git merge-base origin/<trunk> HEAD`, because a local trunk can be ahead of the branch base.
- **Diff**: `git diff <base>`. It includes the work that is not committed yet.
- **PR**: the base is `origin/<baseRefName>`. Check out its head with the `worktree` skill.

Read the issue with its criteria, with the Read command of `docs/agents/tracker.md`, or as `NO-SETUP.md` in the folder of the `setup-skills` skill says, and the spec with the testing decisions, when there is one. Run `git diff --stat <base>` and `git status --short`. Read each untracked file: `git diff` does not show it.

Completion: the base resolves, the diff is not empty, you have the criteria when an issue exists, and you know each untracked file.

## 2. Run the checks

Find the test, typecheck, lint and build commands in `package.json`, the README or `AGENTS.md`. Run the typecheck, the lint and the build. Run the test files that the diff adds or changes, and each test file that imports a module that the diff changes. Run the full suite only when the caller asks for it, or when you run on your own. Skip only the checks that the caller says CI runs on this diff, because the caller reads their result. Trust no earlier report, except a gate receipt that names the digest of the current tree.

Completion: each check that CI does not run passed or failed, each run has finished, and you have the output of each failure.

## 3. Review

Read the diff once for each heading. Keep the two headings apart, so that one does not hide the other.

**Spec**: does the diff do what the ticket asks?

- Each criterion has code and a test that proves it.
- Each test is at a seam from the spec's testing decisions. With no spec, each test is at a seam that the existing tests of the area use.
- Each expected value comes from a literal, a worked example or the spec, not from the code's own logic.
- The result can be checked from outside: through the UI, an API or a command. A ticket that changes one layer only, such as storage with no UI, is not a vertical slice.
- Behavior that the ticket did not ask for is a judgment call.
- Docs, store assets and CI that describe the changed behavior still match it: grep `docs/` for the old behavior, and compare what a changed CI step runs with the files that exist.

For refactor work, the behavior must stay the same. Replace the first item and the vertical slice item with these: no expected value in an existing test changed, each test change follows a rename or a move, and each criterion is met in the structure of the code.

**Standards**: does the diff follow the rules of the repo?

- Find the written rules: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `CODING_STANDARDS.md` and the ADRs for the area.
- Then read `SMELLS.md` in the folder of this skill with the Read tool, and look for its smells. A written rule wins over a smell.
- When the diff adds a dependency, compare its `engines` with the versions in the CI workflow and the deploy target.

Completion: each criterion, each test and each written rule is checked, and you read each changed or new test file.

## 4. Sort

A finding is hard when it is one of these:

- A check from step 2 fails. Run a failing check once on the base. When it fails the same way there, it is no finding: name it and its issue in one line under the report.
- A criterion has no code, or no test proves it. A criterion that no agreed seam can test needs only the code.
- A test is at a seam that the spec did not agree, or it is tautological.
- The diff breaks a written rule of the repo.
- A new dependency needs a runtime version that CI or the deploy target does not have.
- The diff causes a defect that a user can see or that stores or sends wrong data, such as a false text, a lost value or a stale screen.
- The work is not a vertical slice. This does not apply to refactor work.
- Refactor work changed an expected value in an existing test.

Before you file a judgment call, answer the **user test** for it. When any answer is yes, the finding is hard, also when it is rare, needs an exact order, or the spec allows it:

- Can a user see or hear it, in any state of the story: empty, at a limit, after an error, after a stop, pause or retry?
- Does it store, show, export or send a wrong value, such as a wrong currency, total or count?
- Does it lose what the user entered or chose, such as a filter, a toggle or an edit?
- Does a screen fail with no message, or a dialog take no focus or have no way to close?
- Does it write a secret, a token or personal data to a log?

To answer, walk each story of the criteria through its edge states in the code: empty, one, at the limit, error, and an action in the middle of another one. A finding that only one edge state shows is still hard.

Everything else is a judgment call. Keep the five that matter most. Mark a finding that you inferred, and did not run or see, as `unseen`. The caller checks it first.

Completion: each finding is hard or a judgment call, each judgment call passed the user test, you have five judgment calls or fewer, and the Report block is in the chat. Print it in each run and each rerun, before any file changes, yours or the caller's. Claim no result without a run.

## Report

```markdown
## Hard
- <file>:<line> · <rule or criterion> · <what is wrong>

## Judgment calls
- <file>:<line> · <smell> · <fix in a few words> · user effect: none
and <n> more
```

Write `user effect:` before you sort. Any value but `none` makes the finding hard. Write "None" under a heading that has no findings. Write each finding on one line. Leave out the "and <n> more" line when you kept every judgment call.
