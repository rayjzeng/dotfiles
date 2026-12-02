# Work Laptop

Preserve work-managed Git and credential configuration.

## Dependencies

- On macOS, install `dependencies/work/Brewfile` with Homebrew; it includes
  the WezTerm GUI client.
- On Linux, use the system package manager to install `fd-find` (or `fd`),
  `fzf`, `jq`, `ripgrep`, `stow`, `tmux`, `vim`, `zoxide`, and `zsh`.
- Verify `fd`, `jq`, and Starship by command name after installation.

## Git and SSH

Use the `git-homedir-setup` skill and expect local-copy mode when work
identities, credential helpers, proxies, certificates, or URL rewrites exist.

Keep the intended HTTPS GitHub remote. Do not generate a GitHub SSH key, start
an agent, add `AddKeysToAgent`, or switch the remote unless the user explicitly
chooses SSH. If SSH is selected on macOS, `UseKeychain` is the only
macOS-specific directive; `AddKeysToAgent` itself is portable OpenSSH.

## WezTerm

WezTerm is the core terminal for this profile. The optional `wezterm-work`
package adds Enkaku devserver sessions and the `devvm` CLI. It requires Python
3, Enkaku's `ek`, and JetBrainsMono Nerd Font Mono locally; each server needs
`wezterm-mux-server`. Follow the `wezterm-setup` skill.
