# Starship `git_status` timeout drops status without a warning

Supports the report
"Starship 1.28.0 to 1.28.1: in-process `git_status` drops status without a warning past `command_timeout`, so a changed tree looks clean"
(`starship-git-status-drops-status-without-warning-past-command-timeout`).

## Symptom

On a changed Git worktree, when Starship's default in-process `git_status`
scan runs past `command_timeout`, Starship prints no status symbols and no
warning. The prompt looks clean even though the worktree has modified and
deleted files. With `[git_status] use_git_executable = true`, Starship still
omits the status at timeout but prints two `[WARN]` lines about the timeout.

The report also records the same failure on Starship 1.28.1.

## Reproduction

`.github/workflows/reproduce.yml` runs on a GitHub-hosted Linux runner and:

- downloads Starship 1.28.0 (`starship-x86_64-unknown-linux-gnu.tar.gz`)
  from the `v1.28.0` release and verifies its pinned SHA-256 checksum;
- creates a repository with 40,000 tracked files in 200 folders, modifies
  `d200/f199` and deletes `d200/f200`;
- shows the expected status symbols at `command_timeout = 5000` (passes);
- runs `starship module git_status` at `command_timeout = 1` and asserts that
  the dropped status prints a timeout warning (fails on Starship 1.28.0).

When the bug is present, the run is red on the asserting step:
the small-timeout run prints an empty status and no timeout warning.
A fixed Starship that warns when it drops the status makes that step pass.
