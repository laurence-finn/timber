# Which executable did you test?

**Timber · Capstone**  ·  Plan §8  ·  G-01 to G-08  ·  Suggested branch `release/stabilization`

> The tests pass in PyCharm. You find three copies of `timber.exe` on different drives. **Which one did you just test?**

## Rehearse a release, using disposable data

You’re the reviewer this time. A teammate hands you a green test run and a Windows executable. Decide what would let you connect the two. Use §8 as your full checklist. Treat an unrun check as pending.

| Plan checks | Evidence to collect |
|---|---|
| G-01 · G-02 | All seven findings, regression results on Windows, skipped cases, residual risks, interpreter, dependencies and clean commit |
| G-03 · G-04 | Local CLI and a noncritical removable device, including timestamps, failures and reconnection |
| G-05 · G-06 | A test-only Windows share in each direction, denied access and interrupted scans, plus a disposable multi-job batch with spaces and dated folders |
| G-07 · G-08 | Reviewed PyInstaller spec, build from that tested revision, repeat key checks on the actual executable, record its SHA-256 and review the release decision |

## The two-job challenge

In a copy of your batch workflow using only dummy paths, make job one fail validation. Let job two leave an unmistakable marker **if** it runs. Predict the process status, the marker and the date on the first folder. What would make the batch stop when Timber reports failure? Compare with §8.3 after you try.

## Try it in either editor

- **VS Code** — In **Source Control** inspect **Changes** and **Staged Changes** separately. A file can appear in both. Would your test run and your next commit contain the same edit?
- **PyCharm** — Open **Commit**, select a changed file and use **Show Diff**. Check what is selected for commit. Are any local edits affecting the build but missing from that selection?

<details>
<summary>Hint · If two executables have the same name</summary>

Compare `Get-FileHash .\dist\timber.exe -Algorithm SHA256` with the digest of the exact test copy. A matching hash connects two files. What evidence connects the tested file to a source commit? See [how PyInstaller reads a spec](https://pyinstaller.org/en/stable/spec-files.html).

</details>

## Write the release decision

Finish three sentences. *I tested ___ at commit ___. I still don’t know ___. I would hold or release because ___.* Reconcile unanswered policy questions with §12, including how to handle a newer destination when you and Jennifer trade roles.

The exercise ends with a recommendation. Leave the original releases, production batch files and backups untouched. A green source suite alone cannot establish that a particular Windows executable is ready to use.

## Check your reasoning

Two executables have the same SHA-256. Does that establish which Git commit produced them?

- **A.** It establishes the commit.
- **B.** It gives strong evidence that their bytes match.

<details>
<summary>Compare your answer</summary>

**B.** Tie the digest to a clean revision, build configuration and recorded test run to establish provenance.

</details>

---

[Previous](Timber_TV-006_Empty_Folders.md)  ·  [Lesson map](Timber_Start_Here.md)  ·  [Return → Start here](Timber_Start_Here.md)
