# Git File Recovery and Repository Navigation

Date: 2026-12-21
Learning session: 2026-12-20
Status: Practical troubleshooting documented

## Objective

Understand how to locate missing files,
inspect Git history and recover tracked files.

## Practical Scenario

During a Git learning exercise, expected
files were not visible in the current directory.

The investigation involved checking Git history,
locating files and reviewing repository paths.

The working directory was an archive subfolder,
which contributed to the confusion.

The files were subsequently located and their
visibility was confirmed.

## Key Learning

- A file missing from the current directory
  is not necessarily deleted.
- Git paths depend on repository structure
  and the current working directory.
- Inspect repository history before attempting
  to recover a missing tracked file.
- Verify the correct path before using restore.

## Reference Commands

Check the current working directory:

```bash
pwd
```

Identify the repository root:

```bash
git rev-parse --show-toplevel
```

List tracked files:

```bash
git ls-files
```

Search for a file in the current directory tree:

```bash
find . -name "notes.txt"
```

Inspect the commit history:

```bash
git log --oneline --all
```

Inspect the history of a specific file:

```bash
git log --all -- archive/notes.txt
```

Preview a file from the current commit:

```bash
git show HEAD:archive/notes.txt
```

Restore a tracked file from HEAD:

```bash
git restore --source=HEAD -- archive/notes.txt
```

Run repository-relative examples from the
repository root. Confirm the file exists in
the selected commit before restoring.

## Safety

Check git status before restoring files.

Restoring a file can overwrite uncommitted
changes. Preserve important changes first.

Avoid destructive reset or clean commands
when investigating missing files.

## Outcome

The file-location issue was resolved during
the learning session.

The reference commands are provided for
revision and are not a claim that every
command was executed during the session.