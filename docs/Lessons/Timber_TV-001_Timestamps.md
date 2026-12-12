# The Wednesday edition

**Timber · TV-001**  ·  Plan §5.2  ·  C-06 to C-08  ·  Suggested branch `fix/safe-copy`

> Your PC sends Jennifer an ebook on Friday. Its last edit was Monday. On Saturday you find Wednesday’s corrected edition. **Which date should Timber remember from that first trip?**

## Predict Saturday’s result

Assume both editions have four bytes. Use fixed dates in the past for this experiment.

| Moment | Source | Destination |
|---|---|---|
| First transfer | Monday · `ABCD` | Missing |
| After copying | Monday · `ABCD` | `ABCD` · which date? |
| Next analysis | Wednesday · `WXYZ` | Still the first copy |

Find the condition in `file_analyze_for_copy_update()` that decides whether to add a file. Evaluate it twice on paper, once with Monday at the destination and once with Friday. Why would an extra byte make the bug seem to disappear?

## Turn the calendar into a regression test

Return to the warm-up. Set the second source time explicitly with [`os.utime()`](https://docs.python.org/3/library/os.html#os.utime) **after** writing the new bytes. Ask the analyzer what it scheduled before allowing any more copying. That tells you whether to investigate the decision or the transfer.

## Try it in either editor

- **VS Code** — Break on the comparison. In **WATCH** add `source_time > destination_time` and `source_size != destination_size` separately. See which half of the original condition decides the result.
- **PyCharm** — Pause at the comparison. Use **Evaluate Expression** on the time and size comparisons separately. Add the four values to Watches. Which stayed fixed across editions?

<details>
<summary>Hint · If the test already passes</summary>

Your staging change may have fixed TV-001 along the way. Compare the original new-file and update branches with the [copy function descriptions](https://docs.python.org/3/library/shutil.html#shutil.copy2). A passing test still earns its place if you can explain what would break it.

</details>

## One more trip

Prove that both new and updated copies preserve modification time at the test filesystem’s precision. Show that the Wednesday update is picked up and the next unchanged run schedules nothing. Remove any temporary expected-failure mark once the defect is fixed.

**Review question.** Reverse the roles. If the copy on your PC is newer but a different length, what does the original `or` permit? Record that policy question separately before changing anyone’s overwrite rules.

## Check your reasoning

Both files have four bytes. The source is dated Wednesday and the destination Friday. What does the original analyzer do?

- **A.** It skips the file.
- **B.** It compares the contents.

<details>
<summary>Compare your answer</summary>

**A.** The source is older and the lengths match. This is why a transfer date can hide an edit.

</details>

---

[Previous](Timber_TV-002_Safe_Replacement.md)  ·  [Lesson map](Timber_Start_Here.md)  ·  [Next → Verifying a copy](Timber_TV-003_Verification.md)
