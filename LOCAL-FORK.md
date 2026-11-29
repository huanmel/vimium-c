# Local fork: how to merge upstream changes

This fork (`origin` = `huanmel/vimium-c`) is used as a local, unpacked Chrome extension.
It carries a small patch on top of upstream (`gdh1995/vimium-c`).

## Branches

| Branch | Purpose |
|---|---|
| `master` | Clean mirror of upstream `master`. Never commit local changes here. |
| `local-paste-fix` | `master` + local patches. This is the branch that is built and loaded in Chrome. |

## Local patches

| Commit subject | File | Why |
|---|---|---|
| `bg: do not gate Chrome MV3 paste on permissions.query("clipboard-read")` | `background/frame_commands.ts` | On Chrome 158 the query hangs in the service worker, so paste showed "It's not allowed to read clipboard". The paste now goes straight to the offscreen document. |

List the current patches at any time:

```bash
git log --oneline master..local-paste-fix
```

## One-time setup

```bash
git remote add upstream https://github.com/gdh1995/vimium-c.git
git remote -v   # origin = your fork, upstream = gdh1995
```

## Merging upstream changes

1. Commit or stash anything uncommitted (`git status` should be clean).
2. Update `master` from upstream:
   ```bash
   git fetch upstream
   git checkout master
   git merge --ff-only upstream/master   # must fast-forward; if not, master has local commits - fix that first
   git push origin master
   ```
3. Re-apply the local patches on top of the new `master`:
   ```bash
   git checkout local-paste-fix
   git rebase master
   git push --force-with-lease origin local-paste-fix
   ```
   (Use `git merge master` instead of `rebase` if you prefer not to rewrite history; then no force push is needed.)
4. Rebuild and reload:
   ```bash
   npm install            # only if package.json changed
   node scripts/tsc
   ```
   Then press "Reload" for the extension at `chrome://extensions`.
5. Test paste (for example a command using `openUrl` with `copied`).

## Resolving conflicts

- Conflicts are most likely in `background/frame_commands.ts`, in the `set_runOnTee_` function.
- If upstream has fixed the paste problem itself, drop the local patch:
  ```bash
  git rebase --skip      # while the conflicting commit is being applied
  ```
- To abort and go back to the state before the rebase: `git rebase --abort`.

## Adding a new local change

```bash
git checkout local-paste-fix
# edit, then
node scripts/tsc
git commit -am "short description"
```

Then add a row to the "Local patches" table above.

## Notes

- Compiled `.js` files are gitignored, so run `node scripts/tsc` after every edit or merge.
- The unpacked extension never auto-updates. Merging upstream is the only way to get new versions.
- Keep the Web Store copy of Vimium C disabled while the unpacked one is loaded.
- Keep the unpacked folder in the same location so Chrome keeps its settings.
