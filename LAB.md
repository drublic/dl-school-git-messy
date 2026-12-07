# Lab — messy repo recovery

**Pairs · ~15 minutes** in the final block. Core path only; worktree is stretch if time.

You start from a **prepared messy repository**, not from an empty GitHub project. Goal: rebase a divergent feature onto `main`, resolve the conflict, and (if time) open a PR or try a worktree.

## Setup (once per machine)

```bash
git clone -b feature/welcome https://github.com/drublic/dl-school-git-messy.git
cd dl-school-git-messy
```

What you get:

- `main` ahead with a recent commit
- `feature/welcome` that diverged and will conflict on merge/rebase
- A second branch `hotfix/typo` for the worktree stretch
- A few noisy commits so `git log --oneline --graph --all` looks “real”

## Core path (~15 min)

1. **Orient**

   ```bash
   git status
   git log --oneline --graph --all -15
   git branch -vv
   ```

2. **Rebase the feature onto main**

   ```bash
   git switch feature/welcome
   git rebase main
   ```

   You will hit a conflict in `src/welcome.js`.

3. **Resolve · continue**

   - Open the conflicted file, pick/combine the right content, remove conflict markers
   - `git add <file>`
   - `git rebase --continue`
   - If it goes sideways: `git rebase --abort` and try again

4. **Confirm**

   ```bash
   git log main..HEAD --oneline
   ```

## Stretch (only if time)

**PR shape:** add a GitHub remote (or use this origin), `git push -u origin feature/welcome`, open a PR.  
**Protect main:** Settings → Branches → require PR before merge.  
**Worktree:** keep `feature/welcome` checked out; in a second folder:

```bash
git worktree add ../messy-app-hotfix hotfix/typo
cd ../messy-app-hotfix
# fix the typo → commit
git worktree list
# when done:
cd ../dl-school-git-messy
git worktree remove ../messy-app-hotfix
```

## Done when

- [ ] `feature/welcome` rebases cleanly onto `main`
- [ ] Conflict resolved without leaving `<<<<<<<` markers
- [ ] You can explain merge vs rebase in one sentence
- [ ] (Stretch) PR opened and/or hotfix via worktree without stashing WIP

## Reset

```bash
rm -rf dl-school-git-messy
git clone -b feature/welcome https://github.com/drublic/dl-school-git-messy.git
```
