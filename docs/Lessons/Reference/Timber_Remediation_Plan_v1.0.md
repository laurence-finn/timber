# Timber Remediation Plan

**Version:** 1.0  
**Date:** December 8, 2026  
**Status:** Proposed — for guided implementation by Laurence Finn  
**Companion:** `Timber_Vulnerability_Report_v1.0.md`

## 1. Purpose and scope

This plan guides you through fixing the seven findings in the vulnerability report yourself. It assumes you understand basic Python syntax, functions, classes and exceptions, but are still developing experience with automated testing, Git, and defensive filesystem programming.

The goal is a safer maintenance release of the existing Timber application, not a new application or a broad refactoring. Keep its standalone Windows executable, command-line interface, external-drive workflow, and reversible one-way network synchronization. Existing flags (`-s`, `-d`, `-x`, `-i`) should continue working. Source and destination roles can be reversed between runs, but each run has exactly one authoritative source.

Do not implement saved profiles, automatic drive-letter or dated-folder discovery, a GUI, performance optimizations, bidirectional synchronization, or a new package architecture as part of this effort. They can be considered after stabilization.

The examples below are learning aids, not finished patches. You should write the implementation, ask questions when stuck, and understand each change before committing it. A few targeted supporting changes to failure reporting and the existing date-based rename are necessary to ensure a failed or unsafe sync cannot masquerade as a successful one; these are release safeguards, not additional findings in the vulnerability report.

## 2. Immediate operational precautions

- Stop running the old Timber executable against real backup folders, including when `-x` is omitted. Leave existing copies of your data intact.
- If you need an urgent backup before Timber is fixed, make an independent, non-destructive copy to a new destination, with sufficient free space, and verify it. Do not overwrite or delete your only good backup.
- Keep real external drives and network shares out of the development test environment. Use disposable folders and test-only shares. Never deliberately disconnect a drive containing irreplaceable data to test a failure.
- Keep the 2024 releases and original Git history intact. Do not replace the distributed executables until the new candidate passes the release gates in Section 8.

## 3. Work sequence and traceability

The order is based on dependencies, not just the severity labels. Establish tests first, fix destructive replacement and related copy behavior as a group, then fix exclusions and deletion planning together. Do not release intermediate branches for use on real backups.

| Step | Finding(s) | Deliverable | Suggested feature branch |
|---|---|---|---|
| 0 | All | Reproducible baseline and safe test harness | `test/remediation-baseline` |
| 1 | TV-002, TV-001, TV-003, TV-004 | Safe copy, verification, retries and accurate results | `fix/safe-copy` |
| 2 | TV-007 (path validation) | Reject invalid, overlapping or unsafe paths | `fix/path-validation` |
| 3 | TV-005 | Shared, reliable directory exclusions | `fix/directory-exclusions` |
| 4 | TV-007 (deletion safety) | Fail-closed deletion and failure handling | `fix/safe-deletion` |
| 5 | TV-006 | Empty directory synchronization | `fix/empty-directories` |
| 6 | All | Windows verification, packaging, documentation | `release/stabilization` |

Use a working checklist or GitHub issues to track progress. A finding stays open until its acceptance criteria pass and its evidence has been reviewed. TV-007 requires both Steps 2 and 4.

## 4. Step 0 — Prepare a safe development environment

### 4.1 Establish your Git baseline

Open PowerShell in the repository (clone it first if you do not already have a local working copy):

```powershell
git clone https://github.com/laurence-finn/timber.git
cd timber
git status
git switch main
git pull --ff-only
git log -5 --oneline
git tag --list
```

If you already have the repository, skip `git clone` and `cd timber`. If `git status` reports local changes, inspect them and preserve them before switching branches or pulling. Do not use `git reset --hard` to get a clean tree. Record the starting commit (`git rev-parse HEAD`) in your work notes. Check that the existing 1.0 and 1.0.1 tags and releases remain present.

Create the baseline branch:

```powershell
git switch -c test/remediation-baseline
```

A branch is a named line of development. It lets you experiment without changing `main` until you review and merge the work.

### 4.2 Set up Python and pytest

Use your installed, supported Python version and record its exact version. The following commands use Windows PowerShell and avoid requiring activation of the virtual environment:

```powershell
py --version
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install tqdm pytest
.\.venv\Scripts\python.exe -m pip show tqdm pytest
.\.venv\Scripts\python.exe -m pytest --version
```

Record the working dependency versions in a development requirements file; later, record PyInstaller in the build requirements. Add `.venv/`, `__pycache__/`, `.pytest_cache/`, `timber.log`, `build/`, and `dist/` to `.gitignore` as appropriate. Do not ignore source files or the verified packaging configuration. Do not include personal paths or data in test fixtures.

### 4.3 Write a first regression test

Create `tests/test_sync.py`. `tmp_path` is a pytest fixture that creates an isolated temporary directory for each test. `monkeypatch.chdir()` keeps the existing relative `timber.log` out of your repository. The fixture closes the existing logger even if a test fails.

```python
import os

import pytest

from timber_sync import TimberSync


@pytest.fixture
def sync_env(tmp_path, monkeypatch):
    monkeypatch.chdir(tmp_path)
    source = tmp_path / "source"
    destination = tmp_path / "destination"
    source.mkdir()
    destination.mkdir()
    timber = TimberSync()
    try:
        yield timber, source, destination
    finally:
        timber.logger.close_log()


def test_new_copy_preserves_modification_time(sync_env):
    timber, source, destination = sync_env
    original = source / "book.txt"
    original.write_bytes(b"example")
    os.utime(original, (1_700_000_000, 1_700_000_000))

    timber.file_copy(str(source), str(destination), [])

    copied = destination / "book.txt"
    assert copied.read_bytes() == original.read_bytes()
    assert copied.stat().st_mtime_ns == original.stat().st_mtime_ns
```

Run it:

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

Expect this test to fail on the original source: `shutil.copy()` does not preserve the timestamp. This is a useful failure, not a reason to change the assertion. It establishes evidence that you can measure the effect of a fix. The test uses a fixed whole-second timestamp to reduce filesystem precision issues; add appropriate tolerance tests for real removable filesystems later.

Also create a few passing baseline tests: copying a new file, updating a changed file, leaving an unchanged file alone, and preserving extra destination files with deletion disabled. Test the existing CLI on disposable folders in Windows. Record known failures separately; if you use `pytest.mark.xfail(strict=True, reason="TV-001")` to keep a baseline suite green, remove the mark when the defect is fixed. Never hide unexpected failures using broad xfail markers.

### 4.4 Git checkpoint

Inspect changes, stage the intended files, and commit the test setup. The following commands assume you created `tests/test_sync.py` and updated `.gitignore`; adjust the explicit paths to include your requirements file if applicable.

```powershell
git status
git diff
git add tests/test_sync.py .gitignore
git diff --staged
git commit -m "test: establish safe Timber regression baseline"
git push -u origin test/remediation-baseline
```

Open a pull request in GitHub. Explain that it adds test infrastructure and records known defects, not a production fix. Review the Files changed tab and test results. Merge only the reviewed changes; then update local `main` with `git switch main` and `git pull --ff-only`. For later steps, repeat the branch-and-PR cycle. You may use a standard merge commit to preserve the original feature commits; this is a proposed learning workflow, not a requirement imposed on your repository.

## 5. Step 1 — Fix copying, verification and retries

**Findings:** TV-002 (Critical), TV-001 (High), TV-003 (High), TV-004 (High)  
**Files:** `timber_sync.py`, tests  
**Branch:** `fix/safe-copy`

These four problems affect the same code path, so solve them coherently. The key principle is: never remove or modify a valid existing destination file until a complete, verified replacement is ready.

### 5.1 TV-002 — Replace safely

Read `file_copy()`, especially the branch that calls `os.remove()` before `shutil.copy2()`. Trace what happens if copying fails after removal. Then sketch a helper that handles both new and updated files. A suitable signature might be:

```python
def copy_verified(source_file, destination_file):
    # Stage, verify and commit the copy; raise on failure.
    ...
```

Implement it yourself using these hints:

1. Create a uniquely named temporary file in the intended destination file's parent directory, using `tempfile.mkstemp()` or a suitable alternative. A same-directory temporary file avoids cross-volume replacement problems. Close the temporary handle before reopening it on Windows.
2. Use `shutil.copy2()` to copy the source to that temporary file. The final destination path must not be the target of an incomplete copy.
3. Verify the temporary copy (Section 5.3), including detecting obvious changes to the source during copying.
4. Use `os.replace(temporary_path, destination_file)` as the commit point. Do not pre-delete the destination. If replacing a locked file fails, report it and keep the existing file.
5. Use `try/finally` to clean up only the temporary file owned by this attempt. A cleanup failure should be reported without masking the original error. Do not sweep arbitrary temporary-looking files from the destination.

A file replacement is only atomic where the filesystem supports it; this does not promise durability through all power-loss, disconnection, or network-failure scenarios. A copy interrupted by a process crash can leave a staging file behind. Do not delete old backups to make room for staging: insufficient disk space must leave the existing backup intact.

**Tests to write before accepting the change:**

| Test | Expected behavior |
|---|---|
| C-01: Successful update | Final contents are correct; no owned temporary file remains. |
| C-02: Copy writes partial data, then raises `OSError` | Original destination bytes remain unchanged; failure is reported. |
| C-03: Verification fails | Original destination remains unchanged; temporary copy is discarded. |
| C-04: `os.replace()` raises `PermissionError` | Original destination remains unchanged; no success is reported. |
| C-05: New file copy fails | No incomplete file is published under the final name. |

**Learning exercise:** use `monkeypatch` to replace `shutil.copy2()` in your module with a test function that writes a few bytes into the supplied staging path, then raises `OSError`. Assert that the actual final destination still contains its original bytes after the operation fails. Simulate disk-full and locked-file errors without actually filling a disk or locking personal files.

### 5.2 TV-001 — Preserve timestamps

Use `shutil.copy2()` for both new and updated files in your new helper. Understand the distinction: `copy()` preserves contents and permissions, while `copy2()` also attempts to preserve file metadata such as modification time. Actual metadata support depends on the destination filesystem.

Run the baseline timestamp regression test. Add a test that copies a file dated January 1, replaces the source contents with different bytes of exactly the same size dated January 2, and checks that analysis schedules an update. Use explicit timestamps with `os.utime()`, not `sleep()`.

**Acceptance:** C-06: new copies preserve source modification time on the test filesystem; C-07: subsequent newer, same-size files are scheduled correctly; C-08: successful updates also preserve timestamps and a repeat sync does not unnecessarily copy unchanged files.

**Important limitation:** This does not change the existing comparison policy. A source older than an equal-sized destination, or differing content with identical metadata, may still not be selected for copying. For your reversible Books workflow, don't assume selecting the source automatically resolves all such cases. Before release, document the existing selection policy and either report ambiguous/newer-destination conflicts or obtain an explicit decision to retain the current behavior. Do not silently change overwrite policy as part of the timestamp fix.

### 5.3 TV-003 — Verify before publishing

Your existing `check_corrupt()` both checks and deletes files. Separate these responsibilities. A verification function should return a clear result or raise an exception; it should not delete a final destination file. At a minimum compare sizes for inequality, not just whether the destination is smaller. Treat a missing or unreadable temporary file as failure, not success.

Use source metadata captured immediately before copying and compare it with fresh metadata after copying/verification. If size or modification time changes, fail the attempt rather than knowingly publish an unstable source. This does not provide a snapshot of actively changing files; document that limitation.

A size check cannot detect changes that preserve length. For a backup utility, my recommendation is SHA-256 verification of newly copied/updated files during this stabilization release, not hashing the entire directory tree every run. This is a proposed policy decision: if you decide to make hashes optional for performance, explicitly document the default and the remaining same-size corruption risk. Do not claim that size-only verification proves identical contents. Hash source and staged destination using buffered reads (e.g., `hashlib.file_digest` if your chosen Python version supports it); check source metadata again before publication.

**Acceptance tests:**

- C-09: smaller and larger staged files fail size verification.
- C-10: missing or unreadable staged file fails verification.
- C-11: identical bytes pass; different same-length bytes fail when hash verification is enabled.
- C-12: source metadata changing during copying prevents publication.

If you use size-only verification, record C-11 as a deliberately unmitigated limitation rather than pretending that the same-size problem was eliminated. The hash decision must be reviewed before closing TV-003.

### 5.4 TV-004 — Repair retries and counts

Move the retry loop around the entire stage–verify–replace operation. Each attempt starts with a fresh staging file. No attempt should rely on a previous attempt's partially copied file or delete the final destination. Use a bounded loop, for example `for attempt in range(1, 4):`, and catch expected filesystem/verification errors, not every programming error. Retry transient failures; reject unsafe paths and other permanent failures without repeating destructive work.

Increment the successful copy or update count exactly once after the helper completes. An exhausted retry is a failed operation, not a successful copy. Track failed operations separately and advance the progress bar once per scheduled file, regardless of retry count. Log the path, attempt, and reason for failure. Decide how to handle a source or destination that changes independently during execution: do not overwrite a newly changed destination on the strength of stale planning metadata.

**Acceptance:** C-13: first attempt fails, second succeeds, and the success count is one. C-14: all three attempts fail; original destination is preserved, count is zero, failure is recorded. C-15: retries of updates never raise an incidental `FileNotFoundError` from deleting a previously removed destination. C-16: progress and summary reflect successful and failed operations accurately.

### 5.5 Checkpoint

Run the baseline and copy tests. Suggested commits: `fix: stage file copies before replacing backups`, `fix: preserve timestamps and verify staged copies`, and `fix: bound retries and count only successful copies`. Keep tests alongside the implementation they verify. If splitting the commits would leave a broken intermediate state, keep the inseparable change together. Push and review the PR before merging. Do not use this partial remediation against real data.

## 6. Steps 2–4 — Protect paths, exclusions and deletions

### 6.1 Step 2: TV-007 — Validate paths before any mutation

**Branch:** `fix/path-validation`  
**Files:** `timber.py`, `timber_sync.py`, tests

Study `set_sync_settings()`. Currently it indexes the destination string before reliably establishing it is valid, creates the destination early, and lacks overlap checks. Update validation so neither path is modified until both are accepted. Make `-d` required for the existing synchronization command as an associated input safeguard.

Use `pathlib.Path` or `os.path` deliberately. Read about `resolve()`, `samefile()`, `relative_to()` and Windows path normalization. `commonprefix()` is a string comparison, not a containment check. Comparing raw strings alone will miss case variations, trailing separators, relative aliases, links, or some alternate network names.

Suggested approach:

- Require an existing, readable source directory and a valid destination path, including support for absolute drive paths and UNC paths. Reject ambiguous drive-relative paths such as `C:Books`. Allow a new destination only after validating its existing parent/ancestor and its relationship to the source. Do not create it until preflight succeeds.
- Reject identical directories and either direction of ancestor/descendant overlap. Normalize case appropriately for Windows and compare resolved paths; use filesystem identity checks for existing paths when supported. Validate the would-be destination's parent and path components too. Fail closed if identity/containment cannot be established safely; mapped drives and UNC aliases need explicit Windows verification.
- For the initial safety release, a conservative policy is to reject or explicitly protect symlinks, junctions and other unsupported reparse points rather than follow them. Inspect each relevant path component and tree entry without following links; `os.walk(followlinks=False)` alone is not sufficient for all Windows reparse points or destination writes. Use APIs supported by your chosen Python version and verify actual Windows behavior. Never copy through or delete through an unsafe destination link.
- Recheck the relevant roots and parent paths before modifying files; stop on changes or inaccessible paths. This is not a guarantee against adversarial concurrent filesystem changes. State the supported operating conditions (ordinary, trusted local/SMB folders, no concurrent path topology changes).

**Acceptance tests:** P-01: valid distinct local directories; P-02: missing/unreadable source; P-03: missing destination argument or malformed path; P-04: identical paths, including aliases/case; P-05: destination inside source; P-06: source inside destination; P-07: valid new destination outside source; P-08: source/destination links or junctions that escape the tree; P-09: supported UNC paths and equivalent mapped-drive/UNC aliases (reject overlap, or reject unsupported ambiguous configurations). Invalid cases must cause no file creation, update, deletion, or rename. Use Windows-only tests for junctions, drive aliases and UNC paths; a skipped test is not a passed Windows check.

**Checkpoint:** `fix: reject unsafe synchronization paths`. Keep this branch focused on validation; the deletion failure policy is covered in Step 4.

### 6.2 Step 3: TV-005 — Make exclusions consistent

**Branch:** `fix/directory-exclusions`  
**File:** `timber_sync.py`, tests

Read `set_ignored_directories()` and both analysis methods. Trace the difference between a directory name such as `temp` (any matching directory) and a relative path such as `documents\\finances` (only that subtree).

Build a single helper that decides whether a directory relative to the synchronization root should be excluded. Use consistent path normalization on both input rules and candidate paths, including Windows separators and case. Always initialize rules, including `$RECYCLE.BIN`, even if `-i` is omitted. Reject malformed absolute or parent-traversal exclusion rules rather than unexpectedly broadening them. Decide how whitespace and comma-separated rules are handled and document that behavior.

Use top-down traversal to prune excluded subtrees before visiting any of their descendants. Apply the same rules to source and destination scans, copy/update, deletion and empty-directory operations. Collect eligible directories top-down and sort deepest-first later if they must be removed; do not depend on changing `dirs[:]` during a bottom-up walk to prevent traversal. Never delete an ignored directory or an ancestor containing protected content.

**Practice:** draw a small directory tree with `temp` at two depths, `documents/finances/private`, and `other/finances`. Predict what the rules `temp,documents/finances` should do before coding. The two `temp` subtrees and only the specified `documents/finances` subtree should be protected.

**Acceptance:** E-01: name-only exclusions at multiple depths; E-02: path-specific exclusion does not affect a similarly named sibling; E-03: slash/backslash and Windows case variants work consistently; E-04: descendants of excluded directories are never copied, updated or deleted; E-05: `$RECYCLE.BIN` protected without `-i`; E-06: ignored destination-only descendants and their ancestors remain safe with deletion enabled. Use sentinel files in ignored directories and assert their bytes remain unchanged.

**Checkpoint:** `fix: apply directory exclusions consistently`.

### 6.3 Step 4: TV-007 — Fail closed when planning or executing deletions

**Branch:** `fix/safe-deletion`  
**Files:** `timber_sync.py`, `timber.py`, tests

This is the other half of the critical path-validation finding. Study how `file_analyze_for_deletion()` uses `os.path.exists(source_file)` and how `sync()` proceeds to deletion after copying. A negative existence check is not a reliable authorization to delete. Network loss, denied permissions, or incomplete traversal must not be interpreted as legitimate absence.

Implement a conservative deletion workflow:

1. Confirm the source and destination are valid and accessible. Complete a trustworthy inventory of the non-excluded source namespace before authorizing any deletion. Make traversal failures explicit (`os.walk(..., onerror=...)`, with errors propagated or recorded as fatal to deletion). Do not silently omit unreadable subtrees. Apply the same rule to destination inventory errors. A deliberately excluded subtree is protected, not evidence of absence.
2. Build a deletion plan using the inventory and paths relative to the validated roots, rather than `commonprefix()` or repeated ambiguous `exists()` calls. Verify every candidate is within the expected destination and not protected by exclusions or unsafe path components.
3. Do not begin deletion if preflight, scan, copy, or verification has failed. A conservative policy is to abort all deletions after any such failure, even if other operations succeeded. Consider an empty or unexpectedly changed source a special hazard: for this release, reject deletion from an empty eligible source unless you explicitly design and test an intentional-empty-source authorization. Do not silently wipe a destination because a share happens to appear empty.
4. Revalidate source accessibility and planned absence, destination identity/containment, and candidate state immediately before each deletion. If the source parent is absent, establish that the absence is genuine under the accessible root; ambiguous failures block deletion. Stop subsequent deletions on errors or changed inventory. A full, reliable source inventory and revalidation reduce risk but do not make a live network share transactional; a failure after a successful deletion cannot automatically undo that deletion.
5. Delete only explicitly planned files, then eligible directories deepest-first using `os.rmdir()` (not recursive removal). Do not delete the synchronization root. Preserve destination-only items whenever `-x` is omitted.
6. Give the caller meaningful nonzero exit status on unsafe, failed, or partial runs. Don't print an unqualified `Sync complete` on failure. Do not perform the existing date-based directory rename after a failed/partial sync. When it is allowed, verify the rename stays within the intended parent and doesn't replace an existing folder; report rename failures. These are minimal supporting safeguards for the existing workflow.

**Acceptance tests:** D-01: healthy source and `-x` delete only intended destination-only items; D-02: `-x` omitted retains them; D-03: source scan encounters `PermissionError`; D-04: simulated network disconnect or other `OSError` after initial validation; D-05: source subtree inaccessible or source appears unexpectedly empty; D-06: copy/verification failure prevents deletions; D-07: destination path changes or becomes unsafe after planning; D-08: deletion itself fails, subsequent deletions stop, summary and exit status show failure; D-09: excluded items survive; D-10: no date rename after failure; D-11: a healthy date rename works without overwriting a colliding target. For D-03 through D-07, assert no destination data is deleted when the error is detected before deletion begins. For D-08, report any already completed deletions truthfully.

**Practice:** write a fake traversal or monkeypatch an operation to raise an error after returning a valid entry. This tests why a scan that returns some files is not necessarily a successful scan. Check that no deletion call occurs when the failure is injected before execution.

**Checkpoint:** `fix: prevent deletion after incomplete or failed synchronization`. Review TV-007's entire test set before closing it. Do not consider a happy-path network test sufficient evidence of failure handling.

## 7. Step 5 — TV-006: Handle empty directories

**Branch:** `fix/empty-directories`  
**File:** `timber_sync.py`, tests

Now that path validation and exclusions are shared, extend the source scan to include eligible directories even if they contain no files. Create missing eligible destination directories independently of file copy operations. Preserve existing directories that also exist in the source.

In `file_delete()`, distinguish “no files to delete” from “nothing to delete.” Clear both deletion collections at the start of planning so stale directory entries cannot leak into a later run. Use the protected, bottom-up directory removal plan from Step 4, and apply the same deletion-enabled and failure gates. Do not remove a directory containing ignored content or a directory that still exists in the source.

**Acceptance:** F-01: empty source directories are replicated, including nested empty directories; F-02: extra empty destination directory is removed with `-x` on a healthy nonempty eligible source; F-03: extra empty directories retained without `-x`; F-04: ignored empty directories remain protected; F-05: directory containing ignored or other retained data is not removed; F-06: repeated planning does not reuse stale directories; F-07: directory creation/removal failures are reported accurately and obey deletion safety rules. Test with a source containing at least one retained file for F-02 so it does not bypass the empty-source safeguard in Step 4.

**Checkpoint:** `fix: synchronize empty directories safely`.

## 8. Step 6 — Verify and release the stabilized version

Do not distribute a new executable merely because the Python tests pass. This is a Windows-first application and the original review was not a Windows or SMB certification.

### 8.1 Automated and manual release gates

| Gate | Evidence required |
|---|---|
| G-01: Finding closure | All seven findings reviewed against the report, with relevant acceptance tests passing or explicitly agreed, documented residual limitations. No open critical/high safety defect. |
| G-02: Regression suite | Full pytest run on Windows; baseline xfails for repaired defects removed; record Python version, dependency versions, commit SHA and pass/fail/skip counts. |
| G-03: Local CLI | Disposable folders: new, changed, unchanged, extra files, deletion off/on, exclusions, empty directories, same/nested paths, missing arguments and failure exit codes. |
| G-04: Removable drive | Test-only external drive or disposable directories on a noncritical test device: new/updated files, timestamps for its filesystem, reconnected drive, insufficient-space/failure simulation, deletion safeguards. Do not use the real backup tree. |
| G-05: Network | Disposable Windows SMB share: both PCs serving as source in separate runs, locked files, permission failures, UNC and alias checks, simulated or controlled loss of connectivity on test-only data. |
| G-06: Existing automation | Run a test batch file with multiple jobs and explicit paths, including `Books YYYY-MMDD` rename behavior. Check quoting for paths with spaces and nonzero exit propagation; no real StarTech batch file changes yet. |
| G-07: Executable | Build from the exact tested commit with recorded PyInstaller version/configuration; rerun key CLI, safety and network/removable smoke checks using the packaged executable itself. |
| G-08: Release integrity | Review diff and docs, record executable SHA-256, retain original tags/assets, and approve publication and replacement of old copies explicitly. |

Use a Windows environment for real path semantics. If a platform or network failure test cannot be performed, document the blocker and do not mark that release gate passed. Simulated errors are useful but are not a substitute for the required environment checks.

### 8.2 Packaging and documentation

The project contains an original `timber.spec`; the current GitHub root listing does not show it. Review it before rebuilding and deliberately decide whether to commit a corrected spec. Do not assume it matches the released executable. Keep the existing portable executable workflow. Record exact runtime/build dependency pins and the actual build command in a build note; do not overwrite original 2024 release assets. If the existing spec is appropriate after review, a typical command is:

```powershell
.\.venv\Scripts\python.exe -m PyInstaller --clean timber.spec
Get-FileHash .\dist\timber.exe -Algorithm SHA256
```

Install a recorded PyInstaller version before building. The output path and options must match your reviewed spec. If the original spec points to obsolete paths or options, correct and test it first. Test a copy of the executable in a disposable directory as you would run it from an external drive.

Update README with the exact comparison/verification policy, supported exclusions, safe deletion behavior, limitations, usage examples and exit codes. Add a changelog entry mapping fixes to finding IDs. A maintenance version such as `1.0.2` is a suggestion only; decide versioning/tagging with the owner when the candidate is ready.

### 8.3 Suggested batch-file safeguard (test only)

The current CLI can appear successful after skipped errors. After implementing meaningful exit codes, a test batch file can stop immediately on a failed synchronization. This example assumes the test paths are disposable and already prepared:

```bat
@echo off
"%~dp0timber.exe" -s "%~dp0test-source" -d "%~dp0test-destination"
if errorlevel 1 exit /b %errorlevel%
exit /b 0
```

Repeat the check after each job in a multi-job batch file if you want to stop the batch at the first failed job. Preserve the real batch files until release verification is complete.

### 8.4 Deployment

After release approval, keep an inventory of your known old `timber.exe` copies and replace them deliberately. Preserve a clearly labeled historical copy for reference, not daily use. For your first real run, retain an independent backup, verify source and destination direction, and start with deletion disabled. Inspect the log and spot-check updated files before resuming routine deletion-enabled jobs. For existing backups, remember earlier versions may have skipped some equal-size files; a normal incremental sync does not prove that all historical contents are identical. Consider a separate read-only comparison of important directories before treating them as fully synchronized.

## 9. Git practice throughout the effort

For each remediation step:

```powershell
git switch main
git pull --ff-only
git switch -c fix/example
# Write a regression test; observe the expected failure.
# Implement the fix; run the test and full suite.
git status
git diff
git add timber_sync.py tests/test_sync.py
git diff --staged
git commit -m "fix: describe one specific improvement"
git push -u origin fix/example
```

Replace `fix/example` and staged paths with the actual branch and files. Create a PR, describe the finding IDs, explain what you changed and why, include test results, and review the diff before merging. Use `git log --oneline --graph --all` to see your branch history. Commit at meaningful checkpoints, not every keystroke. If you need to undo a published change, learn `git revert` rather than rewriting shared history. Keep the 2024 release tags untouched.

Suggested PR description:

```markdown
## Findings addressed
TV-...

## What changed and why
...

## Verification
- Regression test(s) and expected failure before the fix
- Results after the fix
- Full suite results
- Windows/network checks still pending, if any

## Limitations or decisions
...
```

## 10. Remediation tracker

| Finding | Status at v1.0 | Closure evidence |
|---|---|---|
| TV-001 | Open | C-06 through C-08 |
| TV-002 | Open | C-01 through C-05 |
| TV-003 | Open | C-09 through C-12; verification policy decision |
| TV-004 | Open | C-13 through C-16 |
| TV-005 | Open | E-01 through E-06, D-09, F-04/F-05 |
| TV-006 | Open | F-01 through F-07 |
| TV-007 | Open | P-01 through P-09, D-01 through D-11 |

Record the implementation commit/PR, actual test names/results, platform evidence, reviewed limitations and closure decision for each finding. The proposed test IDs are a planning index, not evidence that tests already exist or have passed.

## 11. Your first assignment

For now, do only Step 0. Create the local Git branch, set up pytest, write the timestamp regression test and run it. You should be able to explain why it fails before touching the production copying logic. Then review your changes and make your first focused commit.

The next exercise is TV-002: trace the old update logic, design the staging helper in pseudocode, and write a failing test proving the old backup is lost on a partial copy. Use only `tmp_path` data. Work through the remaining copy-related findings together in Step 1. Seek a review at the design/test checkpoint if you are uncertain rather than experimenting on actual backups.

## 12. Assumptions and open decisions

This is a proposed learning and maintenance plan, not a completed implementation. No changes to Timber's runtime source, GitHub repository or published executables have been made in preparing these documents. Decisions that still require agreement include the final verification/hash policy, behavior for conflicting source/destination versions, empty-source deletion policy, supported reparse-point/network configurations, exact dependency versions, and the final release version. Conservative proposed defaults are used in the plan to avoid unsafe ambiguity. The supplied source was inspected and selected defects reproduced in Linux temporary directories; full Windows, SMB, removable-drive and packaged-executable validation remain outstanding. Safety is conditional on the operating environment and the specified safeguards, not a promise of protection against every conceivable interruption or concurrent change.
