# linuxdevel/rtk fork notes

This fork tracks [rtk-ai/rtk](https://github.com/rtk-ai/rtk) `master` and keeps a small set of
fork-only changes on top. Everything else is upstream code, unchanged.

## Fork-only changes

| Area | Change | Why |
|------|--------|-----|
| `.github/workflows/release.yml` | No `RTK_TELEMETRY_URL` / `RTK_TELEMETRY_TOKEN` at build time | The telemetry endpoint is compiled in only when that variable is set. Fork builds have no endpoint, so telemetry cannot send anything even if enabled. |
| `.github/workflows/release.yml` | Dropped the Discord, Homebrew tap and winget publishing jobs | They publish to upstream-owned channels with upstream secrets. |
| `.github/workflows/cd.yml`, `release.yml` | `GITHUB_TOKEN` instead of the upstream GitHub App token | The fork has no `APP_CLIENT_ID` / `APP_PRIVATE_KEY`. |
| `.github/workflows/` | Removed `next-release.yml`, `stale.yml`, `transparency.yml`, `pr-target-check.yml` | Upstream maintainer processes (develop→master release PRs, external transparency pipeline, wrong-base labelling). The fork merges into `master` directly. |
| `install.sh` | `REPO=linuxdevel/rtk` | Installs fork releases. |
| `scripts/test-install.sh` | curl stub serves `linuxdevel/rtk` release URLs | Matches the `install.sh` repoint; otherwise the install e2e tests fail. |
| `src/core/stream.rs` | `// nosemgrep: interpreter-execution` on the signal-exit test | Fork CI diffs semgrep against the old fork master, so it flags this upstream test (`sh -c "kill -TERM $$"`), which upstream CI never sees. Test-only, fixed command. |
| `tests/guard_integration_test.rs` | `git log -5x` test compares against git's own stderr | Hardcoded git 2.51 wording failed on git 2.43. Candidate for upstreaming. |
| `uninstall.sh` | Full removal script (hooks, binary, data, config) | `rtk init -g --uninstall` removes only the agent integration. |
| `.gitignore` | `docs/plans/`, `docs/superpowers/` | Local planning docs. |

## Superseded fork changes (now upstream)

Earlier fork commits that upstream has since covered, and that were dropped in the 1.4.0 sync:

- grep output modes (`-l`, `-L`, `-c`, `-o`, context flags) — upstream passes them through correctly.
- `find` passthrough for `-exec`, `-not` and other unsupported predicates.
- pnpm `--filter`, `test`, `run` — upstream passes unknown subcommands and global flags through.
- prisma `validate` / catch-all — upstream passes unknown subcommands through.
- JSON char-boundary truncation, `ls` device files, `go test -bench` without `-json` (formerly PR #4).
- Telemetry stripping in source — upstream telemetry is now opt-in and needs a compiled-in endpoint.

## Licence

Since 1.x upstream ships two editions. The default build links `rtk-engine` (`engine/`, BUSL-1.1
with an Additional Use Grant for production use). `cargo build --no-default-features` builds the
Apache-2.0-only edition without the engine. See `engine/LICENSE` and the README "Editions and
licence" section.

## Syncing with upstream

```bash
git fetch upstream
git switch -c sync/upstream-<version> upstream/master
# re-apply the fork-only changes above, then record master as merged:
git merge -s ours origin/master
```

`merge -s ours` keeps fork `master` history as an ancestor so the PR fast-forwards, while the tree
is exactly upstream plus the fork-only changes.
