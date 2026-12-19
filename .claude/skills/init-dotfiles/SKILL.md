---
name: init-dotfiles
description: Bootstrap, set up, debug, or audit the rayjzeng/dotfiles repository on personal laptops, work laptops, and remote servers while preserving machine-specific configuration.
---

# Init Dotfiles

Use this skill to coordinate repository setup and debugging. Keep detailed
procedures in the focused skills it delegates to, and read only the selected
environment reference for machine-specific choices.

## Select the Environment

Detect the platform with `uname -s` and inspect `/etc/os-release` on Linux.
Determine which environment the user is configuring:

- **Personal laptop**: read [references/personal-laptop.md](references/personal-laptop.md).
- **Work laptop**: read [references/work-laptop.md](references/work-laptop.md).
- **Work remote server** (development server or similar): read
  [references/work-remote.md](references/work-remote.md).

Read only the selected environment reference. Ask which environment applies
when it is not explicit or reliably known. Do not infer that a machine is a
laptop merely because a WezTerm executable is visible.

## Bootstrap and Setup

1. If the repository is not checked out, clone it with submodules:

   ```sh
   git clone --recurse-submodules https://github.com/rayjzeng/dotfiles.git ~/dotfiles
   cd ~/dotfiles
   ```

   For an existing checkout, confirm its root and current Git status before
   editing or changing configuration. Preserve unrelated changes.
2. Confirm the required bootstrap tools. Repository helper scripts use
   `/bin/bash`; zsh is required only for the interactive shell and zkbd setup.
   Install missing dependencies according to the selected environment
   reference. Inspect an existing executable or symlink before replacing it,
   then verify the expected command name. When Starship is unavailable from
   the system package manager, use its installer:

   ```sh
   curl -sS https://starship.rs/install.sh | sh
   ```
3. Initialize or update submodules:

   ```sh
   git submodule update --init --recursive
   ```

4. Use the `git-homedir-setup` skill for Git. It chooses between managed
   symlinks and local copies while preserving machine-specific identities,
   credential helpers, proxies, certificates, includes, URL rewrites, and
   ignore rules. Never use `stow --adopt` for Git.
5. Before stowing agent packages, inspect the existing instruction files:

   | Package | Home file | Shared source |
   |---|---|---|
   | `codex` | `~/.codex/AGENTS.md` | `codex/.codex/AGENTS.md` |
   | `claude` | `~/.claude/CLAUDE.md` | `claude/.claude/CLAUDE.md` |

   For Codex, if an existing regular file matches its shared source exactly,
   preview and adopt it so Stow can create the managed link:

   ```sh
   cmp ~/.codex/AGENTS.md codex/.codex/AGENTS.md
   stow --simulate --adopt --no-folding codex
   stow --adopt --no-folding codex
   ```

   Claude Code's shared source is a relative symlink to
   `codex/.codex/AGENTS.md`, keeping both harnesses' instructions in sync. It
   works even when only the `claude` package is stowed. Do not use `--adopt`
   for Claude Code: adoption can replace the source symlink with a regular
   file. If an existing regular home file matches, move it to a backup before
   stowing:

   ```sh
   cmp ~/.claude/CLAUDE.md claude/.claude/CLAUDE.md
   claude_backup_dir=$(mktemp -d "$HOME/.claude-instructions-backup.XXXXXX")
   mv ~/.claude/CLAUDE.md "$claude_backup_dir/CLAUDE.md"
   stow --simulate --no-folding claude
   stow --no-folding claude
   ```

   If the files differ, stop and reconcile the shared instructions before
   replacing either copy. Do not adopt differing content blindly. The `codex`
   package installs shared instructions and Codex status-line tooling; `claude`
   installs equivalent shared instructions for Claude Code. Stow both with
   `--no-folding` so machine-local files such as `~/.codex/config.toml` and
   `~/.claude/settings.json` remain outside the package links.

   Preview the shared packages before applying them. Include only installed
   agent harnesses; this example includes both:

   ```sh
   stow --simulate --verbose=2 tmux zsh vim starship
   stow --simulate --verbose=2 --no-folding codex claude
   stow tmux zsh vim starship
   stow --no-folding codex claude
   ```

   If Stow rejects an absolute symlink that resolves to the exact managed
   source, replace only that symlink and rerun Stow. Stop and diagnose any other
   conflict before changing the target.

6. Configure only installed agent harnesses, using their focused skills:
   - Claude Code: use `claude-status-line-setup`; preserve unrelated settings.
   - Codex: use `codex-status-line-setup`; preserve machine-specific
     `~/.codex/config.toml` settings.
7. Set up WezTerm in every profile with the `wezterm-setup` skill. It installs
   the shared package and shell integration on desktop and remote shell hosts;
   install the GUI client only on desktop profiles. Work-laptop profiles may
   also install the optional `wezterm-work` extensions.

8. Use the `zkbd-setup` skill to check and configure current-terminal,
   `tmux-256color`, and `screen-256color` bindings. Reuse existing bindings
   when possible; avoid launching interactive `zkbd` when all required
   variants already exist.
9. Install Vim plugins with `vim +PlugInstall +qall` only when they are absent.

## Machine-local Configuration

Keep per-machine settings in the supported override files instead of changing
shared package sources:

| Application | Local file | Purpose |
|---|---|---|
| zsh | `~/.zshrc.before.zsh`, `~/.zshrc.after.zsh` | Settings before or after the shared shell config |
| Vim | `~/.vimrc.before.vim`, `~/.vimrc.after.vim` | Settings before or after the shared Vim config |
| tmux | `~/.tmux.local.conf` | Machine-specific tmux settings |
| WezTerm | `~/.config/wezterm/wezterm_local.lua` | A Lua settings table applied locally |
| WezTerm work tools | `~/.config/wezterm/devservers` | Machine-local host names and optional aliases |

The active Codex `config.toml`, Claude Code `settings.json`, and downloaded
WezTerm `wezterm.sh` also remain machine-local; Stow links only the shared
instructions, managed tooling, and WezTerm package files.

## Debugging and Verification

For an audit or repair, inspect the current Git status, relevant Stow package,
destination paths, and symlink targets before changing anything. Delegate Git,
agent status lines, zkbd, and WezTerm details to their focused skills. Preview
Stow changes before applying them, and stop on conflicts that cannot be
resolved without risking local configuration.

Report only checks applicable to the selected environment:

- shared tmux, zsh, Vim, Starship, and installed agent-package links resolve into
  the repository;
- Git uses managed symlinks or verified local copies, and the global excludes
  file is active;
- required commands are installed, including `fd`, `jq`, and `starship`;
- installed agent harnesses have their managed status line;
- current-terminal, `tmux-256color`, and `screen-256color` zkbd files exist;
- Vim plugins are installed;
- SSH and GUI-client checks apply only where appropriate; verify WezTerm shell
  integration in every profile.

Report intentionally skipped components as skipped, not missing.
