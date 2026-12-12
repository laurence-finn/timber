# Four bytes, two different books

**Timber · TV-003**  ·  Plan §5.3  ·  C-09 to C-12  ·  Suggested branch `fix/safe-copy`

> The source says `READ`. The staged file says `DEAR`. Both are four bytes. **What did measuring the files actually prove?**

## Give each return value a meaning

Read `check_corrupt()` and the line in `file_copy()` that consumes its result. For each candidate below, write down what the **original** checker returns, what it removes, and what the caller does next. Use plain ASCII bytes without a newline.

| Candidate | The question it tests |
|---|---|
| `REA` and `READ!` | Does the direction of a mismatch matter? |
| `DEAR` and `READ` | Can length distinguish these two? |
| Missing and unreadable | What if the checker cannot make a comparison? |

Find two situations where the caller gets the same answer but ought to make different decisions. When a Boolean feels awkward, try writing a sentence for what each possible value promises.

## Design the contract first

Use [pytest parametrization](https://docs.pytest.org/en/stable/how-to/parametrize.html) to run one test against several named byte pairs. Simulate read failures separately. Give your verifier a staged file in `tmp_path`. Which component should have authority to discard it? Then let the source change between the first read and final check.

## Try it in either editor

- **VS Code** — Use **Go to References** (`Shift+F12`) on `check_corrupt`. Inspect how each caller uses the Boolean before deciding whether to change the return type.
- **PyCharm** — Use **Find Usages** (`Alt+F7`) on `check_corrupt`. Read the call site beside its definition. Which branch will a missing file take?

<details>
<summary>Hint · If you’re deciding how much checking is enough</summary>

A size mismatch can reject a candidate cheaply. Comparing [SHA-256 digests](https://docs.python.org/3/library/hashlib.html#hashlib.file_digest) can detect different bytes of equal length, at the cost of extra reads. Rechecking source size and modification time can catch some concurrent edits, but those values cannot freeze a live file.

</details>

## Defend your policy

Reject either size mismatch, missing or unreadable candidates and observed source changes before replacement. Keep the checker free of deletion. Show that identical content passes and that same-length changes fail with hashing enabled. If choosing size alone, leave C-11’s limitation visible for review.

**A question for your commit description.** If you verify every copied book, what can you say about a book the analyzer skipped?

## Check your reasoning

The original checker returns False for a missing file. What can its caller conclude?

- **A.** The copy was verified.
- **B.** The checker didn’t request another attempt.

<details>
<summary>Compare your answer</summary>

**B.** A missing file and a successful size comparison share a return value. That makes the original signal too weak.

</details>

---

[Previous](Timber_TV-001_Timestamps.md)  ·  [Lesson map](Timber_Start_Here.md)  ·  [Next → Retries and counts](Timber_TV-004_Retries.md)
