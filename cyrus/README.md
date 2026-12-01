# Cyrus's T3 Code

Official T3 Code (pingdotgg/t3code) plus a few patches, released from this fork.

- **Install** (Windows PowerShell): `irm https://raw.githubusercontent.com/DynamicRex/t3code/flow/cyrus/install.ps1 | iex`
- **Install** (Linux): `curl -fsSL https://raw.githubusercontent.com/DynamicRex/t3code/flow/cyrus/install.sh | bash`
- **Update** a machine to the newest release: `t3 update`
- **Release**: Actions → Cyrus release → Run workflow on `flow`.

`t3-settings.json` and `claude.json` are the settings every install applies. Change them here, then rerun the installer.

## Patches

`git log upstream/main..flow` lists them: the focus band (`apps/web/src/flow/`), plugin `commands/*.md` as skills (`ClaudeSkills.ts`), `t3 update` reading this fork's releases (`cliRelease.ts`), and this folder plus `.github/workflows/cyrus-release.yml`.

## Sync with official T3

1. `git fetch https://github.com/pingdotgg/t3code.git main:refs/remotes/upstream/main`
2. In a worktree off `flow`: `git rebase upstream/main`, or onto a nightly's commit (its release title names it). Drop a patch that official T3 now covers.
3. If no patch had a conflict, skip to step 5. The release run builds and checks Windows and Linux.
4. If a patch had a conflict, check it locally:
   - `pnpm install` (about 10 minutes). Use the pnpm version in `package.json` → `packageManager`. Node 25 and later have no corepack, so install it once: `npm install -g pnpm@<version> --allow-scripts=pnpm`.
   - The patch's tests, for example in `apps/server`: `pnpm exec vp test run src/provider/Drivers/ClaudeSkills.test.ts`. On Windows, 3 of these tests always fail: 2 need symlinks, 1 needs case-sensitive folder names.
   - The web typecheck, in `apps/web`: `pnpm exec effect-tsgo tsrs --noEmit`.
   - The build: `pnpm exec vp run --filter t3 build`.
5. Back up `flow` (`git push origin origin/flow:refs/heads/flow-<date>-pre-sync`), then force-push the worktree branch to `flow`.
6. Disable any new official workflow: `gh workflow list` → `gh workflow disable <name>`. Only Cyrus release runs here.
7. Release, then `t3 update`, then check the focus band in the app.
