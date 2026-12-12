# What survives a failed copy?

**Timber · TV-002**  ·  Plan §5.1  ·  C-01 to C-05  ·  Suggested branch `fix/safe-copy`

> The drive in your StarTech enclosure has room for half a new book. Yesterday’s copy is fine. The transfer stops at 50%. **What should opening the original filename give you now?**

## Find the moment of no return

In `TimberSync.file_copy()`, read the original update branch. Cover up the second line for a moment.

```python
os.remove(destination_file)
shutil.copy2(source_file, destination_file)
```

What can the user recover from this directory right now? Now imagine removing the first line from the program. Where would a half-written copy land? This second question is the important one.

## Make the failure happen on purpose

In `tmp_path`, give the destination the bytes `b"KEEP"` and the source `b"new edition"`. The different lengths get you into the update branch. Use pytest’s [monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html) to make the copy call write two bytes to **the path it receives**, then raise `OSError`.

Decide how the test will observe the reported failure. Make sure the test reaches a second check that reads the original filename. A test that stops at the exception misses the most important evidence.

## Try it in either editor

- **VS Code** — Debug the test from the gutter. Pause at the first line of your fake copy. In **Call Stack**, select `file_copy` and compare its intended destination with the path the fake received.
- **PyCharm** — Debug the test from its gutter triangle. In the Debug window, switch between the fake and `file_copy` in **Frames**. Which frame knows the final filename?

<details>
<summary>Hint · If both paths are still identical</summary>

If the error propagates, [`pytest.raises(OSError)`](https://docs.pytest.org/en/stable/how-to/assert.html) lets you check the file **after** the expected exception. Sketch two names in the destination directory. Which may hold incomplete bytes? Look up [temporary files](https://docs.python.org/3/library/tempfile.html#tempfile.mkstemp) and [replacement](https://docs.python.org/3/library/os.html#os.replace). Think about Windows open handles, who owns cleanup, and what should happen if replacement itself is refused.

</details>

## What I’d ask in review

Show a successful update, a partial write, failed verification, a refused replacement and a failed first copy. The final name should expose only complete, verified copies. Keep the old bytes on failed updates. Clean up only your own staging file, the temporary copy you prepared for verification. A successful replacement alone can’t promise survival through every outage.

**Git practice.** Give the test a name that describes what survives. A future reader should understand the promise even if you later change the copying API.

## Check your reasoning

A failed copy leaves a file at the original name. Which check would convince you it survived?

- **A.** The path still exists.
- **B.** Its bytes still match the saved value KEEP.

<details>
<summary>Compare your answer</summary>

**B.** That distinguishes yesterday’s copy from a new, partial one. Also check that the failure was reported.

</details>

---

[Previous](Timber_Warmup.md)  ·  [Lesson map](Timber_Start_Here.md)  ·  [Next → Modification times](Timber_TV-001_Timestamps.md)
