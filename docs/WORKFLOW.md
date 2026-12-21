# How to work on this repo

This page explains the branches, how to pick the next issue, and how one issue goes from idea to merged. The plan and rules come from [project-bible.md](project-bible.md).

## Branches

```
main ────●────────────────●──────────────●──────▶   released versions only (v0.1.0, v0.2.0, ...)
          \              /              /
dev ───────●──●──●──●───●──●──●──●─────●────────▶   finished features meet here
              \    /       \     /
feature/18-likes-post       feature/23-fe-like-button   one short branch per issue
```

| Branch | What it is | Who merges into it |
| --- | --- | --- |
| `main` | What is released. Never commit here directly. | Only a release PR from `dev` |
| `dev` | Default branch. All finished work collects here. | PRs from feature branches |
| `feature/<issue>-<name>` | One issue's work, e.g. `feature/18-likes-post` | You, while you work |
| `chore/backend-setup` | The setup issues #4–#9, all in one branch | Claude (setup only) |

Other prefixes if you need them: `fix/…` for a bug, `docs/…` for docs only.

`dev` is the **default branch** on GitHub. That's why `Closes #18` in a PR closes issue #18 when the PR is merged into `dev`.

## Which issue is next?

- **Issue numbers are the order.** `[01]` comes first, `[67]` last. Each issue lists **Do these first**.
- **Milestones are the features:** M0 Setup → M1 Likes → M2 Guestbook → M3 Admin → M4 Contact → M5 Hosting → M6 Spring Boot.
- **Project board "Portfolio backend"** (repo → Projects tab) shows the same issues as columns: Backlog → Ready → In progress → In review → Done. Sort or group by the **Step** field to see the order.
- Useful issue-list filters (paste into the issue search box):
  - next thing to do: `is:open sort:created-asc`
  - this feature only: `is:open milestone:"M1 · Feature 1: Like counter"`
  - only reading/learning: `is:open label:"type: learn"`
  - only your code (not Claude setup): `is:open label:"owner: you" -label:"type: learn"`
  - quick wins: `is:open label:"size: S"`

## Labels

| Label | Meaning |
| --- | --- |
| `type: learn` | Read/research, no code. Close it with a 2–3 line comment on what you learned. |
| `type: backend` / `database` / `frontend` / `test` / `security` / `devops` / `docs` | Which part of the stack |
| `type: release` | Merge `dev` → `main` and tag |
| `owner: you` | You write it, to learn. Claude only gives hints (bible §2). |
| `owner: claude` | Setup Claude may do for you |
| `size: S / M / L` | <1h / 1–3h / half day+ |
| `priority: high` | Do it first in its milestone |
| `optional` | Skip if short on time |

## One issue, start to finish (cmd)

1. On the board, move the issue to **In progress**. Read its **Concept** and **Learn it here** links *before* coding.
2. Make the branch from an up-to-date `dev`:
   ```
   git switch dev
   git pull
   git switch -c feature/18-likes-post
   ```
3. Work in small steps. Commit often, mentioning the issue:
   ```
   git add backend/portfolio/likes.py
   git commit -m "Add POST /api/likes/<slug> (#18)"
   ```
   Run `pytest` (in `backend/`, venv active) before pushing. Check `git status` shows no `.env`, `.venv` or `.sqlite`.
4. Push and open a PR **into `dev`**:
   ```
   git push -u origin feature/18-likes-post
   gh pr create --base dev --fill
   ```
   Write `Closes #18` in the PR description. Move the issue to **In review**.
5. Read your own diff on GitHub (the "Files changed" tab), like a reviewer would. Then **Squash and merge**, and delete the branch.
6. Clean up locally:
   ```
   git switch dev
   git pull
   git branch -d feature/18-likes-post
   ```

## Releases

The last issue of each milestone is a release (`type: release`):

1. All other issues in the milestone are closed and `pytest` is green.
2. PR from `dev` into `main`, title `Release v0.2.0: like counter`. Merge with a **merge commit** (not squash), so `main` and `dev` share history.
3. Tag it:
   ```
   git switch main
   git pull
   git tag v0.2.0
   git push origin v0.2.0
   git switch dev
   ```

| Milestone | Version |
| --- | --- |
| M0 Setup | v0.1.0 |
| M1 Likes | v0.2.0 |
| M2 Guestbook | v0.3.0 |
| M3 Admin | v0.4.0 |
| M4 Contact | v1.0.0 |

## When you're stuck

Open the issue's **Learn it here** links first. Then ask Claude for a hint and say which issue you're on ("I'm on #18, my test gets 500, here's the error"). Claude gives one hint and one doc link; say "show me the solution" only if you really want it.

## Words used here

- **Branch:** a separate line of commits, so unfinished work doesn't break `dev`.
- **Pull request (PR):** a page on GitHub showing a branch's changes before they're merged.
- **Merge / squash:** joining a branch into another. *Squash* turns all its commits into one tidy commit.
- **Tag:** a permanent name for one commit, e.g. `v0.2.0`.
- **Default branch:** the branch GitHub shows first and targets with new PRs (here: `dev`).
