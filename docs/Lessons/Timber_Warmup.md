# A failing test worth keeping

**Timber · Warm-up**  ·  Plan §4  ·  Step 0  ·  Suggested branch `test/remediation-baseline`

> **Can a backup contain every byte you sent and still be wrong?** Write down one thing the next run of Timber will need to know about a book besides its contents.

## Set up once on Windows

From the Timber repository root in PowerShell, check `git status` and `git rev-parse HEAD`. Follow §4.1 for a clean baseline and the branch above. With a new project environment, these commands are enough to start. Reuse an existing working `.venv` if you have one.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install tqdm pytest
```

## Write a test with two claims

Give two empty folders under [`tmp_path`](https://docs.pytest.org/en/stable/how-to/tmp_path.html) the roles of source and destination. Section 4.3 gives you a `sync_env` fixture, reusable setup that pytest supplies to a test. Borrow the fixture if you like. It changes the working directory **before** constructing `TimberSync` so the log stays in the lab, then closes the logger.

In `tests/test_sync.py`, make a tiny `book.txt` with an old, fixed modification time. Call `file_copy()` once. Write one assertion for the bytes and a separate one for the modification time. Predict which line pytest will point to first.

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

## Try it in either editor

- **VS Code** — With Microsoft’s Python and Python Debugger extensions, run **Python: Select Interpreter**, choose `.venv\Scripts\python.exe`, then **Python: Configure Tests** → pytest → `tests`. Run just your test from the beaker view.
- **PyCharm** — Choose the existing `.venv\Scripts\python.exe` as the project interpreter. Search Settings for **Default test runner**, choose pytest and use the triangle beside your test function.

<details>
<summary>Hint · If the two editors disagree</summary>

Compare their selected interpreters with the PowerShell path above. A missing module or zero collected tests means you haven’t reached your prediction yet. If the byte assertion passes and the time assertion fails, you have evidence for TV-001.

</details>

## Your first checkpoint

Once you can explain the failing assertion, take a break. When you return, add passing checks for a new copy, an update, an unchanged file and an extra file with deletion off. Record versions and review the staged files for stray logs or environment files. Keep the known failure explicit, as described in §4.3. The first commit should leave Timber’s behavior untouched.

## Check your reasoning

Pytest says “collected 0 items.” What have you learned about Timber?

- **A.** The test never ran.
- **B.** The timestamp was preserved.

<details>
<summary>Compare your answer</summary>

**A.** Check discovery, then the interpreter. There is no assertion result yet.

</details>

---

[Lesson map](Timber_Start_Here.md)  ·  [Next → Safe replacement](Timber_TV-002_Safe_Replacement.md)
