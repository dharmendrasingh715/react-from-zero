# Git basics

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Install Git and set your name/email

Configure Git with a global `.gitignore`, an alias `git lg` for a pretty one-line graph log, and per-folder identity (work vs personal) using `includeIf`.

## 2. init, add, commit on a small folder

Make 5 commits, then: amend the last message, interactively stage only part of a file (`git add -p`), and undo the 3rd commit without losing later work (`git revert`). Explain reset --soft vs --mixed vs --hard.

## 3. Create a branch and merge it

Create two branches that edit the same line, merge one, then resolve the conflict in the other. Repeat with rebase instead of merge and compare the resulting history graphs.

## 4. Create a GitHub repo and push to it

Push your project, protect `main` so changes require a pull request, open a PR from a feature branch, and squash-merge it. Write a commit message following Conventional Commits.
