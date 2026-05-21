# AnaSeahawk Zeus Update Path Bootstrap

## Summary

AnaSeahawk now has forks for the first update-path surface:

- `AnaSeahawk/primary`, forked from `LiGoldragon/primary`
- `AnaSeahawk/CriomOS-home`, forked from `LiGoldragon/CriomOS-home`
- `AnaSeahawk/CriomOS`, forked from `LiGoldragon/CriomOS`
- `AnaSeahawk/goldragon`, forked from `LiGoldragon/goldragon`

Each fork has an `ana-zeus-system-update` branch. The branch is the seed for the per-user, per-node update path described by psyche: `bird` on `Zeus` gets root authority only for updating its own system.

## Intent Captured

Two deploy intent records landed in `intent/deploy.nota`:

- root privilege for `bird` on `Zeus` is scoped to system update only, not general administration;
- AnaSeahawk's local update path should run from her own fork and branch while tracking LiGoldragon production `main`.

One workspace intent correction landed in `intent/workspace.nota`:

- `AnaSeahawk` is the canonical spelling; `NSEHawk` / `NSC hub` are STT errors in this context.

These records are pushed to `AnaSeahawk/primary` on branch `ana-zeus-system-update`, commit `4b1736dbe5f0` (`record AnaSeahawk update-path intent`). LiGoldragon `main` was not moved.

## Local Layout

Fork clones exist under the bird-owned ghq override root:

- `/home/bird/Git/github.com/AnaSeahawk/primary`
- `/home/bird/Git/github.com/AnaSeahawk/CriomOS-home`
- `/home/bird/Git/github.com/AnaSeahawk/CriomOS`
- `/home/bird/Git/github.com/AnaSeahawk/goldragon`

Each clone is colocated with `jj`, tracks `origin` as the AnaSeahawk fork, and has `upstream` pointing back to the LiGoldragon source repo.

Worktrees for branch work exist at:

- `/home/bird/wt/github.com/AnaSeahawk/primary/ana-zeus-system-update`
- `/home/bird/wt/github.com/AnaSeahawk/CriomOS-home/ana-zeus-system-update`
- `/home/bird/wt/github.com/AnaSeahawk/CriomOS/ana-zeus-system-update`
- `/home/bird/wt/github.com/AnaSeahawk/goldragon/ana-zeus-system-update`

The `primary` worktree is on an empty working commit above the intent commit so future edits do not accidentally amend the intent record commit.

## Remote Branches

Verified GitHub branch heads:

- `AnaSeahawk/primary@ana-zeus-system-update` -> `4b1736dbe5f0`
- `AnaSeahawk/CriomOS-home@ana-zeus-system-update` -> `d09eac39209a`
- `AnaSeahawk/CriomOS@ana-zeus-system-update` -> `6b6427f32ca6`
- `AnaSeahawk/goldragon@ana-zeus-system-update` -> `bfb2716e09ea`

The three system-data branches currently match their fork `main` heads; only `primary` has a bootstrap commit.

## Blockers And Risks

`/git` is not writable by `bird`: `/git` is owned by `li:root`, and `/git/github.com` is owned by `li:users`. `ghq` therefore could not clone into the canonical `/git/github.com/AnaSeahawk/...` layout. I did not use sudo or alter filesystem ownership.

`gh auth setup-git` could not persist a credential helper because `/home/bird/.config/git/config` is on a read-only filesystem. Pushes worked by passing an ephemeral git credential helper that calls `gh auth git-credential`. That is fine for this bootstrap, but the real operator path should make credential access durable and explicit.

No root/sudo privilege was granted and no OS update path was executed. The prompt set the desired authorization boundary; implementing it still needs a concrete CriomOS/CriomOS-home design so "root for update only" is enforced by mechanism rather than by convention.

## Next Move

Read the production `CriomOS` and `CriomOS-home` repo instructions from the AnaSeahawk worktrees, then design the smallest mechanism that lets `bird` request local home/system activation on `Zeus` without granting broad root. The likely shape is not ad hoc sudo; it should be a typed update request path through the existing lojix/CriomOS machinery, with policy restricting target user and target node.
