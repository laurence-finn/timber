# Timber remediation lessons

**Companion to the v1.0 plan**  ·  Python on Windows  ·  VS Code and PyCharm

You’re about to review a pull request from a developer you know pretty well. It’s you, in 2023. Give him the courtesy you’d give a teammate. Before changing a line, figure out what he was trying to protect.

> **Your first win** is a failing test you can explain. Leave the production code alone until you have one.

## How to use these lessons

Start with the warm-up, then follow **Next**. The TV numbers match the report. TV-007 has two labs with exclusions in between. The four copy lessons share a branch.

For each finding, **predict one outcome, write the test, then design your fix**. Use the review questions to decide whether your change is enough. The names in the exercises come from the original `timber_sync.py` unless another file is named. Adapt them as you go.

## Lesson map

| Focus | Investigation | Plan |
|---|---|---|
| Warm-up | [A failing test worth keeping](Timber_Warmup.md) | §4 |
| TV-002 | [What survives a failed copy?](Timber_TV-002_Safe_Replacement.md) | §5.1 |
| TV-001 | [The Wednesday edition](Timber_TV-001_Timestamps.md) | §5.2 |
| TV-003 | [Four bytes, two different books](Timber_TV-003_Verification.md) | §5.3 |
| TV-004 | [Three attempts, one book](Timber_TV-004_Retries.md) | §§5.4–5.5 |
| TV-007 · A | [Where will Timber write?](Timber_TV-007_Paths_and_Deletion.md#part-a) | §6.1 |
| TV-005 | [The folder you promised to ignore](Timber_TV-005_Exclusions.md) | §6.2 |
| TV-007 · B | [Did that file really disappear?](Timber_TV-007_Paths_and_Deletion.md#part-b) | §6.3 |
| TV-006 | [An empty shelf still counts](Timber_TV-006_Empty_Folders.md) | §7 |
| Capstone | [Which executable did you test?](Timber_Release_Lab.md) | §8 |

## Keep the experiment small

Use invented data under pytest’s `tmp_path`. Keep the real Books folders, StarTech drive, batch jobs and family shares out of the lab. Even with `-x` off, the old update path can remove an existing copy. Simulate failures in tests. Leave production use on hold through the plan’s release checks.

**Reading the Markdown files?** In [VS Code](https://code.visualstudio.com/docs/languages/markdown), press `Ctrl+K` then `V` for a side preview. In [PyCharm](https://www.jetbrains.com/help/pycharm/markdown.html), choose **Editor and Preview**. Read just the tip for the editor you have open. If a shortcut differs, search by action with `Ctrl+Shift+P` in VS Code or double `Shift` in PyCharm. The *gutter* is the margin beside your code. Try the question before opening a hint.

## A useful habit for Git

For each proposed branch in §3 of the plan, start from reviewed work on an up-to-date `main`. If your working tree has changes, understand and protect them first. Keep each fix with its regression test. Before committing, use `git diff --staged` to read what your future self will see. At the end of a branch, review the full suite and the pull request together.

Leave yourself one sentence per experiment. *I expected ___ because ___. I observed ___. The next thing I’d check is ___.* On a busy evening, that sentence is a perfectly good stopping point.

## Keep these handy

[Remediation plan v1.0](Reference/Timber_Remediation_Plan_v1.0.md) · [Vulnerability report v1.0](Reference/Timber_Vulnerability_Report_v1.0.md)

The references are unchanged copies. The plan holds the full acceptance criteria and sample fixture. A lesson check is practice, not evidence of a fix.

- **VS Code** — [Environment](https://code.visualstudio.com/docs/python/environments) · [pytest](https://code.visualstudio.com/docs/python/testing) · [Debugger](https://code.visualstudio.com/docs/debugtest/debugging) · [Navigation](https://code.visualstudio.com/docs/editing/editingevolved) · [Git](https://code.visualstudio.com/docs/sourcecontrol/staging-commits)
- **PyCharm** — [Environment](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html) · [pytest](https://www.jetbrains.com/help/pycharm/pytest.html) · [Breakpoints](https://www.jetbrains.com/help/pycharm/using-breakpoints.html) · [Watches](https://www.jetbrains.com/help/pycharm/examining-suspended-program.html) · [Shortcuts](https://www.jetbrains.com/help/pycharm/mastering-keyboard-shortcuts.html) · [Diffs](https://www.jetbrains.com/help/pycharm/comparing-file-versions.html)
- **Git** — [Reading a diff](https://git-scm.com/docs/git-diff)

---

[Next → Your first regression test](Timber_Warmup.md)
