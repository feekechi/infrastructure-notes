# Troubleshooting Log

## Entry 1: Day 1 Notes File Was Empty

**Date:** December 1–2, 2026

**Problem:**
The `day1.md` file existed in the GitHub repository, but after cloning the repository into Ubuntu, the file was empty.

**What I checked:**
- Used `ls -la` to inspect the repository.
- Used `cat day1.md` to inspect the file contents.
- Used `wc -c day1.md` to check the file size.
- Used Git commands to inspect the repository and its commit history.

**What I discovered:**
The original GitHub commit had created an empty file. The notes were included in the commit description rather than the actual file contents.

**Solution:**
- Opened the file using Nano.
- Entered the correct Day 1 notes.
- Saved the file.
- Staged the changes using `git add`.
- Created a new commit.
- Pushed the corrected file to GitHub.

**Lesson learned:**
A file appearing in a GitHub repository does not necessarily mean it contains the expected information. Always inspect files and verify their contents before assuming they are correct.
