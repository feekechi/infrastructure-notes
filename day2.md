# Day 2: Linux Environment Setup and GitHub Version Control

## 1. Working with WSL2 and Ubuntu

- Opened Ubuntu through Windows Subsystem for Linux (WSL2).
- Learned that WSL allows Linux commands and tools to run within Windows.
- Identified the difference between the Windows filesystem and the Linux filesystem.
- Used `pwd` to identify the current working directory.
- Used `cd` to return to the Ubuntu home directory.
- Confirmed the home directory as `/home/user_felix`.

## 2. Linux Environment and Git Setup

- Confirmed that Git was installed in Ubuntu.
- Checked the Git version using `git --version`.
- Created a local copy of the GitHub repository using `git clone`.
- Navigated into the project directory.
- Used `ls -la` to inspect files and hidden directories.

## 3. GitHub Repository Management

Repository: `infrastructure-notes`

GitHub: https://github.com/feekechi/infrastructure-notes

Practised the following Git commands:

| Command | Purpose |
|---|---|
| `git clone` | Downloads a remote repository |
| `git status` | Checks the current state of the repository |
| `git add` | Stages changes for a commit |
| `git commit` | Saves staged changes locally |
| `git push` | Uploads local commits to GitHub |
| `git config` | Configures Git settings |
| `git log` | Displays commit history |

## 4. Configuring Git Identity

Configured the global Git identity in Ubuntu:

- Name: Ekechi Felix
- Email: feekechi@gmail.com

Used `git config --global` to configure the identity for future repositories in this Ubuntu environment.

## 5. GitHub Authentication

- Authenticated with GitHub using a Personal Access Token (PAT).
- Learned that GitHub does not accept normal account passwords for HTTPS Git operations.
- Successfully pushed local changes to the remote repository.

## 6. Troubleshooting and Lessons Learned

- Discovered that the initial `day1.md` file was empty despite having a commit.
- Used Nano to edit and save the file.
- Used `cat` to inspect the file contents.
- Resolved a Git author identity error by configuring the Git username and email.
- Learned to distinguish between a successful push and an unnecessary second push.
- Verified that the repository was synchronised.

## 7. Final Result

Successfully configured the Ubuntu development environment, connected the local Git repository to GitHub, committed the corrected Day 1 notes and pushed them to GitHub.

Final Git status:

`nothing to commit, working tree clean`

**Key takeaway:** I can now work with a Git repository from Ubuntu, track changes, create commits and synchronise my work with GitHub.
