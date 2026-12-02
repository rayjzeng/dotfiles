---
name: wezterm-setup
description: Install, remove, or troubleshoot the shared WezTerm configuration and optional wezterm-work devserver tools in this dotfiles repository.
---

# WezTerm Setup

Use this skill for WezTerm setup and troubleshooting in every profile.
`init-dotfiles` selects the environment; follow that environment reference for
profile-specific package and dependency choices. The shared WezTerm config and
shell integration are core. Install the GUI client on desktop profiles only;
remote server profiles need shell integration but no GUI client.

## Install

1. On a desktop profile, confirm the WezTerm GUI client is installed. For the
   work-laptop extension, verify Python 3, Enkaku's `ek`, and JetBrainsMono
   Nerd Font Mono locally, and `wezterm-mux-server` on each server.
2. Inspect the repository status, `~/.config/wezterm`, and existing link/file
   targets. Preserve local configuration and stop on unresolved conflicts.
3. Create the config directory and preview the shared package in every profile:

   ```sh
   mkdir -p ~/.config/wezterm
   stow --simulate --verbose=2 --no-folding wezterm
   stow --no-folding wezterm
   ```

   On a work laptop, if Enkaku sessions are needed, preview and apply the work
   extension too:

   ```sh
   stow --simulate --verbose=2 --no-folding wezterm-work
   stow --no-folding wezterm-work
   ```
4. The shared zsh config sources `~/.config/wezterm/wezterm.sh` when present.
   Download it on every shell profile where zsh runs, including remote hosts.
   Use the official shell integration and download it only when absent:

   ```sh
   curl -fL -o ~/.config/wezterm/wezterm.sh \
     https://raw.githubusercontent.com/wez/wezterm/main/assets/shell-integration/wezterm.sh
   ```

   To refresh an existing copy, fetch to a temporary file, compare and inspect
   differences, and preserve local edits before replacing it.

5. On the work laptop profile, with `wezterm-work`, run `devvm init` only if
   `~/.config/wezterm/devservers` is absent. It imports Enkaku targets and
   refuses to overwrite an existing list. Review and edit the host list, then
   start a fresh WezTerm process to register its mux domains.

## Troubleshoot

- If prompt navigation does nothing, check that `wezterm.sh` exists and is
  sourced by zsh, then open a new zsh session.
- If labels or shortcuts are stale, press `Cmd+R`; after adding a new host,
  restart the WezTerm GUI so the new mux domain is registered.
- If a host selector is ambiguous, use `devvm ls` and an exact alias or
  hostname. If a connection fails, check `ek status` and complete any
  authentication prompt.
- If Powerline separators render incorrectly, verify the configured font in
  the same WezTerm environment. A font lookup from a restricted shell may not
  reflect what the GUI can access.
- For work-package guard trips or startup timeouts, inspect
  `~/.local/state/wezterm-devservers/trips.log` and `startup.log`.

See [the WezTerm user guide](../../../wezterm-work/README.md) for shortcuts,
commands, session behavior, and further troubleshooting details.

## Remove

Preview and remove only the work package with:

```sh
stow --simulate --verbose=2 --delete --no-folding wezterm-work
stow --delete --no-folding wezterm-work
```

The host list remains. Include `wezterm` in both commands only when removing the
shared configuration too.

## Verify

Confirm the shared config link resolves into the package and the shell
integration exists on every profile. On desktop profiles, run
`wezterm show-keys`. On work laptops, also check `devvm ls` when the work
extension is installed.
