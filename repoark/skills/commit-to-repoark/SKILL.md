---
name: commit-to-repoark
description: Commit work to the in-house Repoark server, and later copy it to GitHub. Use when the person asks to commit, save, push or publish code "in Repoark", to make a new repository in Repoark, or to put a Repoark repository on GitHub.
---

# Commit to Repoark, then copy to GitHub

Repoark is the first home of the code. GitHub gets a copy only when the person asks, and a person approves it.

1. Find the repository with `list_repositories`. If it does not exist and the person wants a new one, call `create_repository` with the project, the name, a one-line description and the reason.
2. Read the files that you change with `read_file`, so that your new content starts from the current version.
3. Call `commit_files` with the repository (`project/name`), a branch, a short commit message, and the full new content of each file (`delete: true` removes a file). Use a new branch such as `ai/<topic>` unless the person names one. Give `reason` and `sources`.
4. Read the answer. A change can run at once, or it can wait for a person in Repoark (AI tools) who approves it with a security key. An Owner chooses this for each tool. A commit to the default branch, or a commit with a possible secret, always waits.
5. When a request waits, tell the person the request number. Call `request_status` with that number to see if it was approved, refused or done.
6. To review the change, open a merge request from the branch with `open_merge_request`.
7. Only when the person asks to put the code on GitHub, call `copy_to_github` with the repositories. The code leaves the network, so an Owner always approves it. The GitHub account is the one that an Owner set up on Mirrors and sync.

Never put a secret (a key, a token, a password) in a file. Repoark checks the files, but you must not depend on it.
