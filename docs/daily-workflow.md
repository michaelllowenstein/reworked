# Collections daily workflow

Use the same project profile from Bash, zsh, or tk. The command checks the selected checkout and runs its validator. A close writes a private JSON checkpoint or carryover note. The notes contain Git identity and check outcomes, without copying diffs or command output into the record.

## Set up a project

Save a profile such as `~/.config/collections/project.json` and replace the example values. The validator is a trusted command and argument list. Its working directory is the project root. The optional upstream is the short name of the branch's expected tracking ref. Remove the upstream field if the checkout has no tracking branch.

```json
{
  "repo_root": "~/develop/project",
  "upstream": "origin/main",
  "validator": ["make", "check"],
  "notes_dir": "~/.local/state/collections/project",
  "logbook_project": "project",
  "envguard": true,
  "clc_doctor": false
}
```

Use `["bash", "tests/smoke.sh"]` for Reworkio, `["make", "check"]` for cl-commons, `["npm", "test"]` for DevFlow after building its dependencies, or `["bash", "tests/run.sh"]` for tk. For other projects, use their documented validator. Install or put the reviewed `envguard`, `logbook` and optional `clc` commands on PATH. Map the project once with `logbook map /absolute/project/root project`. Omit the Logbook key or set `envguard` to false if intentionally skipping those commands. The close note records skips.

## Daily use

Run from any working directory with Python 3.8+:

```bash
daily="$HOME/develop/reworked/examples/collections-day"
profile="$HOME/.config/collections/project.json"
python3 "$daily" start "$profile"
python3 "$daily" close "$profile" --next "Run the restore rehearsal"
```

The script does not fetch or change branches. Review Git status and handle fetch, update, commit and push explicitly. Exit 0 means the checks passed at open, or a clean checkpoint was recorded at close. Exit 1 at close means carryover was recorded, including a dirty worktree. Exit 2 indicates a setup or I/O error. A known validator failure still produces carryover. Start reports the current branch and working-tree state. The checks run trusted project code and may produce build output.

On backup days use the cl-commons preview, backup and verify commands separately. Pass the verified identifier as `--backup-id ID` when closing. Enable `clc_doctor` only on workstations with that CLI installed. DevFlow's current inspection demo can use the same root through `WORKSPACE_ROOT` from its own checkout. Keep MCP evidence collection optional until the JSON interface is available.

## Run through tk

Use your trusted tk library. Register the two actions with absolute paths:

```bash
printf -v start_command 'python3 %q start' "$daily"
printf -v close_command 'python3 %q close' "$daily"
tk alias add collections-start "$start_command"
tk alias add collections-close "$close_command"
tk doctor
tk run collections-start "$profile"
tk run collections-close "$profile" --next "Run the restore rehearsal"
```

For a rehearsal, use a disposable checkout and notes directory. Close once with a clean passing checkout and once with an untracked file. The second close should create a carryover note and return 1. Keep backup writes, sync apply, publishing and sending outside the tk wrappers.
