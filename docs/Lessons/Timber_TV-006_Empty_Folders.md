# An empty shelf still counts

**Timber · TV-006**  ·  Plan §7  ·  F-01 to F-07  ·  Suggested branch `fix/empty-directories`

> You’ve carefully organized a shelf for books you plan to buy. It’s empty. Should restoring yesterday’s backup bring the shelf back?

## Build a case with zero file changes

Use two trees under `tmp_path`. Give both the same `keep.txt`, including its timestamp. That file matters. It keeps this experiment separate from the empty-source safeguard.

| Only in the source | Only in the destination |
|---|---|
| Empty `To Read\Fantasy` | Empty `Retired\Old` |

Before running a test, sketch the desired result twice, with deletion disabled and enabled. The test should be able to tell you whether the **directory** exists even when there are no files to count.

## Look for two independent bugs

In the original `file_copy()`, what event causes a directory to be created? In `file_delete()`, what does `file_count == 0` tell you about the other collection? Fixing one of these behaviors can still leave the other broken. Give them separate tests.

Then plan a deletion twice with the same `TimberSync` object. Between plans, create the matching directory on the source. Inspect the plans without executing them. Does the second one still remember the first?

## Try it in either editor

- **VS Code** — Pause at `return deleted_count` in the original analyzer. In **WATCH**, compare `deleted_count` and `len(self.dirs_to_delete)` on each call.
- **PyCharm** — At `return deleted_count` in the analyzer, expand `self` in **Variables**. Add both deletion lists to Watches and examine their contents before and after a second analysis.

<details>
<summary>Hint · If the parent refuses to disappear</summary>

Sketch the order in which you could remove two nested, empty folders using [os.rmdir](https://docs.python.org/3/library/os.html#os.rmdir). Now hide a protected child inside the parent. A recursive delete would make the first example look easy. What would it cost in the second?

</details>

## The test that makes me trust the fix

After validation and exclusion checks, exercise the safe path on disposable trees. Preserve existing and ignored folders, remove only eligible empty extras with `-x`, and keep parents containing protected data. Simulate creation and removal failures. Check the reported result and the remaining tree. A successful second run should have nothing left to do.

**Git practice.** Explain why your test needed that unchanged `keep.txt`. That detail belongs in the test’s name or a short comment where the next developer will see it.

## Check your reasoning

The file deletion count is zero. Is it safe to return immediately?

- **A.** Yes. Every directory must match.
- **B.** Only if there is no eligible directory work left either.

<details>
<summary>Compare your answer</summary>

**B.** The file count answers one question. Directory work needs its own evidence and the same safety checks.

</details>

---

[Previous](Timber_TV-007_Paths_and_Deletion.md#part-b)  ·  [Lesson map](Timber_Start_Here.md)  ·  [Next → Windows release review](Timber_Release_Lab.md)
