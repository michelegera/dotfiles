# AGENTS.md

## Repository overview

This is a personal macOS 13+ dotfiles repository, primarily Bash and Fish with static tool configuration. There is no application build, dependency manifest, or deploy artifact.

- `src/setup.sh` is the full bootstrap entry point. It supports both remote bootstrapping and direct local execution.
- `src/utils.sh` contains shared Bash helpers for output, prompts, command execution, directories, and symlinks. Sourcing it enables `set -euo pipefail`.
- `src/os/` contains machine-mutating orchestration: directory and symlink creation, local config scaffolding, installers, macOS preferences, default applications, updates, and restart.
- `src/git/`, `src/prefs/`, and `src/shell/` contain the configurations deployed into `$HOME`.
- `src/shell/config/` becomes `~/.config`; `src/shell/scripts/` becomes `~/.scripts`; `src/shell/ssh/` becomes `~/.ssh`.
- `tests/` contains standalone validation scripts, not a unit-test framework. `utils/` is a vendored standalone terminal-color helper.

The live configuration normally symlinks back into this working tree. Editing tracked files can therefore change the current machine immediately, and applications can write runtime changes back into the repository. Inspect existing diffs carefully and do not revert user changes.

## Validation commands

Run the CI-equivalent checks from the repository root:

```sh
./tests/shellcheck.sh
./tests/bash_syntax.sh
./tests/fish_syntax.sh
./tests/symlink_targets.sh
```

These are four independent GitHub Actions jobs on Ubuntu. They perform static validation only; CI does not execute the macOS installers, preferences, symlink creation, or full setup. ShellCheck and Fish must be installed locally for their respective checks.

Additional local checks:

```sh
./tests/fish_format.sh
./tests/brew_drift.sh
```

- `fish_format.sh` uses `fish_indent --check`. It is deliberately not in CI because formatting varies between Fish releases. The two vendored Fisher files are excluded.
- `brew_drift.sh` is macOS-only and requires Homebrew and `jq`; it uses `mas` when available. Installed-but-undeclared packages cause failure, while declared-but-missing packages are warnings. Put intentionally machine-local formula leaves, cask tokens, taps, or App Store IDs in `tests/brew_local_allowlist`.

There is no aggregate test runner. Run the relevant checks individually, then all four CI checks before finishing substantial changes.

### Test discovery constraints

- Bash syntax and Fish syntax use `git ls-files`, so only tracked files are checked. ShellCheck instead walks `src/` and `tests/`, including untracked scripts there.
- Extensionless Bash scripts under `src/shell/scripts/` must also be listed explicitly in `tests/bash_syntax.sh`; adding the file alone does not add it to that check. ShellCheck discovers this directory automatically.
- `tests/symlink_targets.sh` parses the double-quoted entries in `FILES_TO_SYMLINK` and `PATHS_TO_SYMLINK` at runtime. Preserve that array format when editing `src/os/create_symbolic_links.sh`. The test verifies repository source paths, not the state of `$HOME`.
- The Homebrew drift checker recognizes line-initial, quoted `brew_install`, `brew_tap`, and `mas_install` declarations, including backslash continuations. It misses forms such as `if brew_install ...` and `x && brew_install ...`. Keep declarations in the established standalone form.
- Fish-generated and vendored files are generally ignored and therefore absent from tracked-file checks. Do not add generated plugin output merely to make it visible to tests.

## Full setup is not a test command

The local entry point is:

```sh
./src/setup.sh
```

`-y` and `--yes` skip selected confirmations, the final Git update prompt, and the restart prompt. They do **not** make setup non-mutating or dry-run: sudo, installation, symlink replacement, shell changes, and preference writes still happen.

Only run setup when intentionally provisioning the current Mac. It requires macOS 13 or later, requests sudo, and some preference changes require Full Disk Access. It can install Xcode and Homebrew, run a full `brew upgrade`, install applications, change the login shell, overwrite existing symlink targets, write persistent macOS preferences, terminate applications, and offer to restart. Xcode/App Store steps can be interactive or block. Individual scripts under `src/os/` are also real machine changes, not dry-run commands.

The setup sequence in `src/setup.sh` is:

1. Create directories.
2. Create symbolic links.
3. Create missing local config files.
4. Run installers.
5. Apply macOS preferences.
6. Apply default-application mappings with `duti`.
7. Optionally initialize/update Git content.
8. Optionally restart.

Do not run this sequence just to verify a code change; use the static checks above.

## Making changes

### Bash and shared helpers

- Follow the existing Bash style rather than treating the scripts as POSIX `sh`: they use arrays, `[[ ... ]]`, `BASH_SOURCE`, and process substitution.
- Most OS scripts first `cd` to their own directory and source `../utils.sh`; scripts one level deeper in `installs/` or `preferences/` source `../../utils.sh`. Installer scripts also source `src/os/installs/utils.sh`.
- `execute` in `src/utils.sh` runs a command string through `eval` in the background, captures stderr, and displays a spinner/result. Expected failures need explicit guards such as `|| exitCode=$?` so strict mode does not abort before errors are reported. Paths interpolated into these command strings need the existing `%q` escaping treatment.
- `print_result` returns the status it is given. Installer and preference orchestrators intentionally use `set +e` for independent operations and print a failure summary. Their final `exit 0` is deliberate so later bootstrap stages still run; do not change it without intentionally changing bootstrap semantics.
- Xcode and Homebrew are fatal installer prerequisites. Other install categories run as separate processes, so each must establish its own Homebrew `PATH` through the shared install utilities rather than relying on environment changes from `homebrew.sh`.
- Add new installer or preference category scripts to the explicit lists in their respective `main.sh`, keep them executable, and preserve the established failure reporting. Custom installer steps must set `install_failed` on failure; the standard package helpers already do this.

Declare packages with the shared helpers:

```sh
brew_install "Readable Name" "formula-or-cask" "optional arguments" "optional/tap"
mas_install "Readable Name" "numeric-app-id"
```

Use `--cask` in the third `brew_install` argument for casks and the fourth argument for a required tap. Keep Homebrew prefix handling portable across `/opt/homebrew` and `/usr/local`.

Preference scripts generally wrap `defaults write` in `execute` with a human-readable description. They may restart affected services with best-effort `killall ... || true`; direct plist edits can also require restarting `cfprefsd`.

### Symlinked configuration

`src/os/create_symbolic_links.sh` has two deployment forms:

- `FILES_TO_SYMLINK` maps `src/<path>` to `$HOME/.<basename>`.
- `PATHS_TO_SYMLINK` uses `src-relative-path:home-relative-path` for nonstandard destinations and creates the target parent directory first.

Add new deployed files or directories to the appropriate array and run `tests/symlink_targets.sh`. The symlink helper leaves real target directories untouched and is not a general recursive merge mechanism. Registration is explicit rather than automatic: for example, `src/shell/claude/` and `src/shell/gemini/` are currently tracked but are not in the symlink list.

Ignore files are allowlists in several live-config directories:

- `src/shell/config/.gitignore` ignores every direct child except explicitly listed tool directories and `starship.toml`. A new tool directory must be unignored there or its files will remain untracked.
- `src/shell/config/fish/.gitignore` ignores generated Fish functions, completions, plugin `conf.d` files, themes, and `fish_variables`. Custom functions/completions need explicit unignore rules. Fisher plugins are declared in `fish_plugins`; do not treat generated plugin files as source.
- `src/shell/ssh/`, `src/shell/bundle/`, `src/shell/claude/`, and selected tool directories also ignore runtime content by default. Check the nearest `.gitignore` before assuming a new file will be tracked.

Machine-specific overrides live outside the repository:

- `~/.fishconfig.local` is sourced at the end of the Fish config.
- `~/.gitconfig.local` is included at the end of Git config; keep that include last so overrides win, and keep credentials/signing identity out of tracked Git config.
- `~/.sshconfig.local` is included by SSH config.

`src/os/create_local_config_files.sh` creates these files only when absent. Fish secret configuration uses 1Password `op://` references in `secrets.yaml`; do not replace references with resolved secret values or commit runtime secret caches.

### Tool-specific coupling

- Preserve `src/shell/config/fish/completions/oc.fish`: it overrides Fish's OpenConnect completion, which would otherwise source OpenCode help text as Fish code, and delegates to `opencode --completions fish` instead.
- The Ink Meridian palette is duplicated across Fish/FZF settings and tool-specific eza, lazygit, Ghostty, bat, OpenCode, and tuicr formats; there is no single local palette source. Coordinate theme changes across the relevant files. After changing bat themes, run `bat cache --build`.
- Worktrunk and OpenCode both use repository-local `.worktrees`; the root `.gitignore` already excludes that path.
- `src/shell/scripts/ai-commit-msg` actually creates a commit. With a path it stages and commits only that path; without one it commits the existing staged diff. LazyGit invokes the path-specific form.
- `src/shell/scripts/no_automount` is privileged and modifies `/etc/fstab`; it is not a read-only disk inspection helper.

### Update and GPG safety invariants

Preserve the safeguards in `src/setup.sh` and `src/os/update_content.sh`:

- Never delete an existing dotfiles directory during bootstrap. Unrelated directories are moved to timestamped backups.
- Only `main` is automatically reset; other branches and detached HEAD states are left alone.
- Dirty tracked and untracked changes are stashed with `-u` before hard resets. Do not replace preservation with an unconditional reset/clean.
- Repository-origin comparison accepts HTTPS and SSH forms and supports worktrees where `.git` is a file.

`~/.gnupg` is intentionally a real directory, not a symlink into the repository. Only tracked `gpg.conf` is linked there. `gpg-agent.conf` is a template containing `%%BREW_PREFIX%%`; `src/os/installs/gpg.sh` renders a machine-specific real file with an absolute `pinentry-mac` path. Private keys and runtime GPG state must remain outside Git, and the migration/symlink protections in these scripts must not be removed.

## Formatting and naming

- `.editorconfig` requires UTF-8, spaces, final newlines, and trimmed trailing whitespace. Markdown preserves trailing whitespace.
- Use four spaces in `*.sh` and two spaces elsewhere unless the existing file format dictates otherwise.
- Match the surrounding section dividers, blank lines, function naming, and variable naming. Keep the existing human-readable status messages when using shared helpers.
- Recent history and `src/shell/scripts/ai-commit-msg` use Conventional Commits subjects (`type(scope): imperative summary`).
