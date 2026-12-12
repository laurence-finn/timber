# The folder you promised to ignore

**Timber · TV-005**  ·  Plan §6.2  ·  E-01 to E-06  ·  Suggested branch `fix/directory-exclusions`

> You’ve asked Timber to ignore `temp,Documents\Finances`. A file under that second folder exists only on the backup. **Does ignoring it protect it from deletion too?**

## Make an answer key of your own

Assume normal Windows case rules. Predict which entries the scanner should visit with those rules. Then do the same with no `-i` argument.

| Relative path | What it distinguishes |
|---|---|
| `Temp\loose.txt` and `Books\temp\notes.txt` | A directory name at two depths |
| `Documents/FINANCES/private/keep.txt` | A named subtree and its descendants |
| `Other\Finances\keep.txt` | A sibling that shares a name |
| `Documents\Finances-2025\index.txt` | A prefix that looks like a match |
| `$RECYCLE.BIN\hold.txt` | The built-in rule |

## Follow the walk

Read `set_ignored_directories()` and the call to it in `set_sync_settings()`. Then locate **both** destination walks in `file_analyze_for_deletion()`. Trace where a directory name becomes a relative path. Does every comparison use the same spelling?

Put a recognizable test file on just the destination side under `tmp_path`. First inspect the proposed copy and deletion lists. Assert that protected paths never enter either list and an ordinary destination-only neighbor is still eligible for deletion when requested. Save actual deletion for TV-007, part B.

## Try it in either editor

- **VS Code** — Add a conditional breakpoint in the top-down walk using `bool(dirs)`. Watch `root` and `dirs` before and after the slice assignment. Predict the next root.
- **PyCharm** — Choose **Add Conditional Breakpoint** on a line inside the top-down walk and use `bool(dirs)`. Step over the slice assignment and inspect the remaining names.

<details>
<summary>Hint · If the child still gets visited</summary>

Look at [when os.walk yields directories](https://docs.python.org/3/library/os.html#os.walk). Why can changing the list affect a top-down walk yet arrive too late in a bottom-up walk? Why would assigning a fresh list to the local name alone be different?

</details>

## Review both directions

Test slash styles, case, nested rules, the default recycle folder and protected ancestors. Reject invalid absolute or parent-traversal rules. Use the same exclusion policy everywhere. After the deletion checks are in place, repeat with `-x` on disposable data and read the protected bytes.

**Git practice.** Inspect your diff for two copies of the same rule. If you changed how matching works tomorrow, how many places would you have to remember?

## Check your reasoning

With only Documents/Finances excluded, what happens to Other/Finances?

- **A.** It is also protected by this rule.
- **B.** It remains eligible for scanning.

<details>
<summary>Compare your answer</summary>

**B.** The rule names a particular subtree. A rule consisting of just Finances would be broader.

</details>

---

[Previous](Timber_TV-007_Paths_and_Deletion.md#part-a)  ·  [Lesson map](Timber_Start_Here.md)  ·  [Next → Part B · Authorize deletions](Timber_TV-007_Paths_and_Deletion.md#part-b)
