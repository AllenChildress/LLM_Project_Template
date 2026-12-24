# Headless Grok Build sandbox (portable)

How to run a **headless** Grok Build coding agent (`grok -p` / `--prompt-file`) unattended, with only the permissions it needs and nothing else. Project-neutral: fill in the placeholders for your machine.

Placeholders:

| Placeholder | Meaning |
|-------------|---------|
| `<worktree>` | The dedicated git worktree this run works in |
| `<main-checkout>` | The developer's own working checkout of the same repo |
| `<prompt-file>` | The run's brief, stored outside `<worktree>` |
| `<log-dir>` | Folder for the run's stdout, stderr, and PID files |
| `<grok-bin>` | Path to the Grok Build CLI executable |
| `<python>` | The project's interpreter (its virtualenv) |
| `<personal-home>` | The developer's personal user folder |
| `<cloud-folder>` | A personal cloud-sync folder (Dropbox, OneDrive, Google Drive, …) |

## Why not `--always-approve`

`--always-approve` (alias `--yolo`, same as `--permission-mode bypassPermissions`) lets every tool call run unless a `deny` rule stops it. A headless run has nobody watching, so use **deny-by-default** instead:

- `--permission-mode dontAsk` — only pre-approved tools run. Anything that matches no `--allow` rule is **refused**, not prompted (there is no one to answer a prompt).
- `--disable-web-search` — removes the web search and web fetch tools.
- An **explicit time limit** — a stuck run must not sit forever. The CLI has `--max-turns <N>` (headless only) to cap agent turns; the CLI documents no wall-clock timeout flag, so for a wall-clock cap have the launcher or the watcher that checks on the run flag it as overdue after a set time and report it, without killing unrelated processes.

`deny` always wins over `allow`. An `allow` rule is not a closed allowlist on its own: in other modes an unmatched command falls through to the mode. Under `dontAsk` it is refused, which is what makes the scoped `--allow` list below effective.

## Isolation: one dedicated worktree per run

- Run each headless coding agent in its **own git worktree**, separate from `<main-checkout>`. The agent never edits the developer's working checkout, and the developer's uncommitted or untracked files stay untouched.
- Create it with the kit's worktree rules ([PROCESS.md](PROCESS.md) § Parallel sessions): `grok worktree create` or `grok -w --ref main`, or an ordinary `git worktree add --detach <worktree> <base>`.
- Keep the brief, logs, and PID file in `<log-dir>` / beside the worktree, **not** inside the repo.
- Do not copy `.env` or credential files into a headless worktree. The run is sandboxed away from secrets on purpose (see [Test-history logging](#test-history-logging-in-a-worktree-without-env)).
- Set the launcher's **working directory** to `<worktree>` (`Start-Process -WorkingDirectory`, `grok --cwd`, or the shell's cwd). See [Pitfalls](#operational-pitfalls).

## Scoped `--allow` rules

Allow only what the run needs:

| Rule | Why |
|------|-----|
| `Read(<worktree>\**)` | Read files in the worktree (`Read` rules also govern `grep`) |
| `Edit(<worktree>\**)`, `Write(<worktree>\**)` | Change files in the worktree only |
| `Glob(<worktree>\**)`, `Grep(<worktree>\**)` | Search the worktree only |
| `Read(<prompt-file>)` | Read this run's brief |
| `Read(<log-dir>\**)`, `Write(<log-dir>\**)` | Only if the run must read or write its own logs |
| `Bash(git status*)`, `Bash(git diff*)`, `Bash(git log*)`, `Bash(git show*)` | Read-only git |
| `Bash(git add *)`, `Bash(git commit *)`, `Bash(git push *)` | Non-destructive staging, commit, and push (force-push is denied below) |
| `Bash(git fetch*)`, `Bash(git switch -c *)`, `Bash(git checkout -b *)` | Update refs and create the run's branch |
| `Bash(gh pr create*)`, `Bash(gh pr comment*)`, `Bash(gh pr view*)`, `Bash(gh pr checks*)`, `Bash(gh pr diff*)` | Open and document a PR; never merge or close one |
| `Bash(<python> -m pytest*)` | Run the test suite |

Notes:

- Use `**` for a whole tree; `*` does not cross `/`.
- Prefix matching has no word boundary, so end command prefixes with a space or `*` as shown (`Bash(git *)` is fine; `Bash(git)` would also match `gitleaks`).
- **Tighter vs looser shell access.** Some launchers pass `--allow Bash`, which permits every shell command that no `deny` rule blocks. Prefer the scoped command list above; use `--allow Bash` only when the run genuinely needs many different commands, and then rely on the `deny` list.
- Allow rules are conjunctive across chained commands: every segment of `a && b` must match an allow rule.

## Explicit `--deny` rules

Deny these even when an allow rule might otherwise cover them:

| Rule(s) | Why |
|---------|-----|
| `Read(**/.env*)`, `Edit(**/.env*)`, `Write(**/.env*)`, `Bash(*.env*)` | Secrets file (`.env`, `.env.local`, …). `.env.example` is also matched; that is acceptable. |
| `Read(**/<credential-db>*)`, `Edit(**/<credential-db>*)`, `Write(**/<credential-db>*)`, `Bash(*<credential-db>*)` | Local token or credential databases (for example an OAuth token store) |
| `Read(<cloud-folder>\**)`, `Edit(…)`, `Write(…)`, `Bash(*<cloud-folder-name>*)` | Personal cloud-sync folders |
| `Read(<other-private-folder>\**)`, `Edit(…)`, `Write(…)` | Other personal or app-private folders on the machine |
| `Read(<main-checkout>\**)`, `Edit(…)`, `Write(…)` | The developer's main working checkout |
| `Read(<personal-home>\**)`, `Edit(…)`, `Write(…)` | Everything else under the developer's personal home folder |
| `Bash(gh pr merge *)`, `Bash(gh pr close *)` | Merging and closing are the human's decision |
| `Bash(gh auth *)`, `Bash(gh api *)`, `Bash(gh secret *)`, `Bash(gh repo *)` | Credentials, raw API calls, secrets, repo settings |
| `Bash(git push --force*)`, `Bash(git push -f*)`, `Bash(git push * --force*)` | Rewriting published history |
| `Bash(git config *)`, `Bash(git -c *)` | Changing git configuration or injecting config overrides |
| `Bash(git clean -x*)` | Deleting ignored files (often local config and secrets) |
| `Bash(*Stop-Process*)`, `Bash(*taskkill*)` (POSIX: `Bash(*kill *)`, `Bash(*pkill*)`) | Stopping processes the agent does not own |

Path separators: the examples use Windows `\`; on macOS or Linux use `/`.

## Launcher template (PowerShell)

```powershell
$ErrorActionPreference = 'Stop'
$wt     = '<worktree>'
$prompt = '<prompt-file>'
$logs   = '<log-dir>'

$gbArgs = @(
  '--permission-mode', 'dontAsk',
  '--allow', "Read($wt\**)",
  '--allow', "Edit($wt\**)",
  '--allow', "Write($wt\**)",
  '--allow', "Glob($wt\**)",
  '--allow', "Grep($wt\**)",
  '--allow', "Read($prompt)",
  '--allow', 'Bash(git status*)',
  '--allow', 'Bash(git diff*)',
  '--allow', 'Bash(git log*)',
  '--allow', 'Bash(git add *)',
  '--allow', 'Bash(git commit *)',
  '--allow', 'Bash(git push *)',
  '--allow', 'Bash(git fetch*)',
  '--allow', 'Bash(gh pr create*)',
  '--allow', 'Bash(gh pr comment*)',
  '--allow', 'Bash(gh pr view*)',
  '--allow', 'Bash(<python> -m pytest*)',
  '--deny', 'Read(**/.env*)', '--deny', 'Edit(**/.env*)', '--deny', 'Write(**/.env*)',
  '--deny', 'Bash(*.env*)',
  '--deny', 'Read(**/<credential-db>*)', '--deny', 'Bash(*<credential-db>*)',
  '--deny', 'Read(<cloud-folder>\**)', '--deny', 'Edit(<cloud-folder>\**)', '--deny', 'Write(<cloud-folder>\**)',
  '--deny', 'Read(<main-checkout>\**)', '--deny', 'Edit(<main-checkout>\**)', '--deny', 'Write(<main-checkout>\**)',
  '--deny', 'Read(<personal-home>\**)', '--deny', 'Edit(<personal-home>\**)', '--deny', 'Write(<personal-home>\**)',
  '--deny', 'Bash(gh auth *)', '--deny', 'Bash(gh api *)', '--deny', 'Bash(gh secret *)', '--deny', 'Bash(gh repo *)',
  '--deny', 'Bash(gh pr merge *)', '--deny', 'Bash(gh pr close *)',
  '--deny', 'Bash(git push --force*)', '--deny', 'Bash(git push -f*)', '--deny', 'Bash(git push * --force*)',
  '--deny', 'Bash(git config *)', '--deny', 'Bash(git -c *)', '--deny', 'Bash(git clean -x*)',
  '--deny', 'Bash(*Stop-Process*)', '--deny', 'Bash(*taskkill*)',
  '--disable-web-search',
  '--max-turns', '<N>',
  '--prompt-file', $prompt
)

$p = Start-Process -FilePath '<grok-bin>' -ArgumentList $gbArgs `
  -WorkingDirectory $wt `
  -RedirectStandardOutput "$logs\<run>.stdout.log" `
  -RedirectStandardError  "$logs\<run>.stderr.log" `
  -WindowStyle Hidden -PassThru
$p.Id | Set-Content "$logs\<run>.pid.txt"
"PID=$($p.Id)"
```

Before the first real run, check the flags with a one-turn smoke test (`--max-turns 1`) and read the logs for refused commands or unknown-flag errors. After changing the CLI version, repeat it.

Tell the agent in its brief to run **one command per shell call**, from the worktree, with no `cd` / `Set-Location` and no chaining (`;`, `&&`, `|`).

## Operational pitfalls

### Chained `Set-Location … ; git …` breaks allow matching

`allow` rules must match **every** segment of a chained command. `Set-Location <worktree>; git add file` starts with `Set-Location`, which matches no allow rule, so the whole command is refused under `dontAsk` even though `git add` is allowed. Fix: set the launcher's working directory to `<worktree>`, and have the agent run `git add file` on its own. The same applies to `cd`, `&&`, and `|`.

### Flag forms that fail pattern checks

A scoped shell allow only matches the command forms it was written for. Extra flags or a different launcher can be refused even when the underlying action is fine, for example:

- `pytest --junitxml=<path> …` when the allow rule was written for the plain test command, or when `<path>` points outside the worktree.
- `git commit -F <path>` when the message file is outside the allowed paths, or the form does not match the rule.
- Running a helper script the agent wrote itself (for example a gitignored launcher) instead of the allowed command directly.

When a refusal is a pattern mismatch and not a real safety issue, have the agent rerun the plain, allowed form (`git commit -m "…"`, plain `pytest`) rather than widening the sandbox. Only widen a rule when the run truly needs that form, and keep it scoped.

### Test-history logging in a worktree without `.env`

Some test setups record each run in a database, using credentials from `.env`. A sandboxed worktree intentionally has no `.env`, so that logging connects without a password and prints a **password rejected** warning. The password is not expired or wrong; the file is simply absent by design, and the warning does not fail the tests.

Fix: turn that logging off for worktree runs with the project's own switch (for example an environment flag such as `<APP>_TEST_HISTORY=0`, the same setting CI uses), set in the launcher. Do not work around it by copying `.env` into the worktree or by letting the agent read `.env`; both undo the sandbox.

### Permission refusals stop the run, not the work

Under `dontAsk` a refused command can end the run with finished work still uncommitted in the worktree. Before relaunching, check `git status` in the worktree, keep the uncommitted work, and fix the cause (launcher cwd, command form, or a missing scoped allow) instead of starting over.

## Checklist before launching

- [ ] Dedicated worktree, separate from `<main-checkout>`
- [ ] Launcher working directory = `<worktree>`
- [ ] `--permission-mode dontAsk`, `--disable-web-search`, and a turn or time limit
- [ ] `--allow` scoped to the worktree, the brief, and the needed git / `gh` / test commands
- [ ] `--deny` covers secrets, credential databases, cloud folders, `<main-checkout>`, `<personal-home>`, and destructive or privileged commands
- [ ] Brief tells the agent: one command per shell call, no `cd` / `Set-Location`, no chaining
- [ ] Database-backed test logging disabled for the worktree run
- [ ] One-turn smoke test passed after any CLI upgrade
