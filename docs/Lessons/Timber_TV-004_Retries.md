# Three attempts, one book

**Timber · TV-004**  ·  Plan §§5.4–5.5  ·  C-13 to C-16  ·  Suggested branch `fix/safe-copy`

> One book needs three attempts. The third succeeds. Your progress bar says 100%. **How many attempts failed? How many files failed?**

## Follow one book through the loop

In the original `file_copy()`, find where `exists` gets its value. Follow an update that writes a short file without raising an exception. Now read `check_corrupt()`. On the next trip through the loop, is the Boolean still telling the truth?

Fill in the behavior you want for **one** scheduled file. The original loop may never reach the third row.

| Attempt | Event | What remains at the final path? | Successful updates so far? |
|---|---|---|---|
| 1 | Verification refuses a short copy | ? | ? |
| 2 | Temporary I/O error before replacement | ? | ? |
| 3 | Verification and replacement succeed | ? | ? |

## Make a predictable failure

Replace the copy operation in your test with a stand-in that returns a predetermined sequence of outcomes. Start with failure then success. Repeat with three retryable failures. Count attempts separately from completed files and inspect the destination bytes in `tmp_path`. The plan proposes **three attempts total**, including the first.

## Try it in either editor

- **VS Code** — Right-click the margin at an executable line after the attempt counter increments. Choose **Add Logpoint** and try `attempt {while_count}, updates {updated_count}` using the original names.
- **PyCharm** — Right-click the line number at that point and choose **Add Logging Breakpoint**. Log the expression `(while_count, updated_count)` to trace the original loop without pausing.

<details>
<summary>Hint · If your fake never reaches attempt two</summary>

The original code treats a short return differently from a raised exception. Start with a short write that returns normally. Highlight everything the checker or the retry loop can remove. What should belong exclusively to one attempt?

</details>

## Review the whole copy branch

Prove that success counts once, exhaustion counts one failed file and zero successes, progress advances once per scheduled file, and the old bytes survive failed attempts. Use fresh staging for each try. Stop if a destination changed independently or an earlier replacement’s outcome is uncertain.

**Pull request practice.** Review C-01 through C-16 together. Explain which failures merit another attempt and which need a person’s attention. One carefully traced file is more convincing than a thousand uneventful copies.

## Check your reasoning

Two attempts fail before the third succeeds. How many failed files belong in the final summary for this book?

- **A.** Two failed files.
- **B.** Zero failed files.

<details>
<summary>Compare your answer</summary>

**B.** Keep both failures in the attempt log. The book ultimately succeeded once.

</details>

---

[Previous](Timber_TV-003_Verification.md)  ·  [Lesson map](Timber_Start_Here.md)  ·  [Next → Part A · Validate the paths](Timber_TV-007_Paths_and_Deletion.md#part-a)
