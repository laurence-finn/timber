# TV-007 · Path validation and deletion safety

Work through Part A, then visit [TV-005](Timber_TV-005_Exclusions.md) before returning to [Part B](Timber_TV-007_Paths_and_Deletion.md#part-b).

## Part A

**Where will Timber write?**

**Timber · TV-007 · A**  ·  Plan §6.1  ·  P-01 to P-09  ·  Suggested branch `fix/path-validation`

> You meant to copy Books *beside* a folder and typed a path *inside* it. **At what point has Timber already done too much?**

### A paper exercise before any disk access

Assume the source is `C:\Lab\Books` on an ordinary case-insensitive Windows volume. Label each proposed destination **allow**, **refuse** or **need evidence**. These are examples to reason about. Don’t run them as sync commands.

| Destination | What makes it interesting? |
|---|---|
| `C:\Lab\Bookshelf` | A shared spelling |
| `C:\Lab\BOOKS\.` | A second spelling |
| `C:\Lab\Books\Backup` | A new child |
| `C:\Lab` | The other direction |
| `C:Books` | A missing slash |
| `Z:\Books` | A drive mapping you haven’t inspected |

In `timber.py`, compare how the parser treats `-s` and `-d`. In `set_sync_settings()`, locate the first directory creation. Which questions must be answered *before* that line?

### Put your decisions on trial

Under `tmp_path`, test a proposed validator by itself. Include a missing destination with a valid parent. For rejected inputs, prove neither tree changed. You can replace the write operations in your test with stand-ins that record calls without making changes. Never run a live recursive copy into its own source.

### Try it in either editor

- **VS Code** — Set a breakpoint at the start of validation in the isolated test. In **Variables** compare the supplied strings with the paths your validator derives. Are both available when validation fails?
- **PyCharm** — Pause at the same boundary. Use **Evaluate Expression** on the path objects’ `.parts` values. Which pair fooled a character-by-character comparison?

<details>
<summary>Hint · If two names look different</summary>

Compare [path components and file identity](https://docs.python.org/3/library/pathlib.html#pathlib.Path.samefile). An existing object has an identity you can inspect. A new destination only has a proposed name and existing ancestors. A mapped drive may be another route to a share.

</details>

### What would earn your approval?

Accept distinct accessible roots and a valid new destination. Refuse invalid inputs, overlap in either direction and unresolved identity. Keep links and Windows junctions from redirecting writes. Refuse unsupported paths or entries before traversal. Recheck relevant parents before writing. Record any Windows or share cases still untested.

**Branch review.** Show one safe sibling and one unsafe child that share a prefix. Leave TV-007 open. Next, decide which folders Timber must leave alone.

### Check your reasoning

Is Bookshelf a child of Books just because its name starts with Books?

- **A.** No. They can be siblings.
- **B.** Yes. The prefix matches.

<details>
<summary>Compare your answer</summary>

**A.** Compare complete path components. On a real drive, also check aliases and filesystem identity.

</details>

> **Pause here.** Complete the directory exclusions lesson before Part B.

---

[Previous](Timber_TV-004_Retries.md)  ·  [Lesson map](Timber_Start_Here.md)  ·  [Next → Directory exclusions](Timber_TV-005_Exclusions.md)

---

## Part B

**Did that file really disappear?**

**Timber · TV-007 · B**  ·  Plan §6.3  ·  D-01 to D-11  ·  Suggested branch `fix/safe-deletion`

> Jennifer’s test share lists one book, then stops responding. Your side has 200. **How many deletions can you defend?**

### Two scans, one list

Imagine these observations from the same pair of disposable trees. Deletion was requested. Exclusions have already been applied.

| What the scan returned | How the scan ended |
|---|---|
| `A.txt` | Visited every eligible directory successfully |
| `A.txt` | Permission denied while opening the next directory |

An analyzer received the same list both times. What else would it need to know before it could safely act on the difference?

Follow the original `sync()` from `file_copy()` to `file_delete()` to `update_dirname_datetime()`. Mark the places where a failure can turn into a harmless-looking count. How would your batch file ever find out?

### Test the decision without deleting anything

Start with a fake scan that returns one entry and then reports an error. Capture calls to deletion and renaming using test doubles. Compare with a complete scan, then repeat with `-x` off. Stay under `tmp_path` and simulate the disconnect. Include one healthy case with a real extra file. Otherwise, a program that never deletes anything could pass every test.

### Try it in either editor

- **VS Code** — Break where the deletion decision is made. Select the `sync` frame under **Call Stack**. Find the value that tells you whether the scan finished. If it doesn’t exist, write that down.
- **PyCharm** — In the Debug window, select `sync` under **Frames**. Compare its variables for the complete and interrupted scans. Is the evidence distinguishable here?

<details>
<summary>Hint · If no exception reached the caller</summary>

Check how [os.walk handles errors](https://docs.python.org/3/library/os.html#os.walk) by default and why [exists](https://docs.python.org/3/library/os.path.html#os.path.exists) can be false. List three different meanings of “I didn’t see the file.”

</details>

### Finish the safety argument

Require a complete pair of scans and successful copying and verification. For this lab, block deletion on an unexpectedly empty eligible source. Recheck roots, containment, absence and each candidate immediately before acting. Protect exclusions and the root. Stop at the first failure. Report any work already done and return a nonzero status for a failed run.

Prove that partial runs never advance the Books date. A successful rename must stay in the intended parent and leave a colliding folder alone. Repeat the protected-file test from TV-005.

**Pull request practice.** Review P-01 through P-09 and D-01 through D-11 together. If the second deletion fails, how would you explain the first one to the user?

### Check your reasoning

The source scan failed after one file. The batch requested deletion. What belongs in the deletion plan for this run?

- **A.** No authorized deletions.
- **B.** Every file the scan did not return.

<details>
<summary>Compare your answer</summary>

**A.** The scan cannot establish absence. Report an incomplete run and preserve the destination.

</details>

---

[Previous](Timber_TV-005_Exclusions.md)  ·  [Lesson map](Timber_Start_Here.md)  ·  [Next → Empty directories](Timber_TV-006_Empty_Folders.md)
