# Git basics

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Install Git and set your name/email

```bash
git config --global core.excludesFile ~/.gitignore_global
git config --global alias.lg "log --graph --oneline --decorate --all"
```

```ini
# ~/.gitconfig
[includeIf "gitdir:~/work/"]
  path = ~/.gitconfig-work   # sets the work email for repos under ~/work
```

## 2. init, add, commit on a small folder

```bash
git commit --amend -m "Better message"   # fix the last message
git add -p                               # stage hunks one by one
git revert <sha-of-3rd-commit>           # new commit that undoes it
```

`reset --soft` moves HEAD and keeps the changes staged. `--mixed` (the default) unstages them but keeps your files. `--hard` throws the changes away. Use `revert` on shared history; `reset` rewrites it.

## 3. Create a branch and merge it

```bash
git switch -c a     # edit line 1, commit
git switch main
git switch -c b     # edit the same line, commit
git switch main
git merge a         # fast-forward
git merge b         # CONFLICT: edit the file, git add, git commit

# rebase version (instead of the last merge)
git switch b
git rebase main     # resolve, git add, git rebase --continue
```

Merging keeps both histories joined by a merge commit; rebasing replays `b` on top of `main` for a straight line. Compare them with `git lg`.

## 4. Create a GitHub repo and push to it

```bash
gh repo create react-plan --public --source=. --push
git switch -c feat/login
git commit -m "feat(auth): validate the login form"
git push -u origin feat/login
gh pr create --fill
gh pr merge --squash
```

Protect `main` under Settings → Rules → Rulesets: require a pull request before merging.
